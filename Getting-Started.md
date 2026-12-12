# 설치 및 실행

명령은 저장소 루트를 기준으로 안내합니다. 로컬 서버 또는 Docker 서버 중 하나를 선택합니다.

## 로컬 서버

Python과 server/requirements.txt의 의존성이 필요합니다.

```bash
cd server
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Windows 활성화: `.venv\Scripts\activate`. DATABASE_URL 미설정 시 로컬 SQLite를 사용합니다.

| 주소 | 기능 |
|---|---|
| http://localhost:8000/dashboard | 대시보드 |
| http://localhost:8000/docs | Swagger |
| http://localhost:8000/redoc | API 문서 |
| http://localhost:8000/api/health | 상태 확인 |

## Docker와 PostgreSQL

```bash
cd server
docker compose up -d --build
docker compose logs -f mock-server
```

postgres:15-alpine의 pg_isready 성공 후 서버가 시작됩니다. postgres_data 볼륨으로 저장합니다. 로컬 서버와 같은 8000 포트를 동시에 점유하지 않습니다. 종료는 `docker compose down`이며 볼륨 삭제 옵션은 저장 데이터를 제거할 수 있습니다.

## 앱

Node.js, npm과 app/package.json에 호환되는 Expo Go 또는 개발 환경이 필요합니다.

```bash
cd app
npm install
```

app/.env.local 예시:

```dotenv
EXPO_PUBLIC_MOCK_BASE_URL=http://10.0.2.2:8000
EXPO_PUBLIC_USE_MOCK=0
```

| 대상 | API 주소 |
|---|---|
| Android 에뮬레이터 | http://10.0.2.2:8000 |
| 실제 폰 | http://PC의_LAN_IP:8000 |
| PC 브라우저 | http://localhost:8000 |

실제 폰과 PC는 상호 통신 가능한 네트워크에 연결합니다. Expo 터널만으로 API 접근이 해결되지는 않습니다.

```bash
npx expo start --lan --port 18081 --clear
```

Expo Go로 QR을 열거나 에뮬레이터 실행 후 Metro에서 a를 누릅니다. Metro 18081과 API 8000은 별개입니다. 환경변수 변경 후 Metro를 재시작합니다.

EXPO_PUBLIC_USE_MOCK=1은 서버 없이 임시 데이터로 UI를 확인하는 모드이며 서버 DB, 도로망, 장애 연동 검증에 사용하지 않습니다. 시험 로그인은 manager1, manager2, admin / 1234입니다.

## 종료

서버와 Metro는 각각 터미널에서 Ctrl+C로 종료합니다. 에뮬레이터 종료는 별도입니다.
