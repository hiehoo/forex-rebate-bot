# Phase 04: Testing & Optimization

## Context

- Parent: [plan.md](plan.md)
- Depends on: [Phase 03](phase-03-logging-reporting.md)

## Overview

| Field | Value |
|-------|-------|
| Date | 2026-01-20 |
| Priority | P1 |
| Effort | 1.5h |
| Status | ⬜ Pending |

Comprehensive testing on demo account, strategy tester validation, and parameter optimization.

## Key Insights

- Demo testing reveals execution quality differences
- Strategy tester useful for logic validation, not P/L accuracy
- Real spread behavior varies significantly by session
- Slippage on demo ≠ slippage on live

## Requirements

### Testing
- Compile without errors/warnings
- Run on demo for minimum 1 hour
- Verify all circuit breakers trigger correctly
- Confirm CSV logging accuracy
- Test orphan position handling

### Optimization
- Find optimal hold time
- Determine best trading sessions
- Tune spread threshold

## Test Plan

### 1. Compilation Tests

| Test | Expected | Status |
|------|----------|--------|
| Clean compile | 0 errors, 0 warnings | ⬜ |
| Include files resolve | No missing files | ⬜ |
| Parameter validation | Inputs display correctly | ⬜ |

### 2. Functional Tests (Demo)

| Test | Steps | Expected | Status |
|------|-------|----------|--------|
| Basic hedge open | Start EA with valid settings | BUY+SELL opens | ⬜ |
| Hold duration | Watch positions | Close after MinHold seconds | ⬜ |
| Cooldown | After close | No new trade for Cooldown seconds | ⬜ |
| Spread filter | Set MaxSpread=0, wait | No trades open | ⬜ |
| Orphan handling | Simulate SELL fail | BUY closes immediately | ⬜ |

### 3. Risk Manager Tests

| Test | Steps | Expected | Status |
|------|-------|----------|--------|
| Daily loss limit | Set MaxDailyLoss=1, lose $1 | Trading stops, alert | ⬜ |
| Daily trade limit | Set MaxDailyTrades=3 | Stops after 3 cycles | ⬜ |
| Drawdown limit | Set MaxDrawdown=0.1% | Triggers on small loss | ⬜ |
| Day rollover | Wait for midnight | Counters reset, trading resumes | ⬜ |

### 4. Logging Tests

| Test | Steps | Expected | Status |
|------|-------|----------|--------|
| CSV creation | Start EA | File created in Files/ | ⬜ |
| CSV format | Open in Excel | Columns parse correctly | ⬜ |
| Chart display | Start EA | Stats visible on chart | ⬜ |
| Display updates | Complete cycle | Numbers update in real-time | ⬜ |

### 5. Edge Case Tests

| Test | Steps | Expected | Status |
|------|-------|----------|--------|
| EA restart with positions | Stop/start with open hedge | Detects and closes orphans | ⬜ |
| Symbol change | Attach to different pair | Works on any forex pair | ⬜ |
| Insufficient margin | Reduce account balance | Graceful rejection, no partial | ⬜ |
| Network disconnect | Unplug network briefly | Recovers, positions safe | ⬜ |

## Strategy Tester Validation

### Test Configuration
```
Symbol:        EURUSD
Period:        M1
Model:         Every tick based on real ticks
Spread:        Current or Fixed (5 points = 0.5 pips)
Execution:     Instant execution
Deposit:       1000 USD
Leverage:      1:100
Date range:    1 week of recent data
```

### Expected Results
- No divide by zero errors
- No array out of bounds
- Trades execute at expected intervals
- P/L reflects spread costs (will be negative, rebates not simulated)

## Optimization Guidelines

### Hold Time
- Shorter = more volume, but may violate minimum hold
- Longer = fewer cycles, wasted time
- **Optimal:** Just above broker minimum (typically 60s)

### Spread Threshold
- Tighter = fewer trades, lower cost
- Looser = more trades, higher cost
- **Optimal:** Based on average spread + buffer (0.1 pips)

### Trading Hours
- London/NY overlap (13:00-17:00 UTC) = tightest spreads
- Asian session = still liquid for EURUSD
- Avoid news releases
- **Optimal:** 24/5 with spread filter is sufficient

### Lot Size
- Larger = more volume/cycle, more margin used
- Smaller = safer, slower progress
- **Optimal:** Based on account size, stay under 10% margin per hedge

## Performance Benchmarks

### Target Metrics (Demo)
| Metric | Target |
|--------|--------|
| Cycles per hour | 20-30 |
| Volume per hour | 4-6 lots |
| Error rate | <1% |
| Spread cost | <$0.50/lot |

### Go-Live Criteria
- [ ] 4+ hours demo without errors
- [ ] All functional tests pass
- [ ] CSV logs verified accurate
- [ ] Risk breakers tested and working
- [ ] Execution quality acceptable (<2 pts slippage)

## Related Code Files

### Modify (if issues found)
- `/Experts/HedgeGridBot/HedgeGridBot.mq5`
- `/Experts/HedgeGridBot/Include/HedgeRiskManager.mqh`
- `/Experts/HedgeGridBot/Include/HedgeLogger.mqh`

## Todo List

- [ ] Compile and fix any errors
- [ ] Run basic hedge test on demo
- [ ] Test all circuit breakers
- [ ] Verify CSV logging
- [ ] Run strategy tester
- [ ] Fix any bugs found
- [ ] Document parameter recommendations
- [ ] Prepare for live deployment

## Success Criteria

- [ ] Zero compilation errors/warnings
- [ ] All functional tests pass
- [ ] Risk manager stops trading correctly
- [ ] Logs accurately reflect trades
- [ ] Runs stable for 4+ hours
- [ ] Ready for live with micro lots

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Demo differs from live | False confidence | Start live with minimum lots |
| Hidden bugs | Losses | Extensive edge case testing |
| Over-optimization | Poor live performance | Use realistic parameters |

## Security Considerations

- Test on demo only (no real money at risk)
- Keep live account credentials separate
- Review broker terms before live

## Post-Testing: Live Deployment Steps

1. **Micro lot phase (0.01):**
   - Run 1 week with 0.01 lots
   - Verify rebates credit correctly
   - Confirm execution matches demo

2. **Scale up (0.05):**
   - After successful micro phase
   - Monitor daily for issues
   - Check rebate calculations

3. **Target volume (0.1):**
   - Only after proven stable
   - Weekly profit withdrawal
   - Monitor broker relationship

## Next Steps

After passing all tests:
→ Deploy to live with 0.01 lot size
→ Monitor for 1 week
→ Scale up if successful
