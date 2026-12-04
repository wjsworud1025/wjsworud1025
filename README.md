<div align="center">
  <img src="./assets/pixel-study-room.svg" width="100%" alt="밤의 작은 작업실에서 코딩을 배우는 사람. 창가의 새싹, 은은한 모니터 불빛과 별." />

  <h1>전재경</h1>
  <p><strong>Python과 SQL로 문서 검색 서비스와 업무 도구를 만듭니다.</strong></p>
  <p><code>Python</code> · <code>SQL</code> · <code>컴퓨터 기초</code></p>
</div>

## 기업 문서 검색 서비스 ‘현답’에서 맡은 일

**문서 업로드가 중간에 실패하면, 그 문서를 검색 결과에 보여 줘도 될까요?**

7인 팀에서 DB와 저장 계층을 맡았습니다. 문서를 저장할 때는 업로드 과정이 어디까지 끝나야 검색에 공개할 수 있는지 정했습니다. 문서를 읽을 때는 사용자가 속한 회사에 따라 접근할 수 있는 범위를 설계했습니다.

제가 맡은 변경 사항은 [팀 저장소의 PR](https://github.com/paul8004-lee/Hyundap/pull/285)에서, 수정 전후에 무엇을 점검했는지는 [DB 검증 기록](https://github.com/wjsworud1025/Hyundap/blob/develop/docs/verification/2026-11-02-db01-before-after/README.md)에서 볼 수 있습니다.

### 직접 만들고 점검한 프로젝트

| 프로젝트 | 풀어본 문제 | 결과 확인 |
|---|---|---|
| [Slack 회의실 예약 시스템](https://github.com/wjsworud1025/meeting-room-booking) | Slack에서 시작한 예약을 PostgreSQL에 저장하고, 방과 참여자의 일정이 겹치면 예약을 거절하는 서비스입니다. | [예약 확정·충돌·롤백 검증](https://github.com/wjsworud1025/meeting-room-booking/blob/codex/slack-in-app/예약절차-단순화-패치결과.md) |
| [Multimodal RAG](https://github.com/wjsworud1025/multimodal-rag) | 경제전망 PDF의 표와 그래프를 검색해 답변을 만들고, 범례 색상과 최고점 시기를 원본과 대조했습니다. | [범례 질문의 답변 비교](https://github.com/wjsworud1025/multimodal-rag/blob/main/docs/images/rag-before-after.png) |
| [Astara DB Studio](https://github.com/wjsworud1025/myslq_study_tool) | SQL을 배우며 자주 찾던 명령어 설명을 편집기 안에 넣었습니다. 선택한 데이터 한 행을 안전하게 수정하는 방법도 점검했습니다. | [두 가지 SQL 모드에서 행 수정 재검수](https://github.com/wjsworud1025/myslq_study_tool/blob/main/docs/RELEASE_FIXES_0.5.2.md) |

### 작업 방식

마케팅과 콘텐츠 제작 일을 해왔고, 지금은 AI 서비스 개발 과정을 수강하고 있습니다. SQL을 배우다 명령어 설명을 자주 찾아보게 되자, Astara DB Studio 편집기 안에서 설명을 읽을 수 있게 만들었습니다. 이렇게 직접 겪은 불편에서 시작하는 도구에 관심이 있습니다.

ChatGPT와 Codex를 활용해 기능을 정리하고 구현합니다. 만든 도구를 직접 사용하면서 예상과 다른 동작을 찾아 고치고, 그 과정에서 코드가 어떻게 작동하는지 익힙니다.

### 학습 경로

앞 숫자는 분야, 뒤 숫자는 그 분야에서 읽는 순서입니다. 단계명을 누르면 실습 코드와 결과를 볼 수 있습니다.

| 분야 | 기초에서 응용까지 |
|---|---|
| 1. Python과 객체 설계 | [1-1 Python 기초](https://github.com/wjsworud1025/pythonstudy) → [1-2 클래스와 객체 설계](https://github.com/wjsworud1025/Class_Method) |
| 2. SQL과 데이터베이스 | [2-1 JOIN·집계 기초](https://github.com/wjsworud1025/SQL_study) → [2-2 SQL 문제 풀이](https://github.com/wjsworud1025/programmers_test) → [2-3 Astara DB Studio](https://github.com/wjsworud1025/myslq_study_tool) → [2-4 현답의 DB 설계](https://github.com/wjsworud1025/Hyundap) |
| 3. 네트워크와 백엔드 | [3-1 TCP 소켓](https://github.com/wjsworud1025/network_programming) → [3-2 FastAPI 요청·응답](https://github.com/wjsworud1025/AIservice-fastapi_basic) → [3-3 인증·저장을 갖춘 메모 앱](https://github.com/wjsworud1025/fastapi_memo) → [3-4 Slack 회의실 예약 시스템](https://github.com/wjsworud1025/meeting-room-booking) |
| 4. 챗봇과 문서 검색 | [4-1 LangChain 챗봇 실습](https://github.com/wjsworud1025/chatbot) → [4-2 Multimodal RAG](https://github.com/wjsworud1025/multimodal-rag) |

<br />

<details>
<summary>작업실 기록 · GitHub 활동 보기</summary>

<br />

<p align="center">
  <img width="49%" src="https://github-stats-extended.vercel.app/api?username=wjsworud1025&amp;show_icons=true&amp;hide_rank=true&amp;hide_border=true&amp;bg_color=171B2D&amp;title_color=D9B380&amp;icon_color=8EC8BD&amp;text_color=D8D8E4&amp;border_radius=12" alt="공개 GitHub 활동 통계" />
  <img width="45%" src="https://github-stats-extended.vercel.app/api/top-langs/?username=wjsworud1025&amp;layout=compact&amp;langs_count=6&amp;hide_border=true&amp;bg_color=171B2D&amp;title_color=D9B380&amp;text_color=D8D8E4&amp;border_radius=12" alt="공개 저장소의 언어별 코드 비중" />
</p>

<sub>공개 저장소 기준이며, 언어 비중은 숙련도를 뜻하지 않습니다. 외부 서비스 상태에 따라 표시가 지연될 수 있습니다.</sub>

</details>

<br />

<div align="center">
  <sub>오늘 이해한 것 하나를, 내일의 코드에.</sub>
</div>
