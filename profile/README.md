<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/banner.svg" alt="누리철도 HR 챗봇" width="100%">

<div align="center">

**사내 규정과 내 인사 정보를 한 번에 묻고 답하는 HR 챗봇**

[주요 기능](#주요-기능) · [시연 영상](#시연-영상) · [동작 방식](#동작-방식) · [기술 스택](#기술-스택) · [저장소](#저장소) · [팀](#팀)

</div>

규정집을 뒤지고, ERP에 로그인하고, 인사팀에 전화하던 일을 질문 한 번으로 줄였어요.

> **질문** 다음 달에 아버지 돌아가시면 휴가 며칠이야? 제 남은 연차도요
>
> **답변 예시** 부모 사망 시 경조휴가는 **5일**이에요 (취업규칙 제26조·별표3). 남은 연차는 **7일**이에요.

휴가 일수는 규정에서, 남은 연차는 로그인한 사람의 인사 DB에서 가져와요. LLM은 직접 운영하는 서버에서만 돌아서 질문과 인사 정보가 외부 AI 서비스로 나가지 않아요.

## 주요 기능

| | 기능 | 설명 |
| :---: | --- | --- |
| 📖 | **규정 질문** | 사내 규정과 법령을 조문 단위로 찾아 근거와 함께 답해요. 근거가 부족하면 지어내지 않고 거절해요 |
| 🙋 | **내 정보 조회** | 연차, 급여, 가족수당, 신청 현황 등을 답해요. 로그인한 본인 것만 볼 수 있어요 |
| 💬 | **이어 묻기** | "둘째도 돼?", "서울이면?"처럼 짧게 물어도 앞 대화를 이어서 이해해요 |
| 📝 | **서식 안내** | 답변에 나온 조문과 연결된 신청서, 제출 서류와 기한을 함께 보여 줘요 |
| 📊 | **인사팀 집계** | "연차 사용률 50% 안 되는 부서는?" 같은 현황 질문에 표로 답해요 |
| 🔒 | **기밀문서** | 징계·노사 회의록을 담당 업무에 따라 원문, 가린 사본, 차단으로 나눠요 |
| 💰 | **퇴직연금 상품 검색** | 금융위원회에 공시된 실제 펀드를 조건에 맞게 찾아 줘요. 추천은 하지 않아요 |

## 시연 영상

상황이 다른 임직원 7명이 챗봇에 물어보는 장면이에요. 제목을 누르면 영상이 열리고, 답변을 기다리는 시간은 잘랐어요.

<details>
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

### 기밀문서 열람 권한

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

## 동작 방식

```mermaid
flowchart LR
    Q["질문"] --> C{"① 의도 분류"}
    C -- "규정" --> S["② 규정 검색<br/>조 검색 → 항 리랭크"]
    C -- "내 정보·집계" --> D["② DB 조회<br/>정해진 SQL"]
    C -- "기밀문서" --> P["② 권한 확인<br/>→ 문서 검색"]
    C -- "범위 밖·남의 정보" --> X["안내·거절"]
    D -. "규정도 필요하면" .-> S
    S --> A["③ 로컬 LLM 답변"]
    D --> A
    P --> A
    A --> V["④ 근거 확인<br/>부족하면 거절"]
```

- **사번과 역할은 로그인 토큰에서만** 가져와요. "나 인사팀이야"라고 말해도 권한이 바뀌지 않아요.
- **SQL은 LLM이 쓰지 않아요.** 미리 정해 둔 조회 중에서 고르기만 해요.
- **조로 찾고 항으로 다시 골라요.** 넓게 찾은 조문을 항·별표로 펼쳐 점수를 매기고, 상위 5개에 준용·예외로 연결된 조문 1개를 더해요.

| 검색 평가 | 결과 |
| --- | ---: |
| 정답 조각이 상위 5개 안에 든 비율 (recall@5, 230문항) | **0.776** |
| 조문 두 개가 필요한 질문에서 둘 다 찾은 비율 (연결 조문 추가 전 0.731) | **0.838** |

<details>
<summary><b>역할별 LangGraph 구성 보기</b></summary>

<br>

<div align="center">
<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/langgraph.svg" alt="역할별 LangGraph 모듈 흐름" width="680">
</div>

</details>

더 자세한 내용은 [파이프라인 노드 설명](https://github.com/Jaeyong-s-HR-Chatbot/backend/blob/main/docs/pipeline_graph.md)과 [검색 단계별 설명](https://github.com/Jaeyong-s-HR-Chatbot/RAG#readme)에 있어요.

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **LLM** | Qwen3.5 (Ollama / vLLM) |
| **파이프라인** | LangGraph · LangChain |
| **검색** | BGE-M3 + BM25(Kiwi 형태소 분석) → RRF → bge-reranker-v2-m3 |
| **백엔드** | Python · FastAPI |
| **프론트엔드** | React 19 · TypeScript · Vite |
| **DB** | PostgreSQL 16 + pgvector |
| **데이터** | 코레일 공개 규정 32건(ALIO) · 법령 13건(법제처) · 가상 임직원 800명 |

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [**backend**](https://github.com/Jaeyong-s-HR-Chatbot/backend) | 챗봇 서버. 의도 분류부터 검색, 답변까지 |
| [**frontend**](https://github.com/Jaeyong-s-HR-Chatbot/frontend) | HR 포털 화면과 챗봇 패널 |
| [**DB**](https://github.com/Jaeyong-s-HR-Chatbot/DB) | 가상 임직원 데이터와 규정·법령 조문 |
| [**RAG**](https://github.com/Jaeyong-s-HR-Chatbot/RAG) | 골든셋과 평가 스크립트 |
| [**experiments**](https://github.com/Jaeyong-s-HR-Chatbot/experiments) | 예전 실험 보관 |

직접 실행해 보려면 backend의 [RUN_LOCAL.md](https://github.com/Jaeyong-s-HR-Chatbot/backend/blob/main/RUN_LOCAL.md)를 보세요.

## 팀

<table>
  <tr>
    <td align="center" width="140"><a href="https://github.com/jakepark0929"><img src="https://avatars.githubusercontent.com/u/335938391?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>jakepark0929</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/jintaehyeon97"><img src="https://avatars.githubusercontent.com/u/315249719?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>jintaehyeon97</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/poohgajoah"><img src="https://avatars.githubusercontent.com/u/220845541?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>poohgajoah</b></sub></a></td>
    <td align="center" width="140"><a href="https://github.com/whfcrq23"><img src="https://avatars.githubusercontent.com/u/128043208?v=4&s=120" width="80" style="border-radius:50%"><br><sub><b>whfcrq23</b></sub></a></td>
  </tr>
</table>

---

<sub>NLP 6기 종합프로젝트 · 누리철도는 가상 회사이고 임직원 정보도 모두 가상이에요. 사내 규정은 코레일 공개 규정을 바탕으로 했고, 법령과 퇴직연금 펀드 정보는 공개 자료예요.</sub>
