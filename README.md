# 이수연 포트폴리오

**기획부터 운영까지, 끝까지 만드는 개발자**

B2B 서비스를 설계·개발·배포까지 직접 맡아 온 3년차 풀스택 개발자입니다.
Java·Spring에서 React·Node.js, Python·LangGraph까지 프로젝트에 필요한 스택으로 빠르게 옮겨 실무에 투입돼 왔습니다.

🔗 **포트폴리오 사이트: https://lesoo.github.io**

| 2년 3개월 | 6개 | 3개 |
|:---:|:---:|:---:|
| B2B 풀스택 실무 경험 | 실무 서비스 개발·운영 | 프로젝트 PM (졸업작품, LLM 에이전트 2개) |

## Work Experience

### (주)TNM Tech · Full Stack Developer (2023.01 - 2025.03)

B2B 솔루션 핵심 기능 전담 개발 및 데이터 기반 서비스 고도화

- 신규 기능의 요구사항 분석·기획·설계부터 E2E 개발·배포까지 단독 전담
- SQL 쿼리 로그 모니터링 프로그램을 만들어 5초 이상 걸리는 쿼리를 찾고, 인덱싱·요약 테이블·대용량 데이터 전용 DB·쿼리 튜닝으로 **타임아웃되던 쿼리까지 모두 2초 이내**로 단축
- MySQL 대규모 DB 이관·이중화, Java·SQL 리팩토링으로 시스템 안정성 확보
- Node.js 서비스 모니터링 프로그램 개발·운영
- Microsoft 협력 AI 영상 분석 연구, 데모 개발과 PT

주요 서비스: CCTV 영상 분석 보안·위험 감지 시스템(국내/해외), 냉난방기 스케줄 관리, 매장관리 시스템, AI 영상 분석 데모

## Projects

### Borderless Sellers - 대화형 무역통계 분석 에이전트
2026.09 - 2026.12 · SK Networks Family AI Camp 33기 최종 프로젝트 (5인, **PM**) · [GitHub](https://github.com/20260528-skn-family-ai-33/SKN33-Final-3Team)

관세청 수출입 통계·KOTRA 기사·환율 자료를 자연어로 묻고, 수치가 검증된 답변과 정기 리포트로 받는 서비스

| 유망시장 추천 NDCG@5 | SQL 에이전트 결과 일치 | SQL 재생성 | 금지 SQL 실행 |
|:---:|:---:|:---:|:---:|
| 0.346 → 0.725 | 90% (Holdout 18/20) | 38 → 3회 | 0건 |

<sub>합성 데이터 기준 단일 실행 결과이며, 정답표는 사람 검토 전입니다.</sub>

`Python` `LangGraph` `Chroma` `LightGBM` `scikit-learn` `MySQL(RDS)` `AWS(EC2·RDS·S3)` `Docker` `FastAPI` `OpenAI API` `Redis` `React`

<img src="images/borderless-chat.gif" width="49%" alt="AI 챗봇 시연"> <img src="images/borderless-report.gif" width="49%" alt="리포트 시연">

### 복지 에이전트 (Bokji Agent) - 근거 기반 복지 상담 챗봇
2026.08 - 2026.09 · SK Networks Family AI Camp 33기 3·4차 프로젝트 (팀장, **PM**) · [GitHub](https://github.com/SKN33-3rd-3Team/bokji-agent)

거주지·연령·가구/소득을 대화로 수집해 받을 수 있는 정부 지원 제도와 자격·지원금·중복수급을 공문서·법령 근거와 함께 안내하는 멀티노드 RAG 챗봇

| 평가 질문 | 정책 검색 Recall@5 | 근거 충실도 | LLM 호출 실패율 |
|:---:|:---:|:---:|:---:|
| 350문항 오류 없이 완료 | 0.792 | 0.716 | 0.92% → 0.07% |

<sub>개발(Dev) 질문 세트 기준, Qwen3.5-9B · 2026.09.20 최종 평가</sub>

`Python` `LangGraph` `ChromaDB` `multilingual-e5` `FastAPI` `React` `TypeScript` `MySQL` `AWS(EC2·S3)` `Docker`

<img src="images/bokji-chat.jpg" width="49%" alt="상담 대화 화면"> <img src="images/bokji-result.jpg" width="49%" alt="결과 카드 화면">

### Pilloud - 졸업작품
동양미래대학교 컴퓨터소프트웨어공학과 졸업작품 (**PM**)

3개월 · 4인 · 졸업작품 경진대회 장려상. 의약품 정보와 DUR 주의사항을 확인하고 알러지 성분·복용 약·지병을 등록하는 복약 정보 앱

- PM · 기획 및 설계 · 백엔드 개발
- 의약품 데이터 크롤링, 의약품 검색 기능 개발, API 정의서 작성

`Java` `Spring` `JSP` `MySQL`

## Skills

- **Back-end**: Java, Spring Boot, Spring MVC, Node.js, Express
- **Front-end**: JavaScript (ES6+), React, Next.js, jQuery, HTML/JSP, Tailwind CSS
- **Database**: MySQL (쿼리 튜닝, 스키마 설계, DB 이관·이중화), PostgreSQL, Redis
- **AI · Data**: Python, FastAPI, LangGraph, OpenAI API, Chroma, pandas, scikit-learn, LightGBM
- **Cloud · DevOps**: Azure, Naver Cloud Platform, AWS, Docker, GitHub Actions

## Education

- **SK Networks Family AI Camp 33기** (2026.05 - 2026.12)
- **동양미래대학교 컴퓨터 소프트웨어 공학** (2019 - 2024, 전문학사 3년 + 학사 1년)

## Contact

- 이메일: leso0326@gmail.com
- GitHub: [github.com/lesoo](https://github.com/lesoo)

---

<sub>사이트 템플릿: [Colorlib](https://colorlib.com) (CC BY 3.0) 기반의 [congchu/web-porfolio](https://github.com/congchu/web-porfolio)를 수정해 사용했습니다.</sub>
