# Contributing

Bug reports and fixes are welcome. No key and no account is needed.

```bash
python -m venv .venv && . .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -e ".[dev]"
ruff check .
mypy src/mao
pytest
python -m mao.evals.run
```

CI runs those checks and starts the Docker image to run one task in it. Keep the default path
free of keys and network calls, and write a decision with a rejected alternative into
`docs/adr/`.
