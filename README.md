# 매일 발성 루틴

하루 두 번 하는 발성 연습을 단계별 타이머로 따라 하고, 완료 기록을 남기는 웹앱입니다.

- 휴대폰 브라우저에서 주소를 열고 "홈 화면에 추가"를 하면 앱처럼 쓸 수 있습니다.
- 기록은 Firebase(Firestore, Google 로그인)에 저장되어 기기 사이에 이어지고, 로그인한 본인 계정의 기록만 읽고 쓸 수 있습니다.
- `main` 브랜치에 올리면 GitHub Pages로 자동 배포됩니다.

## 파일

- `index.html`: 앱 전체 (화면, 동작)
- `firebase-config.js`: Firebase 웹 설정값
- `sw.js`: 오프라인 대비와 새 버전 반영
- `manifest.webmanifest`, `icons/`: 홈 화면 설치용 정보와 아이콘
