요청하신 `namu-studio` 프로젝트의 **종합 가이드 문서**입니다. 비개발자를 위한 사용자 가이드와 개발자를 위한 로컬 구동 가이드로 나누어 작성했습니다.

# namu-studio 종합 가이드 문서

---

## 1. User Guide (사용자 가이드)

namu-studio는 로봇의 작업 흐름(Workflow)을 직관적으로 만들고, 실행하며, 상태를 실시간으로 모니터링할 수 있는 플랫폼입니다.

**1. 대시보드(Dashboard)를 통한 현황 파악**
* 시스템에 접속하면 가장 먼저 대시보드가 나타납니다. 등록된 전체 워크플로우 개수, 총 실행 횟수, 성공률 등 핵심 통계를 한눈에 볼 수 있습니다 [1-4].
* 'Latest Run' 카드에서는 현재 실행 중이거나 가장 최근에 완료된 워크플로우의 상태와 소요 시간을 확인할 수 있으며, 'Recent Failures'를 통해 최근 실패한 작업을 빠르게 점검할 수 있습니다 [5-7].
> [그림: 가이드 스크린샷 자리]

**2. 새로운 워크플로우 생성 및 AI 초안(AI Draft) 활용**
* 화면 우측 하단의 '+' 버튼이나 사이드바의 'Workflow Editor'를 눌러 새 워크플로우를 생성합니다 [8].
* 하단에 위치한 **Workflow Agent Bar**에 "물체를 집어서 목표 위치로 옮겨줘"와 같이 원하는 작업을 자연어로 입력하고 'Generate' 버튼을 누르면, AI가 로봇 스킬을 조합해 워크플로우 초안을 자동으로 그려줍니다 [9-11].
> [그림: 가이드 스크린샷 자리]

**3. 캔버스 편집(Editor) 및 배포(Publish)**
* AI가 만든 초안을 수정하거나 직접 워크플로우를 구성할 수 있습니다. 좌측 'Category' 팔레트에서 로봇 스킬(Skill) 노드나 흐름 제어(Flow Control - 조건, 반복, 병렬 등) 노드를 드래그 앤 드롭으로 캔버스에 추가합니다 [12-15].
* 노드 간의 포트를 연결하고 각 노드의 파라미터(설정값)를 입력합니다. 편집이 완료되면 우측 상단 햄버거 메뉴(점 3개 아이콘)를 클릭하고 **'Publish'** 를 눌러 실행 가능한 버전으로 배포합니다 [16-18].
> [그림: 가이드 스크린샷 자리]

**4. 워크플로우 실행(Run) 및 실시간 모니터링(Monitor)**
* 배포된 워크플로우 화면 상단의 'Run' 버튼을 클릭하면 로봇 미들웨어로 실행 명령이 전달되며 실시간 모니터링 화면으로 전환됩니다 [19-21].
* 모니터 화면의 DAG(Directed Acyclic Graph) 뷰를 통해 현재 실행 중인 노드는 파란색 점멸(Running), 완료된 노드는 녹색(Success), 대기 중인 노드는 노란색(Waiting)으로 표시됩니다 [22-24].
* 노드를 클릭하면 우측 **Debug Panel**이 열리며, 해당 노드의 입력(Input) 및 출력(Output) 데이터와 로봇의 피드백을 상세히 확인할 수 있습니다 [25, 26].
> [그림: 가이드 스크린샷 자리]

**5. 실행 이력 조회(History) 및 리플레이(Replay)**
* 사이드바의 'Run History' 메뉴에서 과거의 모든 실행 기록을 시간, 상태별로 조회할 수 있습니다 [27, 28].
* 리스트에서 특정 실행 건을 클릭하면 모니터 페이지의 **리플레이 모드(Replay mode)**로 진입합니다. 'Play' 버튼을 눌러 당시의 실행 과정을 타임라인과 함께 처음부터 다시 재생하며 문제를 분석할 수 있습니다 [29-31].
> [그림: 가이드 스크린샷 자리]

---

## 2. Developer Guide (개발자 가이드)

로컬 환경에서 전체 프로젝트 시스템을 빌드하고 실행하기 위한 가이드입니다.

### 요구사항
* **Python 3.10 이상**, `pip` [32, 33].
* **Node.js**, `npm` (v22 권장) [34, 35].

**1. 백엔드(Backend) 환경 설정 및 실행**
백엔드는 Flask 기반 API 서버로 워크플로우 상태 관리와 미들웨어 프록시 역할을 합니다.
1. `backend` 디렉터리로 이동하여 가상환경을 생성하고 의존성을 설치합니다.
   ```bash
   cd backend
   pip install -r requirements.txt
   ```
   *(선택: 개발용 린터까지 설치 시 `pip install -e .[dev]`)* [36]
2. 로컬 테스트를 위해 루트 디렉터리 등에 환경 변수(`.env`)를 설정하거나 명령어 환경 변수로 주입합니다.
   ```env
   REPO_BACKEND=sqlite
   DB_PATH=./data/app.db
   EXECUTION_ENGINE=middleware
   MIDDLEWARE_BASE_URL=http://localhost:8000
   SEED_DATA=true
   ```
   *(참고: `SEED_DATA=true` 시 개발용 샘플 데이터가 로드됩니다.)* [37, 38]
3. 서버를 실행합니다 (기본 포트: 5000).
   ```bash
   python run.py
   ```
   [37]

**2. Mock 미들웨어(가상 로봇 런타임) 실행**
로봇이 연결되지 않은 환경에서 테스트하려면 Mock 미들웨어를 실행해야 합니다.
1. 백엔드가 실행 중인 터미널과 별개의 터미널을 열고 `backend` 디렉터리로 이동합니다.
2. 다음 명령어로 Mock 미들웨어를 실행합니다 (기본 포트: 8000).
   ```bash
   python -m mock_middleware
   ```
   *(VLM 동적 노드 테스트가 필요하다면 `MOCK_VLM_DYNAMIC_PATCH=true` 환경 변수를 켜고 실행합니다.)* [39, 40]

**3. 프론트엔드(Frontend) 환경 설정 및 실행**
프론트엔드는 Next.js 기반 UI를 제공합니다.
1. `frontend` 디렉터리로 이동 후 패키지를 설치합니다.
   ```bash
   cd frontend
   npm install
   ```
   [35]
2. `frontend/.env.local` (또는 `.env`) 파일을 생성하고 다음 환경 변수를 설정합니다.
   ```env
   NEXT_PUBLIC_USE_MOCK_API=false
   NEXT_PUBLIC_API_BASE_URL=http://localhost:5000/api
   NEXT_PUBLIC_MIDDLEWARE_BASE_URL=http://localhost:8000
   ```
   *(Mock API 어댑터를 사용하지 않고 로컬 백엔드/미들웨어를 바라보도록 합니다.)* [41, 42]
3. 개발 서버를 실행합니다 (기본 포트: 3000).
   ```bash
   npm run dev
   ```
   [41]

**4. Workflow Agent (자연어 처리 AI 서버) 실행 (선택사항)**
AI 기능을 로컬에 띄우려면 별도의 FastAPI 에이전트 서버 설정이 필요합니다.
1. `workflow-agent` 디렉터리로 이동하여 의존성을 설치합니다.
   ```bash
   cd workflow-agent
   python -m venv .venv
   source .venv/bin/activate
   pip install -e .
   ```
   [43]
2. 환경 변수(`.env`)를 다음과 같이 설정합니다.
   ```env
   WORKFLOW_AGENT_MODELS_CONFIG=config/models.example.yaml
   ```
   *(필요 시 `config/models.example.yaml` 파일 내 `llama_server_executable`과 `gguf_path` 등을 자신의 환경에 맞게 수정합니다.)* [44-46]
3. 에이전트 서버를 실행합니다 (기본 포트: 8000).
   ```bash
   workflow-agent
   # 또는 uvicorn workflow_agent.main:app --host 0.0.0.0 --port 8000
   ```
   이후 프론트엔드 `.env`에 `NEXT_PUBLIC_WORKFLOW_AGENT_BASE_URL=http://127.0.0.1:8000`을 추가하면 UI와 연동됩니다 [47, 48].

**5. Docker Compose를 통한 일괄 실행 (대안)**
위의 과정을 도커로 한 번에 구동할 수도 있습니다.
1. 프로젝트 루트에서 백엔드 및 프론트엔드 이미지를 빌드합니다.
   ```bash
   docker build -t namu-backend backend/
   docker build -t namu-frontend frontend/
   ```
   [49]
2. 다음 명령어로 스택을 백그라운드에서 실행합니다. (`RUN_MOCK_MIDDLEWARE=1` 환경변수 지원 가능)
   ```bash
   docker compose up -d
   ```
   접속은 앱: `http://localhost`, API: `http://localhost/api/` 경로로 사용 가능합니다 [50].