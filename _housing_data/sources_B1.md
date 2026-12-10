# B1 부동산 거래·가격: 참고 출처 (1단계)

확인일은 모두 2026-12-10이다.

## 1. 공식 출처 (확인됨)

### 국토교통부 실거래가 (공공데이터포털)
응답 필드는 각 API 상세 페이지 HTML에 들어 있는 Swagger 명세에서 직접 뽑았다(`?format=md` 버전에는 필드 목록이 없다).

| 자료 | URL |
|---|---|
| 아파트 매매 상세 (15126468) | https://www.data.go.kr/data/15126468/openapi.do |
| 아파트 매매 (15126469) | https://www.data.go.kr/data/15126469/openapi.do |
| 연립다세대 매매 (15126467) | https://www.data.go.kr/data/15126467/openapi.do |
| 단독/다가구 매매 (15126465) | https://www.data.go.kr/data/15126465/openapi.do |
| 오피스텔 매매 (15126464) | https://www.data.go.kr/data/15126464/openapi.do |
| 아파트 분양권전매 (15126471) | https://www.data.go.kr/data/15126471/openapi.do |
| 토지 매매 (15126466) | https://www.data.go.kr/data/15126466/openapi.do |
| 상업업무용 매매 (15126463) | https://www.data.go.kr/data/15126463/openapi.do |
| 공장·창고 매매 (15126470) | https://www.data.go.kr/data/15126470/openapi.do |
| 아파트 전월세 (15126474) | https://www.data.go.kr/data/15126474/openapi.do |
| 연립다세대 전월세 (15126473) | https://www.data.go.kr/data/15126473/openapi.do |
| 단독/다가구 전월세 (15126472) | https://www.data.go.kr/data/15126472/openapi.do |
| 오피스텔 전월세 (15126475) | https://www.data.go.kr/data/15126475/openapi.do |
| 실거래가 정보 파일데이터 (3050988) | https://www.data.go.kr/data/3050988/fileData.do |
| 메타데이터 JSON (예시) | https://www.data.go.kr/catalog/15126468/openapi.json |

### 한국부동산원 청약홈 (공공데이터포털 + odcloud Swagger)
| 자료 | URL |
|---|---|
| 분양정보 조회 서비스 (15098547) | https://www.data.go.kr/data/15098547/openapi.do |
| 위 서비스 Swagger | https://infuser.odcloud.kr/api/stages/37000/api-docs |
| 경쟁률·특별공급 신청현황 (15098905) | https://www.data.go.kr/data/15098905/openapi.do |
| 위 서비스 Swagger | https://infuser.odcloud.kr/api/stages/36148/api-docs |
| 신청·당첨자 정보 (15110812) | https://www.data.go.kr/data/15110812/openapi.do |
| 위 서비스 Swagger | https://infuser.odcloud.kr/api/stages/42105/api-docs |
| 청약통장 통계 (15114369) | https://www.data.go.kr/data/15114369/openapi.do |
| APT 분양정보 파일 (15101046) | https://www.data.go.kr/data/15101046/fileData.do |
| APT 주택형별 분양정보 파일 (15101047) | https://www.data.go.kr/data/15101047/fileData.do |
| APT 경쟁률 파일 (15101048) | https://www.data.go.kr/data/15101048/fileData.do |
| 청약 당첨 관련 통계 파일 (15110976): "2020년 2월부터" 제공범위 문구 | https://www.data.go.kr/data/15110976/fileData.do |
| 청약통장 가입현황 파일 (15088657, 15088658) | https://www.data.go.kr/data/15088657/fileData.do |

### LH
| 자료 | URL |
|---|---|
| 분양임대공고별 공급정보 (15056765) | https://www.data.go.kr/data/15056765/openapi.do |
| 분양임대공고별 상세정보 (15057999) | https://www.data.go.kr/data/15057999/openapi.do |

### 서울시
| 자료 | URL |
|---|---|
| 서울시 부동산 전월세가 정보 (OA-21276) | https://data.seoul.go.kr/dataList/OA-21276/S/1/datasetView.do |
| 서울시 부동산 실거래가 정보 (OA-21275) | https://data.seoul.go.kr/dataList/OA-21275/S/1/datasetView.do |
| 서울부동산정보광장 단독/다가구 전월세 화면(갱신요구권·종전보증금 항목) | https://land.seoul.go.kr/land/rent/rentSingleHouse.do |
| 서울특별시 주거실태조사 결과 (15094694) | https://www.data.go.kr/data/15094694/fileData.do |
| 서울시 주거실태조사 마이크로데이터 공모 | https://news.seoul.go.kr/citybuild/archives/524038 |
| 서울시 주거실태조사 통계 설명(공표주기) | https://data.seoul.go.kr/dataList/DT201004K010001/S/2/datasetView.do |
| 분양권 소급공개 보도(2007.6.29) | https://news.seoul.go.kr/citybuild/?p=45298 |

### 주거실태조사
| 자료 | URL |
|---|---|
| MDIS 「2023년 주거실태조사」 마이크로데이터 제공 공지 (2025-02-21) | https://mdis.mods.go.kr/bbs/boardDetail.do?boardId=BBSMSTR_000000000003&postId=BI_00000000000113754&curMenuNo=UI_POR_P9026 |
| 2025년도 주거실태조사 결과 보도자료 (2026-11-17) | https://m.korea.kr/briefing/pressReleaseView.do?newsId=156789623 |
| 국토교통 통계누리 주거실태조사 통계 설명 | https://stat.molit.go.kr/portal/cate/statMetaView.do?hRsId=327 |
| 주거실태조사 기초자료 일반 공개 보도 (2014) | https://www.etoday.co.kr/news/view/973119 |
| 2012년 주거실태조사 연구보고서 부록(조사지침, 표본 3.3만) | https://m.korea.kr/expertWeb/resources/files/data/document_file/2012/2012%EB%85%84%EB%8F%84_%EC%A3%BC%EA%B1%B0%EC%8B%A4%ED%83%9C%EC%A1%B0%EC%82%AC_%EC%97%B0%EA%B5%AC%EB%B3%B4%EA%B3%A0%EC%84%9C%283%29_%EB%B6%80%EB%A1%9D2_%EC%A1%B0%EC%82%AC%EC%A7%80%EC%B9%A8%EC%84%9C.pdf |

### 한국부동산원 통계 (집계 대체자료)
| 자료 | URL |
|---|---|
| 부동산통계 조회 서비스 API (15134761) | https://www.data.go.kr/data/15134761/openapi.do |
| 전국주택가격동향조사(월간) 시계열 (15167008) | https://www.data.go.kr/data/15167008/fileData.do |
| 아파트 거래현황 월별 매입자거주지별 (15143767) | https://www.data.go.kr/data/15143767/fileData.do |
| 주택 거래현황 월별 매입자거주지별 (15068459) | https://www.data.go.kr/data/15068459/fileData.do |
| 아파트매매 거래현황 연도별 매입자연령대별 (15068658) | https://www.data.go.kr/data/15068658/fileData.do |
| 아파트매매 거래현황 월별 행정구역별 (15068511) | https://www.data.go.kr/data/15068511/fileData.do |
| e-나라지표 주택가격동향 | https://www.index.go.kr/unify/idx-info.do?idxCd=1240 |

## 2. 보조 출처 (언론·2차 자료: 공식 문서로 다시 확인 필요)
| 내용 | URL |
|---|---|
| 임대차 신고 갱신계약 정보(신규·갱신, 갱신요구권, 종전임대료) 2021.11.30 서울 시범공개 | https://www.korea.kr/news/policyNewsView.do?newsId=148896928 |
| 임대차 신고 대상(6천만원/30만원), 지역, 갱신 예외 | https://www.lawtimes.co.kr/news/170419 |
| 직거래 여부·중개사 소재지 공개(2021.11.1 계약분부터) | https://economist.co.kr/article/view/ecn202111010043 |
| 실거래가 공개 범위(2006.1~, 분양권 2007.6.29~, 자동수집 금지) — 검색결과 요약으로만 확인 | https://rt.molit.go.kr/pt/info/info.do |
| 전월세 공개 2011.1 확정일자 기반 첫 공개 보도 | https://www.khan.co.kr/article/201102252109445 |
| 주택가격동향조사 표본 48,170호(2025.4 개편) | https://khan.co.kr/article/202610152217015 |
| 매입자거주지별 통계 활용 보도 | https://segye.com/view/20210429518556 |
| 국토연구원 소비자심리조사 표본(2016) | https://newspim.com/news/view/20160224000126 |
| 공공데이터포털 가입 인증 방식(비공식 가이드) | https://wikidocs.net/292158 |
| MDIS 회원가입·본인확인 매뉴얼 | https://mdis.mods.go.kr/data/usrManual_permission.pdf |

## 3. 접근실패 목록
| URL | 상태 | 대체 경로 |
|---|---|---|
| https://rt.molit.go.kr/ (실거래가 공개시스템 전체) | 사이트 방화벽이 자동 접속을 차단함. 응답 페이지 안에 자동화 에이전트에게 다른 경로를 요청하라는 문구가 있었으나 따르지 않음 | 공공데이터포털 API 명세와 검색결과 요약 |
| https://www.molit.go.kr/USR/policyTarget/dtl.jsp?idx=641 (주거실태조사 마이크로데이터 Q&A) | HTTP 503 / 연결 끊김 | 검색결과 요약(공공용·승인용 정의, 주거누리 신청서, 신혼부부 패널 문구) |
| https://www.hnuri.go.kr (주거누리) | 접속 불가(프록시가 호스트에 연결하지 못함) | MDIS 공지 |
| https://stat.molit.go.kr/portal/mic/micListForReq.do (통계누리 마이크로데이터 신청) | 연결 실패 | 검색결과 요약(2022 주택이외의거처주거실태조사 목록 노출) |
| 서울 열린데이터 OpenAPI 샘플(openapi.seoul.go.kr:8088) | 응답 없음 | 데이터셋 페이지 설명 |
| 서울 열린데이터 OA-21276 컬럼 목록 | 동적 로딩이라 정적 HTML에 없음 | 미해결: 파일을 직접 내려받아 확인 필요 |

## 4. 이번 영역 밖이지만 발견한 자료 (다른 영역에서 조사)
| 자료 | 영역 | URL |
|---|---|---|
| 한국부동산원 전국지가변동률조사 마이크로데이터 조회 서비스(표본 특성정보) | B2 | https://www.data.go.kr/data/15121307/openapi.do |
| 한국부동산원 공동주택 단지 식별정보(단지고유번호·PNU·세대수·사용승인일) | B2 | https://www.data.go.kr/data/15106861/fileData.do |
| 한국부동산원 입주예정물량정보 | B2 | https://www.data.go.kr/data/15111714/fileData.do |
| 국토교통부 부동산거래 허가처리 통계정보(읍면동 × 이용목적) | I | https://www.data.go.kr/data/15063942/fileData.do |
| 국토교통부 개발제한구역 고시정보 서비스 | I | https://www.data.go.kr/catalog/15126477/openapi.json |
| 법무부 확정일자 업무편람 | B3 | https://www.data.go.kr/data/15032117/fileData.do |
| 한국부동산원 주택·상가건물 임대차분쟁조정사례집 | B3 | https://www.data.go.kr/data/15158386/fileData.do |
| 주택금융공사 주택금융 실태조사 마이크로데이터(영문 페이지) | B3/F | https://houstat.hf.go.kr/research/portal/compose/surveyMicroEngPage.do |
| 경기도 신규 민간아파트 분양가격 현황 | G | https://www.data.go.kr/data/15056501/openapi.do |
