# Agent notes

Repo mechanics only; judgment is in `TASTE.md`.

This is the PI's fork of TauricResearch/TradingAgents: the upstream multi-agent framework (`tradingagents/graph/`, `tradingagents/agents/`, `cli/`) plus the PI's global-event collector and research harness (`tradingagents/poller.py`, `tradingagents/research/`, `tradingagents/research_protocol.py`, `scripts/`, `fly.toml`).
Operations are in `docs/production-runbook.md`, the research contract and its limits in `docs/global-event-v2.md`, and the target design in `docs/future-platform-architecture.md`.

## Build and test

```bash
uv sync --locked --extra dev --extra poller
uv run --locked --extra dev --extra poller pytest -q
uv run --locked --extra dev ruff check .
```

CI (`.github/workflows/ci.yml`) also runs Python 3.10 to 3.13, a clean install without extras, the production poller image build, and the collector contracts on PostgreSQL 16 behind PgBouncer.

## Sharp edges

- Secrets here include database URLs and connection strings, bearer tokens, webhook URLs, and raw environment variables: report only secret names, presence booleans, digests, and fixed-vocabulary outcomes.
- Never run `fly mpg status --json` or emit raw `fly mpg status` output: it can carry plaintext database credentials.
  Redact any Fly or database diagnostic inside the same process before it prints; the runbook's "Configuration" lists the safe commands.
- Production deploys go only through `scripts/deploy_collector.sh` from a clean committed tree, never around its preflight or health gate.
- X requests cost money: diagnose with `tradingagents-poller --audit` or `--stats`, or an isolated database or network probe, never a command that fetches from a provider.
