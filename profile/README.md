<div align="center">

<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/banner.svg" alt="누리철도 HR 챗봇" width="100%">

</div>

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

<div align="center">

[💬 무엇을 하나요](#-무엇을-하나요) · [🔎 처리 흐름](#-질문-처리-흐름) · [🛠 기술 스택](#-기술-스택) · [📦 저장소](#-저장소) · [👥 팀](#-팀)

</div>

## 💬 무엇을 하나요

- **규정 질문** — 취업규칙·복리후생 규정·관련 법령을 조문 단위로 찾아 근거와 함께 답해요
- **내 정보 조회·계산** — 본인 사번의 연차 잔여, 경조금, 수당 등을 DB에서 조회하고 계산해요 (공식은 코드, 값은 DB)
- **인사팀 모드** — 인사팀 계정은 업무용 질문·도구를 쓸 수 있어요
- **안전장치** — 범위 밖 질문은 안내 문구로 응답, 근거가 없으면 지어내지 않고 거절
- **LLM은 전부 로컬** — 사내 데이터가 외부 API로 나가지 않아요

## 🔎 질문 처리 흐름

```mermaid
flowchart LR
    Q["질문"] --> C{"① 의도 분류<br/>임직원: 규칙 + LLM 보조<br/>인사팀: LLM"}
    C -- "범위 밖·거절" --> E["안내 후 종료"]
    C -- "규정 질문" --> S["② RAG 검색<br/>조 검색 → 항 리랭크"]
    C -- "조회·집계" --> D["DB 조회·집계<br/>본인 사번 / 정해진 SQL"]
    D -.->|"both"| S
    S --> A["③ LLM 답변<br/>+ 근거 조문"]
    D --> A
    A --> V{"④ 근거 확인<br/>부족하면 거절"}
```

> 임직원·인사팀 흐름과 RAG 검색 단계별 상세는 [**RAG 저장소 README**](https://github.com/Jaeyong-s-HR-Chatbot/RAG#질문-처리-파이프라인)에 있어요.

## 🧩 LangGraph 노드 구성

backend의 실제 그래프(`app/graph/build.py`)를 `graph().get_graph().draw_mermaid()`로 뽑고 한글 설명만 붙였어요. 실선은 항상 가는 길, 점선은 조건에 따라 갈리는 길이에요.

```mermaid
graph TD;
	__start__([시작]):::first
	guard("guard<br/>로그용 개인정보 가림")
	classify("classify<br/>의도 분류")
	lookup("lookup<br/>내 정보 조회")
	admin_lookup("admin_lookup<br/>인사팀 집계")
	answer_direct("answer_direct<br/>조회 결과로 답변")
	verify_direct("verify_direct<br/>답변 확인")
	retrieve("retrieve<br/>규정 검색·리랭크")
	calc("calc<br/>계산")
	generate("generate<br/>답변 생성")
	verify("verify<br/>근거 확인")
	search_done("search_done<br/>검색 답변 분기")
	admin_fallback("admin_fallback<br/>인사팀 집계표 대체")
	finish_sensitive("finish_sensitive<br/>민감 질문 상담 안내")
	conf_answer("conf_answer<br/>기밀문서 답변")
	refuse("refuse<br/>근거 없음 거절")
	refuse_no_question("refuse_no_question<br/>질문 없음 안내")
	out_of_scope("out_of_scope<br/>범위 밖 안내")
	attach_docs("attach_docs<br/>서식·체크리스트 첨부")
	mask_response("mask_response<br/>답변 개인정보 가림")
	log("log<br/>대화 로그 저장")
	__end__([끝]):::last
	__start__ --> guard;
	admin_fallback -.-> attach_docs;
	admin_fallback -.-> refuse;
	admin_lookup -.-> answer_direct;
	admin_lookup -.-> retrieve;
	answer_direct --> verify_direct;
	attach_docs --> mask_response;
	calc --> generate;
	classify -.-> admin_lookup;
	classify -.-> answer_direct;
	classify -.-> conf_answer;
	classify -.-> lookup;
	classify -.-> out_of_scope;
	classify -.-> refuse;
	classify -.-> refuse_no_question;
	classify -.-> retrieve;
	conf_answer --> attach_docs;
	finish_sensitive --> attach_docs;
	generate -.-> search_done;
	generate -.-> verify;
	guard --> classify;
	lookup -.-> admin_lookup;
	lookup -.-> answer_direct;
	lookup -.-> retrieve;
	mask_response --> log;
	out_of_scope --> attach_docs;
	refuse --> attach_docs;
	refuse_no_question --> attach_docs;
	retrieve --> calc;
	search_done -.-> admin_fallback;
	search_done -.-> finish_sensitive;
	verify --> search_done;
	verify_direct -.-> attach_docs;
	verify_direct -.-> refuse;
	log --> __end__;
	classDef default fill:#f2f0ff,line-height:1.2
	classDef first fill-opacity:0
	classDef last fill:#bfb6fc
```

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

## 👥 팀

<table>
  <tr>
    <td align="center" width="140"><a href="https://github.com/jakepark0929"><img src="https://avatars.githubusercontent.com/u/335938391?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>jakepark0929</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/jintaehyeon97"><img src="https://avatars.githubusercontent.com/u/315249719?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>jintaehyeon97</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/poohgajoah"><img src="https://avatars.githubusercontent.com/u/220845541?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>poohgajoah</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/whfcrq23"><img src="https://avatars.githubusercontent.com/u/128043208?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>whfcrq23</b></sub></a></td>
  </tr>
</table>

> ⚠️ 모든 인물·수치는 **가상 데이터**예요. 실제 인물·회사와 무관합니다.
