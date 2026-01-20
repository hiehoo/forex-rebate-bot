---
title: "Hedge Grid Volume Bot EA"
description: "MQL5 Expert Advisor for market-neutral volume generation to earn broker rebates"
status: pending
priority: P1
effort: 6h
branch: main
tags: [mql5, forex, trading-bot, mt5, hedging]
created: 2026-01-20
---

# Hedge Grid Volume Bot - Implementation Plan

## Overview

Build production-ready MQL5 Expert Advisor that generates trading volume via market-neutral hedge positions to profit from broker rebate programs.

**Economics:** $30/lot rebate - $0.48/lot spread = $29.52 net profit per lot

## Context

- Brainstorm: [brainstorm-260120-1322-forex-volume-rebate-bot.md](../reports/brainstorm-260120-1322-forex-volume-rebate-bot.md)
- Platform: MetaTrader 5 (MQL5)
- Account: <$1,000, hedging enabled, 1:100 leverage

## File Structure

```
/Experts/HedgeGridBot/
├── HedgeGridBot.mq5           # Main EA
├── Include/
│   ├── HedgeConfig.mqh        # Input parameters
│   ├── HedgeTradeManager.mqh  # Order execution
│   ├── HedgeRiskManager.mqh   # Safety checks
│   └── HedgeLogger.mqh        # Trade logging
```

## Implementation Phases

| Phase | Description | Status | Effort |
|-------|-------------|--------|--------|
| [Phase 01](phase-01-core-ea-skeleton.md) | Core EA skeleton & hedge logic | ⬜ Pending | 2h |
| [Phase 02](phase-02-risk-management.md) | Risk management & circuit breakers | ⬜ Pending | 1.5h |
| [Phase 03](phase-03-logging-reporting.md) | Logging & statistics reporting | ⬜ Pending | 1h |
| [Phase 04](phase-04-testing-optimization.md) | Testing & optimization | ⬜ Pending | 1.5h |

## Key Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| LotSize | 0.1 | Volume per hedge leg |
| MaxSpreadPips | 0.1 | Max spread to open trade |
| MinHoldSeconds | 60 | Minimum position hold time |
| CooldownSeconds | 30 | Wait between cycles |
| MaxDailyLoss | 50 | Daily loss limit (USD) |
| MaxDailyTrades | 200 | Max trades per day |
| MaxDrawdownPercent | 10 | Account drawdown limit |

## Success Criteria

- [ ] Opens/closes hedge positions atomically
- [ ] Spread filter prevents high-cost trades
- [ ] Circuit breakers stop on loss limits
- [ ] Orphan positions auto-closed
- [ ] CSV logging for rebate verification
- [ ] Runs unattended without errors

## Dependencies

- MetaTrader 5 terminal
- Hedging-enabled broker account
- Broker rebate program active
