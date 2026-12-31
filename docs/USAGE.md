# Using multi-agent-orchestration

## Run it

No API key or hosted provider is used.

Run it locally:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
uvicorn mao.main:app --reload
```

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) for the accessible task console. It
shows terminal status, Writer output, participants, handoff/retry accounting, request ID, and
the ordered trace.

```bash
curl http://127.0.0.1:8000/health
# {"status":"ok"}

curl -s -X POST http://127.0.0.1:8000/v1/tasks \
  -H "content-type: application/json" \
  -d '{"task":"Audit retrieval risk","budget":{"max_handoffs":8}}'
```

Run the actual free orchestration path as a library:

```python
from mao.orchestrator import run_task

result = run_task("Audit retrieval risk")
print(result.model_dump_json(indent=2))
# status=done, one bounded Critic -> Research retry, Writer-authored result
```

The CLI and offline scorecard use the same path:

```bash
python -m mao.task --task "Compare hybrid vs dense retrieval"
python -m mao.evals.run --pretty
```

## The console

![Completed Writer path with the ordered specialist trace](assets/ui-done.png)

*Deterministic fake specialists. Not a quality claim.* The capture shows the actual local UI:
three handoffs, Writer-owned final output, 11 ordered events, and a normalized display-only
request ID. Runtime request IDs remain unique.

The bounded failure path and longer Critic retry timeline are preserved in
[SHIP](SHIP.md#generated-ui-evidence). Regenerate every committed PNG and its SHA-256
manifest with:

```bash
pip install -e ".[docs]"
playwright install chromium
python scripts/capture_ui.py
```

![Replay panel with run ID and versioned trace endpoints](assets/ui-replay.png)

## Replaying a run

Each API/UI task is addressable during its process lifetime through
`GET /v1/runs/{id}` and `GET /v1/runs/{id}/trace`. Trace schema 1 uses logical
`ts_offset_ms` values so same task + seed produces an exactly comparable event sequence; see
[ADR-0005](adr/0005-versioned-process-local-traces.md). This is a bounded 128-run FIFO,
not durable storage. After recycle, use **Load trace JSON** in the console or:

```bash
python -m mao.replay path/to/export.json   # exit 0 valid schema-1, 2 invalid
```

Client-side file replay and season **trace packs** are the durable path — not Vercel KV/Postgres
([ADR-0006](adr/0006-client-side-file-replay.md), [ADR-0007](adr/0007-policy-as-data.md)).
Open the policy console (`/ui/policy` on a local run) for the committed graph
and hash. Isolation metrics: [isolation-sim.html](assets/isolation-sim.html) (plumbing label).

## Optional remote Research

The remote specialist is opt-in. An empty setting never changes the fake default:

```bash
export AGENTIC_RAG_URL="http://127.0.0.1:8001"
curl -s -X POST http://127.0.0.1:8000/v1/tasks \
  -H "content-type: application/json" \
  -d '{"task":"Compare hybrid and dense retrieval","research":"http"}'
```

P3 sends one bounded `POST /v1/research` with P2's fake retriever by default. Missing
configuration is a typed `409 capability_missing`; timeout, transport, HTTP, or response
contract failures terminate as `degraded`. The P2 trace is not copied into the final result.

## Docker

```bash
docker compose up --build
# UI: http://127.0.0.1:8000/  API: http://127.0.0.1:8000/docs
```

The image uses Python 3.12 slim and runs Uvicorn as an unprivileged user. This compose file
operates P3 alone; it is not the portfolio-wide P5 topology.

## What exists

| Capability | State |
| --- | --- |
| Fake Research → Critic → Writer workflow, budgets, Writer-only final | **LIVE** |
| JSON API, CLI, accessible UI, request IDs, ordered trace | **LIVE** |
| Versioned trace replay + bounded last-128 run lookup | **LIVE (process-local)** |
| Offline file replay (UI + `python -m mao.replay`) | **LIVE (client-side)** |
| Optional P2 HTTP Research, fail-closed to `degraded` | **LIVE (opt-in)** |
| 12 routing goldens + 2 boundary + 4 chaos cases, billed `$0` | **LIVE** |
| Ruff + mypy + pytest + evals in empty-key CI | **LIVE** |
| Non-root Docker image and standalone Compose | **LIVE** |
| Hosted credential-free console and API | **OFFLINE** since November 2026 — `pax-orchestration.vercel.app` (Vercel project paused) |
| Hosted models, remote-process isolation, multi-agent quality uplift | **PLANNED / not claimed** |
| Public [`v0.2.0`](https://github.com/pabloalvarez99/multi-agent-orchestration/releases/tag/v0.2.0) GitHub release | **LIVE** |
| Public [`v0.3.0`](https://github.com/pabloalvarez99/multi-agent-orchestration/releases/tag/v0.3.0) GitHub release | **LIVE** (file replay) |
