# 시스템 아키텍처

```mermaid
flowchart TB
  App[Android 앱] -->|HTTP 조회·명령| Server[FastAPI Mock 서버]
  Dash[Leaflet 대시보드] -->|HTTP 명령| Server
  Server -->|WebSocket 1Hz| Dash
  Server --> Sim[가상 차량 시뮬레이터]
  Sim --> Roads[OSM 도로망 보정·경로 탐색]
  Sim --> DB[(SQLAlchemy DB)]
  Server --> DB
  App -->|타일 요청| Tiles[서버 OSM 프록시·캐시]
```

## 통신 주기

| 구간 | 방식 / 주기 |
|---|---|
| 앱 차량 목록 | HTTP 3초 |
| 앱 차량 상세 / 잔여 경로 | 주행 중 HTTP 1초 |
| 앱 차량 상세 정차 / 일시정지 | HTTP 3초 |
| 앱 알림 | 기본 HTTP 10초, 도착 등 추가 조회 |
| 대시보드 | WebSocket 차량 텔레메트리 1초 |

앱은 현재 WebSocket을 사용하지 않습니다. 포커스, 연결, 명령 처리 상태에 따라 폴링이 중단되거나 추가 조회됩니다. 서버가 차량 상태의 기준이며 REST 명령 성공 후 조회, 텔레메트리로 화면을 갱신합니다.

## 소스 구성

| 경로 | 역할 |
|---|---|
| app/src/app/ | Expo Router 화면 |
| app/src/api/ | HTTP / 인증 / 매퍼 / 연결 관리 |
| app/src/remote.ts | 서버/임시 데이터 모드의 공통 창구 |
| app/src/components/, store/ | UI / 로그인 / 알림 상태 |
| server/app/main.py | 생명주기 / 라우터 / WS / 타일 |
| server/app/api/ | 명세 / 관제 / 장애 라우터 |
| server/app/simulator/ | 도로망 / 이동 |
| server/app/db/ | 저장 / 이력 / 복원 |
| server/app/templates/dashboard.html | 내장 관제 UI |

화면은 서버 JSON을 직접 사용하기보다 통신 계층이 변환한 Vehicle 타입을 사용합니다.
