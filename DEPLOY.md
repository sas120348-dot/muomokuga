# 🚀 Render 배포 가이드 - 뭐먹으까?

10분 안에 인터넷에 영구 배포하는 단계별 가이드입니다.

## 📋 준비물

- ✅ GitHub 계정 (없으면 [github.com](https://github.com) 가입)
- ✅ 이메일 주소 (Render 가입용)
- ✅ 이 ZIP 파일 (`muomokuga-render-ready.zip`)

---

## STEP 1️⃣ : GitHub에 코드 올리기 (3분)

### 1-1. GitHub에서 새 저장소 만들기

1. [https://github.com/new](https://github.com/new) 접속
2. 다음과 같이 입력:
   - **Repository name**: `muomokuga`
   - **Description**: `뭐먹으까? - only NP & LS`
   - **Public** 또는 **Private** 선택 (둘 다 가능)
   - ⚠️ **Initialize this repository** 옵션은 **모두 체크 해제** (README, .gitignore, license 모두 X)
3. **Create repository** 클릭

### 1-2. 로컬에서 코드 푸시

**Mac/Linux 터미널** 또는 **Windows PowerShell**에서:

```bash
# 1. ZIP 압축 풀기
unzip muomokuga-render-ready.zip
cd muomokuga

# 2. Git 초기화
git init
git add .
git commit -m "Initial commit: 뭐먹으까 v1.0"

# 3. GitHub 저장소 연결 (YOUR_USERNAME을 본인 GitHub 아이디로 변경!)
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/muomokuga.git
git push -u origin main
```

> 💡 **Git이 처음이세요?** 
> - Mac: 터미널에서 `git --version` 입력 → 자동 설치 안내 따르기
> - Windows: [git-scm.com](https://git-scm.com/download/win)에서 다운로드
> - GitHub Desktop GUI 사용 가능: [desktop.github.com](https://desktop.github.com)

### 1-3. GitHub에서 확인

브라우저에서 `https://github.com/YOUR_USERNAME/muomokuga` 접속 → 파일들이 보이면 성공! ✅

---

## STEP 2️⃣ : Render 가입 (1분)

1. [https://render.com](https://render.com) 접속
2. **Get Started** 클릭
3. **Sign up with GitHub** 추천 (한 번에 권한 연결됨)
4. 이메일 인증 완료

---

## STEP 3️⃣ : Blueprint로 자동 배포 (5분)

### 3-1. Blueprint 시작

1. Render Dashboard 좌측 메뉴에서 **Blueprints** 클릭  
   (또는 우측 상단 **New +** → **Blueprint**)
2. **New Blueprint Instance** 클릭

### 3-2. GitHub 저장소 연결

1. **Connect a repository** 화면에서
2. 처음이면 **Configure account** 클릭 → GitHub 권한 승인
3. 저장소 목록에서 `muomokuga` 옆 **Connect** 클릭

### 3-3. Blueprint 설정 확인

Render가 자동으로 `render.yaml` 파일을 인식해서 보여줍니다:

```
✅ muomokuga (Web Service - Node)
✅ muomokuga-db (PostgreSQL)
```

- **Blueprint Name**: `muomokuga` (기본값 그대로)
- **Branch**: `main`
- **Apply** 버튼 클릭! 🚀

### 3-4. 배포 진행 상황 확인

화면이 자동으로 Dashboard로 이동하고, 다음이 표시됩니다:

| 항목 | 상태 변화 |
|------|----------|
| 🟡 muomokuga-db | Creating → Available (1-2분) |
| 🟡 muomokuga | Building → Live (3-4분) |

배포 로그를 클릭하면 진행 과정을 실시간으로 볼 수 있어요.

---

## STEP 4️⃣ : 접속 & 테스트 (1분)

### 4-1. URL 확인

배포 완료 후 **muomokuga** 서비스 페이지 상단에:

```
https://muomokuga.onrender.com
```

(이름이 중복되면 `muomokuga-xxxx.onrender.com` 형태로 자동 부여)

### 4-2. 마스터 로그인

URL 접속 → 로그인 화면에서:
- 📱 **핸드폰**: `010-9975-0918`
- 🎀 **닉네임**: `마스터` (또는 본인 이름)
- **시작하기 →** 클릭

토스트 메시지로 **"👑 마스터 권한 감지!"** 가 뜨면 성공! 🎉

### 4-3. 친구들 초대

- 같은 URL을 친구들에게 공유
- 친구들은 본인 핸드폰 번호 + 닉네임으로 가입
- 함께 투표방 만들고 실시간 채팅 가능!

---

## 🎯 배포 후 할 일

### ✅ 할 일 1: 도메인 연결 (선택)

소유한 도메인이 있다면 Render Dashboard → muomokuga 서비스 → **Settings** → **Custom Domains** 에서 연결 가능.

### ✅ 할 일 2: 환경 변수 추가 (선택)

Settings → **Environment** 에서 추가 변수 설정 가능:
- `NODE_ENV=production` (이미 설정됨)
- `DATABASE_URL` (이미 자동 연결됨)

### ✅ 할 일 3: 자동 배포 설정

기본적으로 GitHub `main` 브랜치에 푸시하면 자동 재배포됩니다. 코드 수정 후:

```bash
git add .
git commit -m "기능 추가"
git push
```

→ Render가 자동 감지해서 재배포! 🔄

---

## ⚠️ 주의사항 & FAQ

### Q1. 처음 접속하면 느려요!

**A**: 무료 티어는 15분 미사용 시 슬립 모드로 전환됩니다. 첫 접속 시 ~30초 정도 깨어나는 시간 필요. 이후로는 빠릅니다.

**해결책**: 
- 유료 플랜 업그레이드 ($7/월~)
- 또는 [UptimeRobot](https://uptimerobot.com) 무료로 5분마다 핑 → 슬립 방지

### Q2. PostgreSQL이 90일 후 만료된다고?

**A**: 무료 PostgreSQL은 90일 후 자동 만료됩니다. 그 전에:
1. Render Dashboard → muomokuga-db → **Settings** → **Backups**
2. 백업 다운로드
3. 새 PostgreSQL 생성 후 복원

또는 처음부터 **Supabase 무료 PostgreSQL** (영구 무료) 사용 가능. 그 경우:
- [supabase.com](https://supabase.com) 가입 → New Project → Connection String 복사
- Render의 `DATABASE_URL` 환경변수에 붙여넣기

### Q3. 빌드 실패하면?

**A**: Logs 탭에서 에러 확인. 가장 흔한 원인:
- `package.json`에 `engines` 노드 버전 명시 (`>=18.0.0`) — 이미 설정됨 ✅
- DB 연결 실패 → render.yaml에서 `fromDatabase` 자동 연결 확인

### Q4. 코드 수정 후 다시 배포하려면?

**A**: GitHub에 푸시하면 자동 재배포!

```bash
git add .
git commit -m "메시지"
git push
```

### Q5. 모바일에서 어떻게 보여요?

**A**: 모바일 우선 디자인이라 핸드폰에서 더 예쁘게 보입니다. PC에서는 480px 폭으로 모바일 화면처럼 표시.

---

## 🆘 도움이 필요하면

- **Render 공식 문서**: [render.com/docs](https://render.com/docs)
- **Render Community**: [community.render.com](https://community.render.com)
- **GitHub Issues**: 본인 저장소 Issues 탭

---

## 📊 비용 정리

| 구성 | 비용 |
|------|------|
| GitHub 저장소 | 무료 |
| Render Web Service | 무료 (750시간/월) |
| Render PostgreSQL | 무료 (90일) |
| **합계** | **$0/월** ✅ |

---

🎉 **배포 성공을 축하드립니다!**

문제 있으면 언제든 알려주세요. 

— *only NP & LS ✦*
