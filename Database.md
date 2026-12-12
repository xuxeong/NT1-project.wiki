# 데이터베이스 설계

SQLAlchemy ORM을 사용하며 DATABASE_URL에 따라 PostgreSQL 또는 SQLite를 선택합니다. 두 DB에 동시에 복제하는 구조는 아닙니다. Docker 기본 구성은 PostgreSQL 15입니다.

## 테이블

| 테이블 | 저장 내용 |
|---|---|
| vehicles | 차량 최신 상태 / 복원 정보 |
| mission_logs | 배차 작업 / 진행/완료 정보 |
| vehicle_event_logs | 배차 / 제어 / 고장 등 이벤트와 task_id |
| manager_accounts | 사전 적재 담당자 / 연락처 / 차량/AOI 할당 |
| manager_notifications | 수신자 / 보낸 사람 / 알림 유형 / 시각 |
| aoi_regions | 구역 이름 / 색상 / 폴리곤 |
| poi_stops | 도로 보정된 거점 좌표 |
| fault_experiments | 장애 설정 / 시작/해제 / 영향 수 |
| fault_recovery_checks | 장애별 복구 검사 결과 |
| client_network_recoveries | 앱 재연결 / 동기화 완료 보고 |

## 논리 관계

```mermaid
flowchart LR
 V[차량] --> M[작업]
 M --> E[이벤트: task_id]
 V --> E
 A[담당자] --> N[알림]
 V --> N
 F[장애 실험] --> C[복구 검사]
 R[앱 복구 보고] --> F
```

위 그림은 논리 연결을 요약하며 모든 선이 물리 FK 제약을 의미하지 않습니다. 정확한 컬럼은 [models.py](https://github.com/xuxeong/NT1-project/blob/main/server/app/db/models.py)를 확인합니다.

## 저장과 복원

시뮬레이터 후크를 통해 상태 변화, 작업, 이벤트를 저장합니다. 서버 시작 시 저장된 차량 위치, 배터리, 작업, 경로, AOI, POI, 담당자, 알림을 복원합니다. 서버가 꺼져 있던 동안 이동했다고 계산하지 않습니다. 토큰은 메모리 관리이므로 재발급합니다. 미종료 장애는 재시작 사유로 종료합니다.

기존 DB의 누락 컬럼은 데이터 보존 방식으로 보완합니다. 모든 향후 스키마 변경을 자동 처리한다는 의미는 아닙니다.

## 통합 이력 조회

GET /api/vehicles/history?vehicle_id=X3S1181&limit=50

차량 최신 저장 상태, 배차 목록과 각 배차의 이벤트, 작업에 연결되지 않은 이벤트를 함께 반환합니다. vehicle_id는 선택이고 limit은 기본50, 범위1~200입니다. 기존 missions, events 개별 조회도 유지합니다. 과거 task_id 없는 이벤트를 임의 작업에 연결하지 않습니다. 대시보드 화면 이벤트 로그와 DB 이력은 구분합니다.

## 운영 메모

SQLite 파일과 Docker postgres_data 볼륨을 구분합니다. 초기 리셋과 볼륨 삭제는 저장 상태, 이력에 영향을 주므로 필요한 기록을 먼저 보존합니다.
