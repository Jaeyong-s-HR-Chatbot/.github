<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/banner.svg" alt="누리철도 HR 챗봇" width="100%">

<div align="center">

### 규정은 근거 조문과 함께, 내 정보는 정확하게, 기밀은 권한만큼만

![LangGraph](https://img.shields.io/badge/LangGraph-22304a?logo=langchain&logoColor=white)
![Qwen3.5](https://img.shields.io/badge/Qwen3.5-로컬_LLM-22304a)
![FastAPI](https://img.shields.io/badge/FastAPI-22304a?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-22304a?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-22304a?logo=postgresql&logoColor=white)

[소개](#소개) · [주요 기능](#주요-기능) · [시연 영상](#시연-영상) · [질문 처리](#질문-처리-파이프라인) · [규정 검색](#규정-검색-파이프라인) · [기밀문서](#기밀문서-파이프라인) · [저장소](#저장소) · [팀](#팀)

</div>

## 소개

"아버지가 돌아가시면 휴가가 며칠이지? 내 연차는 얼마나 남았지?"

직원이 이 답을 얻으려면 규정집에서 조문을 찾고, 별표를 확인하고, ERP에서 연차를 따로 조회해야 해요. 인사팀은 같은 질문에 매번 다시 답하고요.

**누리철도 HR 챗봇**은 임직원 800명 규모의 가상 철도회사를 위한 인사 챗봇이에요. 규정 검색과 인사 DB 조회를 한 대화로 묶었어요.

> 🙋 다음 달에 아버지 돌아가시면 휴가 며칠이야? 제 남은 연차도요
>
> 🚆 부모 사망 시 경조휴가는 **5일**이에요 (취업규칙 제26조·별표3). 남은 연차는 **7일**이에요. *(답변 예시)*

인사 업무에 쓰려면 그럴듯한 답보다 **믿을 수 있는 답**이 먼저라서, 네 가지를 지켰어요.

| 원칙 | 어떻게 지키나요 |
| --- | --- |
| **지어내지 않아요** | 찾은 조문의 관련도가 기준보다 낮으면 답하지 않고 거절해요 |
| **LLM에 SQL을 맡기지 않아요** | 미리 만든 조회 도구 중에서 고르기만 하고, 값은 DB에서 가져와요 |
| **말로는 권한이 바뀌지 않아요** | 사번과 역할은 로그인 정보로만 확인해요. "나 인사팀이야"라고 해도 그대로예요 |
| **데이터를 밖으로 보내지 않아요** | LLM을 직접 운영해서 질문과 인사 정보가 외부 AI 서비스로 나가지 않아요 |

## 주요 기능

**👤 임직원**

| 기능 | 이렇게 물어보세요 |
| --- | --- |
| **규정 질문** · 근거 조문과 함께 답변 | "육아휴직은 몇 년까지 쓸 수 있어?" |
| **내 정보 조회** · 연차, 급여, 가족수당, 신청 현황 | "나 연차 며칠 남았어?" |
| **이어 묻기** · 앞 대화를 이어서 이해 | "둘째도 돼?" "서울이면?" |
| **서식 안내** · 신청서, 제출 서류, 기한 | "가족수당 신청하려면 뭐 내야 해?" |
| **퇴직연금 상품 검색** · 금융위원회 공시 펀드 | "1년 수익률 높은 펀드 보여줘" |

**🧑‍💼 인사팀**

| 기능 | 이렇게 물어보세요 |
| --- | --- |
| **현황 집계** · 표로 답변 | "연차 사용률 50% 안 되는 부서는?" |
| **집계 + 규정** · 현황과 근거를 한 번에 | "그 부서들, 촉진 통보는 언제까지 해야 돼?" |
| **기밀문서** · 담당 업무에 따라 열람 | "지난 노사협의회에서 뭐가 합의됐어?" |
| **대화 로그** · 근거를 못 찾은 질문을 모아 규정 보완 | 관리 화면에서 확인 |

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

## 질문 처리 파이프라인

질문이 들어오면 먼저 **무엇을 봐야 답할 수 있는지** 나눠요. 규정, 내 정보, 인사팀 집계, 기밀문서가 각각 다른 길로 가고, 규정과 내 정보가 모두 필요한 질문은 두 길을 다 거쳐요.

```mermaid
flowchart TD
    Q["질문 + 로그인 역할"] --> M["앞 대화 이어받기<br/>짧은 후속 질문도 이해"]
    M --> C{"의도 분류<br/>임직원: 규칙 → LLM 보완<br/>인사팀: LLM"}
    C -- "내 정보 · 집계" --> D["DB 조회<br/>정해진 SQL"]
    C -- "규정" --> R["규정 검색"]
    C -- "기밀문서" --> P["기밀문서 파이프라인"]
    C -- "남의 정보 · 범위 밖" --> X["거절 · 안내"]
    D -. "규정도 필요하면" .-> R
    D --> A["로컬 LLM 답변"]
    R --> A
    P -- "권한에 맞게" --> F
    A --> V{"근거가 충분한가?"}
    V -- "예" --> F["답변 + 근거 조문 + 서식"]
    V -- "아니요" --> X
    classDef llm fill:#ffc93d,stroke:#b98a00,color:#22304a
    classDef db fill:#bfe8fb,stroke:#3f8fb5,color:#22304a
    classDef stop fill:#f6d5d2,stroke:#b5524a,color:#22304a
    classDef done fill:#c9efd9,stroke:#2f9e63,color:#22304a
    class C,A llm
    class D,R,P db
    class X stop
    class F done
```

괴롭힘이나 성희롱처럼 민감한 고민에는 규정에 근거해 답하고 **상담 창구**를 함께 안내해요.

<details>
<summary><b>역할별 LangGraph 구성 보기</b></summary>

<br>

<div align="center">
<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/langgraph.svg" alt="역할별 LangGraph 모듈 흐름" width="680">
</div>

노드별 설명은 [backend의 파이프라인 문서](https://github.com/Jaeyong-s-HR-Chatbot/backend/blob/main/docs/pipeline_graph.md)에 있어요.

</details>

## 규정 검색 파이프라인

규정은 **조 단위로 찾고 항 단위로 다시 골라요.** 처음부터 항으로 쪼개 찾으면 앞뒤 문맥이 끊기고, 조 전체를 쓰면 필요 없는 내용까지 섞이기 때문이에요.

```mermaid
flowchart TD
    Q["질문"] --> T["LLM이 규정 용어 추출<br/>일상어 → 규정에 쓰인 말"]
    T --> B["키워드 검색<br/>BM25 + Kiwi"]
    Q --> D["의미 검색<br/>BGE-M3"]
    B --> R["순위 합치기<br/>RRF · 조 단위 후보 40개"]
    D --> R
    R --> E["펼치기<br/>항 · 별표 · 준용 · 예외 조문"]
    E --> K["리랭크<br/>bge-reranker-v2-m3"]
    K --> S["상위 조문 5개<br/>+ 연결된 조문 1개"]
    classDef llm fill:#ffc93d,stroke:#b98a00,color:#22304a
    classDef db fill:#bfe8fb,stroke:#3f8fb5,color:#22304a
    classDef stop fill:#f6d5d2,stroke:#b5524a,color:#22304a
    classDef done fill:#c9efd9,stroke:#2f9e63,color:#22304a
    class T,K llm
    class B,D,R,E db
    class S done
```

조문은 "제○조를 준용한다"처럼 서로 이어져 있어요. 그래서 마지막 한 자리는 **연결된 조문**에 줬고, 조문 두 개를 함께 봐야 하는 질문에서 효과가 컸어요.

| 평가 | 결과 |
| --- | --- |
| 정답 조각이 상위 5개에 든 비율 (recall@5, 230문항) | **0.776** |
| 조문 두 개가 모두 필요한 질문에서 둘 다 찾은 비율 | 0.731 → **0.838** (연결된 조문 추가 후) |

## 기밀문서 파이프라인

징계·노사 회의록은 같은 문서라도 **누가 보느냐에 따라 보이는 내용이 달라야** 해요. 그래서 일반 규정과 저장소를 나누고, 올릴 때 한 번, 물어볼 때 한 번 보호해요.

### 1. 올릴 때: 원문과 가린 사본을 나눠 저장

```mermaid
flowchart TD
    U["회의록 · 녹취록 PDF"] --> S["조각내기<br/>회의록: 항목별<br/>녹취록: 발언별"]
    S --> N["개인정보 찾기<br/>NER 모델 + 규칙<br/>이름 · 생년월일 · 사번<br/>건강 · 노조 활동"]
    S --> I["기밀 발언 찾기<br/>NLI 모델"]
    N --> M[("가린 사본<br/>검색에 사용")]
    I --> M
    S --> O[("원문<br/>권한이 있을 때만 사용")]
    classDef llm fill:#ffc93d,stroke:#b98a00,color:#22304a
    classDef db fill:#bfe8fb,stroke:#3f8fb5,color:#22304a
    classDef stop fill:#f6d5d2,stroke:#b5524a,color:#22304a
    classDef done fill:#c9efd9,stroke:#2f9e63,color:#22304a
    class N,I llm
    class M,O db
```

- 이름을 가려도 **부서와 직급만으로 누구인지 드러나면** 함께 가려요. 그 부서에 해당 직급이 1~2명뿐일 때예요.
- 건강 문제나 노조 활동이 담긴 조각은 검색용 사본에서 통째로 가려요.
- NLI가 기밀로 본 발언은 가린 사본으로 보는 사람의 검색 결과에 나오지 않아요.

### 2. 물어볼 때: 권한을 먼저 확인하고 검색

```mermaid
flowchart TD
    Q["질문"] --> G{"회의록을 봐야<br/>답할 수 있나?"}
    G -- "아니요 · 절차나 규정 질문" --> R["일반 규정 검색"]
    G -- "예" --> A{"로그인 계정의 권한"}
    A -- "담당자 · 참석 위원" --> F["원문"]
    A -- "징계 대상자 본인" --> B["정해진 항목만"]
    A -- "그 밖의 직원<br/>노사 문서" --> M["가린 사본"]
    A -- "권한 없음" --> X["차단"]
    F --> S["허용된 조각만 검색"]
    B --> S
    M --> S
    S --> L["로컬 LLM 답변<br/>가린 값은 답변에서 한 번 더 확인"]
    L --> V["답변 + 권한에 맞는 문서 보기"]
    classDef llm fill:#ffc93d,stroke:#b98a00,color:#22304a
    classDef db fill:#bfe8fb,stroke:#3f8fb5,color:#22304a
    classDef stop fill:#f6d5d2,stroke:#b5524a,color:#22304a
    classDef done fill:#c9efd9,stroke:#2f9e63,color:#22304a
    class G,L llm
    class F,B,M,S,R db
    class X stop
    class V done
```

| 누가 | 무엇을 볼 수 있나요 |
| --- | --- |
| 업무 담당자 (징계 담당 → 징계 문서, 노사 담당 → 노사 문서) | 원문 |
| 그 회의에 참석한 위원 | 원문 |
| 징계 대상자 본인 | 본인 회의록의 안건, 의결사항, 징계내용 등 정해진 항목. 녹취록은 차단 |
| 그 밖의 직원 | 노사 문서(2등급)는 가린 사본, 징계 문서(4등급)는 차단 |
| 시스템 관리자 | 차단. 시스템을 관리해도 내용은 볼 수 없어요 |

- 권한 확인이 **검색보다 먼저**라서, 볼 수 없는 조각은 LLM에 아예 들어가지 않아요.
- 기밀 발언 판정(NLI)을 마치지 못한 녹취록은 **3등급 이상**으로 올려 차단해요. 판단이 어려우면 막는 쪽을 택했어요.

## 기술 스택

| 영역 | 사용 기술 |
| --- | --- |
| **LLM** | Qwen3.5 (Ollama / vLLM) |
| **파이프라인** | LangGraph · LangChain |
| **규정 검색** | BGE-M3 · BM25 + Kiwi · RRF · bge-reranker-v2-m3 |
| **기밀문서** | KLUE-RoBERTa NER · mDeBERTa NLI (미세조정) · pdfplumber |
| **서버 · 화면** | FastAPI · React 19 · TypeScript · Vite |
| **DB** | PostgreSQL 16 + pgvector |
| **데이터** | 코레일 공개 규정 32건(ALIO) · 법령 13건(법제처) · 가상 임직원 800명 |

## 저장소

| 저장소 | 내용 |
| --- | --- |
| [**backend**](https://github.com/Jaeyong-s-HR-Chatbot/backend) | 챗봇 서버. 질문 처리, 규정 검색, 기밀문서 |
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

<sub>NLP 6기 종합프로젝트 · 누리철도는 가상 회사이고 임직원과 회의록도 모두 가상이에요. 사내 규정은 코레일 공개 규정을 바탕으로 했고, 법령과 퇴직연금 펀드 정보는 공개 자료예요.</sub>
