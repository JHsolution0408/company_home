# JHSOLUTION 홈페이지

㈜제이에이치솔루션(JH솔루션, JHSOLUTION) 공식 홈페이지 소스입니다.  
Gatsby 5 + React 18 기반의 정적 사이트로 빌드되며, AWS S3 + CloudFront로 배포됩니다.  
  
> Journey of Hyper-scale + AI + Optimization + Net-Zero


### 설치 및 실행

```bash
npm install
npm run develop     # 개발 서버: http://localhost:8000
```

GraphQL 탐색기는 `http://localhost:8000/___graphql` 에서 열 수 있습니다.

## 🧰 명령어

| 명령어 | 설명 |
|--------|------|
| `npm run develop` (`npm start`) | 개발 서버 실행 (핫 리로드) |
| `npm run build` | 정적 사이트 빌드 → `public/` 생성 |
| `npm run serve` | 빌드 결과물을 로컬에서 확인 (`gatsby serve`) |
| `npm run clean` | Gatsby 캐시 및 빌드 산출물 삭제 |
| `npm test` | Jest 테스트 1회 실행 (watch 모드 아님) |
| `npm run format` | Prettier로 코드 포맷 |

빌드 시 배포 환경은 `GATSBY_DEPLOY_ENV` 환경 변수로 결정됩니다 (`site-env.js` 참고).

| 값 | 결과 |
|----|------|
| `production` | 운영 주소(`https://www.jh-solution.net`), 색인 허용, 운영 네이버 인증코드 |
| 그 외 / 미지정 | 개발 주소(`https://dev.jh-solution.net`), `noindex`, 개발 인증코드 |

> 플래그가 없거나 오타면 개발 배포로 간주하므로, 운영 빌드는 반드시 `GATSBY_DEPLOY_ENV=production` 을 명시해야 합니다.

```bash
GATSBY_DEPLOY_ENV=production npm run build
```

## 🌿 브랜치 및 배포 방식

| 이벤트 | 워크플로우 | 배포 대상 | 빌드 환경 |
|--------|-----------|-----------|-----------|
| `main` 에 push | `s3-deploy-prod.yml` (PRODUCTION-AWS-DEPLOY) | 운영 S3 + CloudFront 무효화 (`www.jh-solution.net`) | `production` |
| `develop` 에 push | `s3-deploy-dev.yml` (STAGING-AWS-DEPLOY) | 개발 S3 + CloudFront 무효화 (`dev.jh-solution.net`) | `development` |
| `content/*` 브랜치에서 `develop` 으로 PR 생성/갱신 | `s3-content-deploy.yml` (STAGING-AWS-CONTENT-DEPLOY) | 개발 S3 (콘텐츠 검토용) | `development` |

### 흐름

```
feature/* ──PR──▶ develop ──자동배포──▶ dev.jh-solution.net (검토)
                     │
                     └──PR──▶ main ──자동배포──▶ www.jh-solution.net (운영)

content/* ──PR──▶ develop  : 비개발자 콘텐츠 변경을 dev 사이트에 미리 배포
```

### 공통 배포 단계 (각 워크플로우)
1. `actions/checkout` 으로 소스 체크아웃
2. nvm으로 Node 24 활성화 (self-hosted runner `['self-hosted', 'homepage']`)
3. `npm install && npm run build` (환경별 `GATSBY_DEPLOY_ENV` 주입)
4. `jakejarvis/s3-sync-action` 으로 `public/` 을 S3에 동기화 (`--delete`)
5. `chetan/invalidate-cloudfront-action` 으로 `/*` 캐시 무효화

### 필요한 GitHub Secrets / Environments

| 이름 | 용도 |
|------|------|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 업로드, CloudFront 무효화 |
| `PROD_AWS_S3_BUCKET`, `PROD_AWS_DISTRIBUTION_ID` | 운영 버킷 / 배포 ID (`production` environment) |
| `DEV_AWS_S3_BUCKET`, `DEV_AWS_DISTRIBUTION_ID` | 개발 버킷 / 배포 ID (`development` environment) |

리전은 `ap-northeast-2` 입니다.

## 📄 라이선스

이 저장소의 `LICENSE` 파일을 참고하세요.
