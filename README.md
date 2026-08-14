# sayujae-link

사유재 앱 다운로드 원링크(스마트 링크). `https://app.sayujae.com` 에서 서비스.

방문자의 기기를 감지해 자동 분기한다:

- **iOS** → App Store (`id6781576319`)
- **Android** → Google Play (`com.sayujae.app`)
- **데스크톱/미상** → 두 스토어 버튼 + 사유재 홈페이지(`sayujae.com`) 안내

외부 서비스 없이 GitHub Pages 정적 호스팅 + 클라이언트 User-Agent 분기.
감지 실패·인앱 브라우저 대비로 수동 스토어 버튼을 항상 노출한다.

## 구성

- `index.html` — 페이지 전체(인라인 CSS/JS, 자기완결형)
- `CNAME` — 커스텀 도메인(`app.sayujae.com`)

인스타그램 프로모션용 단일 링크로 사용.
