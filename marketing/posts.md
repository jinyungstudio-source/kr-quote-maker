# 홍보 문구 모음 (복붙용)

> 원칙: 각 커뮤니티 규칙(자기홍보 허용 게시판/요일)을 먼저 확인하고, 한 커뮤니티당 1회만 게시. 댓글 도배·DM 금지.
> `{URL}` = https://jinyungstudio-source.github.io/kr-quote-maker/

---
## 1. 국문 커뮤니티 (OKKY 사는얘기/프로젝트 자랑, 디스콰이엇, 긱뉴스 Show, 클리앙 직접만든 게시판, 네이버 프리랜서 카페 "정보공유" 게시판)

**제목:** 가입 없이 쓰는 견적서/거래명세서 PDF 생성기 만들었습니다 (3.3% 역산 계산기 포함, 오픈소스)

**본문:**
프리랜서로 일하면서 견적서 낼 때마다 엑셀 양식 칸 맞추고, "실수령 얼마 받으려면 계약금을 얼마로 해야 하지?" 계산하는 게 번거로워서 하나 만들었습니다.

- 견적서 / 거래명세서 / 청구서 → 브라우저 인쇄로 A4 PDF 저장
- 부가세 별도·포함·면세·3.3% 공제 4가지 방식
- 금액 한글 표기(일금 ○○원정) 자동
- **실수령액 → 계약금 역산** (실수령 100만 원 = 계약금 1,034,120원)
- 입력값은 서버 전송 없이 브라우저에만 저장 (HTML 한 장, 소스 공개)

{URL}
소스: https://github.com/jinyungstudio-source/kr-quote-maker

필요한 양식/기능 있으면 댓글로 알려주세요. 반영해 보겠습니다.

---
## 2. GeekNews (news.hada.io) — Show GN

**제목:** Show GN: 가입·서버 없는 한국형 견적서 PDF 생성기 + 3.3% 역산 계산기
**본문(요약형):**
- 정적 HTML 1장, 의존성 0, localStorage만 사용
- 견적서/거래명세서/청구서, 부가세·3.3% 원천징수 처리, 한글 금액 표기
- 실수령액 기준 계약금 역산 (10원 미만 절사 규칙 반영)
- MIT

---
## 3. 영문 (Hacker News Show HN / Reddit r/SideProject / dev.to)

**Title:** Show HN: A zero-backend Korean invoice/quote generator (VAT + 3.3% withholding)

I built a single-file HTML tool for Korean freelancers: quotes, transaction statements and invoices with Korean-style formatting ("일금 ○○원정" amount in Hangul numerals), VAT handling, and the 3.3% freelancer withholding tax — including a reverse calculator (what gross fee do I need to net X?). No sign-up, no server, data stays in localStorage. MIT.
{URL}

---
## 4. 블로그/티스토리/벨로그 SEO 글 (제목 후보)
1. "프리랜서 3.3% 계산법 총정리 + 실수령액 역산 계산기 (2026)"
2. "견적서 양식 무료 다운로드 대신 1분 만에 PDF로 만드는 법"
3. "견적서 vs 거래명세서 vs 청구서, 차이와 작성 예시"
각 글 본문 마지막에 {URL} 링크 1개만.

---
## 5. 외주 제안 문구 (문의가 온 고객 응대용 / 크몽·숨고 프로필 소개)
안녕하세요. 반복되는 사무 작업을 줄이는 **작은 도구**를 빠르게 만들어 드립니다.
실제로 만든 예시: 가입 없이 쓰는 견적서 PDF 생성기 ({URL})
- 엑셀/CSV 정리·변환 자동화 (Python/JS)
- 사내용 웹 계산기, 양식 생성기 (설치 없이 브라우저에서 동작)
- Android 앱 기능 추가·버그 수정
작업 범위를 알려주시면 견적과 일정(보통 2~5일)을 1일 내 회신드립니다.

---
# 실험 2: 2027 급여 계산기 (https://jinyungstudio-source.github.io/kr-pay-calc/)

## 국문 커뮤니티 (알바·자영업 카페, 디스콰이엇, velog) — 1월 1일 전후 게시 권장
**제목:** 2027 최저시급 10,700원 기준 주휴수당·월급·연차·퇴직금 계산기 만들었어요 (무료, 가입 없음)
**본문:**
내년부터 최저시급이 10,700원으로 오르면서 알바 급여 계산을 다시 해야 해서 한 페이지짜리 계산기를 만들었습니다.
- 시급·하루 시간·주 근무일만 넣으면 주휴수당, 주급, 월급 환산
- 입사일만 넣으면 지금까지 생긴 연차와 다음 연차 발생일
- 퇴직금 간편 계산 (상여·연차수당 반영)
입력값은 브라우저 밖으로 나가지 않아요. 틀린 부분 있으면 알려주세요.
https://jinyungstudio-source.github.io/kr-pay-calc/

## 사장님 대상 (자영업 커뮤니티 "정보" 게시판)
**제목:** 2027 주 근무시간별 알바 월급표 정리 (주휴 포함)
본문: Gist 표(https://gist.github.com/jinyungstudio-source/20549b02027a0b9860677597f8c7c8bd)를 그대로 붙이고 마지막 줄에 계산기 링크 1개.
