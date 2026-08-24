# GitHub Pages로 바로 배포하기 (Netlify 없이)

Netlify를 거치지 않고, GitHub 자체 기능인 **GitHub Pages**로 바로 웹에 올리는 방법입니다.
이 폴더에는 `index.html`(앱 파일)과 `.nojekyll`(GitHub의 자동 처리 기능을 끄는 빈 파일, 그대로 두시면 됩니다)만 있습니다.

## 1. GitHub에 저장소 만들기

1. https://github.com 로그인 → 오른쪽 위 **+** → **New repository**
2. 이름 예: `dot-app` (영문 권장, 이 이름이 나중에 주소에 들어갑니다)
3. Public으로 만들어 주세요 (**GitHub Pages는 무료 계정에서는 Public 저장소만 지원**합니다)
4. **Create repository** 클릭 (다른 옵션 체크 안 해도 됩니다)

## 2. 이 폴더를 저장소에 올리기

Git이 없다면 먼저 https://git-scm.com 에서 설치하세요. 그 다음 이 폴더 안에서 순서대로 실행합니다.
(`your-id`, `dot-app`은 본인 GitHub 아이디/저장소 이름으로 바꿔주세요.)

```
git init
git add .
git commit -m "DOT 앱 최초 배포"
git branch -M main
git remote add origin https://github.com/your-id/dot-app.git
git push -u origin main
```

Git을 처음 쓰신다면 사용자 정보를 한 번만 설정해 주세요.

```
git config --global user.name "본인이름"
git config --global user.email "본인이메일"
```

## 3. GitHub Pages 켜기

1. GitHub에서 방금 만든 저장소로 들어갑니다.
2. 상단 **Settings** 탭 클릭
3. 왼쪽 메뉴에서 **Pages** 클릭
4. **Build and deployment → Source**를 **Deploy from a branch**로 둡니다.
5. **Branch**에서 `main`을 선택하고, 폴더는 `/ (root)`로 둔 뒤 **Save** 클릭
6. 1분 정도 기다리면 같은 화면 위쪽에 초록색으로

   `Your site is live at https://your-id.github.io/dot-app/`

   같은 주소가 뜹니다. 이 주소가 앱 주소입니다.

## 4. 앞으로 수정할 때

`index.html`을 수정한 뒤 아래 세 줄만 실행하면 1분 안에 자동으로 다시 배포됩니다.

```
git add .
git commit -m "수정 내용"
git push
```

## 참고

- GitHub Pages는 **https 주소를 자동으로 제공**해서, 이전에 로컬 서버에서 필요했던 보안 인증서 경고 없이
  카메라(DOT 스캔) 기능을 바로 쓸 수 있습니다.
- Netlify에서 겪으신 "Unauthorized / 로그인 요구" 같은 접근 제한 문제는 GitHub Pages에는 없습니다 —
  Public 저장소로 만들면 주소만 알면 로그인 없이 누구나 바로 열립니다.
- 다만 `dot-server.js`(같은 Wi-Fi 동기화용 로컬 서버)는 여기에는 포함하지 않았습니다. GitHub Pages도
  정적 파일만 올려두는 곳이라 항상 켜져 있어야 하는 서버 프로그램은 돌릴 수 없기 때문입니다.
  폰↔노트북 동기화는 기존처럼 노트북에서 `DOT-서버-시작.bat`를 켜두는 방식(Method A)이나
  Supabase(Method B)를 그대로 쓰시면 됩니다. GitHub Pages는 앱 화면 자체를 인터넷 어디서나
  열 수 있게 해주는 용도예요.
