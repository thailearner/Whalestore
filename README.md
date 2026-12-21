# Whale Store xoxo คุณวาฬร้านชำ 패턴 학습

GitHub Pages 및 Cloudflare Pages에 바로 배포할 수 있는 정적 PWA 웹앱입니다.

## 파일 구성
- `index.html`: 앱 전체 (커버 이미지 Base64 `HERO_DATA_URI` 내장)
- `manifest.webmanifest`: PWA 설치 정보
- `sw.js`: 오프라인 캐시용 서비스 워커
- `icons/`: 홈 화면 및 파비콘 아이콘 세트 (`192px`, `512px`, `180px`, `32px`)

## 배포 방법
1. 압축을 푼 폴더 안의 모든 파일(`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`)을 GitHub 저장소 루트에 업로드합니다.
2. Cloudflare Pages에서 해당 저장소를 연결하고 Build command는 비워둔 채 Output directory를 `/`로 배포합니다.
