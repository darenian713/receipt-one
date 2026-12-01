# 영수증 한 장

영수증을 찍으면 산 물건이 냉장·냉동·상온 칸에 자동으로 정리되는, 나만 쓰는 모바일 웹앱입니다.
기획서는 [영수증한장_개요서.md](영수증한장_개요서.md)에 있습니다.

- 서버 없이 `index.html` 한 파일로 동작하고, 데이터는 휴대폰 브라우저(localStorage)에 저장됩니다.
- 영수증 인식과 요리 추천은 Google Gemini API 무료 등급을 쓰며, Google AI Studio에서 받은 키를 앱 설정 화면에 직접 입력합니다. 키는 이 저장소에 들어가지 않습니다.
- GitHub Pages로 배포합니다 (Settings → Pages → Branch: `main` / root).
