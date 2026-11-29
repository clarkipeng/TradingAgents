# Global-event research contract

This is the home for the global-event experiment: what it claims, what is built, and its limits.
Operating the collector is in [`production-runbook.md`](production-runbook.md); the frozen protocol itself is `GLOBAL_EVENT_V2_PROTOCOL` in `tradingagents/research_protocol.py`.

## Status

This is a research design, not a validated trading strategy.
No completed experiment in this repository demonstrates alpha, profitability, or readiness for live capital.

It asks a narrow question: can a small, point-in-time sample of broad world news and public reaction improve a synchronized portfolio forecast beyond simple market and price-only baselines?

## How this differs from upstream TradingAgents

The [upstream TradingAgents paper](https://arxiv.org/abs/2412.20138) calls a committee of analyst, debate, trader, risk, and portfolio-manager agents for one named ticker and date; its contribution is the multi-agent firm simulation.

This fork adds a separate experiment:

- discovery begins with broad global themes and trends, not tickers, company feeds, or investor-relations material;
- the model receives one time-bounded market-wide evidence snapshot and produces cross-sectional forecasts in one structured call per experimental arm;
- deterministic code, not an LLM persona, turns forecasts into a constrained portfolio;
- snapshots, decisions, later outcomes, baselines, costs, and statistical tests are linked as reproducible artifacts.

It is a point-in-time global-event evaluation harness, not a new forecasting algorithm: strongly differentiated from upstream, moderately novel against the quantitative-research literature.
Immutable data, content hashes, portfolio constraints, cost models, bootstrap tests, and multiple-testing corrections are established methods; never claim this project invented them or is the first leakage-aware LLM trading study.

## Lean flow

```text
collector -> immutable snapshot -> offline decide -> offline label -> evaluate
```

### What is implemented now

The collector and the `tradingagents-research` CLI enforce this ordering with content-addressed filesystem artifacts.
Snapshot creation applies publication, receipt, exact prior-day X-cycle, selection, and query-coverage checks.
Decision generation imports no outcome provider, validates the selected evidence and grounded bundle independently of the model adapter, requires declared checkpoint metadata to predate the tested cutoffs, accepts the `global_events` and `without_public_reaction` arms, and carries failed dates forward visibly.
Labeling accepts only a committed decision ID, and evaluation verifies the exact object, decision, and label references.

The evaluator reports, for one decision batch, a costed strategy path, benchmark path, drawdown, turnover, missingness, and a Newey-West mean diagnostic: a boundary and accounting smoke test.
It does not yet orchestrate all baselines, ablations, walk-forward folds, bootstrap intervals, multiplicity correction, or one-time holdout access.
Import separation is not an OS security boundary; run phases with separate credentials and artifact permissions for stronger isolation.
Until the gaps under "Interpretation limits" close, every output is exploratory, not confirmatory.

### 1. Collect broad evidence

The single deployed worker polls general, world, business, and technology news feeds across several regions.
Its frozen topic families cover rates, trade, politics and geopolitics, companies and the economy, technology, and energy.
Queries never name a portfolio ticker or issuer.

The query-free topic selector is part of the collection contract.
Its text normalization, story clustering, trend matching, query construction, ranking weights, category representation, and tie-breaks live in one immutable discovery policy.
Changing any of those rules creates a new collection identity; editing an identity-history explanation does not.

The editorial-news core is deliberately conservative: AP, BBC, France 24, NPR, Reuters, and Sky News (`GLOBAL_EVENT_V2_INDEPENDENT_EDITORIAL_SOURCES`).
A successful response may contain zero eligible stories and keeps exact `0`/`[]` lineage; a raw empty or failed response is unhealthy; neither may relax the source policy.

X is a bounded public-reaction channel, not a representative opinion poll.
The daily budget permits at most two trend requests and three searches of ten posts each.
Selection caps repeat authors, discourages automated-looking activity, and excludes verified business and government accounts.
It freezes each author's name, description, URL and entities, parody flag, and identity-verification flag, then rejects any parody label or organization or leadership language before formal eligibility.
This screen is a heuristic, not proof that every remaining account is an unaffiliated person: profile text is self-reported, and an unverified organization can omit identifying language.
The frozen inputs make that residual error measurable, so a later policy version can improve the classifier without rewriting history.
The X adapter accepts the documented legacy and current metric names but stores one canonical counter shape.
One immutable request policy, shared by the adapter and the collection manifest, binds the endpoints, ordering, language and reply/retweet exclusions, result bounds, requested fields and expansions, verified-type prefilter, and automation-risk formula.
Ticker-specific recency search is a separate non-global mode.

The once-per-UTC-day X attempt starts only between 21:00 and 23:45 UTC.
That places collection at or after the latest possible regular XNYS close while leaving the hourly worker several chances before the day ends.

Two versioned shadow streams collect broader discovery telemetry without changing the frozen experiment:

- **Public sources**, once per UTC day: four broad GDELT category samples and one bounded Hacker News top-feed sample.
  GDELT uses explicit UTC windows, ignores provider tone, filters likely company-authored articles with the core collector's predicate, and stores a content-bound response manifest.
  Hacker News stores the ordered feed manifest plus the rank, score, and comment count of its sampled stories; a first-party outbound link is kept but labeled, never treated as independent editorial evidence, since the signal is the community ranking.
- **X shadow**, after a complete formal X cycle: the top five UK and India trends and at most three 166-hour recent-count series for the already-stored discovery queries, with no extra posts or profiles.
  The count window ends at a completed UTC hour, one hour inside X's rolling seven-day limit, and each count snapshot links to its formal discovery decision and capture time.
  The series is available only with its terminal receipt; hourly bins are never observations available at their own times.
  At the 2026-08-08 rate snapshot (`tradingagents/dataflows/x_shadow.py`) it adds at most $0.115 a day before deduplication, for a formal-plus-shadow ceiling of $1.165 a day; X's Developer Console is authoritative if rates change.

Shadow streams have their own content-addressed protocol, semantics, and daily-cycle IDs.
Their rows are excluded from formal source allowlists, query coverage, X availability, snapshots, forecasts, and release health, and a shadow failure cannot relax or invalidate formal evidence.
Shadow data can inform a future preregistered protocol only after corroboration and an explicit version change, never retroactively.

### 2. Freeze an immutable snapshot

Every provider attempt gets a receipt.
Every retained item records its publication time and the time this system first received it.
Fetched content is content-addressed, and a snapshot commits the complete eligible lineage at a declared decision cutoff.

Receipts carry a narrow collection-protocol ID and a separate stored-semantics ID covering only requests, admission rules, normalization, lineage, and wire formats.
Alerting, pooling, deployment code, and the forecasting experiment are excluded, so operational maintenance cannot make an equivalent day look like missing evidence; the Git build is recorded separately.
Forecast, portfolio, and evaluation artifacts use the full experiment-protocol ID.
It binds the current collection and stored-semantics IDs, the chronological compatibility ledger with each pair's frozen daily X cycle shape, and the `current, then newest compatible to oldest` precedence rule; only the human explanation on each ledger entry is excluded, as it is from X availability artifacts.

A snapshot is useful only if it can be rebuilt without asking a live provider what used to be present, so historical provider IDs are not enough.
Each exact Google News RSS rendering is stored under a stable content-vintage ID alongside the provider cluster ID.
Snapshot selection uses the latest database-observed eligible vintage at the cutoff and keeps superseded revisions in append-only lineage.
This protects the collected news path from provider edits; it does not claim every external source has a bitemporal API.

### 3. Decide offline and outcome-blind

The decision runner reads only a committed snapshot and frozen protocol inputs.
It extracts global events and forecasts the whole fixed universe; a deterministic allocator then applies gross, position, sector, cash, and turnover constraints.
Within an outcome-blind batch, abstaining keeps the prior committed target; it neither forces liquidation nor observes post-return drift.

The decision artifact binds at least:

- snapshot and protocol IDs;
- universe and prior-position IDs;
- exact prompt and input hashes;
- code and build identity;
- model artifact identity and training cutoff;
- the raw structured response and allocated targets.

A provider model name or mutable API alias is not a frozen checkpoint, and LangGraph checkpoints only resume program state.
The CLI rejects declared checkpoint dates that overlap the experiment and checks the model identity the provider returns, but the checkpoint file is a validated declaration, not proof of a hosted model's weights or training data.
A credible historical test needs a locally archived model whose training cutoff predates the tested period, or equivalent provider evidence for an immutable checkpoint.
Until then, the harness can test data-side timing and prospective behavior but cannot make a strong historical no-leakage claim.

### 4. Attach outcomes later

Labels are computed only after targets are committed.
Every strategy uses the same next-session entry, holding horizon, price vintage, corporate-action treatment, and cost model, and labeling never invokes the model or rewrites a decision.

The current yfinance adapter stores and hashes the adjusted values it sees at labeling time: reproducible, but not point-in-time, since Yahoo's adjusted history can be revised.
The collector should eventually snapshot raw prices, adjustments, and calendars daily, or the project should use a genuinely versioned market-data provider.

### 5. Evaluate the portfolio

The confirmatory evaluation is synchronized across the full universe.
The champion is compared with news-only, public-reaction-only, market or inverse-volatility, equal-weight, momentum, stale-input, and shuffled-input controls under the same execution and cost assumptions.
Walk-forward folds use an embargo at least as long as the outcome horizon, and the final holdout is opened once, never tuned against.

Report coverage and missing decisions alongside return, drawdown, turnover, Sharpe, benchmark-relative performance, and cross-sectional diagnostics.
Use HAC uncertainty estimates, block bootstrap intervals, and a declared multiple-testing correction where their assumptions fit; they reduce overclaiming but cannot rescue a small or biased sample.

## Leakage rules

For a decision cutoff at time `t`:

1. Require `published_at < t` and `received_at < t` for every evidence item.
2. Read a committed content vintage, never the source's current rendering, and never call a live source while replaying a snapshot.
3. Keep current fundamentals, revised macro series, prediction markets, adaptive decision memory, and realized outcomes out unless point-in-time versions exist.
4. Give the decision process no database role, view, file, or prompt containing post-cutoff labels.
5. Commit targets before outcome access, and make retries append-only and visible.
6. Freeze the universe and delisting rules before evaluation; a present-day list creates survivorship bias.
7. Freeze the model artifact and its training cutoff; prompt instructions cannot control parametric memory.
8. Keep research folds and the final holdout separate, and never revise the protocol after seeing holdout efficacy.

## Interpretation limits

- The source mix is English-language and predominantly Western: a narrow editorial core and selected X reaction, not global population sentiment.
- The fixed universe is twenty large US companies, so results need not generalize to smaller firms, other markets, or other eras.
- Content hashes prove identity and lineage, not truth, and citation presence is not fact-checking.
- Clustering and source-diversity ranking are heuristics, not information-gain maximization.
- Separate stochastic calls per ablation add sampling variance; counterbalancing call order helps but does not replace preregistered replicates or sensitivity analysis.
- Content addressing makes reruns visible but does not choose a canonical first attempt: the filesystem store has no durable first-attempt registry, so preserve every artifact and never pick among reruns until an append-only attempt registry and an enforced selection rule exist.
- Labels lack captured price vintages (section 4), and the model artifact is declared, not verified (section 3).
- The protocol still needs an ex-ante power analysis before a confirmatory run.

The honest success condition is evidence that the full, costed portfolio beats the declared controls out of sample and survives leakage audits.
Until then the output is a research dataset and a falsifiable hypothesis, not a trading product.
