# 🔮 Polymarket Copy Trading Bot

![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)
![License MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Polymarket](https://img.shields.io/badge/exchange-Polymarket-blueviolet)

A production-grade Polymarket copy-trading ecosystem built for operators who want serious, hands-off automation. 

This is not a naive script that blindly mirrors a wallet. It is a robust algorithmic trading system that actively discovers profitable leaders, sizes trades based on dynamic risk policies, manages complex position lifecycle events, and executes reliably against the Polymarket CLOB.

---

## 💥 Why This Exists

Most copy-trading bots on the market are spiritually identical to a raccoon with root access. They blindly mirror leader trades, ignore live price drift, size positions with zero context, and become portfolio arsonists the second the market gets volatile.

This project was built to change that. I wanted a bot that I could trust to run while I sleep. The architecture reflects hard-earned production lessons:

- **🧠 Don’t blindly copy. Score and reconstruct first.**
- **⚖️ Don’t size from vibes. Size from balance, liquidity, and strict risk limits.**
- **🛡️ Don’t assume exits are simple. Manage the full position lifecycle.**
- **📊 Don’t run dark. Emit structured logs, health checks, and execute true reconciliation.**

---

## ⚙️ The Engines (Under the Hood)

The bot operates through specialized engines, each handling a distinct domain of the trading lifecycle. Here is what they do and why they matter:

### 🔍 Auto Trader Discovery Engine (NEW)
**What it is:** One automated funnel (`services/discovery/`) that shortlists wallets with H-Score, audits Wallet 360 across 1/3/7/15-day windows, validates recent trades and market quality, and builds a decay-weighted longitudinal rank.
**Why it's good:** Every threshold and coefficient lives in `config/trader_discovery.yaml`. A PostgreSQL roster applies consecutive-cycle hysteresis before promotion or demotion, and the same persisted rank feeds runtime trade decisions and bounded position sizing.

### 🧠 Copy Decision Engine
**What it is:** The brains behind signal translation (`CopyDecisionService`). It doesn't just buy when a leader buys. It perfectly reconstructs leader portfolios in real-time, calculates exact percentage sell-offs, and mimics partial exits or complex position scaling.
**Why it's good:** Leaders rarely enter and exit 100% of a position at once. A naive bot will buy the top and hold to zero. This engine ensures you scale out exactly when the leader trims their position, locking in profits flawlessly.

### 🛡️ Risk & Portfolio Engine
**What it is:** The financial firewall (`RiskEngine` & `balance_regime.py`). It enforces portfolio-aware sizing, daily maximum drawdown limits, position caps, and global kill switches.
**Why it's good:** It prevents you from getting wrecked. If a copied trader suddenly goes on tilt or makes a massive, illiquid bet, the Risk Engine overrides the signal, dynamically scales down your exposure, or rejects the trade entirely to protect your principal capital.

### ⚡ Execution & Reconciliation Engine
**What it is:** The execution layer connecting to the Polymarket CLOB V2 (`ExecutionService` & `ReconciliationService`). It handles asynchronous order submission, collateral readiness, and strict idempotency backed by PostgreSQL.
**Why it's good:** Network failures happen. WebSockets drop. This engine ensures institutional-grade reliability—meaning the bot will *never* double-copy a signal or lose track of a fill, even if the node crashes mid-execution. It reconciles expected states with on-chain reality at every startup.

---

## ⚡ Core Capabilities

* 🔍 **Trader Discovery & Ranking:** Automatically audits leaders across multiple windows, tracks longitudinal evidence, and stabilizes the active roster with hysteresis.
* 🎯 **Copy Decision Engine:** Reconstructs leader positions, calculates exact percentage sell-offs, and mimics partial exits flawlessly.
* 💰 **Portfolio-Aware Risk Sizing:** Adapts order sizes dynamically based on your available USDC, open exposure to the market/leader, daily drawdown limits, and max position caps.
* 🚧 **Orderbook Quality Gates:** Refuses to execute in thin, manipulated, or spread-gapped orderbooks. 
* 📈 **Profit Lock & Near-One Redemptions:** Dynamically protects unrealized gains and secures near-max resolution trims natively.
* 💾 **Idempotency & Reconciliation:** PostgreSQL-backed persistence ensures we never double-copy a signal, even if the node restarts mid-tick.
* 📝 **Structured Audit Logging:** Every decision, skip, fill, and rejection is cleanly logged in JSONL format for downstream analytics.

---

## 🛠️ Stack & Architecture

- **Language:** Python 3.11+ (3.13 unsupported).
- **Persistence:** PostgreSQL (positions, orders, fills, intents, reservations) — schema-versioned migrations.
- **Venue:** official unified `polymarket-client` SDK, pinned and isolated behind the typed gateway.
- **Composition root:** `bootstrap.py::build_app` validates config, initializes PostgreSQL, and wires the shared graph; `app.py::main` adds per-user runtimes.
- **Execution:** `interfaces.clob_gateway.ClobGateway` (port) → `integrations.polymarket.clob_v2_gateway` (adapter) → `services.executionService.ExecutionService` + `services/execution/` subsystem.
- **Coordination:** canonical `domain.position_key.PositionKey` everywhere; `services.positionActionCoordinator.PositionActionCoordinator` serialises per-position actions at runtime.
- **Reconciliation:** `ReconciliationService` owns terminal settlement; startup reconciliation runs before risk and trade loops.
- **Market data:** REST book snapshots are execution authority; market/user WebSockets maintain background state, subscriptions, and lifecycle events. Decisions fail closed on stale metadata.
- **Config:** immutable `config.app_config.AppConfig`, layered from YAML, mode-0600 secrets, and nested process overrides.
- **Observability:** `services.healthServer` exposes `/health`, `/ready`, `/metrics`; structured JSONL audit logs.
- **Operator CLI:** `bot.py` → `bot_cli.main` → `doctor`, `config`, `reservations`, `stale-locks`, `drift`.

---

## 📖 Operator Documentation

Read these in order:

1. [`docs/00-read-this-first.md`](docs/00-read-this-first.md) — what the bot is and is not.
2. [`docs/02-configuration.md`](docs/02-configuration.md) — full typed-config reference.
3. [`docs/03-paper-trading.md`](docs/03-paper-trading.md) → [`docs/04-live-trading.md`](docs/04-live-trading.md) — paper soak then live cutover.
4. [`docs/runbooks/00-index.md`](docs/runbooks/00-index.md) — incident runbooks (CLOB outage, WSS outage, circuit breaker open, stale locks, reconciliation drift, manual / off-bot drift).
5. [`docs/architecture.md`](docs/architecture.md) — canonical architecture overview.

---

## 🚀 Getting Started

### 1. Install the Bot

For a native run, use Python 3.11 or 3.12. If Docker Compose will run both
services, skip to configuration.

**Using `uv`**

```bash
uv sync --frozen --python 3.12 --extra dev
source .venv/bin/activate
```

**Using `pip`**

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install --no-deps -e .
```

### 2. Configure

From the deployment directory, create any missing local configuration files.

```bash
test -e config/runtime.local.yml || cp config/runtime.local.example.yml config/runtime.local.yml
test -e secrets.env || cp secrets.env.example secrets.env
chmod 600 secrets.env
```

In `config/runtime.local.yml`, set `wallet.funder_address` to your public
wallet address, replace the placeholder in `leader.wallets` with the wallets
you want to follow, and keep `execution.trading_mode: paper` for the first run.

Set the connection in `secrets.env` using the database name, login role, and
password you will use in PostgreSQL. The default name and role are
`polymarket_copytrading_python` and `bot`.

```dotenv
PMCOPY__DATABASE__DSN=postgresql://bot:replace-with-your-password@localhost:5432/polymarket_copytrading_python
PMCOPY__NETWORK__RPC_URL=https://polygon-mainnet.g.alchemy.com/v2/your-api-key
```

Use a working Polygon HTTPS RPC URL for the startup checks. If you use
on-chain detection, set `PMCOPY__ONCHAIN_DETECTION__ONCHAIN_WS_URL` to the
provider's Polygon WebSocket URL.

Use `localhost` when running the bot on the host, including when only
PostgreSQL runs in Docker. Use `postgres` as the host when both services run in
Compose. Percent-encode reserved characters in the DSN password.

For the Compose PostgreSQL service, also set `POSTGRES_PASSWORD` in
`secrets.env` to the same password in its original, unencoded form.

Paper mode uses the public funder address. Live mode uses
`PMCOPY__WALLET__PRIVATE_KEY` for authentication. The SDK derives the CLOB
credentials in memory and signs for the Deposit Wallet with signature type 3.
See the [live trading guide](docs/04-live-trading.md) for setup and the separate
database-backed resume command.

### 3. Set Up PostgreSQL

If the database in the DSN already exists, verify that the configured role
can log in and manage the bot's schema, then continue to startup.

#### Native PostgreSQL

Install PostgreSQL 16 and the `psql` client for your OS. If your Linux package
provides a `postgresql` systemd service, start it with
`sudo systemctl start postgresql`.

Open `psql` as the local PostgreSQL administrator. On a typical Linux setup,
use `sudo -u postgres psql -d postgres`. Check for the role and database using
your names from the DSN.

```sql
\du bot
\l polymarket_copytrading_python
```

If the role is missing, create it and enter the DSN password when prompted.

```sql
CREATE ROLE bot LOGIN;
\password bot
```

If the database is missing, create it with the bot role as owner, then exit
`psql` with `\q`.

```sql
CREATE DATABASE polymarket_copytrading_python OWNER bot;
```

Verify the login from the shell. Enter the same password when prompted.

```bash
psql -h localhost -p 5432 -U bot -d polymarket_copytrading_python -W -c 'SELECT current_database(), current_user;'
```

#### PostgreSQL in Docker Compose

```bash
docker compose up -d --wait postgres
```

On an empty volume, Compose creates the `bot` role and
`polymarket_copytrading_python` database using `POSTGRES_PASSWORD`. An existing
volume retains its databases and passwords, so use the credentials already
configured for that database.

### 4. Start the Bot

Run these commands from the deployment directory so the bot can load
`secrets.env` and `config/runtime.local.yml`.

`pmcopy trading status` applies the schema migrations before displaying the
trading state. Run it before `doctor` on a new database. Live order submission
starts paused on a fresh database.

**Run the bot on the host**

```bash
source .venv/bin/activate
pmcopy config validate
pmcopy trading status
pmcopy doctor --paper
pmcopy run
```

With the metrics server enabled, run
`curl -sS -i http://127.0.0.1:9102/health/ready` from another terminal.
An HTTP 503 response lists the readiness checks that are still failing.

**Run both services in Docker Compose**

Set the DSN host to `postgres` and complete the PostgreSQL setup above before
starting the bot. On a fresh Compose deployment, the `chown` step makes
the host `log/` directory writable by the container's `botuser`.

```bash
mkdir -p log
docker compose build bot
docker compose run --rm --no-deps --user root --entrypoint chown bot botuser:botuser /app/log
docker compose run --rm --entrypoint pmcopy bot trading status
docker compose run --rm --entrypoint pmcopy bot doctor --paper
docker compose up -d bot
docker compose logs -f bot
```

### 5. CLI Tools & Testing
The bot includes an Operator CLI for manual interventions and checks:
```bash
source .venv/bin/activate
pmcopy doctor --paper
pmcopy drift
pmcopy rotate-traders
pmcopy trading status
```
Run the test suite to ensure everything is functioning perfectly:
```bash
pytest -q
```

---

## 🐛 Bug Reports

If you encounter a bug, unexpected behavior, or a crash, please help improve the bot by opening a [GitHub Issue](https://github.com/kvzsolt/Polymarket-Copy-Trading-Bot-Python/issues/new). Include as much detail as possible:

- Steps to reproduce the issue
- Expected vs. actual behavior
- Relevant log snippets (redact any sensitive data like private keys or wallet addresses)
- Your Python version and OS

Bug reports are the fastest way to help this project improve — every report matters.

---

## 🤝 Contributing

Contributions are absolutely welcome! Whether it's a bug fix, a new feature, or documentation improvements, we'd love to have your input. Let's build the best copy-trading engine together.

1. **Fork the repository** 
2. **Create a feature branch** (`git checkout -b feature/amazing-new-feature`)
3. **Commit your changes** (`git commit -m 'feat: add amazing new feature'`)
4. **Push to the branch** (`git push origin feature/amazing-new-feature`)
5. **Open a Pull Request**

---

## 🗺️ Roadmap
**Trade detection via blockchain transactions**
**Improve execution flow**
**Fix known bugs, like risk management timeout**
**Longitudinal trader discovery and stable roster selection**
**Simplify codebase, refactor**

## Rust version
A version written in Rust, with all functions, logic, mechanism ported is coming soon, with much faster detection and execution time, make it able to copy nearly every type of traders.
---
*Disclaimer: This software is for educational and experimental purposes only. Trading involves risk, and this system does not guarantee profit. You can and may lose money. Run at your own risk.*
