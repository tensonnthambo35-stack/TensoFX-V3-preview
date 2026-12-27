
# TensoFX — System Capabilities

TensoFX is an autonomous Forex Trading Intelligence and Execution System under active development.

Its architecture is designed to monitor multiple Forex instruments, analyse market conditions independently, identify potential trading opportunities and ultimately manage automated trading through MetaTrader 5.

This document distinguishes existing capabilities from planned functionality.

---

## 1. Implemented Capabilities

### Multi-Instrument Monitoring

The current analytical foundation supports four Forex instruments:

- EURUSD
- GBPUSD
- USDJPY
- AUDUSD

Each instrument is monitored independently of the instrument selected on the chart.

### Multi-Timeframe Analysis

The system supports five analysis timeframes:

- D1 — Daily
- H4 — Four Hours
- H1 — One Hour
- M15 — Fifteen Minutes
- M5 — Five Minutes

Higher timeframes provide broader market context, while lower timeframes support setup development and entry analysis.

### Independent Analytical Strategies

TensoFX currently includes six independent analytical strategies:

1. Smart Money Concepts (SMC)
2. Candlestick Analysis
3. Inner Circle Trader (ICT)
4. ICT Candle Range Theory (ICT-CRT)
5. Trendline Analysis
6. Support and Resistance

Each strategy maintains its own analytical methodology and findings.

The system is designed to preserve independent evidence rather than relying on a simple majority-voting approach.

### Autonomous Instrument Scanning

The current scanner automatically processes the approved instruments and invokes their multi-timeframe analysis.

Its operation is independent of chart selection.

### Technical Validation

The current analytical components have undergone technical testing within their implemented scopes.

This establishes software-level validation, not proof of future trading performance.

---

## 2. Capabilities Under Development

### Opportunity Intelligence

The next development stage is the Opportunity Aggregator.

Its intended responsibilities include:

- Evaluating analytical findings.
- Identifying potential trading opportunities.
- Preserving strategy-specific evidence.
- Recognising genuine confluence.
- Handling contradictory evidence.
- Tracking opportunity status.
- Assessing entry readiness.

### Portfolio Risk Management

Planned functionality includes:

- Position sizing.
- Risk-per-trade controls.
- Aggregate exposure assessment.
- Currency concentration controls.
- Opportunity prioritisation.
- Portfolio capacity management.

### Automated Execution

Future execution capabilities are intended to include:

- Execution queue management.
- Order validation.
- MetaTrader 5 order submission.
- Execution acknowledgement.
- Duplicate-order protection.
- Failure and rejection handling.

### Trade Management

The planned trade-management layer will monitor executed positions and support:

- Stop-loss and take-profit verification.
- Position monitoring.
- Position modification.
- Trade closure.
- Execution reconciliation.
- Performance recording.

---

## 3. Validation and Deployment Progression

TensoFX follows a staged validation approach:

1. Technical testing of analytical components.
2. Historical analytical validation.
3. Paper-trading evaluation.
4. Automated MT5 demo execution.
5. Demo performance evaluation.
6. Execution-safety validation.
7. Controlled live deployment consideration.

These stages are distinct. Successful technical tests or historical analysis do not establish profitability.

---

## 4. Technology Foundation

The current infrastructure includes:

- JavaScript.
- Cloudflare Workers.
- Cloudflare D1.
- MetaTrader 5 market-data integration.

The system is being developed around a modular architecture that separates market monitoring, analysis, opportunity intelligence, risk management and execution.

---

## 5. Important Limitations

TensoFX is not yet a completed autonomous trading product.

The following capabilities remain under development:

- Opportunity Aggregator.
- Portfolio Risk Allocator.
- Execution Queue.
- Automated MT5 Execution Engine.
- Trade Manager.
- Full automated demo trading.
- Demo performance acceptance.
- Controlled live automated execution.

The system does not claim guaranteed returns or proven profitability.

---

## 6. Product Direction

The long-term objective is to build a system capable of independently:

- Monitoring approved Forex instruments.
- Analysing market conditions.
- Discovering and evaluating trading opportunities.
- Assessing portfolio-wide risk.
- Executing eligible trades.
- Managing open positions.
- Recording and evaluating trading performance.

**TensoFX — From market intelligence to autonomous Forex trading.**
