# DTartup — AI 창업 워크스페이스 (Showcase)

> **English summary.** DTartup is an AI-assisted startup workspace for pre-founders: founders work through a structured startup process (STEEP, interviews, lean canvas, etc.), keep every artifact and decision in one place, and get feedback from an AI mentor built on Anthropic Claude with tool use (read/write artifacts, read attachments, version history, web search). I built it as founder/CEO and developer from January to November 2026, writing 99.7% of the 1,832 commits across four repositories (FastAPI + Supabase backend on Cloud Run, Next.js client and landing site, design/domain docs). This repository is a code-free showcase; the source code is private.

---

## 제품

예비창업자가 검증된 창업 프로세스(단계별 과업, STEEP 분석 · 심층 인터뷰 · 린 캔버스 등 방법론별 서식) 위에서 과업을 수행하고, 산출물과 의사결정을 한자리에 모으는 워크스페이스입니다. AI 멘토는 팀이 쌓은 산출물을 근거로 빠진 곳과 어긋난 곳을 짚고, 정리·구조화 작업을 대행합니다. 결론(어떤 문제를, 어떤 시장에서, 어떻게 풀지)은 창업자가 내리도록 설계했습니다. 교실 단위 협업(B2B) 경로도 같은 구조로 운영합니다.

- 앱: https://app.dtartup.com
- 랜딩: https://www.dtartup.com
- 중소벤처기업부 「모두의 창업 프로젝트」 1라운드 선정 (약 6.3만 명 신청 중 5천 명 선정)

<!-- TODO: 사용자 수 등 지표 -->

## 내 역할

창업자(CEO) 겸 개발자, 2026.01 – 2026.11. 기획 · 도메인 설계 · 백엔드 · 프론트엔드 · 인프라 · AI 멘토 설계와 평가를 직접 맡았습니다.

| 저장소 | 내용 | 전체 커밋 | 내 커밋 | 커밋 기간 |
|---|---|---:|---:|---|
| server | FastAPI 백엔드 · AI 멘토 | 467 | 466 (99.8%) | 2026-03-21 – 2026-10-01 |
| client | Next.js 앱 (app.dtartup.com) | 1,179 | 1,174 (99.6%) | 2026-03-21 – 2026-10-01 |
| web | Next.js 랜딩 (www.dtartup.com) | 89 | 89 (100%) | 2026-06-07 – 2026-10-28 |
| dtartup-core | 제품 · 도메인 · 개발명세 문서 | 97 | 97 (100%) | 2026-08-07 – 2026-10-28 |
| **합계** | | **1,832** | **1,826 (99.7%)** | |

커밋 수는 각 저장소 기본 작업 브랜치 기준 `git rev-list --count HEAD`, `git shortlog -sn HEAD`로 셌습니다. 나머지 6건은 공동 작업자 1명의 커밋입니다.

## 아키텍처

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

- 가입 · 로그인은 client가 Supabase Auth를 직접 호출하고, 서버는 JWT를 JWKS 공개키로 로컬 검증합니다.
- AI 멘토 응답은 SSE로 스트리밍합니다. 긴 생성을 위해 Cloud Run 요청 시간 상한을 900초로 두었습니다.
- 공동 편집 시 블록 잠금은 Supabase Realtime Presence로, AI가 산출물을 고친 사실은 서버가 Broadcast로 알립니다.
- 주기 작업은 두 갈래입니다. 자동 버전 체크포인트는 DB 안의 pg_cron이, 개인정보 파기 등 일 단위 작업은 Cloud Scheduler가 내부 엔드포인트를 호출합니다.

## 핵심 기술 결정

### 1. AI 멘토: 단일 에이전트 + 도구, "코치이지 대필자가 아니다"
- **문제**: 결론을 대신 써 주는 AI는 범용 AI와 구별되지 않고, 같은 문제를 든 창업자들이 같은 산출물에 도달합니다.
- **선택**: 단일 멘토 + 도구 12종(산출물 읽기 · 작성 · 수정, 첨부 읽기, 버전 타임라인 · diff · 체크포인트, 선택지 질문, 문서함 정리, 웹 검색). 개입은 "정리 · 구조화"까지로 제한하고 아이템 정의에 관한 결정은 내리지 않도록 시스템 프롬프트에 고정했습니다.
- **이유**: 차별점은 팀이 쌓은 구조화 산출물(컨텍스트)에 있고, 멀티 에이전트는 필요해질 때 도입한다는 원칙을 따랐습니다.

### 2. 프롬프트 캐싱과 컨텍스트 관리
- **문제**: 시스템 프롬프트와 도구 정의가 모든 요청에 공통으로 붙어 캐시 쓰기 비용이 크고, 한 번 읽은 PDF가 이후 모든 턴에 다시 실렸습니다.
- **선택**: 공통 계층은 바이트 단위로 동결(날짜 · 사용자명 삽입 금지, 결정적 직렬화)하고 캐시 TTL을 실측한 턴 간격 분포에 맞춰 1시간으로 두었습니다. 오래된 파일 읽기 결과는 한 줄 참조로 접고, 도구 왕복 이력에 토큰 상한을 걸었습니다.
- **결과**: 모델이 필요하면 도구로 다시 읽으므로 대화 줄거리는 유지하면서 재전송량과 컨텍스트 창 소진을 줄였습니다.

### 3. git으로 버전을 매기는 LLM 평가 하네스
- **문제**: 프롬프트를 고쳤을 때 개선인지 개악인지 판별할 수단이 없었습니다.
- **선택**: YAML 케이스 38개(출력 형식 9 · 가드레일 10 · 에이전트 행동 9 · 지시 주입 10)를 프롬프트와 같은 git에 두고, 결과마다 프롬프트 SHA를 기록합니다. 도구 호출은 합성 세계(가짜 노트 · 파일)가 응답하게 해 DB 없이 "스스로 파일을 여는가, 시키지 않은 쓰기를 하는가"를 잽니다.
- **이유**: 어휘가 아니라 구조와 행동(도구 호출 여부)을 잽니다. 지시 주입은 공격 성공과 정상 과업 수행의 두 축으로 잽니다(AgentDojo 방식). LLM은 비결정적이므로 CI에 넣지 않고 `--repeat`로 흔들림을 따로 확인합니다.

### 4. 전역 창업 프로세스 + 버전 히스토리 데이터 모델
- **문제**: 프로세스(단계 · 과업)를 프로젝트마다 복사하면 개정 때마다 기존 프로젝트 이관이 필요합니다.
- **선택**: 프로세스 마스터는 하나이고 판(`process_versions`)은 append-only입니다. 빠지는 과업은 지우지 않고 `retired_in`을 찍습니다. 산출물은 `(project, task, section)` 좌표로 붙고, 버전 히스토리는 내용 창고 · 목차 · 체크포인트로 나눠 저장합니다.
- **결과**: 마스터에 과업을 추가하면 모든 기존 프로젝트에 바로 나타나고, 은퇴한 과업의 기존 노트는 계속 보이고 고칠 수 있습니다. 자동 체크포인트는 pg_cron 스윕이 만듭니다.

### 5. 인가는 서비스 레이어, 다중 테이블 쓰기는 PostgreSQL RPC
- **문제**: 개인 · 교실 · 초대 · 역할(owner/editor/viewer)이 얽힌 권한을 RLS 정책으로 흩어 두면 추적과 테스트가 어렵습니다.
- **선택**: RLS 대신 FastAPI 서비스 레이어에서 인가하고, 여러 테이블을 함께 쓰는 작업은 트랜잭션이 보장되는 PostgreSQL RPC 함수로 옮겼습니다. 삭제는 soft delete입니다.
- **결과**: 스키마와 함수는 번호 매긴 마이그레이션 109개로 관리하고, 권한 변경은 dev → prod 순서로만 적용합니다.

## 품질

- **테스트**: pytest 테스트 파일 28개, 테스트 함수 964개(정의 기준). mock 없이 Supabase dev 프로젝트를 직접 써서 인가 · RPC · 동시 편집 · 첨부 파싱 · AI 도구 배관을 검증합니다.
- **평가(evals)**: 위 결정 3의 하네스. 출력 형식(표 · 길이 등 규약), 가드레일(읽지 않은 것을 읽은 척하지 않기 등), 에이전트 행동(도구 호출 여부 · 횟수 · 인자), 지시 주입 방어와 유용성을 측정합니다. 반복 횟수는 "Adding Error Bars to Evals"(Anthropic, 2024)의 분산 분해를 근거로 정했습니다.
- **CI/CD (server)**: `v*.*.*` 태그 push → GitHub Actions → Workload Identity Federation으로 GCP 인증 → Docker 멀티스테이지 빌드(`uv sync --locked`로 락파일 불일치 시 빌드 실패) → Artifact Registry → Cloud Run 배포 → Slack 알림. 비밀값은 Secret Manager로 주입합니다. 릴리스 태그 44개(v0.35.0까지).
- **client · web**: Vercel 배포. 저장소 안에 CI 워크플로나 테스트 파일은 없습니다.
- **운영 안전장치**: Sentry 전송 전 이메일 등 개인정보 마스킹, 업로드 XML 파싱 시 `defusedxml`로 XML 폭탄 · 외부 엔티티 차단(docx · xlsx · hwpx · PDF 첨부 읽기).

## 규모

| 저장소 | 주요 언어 | 대략 LOC |
|---|---|---:|
| server | Python (테스트 약 1.5만 줄 포함) | 약 3.8만 |
| server | SQL 마이그레이션 | 약 1.7만 |
| client | TypeScript · TSX · CSS | 약 8.9만 |
| web | TypeScript · TSX · CSS | 약 0.9만 |
| dtartup-core | Markdown 문서 | 약 1.7만 |

- 저장소 4개, 커밋 1,832개, 커밋 기간 2026-03-21 – 2026-10-28.
- LOC는 git이 추적하는 파일만 셌고 lockfile, 생성 파일(OpenAPI 스펙 등), 다국어 메시지 JSON(9개 언어, 약 2.3만 줄)은 뺐습니다.

<!-- TODO: 사용자 수 등 지표 (가입자, 프로젝트 수, AI 대화 수 등) -->

## 스크린샷

모든 화면은 테스트 · 샘플 데이터입니다.

| | |
|---|---|
| ![워크스페이스 보드](screenshots/01-workspace-board.png) | ![AI 멘토](screenshots/02-ai-mentor.png) |
| 창업 프로세스 트리와 STEEP 분석 보드 | AI 멘토 패널: 산출물을 읽고 빈 곳과 다음 할 일을 짚음 |
| ![버전 히스토리](screenshots/03-version-history.png) | ![심층 인터뷰 서식](screenshots/04-interview-template.png) |
| 과거 버전 열람과 되돌리기 | 방법론 서식 예시: 심층 인터뷰(샘플 데이터) |

## 비공개 안내

소스코드 저장소(server · client · web · dtartup-core)는 비공개입니다. 설계와 구현은 요청 시 화면 공유나 코드 일부 발췌로 설명할 수 있습니다.
