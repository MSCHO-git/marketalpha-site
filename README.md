# Market Alpha Intelligence Website

상태: 정적 홈페이지 초안
대표 도메인: `marketalpha.kr`

이 폴더는 Market Alpha Intelligence의 웹사이트 배포 단위다. 배포할 때는 이 폴더 안의 파일과 `assets` 폴더를 함께 올린다.

현재 권장 배포 방식은 GitHub Pages다. `.github/workflows/deploy-site.yml`이 `master` 브랜치에 푸시될 때 `Company/Site` 폴더를 GitHub Pages artifact로 배포한다.

## Local Preview

브라우저 주소창에서 다음 파일을 연다.

```text
file:///C:/MarketAlpha/Company/Site/index.html
```

법무 페이지:

```text
file:///C:/MarketAlpha/Company/Site/legal.html
```

## Files

| 파일 | 용도 |
|---|---|
| `index.html` | 메인 홈페이지 |
| `legal.html` | 약관/개인정보/위험고지/환불정책 자리 |
| `styles.css` | 전체 스타일 |
| `script.js` | 제품 탭 전환 |
| `assets/mai-dashboard-hero.png` | 메인 히어로 이미지 |
| `favicon.svg` | 브라우저 탭 아이콘 |
| `site.webmanifest` | 브라우저 앱 메타 정보 |
| `robots.txt` | 검색엔진 크롤링 기본 설정 |
| `sitemap.xml` | 검색엔진 사이트맵 |
| `CNAME` | GitHub Pages 커스텀 도메인 |
| `.nojekyll` | GitHub Pages Jekyll 처리 비활성화 |

## Deployment Unit

배포 대상은 `Company/Site` 폴더 안의 전체 파일이다.

```text
Company/Site
  index.html
  legal.html
  styles.css
  script.js
  favicon.svg
  robots.txt
  sitemap.xml
  site.webmanifest
  CNAME
  .nojekyll
  assets/
```

## Pre-Launch Checks

1. `marketalpha.kr` DNS를 배포 호스팅으로 연결한다.
2. `marketalpha.co.kr`은 `marketalpha.kr`로 리다이렉트한다.
3. `https://marketalpha.kr/`와 `https://marketalpha.kr/legal.html` 접속을 확인한다.
4. `support@marketalpha.kr`, `privacy@marketalpha.kr`, `billing@marketalpha.kr` 메일을 준비한다.
5. 공개 전 `legal.html`을 최종 약관/개인정보처리방침 문서로 교체한다.
