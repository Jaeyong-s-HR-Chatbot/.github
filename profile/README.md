<div align="center">

# 🚆 누리철도 HR 챗봇

**사내 규정과 내 인사 정보를 한 번에 묻고 답하는 HR 챗봇**

"다음 달에 아버지 돌아가시면 휴가 며칠이야? 제 남은 연차도요"
→ *"부모 사망 시 경조휴가 5일이에요 (취업규칙 제26조·별표3). 남은 연차는 7일이에요."* + 근거 조문

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?logo=langchain&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?logo=react&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![BGE-M3](https://img.shields.io/badge/Embedding-BGE--M3-FFD21E?logo=huggingface&logoColor=black)
![Local LLM](https://img.shields.io/badge/LLM-Local_only-black)

</div>

---

## 💬 무엇을 하나요

- **규정 질문** — 취업규칙·복리후생 규정·관련 법령을 조문 단위로 찾아 근거와 함께 답해요
- **내 정보 조회·계산** — 본인 사번의 연차 잔여, 경조금, 수당 등을 DB에서 조회하고 계산해요 (공식은 코드, 값은 DB)
- **인사팀 모드** — 인사팀 계정은 업무용 질문·도구를 쓸 수 있어요
- **안전장치** — 범위 밖 질문은 안내 문구로 응답, 근거가 없으면 지어내지 않고 거절
- **LLM은 전부 로컬** — 사내 데이터가 외부 API로 나가지 않아요

## 🔎 질문 처리 흐름

LangGraph `StateGraph` 하나에서 역할(로그인 토큰)에 따라 분류 방식과 갈 수 있는 길이 달라져요.

### 👤 임직원 (employee)

> 예: "다음 달에 아버지 돌아가시면 휴가 며칠이야? 제 남은 연차도요"

```mermaid
flowchart TD
    Q["질문"] --> C{"① 의도 분류<br/>규칙 먼저 · rule / 범위 밖이면 LLM 보조"}
    C -- "rule · 규정" --> RAG["② RAG 검색<br/>(아래 상세)"]
    C -- "both · 규정 + 내 정보" --> L1["본인 DB 조회<br/>연차 잔여 등"] --> RAG
    C -- "lookup · 내 정보만" --> L2["본인 DB 조회"] --> G2["답변"]
    C -- "sensitive · 고충·피해" --> RAG
    C -- "refuse · 남의 정보" --> X1["거절 안내"]
    C -- "out_of_scope · 인사 무관" --> X2["범위 밖 안내"]
    RAG --> K["계산 함수<br/>공식은 코드, 값은 DB"] --> G["③ LLM 답변<br/>조문 인용"]
    G --> V{"④ 근거 확인<br/>리랭커 점수"}
    V -- "통과" --> F["답변 + 근거 조문<br/>+ 관련 별지 서식"]
    V -- "근거 부족" --> X3["지어내지 않고 거절"]
    V -.->|"sensitive"| S["답변 + 상담·신고 창구 안내"]
```

### 🧑‍💼 인사팀 (hr_admin)

> 예: "올해 연차 사용률 50% 안 되는 부서 어디야? 촉진 통보는 언제까지 해야 돼?"

```mermaid
flowchart TD
    Q["질문 + 역할<br/>역할은 토큰에서, 질문으로 판단 안 함"] --> C{"① 의도·도구 분류<br/>LLM이 의도 + 집계 도구 + 파라미터"}
    C -- "rule · 규정" --> RAG["② RAG 검색<br/>(아래 상세)"]
    C -- "data · 현황" --> T1["집계 도구<br/>정해진 SQL만, LLM은 SQL 안 씀"] --> G2["답변 + 집계 표"]
    C -- "both · 현황 + 규정" --> T2["집계 도구"] --> RAG
    C -- "lookup · 본인 정보" --> L["본인 DB 조회<br/>(임직원과 같음)"]
    C -- "out_of_scope / unavailable" --> X["범위 밖 · DB에 없는 데이터 안내"]
    RAG --> G["③ LLM 답변<br/>표 + 조문 인용"]
    G --> V{"④ 근거 확인"}
    V -- "통과" --> F["표 + 근거 조문"]
    V -- "규정 근거 없음" --> F2["집계 표만 답함<br/>(현황 질문은 규정 없이도 OK)"]
```

| | 임직원 | 인사팀 |
| --- | --- | --- |
| 의도 분류 | 규칙 먼저, 애매할 때만 LLM | 의도·도구·파라미터 전부 LLM |
| 남의 정보 | 거절 | 업무용 **부서·직원 집계** 허용 (주민번호·계좌·주소 테이블은 안 읽음) |
| 데이터 조회 | 본인 사번만 | 집계 도구(정해진 SQL) |
| 근거 없을 때 | 거절 | 집계 표만이라도 답함 |
| 로그 | 대화 기록 | 도구 이름만 (명단 값은 안 남김) |

### 🔍 RAG 검색 상세 (두 역할 공통)

```mermaid
flowchart LR
    Q["질문"] --> T["LLM 규정 용어 추출<br/>+ 용어집 보강"]
    T --> B["BM25<br/>Kiwi 형태소"]
    Q --> D["Dense<br/>BGE-M3"]
    B --> R["RRF<br/>조 단위 후보 40"]
    D --> R
    R --> E["펼치기<br/>조 → 항 · 별표 · 서식<br/>+ 인용·준용·예외 조"]
    E --> K["리랭크<br/>bge-reranker-v2-m3<br/>(질문 점수 + 용어 점수) / 2"]
    K --> S["6자리 선정<br/>상위 5 + 연결 조 1<br/>(법령은 2개까지)"]
    S --> O["조마다 항 1,200자<br/>→ LLM 근거"]
```

| 단계 | 핵심 |
| --- | --- |
| 1차 검색 | **조(條) 단위**로 찾아요. 항 하나만 보면 문맥이 끊기는 문제를 줄임 |
| 펼치기 | 찾은 조를 **항·별표·서식**으로 펼치고, 그 조가 따르는·준용하는·예외로 두는 조도 한 단계 같이 가져옴 (멀티홉 질문 대응) |
| 리랭크 | **항 단위**로 다시 채점, 조 점수 = 가장 높은 항 점수. LLM이 뽑은 규정 용어로 한 번 더 채점해 평균 |
| 자리 | 상위 5개 + 연결 조 1개. 내부 규정 우선, 법령은 2개까지 |
| 성능 | 임직원 골든셋 230문항 정답 조각 **recall@5 0.776**, 멀티홉 두 홉 다 맞힘 0.731 → **0.838** (연결 자리 추가 후) |

## 🛠 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **파이프라인** | LangGraph `StateGraph` (분류 → 검색 → 리랭크 → 답변 노드), LangChain (`ChatOpenAI`로 OpenAI 호환 서버 호출) |
| **LLM** | Qwen3.5 — 로컬 Ollama / vLLM으로 서빙, 외부 API 없음 |
| **검색** | Dense: `BAAI/bge-m3` · Sparse: BM25 + Kiwi(kiwipiepy) 형태소 분석 · RRF로 합침 |
| **리랭크** | `BAAI/bge-reranker-v2-m3` (sentence-transformers CrossEncoder), 조 검색 → 항 단위 리랭크 |
| **백엔드** | FastAPI · Uvicorn · Pydantic · PyJWT (역할은 토큰에서) · psycopg |
| **프론트엔드** | React 19 · TypeScript · Vite |
| **DB** | PostgreSQL 16 + pgvector · Docker Compose / pgserver · 스키마 `erp` → `hr`(커넥터 동기화) · `rag` · `pension` |
| **데이터** | ALIO 코레일 규정 32건 + 법제처 Open API 법령 13건 → 조·항 단위 조각 · 가상 임직원 800명 |
| **실험·평가** | Google Colab GPU · 단계별 골든셋 (검색 recall@k, 의도 분류, 답변) |

## 📦 저장소

| 저장소 | 내용 |
| --- | --- |
| [**backend**](https://github.com/Jaeyong-s-HR-Chatbot/backend) | FastAPI 서버 · 분류 → 검색 → 리랭크 → 답변 파이프라인 |
| [**frontend**](https://github.com/Jaeyong-s-HR-Chatbot/frontend) | React 19 + Vite HR 포털 · 임직원/인사팀 화면 + 챗봇 패널 |
| [**DB**](https://github.com/Jaeyong-s-HR-Chatbot/DB) | 가상 임직원 800명 데이터 · ERP 커넥터 · 규정·법령 조문 임베딩 (PostgreSQL + pgvector) |
| [**RAG**](https://github.com/Jaeyong-s-HR-Chatbot/RAG) | 단계별 골든셋과 평가 스크립트 |
| [**experiments**](https://github.com/Jaeyong-s-HR-Chatbot/experiments) | 예전 RAG 코드·실험 노트북 보관 |

> ⚠️ 모든 인물·수치는 **가상 데이터**예요. 실제 인물·회사와 무관합니다.
