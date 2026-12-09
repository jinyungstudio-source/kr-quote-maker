# EXPERIMENT_LOG — 무자본 수익화 실험 #1 (2026-12-08)

## 1. 아이템 선정과 근거
**선정: "무료 견적서·거래명세서 생성기 + 프리랜서 3.3% 계산기" (오픈소스 웹툴) → 외주 유입 퍼널**

| 후보 | 수요(검색/문제) | 0원 제작·배포 | 수익 경로 | 판정 |
|---|---|---|---|---|
| 견적서/3.3% 웹툴 | "견적서 양식", "3.3% 계산기"는 상시 검색되는 실무 키워드. 프리랜서·1인 사업자가 매번 겪는 문제 | GitHub Pages 무료 | 외주 문의 CTA, 후원, 크몽 포트폴리오 | ✅ 채택 |
| 범용 개발자 CLI | 경쟁 과다, 국문 수요 약함 | 가능 | 후원 위주 → 수익화 약함 | ✖ |
| 유료 템플릿 판매 | 수요 있음 | 가능 | 판매 플랫폼 가입·정산 필요 | 2차 단계로 |

수익 구조: **무료 도구(검색 유입·신뢰 확보) → 페이지 하단 "맞춤 제작 외주 문의" CTA → 크몽/숨고 서비스 + GitHub Issues 문의 → 유료 외주.** 사용자의 Android 개발 경력과도 맞물리는 서비스 구성.

※ 외주 계약 확정·가입·정산은 가이드라인상 사람 개입 영역이므로 직접 수주는 하지 않았고, 등록 문안까지 준비함.

## 2. 제작물
| 경로 | 내용 |
|---|---|
| `docs/index.html` | 웹툴 본체 (견적서/거래명세서/청구서, 부가세 4방식, 3.3% 정·역산, 한글금액, PDF/CSV, SEO 메타·FAQ 구조화데이터, 외주 CTA) |
| `README.md` | SEO 키워드 포함 설득형 README |
| `LICENSE` | MIT |
| `marketing/posts.md` | 국문/영문 커뮤니티·블로그 홍보 문구 |
| `marketing/kmong_listing.md` | 크몽·숨고·위시켓 서비스 등록 초안 (패키지/가격/FAQ) |
| `docs/freelancer-3-3-percent-tax.html` | SEO 가이드: 3.3% 계산법 + 실수령액/역산표 |
| `docs/quote-vs-statement-vs-invoice.html` | SEO 가이드: 견적서·거래명세서·청구서 차이/체크리스트 |
| `docs/robots.txt`, `docs/sitemap.xml` | 검색엔진 수집용 |
| `.github/ISSUE_TEMPLATE/inquiry.yml` | 외주 문의 양식 (사이트·README CTA가 여기로 연결) |

검증: 1,500,000원 + 100,000원×3 (부가세 별도) → "일금 일백구십팔만원정 (₩1,980,000)" ✓ / 계약 1,000,000 → 실수령 967,000 ✓ / 실수령 1,000,000 역산 → 1,034,120 ✓

## 3. 배포 주소 (모두 200 응답 확인)
- 웹툴: https://jinyungstudio-source.github.io/kr-quote-maker/ (계산기: `#calc`)
- 가이드: https://jinyungstudio-source.github.io/kr-quote-maker/freelancer-3-3-percent-tax.html
- 가이드: https://jinyungstudio-source.github.io/kr-quote-maker/quote-vs-statement-vs-invoice.html
- 저장소: https://github.com/jinyungstudio-source/kr-quote-maker (토픽 9개, 홈페이지 링크 설정)
- 릴리스(오프라인 HTML): https://github.com/jinyungstudio-source/kr-quote-maker/releases/tag/v1.0.0
- 외주 문의 양식: https://github.com/jinyungstudio-source/kr-quote-maker/issues/new?template=inquiry.yml

## 4. 실행한 마케팅 내역 (2026-12-08)
| 채널 | 실행 내용 | 결과 |
|---|---|---|
| GitHub 저장소 | 공개 저장소, SEO README, 토픽, 설명, 홈페이지 | 완료 |
| GitHub Pages | 본체 + 롱테일 SEO 가이드 2편 + sitemap/robots | 완료 |
| GitHub Release | v1.0.0 오프라인 단일 HTML 배포 | 완료 |
| GitHub 프로필 | `jinyungstudio-source/jinyungstudio-source` 프로필 README 생성 (도구 + 외주 서비스 소개 + 문의 링크) | 완료 |
| GitHub Gist | 3.3% 계산법·역산표 공개 Gist: https://gist.github.com/jinyungstudio-source/ead034a368da302ba8809fec5b508938 | 완료 |
| velog / GeekNews / 디스콰이엇 / OKKY | 내장 브라우저 로그인 상태 확인 → **모두 미로그인**이라 게시 안 함 (계정 연결은 사람 영역) | 미실행: 아래 복붙 문구 사용 |
| 타인 저장소 PR, 댓글, DM | 스팸 방지 원칙에 따라 **하지 않음** | — |

**미실행 채널용 복붙 문구:** `marketing/posts.md` (국문 커뮤니티 / GeekNews / 영문 Show HN·Reddit / 블로그 SEO 제목) · `marketing/kmong_listing.md` (크몽·숨고·위시켓)

## 5. 사용자가 직접 할 일 (5~20분)
1. **[필수] Google Search Console 등록 (무료)**: https://search.google.com/search-console → URL 접두어 `https://jinyungstudio-source.github.io/kr-quote-maker/` → HTML 태그 인증값을 알려주시면 `docs/index.html`에 넣어 드립니다 → 사이트맵 `sitemap.xml` 제출. **네이버 서치어드바이저**(https://searchadvisor.naver.com)도 같은 방식. 국내 검색 유입은 이 단계가 핵심입니다.
2. **크몽 / 숨고 판매자 등록**: `marketing/kmong_listing.md` 그대로 붙여넣기. 정산 계좌·본인인증은 직접 진행해 주세요.
3. **후원 링크 (선택)**: Buy Me a Coffee 또는 토스 후원 링크를 만든 뒤 `docs/index.html`의 `SUPPORT_URL=''`에 넣으면 후원 버튼이 나타납니다. 크몽 서비스 URL은 `CONTACT_URL`에 넣으면 문의 버튼이 그쪽으로 연결됩니다.
4. **커뮤니티 게시 (각 1회)**: velog·GeekNews(Show GN)·디스콰이엇·OKKY에 로그인하고 `marketing/posts.md` 문구로 게시하세요. 로그인해 두시면 다음 세션에서 제가 게시할 수도 있습니다.
5. **프로필 핀 고정**: GitHub 프로필 → Customize your pins → `kr-quote-maker` (API로는 불가)
6. **알림 확인**: 저장소 Watch 상태로 두면 외주 문의 이슈가 메일로 옵니다.

## 6. 다음 액션
- 1주 후 지표 확인: 저장소 Insights → Traffic (방문/유입 경로), Star 수, 문의 이슈 수
- SEO 가이드 확장: "거래명세서 양식", "청구서 양식", "부가세 계산" 롱테일 페이지 추가
- 반응이 있으면 유료 확장: 회사 로고·직인 이미지 삽입, 여러 문서 저장/불러오기, 엑셀(xlsx) 내보내기 → "Pro 템플릿 팩"으로 크몽/Gumroad 판매
- 외주 문의가 오면 `marketing/posts.md`의 외주 제안 문구로 회신하고, 견적은 이 도구로 작성

## 7. 오늘 남긴 질문 (내일 확인)
- 외주 범위에 Android 앱 개발을 계속 넣을지, 가격(5만/15만/30만)이 적정한지
- 연락 채널을 GitHub Issues 외에 이메일/오픈카톡으로도 열지 (공개되는 정보라 직접 결정 필요)

## 참고: 로컬 환경 변경
- winget으로 Git 2.56.1과 GitHub CLI 2.106.1 설치, `gh auth login`(jinyungstudio-source) 및 `gh auth setup-git` 완료

---
# 실험 #2 — 2027 주휴수당·월급·연차·퇴직금 계산기 (2026-12-09)

## 선정 근거
- 2027 최저임금이 **10,700원**으로 확정·고시됨 (2026.8.5 고시, news1·토스플레이스 보도로 확인). 1월 적용 전후로 "2027 최저임금 월급", "주휴수당 계산기" 검색이 급증하는 계절성 키워드 → **12월에 미리 색인되어 있어야** 유입을 받음.
- 대상(알바생·자영업 사장님)이 실험 1(프리랜서)과 겹치지 않아 유입원이 늘어남. 사장님 대상으로 "급여 정산 엑셀 자동화" 외주 CTA 연결.

## 제작물·배포
| 항목 | 위치 |
|---|---|
| 웹툴 | https://jinyungstudio-source.github.io/kr-pay-calc/ (`#al` 연차, `#sv` 퇴직금) |
| 저장소 | https://github.com/jinyungstudio-source/kr-pay-calc (토픽 7개) |
| 로컬 소스 | `exp2-kr-pay-calc/` (별도 git 저장소, 상위 저장소에서는 .gitignore 처리) |
| Gist (월급표) | https://gist.github.com/jinyungstudio-source/20549b02027a0b9860677597f8c7c8bd |

검증: 주40h 월 2,236,300원(고시 월 환산액과 일치) ✓ / 주20h 주휴 42,800원 ✓ / 주12.5h 주휴 없음 ✓ / 입사 3년차 연차 16일, 21년차 25일 상한 ✓ / 퇴직금 1,461일·3개월 6,708,900원 → 8,756,733원 ✓

## 실행한 홍보
- 실험 1 사이트 "더 읽어보기"와 GitHub 프로필 README에 교차 링크 추가 (내부 링크 → 색인 속도↑)
- 월급표 공개 Gist 게시
- 커뮤니티용 복붙 문구: `marketing/posts.md` 하단 "실험 2" (1월 1일 전후 게시 권장)

## 사용자 할 일
- Search Console·네이버 서치어드바이저에 `https://jinyungstudio-source.github.io/kr-pay-calc/`도 등록하고 sitemap 제출 (**12월 중에 해야 1월 검색 성수기에 잡힙니다**)

---
# 지표 스냅샷
| 날짜 | kr-quote-maker 조회/순방문 | Star | 문의 이슈 |
|---|---|---|---|
| 2026-12-09 | 1 / 1 | 0 | 0 |

---
# 실험 아이디어 백로그 (우선순위 순)
1. **연말정산 2027 체크리스트 + 예상 환급 계산기**: 1~2월 검색 성수기. 12월 말까지 배포 목표
2. **종합소득세(5월) 프리랜서 단순경비율 계산기**: 실험 1의 3.3% 이용자와 그대로 연결
3. **엑셀 자동화 샘플 팩 (근무표 → 급여 자동 계산 xlsx)**: 무료 샘플 + 맞춤 제작 외주. 크몽 포트폴리오용
4. **Android 개인정보처리방침/앱 설명 생성기**: 사용자의 Android 경험(기존 privacy 저장소들)과 연결. 1인 앱 개발자 대상
5. 영문 시장: "Korea salary/tax calculator for foreigners" (영문 SEO, 경쟁 적음)

---
# 결정 기록
- 2026-12-09: **비용 0원 유지** (도메인 구입 안 함). 광고 수익은 github.io 대신 티스토리 + 애드센스 경로로 진행. 주력은 외주 수주(크몽·위시켓·숨고 무료 범위).
