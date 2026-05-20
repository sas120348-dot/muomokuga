# 🍴 뭐먹으까? × only NP & LS

여러 명이 함께 맛집을 추천하고 투표로 결정하는 **실시간 멀티유저 웹앱**

> 📱 모바일 우선 디자인 | 🗳️ 실시간 투표 | 💬 실시간 채팅 | 👑 마스터 권한

## ✨ 핵심 기능

| 기능 | 설명 |
|------|------|
| 🔐 회원가입 | 핸드폰 번호 + 닉네임만 (인증 생략) |
| 👑 마스터 권한 | `010-9975-0918` 자동 인식 |
| 🏠 근처/원정 맛집 | 추천/비추 + 별점/가격 |
| 🗳️ 투표방 | 후보 선택 + 참여자 초대 + 실시간 집계 |
| 💬 실시간 채팅 | Socket.IO 기반, 참여자만 |
| 📊 마스터 대시보드 | 통계, 회원 관리, 맛집 CRUD |

## 🛠️ 기술 스택

- **Backend**: Node.js 20 + Express + Socket.IO
- **Database**: PostgreSQL (Render 무료 티어 호환)
- **Frontend**: Vanilla JS + CSS3 (Pretendard + Caveat)
- **Realtime**: WebSocket (Socket.IO)
- **Deployment**: Render.com (무료 티어)

## 🚀 Render 배포 (10분 완료)

### 1️⃣ GitHub 저장소 생성

1. [GitHub.com](https://github.com/new) 접속
2. 새 저장소 만들기: 이름 `muomokuga` (Public 또는 Private)
3. **README/.gitignore 추가 옵션 모두 체크하지 마세요** (충돌 방지)

### 2️⃣ 로컬에서 GitHub로 푸시

```bash
# 압축 해제 후 폴더 이동
cd muomokuga

# Git 초기화 + 푸시
git init
git add .
git commit -m "Initial commit: 뭐먹으까 v1.0"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/muomokuga.git
git push -u origin main
```

### 3️⃣ Render에서 배포 (Blueprint 자동)

1. [Render.com](https://render.com) 가입 (GitHub 로그인 권장)
2. Dashboard → **New +** → **Blueprint** 클릭
3. **Connect Repository** → 방금 만든 `muomokuga` 선택
4. Render가 자동으로 `render.yaml` 인식 → **Apply** 클릭
5. 자동으로 **PostgreSQL DB + Web Service** 2개 생성됨
6. 빌드 완료까지 ~5분 대기 → **URL 클릭**해서 접속! 🎉

### 4️⃣ 배포된 URL로 접속

```
https://muomokuga.onrender.com
```

## 📂 프로젝트 구조

```
muomokuga/
├── server/
│   ├── index.js        # Express + Socket.IO + REST API
│   └── db.js           # PostgreSQL 풀 + 스키마 + 시드
├── public/
│   ├── index.html      # SPA 진입점
│   ├── style.css       # MZ 파스텔 디자인
│   └── app.js          # 11개 화면 클라이언트
├── package.json
├── render.yaml         # Render Blueprint (DB + Web 자동 생성)
├── .env.example
├── .gitignore
└── README.md
```

## 🎨 디자인

- **컬러**: 민트(#B8E6D9) / 라벤더(#C8B6E2) / 피치(#FFCBA4)
- **폰트**: Pretendard(본문) + Caveat(`only NP & LS ✦`)
- **레이아웃**: 480px 모바일 우선

## 📡 API 엔드포인트

### 회원
- `POST /api/login` - 로그인/회원가입
- `GET /api/users` - 회원 목록

### 맛집
- `GET /api/restaurants?category=near|far&userId=xxx`
- `POST /api/restaurants` *(마스터)*
- `DELETE /api/restaurants/:id` *(마스터)*
- `POST /api/restaurants/:id/vote` - 추천/비추

### 투표방
- `GET /api/rooms` / `POST /api/rooms`
- `GET /api/rooms/:id` / `POST /api/rooms/:id/join`
- `POST /api/rooms/:id/vote` / `POST /api/rooms/:id/close`
- `GET /api/rooms/:id/messages`

### 마스터
- `GET /api/admin/stats`

### 헬스체크
- `GET /healthz` - Render 모니터링

## 🔌 Socket.IO 이벤트

| 이벤트 | 방향 | 설명 |
|--------|------|------|
| `join_room` | Client→Server | 채팅방 입장 |
| `chat:send` | Client→Server | 메시지 전송 |
| `chat:message` | Server→Client | 메시지 수신 |
| `chat:system` | Server→Client | 시스템 알림 |
| `room:vote_updated` | Server→Client | 투표 실시간 갱신 |
| `restaurant:voted` | Server→Client | 추천 카운트 갱신 |
| `room:new` | Server→Client | 새 방 알림 |

## 🔐 권한

| 작업 | 일반 | 마스터 |
|------|:----:|:----:|
| 추천/비추 | ✅ | ✅ |
| 투표방 생성 | ✅ | ✅ |
| 채팅 | ✅ | ✅ |
| 맛집 등록/삭제 | ❌ | ✅ |
| 회원 관리 | ❌ | ✅ |

서버에서 **모든 권한 검증** (클라이언트 우회 불가)

## 👑 마스터 계정

- **핸드폰**: `010-9975-0918`
- 로그인 시 자동으로 마스터 권한 부여

## 💻 로컬 개발

```bash
# 1. PostgreSQL 설치 및 DB 생성
createdb muomokuga

# 2. 환경 변수 설정
cp .env.example .env
# .env 파일에서 DATABASE_URL 수정

# 3. 실행
npm install
npm start
# → http://localhost:3000
```

## 💰 Render 무료 티어 안내

| 항목 | 무료 한도 |
|------|----------|
| Web Service | 750시간/월 (24/7 가능) |
| PostgreSQL | 90일 (이후 백업 후 재생성 필요) |
| 슬립 모드 | 15분 미사용 시 (다음 접속 ~30초 지연) |
| 대역폭 | 100GB/월 |

> ⚠️ **PostgreSQL 90일 정책**: 무료 DB는 90일 후 만료됩니다. 그 전에 [Render Dashboard]에서 백업 다운로드 후 새 DB로 마이그레이션 필요.

---

© 2026 뭐먹으까? | *only NP & LS ✦*
