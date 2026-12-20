# DTartup: AI 창업 워크스페이스 (Showcase)

> DTartup is a workspace for pre-founders, who follow a structured startup process (STEEP analysis, interviews, lean canvas and others), keep their artifacts and decisions in one place, and get feedback from an AI mentor built on Anthropic Claude with tool use for reading and editing artifacts, reading attachments, browsing version history and searching the web. I worked on it as founder/CEO and developer from January to November 2026 and wrote 99.7% of the 1,832 commits across four repositories: a FastAPI and Supabase backend on Cloud Run, a Next.js client, a Next.js landing site, and design and domain documents. This repository contains no code, and the source repositories are private.

---

## 1. 개요

DTartup은 예비창업자가 단계별 창업 프로세스에 따라 과업을 수행하고, 그 산출물과 의사결정을 한곳에 기록하는 워크스페이스이다. AI 멘토는 팀이 축적한 산출물을 근거로 의견을 제시하며, 결론은 창업자가 내리도록 설계하였다.

- 창업 프로세스는 단계별 과업과 방법론별 서식(STEEP 분석, 심층 인터뷰, 린 캔버스 등)으로 구성함
- AI 멘토는 산출물에서 빠진 부분과 서로 어긋나는 부분을 지적하고, 정리·구조화 작업을 대행함
- 어떤 문제를, 어떤 시장에서, 어떻게 풀지에 관한 결론은 창업자의 몫으로 남김
- 교실 단위 협업(B2B) 경로도 동일한 구조로 운영함
- 서비스 주소
  - 앱: https://app.dtartup.com
  - 랜딩: https://www.dtartup.com
- 중소벤처기업부 「모두의 창업 프로젝트」 1라운드 선정(신청자 약 6.3만 명 중 5천 명 선정)

<!-- TODO: 사용자 수 등 지표 -->

## 2. 담당 역할

- 직책: 창업자(CEO) 겸 개발자
- 기간: 2026.01.~2026.11.
- 담당 업무: 기획, 도메인 설계, 백엔드, 프론트엔드, 인프라, AI 멘토 설계와 평가

〈표 1〉 저장소별 커밋 현황(2026.10.28. 기준)

| 저장소 | 내용 | 전체 커밋(건) | 본인 커밋(건) | 커밋 기간 |
|---|---|---:|---:|---|
| server | FastAPI 백엔드, AI 멘토 | 467 | 466 (99.8%) | 2026.03.21.~2026.10.01. |
| client | Next.js 앱 (app.dtartup.com) | 1,179 | 1,174 (99.6%) | 2026.03.21.~2026.10.01. |
| web | Next.js 랜딩 (www.dtartup.com) | 89 | 89 (100%) | 2026.06.07.~2026.10.28. |
| dtartup-core | 제품·도메인·개발명세 문서 | 97 | 97 (100%) | 2026.08.07.~2026.10.28. |
| 합계 | | 1,832 | 1,826 (99.7%) | |

※ 각 저장소의 기본 작업 브랜치에서 `git rev-list --count HEAD`, `git shortlog -sn HEAD`로 집계함. 본인 외 6건은 공동 작업자 1명의 커밋임.

## 3. 시스템 구성

```mermaid
flowchart LR
  subgraph Vercel
    C["client<br/>Next.js 16 · React 19 · Zustand<br/>app.dtartup.com"]
    W["web<br/>Next.js 랜딩<br/>www.dtartup.com"]
  end

  subgraph Supabase
    AUTH["Auth"]
    DB[("PostgreSQL<br/>RPC 함수 · pg_cron")]
    ST[("Storage<br/>첨부 파일")]
    RT["Realtime<br/>Presence · Broadcast"]
  end

  subgraph GCP["Google Cloud"]
    API["server<br/>FastAPI · Python 3.12<br/>Cloud Run"]
    SCH["Cloud Scheduler"]
    SM["Secret Manager"]
    AR["Artifact Registry"]
  end

  CL["Anthropic Claude<br/>Messages API · tool use · web search"]
  SL["Slack Webhook"]
  SE["Sentry"]
  GH["GitHub Actions<br/>tag v*.*.*"]

  C -- "가입 · 로그인" --> AUTH
  C -- "REST · SSE (JWT)" --> API
  C <-- "블록 잠금 · 변경 알림" --> RT
  API -- "JWKS 로컬 검증" --> AUTH
  API -- "service role · RPC" --> DB
  API -- "signed URL · 첨부 읽기" --> ST
  API -- "AI 변경 broadcast" --> RT
  API -- "스트리밍 · 도구 루프" --> CL
  API -- "문의 · 의견 · 배포 알림" --> SL
  API -.-> SE
  C -.-> SE
  SCH -- "/api/internal/*" --> API
  GH -- "Docker build · push" --> AR --> API
  SM -- "secrets" --> API
```

- 가입과 로그인은 client가 Supabase Auth를 직접 호출하여 처리하고, server는 JWT를 JWKS 공개키로 로컬 검증함
- AI 멘토 응답은 SSE로 스트리밍함. 생성 시간이 긴 응답에 대비하여 Cloud Run 요청 시간 상한을 900초로 설정함
- 공동 편집 중 블록 잠금은 Supabase Realtime Presence로 처리함. AI가 산출물을 수정하면 server가 Broadcast로 그 사실을 알림
- 주기 작업은 두 경로로 실행함. 자동 버전 체크포인트는 DB 내부의 pg_cron이 생성하고, 개인정보 파기 등 일 단위 작업은 Cloud Scheduler가 내부 엔드포인트를 호출하여 수행함

## 4. 주요 설계 결정

### 4.1 AI 멘토의 구조와 개입 범위

- 설계 원칙은 "멘토는 코치이며 대필자가 아님"으로 정함
- 결론을 대신 작성하는 AI는 범용 AI와 구별되지 않고, 같은 문제를 다루는 창업자들이 같은 산출물에 도달하게 된다고 판단함
- 단일 멘토 에이전트에 도구 12종을 부여함
  - 산출물 읽기·작성·수정, 첨부 읽기
  - 버전 타임라인·diff·체크포인트
  - 선택지 질문, 문서함 정리, 웹 검색
- 개입 범위를 정리·구조화로 한정하고, 아이템 정의에 관한 결정은 내리지 않도록 시스템 프롬프트에 고정함
- 차별성은 팀이 축적한 구조화 산출물(컨텍스트)에서 나온다고 보고, 멀티 에이전트는 필요가 생길 때 도입하는 원칙을 따름

### 4.2 프롬프트 캐싱과 컨텍스트 관리

- 개선 전에는 시스템 프롬프트와 도구 정의가 모든 요청에 공통으로 붙어 캐시 쓰기 비용이 컸고, 한 번 읽은 PDF가 이후 모든 턴에 다시 실림
- 공통 계층은 바이트 단위로 동결함(날짜·사용자명 삽입 금지, 결정적 직렬화)
- 캐시 TTL은 실측한 턴 간격 분포에 맞추어 1시간으로 설정함
- 오래된 파일 읽기 결과는 한 줄 참조로 접고, 도구 왕복 이력에는 토큰 상한을 둠
- 모델은 필요할 때 도구로 파일을 다시 읽으므로 대화의 흐름은 유지됨. 재전송량과 컨텍스트 창 소진은 줄어듦

### 4.3 git으로 버전을 관리하는 LLM 평가 하네스

- 프롬프트 수정이 개선인지 퇴보인지 판별할 수단이 없어 구축함
- YAML 케이스 38개를 프롬프트와 같은 git 저장소에 두고, 평가 결과마다 프롬프트 SHA를 기록함
  - 구성: 출력 형식 9개, 가드레일 10개, 에이전트 행동 9개, 지시 주입 10개
- 도구 호출에는 합성 세계(가짜 노트·파일)가 응답하도록 구성함. DB 없이도 모델이 스스로 파일을 여는지, 지시받지 않은 쓰기를 하는지 측정할 수 있음
- 채점 대상은 출력의 구조와 행동(도구 호출 여부)이며, 어휘 일치는 채점하지 않음
- 지시 주입은 공격 성공 여부와 정상 과업 수행 여부의 두 축으로 측정함(AgentDojo 방식)
- LLM 출력은 비결정적이므로 평가를 CI에 넣지 않음. 결과의 변동은 `--repeat`로 별도 확인함

### 4.4 전역 창업 프로세스와 버전 히스토리 데이터 모델

- 프로세스(단계·과업)를 프로젝트마다 복사하면 개정할 때마다 기존 프로젝트를 이관해야 하는 문제가 있음
- 프로세스 마스터는 하나만 두고, 판(`process_versions`)은 append-only로 관리함
- 제외되는 과업은 삭제하지 않고 `retired_in`을 기록함
- 산출물은 `(project, task, section)` 좌표에 연결함. 버전 히스토리는 내용 창고, 목차, 체크포인트로 나누어 저장함
- 그 결과 마스터에 추가한 과업은 모든 기존 프로젝트에 즉시 나타나며, 은퇴한 과업의 기존 노트도 계속 열람하고 수정할 수 있음
- 자동 체크포인트는 pg_cron 스윕이 생성함

### 4.5 서비스 레이어 인가와 PostgreSQL RPC

- 개인, 교실, 초대, 역할(owner/editor/viewer)이 얽힌 권한을 RLS 정책에 분산하면 추적과 테스트가 어려움
- 인가는 RLS 대신 FastAPI 서비스 레이어에서 수행함
- 여러 테이블을 함께 쓰는 작업은 트랜잭션이 보장되는 PostgreSQL RPC 함수로 옮김
- 삭제는 soft delete로 처리함
- 스키마와 함수는 번호를 매긴 마이그레이션 109개로 관리함. 권한 변경은 dev에 먼저 적용한 뒤 prod에 적용함

## 5. 품질 관리

- 테스트: pytest 테스트 파일 28개, 테스트 함수 964개(정의 기준). mock을 쓰지 않고 Supabase dev 프로젝트에 직접 연결하여 인가, RPC, 동시 편집, 첨부 파싱, AI 도구 연결부를 검증함
- 평가(evals): 4.3의 하네스로 다음 항목을 측정함
  - 출력 형식(표, 길이 등 규약)
  - 가드레일(읽지 않은 내용을 읽은 것처럼 답하지 않기 등)
  - 에이전트 행동(도구 호출 여부, 횟수, 인자)
  - 지시 주입 방어와 유용성
  - 반복 횟수는 "Adding Error Bars to Evals"(Anthropic, 2024)의 분산 분해를 근거로 정함
- CI/CD(server): `v*.*.*` 태그 push → GitHub Actions → Workload Identity Federation으로 GCP 인증 → Docker 멀티스테이지 빌드 → Artifact Registry → Cloud Run 배포 → Slack 알림
  - 빌드는 `uv sync --locked`를 사용하여 lockfile 불일치 시 실패하도록 함
  - 비밀값은 Secret Manager로 주입함
  - 릴리스 태그 44개(v0.35.0까지)
- client·web: Vercel로 배포함. 저장소 안에 CI 워크플로와 테스트 파일은 없음
- 운영 안전장치
  - Sentry 전송 전 이메일 등 개인정보 마스킹
  - 첨부 파일(docx, xlsx, hwpx, PDF) 읽기 과정의 XML 파싱에 `defusedxml`을 적용하여 XML 폭탄과 외부 엔티티 차단

## 6. 규모

〈표 2〉 저장소별 코드 규모(2026.10.28. 기준)

| 저장소 | 주요 언어 | LOC(근사치) |
|---|---|---:|
| server | Python (테스트 약 1.5만 줄 포함) | 약 3.8만 |
| server | SQL 마이그레이션 | 약 1.7만 |
| client | TypeScript, TSX, CSS | 약 8.9만 |
| web | TypeScript, TSX, CSS | 약 0.9만 |
| dtartup-core | Markdown 문서 | 약 1.7만 |

- 저장소 4개, 커밋 1,832건, 커밋 기간 2026.03.21.~2026.10.28.
- LOC는 git이 추적하는 파일만 집계함. lockfile, 생성 파일(OpenAPI 스펙 등), 다국어 메시지 JSON(9개 언어, 약 2.3만 줄)은 제외함

<!-- TODO: 사용자 수 등 지표 (가입자, 프로젝트 수, AI 대화 수 등) -->

## 7. 화면 구성

※ 모든 화면은 테스트·샘플 데이터로 구성함.

| | |
|---|---|
| ![워크스페이스 보드](screenshots/01-workspace-board.png) | ![AI 멘토](screenshots/02-ai-mentor.png) |
| 창업 프로세스 트리와 STEEP 분석 보드 | AI 멘토 패널. 산출물을 읽고 빈 곳과 다음 할 일을 제시함 |
| ![버전 히스토리](screenshots/03-version-history.png) | ![심층 인터뷰 서식](screenshots/04-interview-template.png) |
| 과거 버전 열람과 되돌리기 | 방법론 서식 예시. 심층 인터뷰(샘플 데이터) |

## 8. 공개 범위

- 소스코드 저장소(server, client, web, dtartup-core)는 비공개임
- 설계와 구현 내용은 요청 시 화면 공유 또는 코드 일부 발췌로 설명할 수 있음
