# namu-studio 상세 기술 문서

이 문서는 `namu-studio` 프로젝트의 전체적인 기술 구조, 시스템 아키텍처, API 규격 및 데이터베이스 스키마를 정리한 상세 기술 문서입니다.

---

## 1. Project Structure

프로젝트는 크게 프론트엔드(`frontend`), 백엔드(`backend`), 그리고 AI 에이전트(`workflow-agent`) 세 가지 주요 모듈로 구성되어 있습니다 [1-12].

```text
namu-studio/
├── frontend/                     # Next.js 기반 UI 애플리케이션
│   ├── src/app/                  # App Router 기반 페이지 라우팅 (Dashboard, Editor, Monitor, History)
│   ├── src/components/           # 재사용 가능한 공통 UI 컴포넌트 (Button, Card, StatusBadge 등)
│   ├── src/features/             # 도메인별 핵심 비즈니스 로직 및 컴포넌트
│   │   ├── dashboard/            # 워크플로우 및 실행 통계 대시보드
│   │   ├── editor/               # DAG 기반 워크플로우 에디터 (노드 배치, 연결, 속성 편집)
│   │   ├── history/              # 과거 실행 기록 조회
│   │   └── monitor/              # 실시간 모니터링 및 리플레이 뷰어 (DAG 뷰, 타임라인)
│   ├── src/api/                  # 환경 변수에 따라 Mock 또는 실제 HTTP API 어댑터 제공
│   └── src/lib/                  # 유틸리티 함수 (좌표 계산, DSL 검증, ID 생성 등)
│
├── backend/                      # Flask 기반 메인 API 및 데이터 관리 서버
│   ├── app/api/                  # REST API 라우터 (workflows, runs, capabilities, proxy)
│   ├── app/domain/               # 핵심 도메인 모델 및 DSL v1 스키마 모델 정의
│   ├── app/services/             # 비즈니스 로직 (WorkflowService, RunService, Validation)
│   ├── app/repos/                # 데이터 저장소 인터페이스 및 구현 (SQLite, InMemory)
│   ├── app/adapters/             # 외부 시스템 연동 어댑터 (Middleware, Dummy Execution)
│   ├── app/db/                   # SQLite 연결 및 스키마 마이그레이션 정의
│   └── mock_middleware/          # 테스트용 가상 로봇 런타임 서버 (REST + WebSocket)
│
└── workflow-agent/               # 자연어 기반 워크플로우 생성을 위한 FastAPI AI 에이전트
    ├── src/workflow_agent/api/   # HTTP 라우터 (draft, replan, skills, models, status)
    ├── src/workflow_agent/services/ # LLM 통신, 모델 관리(llama.cpp), 프롬프트 빌더
    ├── src/workflow_agent/dsl/   # LLM 생성 중간 스펙(Pre-DSL)을 최종 에디터 DSL로 컴파일
    └── src/workflow_agent/spec/  # Pydantic 기반 중간 스펙 스키마 및 비즈니스 검증 로직
```

---

## 2. System Architecture

**namu-studio**는 로봇 작업을 설계하고 실행 및 모니터링하기 위한 통합 플랫폼으로, 네 가지 주요 계층(UI, API & State, AI Agent, Robot Runtime)으로 구성되어 있습니다 [13-16].

1.  **Frontend (Next.js)**: 사용자가 노드 기반 에디터를 통해 워크플로우를 그리거나, 모니터링 화면에서 실행 상태를 확인합니다 [4, 8, 17]. 개발 모드에서는 백엔드 없이 동작하도록 브라우저 로컬 스토리지 기반의 Mock API를 제공합니다 [18].
2.  **Backend (Flask)**: 워크플로우와 버전을 영구 저장소(SQLite)에 기록하고, 실행(Run) 데이터를 관리합니다. 프론트엔드의 실행 요청을 받아 미들웨어 어댑터를 통해 실제 로봇 런타임으로 명령을 전달(Proxy)합니다 [14, 19, 20].
3.  **Workflow Agent (FastAPI)**: 사용자가 자연어로 워크플로우를 요청하면 LLM(llama.cpp)을 호출해 중간 스펙을 만들고, 이를 컴파일하여 프론트엔드 에디터가 읽을 수 있는 표준 DSL(Domain Specific Language)로 반환합니다 [16, 21, 22].
4.  **Middleware (Robot Runtime)**: 로봇의 스킬들을 실행하는 엔진입니다. 상태가 변경될 때마다 WebSocket을 통해 진행 상황(`node_status_change`)을 브로드캐스팅합니다. 백엔드와 프론트엔드는 이 WebSocket을 구독하여 각각 데이터 영구 저장과 UI 실시간 업데이트를 수행합니다 [23-27].

> [Diagram: System Architecture]

---

## 3. API Specification

### Backend API (Flask) [13, 28-52]
| HTTP Method | Endpoint | Description | 파라미터 (Body/Query) |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/workflows` | 전체 워크플로우 목록 및 최신 실행 상태 조회 | - |
| `POST` | `/api/workflows` | 새 워크플로우 생성 | `{"name": "...", "description": "..."}` |
| `GET` | `/api/workflows/<id>/draft` | 편집 중인 워크플로우 Draft 정보(DSL, View) 조회 | - |
| `PUT` | `/api/workflows/<id>/draft` | Draft 저장 | `{"dsl_json": {...}, "view_json": {...}}` |
| `POST` | `/api/workflows/<id>/publish`| Draft 유효성 검증 후 실행 가능한 버전으로 배포 | - |
| `GET` | `/api/runs` | 워크플로우 실행 목록 필터링 조회 | `?status=...&workflowId=...` |
| `POST` | `/api/runs` | 배포된 워크플로우 실행 시작 | `{"workflowId": "...", "runInput": {...}}` |
| `POST` | `/api/runs/<id>/cancel` | 실행 중인 작업 취소 | - |
| `GET` | `/api/runs/<id>/snapshot` | 특정 Run의 모니터링을 위한 상세 스냅샷 조회 | - |
| `GET` | `/api/v1/runner/status` | (Proxy) 미들웨어 런타임 상태 및 활성 워크플로우 확인 | - |

### Workflow Agent API (FastAPI) [53-62]
| HTTP Method | Endpoint | Description | 파라미터 (Body/Query) |
| :--- | :--- | :--- | :--- |
| `GET` | `/workflow-agent/status` | 활성 모델, 모델 로드 여부, 스킬 싱크 상태 반환 | - |
| `POST` | `/workflow-agent/skills/sync` | 미들웨어 스킬 카탈로그를 프롬프트 컨텍스트에 동기화 | `{"skills": [...]}` |
| `POST` | `/workflow-agent/draft` | 자연어를 입력받아 신규 워크플로우 DSL 생성 | `{"request": "...", "model": "qwen"}` |
| `POST` | `/workflow-agent/replan` | 기존 DSL을 수정/추가하는 자연어 편집(Replan) 처리 | `{"request": "...", "current_dsl": {...}}` |

---

## 4. Key Logic & Sequence

### 4.1 워크플로우 실행 및 실시간 모니터링
사용자가 배포된 워크플로우를 실행하고 모니터링하는 핵심 과정입니다 [23, 25-27, 63-68].

1. **실행 요청**: Frontend에서 `POST /api/runs`를 호출하여 백엔드에 실행을 요청합니다.
2. **DB 기록 및 미들웨어 전달**: Backend는 상태를 `CREATED`로 저장한 뒤, Middleware 어댑터를 통해 `POST /api/v1/workflows/run` API를 호출합니다.
3. **런타임 동작 및 WS 브로드캐스트**: Middleware(가상 로봇 또는 실제 로봇)가 워크플로우를 순차 실행하며, 노드의 시작/종료/피드백 이벤트를 WebSocket(`/api/v1/workflows/monitor`)으로 전파합니다.
4. **실시간 UI 반영**: Frontend는 Middleware의 WebSocket에 직접 연결되어 이벤트를 수신하고 DAG 뷰 및 타임라인 상태를 시각적으로 업데이트합니다.
5. **영구 저장**: 동시에 Backend의 백그라운드 스레드도 WebSocket을 수신하여 모든 이벤트(RunEvent)와 노드 상태(NodeRun)를 SQLite 데이터베이스에 지속적으로 기록합니다 (히스토리 리플레이 용도).

> [Diagram: Sequence Diagram - 워크플로우 실행 및 모니터링]

### 4.2 AI 기반 자연어 워크플로우 초안 생성 (Draft)
LLM을 활용해 사용자 요청을 JSON 형태의 DSL로 변환하는 파이프라인입니다 [69-88].

1. **Draft 요청**: Frontend가 `POST /workflow-agent/draft`로 자연어 텍스트를 전송합니다.
2. **사전 검증**: Agent는 현재 활성 모델(llama-server)이 가동 중인지, 로봇 스킬(Skill Registry)이 동기화되어 있는지 확인합니다.
3. **프롬프트 빌드 및 LLM 추론**: 요청과 스킬 카탈로그를 조합한 프롬프트를 구성해 LLM에 전달하여 중간 스펙(Pre-DSL) 형태의 JSON 객체를 받습니다.
4. **Validation & Compile**: 반환된 JSON 스펙을 파싱하여 스킬의 존재 여부, 분기 및 순환 참조, 도달 가능성 등을 검증(Business Validation)합니다. 검증을 통과하면 최종 Editor DSL 형식으로 변환(Compile)하고 DSL Validation을 2차로 수행합니다.
5. **결과 반환 및 렌더링**: 검증된 최종 DSL을 Frontend로 반환하고, 에디터 캔버스가 이를 바탕으로 노드와 화살표(Edge)를 그려냅니다.

> [Diagram: Sequence Diagram - AI 기반 자연어 워크플로우 생성]

---

## 5. Database Schema

백엔드 영구 저장소인 SQLite 기반의 주요 테이블 및 관계 요약입니다 [89-94]. 프로젝트는 상태와 버전 관리, 실행 이력 저장을 위해 아래 스키마를 사용합니다.

*   **`workflows`**: 워크플로우의 최상위 메타데이터(이름, 설명, 상태, 현재 배포된 버전 ID).
*   **`workflow_versions`**: 특정 워크플로우의 수정된 스냅샷(DSL JSON). `workflow_id`를 외래키로 가집니다.
*   **`workflow_views`**: 에디터 상의 UI 좌표, 노드 접힘 상태 등 뷰포트 정보. `version_id`를 외래키로 가집니다.
*   **`runs`**: 워크플로우 실행 인스턴스 테이블. `workflow_id`, `version_id`를 외래키로 가지며 시작/종료 시간 및 전체 실행 상태(RUNNING, SUCCESS, FAILED)를 기록합니다.
*   **`node_runs`**: `runs` 내에 포함된 개별 노드(Task, Condition 등)의 상세 실행 기록입니다. 입력/출력값(JSON), 소요 시간, 로봇 피드백 등을 저장합니다.
*   **`run_events`**: 타임라인 및 리플레이를 위한 실시간 이벤트 스트림 기록(`NODE_STARTED`, `NODE_SUCCEEDED` 등) 테이블입니다. `seq` 필드를 통해 순서를 보장합니다.

요청하신 대로 기존 상세 기술 문서의 **'System Architecture'** 텍스트 설명과 **'Sequence Diagram'** 부분을 `mermaid.js`를 활용하여 시각적으로 표현할 수 있도록 작성했습니다. 

Confluence에 붙여넣으실 때 Mermaid 매크로를 사용하시면 깔끔한 다이어그램으로 렌더링됩니다.

---

## 2. System Architecture

**namu-studio**의 시스템 아키텍처는 4개의 주요 계층(UI, API & State, AI Agent, Robot Runtime)으로 이루어져 있으며, 각 컴포넌트 간의 REST API 및 WebSocket 통신 흐름은 다음과 같습니다.

```mermaid
graph TD
    subgraph UI Layer
        FE[Frontend <br/> Next.js / React]
    end

    subgraph AI Layer
        WA[Workflow Agent <br/> FastAPI]
        LLM[llama.cpp <br/> Local LLM]
    end

    subgraph API & State Layer
        BE[Backend <br/> Flask API]
        DB[(SQLite DB)]
    end

    subgraph Robot Runtime
        MW[Middleware / Mock <br/> Robot Engine]
    end

    %% Frontend connections
    FE <-->|REST: CRUD, Publish, History| BE
    FE <-->|REST: Natural Language Draft / Replan| WA
    FE -.->|WebSocket: Live Monitor Stream| MW

    %% Backend connections
    BE <-->|Read / Write| DB
    BE -->|REST: Start / Cancel Run| MW
    BE -.->|WebSocket: Background Event Record| MW

    %% Agent connections
    WA <-->|HTTP: Prompt / JSON Completion| LLM
```

---

## 4. Key Logic & Sequence

### 4.1 워크플로우 실행 및 실시간 모니터링 (Run & Monitor)
사용자가 배포된 워크플로우를 실행하고 모니터링하는 과정입니다. UI(Frontend)와 데이터 영구 저장(Backend DB)이 미들웨어의 WebSocket을 통해 실시간으로 상태를 동기화합니다.

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant BE as Backend
    participant DB as SQLite DB
    participant MW as Middleware (Runtime)

    FE->>BE: POST /api/runs (workflowId 전달)
    BE->>DB: Run 상태 CREATED 저장
    BE->>MW: POST /api/v1/workflows/run (DSL JSON 전달)
    MW-->>BE: 실행 수락 및 Middleware Workflow ID 반환
    BE-->>FE: Run ID 응답 (모니터 페이지 진입)
    
    rect rgb(240, 248, 255)
        Note over FE, MW: 실시간 모니터링 및 상태 저장 (WebSocket)
        MW-->>FE: WS 이벤트 (node_status_change, graph_patch 등)
        FE->>FE: DAG 뷰 점멸 및 타임라인 상태 업데이트
        
        MW-->>BE: WS 이벤트 동시 브로드캐스팅 (백그라운드 스레드)
        BE->>DB: node_runs, run_events 지속 기록 (히스토리 재생용)
    end
    
    MW-->>BE: workflow_completed 이벤트
    BE->>DB: Run 최종 상태 (SUCCESS/FAILED) 업데이트
```

### 4.2 AI 기반 자연어 워크플로우 초안 생성 (AI Draft Pipeline)
사용자의 자연어 요청을 받아 LLM을 거쳐 중간 스펙(Pre-DSL)을 생성하고, 검증 및 컴파일을 통해 최종 에디터 DSL을 만드는 파이프라인입니다.

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant FE as Frontend
    participant Agent as Workflow Agent
    participant LLM as llama-server

    User->>FE: 자연어 프롬프트 입력 후 Generate 요청
    FE->>Agent: POST /workflow-agent/draft (요청 텍스트 전송)
    
    Agent->>Agent: 시스템 상태(Model Loaded, Skills Ready) 확인
    Agent->>Agent: 프롬프트 빌드 (Skill Catalog + 제약조건 + 유저 요청)
    
    Agent->>LLM: HTTP POST /v1/chat/completions
    LLM-->>Agent: 중간 스펙 JSON 반환 (Pre-DSL)
    
    rect rgb(255, 245, 230)
        Note over Agent: 검증 및 컴파일 파이프라인
        Agent->>Agent: 1. 비즈니스 규칙 및 도달성 검증 (Spec Validation)
        Agent->>Agent: 2. 최종 Editor DSL 형식으로 변환 (Compile)
        Agent->>Agent: 3. DSL 2차 문법 검증 (DSL Validation)
    end
    
    alt 검증 실패 시 (최대 2회 Repair)
        Agent->>LLM: 에러 로그 포함하여 수정(Repair) 요청
        LLM-->>Agent: 수정된 JSON 반환 및 재검증
    end
    
    Agent-->>FE: 최종 검증 통과된 DSL 반환
    FE->>FE: Layout 엔진으로 노드 배치 (Auto Layout)
    FE-->>User: 에디터 캔버스에 생성된 워크플로우 렌더링
```