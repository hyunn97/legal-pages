# 금연하면 차도 사겠다 법적 고지

이 저장소는 “금연하면 차도 사겠다” 앱의 개인정보처리방침과 이용약관을
GitHub Pages로 게시하기 위한 정적 사이트입니다. 외부 폰트, 분석 도구, 쿠키,
별도 서버 또는 빌드 과정이 필요하지 않습니다.

## 문서 경로

- `quit-smoke-to-buy-car/privacy/index.html`
- `quit-smoke-to-buy-car/terms/index.html`
- `quit-smoke-to-buy-car/account-deletion/index.html`

현재 문서는 **확정 전 초안**입니다. 판매자 표시정보, Firebase 리전·배포 규칙,
Analytics 보유기간, UMP·결제 기능 구현과 공고·시행일을 확정하기 전에는 공개
배포하지 마세요. 초안에는 검색엔진 색인을 막는 `noindex, nofollow`가 설정되어
있습니다.

## 로컬 확인

저장소 루트에서 다음 명령을 실행합니다.

```sh
python3 -m http.server 8080
```

브라우저에서 아래 주소를 확인합니다.

- `http://localhost:8080/quit-smoke-to-buy-car/privacy/`
- `http://localhost:8080/quit-smoke-to-buy-car/terms/`
- `http://localhost:8080/quit-smoke-to-buy-car/account-deletion/`

## GitHub Pages 배포

1. 모든 미확정 항목을 확정하고 두 HTML 문서의 `noindex, nofollow`를 제거합니다.
2. 변경사항을 `main` 브랜치에 커밋하고 GitHub 원격 저장소로 푸시합니다.
3. GitHub 저장소의 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서 **Deploy from a branch**를 선택합니다.
5. Branch를 **main**, 폴더를 **/(root)**로 선택하고 **Save**를 누릅니다.
6. Pages 배포가 끝나면 다음 형식의 주소에서 문서를 확인합니다.

```text
https://<GitHub-사용자명>.github.io/<저장소명>/quit-smoke-to-buy-car/privacy/
https://<GitHub-사용자명>.github.io/<저장소명>/quit-smoke-to-buy-car/terms/
https://<GitHub-사용자명>.github.io/<저장소명>/quit-smoke-to-buy-car/account-deletion/
```

현재 원격 저장소 이름이 `legal-pages`이고 계정이 `hyunn97`인 구성을 그대로
사용하면 예상 주소는 다음과 같습니다.

```text
https://hyunn97.github.io/legal-pages/quit-smoke-to-buy-car/privacy/
https://hyunn97.github.io/legal-pages/quit-smoke-to-buy-car/terms/
https://hyunn97.github.io/legal-pages/quit-smoke-to-buy-car/account-deletion/
```

GitHub Pages 프로젝트 사이트는 보통 `/<저장소명>/` 아래에 게시되므로 HTML과
CSS는 이 경로에서도 동작하도록 상대 경로만 사용합니다.
