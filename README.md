# 모두의 보험상담실 (모두보)

프라임에셋 리워드(242)본부 운영 · 보험 비교 · 무료 상담 커뮤니티 — 뽐뿌형 게시판 시안.

- **배포 주소**: https://ghrtm375-max.github.io/modu-insurance-counsel/
- **원본 파일**: Pickle 작업공간 `downloads/모두의_보험상담실_시안.html` (단일 HTML)
- **배포 방식**: GitHub Pages (레거시 빌드, `gh-pages` 브랜치 root)

## 수정할 때

GitHub Pages는 **`gh-pages` 브랜치**를 바라보고 있습니다.
`index.html`을 고친 뒤에는 `main`과 `gh-pages` **두 브랜치 모두**에 푸시해야 실제 사이트에 반영됩니다.

```
git push origin main main:gh-pages
```

## 남은 작업

- 무료 상담 신청·상담 글쓰기는 아직 브라우저 저장소(localStorage)에만 쌓입니다.
  실제 접수를 받으려면 HTML 안의 `DB_CONFIG.leadsEndpoint` / `postsEndpoint`에
  구글 Apps Script 웹앱 주소를 채워야 합니다.
- 공개 광고로 사용하기 전에 보험 광고 심의(PAMS 심의필) 확인이 필요합니다.
