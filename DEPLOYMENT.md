# Deployment Plan

작성일: 2026-06-13
대상 도메인: `marketalpha.kr`, `marketalpha.co.kr`

업데이트: 2026-06-15
권장 실행안: GitHub Pages로 `Company/Site` 정적 사이트를 배포하고, Hosting.kr DNS를 GitHub Pages로 연결한다.

## 권장 방향

초기 홈페이지는 서버 기능이 없는 정적 사이트이므로 정적 호스팅을 사용한다.

권장 후보:

| 방식 | 장점 | 메모 |
|---|---|---|
| Cloudflare Pages | 무료 SSL, 빠른 CDN, DNS 관리와 궁합 좋음 | DNS를 Cloudflare로 옮기면 관리가 편해짐 |
| Vercel | 정적 사이트 배포가 쉬움 | Git 연동 시 편함 |
| GitHub Pages | 가장 단순한 정적 배포 | 저장소 공개 여부와 계정 정책 확인 필요 |
| Hosting.kr 웹호스팅 | 도메인 등록처와 한곳에서 관리 | 월 비용이 생길 수 있음 |

첫 배포는 현재 저장소가 이미 GitHub 원격과 연결되어 있으므로 GitHub Pages가 가장 빠르다.

## DNS 개념

현재 도메인은 Hosting.kr에서 등록되어 있고 기본 네임서버를 사용한다.

배포 방식에 따라 둘 중 하나를 선택한다.

1. Hosting.kr 네임서버를 유지하고 DNS 레코드만 추가한다.
2. Cloudflare 같은 DNS 서비스로 네임서버를 변경한다.

초기에는 GitHub Pages가 안내하는 DNS 값을 그대로 입력한다.

## GitHub Pages 배포

배포 워크플로:

```text
.github/workflows/deploy-site.yml
```

배포 대상:

```text
Company/Site
```

GitHub 저장소에서 해야 할 일:

1. `Settings > Pages`로 이동한다.
2. `Build and deployment`의 Source를 `GitHub Actions`로 설정한다.
3. Custom domain에 `marketalpha.kr`을 입력한다.
4. DNS 반영 후 `Enforce HTTPS`를 켠다. HTTPS 버튼은 DNS 검증 뒤 시간이 조금 걸릴 수 있다.

## Hosting.kr DNS 입력값

기존 Hosting.kr 파킹용 A 레코드는 제거하거나 아래 값으로 교체한다.

`marketalpha.kr` 루트 도메인:

| 타입 | 이름 | 값 |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |

`www.marketalpha.kr`:

| 타입 | 이름 | 값 |
|---|---|---|
| CNAME | `www` | `MSCHO-git.github.io` |

선택 사항: IPv6까지 켜려면 아래 AAAA 레코드를 추가한다.

| 타입 | 이름 | 값 |
|---|---|---|
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |

`marketalpha.co.kr`은 초기에는 Hosting.kr 포워딩 또는 DNS/호스팅 리다이렉트 기능으로 `https://marketalpha.kr`에 연결한다. GitHub Pages는 한 사이트에 대표 커스텀 도메인을 하나만 두는 방식이 단순하므로, 보조 도메인은 등록대행사 포워딩으로 처리하는 편이 운영하기 쉽다.

## 대표 도메인

- 대표: `marketalpha.kr`
- 보조: `marketalpha.co.kr`

`marketalpha.co.kr`은 최종적으로 `https://marketalpha.kr`로 리다이렉트한다.

## 배포 후 확인

1. `https://marketalpha.kr/` 접속
2. `https://marketalpha.kr/legal.html` 접속
3. 모바일 화면 확인
4. footer의 Terms, Privacy, Risk, Refund 링크 확인
5. `https://marketalpha.kr/robots.txt` 접속
6. `https://marketalpha.kr/sitemap.xml` 접속
7. 브라우저 탭 favicon 확인
8. `http://marketalpha.kr`이 `https://marketalpha.kr`로 전환되는지 확인
9. `http://www.marketalpha.kr`이 대표 도메인으로 정리되는지 확인
10. `http://marketalpha.co.kr`이 대표 도메인으로 이동하는지 확인

## 아직 하면 안 되는 것

- 실제 고객 결제를 받는 페이지 공개
- 확정 전 약관을 최종 약관처럼 표시
- 수익 보장, AI 수익, 손실 없음 같은 광고 문구 사용
- 고객 API Secret 또는 증권사 비밀번호를 서버로 받는 구조 추가
