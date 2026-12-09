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

[💬 무엇을 하나요](#-무엇을-하나요) · [🎬 시연 영상](#-시연-영상) · [🔎 처리 흐름](#-질문-처리-흐름) · [🛠 기술 스택](#-기술-스택) · [📦 저장소](#-저장소) · [👥 팀](#-팀)

</div>

## 💬 무엇을 하나요

- **규정 질문** — 취업규칙·복리후생 규정·관련 법령을 조문 단위로 찾아 근거와 함께 답해요
- **내 정보 조회·계산** — 본인 사번의 연차 잔여, 경조금, 수당 등을 DB에서 조회하고 계산해요 (공식은 코드, 값은 DB)
- **인사팀 모드** — 인사팀 계정은 업무용 질문·도구를 쓸 수 있어요
- **안전장치** — 범위 밖 질문은 안내 문구로 응답, 근거가 없으면 지어내지 않고 거절
- **LLM은 전부 로컬** — 사내 데이터가 외부 API로 나가지 않아요

## 🎬 시연 영상

상황이 다른 임직원 7명이 챗봇에 물어보는 장면이에요. 제목을 누르면 영상이 열리고, 답변을 기다리는 시간은 잘랐어요.

<details open>
<summary><b>1. 3급 · 올해 승진</b> — 징계와 승진 제한을 3턴으로 이어 묻기, 징계재심 청구서 보기</summary>

https://github.com/user-attachments/assets/674456b0-ac8a-4619-aebf-1435e0e80e64

</details>

<details>
<summary><b>2. 4급 · 3살 아들</b> — 직장어린이집·단시간근로, 전환 신청서 보기</summary>

https://github.com/user-attachments/assets/6696e52f-f95c-4020-a16a-8c8fb157562b

</details>

<details>
<summary><b>3. 4급 · 자녀 2명 · 부모 부양</b> — "둘째도 돼?" 이어 묻기, 남은 연차 조회</summary>

https://github.com/user-attachments/assets/d44ef9c0-0e6a-4853-b7a5-d32abf649f5f

</details>

<details>
<summary><b>4. 3급 · 교대근무 · 8월 둘째 출생</b> — 배우자 출산휴가·가족수당 조회, 가족수당 신고서 보기</summary>

https://github.com/user-attachments/assets/1a2d2920-4d30-4615-812e-cf43bcb240b4

</details>

<details>
<summary><b>5. 3급 · 육아휴직 중</b> — 남은 육아휴직·승진 제한, 휴직상황 신고서 보기</summary>

https://github.com/user-attachments/assets/651b8187-a2b1-45c3-9360-f9e32103a175

</details>

<details>
<summary><b>6. 1급 본부장 · 임금피크 1년차</b> — 가족수당·장기재직휴가·퇴직금 청구 서류</summary>

https://github.com/user-attachments/assets/bc8b6b8c-1e42-4386-984d-7bf0436eb5df

</details>

<details>
<summary><b>7. 3급 · 부산 장기 출장 중</b> — "서울이면?" 조건만 바꿔 묻기, 남은 연차 조회</summary>

https://github.com/user-attachments/assets/cce687c4-1489-4070-be26-3088768b717a

</details>

### 🔒 기밀문서 열람 권한

징계·노사 회의록은 담당 업무에 따라 원문, 가린 사본, 차단으로 갈려요.

<details>
<summary><b>1. 징계 담당</b> — 회의록 업로드 → 원문 열람 → 징계 결과 묻기</summary>

https://github.com/user-attachments/assets/78fe1161-e956-4c12-9dd2-95860b6e190d

</details>

<details>
<summary><b>2. 노사 담당</b> — 노사 문서 원문과 이어 묻기, 징계 문서는 조회·업로드 모두 차단</summary>

https://github.com/user-attachments/assets/442be0bc-11ea-488b-b491-6c08485ee891

</details>

<details>
<summary><b>3. 인사팀장 (담당 아님)</b> — 같은 노사 문서가 가려져서 보이고, "담당자인데"라고 말해도 거절</summary>

https://github.com/user-attachments/assets/b3d60635-6ee5-4fb0-b735-3b50cecc13d7

</details>

<details>
<summary><b>4. IT팀 시스템 관리자</b> — 기밀문서는 모두 차단, 규정과 절차는 안내</summary>

https://github.com/user-attachments/assets/5185fb36-5b6a-4251-93e7-36841eaf5c80

</details>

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

## 🧩 LangGraph 구성

로그인 사번으로 정한 role에 따라 임직원·인사팀 의도분류기가 나뉘고, 각자 필요한 모듈로 이어져요. backend `app/graph/build.py` 기준이에요.

<div align="center">
<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/langgraph.svg" alt="role별 LangGraph 모듈 흐름" width="680">
</div>

- **인사팀 집계**(`admin_lookup`)는 인사팀 분류기에서만 가요 (보라 선)
- **attach_docs**는 검색을 거친 규정 답변에만 서식을 붙여요. `retrieve`가 state에 적어 둔 `forms`를 다시 꺼내 써요 (노랑 점선)
- 노드 하나하나는 [backend `docs/pipeline_graph.md`](https://github.com/Jaeyong-s-HR-Chatbot/backend/blob/main/docs/pipeline_graph.md)에 있어요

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
