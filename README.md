# AutoHeal Enterprise

**AI-assisted self-healing for Docker containers, with a safety gate between the AI and your infrastructure.**

AutoHeal watches container logs, asks Google Gemini to classify failures and propose a fix, and only then decides whether that fix may run automatically, needs human approval, or must be blocked.

`Python` · `Google Gemini` · `Docker` · `FastAPI` · `React` · `PostgreSQL` · `Nginx`

<!-- Add a dashboard screenshot or short GIF here, for example:
![AutoHeal dashboard](docs/dashboard.png)
-->

## My Contribution

AutoHeal is a team project. I worked on:

- **AI engine** (`ai_engine/`): Gemini-based remediation decisions, prompt building, redaction of sensitive values and response validation.
- **Remediation layer** (`executor/`): the GREEN/YELLOW/RED safety gate, Docker actions and audit logging.

The other components were built with my teammates.

## Highlights

- **Live log monitoring:** streams logs from running containers and emits detected failures as structured events.
- **AI remediation decisions:** Gemini proposes an action, and the response is validated before it moves on.
- **Redaction before the model call:** sensitive values are removed from log events before they are sent to Gemini.
- **Guarded execution:** a whitelist plus confidence and severity rules classify every action as GREEN, YELLOW or RED.
- **Human in the loop:** YELLOW actions wait in an approval queue.
- **Visibility:** a React dashboard shows container status, incidents, actions, metrics and approval requests.

## Architecture

```mermaid
flowchart LR
    C[Docker containers] -->|log stream| M[Log Monitor]
    M -->|failure events, NDJSON| A[AI Engine]
    A <-->|redacted event / decision| G[Gemini API]
    A -->|validated decision, NDJSON| S{Safety Gate}
    S -->|GREEN| E[Execute action]
    S -->|YELLOW| Q[(Approval queue)]
    S -->|RED| B[Blocked]
    E --> C
    S --> L[(Audit log)]
    Q --> API[FastAPI]
    L --> API
    API <--> UI[React dashboard]
```

The three pipeline stages are separate processes connected by Unix pipes. Each one reads and writes newline-delimited JSON (NDJSON), so a stage can be run and inspected on its own.

## Safety Model

The AI output is treated as an **untrusted recommendation**. The executor's safety gate, not the model, determines whether anything runs.

| Level | What happens |
|-------|--------------|
| 🟢 **GREEN** | The permitted action runs automatically |
| 🟡 **YELLOW** | The action is placed in the approval queue for an operator |
| 🔴 **RED** | The action is rejected and not executed |

> ⚠️ The executor can perform real Docker actions. Run it only against containers and environments you are authorized to administer.

## Getting Started

### Prerequisites

- Python 3.10 or newer
- Node.js and npm
- Docker Engine, running and accessible to your user
- A Gemini API key

### Installation

```bash
git clone https://github.com/upthemaster/autoheal-enterprise.git
cd autoheal-enterprise

python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install \
  -r ai_engine/requirements.txt \
  -r executor/requirements.txt \
  -r log_monitor/requirements.txt \
  -r api_dashboard/backend/requirements.txt

npm --prefix api_dashboard/frontend ci
```

The multi-line commands use Bash syntax. In PowerShell, write each command on a single line.

Create a `.env` file in the repository root:

```dotenv
GEMINI_API_KEY=your_gemini_api_key
```

The `.env` file is git-ignored. Never commit your key.

## Usage

### 1. Start the demo environment

This starts the demo app, PostgreSQL and Nginx.

```bash
docker compose -f test_environment/docker-compose.yml up --build -d
```

### 2. Run the self-healing pipeline

```bash
python log_monitor/monitor.py | \
  python ai_engine/decision_engine.py | \
  python executor/executor.py
```

It runs until you press Ctrl+C. Data flows through standard output as NDJSON, and status messages go to standard error.

### 3. Start the dashboard

```bash
# Terminal A: API
cd api_dashboard/backend
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

```bash
# Terminal B: frontend
cd api_dashboard/frontend
npm start
```

| Service | URL |
|---------|-----|
| Dashboard | http://localhost:3000 |
| API | http://localhost:8000 |
| Health check | http://localhost:8000/health |
| Interactive API docs | http://localhost:8000/docs |

### 4. Trigger a failure

```bash
python log_monitor/injectors/inject_connrefused.py --container autoheal_app
```

The injector writes a failure into the container's logs. Watch it move through the pipeline and appear on the dashboard.

Other injectors in `log_monitor/injectors/`:

| Script | Simulates |
|--------|-----------|
| `inject_connrefused.py` | Connection refused |
| `inject_oom.py` | Out of memory |
| `inject_diskfull.py` | Disk full |
| `inject_http500.py` | HTTP 500 errors |
| `inject_error.py` | Generic error |

To stop the demo environment:

```bash
docker compose -f test_environment/docker-compose.yml down
```

## Configuration

| Variable | Purpose | Default |
|----------|---------|---------|
| `GEMINI_API_KEY` | Gemini access (required) | none |
| `REACT_APP_API_URL` | API URL used by the frontend | `http://localhost:8000` |
| `AUTOHEAL_AUDIT_LOG` | Audit log path read by the API | `audit_log.jsonl` in the root |
| `AUTOHEAL_APPROVAL_QUEUE` | Approval queue path read by the API | `approval_queue.jsonl` in the root |

## Project Structure

```text
autoheal-enterprise/
├── log_monitor/              # Stage 1: log streaming and failure detection
│   ├── monitor.py
│   ├── detector.py
│   ├── event_builder.py
│   ├── injectors/            # Demo failure injectors
│   └── tests/
├── ai_engine/                # Stage 2: Gemini decisions
│   ├── decision_engine.py
│   ├── sanitizer.py
│   ├── prompt_builder.py
│   ├── gemini_client.py
│   ├── response_parser.py
│   └── tests/
├── executor/                 # Stage 3: safety gate and execution
│   ├── executor.py
│   ├── safety_gate.py
│   ├── action_map.py
│   ├── dependency_manager.py
│   ├── audit_logger.py
│   └── tests/
├── api_dashboard/
│   ├── backend/              # FastAPI service
│   └── frontend/             # React dashboard
├── test_environment/         # Demo app, Nginx and Compose file
└── viewer.py                 # Local log viewer
```

## Testing

```bash
python -m pytest ai_engine/tests
python -m pytest executor/tests
python -m pytest log_monitor/tests
```
