# Study Homepage

데일리20(Daily20) 소개 페이지입니다. `index.html` 한 장으로 된 정적 페이지이며, SUIT 폰트(`SUIT-*.ttf`)와 실제 서비스 화면 이미지(`device-*.png`, `quiz-*.png`, `hanja-real.png`, `quote-real.png`)를 같은 위치에서 불러옵니다.

## 개발

```bash
npm install
npm run dev
```

## 빌드

```bash
npm run build
```

빌드 결과는 `dist/`에 생성됩니다. (이미지·폰트는 `dist/assets/`로 해시 처리되어 복사됩니다.)

## 배포

Cloudflare Workers Builds(`study-homepage`)가 이 저장소의 `main` 브랜치와 연결되어 있어, 푸시하면 자동으로 빌드·배포됩니다.

- 라이브: `https://study-homepage.yoonwooj.workers.dev`
- 로그인 및 2주 무료 체험은 학습 서비스(`https://study.yoonwooj.workers.dev`)로 연결됩니다.

## 참고

- `src/`는 2026-11-27까지 쓰던 이전 React 버전 소스입니다. 현재 페이지는 `index.html`을 직접 수정합니다.
- 이전 버전 백업: 브랜치 `backup/before-daily20`
