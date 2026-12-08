# 운동 체크

주간 운동 계획 → 요일 배치 → 오늘 체크 → 통계까지 한 번에 하는 개인용 웹앱입니다.
기록은 사용하는 기기의 브라우저(localStorage)에만 저장됩니다.

## GitHub Pages로 배포
1. GitHub에서 새 저장소를 만듭니다 (예: `workout-check`).
2. 이 폴더 안의 파일 전체(`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`)를 저장소 맨 위에 올립니다.
3. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 두고 Save.
4. 1~2분 뒤 `https://<내아이디>.github.io/workout-check/` 로 열립니다.

## 폰에 앱으로 설치
- **아이폰(Safari)**: 주소 열기 → 공유 버튼 → "홈 화면에 추가"
- **안드로이드(Chrome)**: 주소 열기 → 메뉴(⋮) → "앱 설치" 또는 "홈 화면에 추가"
