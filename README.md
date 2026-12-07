# Feature Flag API

기능을 켜고 끄는 관리 요청과 사용 시점의 플래그 평가 요청을 분리한 Node.js·TypeScript API입니다. PostgreSQL에 플래그와 감사 이력을 저장하고 Redis로 평가 결과를 캐시합니다.

## 서비스 구성

| 서비스 | 역할 |
|---|---|
| Feature Flag API | JWT로 관리 요청을 인증하고 변경 이력을 기록합니다. API 키로 단건·일괄 평가를 제공합니다. |
| [Platform Admin Service](https://github.com/AuroraPark/platform-admin-service) | 플랫폼·기관 관리자 권한을 구분하고 기관별 관리 흐름에서 플래그 API를 호출합니다. |
| [Learning Runtime Mock](https://github.com/AuroraPark/learning-runtime-mock) | 학습 세션 시작 시 플래그를 일괄 평가합니다. 실패하면 마지막 정상값을 사용하고 그 값도 없으면 기본값을 적용합니다. 실제 AI 추론은 수행하지 않습니다. |

## 로컬 실행

Node.js 20.x, 로컬 PostgreSQL 및 Redis를 준비하세요. Docker Compose를 쓰는 경우 아래 명령으로 DB와 캐시를 먼저 실행하세요. `.env.example`에는 MySQL 기본값이 남아 있으므로, 로컬 `.env`에는 Compose의 PostgreSQL 설정(`DB_HOST=localhost`, `DB_PORT=5432`, `DB_NAME=feature_flag`, `DB_USER=postgres`, `DB_PASSWORD=postgres`)을 적용하세요. 로컬 개발용 `JWT_SECRET`도 설정하세요.

```bash
docker compose up -d postgres redis
npm install
npm run dev
```

기본 포트는 3000입니다. 서버를 시작한 뒤 GET /healthz로 상태를 확인하고 /api-docs에서 계약을 살펴보세요. 관리 경로는 /api/v1/flags, 평가 경로는 /api/v1/evaluate 및 /api/v1/evaluate/bulk, 변경 이력은 /api/v1/audit입니다.

## 테스트와 빌드

테스트 전용 DB와 Redis를 설정한 뒤 실행하세요.

```bash
npm run lint
npm run test:unit
npm run test:integration
npm run build
npm start
```

전체 테스트는 `npm test`, 커버리지는 `npm run test:coverage`로 확인할 수 있습니다.
