# 변경 내역

## 2026-12-21 — 국내 학회 7건 추가 (사용자 요청)
반도체·물리 중심 국내 개최 학회 확대. 모두 공식 사이트에서 확인(내장 브라우저·WebFetch).
- **KVS Winter 2027** (한국진공학회 제72회 동계) — 2027-01-17~20, 홍천 비발디파크. 초록·사전등록 마감 2026-12-20(연장, 종료). 출처: https://www.kvs.or.kr/board/list.html?code=notice&num=1610
- **QISK 2027** (한국양자정보학회 제4회 정기학술대회) — 2027-02-01~03, 강릉컨벤션센터. 마감 미표기. 출처: https://www.osk.or.kr/content/community/post_view.php?bt=12&post_id=4007
- **OSK Winter 2027** (한국광학회 동계) — 2027-02-16~19, 부산 BEXCO. 초록 2026-12-20(종료), 사전등록 2027-01-25. 출처: https://www.osk.or.kr/
- **KIEEME Summer 2027** (한국전기전자재료학회 하계) — 2027-06-23~25, 강릉컨벤션센터. 마감 미발표. 출처: https://www.kieeme.or.kr/html/?pmode=inputList&smode=view&part=&intAcSeq=370
- **ITC-CSCC 2027** (IEIE 공동주관) — 2027-07-06~09, 파라다이스 호텔 부산. Full paper 2027-03-31. 출처: https://www.itc-cscc2027.org/
- **IMID 2027** (한국정보디스플레이학회) — 2027-08-24~27, 부산 BEXCO. 논문 2027-03-31, Late-news 06-27, 사전등록 07-31. 출처: https://www.imid.or.kr/2027/index.asp
- **ICAE 2027** (한국전기전자재료학회 국제) — 2027-10-12~15, 부산 BEXCO. 초록 2027-03-31, 저자·얼리 등록 06-30. 출처: https://www.icae.kr/

다음 회차 미발표 시리즈(진공 하계, 반도체공학회 하계, 재료학회 춘·추계 등)는 `WATCHLIST.md`에 등록.

## 2026-12-21 — 브라우저 확인 (변경 1건)
클라우드에서 차단된 사이트를 사용자 PC의 내장 브라우저로 확인.
- **SEMICON Korea 2027** — 참관객 사전등록 마감 **2027-02-05** 추가(기간 2026-12-02~2027-02-05, 시각 미표기·KST 가정). 포럼 통보 11/20 기록. 출처: https://semiconkorea.org/en/about/register , https://semiconkorea.org/en/call-presentations
- **NANO KOREA 2027** — 개최일·장소 일치 재확인. 2027 심포지엄 사이트 아직 미개설(초록 마감 미발표). 출처: https://www.nanokorea.or.kr/intro/intro.php
- **MRS Spring 2027 / Fall 2026 / Fall 2027** — mrs.org가 브라우저에서도 HTTP 520(서버 오류)으로 열리지 않아 확인 못 함(기존 값 유지).

## 2026-12-21 — 주간 업데이트 (변경 3건)
**새 회차**
- **DRC 2027** — 신규 추가: 2027-06-20~23, Minneapolis(University of Minnesota). 초록 마감 미발표. 출처: https://deviceresearchconference.org

**값 변경**
- **ISPSD 2027** — 논문 마감 12/16 → **12/23 23:59 (UTC-6)** 연장, 채택 통보 2027-02-15. 출처: https://www.ispsd2027.com
- **QIP 2027** — 포스터 마감 12/4 → **12/7 18:00 UTC** 연장. 출처: https://qipconference.org/2027/call/

**정리**
- DRC 2026, SSDM 2026 삭제 (종료 90일 경과, 최신 회차 존재).

**확인 못 함**: mrs.org(3건)·semiconkorea.org HTTP 403, NANO KOREA 페이지 본문 없음 (기존 값 유지).

## 2026-12-10 — 브라우저 확인 (변경 3건)
클라우드 접속이 차단(403)되던 사이트를 사용자 PC의 내장 브라우저로 확인.
- **ICOS 2027** — 저자·조기등록 마감 2026-12-07 → **2026-12-14** 정정(시간대 미표기, KST 가정). 채택 통보 11/17, 카메라레디 11/30 기록. 출처: https://event.theise.org/icos/
- **NANO KOREA 2027** — 개최일 2027-07-07~09, KINTEX 제1전시장을 공식 사이트에서 확인해 verified를 primary로 변경. 2027 심포지엄 사이트는 미개설(초록 마감 미발표). 출처: https://www.nanokorea.or.kr/intro/intro.php
- **SEMICON Korea 2027** — 일정·장소·초록 마감 일치 확인. 저자 통보 2026-11-06(수정) 기록. 출처: https://semiconkorea.org/en/call-presentations
- **MRS Spring 2027 / Fall 2026 / Fall 2027** — mrs.org가 HTTP 520 오류로 열리지 않아 확인 못 함(기존 값 유지).

## 2026-12-10 — 자동 업데이트 구조 개선
- `status.json` 추가: 매 실행(클라우드·브라우저)마다 확인한 id, 변경된 id, 접속 차단/실패 사이트를 기록
- 브라우저 확인 실행 추가: 클라우드에서 403/503으로 막히는 공식 사이트와 28일 넘게 미확인인 항목을 사용자 PC 브라우저로 확인
- KST 날짜 규칙 수정: `version`/`updatedAt`/`lastChecked`는 KST 기준, 시각은 `TZ=Asia/Seoul date -Iseconds`로 취득 (2026-12-06 → 2026-12-07 정정, 실제 커밋 시각 2026-12-07T08:59:20+09:00)
- 변경 없는 주에도 `status.json`을 커밋해 실행 기록을 남김, `scripts/validate.py`가 status.json과 updatedAt/version 일치까지 검사

## 2026-12-06 — 주간 업데이트 (변경 2건)
**새 회차**
- **SSDM 2027** — 신규 추가: 2027-09-07~10, Grand Cube Osaka(일본). 논문 마감은 CFP PDF에서 확인하지 못해 미기재. 출처: https://ssdm.jp/ , https://ssdm.jp/docs/SSDM2027_CFP.pdf

**값 변경**
- **SPIE AL 2027** — 개최일(2027-02-21~25, San Jose)을 공식 페이지에서 확인해 verified를 primary로 변경. 초록 마감은 여전히 미발표. 출처: https://www.spie.org/conferences-and-exhibitions/advanced-lithography-and-patterning

**참고 (데이터 변경 없음)**
- ISSCC 2027 공식 사이트에 Late Breaking News 마감 2026-12-01 표기가 있으나 시각·시간대 미표기라 추가하지 않음(이미 경과).
- IEDM 2028(2028-12-02~06, Hilton SF) 공지 확인했으나 IEDM 2027이 아직 1년 뒤라 추가 보류.
- ICOS 2027(403), SEMICON Korea·MRS Spring/Fall 2027(403), VLSI(503), NANO Korea, ISPSD 개최일·EDTM/KCS 개최지는 공식 확인 못 해 기존 값 유지.

## 2026-11-22 — 주간 업데이트 (변경 2건)
**값 변경**
- **ISPSD 2027** — 논문 마감 12/16의 시간대를 공식 사이트 표기 "UTC−0600"에 맞춰 정정: `2026-12-16T15:59:00Z`(타이베이 가정) → **`2026-12-17T05:59:00Z`**(12/16 23:59 UTC-6, 시각 미표기라 `timeUnknown`). 출처: https://www.ispsd2027.com
- **AICAS 2027** — 논문 마감 신규 추가: **2027-04-13**(시각·시간대 미표기, 중국 표준시 23:59 가정 → `2027-04-13T15:59:00Z`, `timeUnknown`). 채택 통보 2027-06-13, 최종본 2027-07-23. 출처: https://ieee-cas.org/event/conference/2027-ieee-9th-international-conference-artificial-intelligence-circuits-and , https://easychair.org/cfp/AICAS2027

**참고 (데이터 변경 없음)**
- IEDM 2027, IRPS 2027/2028, VLSI 2027, KCS 2027, QIP 2027, IMW 2027, E-MRS 2027, APS GPS 2027, EDTM 2027은 공식 페이지와 일치(lastChecked 갱신).
- CLEO(공식 페이지 내용 추출 실패; 2차 검색에서 마감 11/23 언급되나 미확인), SEMICON Korea·MRS Spring(403), ICOS(403), KPS 2027, SSDM/DRC/SPIE 2027은 새 공식 정보 없음 — 기존 값 유지.

## 2026-11-15 — 주간 업데이트 (변경 2건)
**값 변경**
- **KCS 2027** — 초록 마감 2026-10-23 → **2026-11-06**로 연장(공식 페이지 "초록 접수 연장 마감"; 시각 미표기라 KST 23:59 가정, `timeUnknown`). 출처: https://www.kcsconference.org/2027/
- **E-MRS Spring 2027** — 초록 마감 신규 추가: 2027-01-20 23:59 파리 시간(= `2027-01-20T22:59:00Z`). 출처: https://www.european-mrs.com/node/3852

**참고 (데이터 변경 없음)**
- IEDM 2027, IRPS 2027/2028, VLSI 2027, ISPSD 2027, QIP 2027, CLEO 2027, IMW 2027, APS GPS 2027은 공식 페이지와 일치.
- EDTM, ICOS, MRS Spring는 접속 차단(403)으로 재확인 못함. SSDM/DRC 2027, SPIE, KPS 2027 등은 새 공식 정보 없음.

## 2026-11-01 — 주간 업데이트 (변경 2건)
**값 변경**
- **EDTM 2027** — 논문 마감 10/15 → **2026-10-30 23:59 JST**(`2026-10-30T14:59:00Z`)로 연장 확정, 마감 등록(이미 경과). 출처: https://attend.ieee.org/edtm-2027/
- **ICOS 2027** — 논문 마감 11/1 → **2026-11-10**(시간대 미표기, KST 가정, `timeUnknown`), 개최 시작일 1/11 → **2027-01-10**(1/10~13). 출처: https://event.theise.org/icos/

**참고 (데이터 변경 없음)**
- IEDM 2027, VLSI 2027, KCS 2027, QIP 2027, APS GPS 2027, IRPS 2027, MRS Fall 2026/2027은 공식 페이지와 일치.
- CLEO, SEMICON Korea 접속 차단(403), KPS 사이트 503으로 재확인 못함(기존 값 유지). ICPS/SSDM/DRC 다음 회차는 확정 정보 없음.

## 2026-10-26 — 주간 업데이트 (변경 2건)
**값 변경**
- **APS Global Physics Summit 2027** — 초록 접수 마감 2026-10-22 → **2026-10-29** 연장 (공식 페이지 "Sept. 9 to Oct. 29, 2026"). 시각·시간대 미표기라 미국 동부 23:59 가정(`2026-10-30T03:59:00Z`, `timeUnknown`). 출처: https://summit.aps.org/about

**주의 (마감 미등록)**
- **EDTM 2027** — 공식 Important Dates에 논문 마감 "October 15th, 2026 (JST)"와 "October 30th, 2026 (JST)"가 병기되어 어느 쪽이 유효한지 불명확. 추정하지 않고 마감은 등록하지 않음, pendingNote에 기록. 출처: https://attend.ieee.org/edtm-2027/

**참고 (데이터 변경 없음)**
- IEDM 2027, IRPS 2027/2028, KCS 2027, ICOS 2027, QIP 2027, ISSCC 2027, VLSI 2027, ISPSD 2027, IMW 2027, E-MRS 2027, AICAS 2027, KPS 2026 가을은 공식 페이지와 일치 확인.
- SEMICON Korea, MRS, CLEO 공식 사이트는 접속 차단(403)으로 재확인하지 못함(기존 값 유지). SPIE, nanoKorea, KPS 2027 봄/가을, ICPS/SSDM/DRC 다음 회차는 새 정보를 찾지 못함.

## 2026-10-19 — 주간 업데이트 (변경 8건)
**값 변경·보강**
- **ICOS 2027** — 논문 마감 2026-10-19 → **2026-11-01** 정정(공식 사이트 기준, 2차 출처 semihub.io 값과 달라 공식 값 사용; 시간대 미표기라 KST 가정, `timeUnknown`). 조기등록 마감 2026-12-07 추가, 개최지 Corona Convention Center 확인, 공식 출처로 전환(`verified: primary`). 출처: https://event.theise.org/icos/
- **CLEO 2027** — 초록·요약 마감 신규 추가: 2026-11-23 23:59 PT(= 2026-11-24T07:59Z). 포스트데드라인 마감은 미발표. 출처: https://cleoconference.org/2027-call-for-papers/
- **EDTM 2027** — 얼리버드 등록 마감 2027-01-31 추가(시간대 미표기, 개최지 JST 가정). 논문 마감은 여전히 "Mid-October, 2026"로만 공지. 출처: https://attend.ieee.org/edtm-2027/
- **ISPSD 2027** — 논문 마감 2026-12-16을 공식 사이트에서 확인(값 변경 없음), 채택 통보 2027-01-29 기록. `verified: primary`로 전환(개최일·장소는 2차 출처 유지). 출처: https://www.ispsd2027.com

**새 회차 추가**
- **IEDM 2027** — 2027-12-04 ~ 12-08, San Francisco (Hilton Union Square). 마감 미발표. 출처: https://ieee-iedm.org/about/future-conferences/
- **IRPS 2028** — 2028-04-23 ~ 04-27, Long Beach (Hyatt Regency Long Beach). 마감 미발표. 출처: https://www.irps.org/future-conferences-3
- **IMW 2027** — 2027-05-09 ~ 05-12, Monterey, California. 마감 미발표. 출처: https://ewh.ieee.org/soc/eds/imw/

**삭제**
- **IMW 2026** — 종료(2026-05-13) 후 90일 경과, 같은 시리즈 최신 회차(IMW 2027) 등록으로 삭제.

**참고 (데이터 변경 없음)**
- IRPS·APS·KCS·SEMICON Korea·MRS Spring·QIP·VLSI·KPS 등 기존 날짜·마감은 공식 페이지와 일치함을 확인.
- SPIE Advanced Lithography는 공식 사이트 접속이 차단되어 재확인하지 못함(2차 출처 값 유지). ICPS·SSDM·DRC는 다음 회차 공지를 찾지 못함.
- MRS Spring 2028은 개최지(Honolulu)만 공지되고 일정이 없어 추가하지 않음.

## 2026-10-13 — 초기 데이터
- 27개 학회 회차 등록 (반도체 소자·회로·재료·물리·양자·뉴로모픽·광학·산업 전시).
- 각 항목의 `sources`에 확인한 출처 URL 기록. 2차 출처만 있는 항목은 `verified: secondary`.
