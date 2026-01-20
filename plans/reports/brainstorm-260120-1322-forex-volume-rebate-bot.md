# Brainstorm Report: Forex Volume Rebate Bot

**Date:** 2026-01-20
**Status:** Agreed - Ready for Implementation

---

## Problem Statement

Create automated trading bot to generate volume on MT4/MT5 forex account to earn rebates. Key constraints:
- Account: <$1,000
- Spread: 0.048 pips (EURUSD)
- Rebate: $30/standard lot (broker promo)
- Target: 50-200 lots/month
- Requirement: Net profitable after spread costs
- Platform: MT4/MT5 (hedging enabled)

---

## Solution: Hedge Grid Volume Bot

### Strategy
Open simultaneous BUY + SELL positions (hedge), hold for minimum time, close both. Market-neutral approach that:
- Eliminates directional risk
- Generates 2x volume per cycle
- Costs only spread (predictable)
- Profits from rebate-spread differential

### Economics

| Metric | Value |
|--------|-------|
| Spread cost/lot | $0.48 |
| Rebate/lot | $30.00 |
| Net profit/lot | **$29.52** |
| 50 lots profit | $1,476 |
| 200 lots profit | $5,904 |

### Why This Approach

**Evaluated Alternatives:**
1. ❌ Rapid Scalp - Directional risk, slippage exposure
2. ❌ Grid Trading - Complex, capital intensive
3. ✅ Hedge Grid - Lowest risk, predictable costs, maximum volume efficiency

---

## Technical Architecture

### MQL5 Expert Advisor

```
HedgeGridBot.mq5
├── OnInit()      - Verify hedging, initialize
├── OnTick()      - Check conditions, open hedges
├── OnTimer()     - Manage hold duration
├── OnDeinit()    - Cleanup, final report
└── Safety modules
    ├── SpreadFilter
    ├── CircuitBreakers
    └── TradeLogger
```

### Core Parameters
- LotSize: 0.1 (adjustable)
- MaxSpread: 0.1 pips
- MinHold: 60 seconds
- Cooldown: 30 seconds
- MaxDailyLoss: $50
- MaxDailyTrades: 200

### Cycle Flow
1. Check spread ≤ threshold
2. Open BUY + SELL simultaneously
3. Hold minimum duration
4. Close both positions
5. Log trade, wait cooldown
6. Repeat

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Promo cancelled | Medium | High | Withdraw weekly |
| Spread spike | Medium | Low | Spread filter |
| Account flagged | Medium | High | Vary timing, stay conservative |
| Execution error | Low | Low | Orphan position protection |
| Platform crash | Low | Zero | Hedge = no net exposure |

### Safety Mechanisms
- Daily loss circuit breaker ($50)
- Max drawdown limit (10%)
- Spread filter (0.1 pip max)
- Orphan position auto-close
- News time avoidance
- Comprehensive logging

---

## Success Criteria

1. ✅ Generate 50+ lots/month volume
2. ✅ Net positive after all costs
3. ✅ No manual intervention needed
4. ✅ Catastrophic loss prevention
5. ✅ Audit trail for rebate claims

---

## Implementation Phases

1. **Phase 1**: Core EA skeleton with hedge logic
2. **Phase 2**: Risk management & circuit breakers
3. **Phase 3**: Logging & reporting
4. **Phase 4**: Demo testing
5. **Phase 5**: Live with micro lots
6. **Phase 6**: Scale up

---

## Next Steps

→ Create detailed implementation plan with code specifications
