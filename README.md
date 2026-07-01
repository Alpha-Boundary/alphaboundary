# AlphaBoundary

### Build, validate and deploy quantitative trading strategies — without writing code.

Professional-grade quantitative research platform powered by local-first computing, statistical validation and native execution.

[🌐 Website](https://alphaboundary.com) · [Documentation](https://docs.alphaboundary.com) · [Roadmap](https://alphaboundary.com/roadmap) · [Join Beta](https://alphaboundary.com/beta)

---

![Private Beta](https://img.shields.io/badge/Private%20Beta-Active-F59E0B?style=flat-square)
![Windows](https://img.shields.io/badge/Windows-Supported-00D4FF?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-Ready-00D4FF?style=flat-square)
![Binance](https://img.shields.io/badge/Binance-Integrated-00D4FF?style=flat-square)
![Local Compute](https://img.shields.io/badge/Local%20Compute-Native%20C%23-10B981?style=flat-square)
![AI Copilot](https://img.shields.io/badge/AI%20Copilot-Integrated-8B5CF6?style=flat-square)

---

## The Research Workflow

```
     Idea
      |
      v
Feature Engineering
      |
      v
   Validation
      |
      v
  Calibration
      |
      v
Monte Carlo / Stress
      |
      v
   Deployment
      |
      v
   Execution
      |
      v
Drift Detection
      |
      v
 Recalibration
```

This is the image that defines AlphaBoundary: a continuous research loop where every stage feeds the next. Not a collection of tools. A single, connected workflow.

---

## Screenshots

### Strategy Signal

Live strategy evaluation with regime-adaptive alpha scoring and the active alpha matrix — see exactly how the engine weighs each signal group in the current market state.

![Alpha Signal](images/alpha-signal.png)

---

### Calibration Result

Bayesian parameter calibration with equity curve convergence analysis, deflated Sharpe validation and robustness scoring across multiple test windows.

![Calibration](images/calibration.png)

---

### Backtest Analysis

Realistic backtest execution with full P&L attribution — net of all fees, funding and slippage. Equity curves, per-trade Sharpe and complete fill reconciliation.

![Backtest](images/backtest.png)

---

### Feature Engineering

Complete feature inventory organized by semantic groups (Trend, Mean Reversion, Volatility, Microstructure, Sentiment), each screened by Information Coefficient. The alpha matrix at the bottom shows how weights adapt per regime.

![Features](images/features.png)

---

### Market Dashboard

System overview with live fills, regime status, microstructure signals, position tracking and recent execution history. One screen, full situational awareness.

![Dashboard](images/dashboard.png)

---

### Microstructure Monitor

Real-time order book analysis with derived flow features — OBI, book pressure, microprice deviation, VPIN and tick imbalance. The data that feeds the signals.

![Microstructure](images/microstructure.png)

---

## Our Philosophy

Most quantitative platforms focus on one stage of the workflow.

Some stop at backtesting.

Others stop at execution.

AlphaBoundary was designed around a different idea:

> **A trading strategy should pass a rigorous validation pipeline before reaching live markets.**

Research. Validate. Deploy. Monitor. Improve. Repeat.

---

## What is AlphaBoundary?

AlphaBoundary is a local-first quantitative research platform for systematic traders.

It covers the entire strategy lifecycle — from feature engineering to live execution — through a structured, statistically rigorous workflow.

Unlike traditional platforms that focus on either research or execution, AlphaBoundary connects every stage through a single, continuous workflow.

**The platform enforces one rule: what you test is what you trade.**

Every backtest uses realistic fill models. Every feature is screened for predictive power. Every strategy is validated through walk-forward analysis before deployment.

No shortcuts. No optimistic assumptions. No black boxes.

---

## Why AlphaBoundary?

| Capability | No-Code Bot Builders | Cloud Research Platforms | **AlphaBoundary** |
|---|---|---|---|
| Code required | No | Yes | **No** |
| Statistical validation | None | Partial | **Full pipeline** |
| Real-cost backtesting | No | Approximate | **Exchange-realistic** |
| Live execution bridge | Manual | Self-built | **One click** |
| Drift detection | No | No | **Built-in** |
| Local compute | N/A | Cloud-only | **Native C# agent** |
| AI research assistant | No | No | **Quant Copilot** |

---

## Core Modules

- **Research** — Feature engineering, information coefficient screening, correlation analysis, regime detection
- **Validation** — Walk-forward validation, deflated Sharpe ratio, Monte Carlo simulation, stress testing, robustness analysis
- **Execution** — Native execution engine, position management, portfolio allocation, realistic order simulation with slippage and partial fills
- **Monitoring** — Strategy health tracking, drift detection, exchange reconciliation, risk engine with kill-switches and daily loss limits
- **Quant Copilot** — AI assistant that understands your research context, explains statistical metrics, interprets validation results and guides your workflow

---

## Quant Copilot

Most quantitative platforms give you tools. AlphaBoundary gives you a research partner.

**What it does:**
- Explains statistical results in plain English
- Guides you through the research workflow step by step
- Interprets validation outputs and flags concerns
- Assists during live execution with real-time context
- Answers questions about methodology and platform features

**Example interactions:**

> *"Why did this feature fail IC screening?"*

> *"Is this walk-forward result statistically significant?"*

> *"Should I be concerned about this drift alert?"*

**Privacy model:** The Copilot operates on metadata and computed metrics — never on raw market data. Your ticks and positions stay local.

---

## Architecture

```
    Your Browser
         |
         v
    Cloud API (orchestration + state)
         |
         v
    Desktop Agent (C# native)
         |
         v
    Research Engine (local compute)
         |
         v
      Exchange
         |
         v
   Execution Reports
         |
         v
     Dashboard
```

**Key principles:**

- **Heavy compute runs locally** — Calibration, IC analysis and regime detection execute on your hardware via a native C# agent. No server bottlenecks. No RAM ceilings.
- **Cloud orchestrates, never computes** — The cloud layer manages sessions, stores configurations and synchronizes state. Raw market data never touches our servers.
- **Your data stays yours** — Ticks, fills and positions remain on your machine unless you explicitly choose to export them.
- **Event-driven pipeline** — Feature updates propagate in real time. No polling. No batching delays.

---

## Desktop Agent

Heavy computations are executed locally through a native C# desktop agent.

- **Runs locally** — Your hardware, your rules
- **Native C#** — Zero-GC overhead, direct memory structs
- **Docker-ready** — Deploy on laptop, workstation or cloud VM
- **Cross-machine deployment** — Same agent, same performance, anywhere
- **Multi-core execution** — Parallel calibrations with shared state

The agent handles the heavy lifting so the cloud only orchestrates. Result: lower costs, better privacy, no compute limits.

---

## Design Principles

AlphaBoundary is built around a few simple principles:

- **Local-first computing** — Heavy math runs on your machine, not our servers
- **Research before execution** — No strategy reaches live markets without passing validation
- **Statistical rigor over optimistic backtests** — Realistic fills, deflated metrics, walk-forward analysis
- **Realistic execution models** — What you test is what you trade
- **Explainability before automation** — Every decision is inspectable and attributable
- **AI as an assistant, never a decision maker** — Quant Copilot guides, you decide
- **User-owned compute** — Your hardware, your performance ceiling
- **User-owned data** — Raw ticks and positions never leave your environment

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React |
| Desktop Agent | C# (.NET, native structs, zero-GC) |
| Backend | Node.js |
| Communication | gRPC (binary, high-throughput) |
| Storage | Parquet (columnar, compressed) |
| Database | PostgreSQL |
| Streaming | WebSockets |
| AI | Local context-aware LLM (metadata only, no raw data) |

---

## Roadmap

### Recently Completed
- Web platform (React + local-first architecture)
- Desktop agent — Windows (C# native)
- Binance integration (testnet + live)
- Core research pipeline (feature engineering → validation → execution)
- Quant Copilot (context-aware AI assistant)

### Current — Private Beta
- UI polish and responsive refinements
- Documentation suite
- Onboarding workflow

### Next — Q3 2025
- Bybit and OKX integrations
- macOS desktop agent
- Public beta release

### Future — 2026
- Multi-broker support (10+ exchanges)
- Portfolio-level analytics
- Strategy marketplace
- Team collaboration features

---

## Documentation

- **Getting Started** — From zero to first backtest
- **Research Guides** — Feature engineering, IC testing, regime analysis
- **Validation** — Walk-forward, Monte Carlo, stress testing
- **Execution** — Paper, demo and live trading
- **Desktop Agent** — Installation and configuration
- **Quant Copilot** — Capabilities and privacy model
- **API Reference** — Programmatic access to all operations

---

## Community

| Channel | Status |
|---|---|
| [Website](https://alphaboundary.com) | Live |
| [GitHub](https://github.com/Alpha-Boundary) | Active |
| Documentation | Planned |
| YouTube | Planned |
| Discord | Planned |

---

> **The Local-First Quant Research Platform.**
>
> AlphaBoundary — Research first. Execution second. Marketing last.
