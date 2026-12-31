<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/header-dark.svg">
  <img alt="multi-agent-orchestration: a team of agents that cannot loop forever" src="docs/readme/header-light.svg" width="100%">
</picture>

A small team of agents (research, critic, writer) answers a task under a fixed budget of handoffs and retries, so it always stops and says why.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme/run-dark.svg">
  <img alt="A real run: the trace of a task that finishes, and another stopped by its handoff budget" src="docs/readme/run-light.svg" width="100%">
</picture>

The three specialists are deterministic stand-ins, not language models: what you see working is the coordination, not the quality of the text.

## Try it

You need git and Python 3.12 or later.

```bash
git clone https://github.com/pabloalvarez99/multi-agent-orchestration && cd multi-agent-orchestration
python -m venv .venv && . .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -e .
python -m mao.task --task "Audit retrieval risk"
uvicorn mao.main:app                            # console at http://127.0.0.1:8000/
```

Or with Docker: `docker compose up --build`.

The console shows the outcome, the participants and the ordered trace: [screenshot](docs/assets/ui-done.png).

## What is different

- **Budgets always win.** The critic can send work back, but a handoff and retry ceiling ends the run with a typed outcome: [ADR-0003](docs/adr/0003-degraded-mode.md).
- **One voice.** Only the writer can produce the final answer: [ADR-0002](docs/adr/0002-writer-only-final.md).
- **The routing is data.** The graph and its limits live in a [policy file](policies/default-v0.3-characterization.json) whose hash is stamped on every trace.
- **Runs can be replayed.** The same task and seed give the same event sequence, and an exported trace can be checked offline: [ADR-0005](docs/adr/0005-versioned-process-local-traces.md).

## Limits

- No language model is used and nothing here shows that several agents beat one.
- Runs are kept in memory (the last 128). No authentication: run it locally.
- The research specialist can call [agentic-rag-research](https://github.com/pabloalvarez99/agentic-rag-research) over HTTP if you configure it; that is the only optional network path.
- There is no hosted demo; the earlier one is paused.

## How it works

```mermaid
flowchart LR
    T[Task] --> O[Orchestrator: budgets and policy]
    O --> R[Research] --> C[Critic]
    C -->|retry, at most 2| R
    C --> W[Writer] --> F[Final answer and trace]
```

[All commands and capability table](docs/USAGE.md) · [Architecture](docs/architecture.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md)

## License

[MIT](LICENSE).
