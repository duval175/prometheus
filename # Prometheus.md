# Prometheus

Prometheus is a multi-agent Forex market analysis system designed to replicate an institutional-style trading workflow.

Rather than searching for random trade setups, Prometheus follows a structured 4-Phase Analysis Framework:

1. Fundamentals → Direction
2. Sentiment → Confidence
3. Statistics → Timing
4. Technicals → Execution

The system is designed to filter the market, eliminate low-quality opportunities, and focus only on the highest-probability setups.

---

## Architecture

### Agent 1 — Weekly Battlefield Agent

Runs once per week.

Responsibilities:

- Fundamental analysis
- Sentiment analysis
- Statistical analysis
- Currency strength ranking
- Pair ranking
- Market regime detection
- Risk event monitoring
- Weekly opportunity report generation

Outputs:

- Approved pairs
- Watchlist pairs
- Rejected pairs
- Weekly macro outlook
- Handoff package for Agent 2

---

### Agent 2 — Daily Execution Agent

Runs multiple times per day.

Responsibilities:

- Technical analysis
- Market structure analysis
- Volume validation
- Volatility assessment
- Momentum analysis
- Entry timing evaluation
- Trade filtering

Outputs:

- Trade Allowed
- Wait
- No Trade
- Avoid Pair

Agent 2 cannot override Agent 1.

---

## Core Philosophy

Prometheus follows a strict hierarchy:

text Fundamentals     ↓ Sentiment     ↓ Statistics     ↓ Technicals 

Higher phases always override lower phases.

Examples:

- Strong technical setup + weak fundamentals = No Trade
- Strong fundamentals + poor timing = Wait
- Mixed macro conditions = No Bias

---

## Technical Hierarchy

Prometheus evaluates technicals in the following order:

text 1. Market Structure 2. Volume 3. Volatility 4. Momentum 5. Trend Filters 6. Entry Timing Indicators 

Market structure is the foundation.

Indicators are confirmation tools.

---

## Project Structure

text Prometheus/ │ ├── claude.md │ ├── workflows/ │   ├── agent-1-weekly.md │   └── agent-2-daily.md │ ├── memory/ │   ├── latest-weekly-report.md │   ├── approved-pairs.json │   ├── weekly-risk-events.md │   ├── latest-daily-scan.md │   └── setup-alerts.json │ ├── output/ │   ├── weekly-reports/ │   └── daily-scans/ │ └── templates/ 

---

## Design Principles

- No forced bias
- No emotional trading
- No indicator-first analysis
- No counter-trend trades without justification
- No trade is a valid outcome
- Capital preservation comes first

---

## Current Development Goals

- Weekly macro analysis automation
- Daily technical execution automation
- TradingView integration
- Automated reporting
- Telegram alerting
- GitHub-based memory persistence
- 24/7 cloud execution via Claude Routines

---

## Project Status

Version: Alpha

Prometheus is currently being developed as an autonomous Forex research and execution-assistance framework powered by Claude.

The objective is to create a professional-grade market analysis system capable of continuously monitoring macro conditions, identifying opportunities, and assisting with execution while maintaining strict risk controls.

---

"The Titan who stole fire from the gods and gave it to humanity."