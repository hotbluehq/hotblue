# hotblue.kr

HotBlue 스튜디오 랜딩 페이지 (정적 사이트).

- `index.html` — 랜딩 (각 앱 "자세히 보기" → 상세 페이지)
- `giruda.html` · `yutmadang.html` · `coinbeat.html` · `guessme.html` · `naeil.html` — 앱별 상세 페이지
- 모든 페이지 인라인 CSS, 외부 의존성은 Google Fonts(Outfit·Hanken Grotesk·Noto Sans KR)뿐
- `assets/` — 앱 아이콘, HotBlue 마크/파비콘, OG 이미지, 앱 스크린샷(기루다 v2 스토어용, 윷마당 스토어용, 리듬케이드, 내일 웹·모바일)
- `coinbeat/support/` · `coinbeat/privacy/` — 리듬케이드(구 코인비트) 고객 지원·개인정보처리방침 (App Store 지원 URL)
- `guessme/support/` · `guessme/privacy/` — 게스미 고객 지원·개인정보처리방침 (스토어 지원 URL, 원본 앱은 `~/hotblue/guess-me`)
- `assets/og*.png` — 공유 미리보기 (사이트 전체 + 앱별)
- `404.html` · `robots.txt` · `sitemap.xml`
- `CNAME` — 커스텀 도메인 `hotblue.kr`
- `.nojekyll` — GitHub Pages Jekyll 처리 비활성화

## 배포
GitHub Pages (`main` 브랜치, 루트) → 커스텀 도메인 `hotblue.kr`.
