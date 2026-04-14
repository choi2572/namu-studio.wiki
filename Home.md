# namu-studio 프로젝트 시스템 구조 및 기술 스택 요약

Confluence 문서 상단 배포를 위한 `namu-studio` (Robot Workflow Authoring & Monitoring Tool) 프로젝트의 전체 시스템 아키텍처 및 기술 스택 요약입니다 [1].

## 목차
1. [시스템 개요](#1-시스템-개요)
2. [전체 기술 스택 (Tech Stack)](#2-전체-기술-스택-tech-stack)
3. [컴포넌트별 아키텍처 및 역할](#3-컴포넌트별-아키텍처-및-역할)
   - [3.1 Frontend (Next.js)](#31-frontend-nextjs)
   - [3.2 Backend (Flask)](#32-backend-flask)
   - [3.3 Workflow Agent (FastAPI + LLM)](#33-workflow-agent-fastapi--llm)
   - [3.4 Mock Middleware (실행 시뮬레이터)](#34-mock-middleware-실행-시뮬레이터)
4. [시스템 데이터 흐름 및 연동 (System Workflow)](#4-시스템-데이터-흐름-및-연동-system-workflow)

---

## 1. 시스템 개요
**namu-studio**는 로봇 워크플로우를 생성, 편집, 검증 및 배포하고, 실행 과정을 실시간으로 모니터링하거나 히스토리를 리플레이할 수 있는 **로봇 워크플로우 저작 및 모니터링 툴**입니다 [1]. 크게 사용자 인터페이스(Frontend), 메인 API 서버(Backend), LLM 기반 자연어 워크플로우 생성기(Workflow Agent), 그리고 로봇 미들웨어와의 통신 계층으로 구성되어 있습니다 [1, 2].

## 2. 전체 기술 스택 (Tech Stack)

### **Frontend**
* **언어 & 프레임워크:** TypeScript, Next.js (App Router), React 19 [3, 4]
* **상태 관리 & 데이터 페칭:** React Query (`@tanstack/react-query`) [4, 5]
* **스타일링:** Tailwind CSS, PostCSS [6-8]
* **테스트:** Playwright (E2E 테스트), Vitest (단위 테스트) [9-11]

### **Backend**
* **언어 & 프레임워크:** Python 3.10+, Flask, Gunicorn [12, 13]
* **데이터베이스:** SQLite (영구 저장) 또는 In-memory (개발/테스트용) [14, 15]
* **통신 프로토콜:** REST API, WebSocket (`flask-sock`, `simple-websocket`) [12, 13]
* **테스트 & 코드 품질:** Pytest, Ruff, Pylint [12, 16, 17]

### **Workflow Agent (LLM)**
* **언어 & 프레임워크:** Python 3.10+, FastAPI, Uvicorn [18]
* **LLM 런타임:** `llama.cpp` (llama-server), Qwen2.5 / Gemma4 모델 지원 [2, 19]
* **데이터 검증:** Pydantic (스키마 및 중간 스펙 검증) [18, 20]

---

## 3. 컴포넌트별 아키텍처 및 역할

### 3.1 Frontend (Next.js)
UI 계층을 담당하며, 개발 편의성을 위해 백엔드 없이도 동작할 수 있는 Mock API 어댑터를 내장하고 있습니다 [21, 22].
* **주요 기능:**
  * **Dashboard:** 전체 워크플로우 및 실행 상태(성공률, 최근 실패) 요약 제공 [23-25].
  * **Workflow Editor:** 노드 기반(DAG) 시각적 워크플로우 편집기, 드래그 앤 드롭, 조건/반복/병렬 분기 설정 [26-28].
  * **Monitor & History:** 실시간 WebSocket 통신을 통한 노드 실행 상태(`RUNNING`, `SUCCESS`, `FAILED`) 모니터링 및 과거 실행 기록 리플레이 [29-31].
* **구조:** `src/app`(라우팅), `src/features`(주요 도메인 로직 및 페이지), `src/components`(공통 UI), `src/api`(HTTP/Mock API 어댑터) [32].

### 3.2 Backend (Flask)
워크플로우와 실행(Run)에 대한 메타데이터 관리 및 미들웨어와의 실행 연동을 담당합니다 [33, 34].
* **주요 기능:**
  * 워크플로우 CRUD, 초안(Draft) 저장 및 검증, 배포(Publish) [34].
  * 워크플로우 실행(Start Run) 및 취소, Node 디버그 정보 수집 [35, 36].
  * 미들웨어 프록시: 프론트엔드의 요청을 받아 로봇 미들웨어로 명령을 전달(REST) [37, 38].
* **아키텍처 (Clean Architecture):** `api`(블루프린트), `adapters`(실행 엔진 어댑터), `domain`(데이터 모델), `repos`(SQLite/메모리 저장소), `services`(비즈니스 로직) 구조로 분리되어 의존성을 최소화합니다 [39-41].

### 3.3 Workflow Agent (FastAPI + LLM)
사용자의 **자연어 요청을 입력받아 정형화된 워크플로우 DSL(JSON)을 자동으로 생성**하는 AI 서비스입니다 [2, 42].
* **주요 기능:**
  * **Draft & Replan:** 자연어를 분석하여 로봇 스킬(Skill)이 조합된 DSL 생성 및 기존 워크플로우 수정 [43-45].
  * **Skill Sync:** 미들웨어에 등록된 최신 로봇 스킬(Catalog) 정보를 동기화받아 프롬프트 컨텍스트에 반영 [46-48].
  * **검증 & 컴파일:** LLM이 생성한 중간 스펙(Pre-DSL)을 파싱/검증하고, Namu 에디터에서 읽을 수 있는 최종 DSL로 컴파일(`spec -> DSL`) [49-51].
  * **Model Management:** 런타임 환경에 맞춰 Qwen, Gemma 등 백엔드 로컬 모델의 프로세스(`llama-server`) 실행 및 전환(Hot swap 불가, 재기동 방식) 관리 [52-54].

### 3.4 Mock Middleware (실행 시뮬레이터)
실제 로봇이나 미들웨어가 없는 개발/테스트 환경에서 **Run → Monitor → Replay 흐름을 테스트**하기 위해 제공되는 파이썬 모듈입니다 [55, 56].
* 워크플로우 DSL을 파싱해 가상으로 노드를 순차 실행하며, WebSocket을 통해 `node_status_change` 상태(진행률, 소요 시간 등)를 주기적으로 브로드캐스팅합니다 [57-59].

---

## 4. 시스템 데이터 흐름 및 연동 (System Workflow)

1. **워크플로우 저작 흐름 (AI Draft)**
   * `Frontend` ↔ `Workflow Agent` (FastAPI): 사용자가 자연어 프롬프트를 입력하면 Frontend가 Agent를 호출해 초안 DSL을 반환받아 에디터 Canvas에 렌더링합니다 [60, 61].
2. **워크플로우 배포 및 실행 흐름**
   * `Frontend` → `Backend`: 완성된 DSL을 Backend에 저장하고 Publish합니다 [35, 62, 63].
   * `Backend` → `Middleware`: Publish된 워크플로우를 실행(Run)할 때 Backend가 어댑터를 통해 Middleware REST API(`POST /api/v1/workflows/run`)를 호출하여 실행을 지시합니다 [64, 65].
3. **실시간 모니터링 흐름 (Live Monitor)**
   * `Middleware` → `Frontend` (WebSocket): 프론트엔드 모니터 페이지는 Backend를 거치지 않고 **Middleware의 WebSocket 포트로 직접 연결**하여 노드 상태 변화 이벤트(`node_status_change`, `graph_patch` 등)를 실시간으로 스트리밍 받아 DAG 뷰와 타임라인 테이블을 그립니다 [66-68].
   * `Middleware` → `Backend` (WebSocket daemon): Backend 내 백그라운드 스레드도 Middleware WS를 구독하여 모든 이벤트를 수신한 뒤, SQLite 데이터베이스(`node_runs`, `run_events` 테이블)에 영구 저장합니다 (히스토리 리플레이 용도) [69, 70].
