# API 및 인증

제공 Neolix 명세를 구현한 시험 API와 프로젝트 자체 확장 API를 구분합니다. 실제 운영 서버 주소는 사용하지 않습니다.

## 제공 명세 API

기본 접두사: `/openapi-server/slvapi`

| 메서드 | 경로 | 주요 입력 |
|---|---|---|
| GET | /getVehicleList | 선택 Query userId |
| POST | /getVehicleInfo | Query vin |
| POST | /batchGetVehicleList | Body vin 배열 |
| POST | /listStationByVin/v1 | Query Vin (대문자 V) |
| POST | /vehicleStart/v1 | Body vin / 출발/도착 지점 ID 문자열 / business |
| POST | /getCurrentMission | Body vin |
| POST | /getPlanningRoute | Body vin |
| POST | /vehicleCancel | Query vin |
| POST | /powerOnOff | Body vin / handleType 정수 1/2 |

Mock 제어, 고장 경로는 POST `/mock/vehicles/{vin}/pause`, `/resume`, `/fault` 3종입니다. fault는 faultStatus 정수 1=신고, 0=해제이며 선택 reason, reporter_user_id를 받습니다.

## 토큰과 서명

GET `/auth/oauth/token`의 Query로 client_id, client_secret, grant_type=client_credentials를 보냅니다. 기본 시험값은 student-mock-app / student-mock-secret이며 서버 MOCK_APP_ID, MOCK_APP_SECRET으로 변경합니다. 토큰 유효기간은 3600초이며 서버 재시작 시 재발급합니다.

명세 API와 /mock/vehicles 하위 경로에 다음 값을 보냅니다.

| 위치 | 필드 | 규칙 |
|---|---|---|
| Query | access_token | 발급된 시험 토큰 |
| Query | timeStamp | Unix 초 단위 10자리 문자열 |
| Query | nonce | 10~99 두 자리 문자열 |
| Query | signature | Secret / timeStamp / nonce 사전순 정렬 후 연결한 UTF-8 SHA-1 소문자 hex |
| Header | X-From | 비어 있지 않은 호출 주체 |
| Header | X-Version | A.B.C 형식, 생략 시 0.0.0 |

이 서명은 제공 명세의 공유 Secret 기반 요청 검증입니다. 공개키 전자서명이나 본문 전체의 무결성 보장을 의미하지 않습니다. 관제 /api/*에 동일 인증이 일괄 적용되는 것은 아닙니다.

## 관제 / 확장 API

| 영역 | 경로 |
|---|---|
| 좌표 미리보기 / 호출 | POST /api/dispatch/preview, POST /api/dispatch |
| 잔여 경로 | GET /api/dispatch/{id}/route |
| 제어 | POST /api/dispatch/{id}/pause 또는 resume 또는 stop |
| 차량 / 전원 | GET /api/vehicles, GET /api/vehicles/{id}, POST /api/vehicles/{id}/control |
| 지도 | GET /api/roads, /api/stops, /api/routes, /tiles/{z}/{x}/{y}.png |
| AOI / POI | GET/POST /api/aois 또는 /api/stops, DELETE 각 /{id} |
| 담당자 | /api/managers/login, /api/managers, /api/managers/{id}/contact |
| 알림 | GET /api/managers/notifications |
| 이력 | GET /api/vehicles/history, /history/missions, /history/events |
| 장애 | /api/faults 및 하위 복구 / 검사 경로 |
| 초기화 | POST /api/vehicles/reset |
| 실시간 | WS /ws/telemetry |

## 요청 예시

```json
{"vehicle_id":"X3S1181","target_lat":36.7297202,"target_lng":127.4423425}
```

미리보기 응답은 target, path, distance_m, snap_distance_m입니다. 호출은 같은 좌표에 kind="point"를 추가합니다. 선택 target_name, notify_user_id, dispatcher_user_id를 전달할 수 있습니다.

## 응답 / 오류

성공 명세 응답은 code 문자열 "10000"을 사용합니다. 작업 없음은 현재 작업 data=null, 계획 경로 data=[]입니다. routePath는 배열, route는 JSON 배열을 직렬화한 문자열입니다. 위치의 lon과 경로의 lng, parkCode와 parkcode의 대소문자를 유지합니다.

| HTTP | 명세 오류 코드 | 의미 |
|---|---|---|
| 401 | MOCK_AUTH | 토큰 / 인증 / 서명 오류 |
| 404 | MOCK_NOT_FOUND | 차량 / 지점 없음 |
| 409 | MOCK_STATE | 상태 충돌 |
| 422 | MOCK_INVALID | 입력 형식 / 값 오류 |

관제 오류는 detail 형태이며 장애 단절은 503으로 재현합니다. business는 비어 있지 않은 팀 시험값을 사용합니다. backUrl을 받아도 현재 Mock은 콜백을 발송하지 않습니다. 세부 스키마는 실행 중인 /docs와 [연동 가이드](https://github.com/xuxeong/NT1-project/blob/main/docs/APP_SERVER_INTEGRATION.md)를 확인합니다.
