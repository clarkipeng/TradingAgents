# Agent notes

The PI's fork of TauricResearch/TradingAgents, adding a global-event collector (`tradingagents/poller.py`, deployed on Fly) and an offline research harness (`tradingagents/research/`).

```bash
uv sync --locked --extra dev --extra poller
uv run --locked --extra dev --extra poller pytest -q
uv run --locked --extra dev ruff check .
```

- Touching Fly, the database, or a provider command: read `docs/production-runbook.md` "Credentials and diagnosis" first; some commands print credentials.
- Deploying or checking production: read `docs/production-runbook.md` "Deploy" or "Verify collection".
- Touching collection sources or the X budget: read `docs/global-event-v2.md` "1. Collect broad evidence".
- Touching snapshot, decide, label, or evaluate: read `docs/global-event-v2.md` "Leakage rules" and `TASTE.md` "Measurement".
- Touching the universe, prompts, or what a decision shows: read `TASTE.md` "Scope" and "Decisions".
- Adding a module, adapter, or broker: read `docs/future-platform-architecture.md` "Proposed module boundaries".
