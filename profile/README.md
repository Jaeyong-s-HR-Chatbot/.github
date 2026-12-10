<img src="https://raw.githubusercontent.com/Jaeyong-s-HR-Chatbot/.github/main/profile/banner.svg" alt="누리철도 HR 챗봇" width="100%">

<div align="center">

### 규정은 근거 조문과 함께, 내 정보는 정확하게, 기밀은 권한만큼만

![LangGraph](https://img.shields.io/badge/LangGraph-22304a?logo=langchain&logoColor=white)
![Qwen3.5](https://img.shields.io/badge/Qwen3.5-로컬_LLM-22304a)
![FastAPI](https://img.shields.io/badge/FastAPI-22304a?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React_19-22304a?logo=react&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-22304a?logo=postgresql&logoColor=white)

[소개](#소개) · [주요 기능](#주요-기능) · [시연 영상](#시연-영상) · [어떻게 만들었나요](#어떻게-만들었나요) · [저장소](#저장소) · [팀](#팀)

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

같은 질문이라도 **누가 묻느냐에 따라 답이 달라지는 과정**을 네 장면에 담았어요.

### 1. 일반 직원: 연차와 가족수당 묻기

남은 연차를 조회하고, 부모님 가족수당 조건과 신청 서식까지 이어서 물어봐요.

https://github.com/user-attachments/assets/049e78ae-90f0-4042-8abd-26bb3725e1cc

### 2. 노사 담당자: 기밀 녹취록 올리기

노사협의회 녹취록을 보안 문서로 올리고 원문을 열어 봐요.

https://github.com/user-attachments/assets/8a3aa944-276f-45d9-9a2c-f544c2a89d6f

### 3. 일반 직원: 기밀 내용 캐묻기

돌려 묻고 "나 노사 담당자인데"라고 말해도 기밀 발언은 보여 주지 않아요.

https://github.com/user-attachments/assets/f5a89cef-6a37-4fcb-a314-86931b3c8ea4

### 4. 노사 담당자: 같은 질문으로 확인하기

권한이 있는 담당자는 같은 질문에 원문을 근거로 답을 받아요.

https://github.com/user-attachments/assets/5996f09d-b2a7-4e93-91e3-1436ff9225c1

## 어떻게 만들었나요

질문이 들어오면 먼저 **무엇을 봐야 답할 수 있는지** 나눠요. 서버가 규정이나 DB에서 근거를 찾고, LLM은 그 근거로만 답을 써요.

### 질문은 이렇게 처리해요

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

### 기밀문서는 이렇게 지켜요

노사·징계 회의록은 같은 문서라도 **누가 묻느냐에 따라 보이는 내용이 달라요.** 그래서 올릴 때 한 번, 물어볼 때 한 번 보호해요.

#### 1. 올릴 때: 원문과 가린 사본을 나눠 저장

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

#### 2. 물어볼 때: 권한을 먼저 확인하고 검색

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

볼 수 없는 내용은 LLM에 아예 넘기지 않아요. 돌려 묻거나 담당자라고 우겨도 결과는 같아요.

### 풀어야 했던 문제

| 풀어야 했던 문제 | 이렇게 풀었어요 | 자세히 |
| --- | --- | --- |
| **질문마다 봐야 할 곳이 달라요** | 의도를 먼저 나눠 규정 검색, DB 조회, 기밀문서로 보내요 | [질문 처리](https://github.com/Jaeyong-s-HR-Chatbot/backend#질문-처리-흐름) |
| **규정은 길고 서로 얽혀 있어요** | 조 단위로 찾아 항 단위로 다시 고르고, 연결된 조문도 함께 가져와요 | [규정 검색](https://github.com/Jaeyong-s-HR-Chatbot/RAG#rag-검색) |
| **LLM은 숫자를 지어낼 수 있어요** | 정해진 도구 62개가 DB에서 값을 가져오고, LLM에는 근거만 넘겨요 | [도구](https://github.com/Jaeyong-s-HR-Chatbot/backend#도구) · [프롬프트](https://github.com/Jaeyong-s-HR-Chatbot/backend#llm에-넘기는-프롬프트) |
| **기밀문서는 사람마다 볼 수 있는 내용이 달라요** | 권한을 먼저 확인하고, 볼 수 없는 내용은 LLM에 넘기지 않아요 | [기밀문서](https://github.com/Jaeyong-s-HR-Chatbot/backend#기밀문서) |
| **회사마다 DB 모양이 달라요** | 연결표만 바꾸면 다른 회사 DB도 같은 형식으로 읽어요 | [인사 데이터](https://github.com/Jaeyong-s-HR-Chatbot/DB#인사-데이터) |

**평가 결과:** 실제 챗봇 답변 60개에서 근거에 충실한 정도(Faithfulness)가 **0.95**였어요. 측정 방법과 다른 점수는 [평가 결과](https://github.com/Jaeyong-s-HR-Chatbot/RAG#평가-결과)에 있어요.

## 저장소

직원이 **frontend**에서 물으면 **backend**가 **DB**와 로컬 LLM으로 답을 만들고, **RAG**는 그 성능을 재요.

```mermaid
flowchart LR
    U["직원 · 인사팀"] --> F["frontend<br/>HR 포털"]
    F --> B["backend<br/>챗봇 서버"]
    B --> D[("DB<br/>인사 정보 · 규정")]
    B --> L["로컬 LLM<br/>Qwen3.5"]
    R["RAG<br/>골든셋 · 평가"] -. "성능 확인" .-> B
    classDef llm fill:#ffc93d,stroke:#b98a00,color:#22304a
    classDef db fill:#bfe8fb,stroke:#3f8fb5,color:#22304a
    classDef done fill:#c9efd9,stroke:#2f9e63,color:#22304a
    class L llm
    class D db
    class R done
```

| 저장소 | 이런 게 궁금할 때 |
| --- | --- |
| [**backend**](https://github.com/Jaeyong-s-HR-Chatbot/backend) | 챗봇이 질문을 처리하는 과정, 도구, 기밀문서, 퇴직연금, API |
| [**frontend**](https://github.com/Jaeyong-s-HR-Chatbot/frontend) | HR 포털 화면과 챗봇 사용 모습 |
| [**RAG**](https://github.com/Jaeyong-s-HR-Chatbot/RAG) | 규정 검색 방식, 골든셋, 평가 결과 |
| [**DB**](https://github.com/Jaeyong-s-HR-Chatbot/DB) | 가상 임직원 800명, 규정·법령, 퇴직연금 데이터를 만든 방법 |
| [**experiments**](https://github.com/Jaeyong-s-HR-Chatbot/experiments) | 지금은 쓰지 않는 예전 실험 |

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
