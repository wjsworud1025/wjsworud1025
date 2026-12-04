<div align="center">
  <img src="./assets/pixel-study-room.svg" width="100%" alt="밤의 작은 작업실에서 코딩을 배우는 사람. 창가의 새싹, 은은한 모니터 불빛과 별." />

  <h1>전재경</h1>
  <p><strong>Python과 SQL로 문서 검색 서비스와 업무 도구를 만듭니다.</strong></p>
  <p><img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007F73?style=flat-square&amp;logo=fastapi&amp;logoColor=white" />
  <img alt="MySQL" src="https://img.shields.io/badge/MySQL-356882?style=flat-square&amp;logo=mysql&amp;logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-41698B?style=flat-square&amp;logo=postgresql&amp;logoColor=white" />
  <img alt="LangChain" src="https://img.shields.io/badge/LangChain-385E53?style=flat-square&amp;logo=langchain&amp;logoColor=white" /></p>
</div>

마케팅과 콘텐츠 제작 일을 해왔고, 지금은 AI 서비스 개발 과정을 수강하고 있습니다. SQL 수업에서 명령어 뜻을 찾느라 자주 창을 오가던 경험은 직접 쓰는 편집기를 만드는 계기가 됐습니다. ChatGPT와 Codex를 활용해 기능을 구현하고, 실제로 써 보면서 예상과 다르게 동작한 부분을 기록하고 고칩니다.

## 대표 프로젝트

![현답의 문서 검색, Slack 예약 달력, RAG 그래프, Astara SQL 편집기를 그린 프로젝트 일러스트](./assets/project-gallery.svg)

| 프로젝트 | 누가 어떻게 쓰나요? | 구현하며 살펴본 문제 |
|---|---|---|
| [현답](https://github.com/wjsworud1025/Hyundap) | 직원이 회사 문서를 검색해 근거가 있는 답변과 요약을 확인합니다. | 새 버전을 어디까지 저장해야 검색에 공개할 수 있을까? |
| [Slack 회의실 예약](https://github.com/wjsworud1025/meeting-room-booking) | 학생이 Slack에서 방과 참석자를 골라 모임을 예약합니다. | 두 방의 예약에 같은 사람이 들어 있으면 어떻게 할까? |
| [Multimodal RAG](https://github.com/wjsworud1025/multimodal-rag) | 경제전망 보고서를 읽다가 표나 그래프에 관해 한국어로 질문합니다. | 모델이 관련 그래프를 찾은 뒤 색과 시점까지 읽어낼까? |
| [Astara DB Studio](https://github.com/wjsworud1025/myslq_study_tool) | SQL 학습자가 쿼리를 작성하면서 한국어 도움말과 실행 결과를 한 화면에서 봅니다. | 결과 표에서 고른 셀을 편집하면 그 행만 바뀔까? |

### 현답 · 사내 문서가 검색 결과에 올라오기까지

직원이 문서에 관해 질문하면 현답은 그 직원이 열람할 수 있는 자료를 찾아 답변의 근거로 사용합니다. 이 서비스를 만든 7인 팀에서 저는 **DB 설계와 저장 계층**을 맡았습니다.

업로드를 한 번 눌러도 서버에는 여러 단계의 일이 생깁니다. 문서의 버전을 기록하고, 검색에 쓸 조각을 저장하고, 어느 버전을 공개할지 정해야 합니다. 그래서 저장된 조각 목록을 원래 저장하려던 목록과 대조한 뒤 게시 여부를 결정하도록 했습니다.

![현답 팀 프로젝트의 서비스 구성도](https://raw.githubusercontent.com/wjsworud1025/Hyundap/develop/images/architecture.png)

**게시에는 성공했는데 화면에는 실패로 뜨는 경우**도 있었습니다. 문서를 게시한 직후 DB 추가 조회가 실패하면 응답에 필요한 분류 정보가 빠졌습니다. 사용자가 보는 실패 메시지와 DB에 남은 문서의 상태가 서로 어긋나는 상황이었습니다.

수정 전후 코드를 각각 새 MySQL 환경에서 같은 테스트로 실행해 비교했습니다.

| 확인한 상황 | 수정 전 | 수정 후 |
|---|---|---|
| 게시 직후 추가 조회에 장애가 생김 | 필수 응답 필드가 빠져 `INVALID_RESPONSE` 발생 | 필요한 필드가 모두 반환되고 게시된 버전도 활성 상태 유지 |
| 50바이트 문서의 상세 정보와 열람 세션을 검사함 | 크기가 `None`으로 반환되어 첫 검사에서 중단 | 크기 50바이트 확인, 이어지는 검사에서 폐기된 세션의 접근 차단 확인 |

제가 맡은 변경 사항은 [팀 저장소의 PR](https://github.com/paul8004-lee/Hyundap/pull/285)에서, 수정 전후에 무엇을 점검했는지는 [DB 검증 기록](https://github.com/wjsworud1025/Hyundap/blob/develop/docs/verification/2026-11-02-db01-before-after/README.md)에서 볼 수 있습니다.

### Slack 회의실 예약 · 빈 방인데 예약을 거절해야 할 때

![Slack 회의실 예약 구조도 · 신청 한 건이 확정되거나 취소되는 과정](./assets/booking-flow.svg)

학생은 Slack에서 회의실과 시간, 참여자를 선택합니다. 서버가 신청을 확인해 예약을 저장하면 Slack으로 알림을 받습니다. 이 흐름에서 까다로웠던 부분은 어떤 신청을 한 건의 유효한 예약으로 볼지 정하는 일이었습니다.

같은 시간에 서로 다른 방을 신청하면 방끼리는 충돌하지 않습니다. 그런데 두 신청에 같은 학생이 들어 있다면 그 학생의 일정은 겹칩니다. 그래서 PostgreSQL에서 **방의 사용 시간과 사람의 참여 시간**을 각각 검사하도록 구성했습니다. 참석자 중 한 명이라도 조건에 맞지 않으면 예약과 참여 명단을 함께 되돌립니다.

8명이 한 방을 신청하는 과정도 점검했습니다. 처음에는 사람마다 계정 조회, 제재 조회, 참여 등록을 반복해 이 구간에서 SQL을 24번 호출했습니다. 명단을 한꺼번에 조회하고 등록하도록 바꾸면서 같은 작업이 **3번의 호출**로 끝났습니다. 이 수치는 해당 구간의 코드상 호출 횟수입니다. DB 검사에는 공통 참석자가 있는 두 방의 동시 신청과, 자격 검사 실패 후 예약이 남는지도 포함했습니다. [예약 처리 및 검증 기록](https://github.com/wjsworud1025/meeting-room-booking/blob/codex/slack-in-app/예약절차-단순화-패치결과.md)

### Multimodal RAG · 그래프를 찾은 모델이 그래프도 제대로 읽었을까?

![Multimodal RAG 구조도 · 보고서 준비와 질문 처리에서 같은 문서 ID를 사용합니다](./assets/rag-flow.svg)

경제전망 보고서에는 본문만 읽어서는 답하기 어려운 질문이 있습니다. 이 실습에서는 표와 그래프에 검색용 요약을 붙인 뒤, 질문과 가까운 요약을 찾으면 연결된 원본을 모델에 전달합니다.

한국은행 경제전망 PDF를 놓고 **“무역정책 불확실성 지수와 지정학적 리스크 지수는 각각 무슨 색 선인가요?”**라고 물었습니다. 텍스트 전용 검색에서는 색상 정보가 없다는 답이 나왔습니다. 원본 그래프를 함께 전달한 실행에서는 모델이 초록색과 주황색을 각각 짚었습니다.

![경제전망 그래프의 범례 색상을 물었을 때 두 검색 방식이 반환한 실제 답변](https://raw.githubusercontent.com/wjsworud1025/multimodal-rag/main/docs/images/rag-before-after.png)

같은 실습에서 최고점의 시기를 묻자 모델은 그래프를 잘못 읽었습니다. 이 사례를 기록하면서 답변을 두 단계로 살펴보게 됐습니다. 먼저 질문에 맞는 그래프를 가져왔는지 보고, 그다음 답변의 색이나 시점을 원본과 대조합니다. 두 방식의 검색 대상도 달랐으므로 범례 질문 한 건만으로 전체 정확도를 판단하기는 어렵습니다. [실습 노트북과 비교 결과](https://github.com/wjsworud1025/multimodal-rag)

### Astara DB Studio · 편집기에서 선택한 한 행만 바뀌는지 확인하기

![Astara DB Studio 구조도 · 결과 표에서 편집한 값이 MySQL에 반영되는 과정](./assets/astara-flow.svg)

SQL을 공부할 때마다 명령어 설명을 찾으러 편집기 밖으로 나가는 일이 번거로웠습니다. 그래서 수업에서 직접 쓸 Windows용 MySQL 편집기를 만들었습니다. 모르는 구문을 선택해 한국어 설명을 읽고, 같은 창에서 쿼리를 실행해 결과를 확인할 수 있습니다. [화면으로 보는 사용 설명서](https://github.com/wjsworud1025/myslq_study_tool/blob/main/output/pdf/Astara_DB_Studio_사용설명서.pdf)

도구를 검수하면서 더 중요한 문제도 발견했습니다. MySQL의 문자열 처리 설정에 따라 **화면에서 선택한 행과 실제로 수정되는 행이 달라질 수 있었습니다.**

편집기가 만드는 쿼리에서 값을 전달하는 방식을 고치고, 미리보기와 실제 실행에 같은 변환을 적용했습니다. 기본 설정과 백슬래시를 이스케이프 문자로 해석하지 않는 설정에서 각각 따옴표·백슬래시·한글이 든 값을 넣어 선택한 행만 바뀌는지 확인했습니다. 이후 전체 재검토에서 별도 오류 다섯 건이 발견되어 0.5.2 배포를 보류했고, 해당 오류는 0.5.3에서 수정했습니다. [행 수정 재검수](https://github.com/wjsworud1025/myslq_study_tool/blob/main/docs/RELEASE_FIXES_0.5.2.md) · [후속 리뷰](https://github.com/wjsworud1025/myslq_study_tool/blob/main/docs/RELEASE_REVIEW_0.5.3.md)

## 학습 경로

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
