# Fintor — LLM 기반 금융 학습 플랫폼

투자를 처음 시작하는 사용자가 **뉴스 읽기 → 모의투자 → 퀴즈**를 반복하며 금융 지식을 쌓도록 돕는 웹 서비스입니다.
가상의 시장 시나리오 안에서 자산을 배분해 보고, 결과를 점수와 AI 평가로 돌려받습니다.

> 조선대학교 캡스톤프로젝트 · 4인 팀 · 2026.03 ~ 2026.06
>
> 현재 배포 서버(AWS EC2)는 운영을 종료했습니다. 실제 동작 모습은 아래 [화면](#화면)에서 볼 수 있습니다.

<br>

## 주요 기능

| 기능 | 내용 |
|---|---|
| 카카오 로그인 · 투자 성향 설문 | 카카오 OAuth 로그인 후 신규 회원은 설문으로 투자 성향을 진단받습니다. |
| 대시보드 | 국내외 주요 지수, 24시간 인기 뉴스, 시뮬레이터 진행 상태, 레벨·경험치를 한 화면에 보여 줍니다. |
| 뉴스 | 네이버 뉴스 검색 API로 기사를 모으고, 본문을 OpenAI API로 분석해 카테고리·호재/악재/중립·산업 태그를 붙입니다. 비슷한 제목은 TF-IDF 유사도로 걸러 냅니다. |
| 모의투자 시뮬레이터 | 시나리오(시즌) 안에서 하루씩 뉴스와 거시 지표를 보고 자산 비중을 정합니다. 시즌이 끝나면 수익률·상황 적응·분산·안정성 점수와 AI 평가를 받습니다. |
| 퀴즈 | 매일 푸는 일일 챌린지와 약 2주 단위 시즌 랭킹이 있는 시즌 챌린지를 제공합니다. |
| 레벨 · 경험치 | 퀴즈와 시뮬레이터 결과에 따라 경험치를 주고, 100 EXP마다 레벨이 오릅니다. |

<br>

## 화면

### 뉴스 — LLM이 붙인 호재/악재/중립과 태그

| 24시간 인기 뉴스 | 뉴스 카드 |
|---|---|
| ![24시간 인기 뉴스](docs/images/news_popular.png) | ![호재·악재와 태그가 붙은 뉴스 카드](docs/images/news_card.png) |

![태그별 뉴스 묶음](docs/images/news_tags.png)

<br>

### 퀴즈 — 일일 챌린지와 시즌 챌린지

| 오늘의 퀴즈 · 시즌 챌린지 | 문제 풀이와 해설 |
|---|---|
| ![오늘의 퀴즈와 시즌 챌린지](docs/images/quiz_season.png) | ![퀴즈 문제 풀이와 해설](docs/images/quiz_question.png) |

<br>

### 모의투자 시뮬레이터 — 하루씩 지표 · 뉴스를 보고 자산 비중 결정

| 시나리오 진행 화면 | 자산 비중 조정 |
|---|---|
| ![시뮬레이터 진행 화면](docs/images/simulator_dashboard.png) | ![포트폴리오 비중 조정](docs/images/simulator_rebalance.png) |

<br>

### 시즌 결과 — 점수 · 순위와 AI 평가

![종합 점수와 순위](docs/images/result_score.png)

![AI 평가: 좋았던 판단과 아쉬운 판단](docs/images/result_llm_review.png)

![AI 평가: 총평](docs/images/result_overall_review.png)

<br>

## LLM 활용

### 뉴스 수집 · 분류 파이프라인 ([`backend/utils/news.py`](backend/utils/news.py))

30분마다 아래 순서로 실행합니다. 비용이 드는 본문 수집과 LLM 호출은 중복을 모두 거른 기사에만 합니다.

1. 키워드마다 네이버 뉴스 검색 API로 최신 15건을 조회
2. 오늘 발행된 기사 · 네이버 경제 섹션 기사만 남김
3. 이미 저장한 링크는 제외
4. 제목 유사도 검사: 문자 2 ~ 3-gram TF-IDF의 코사인 유사도가 0.35 이상인 기존 기사가 있으면 같은 기사로 보고 제외
5. 남은 기사만 본문을 수집(BeautifulSoup)하고, 앞 3,000자를 LLM에 보내 분류
6. 3일이 지난 뉴스는 자동 삭제

**분류 결과(JSON)**: 범주(주식 · ETF · 예적금 · 채권 · 암호화폐 · 원화 · 금 · 기타 중 1개), 감성(호재 · 악재 · 중립 중 1개), 산업 태그, 판단 이유
- 모델: GPT-5.5(추론 강도 low), 출력 형식을 JSON으로 고정
- 지시문 원칙: 본문에 있는 내용만 근거로 판단하고 추측하지 않음, 감성은 개인 투자자 관점의 유불리로 판단, 들어맞는 범주가 없으면 '기타'

<br>

### AI 평가 ([`backend/routers/game.py`](backend/routers/game.py))

시뮬레이터 시즌이 끝나면 시나리오 정보, 일자별 자산 가격 변화, 사용자의 일자별 자산 비중을 LLM에 넘겨 **좋았던 판단 · 아쉬운 판단 · 총평**을 JSON으로 받습니다.
- 자산 이름 · 일자 · 비중(%)을 근거로 들도록 하고, '정답/오답'처럼 채점하는 표현은 쓰지 않도록 지시
- 생성 비용이 커서 처음 만든 평가를 DB에 저장해 두고 다시 사용

<br>

## 점수 · 퀴즈 규칙

**시뮬레이터 점수 (총 100점, [`backend/utils/scoring.py`](backend/utils/scoring.py))** — LLM이 아니라 규칙으로 계산합니다.

| 항목 | 배점 | 보는 것 |
|---|---|---|
| 수익률 | 30 | 시나리오의 기준 수익률 대비 내 수익률 |
| 시나리오 적응 | 30 | 성과가 좋았던 자산 보유, 핵심 사건 대응, 함정 자산 회피 |
| 분산투자 | 20 | 여러 자산에 나눠 담았는지 |
| 안정성 | 20 | 변동성, 급락 구간 방어 |

**퀴즈 출제 ([`backend/db/crud.py`](backend/db/crud.py) `select_weighted_questions`)** — 하루 6문제 중 4문제는 새 문제, 2문제는 가중치가 높은 문제 중에서 복습으로 출제합니다. 틀리면 가중치가 오르고 맞히면 내려갑니다.

<br>

## 아키텍처

```mermaid
flowchart LR
    U[사용자 브라우저] --> FE["Frontend<br/>React + TypeScript (Vite)"]
    FE -- "/api 프록시" --> BE["Backend<br/>FastAPI + SQLAlchemy"]
    BE --> DB[("PostgreSQL<br/>(Supabase)")]
    BE --> KA[Kakao OAuth]
    BE --> OAI["OpenAI API<br/>뉴스 분석 · AI 평가"]
    BE --> NV[Naver 뉴스 검색 API]
    BE --> MK["yfinance · KIS · Finnhub<br/>시장 지수"]
    GA["GitHub Actions<br/>(release 브랜치 push)"] -- SSH --> EC2["AWS EC2<br/>docker compose"]
```

- 백엔드 시작 시 APScheduler가 **시장 지수 5분, 뉴스 30분, 퀴즈 시즌 경험치 지급 1시간** 간격으로 백그라운드 작업을 돌립니다. → [`backend/main.py`](backend/main.py)
- AI 평가는 생성 비용이 커서 처음 생성한 결과를 DB에 저장해 두고 다시 사용합니다.
- 비밀값(API 키, DB 주소)은 모두 환경 변수로 읽고, 배포 서버 접속 정보는 GitHub Secrets로 관리합니다.

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router, Tailwind CSS, Recharts |
| Backend | FastAPI, SQLAlchemy, APScheduler, PyJWT, scikit-learn(TF-IDF), BeautifulSoup(뉴스 본문 수집) |
| Database | PostgreSQL (Supabase) |
| AI · 외부 API | OpenAI API(GPT-5.5), Kakao Login, Naver 뉴스 검색, yfinance, 한국투자증권(KIS) Open API, Finnhub |
| Infra | Docker Compose, AWS EC2, GitHub Actions |

<br>

## 팀 구성과 역할

| 팀원 | 역할 | 주요 작업 |
|---|---|---|
| [kimwonwoo1111](https://github.com/kimwonwoo1111) | PM · 풀스택 | **백엔드**: 24시간 인기 뉴스, 외부 시세 API 호출 제한 대응, 레벨·경험치 산출 로직, 시뮬레이터 평가액 계산, 팀원 브랜치 통합 · **프론트**: 모의투자 시뮬레이터 4개 화면 UI, 공통 요청 함수 `apiCall`, 대시보드·뉴스 화면, 온보딩 · **협업**: 일정 관리, [API 명세서](https://docs.google.com/document/d/1_JoLlr3xXDROh7A50tuofb9pa-6lR53meIGAr-e6uE8/edit) 공동 작성 |
| [ngw12358](https://github.com/ngw12358) | Back-end | 카카오 로그인 백엔드, JWT 인증 의존성, 시뮬레이터 게임 API와 점수 산출·랭킹, 시뮬레이터 화면–API 연동, AI 평가 개편, 퀴즈 백엔드와 시즌 운영(가중치 기반 문제 출제), 뉴스 수집·LLM 분석 파이프라인(이후 OpenAI 전환, TF-IDF 중복 검사), 시뮬레이터 날짜 진행 방식(day_index) 개편, 백엔드 기능별 구조 리팩터링 |
| [dolami12](https://github.com/dolami12) | Back-end · Infra(배포 · CI/CD) | 시뮬레이터 시나리오 데이터, AI 평가 초기 구현, 시장 지수 수집, 레벨 조회 API, 학습 탭, GitHub Actions 자동 배포 |
| [eoqkf](https://github.com/eoqkf) | Front-end | 로그인 화면 배경 영상, 파비콘 |

<br>

## API

API 요청·응답 형식은 [API 명세서(Google Docs)](https://docs.google.com/document/d/1_JoLlr3xXDROh7A50tuofb9pa-6lR53meIGAr-e6uE8/edit)에 정리했습니다. 백엔드를 실행하면 FastAPI가 만드는 문서(`http://localhost:8000/docs`)에서도 전체 엔드포인트를 볼 수 있습니다.

| 영역 | 엔드포인트 | 라우터 |
|---|---|---|
| 인증 | `POST /api/auth/kakao/login`, `POST /api/auth/logout` | [`auth.py`](backend/routers/auth.py) |
| 설문 · 튜토리얼 · 레벨 | `POST /api/survey`, `PATCH /api/v1/users/{user_id}/tour`(튜토리얼 완료 기록), `GET /api/v1/users/{user_id}/level` | [`survey.py`](backend/routers/survey.py) |
| 시장 · 뉴스 | `GET /api/v1/market/indices`, `GET /api/v1/market/news`, `GET /api/v1/market/news/popular`, `POST /api/v1/market/news/{news_id}/view` | [`market.py`](backend/routers/market.py) |
| 시뮬레이터 | `GET /api/game/scenarios`, `POST /api/game/start`, `POST .../allocate`, `POST .../advance-day`, `GET .../score`, `GET .../review` 등 | [`game.py`](backend/routers/game.py) |
| 퀴즈 | `GET /api/quiz/today`, `POST /api/quiz/daily/complete`, `GET /api/quiz/ranking` 등 | [`quiz.py`](backend/routers/quiz.py) |
| 사용자 | `GET /api/user/me`, `PATCH /api/user/nickname`, `DELETE /api/user/me` | [`user.py`](backend/routers/user.py) |

<br>

## 실행 방법

**1. 환경 변수**: 백엔드 값은 저장소 루트의 `.env`, 프론트엔드 값은 `frontend/.env`에 넣습니다(docker compose가 루트 `.env`를 백엔드 컨테이너에만 넘기기 때문입니다). `.env`는 `.gitignore`에 포함되어 있습니다.

| 변수 | 용도 |
|---|---|
| `DATABASE_URL` | PostgreSQL(Supabase) 접속 주소 |
| `JWT_SECRET_KEY` | 로그인 토큰(JWT) 서명 키 (없으면 백엔드가 시작되지 않음) |
| `OPENAI_API_KEY` | 뉴스 분석, AI 평가 |
| `KAKAO_REST_API_KEY`, `KAKAO_CLIENT_SECRET`, `KAKAO_REDIRECT_URI` | 카카오 로그인 (백엔드) |
| `VITE_KAKAO_REST_API_KEY` | 카카오 로그인 (프론트엔드, **`frontend/.env`에 작성**) |
| `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET` | 네이버 뉴스 검색 |
| `KIS_APP_KEY`, `KIS_APP_SECRET`, `KIS_BASE_URL` | 한국투자증권 국내 지수 |
| `FINNHUB_API_KEY` | 해외 시세 |

**2. 실행**

```bash
docker compose up -d --build
```

- 프론트엔드: http://localhost:3000 (Vite 개발 서버가 `/api` 요청을 백엔드로 넘깁니다)
- 백엔드: http://localhost:8000 (API 문서 `/docs`)
- 처음 실행하면 시뮬레이터 시나리오와 퀴즈 문항 시드 데이터가 자동으로 들어갑니다.

<br>

## 프로젝트 구조

```
FINTOR/
├── backend/
│   ├── main.py              # 앱 생성, 라우터 등록, 시드·스케줄러 시작
│   ├── routers/             # auth, survey, market, game, quiz, user
│   ├── db/                  # SQLAlchemy 모델, 스키마, CRUD
│   ├── utils/               # 시장 지수 수집, 뉴스 파이프라인, 시뮬레이터 점수 산출
│   └── seeds/               # 시나리오·퀴즈 초기 데이터
├── frontend/
│   └── src/app/
│       ├── pages/           # 화면 (Dashboard, News, Simulator*, Quiz, Survey ...)
│       ├── components/      # 공통 컴포넌트 (Header, Sidebar, 투어, 레벨업 모달 ...)
│       └── components/ui/   # UI 컴포넌트 라이브러리 (shadcn/ui 기반 생성 코드)
├── docs/images/             # README 화면 이미지
├── docker-compose.yml
└── .github/workflows/deploy.yml   # release 브랜치 → EC2 배포
```
