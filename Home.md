# NT1 자율주행 차량 관제 프로젝트

Relay 팀이 개발한 Android 앱, 웹 대시보드, FastAPI Mock 서버, 가상 차량 시뮬레이터 통합 프로젝트입니다. 엔티1 제공 Neolix 명세를 바탕으로 실제 차량과 분리된 시험 환경을 구성했습니다.

지도 중앙 핀 배차, 도로 보정과 일방통행 최단 경로, 가변 속도 주행, 담당자, 알림, AOI, POI, 장애 주입, 복구, DB 이력과 복원을 제공합니다.

## 문서 안내

| 문서 | 내용 |
|---|---|
| [프로젝트 개요](Project-Overview) | 요구사항 / 범위 / 역할 |
| [시스템 아키텍처](Architecture) | 구성과 통신 흐름 |
| [설치 및 실행](Getting-Started) | 서버 / DB / 앱 실행 |
| [앱 사용 가이드](App-Guide) | 로그인 / 호출 / 제어 / 알림 |
| [대시보드 사용 가이드](Dashboard-Guide) | 관제 / AOI / POI / 초기화 |
| [API 및 인증](API-and-Authentication) | 명세 / 확장 API / 인증 / 오류 |
| [배차 및 주행](Dispatch-and-Simulation) | 도로망 / 가감속 / 상태 전이 |
| [장애 및 복구](Fault-Injection-and-Recovery) | 주입 / 복구 판정 / 이력 |
| [데이터베이스](Database) | 테이블 / 저장 / 복원 |
| [테스트 및 검증](Testing) | 검사 방법 / 확인 범위 |
| [제한사항 및 문제 해결](Troubleshooting) | 미지원 범위 / 알려진 문제 |
| [개발 기록 및 참고자료](Development-and-References) | 작업일지 / 멘토링 / 소스 |

## 바로가기

- [프로젝트 저장소](https://github.com/xuxeong/NT1-project)
- 대시보드: http://localhost:8000/dashboard
- API 문서: http://localhost:8000/docs

작성 기준일: 2026-12-12. 로컬 코드와 기존 검증 기록을 기준으로 작성했으며 기준일의 신규 테스트 결과는 아닙니다.
