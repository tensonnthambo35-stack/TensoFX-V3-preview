# TensoFX
### Autonomous Forex Trading Intelligence and Execution System

**Turning market data into structured trading intelligence.**

TensoFX is an intelligent Forex trading system under active development, designed to monitor multiple currency pairs, analyse market conditions, identify potential trading opportunities and ultimately execute and manage eligible trades through MetaTrader 5.

The vision is to move beyond conventional chart-analysis tools towards an autonomous system that independently monitors the market and evaluates opportunities under structured risk controls.

---

## Our Vision

TensoFX aims to provide a unified trading intelligence system capable of:

- Monitoring multiple Forex instruments independently.
- Analysing market conditions across multiple timeframes.
- Evaluating different trading methodologies independently.
- Identifying and qualifying potential trading opportunities.
- Assessing portfolio-wide risk.
- Supporting automated trade execution through MT5.
- Monitoring and managing open positions.

The ultimate objective is an autonomous trading system built around reliable market data, explainable analysis and disciplined risk management.

## Core Capabilities

### 1. Multi-Instrument Market Monitoring

TensoFX has an implemented multi-instrument scanning foundation.

The current first-release instrument set includes:

- EURUSD
- GBPUSD
- USDJPY
- AUDUSD

Each instrument is analysed independently, regardless of the currency pair selected on the chart.

### 2. Multi-Timeframe Analysis

The analysis architecture supports five timeframes:

- D1 — Higher-timeframe context
- H4 — Market structure and context
- H1 — Directional and intermediate context
- M15 — Setup development
- M5 — Entry analysis

### 3. Independent Trading Strategies

TensoFX currently has six implemented analytical strategies:

1. Smart Money Concepts (SMC)
2. Candlestick Analysis
3. Inner Circle Trader (ICT)
4. ICT Candle Range Theory (ICT-CRT)
5. Trendline Analysis
6. Support and Resistance

Each strategy maintains its own analytical methodology and findings. The system is designed to preserve independent evidence rather than force every strategy to agree.

### 4. Market Intelligence

The system is being developed to transform market analysis into structured, traceable trading opportunities.

Its intended intelligence layer will evaluate:

- Strategy findings and supporting evidence.
- Market direction and context.
- Setup development and entry readiness.
- Conflicting analytical evidence.
- Data freshness and opportunity validity.

### 5. Risk-Aware Architecture

TensoFX is designed around portfolio-wide risk management rather than evaluating trades in isolation.

Future risk controls will include position sizing, aggregate exposure, currency concentration, drawdown limits and execution safeguards.

---

## Development Status

TensoFX is under active development.

### Implemented

- Cloudflare Workers application infrastructure.
- Cloudflare D1 database foundation.
- MT5 market-data integration foundation.
- Multi-instrument registry.
- Multi-timeframe analysis foundation.
- Autonomous four-instrument scanner.
- Six independent analytical strategy engines.
- Technical validation of the implemented strategy scopes.
- Dedicated multi-instrument scanner tests.

### Current Development Phase

**Phase 2 — Opportunity Intelligence**

The first development phase, Autonomous Market Analysis, has been implemented.

The next major priority is the Opportunity Aggregator.

This component will transform independent strategy findings into structured opportunities while preserving evidence traceability, strategy independence and entry-readiness requirements.

### Upcoming Development Phases

| Phase | Component | Status |
|---|---|---|
| 2 | Opportunity Aggregator | Next |
| 3 | Portfolio Risk Allocator | Planned |
| 4 | Execution Queue | Planned |
| 5 | Automated MT5 Execution Engine | Planned |
| 6 | Trade Manager | Planned |
| 7 | Demo Trading and Performance Validation | Planned |
| 8 | Controlled Live Execution | Long-term objective |

---

## Development Philosophy

TensoFX is being built around several principles:

- Reliable broker market data.
- Independent instrument analysis.
- Independent trading methodologies.
- Evidence-based opportunity evaluation.
- Clear distinction between setup qualification and entry readiness.
- Strict data-freshness requirements.
- Portfolio-wide risk management.
- Controlled and validated execution.

Technical testing and historical analysis are important development milestones, but they do not establish trading profitability.

Demo execution and performance evaluation must precede any consideration of automated live trading.

## Technology Foundation

The current system uses:

- JavaScript-based analytical components.
- Cloudflare Workers.
- Cloudflare D1.
- MetaTrader 5 market-data integration.

The architecture is being developed incrementally, with separate components for analysis, opportunity intelligence, risk allocation and execution.

## Project Status and Transparency

TensoFX is not being presented as a completed autonomous trading product.

Its analytical foundation and multi-instrument scanner have been implemented, while opportunity qualification, portfolio risk allocation and automated execution remain development priorities.

Capabilities will be described according to their actual implementation and validation status.

## Long-Term Objective

The intended autonomous trading pipeline is:

**Market Monitoring → Independent Strategy Analysis → Opportunity Aggregation → Portfolio Risk Allocation → Execution Queue → MT5 Execution → Trade Management**

The objective is to build a system that can independently discover, evaluate, select, execute and manage eligible Forex trading opportunities under strict risk controls.

---

**TensoFX**

*Reliable data. Independent strategies. Intelligent opportunities. Disciplined execution.*
