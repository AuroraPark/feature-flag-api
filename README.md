# Feature Flag API

기능을 켜고 끄는 관리 요청과 사용 시점의 플래그 평가 요청을 분리한 Node.js·TypeScript API입니다. PostgreSQL에 플래그와 감사 이력을 저장하고 Redis로 평가 결과를 캐시합니다.

| 서비스 | 역할 |
|---|---|
| Feature Flag API | JWT로 관리 요청을 인증하고 변경 이력을 기록합니다. API 키로 단건·일괄 평가를 제공합니다. |
| [Platform Admin Service](https://github.com/AuroraPark/platform-admin-service) | 플랫폼·기관 관리자 권한을 구분하고 기관별 관리 흐름에서 플래그 API를 호출합니다. |
| [Learning Runtime Mock](https://github.com/AuroraPark/learning-runtime-mock) | 학습 세션 시작 시 플래그를 일괄 평가합니다. 실패하면 마지막 정상값을 사용하고 그 값도 없으면 기본값을 적용합니다. 실제 AI 추론은 수행하지 않습니다. |

## 로컬 실행

Node.js 20.x, 로컬 PostgreSQL 및 Redis를 준비하세요. 저장소 루트의 환경 설정 예시에 맞춰 개발용 DB, Redis 연결 정보와 JWT 비밀값을 로컬 환경에 설정합니다.

```bash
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

전체 테스트는 npm test, 커버리지는 npm run test:coverage로 확인할 수 있습니다. 이 초안에서는 공개 main의 README와 package.json에서 명령과 서비스 역할을 확인했습니다. 이번 검증은 Job Agent Lab에 집중했으며 Feature Flag API의 런타임·테스트 및 세 서비스 통합 구동은 미검증입니다.
