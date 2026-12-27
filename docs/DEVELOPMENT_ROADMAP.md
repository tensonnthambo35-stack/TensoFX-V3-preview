
# TensoFX — Development Roadmap

TensoFX is being developed as an autonomous Forex Trading Intelligence and Execution System.

The roadmap outlines the planned progression from independent market analysis to automated trading, with emphasis on reliability, risk management and validation.

Development is carried out in stages. Each stage builds on the capabilities established and tested in the previous stage.

---

## Current Development Position

The current development foundation includes:

- Multi-instrument monitoring for EURUSD, GBPUSD, USDJPY and AUDUSD.
- Multi-timeframe market analysis across D1, H4, H1, M15 and M5.
- Six independent analytical strategies.
- Autonomous scanning across the approved instruments.
- Technical testing of the current analytical components.

The current system is still under active development. Technical validation does not establish trading profitability or readiness for live execution.

---

## Development Phases

### Phase 1 — Autonomous Market Analysis

**Status: Implemented**

Establish the foundation for independent market monitoring and analysis.

Key capabilities:
- Multi-instrument monitoring.
- Multi-timeframe analysis.
- Independent strategy evaluation.
- Structured market evidence.
- Automated scanning.

### Phase 2 — Opportunity Intelligence

**Status: Next development priority**

Develop the intelligence layer responsible for evaluating analytical findings and identifying qualified trading opportunities.

Planned capabilities:
- Opportunity identification across monitored instruments.
- Independent strategy evidence preservation.
- Recognition of genuine multi-strategy confluence.
- Handling of supporting and contradictory evidence.
- Opportunity lifecycle tracking.
- Entry-readiness assessment.
- Data freshness and validity checks.

### Phase 3 — Portfolio Risk Management

**Status: Planned**

Introduce portfolio-wide risk evaluation before any opportunity can proceed towards execution.

Planned capabilities:
- Risk-per-trade controls.
- Position-sizing calculations.
- Aggregate exposure assessment.
- Currency concentration controls.
- Opportunity prioritisation.
- Portfolio capacity management.
- Risk-based approval and rejection.

### Phase 4 — Execution Management

**Status: Planned**

Develop a controlled execution pipeline connecting approved opportunities to MetaTrader 5.

Planned capabilities:
- Execution queue.
- Order validation.
- Duplicate-order protection.
- Execution acknowledgement.
- Rejection and failure handling.
- Execution records and audit trails.

### Phase 5 — Automated Trade Management

**Status: Planned**

Develop the system responsible for monitoring and managing executed positions.

Planned capabilities:
- Open-position monitoring.
- Stop-loss and take-profit verification.
- Position modification.
- Position closure.
- Execution reconciliation.
- Trade history and performance records.

### Phase 6 — Demo Trading and Performance Validation

**Status: Planned**

Connect the completed execution architecture to an MT5 demo account.

Validation will cover:
- Order accuracy.
- Position sizing.
- Execution reliability.
- Spread and slippage.
- Risk-control behaviour.
- Position management.
- Strategy-specific performance.
- Drawdown and profitability measurements.

Demo performance must be evaluated against predefined acceptance criteria.

### Phase 7 — Controlled Live Trading

**Status: Long-term objective**

Live automated trading will only be considered after the demo environment, risk controls and execution architecture have passed the required validation.

The initial live deployment will require conservative risk limits and continuous monitoring.

---

## Development Principles

TensoFX development follows these principles:

1. Verified market data takes priority over assumptions.
2. Each strategy maintains its independent methodology.
3. Trading opportunities must be supported by traceable evidence.
4. Market-data freshness must be verified.
5. Risk management must consider the entire portfolio.
6. Execution must follow opportunity qualification and risk approval.
7. Historical analysis and demo testing must not be confused with live trading results.
8. Live execution must never be enabled before adequate validation.

---

## Intended System Architecture

The long-term development direction follows this sequence:

**Market Monitoring → Independent Strategy Analysis → Opportunity Aggregation → Portfolio Risk Allocation → Execution Queue → MT5 Execution → Trade Management**

Each component has a distinct responsibility and will be developed and validated separately.

---

## Development Status Disclaimer

TensoFX is an actively developed project.

Some analytical capabilities have been implemented and technically validated, while opportunity qualification, portfolio risk allocation, automated execution and full trade management remain development objectives.

The project does not claim guaranteed returns or proven trading profitability.

The objective is to build a reliable, explainable and risk-aware autonomous trading system through progressive development and testing.

---

**TensoFX — Building intelligent Forex trading technology, one validated stage at a time.**
