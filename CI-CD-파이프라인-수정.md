## 변경 요약

`develop` / `main` push 시 self-hosted runner(macOS X64, Colima)에서 Docker 이미지를 빌드하여 즉시 배포하고, 백업용으로 Docker Hub에도 푸시하는 CI/CD 파이프라인을 구축. 이미지는 브랜치별 최근 3개만 유지.

## 추가/수정된 파일

| 파일                                 | 변경 내용                                              |
| ------------------------------------ | ------------------------------------------------------ |
| `.github/workflows/docker-build.yml` | 신규 — self-hosted runner 워크플로우                   |
| `docker-compose.yml`                 | 신규 — host network, .env 마운트                       |
| `Dockerfile`                         | 신규 — multi-stage build (builder/runner), HEALTHCHECK |
| `.dockerignore`                      | `.env`, `.env.*` 추가                                  |
| `.gitignore`                         | `prisma/schema.prisma` 화이트리스트                    |
| `prisma/schema.prisma`               | git 추적 추가, `output` 경로 제거                      |
| `package.json`                       | `pnpm.onlyBuiltDependencies` 추가                      |
| `scripts/prune-local-images.sh`      | 신규 — 로컬 이미지 보존 (브랜치당 3개)                 |
| `scripts/prune-hub-tags.sh`          | 신규 — Docker Hub 태그 보존 (브랜치당 3개)             |
| `docs/ops/self-hosted-runner.md`     | 신규 — runner 설치 가이드                              |

## PR 설명

### 배경

- 기존: 로컬 빌드 → 수동 배포
- 목표: `develop` / `main` push 시 자동 빌드 + 배포 + Hub 백업
- 제약: 홈서버는 Intel Mac(Colima Docker), 외부 secret 노출 최소화

### 변경 내용

#### 1. 파이프라인 아키텍처

```
git push (develop/main)
        ↓
GitHub Actions trigger
        ↓
[self-hosted runner: macOS X64]
        ↓
checkout (clean: false → .env 보존)
        ↓
태그 생성 (브랜치명 + 커밋 메시지 slug)
        ↓
docker build (plain build, buildx X)
        ↓
docker compose up -d (즉시 배포)
        ↓
docker push (Docker Hub 백업)
        ↓
prune: 로컬·Hub 모두 브랜치당 최근 3개 유지
```

**핵심 결정:**

- **self-hosted runner** 채택 → 빌드 결과를 곧바로 host docker에 띄울 수 있어 배포 latency 최소화. GitHub-hosted runner 대비 Hub push pull 왕복 제거.
- **buildx 미사용** → Colima에서 `docker/build-push-action@v6` 가 docker-desktop 전용 endpoint를 호출해 실패. plain `docker build`로 단순화.
- **태그 전략** → `seoki/aideep:<branch>` + `seoki/aideep:<branch>-<commit-msg-slug>`. SHA 대신 커밋 메시지 slug를 써서 가독성 확보. slug가 비면 SHA fallback.
- **clean: false** → runner 워크스페이스의 `.env`를 보존하기 위함. tracked 파일은 `git checkout --force`로 어차피 덮어쓰므로 안전.
- **이미지 보존 3개** → 롤백 여유 확보, 디스크 압박 방지.

#### 2. Dockerfile 구성

**Multi-stage:**

- `builder`: 전체 dependencies 설치 → prisma generate → `nest build`
- `runner`: production dependencies만 + builder의 `dist/` 복사 + 자체 prisma generate

**주요 결정:**

- `pnpm@9` 핀: v10은 CI에서 `ERR_PNPM_IGNORED_BUILDS`를 ERROR로 처리하여 빌드 차단. v9는 build script 차단 없음.
- builder의 `prisma generate`: `prisma.config.ts`의 `env('DATABASE_URL')`이 eager 평가라 빌드타임에 변수 요구. 실제 DB 접속은 없으므로 dummy URL 주입.
- runner의 `prisma generate`: schema의 `output` 경로 제거 후 generated client가 `.pnpm` store 안쪽에 위치 → builder에서 복사 불가. runner에 prisma 패키지가 깔려 있으므로 `--schema` 옵션으로 config 무시하고 직접 generate (lazy env, DATABASE_URL 불필요).
- CMD: `pnpm prisma db push && node dist/src/main` — migrations 폴더 없이 schema 동기화. `--accept-data-loss` 미사용 → 파괴적 변경 시 사용자가 직접 처리.
- HEALTHCHECK: `wget /v1/aideep/api/docs` 30초 간격.

#### 3. docker-compose.yml

```yaml
services:
  app:
    image: seoki/aideep:${IMAGE_TAG:-develop}
    container_name: aideep-app
    network_mode: host
    env_file:
      - .env
    restart: unless-stopped
```

- `network_mode: host`: 포트 매핑 불필요, host의 postgres/redis와 직접 통신.
- `${IMAGE_TAG:-develop}`: 워크플로우가 `IMAGE_TAG=<branch>-<slug>`로 주입.

#### 4. 워크플로우 동작 (`.github/workflows/docker-build.yml`)

```yaml
on:
  push:
    branches: [develop, main]

concurrency:
  group: deploy-${{ github.ref_name }}
  cancel-in-progress: true
```

브랜치별 동시 실행 방지 — 같은 브랜치에 연속 push되면 이전 실행 취소.

**Step별 동작:**

| #   | Step          | 동작                                                                                                                 |
| --- | ------------- | -------------------------------------------------------------------------------------------------------------------- |
| 1   | Checkout      | `clean: false` 옵션으로 .env 보존하며 코드 받음                                                                      |
| 2   | Set image tag | 마지막 커밋 메시지를 lowercase + kebab-case slug로 변환, `<repo>:<branch>` 와 `<repo>:<branch>-<slug>` 2개 태그 생성 |
| 3   | Build image   | `docker build -t <branch_tag> -t <msg_tag> .`                                                                        |
| 4   | Deploy        | `IMAGE_TAG=<branch>-<slug> docker compose up -d` — 새 이미지로 컨테이너 재기동                                       |
| 5   | Login to Hub  | DOCKERHUB_USERNAME / DOCKERHUB_TOKEN secret 사용                                                                     |
| 6   | Push to Hub   | 두 태그 모두 push                                                                                                    |
| 7   | Prune local   | `scripts/prune-local-images.sh <repo> <branch> 3` — 로컬 commit-msg 태그를 최근 3개만 유지                           |
| 8   | Prune Hub     | `scripts/prune-hub-tags.sh <repo> <branch> 3` — Hub REST API로 동일 정책 적용                                        |

#### 5. 필수 사전 설정

- **runner**: `Won-Life/Aideep_backend` repo 설정에서 self-hosted runner 등록 (라벨: `self-hosted, macOS, X64`). Colima 실행 중이어야 함.
- **secrets**: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`.
- **`.env`**: runner 워크스페이스 루트 (`<runner>/_work/Aideep_backend/Aideep_backend/.env`)에 미리 배치. `clean: false` 덕분에 매 빌드마다 보존됨.

### 테스트

- [x] develop 브랜치에 연속 push → CI 자동 트리거 확인
- [x] `docker build` 단계 통과 (multi-stage, prisma generate, nest build)
- [x] HEALTHCHECK 통과 (수동 curl 확인)
- [x] Docker Hub에 태그 2개 push 확인
- [x] prune 스크립트가 4번째 이미지부터 삭제하는지 확인

### 주의사항 / 후속 작업

- **`.env` 분실 위험**: runner 워크스페이스를 수동으로 비우면 .env가 사라진다. 백업본을 워크스페이스 밖(`~/aideep-env.bak`)에 별도 보관 권장.
- **`db push` 한계**: schema의 파괴적 변경(컬럼 삭제, 타입 축소)이 있으면 deploy가 실패한다. 그땐 `--accept-data-loss` 또는 마이그레이션 도입 필요.
- **prisma.config.ts와 dotenv**: 현재 builder stage는 dummy URL로 우회. 장기적으로는 config에서 `env()` strict 호출을 빼고 schema의 lazy env만 쓰는 것이 깔끔.
- **prisma migrations 도입 후보**: 운영 안정성 향상을 위해 `migrate deploy`로 전환할 것. seed/migration 폴더 신설 및 CMD 변경 필요.
- **로깅**: 컨테이너 로그는 host docker에 위임 중. 추후 별도 수집 파이프라인(Loki 등) 검토.

### 트러블슈팅 기록

| #   | 증상                              | 원인                                            | 해결                                         |
| --- | --------------------------------- | ----------------------------------------------- | -------------------------------------------- |
| 1   | runner pick up 안 됨              | 라벨 mismatch (Linux ARM64로 잘못 작성)         | macOS X64로 수정                             |
| 2   | buildx 실패 (docker-desktop URL)  | Colima 환경 비호환                              | plain `docker build` 사용                    |
| 3   | `COPY prisma ./prisma` not found  | `.gitignore`가 `prisma/*` 전체 제외             | `!prisma/schema.prisma` 화이트리스트         |
| 4   | `ERR_PNPM_IGNORED_BUILDS`         | pnpm v10이 CI에서 build script 차단             | `pnpm@9` 핀                                  |
| 5   | `PrismaConfigEnvError` (builder)  | `prisma.config.ts`의 eager env                  | dummy DATABASE_URL 주입                      |
| 6   | TS2305 enum/Prisma namespace 누락 | schema의 custom `output`이 pnpm hoisting과 충돌 | `output` 제거 (기본 경로 사용)               |
| 7   | `COPY .prisma not found` (runner) | output 제거 후 client가 .pnpm store로 이동      | runner stage에서 `prisma generate` 직접 실행 |
