# 개발 기록 및 참고자료

## 주요 개발 과정

| 단계 | 내용 |
|---|---|
| 초기 | 서버 내장형 차량 모델 / 웹 관제 / 앱 UI 구성 |
| 명세 반영 | 토큰 / 서명 / API 계약, 좌표 배차와 작업 API 연결 |
| 상태 / DB 통합 | 제어 제한 / 작업/이벤트 이력 / 상태 복원 |
| 관리 기능 | AOI/POI / 담당자 / 출발/도착/고장 알림 |
| 장애 / 복구 | 4종 주입 / 조건 검사 / 앱 수동/5초 복구 / 보고 |
| 주행 / 시연 보완 | 가변 속도 / 잔여 경로 / 정차3초 갱신 / Docker 기동 보완 |

## 작업일지와 협업

- [최수정](https://github.com/xuxeong/NT1-project/blob/main/progress/choi_sujeong.md)
- [한승규](https://github.com/xuxeong/NT1-project/blob/main/progress/han_seunggyu.md)
- [황다영](https://github.com/xuxeong/NT1-project/blob/main/progress/hwang_dayoung.md)
- [한정혁](https://github.com/xuxeong/NT1-project/blob/main/progress/han_jeonghyeok.md)
- [팀 협업 규칙](https://github.com/xuxeong/NT1-project/blob/main/TEAM_RULES.md)
- [PR 이력](https://github.com/xuxeong/NT1-project/pulls?q=is%3Apr+is%3Amerged)

커밋은 Conventional Commits와 한국어 설명을 사용합니다. 역할은 주 담당 기준이며 공동 작업은 PR, 일지로 확인합니다. 과거 일지의 계획, 검증 상태를 현재 결과로 해석하지 않습니다.

## 멘토링과 시연 자료

요구사항과 범위 변경은 제공 API 명세, 개발 방향, 회의 기록을 기준으로 추적합니다. 실차에 명령을 전달하지 않는 시험 구조, 중앙 핀, 도로 보정, 제외 기능, 담당자, 알림, AOI/POI가 주요 반영 항목입니다. 회의 참석자, 날짜와 증빙은 최종보고서 원본과 대조합니다.

시연 영상과 스크린샷의 공유 URL은 현재 확인되지 않아 임의 링크를 넣지 않았습니다. 공개 가능한 위치에 등록한 뒤 아래 항목으로 연결합니다.

| 자료 | 포함할 내용 |
|---|---|
| 서버 시연 | AOI/POI / 배차 / 주행 제어 / 장애와 복구 결과 |
| 앱 시연 | 로그인 / 호출 / 잔여 경로 / 알림 / 통신 복구 |
| 구조 그림 | 아키텍처 / DB ERD / 시퀀스 |
| 검증 증빙 | 실행일 / 커밋 / 환경 / 로그 |

## 소스와 문서

- [루트 README](https://github.com/xuxeong/NT1-project/blob/main/README.md)
- [서버 README](https://github.com/xuxeong/NT1-project/blob/main/server/README.md)
- [앱 README](https://github.com/xuxeong/NT1-project/blob/main/app/README.md)
- [앱–서버 연동 가이드](https://github.com/xuxeong/NT1-project/blob/main/docs/APP_SERVER_INTEGRATION.md)
- [DB 모델](https://github.com/xuxeong/NT1-project/blob/main/server/app/db/models.py)
- [도로망 엔진](https://github.com/xuxeong/NT1-project/blob/main/server/app/simulator/road_network.py)
- [테스트](https://github.com/xuxeong/NT1-project/tree/main/server/tests)

## 제공 자료와 데이터 출처

엔티1 제공 Neolix API 명세와 N3/X3 제원을 바탕으로 개발했습니다. 제공 원본은 배포 범위를 확인한 뒤 공유합니다. 도로망은 [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 기반입니다. 지도 중심은 36.727629, 127.440838이며 기업 공식 코스가 아닙니다.
