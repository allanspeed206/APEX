# PROJECT APEX

Modular algorithmic trading research, decision-support, risk-management, and execution platform.

- **Phase 1:** Forex via MetaTrader 5 (MT5) — **Demo / Paper mode only**.
- **Phase 2:** Deriv Options integration (`backend/app/deriv/`) — isolated demo-only adapter (`/ws/demo`), distinct strategies, EV pricing model, and separate `DerivRiskGuardian` (Milestone 13, mocked-verified; live demo opt-in).

> **Safety Notice:** Demo/paper mode is the default, live trading is hard-blocked in both Python and the native MQL5 EA (`ACCOUNT_TRADE_MODE_DEMO` required), the deterministic Risk Guardian starts in `PAUSED` mode until reconciled, local services bind strictly to `127.0.0.1` by default, structured logs redact secrets/PII, audit events are SHA-256 hash-chained in SQLite, and the optional AI assistant is disabled by default. Never place broker passwords, API secrets, or private keys in source code, `.env.example`, scripts, logs, prompts, or Git.

## Repository Structure

```text
APEX/
  backend/
    app/
      api/            # Milestones 0, 9, 10: /health, /ready, HttpOnly auth & RBAC, 13 dashboard routes, alerts, audit-status, WS
      core/           # Milestones 0, 10: Config & localhost/HTTPS guards, structured redacting JSON logs, monitoring, recovery
      brokers/        # Milestone 1: ReadOnlyBrokerAdapter, MT5ReadOnlyAdapter, normalization
      intelligence/   # Milestone 2: Data validation, indicators, regimes, structure hypotheses, MTF analyzer
      strategies/     # Milestone 3: 5 independently switchable proposal-only strategies + registry
      risk/           # Milestone 4: Deterministic Risk Guardian, fail-closed sizing, resets, MQL5 contract
      execution/      # Milestone 5: DemoExecutionBridge, signed local file bridge, journal & reconciliation
      news/           # Milestone 6: Advisory-only news & economic event intelligence, blackouts & outage policy
      backtesting/    # Milestone 7: Causal backtester, cost model, splits, walk-forward, sensitivity, Monte Carlo
      ai_assistant/   # Milestone 8: Optional advisory-only AI research assistant with deterministic fallbacks
      analytics/      # Performance and evaluation analytics (placeholder)
      database/       # Milestone 10: Tamper-evident hash-chained SQLite audit store + online backup/restore
      deriv/          # Milestone 13 (Phase 2): Isolated demo-only Deriv options adapter, EV pricing, rate limiter, strategies & DerivRiskGuardian
      main.py         # FastAPI application entrypoint with correlation IDs, security headers, and rate limiting
    tests/            # Automated unit, API/auth, security, audit, recovery & Windows deployment verification tests
  frontend/           # Milestone 9: React + Vite APEX Command Centre (13 pages, obsidian/charcoal/gold theme, Node tests)
  mt5/                # Milestone 5: Native MQL5 demo-only EA & headers (Windows MetaEditor compile required)
  research/           # Milestone 7: Reproducible CLI validation runner (run_validation.py)
  deployment/
    windows/          # Milestones 1 & 11: SETUP_WINDOWS.md + PowerShell ops scripts (setup/start/stop/update/backup/health_check/configure_firewall)
    scripts/          # Milestone 10: SQLite audit backup/verify/restore CLI (backup_restore.py)
    monitoring/       # Milestone 10: Supervision, /health, /ready, and clock-sync guide
  docs/               # Architecture, threat model, recovery, Windows operations runbook, strategies, risk, news, backtesting, status, ADRs
  project_notes/      # Milestone handoff reports
  .env.example
  .gitignore
  README.md
```

## Local Setup & Verification

- **Windows (Full Repeatable Phase 1 Setup & Ops):** Follow [docs/windows_deployment_and_operations.md](docs/windows_deployment_and_operations.md) and [deployment/windows/SETUP_WINDOWS.md](deployment/windows/SETUP_WINDOWS.md):
  ```powershell
  .\deployment\windows\scripts\setup.ps1 -InstallMT5Package
  .\deployment\windows\scripts\start.ps1 -WithFrontend
  .\deployment\windows\scripts\health_check.ps1
  .\deployment\windows\scripts\backup.ps1
  .\deployment\windows\scripts\stop.ps1
  ```
- **Backend Tests (`pytest` or stdlib `unittest`):**
  ```bash
  cd APEX/backend
  PYTHONPATH=. python3 -m unittest discover -s tests -v
  ```
- **Frontend Tests:**
  ```bash
  cd APEX/frontend
  node --test src/__tests__/dashboard.test.js
  ```

## Documentation Index
- **[Milestone 12 QA & Release Gate Report](docs/release_gate_report.md)** *(CONDITIONAL GO for local Windows DEMO testing ONLY — NO-GO for live trading)*
- [Windows Deployment & Operations Runbook](docs/windows_deployment_and_operations.md)
- [Windows Local Dev Setup Guide](deployment/windows/SETUP_WINDOWS.md)
- [Threat Model & Risk Register](docs/threat_model_and_risk_register.md)
- [Failure Recovery & Backup/Restore Runbook](docs/recovery_runbook.md)
- [Security Policy](docs/security.md)
- [Process Supervision & Monitoring](deployment/monitoring/README.md)
- [MQL5 Demo Executor & Bridge Guide](mt5/README.md)
- [Architecture](docs/architecture.md)
- [Strategy Specifications & Falsification Criteria](docs/strategies.md)
- [Risk Policy & Deterministic Formulas](docs/risk_policy.md)
- [News Sources, Licensing & Fallback Policy](docs/news_sources.md)
- [Backtesting & Validation Methodology](docs/backtesting_methodology.md)
- [Implementation Status](docs/implementation_status.md)
- [Decisions (ADR Log)](docs/decisions.md)
- [Testing Strategy & Results](docs/testing.md)
- [Broker Compatibility Plan](docs/broker_compatibility.md)
- [Deriv Phase 2 Adapter & Risk Policy](docs/deriv_adapter.md)
