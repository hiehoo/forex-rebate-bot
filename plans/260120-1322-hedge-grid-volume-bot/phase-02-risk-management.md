# Phase 02: Risk Management & Circuit Breakers

## Context

- Parent: [plan.md](plan.md)
- Depends on: [Phase 01](phase-01-core-ea-skeleton.md)

## Overview

| Field | Value |
|-------|-------|
| Date | 2026-01-20 |
| Priority | P1 |
| Effort | 1.5h |
| Status | ⬜ Pending |

Implement safety mechanisms to prevent catastrophic losses and detect adverse conditions.

## Key Insights

- Circuit breakers must check BEFORE opening new positions
- Drawdown calculated from peak balance, not starting balance
- Daily reset needed at server midnight (broker time)
- Spread can spike during news - must filter aggressively

## Requirements

### Functional
- Stop trading when daily loss exceeds limit
- Stop trading when drawdown exceeds limit
- Stop trading when max daily trades reached
- Prevent trading during high spread conditions
- Auto-close all positions on critical breach

### Non-Functional
- Checks must be fast (no blocking)
- Clear logging of breaker triggers
- Persist state across restarts (optional)

## Architecture

```
┌─────────────────────────────────────────┐
│         HedgeRiskManager.mqh            │
├─────────────────────────────────────────┤
│  CheckDailyLoss()                       │
│    └─► Compare g_dailyPL vs limit       │
│                                         │
│  CheckDrawdown()                        │
│    └─► Track peak balance               │
│    └─► Calculate current drawdown       │
│                                         │
│  CheckDailyTrades()                     │
│    └─► Compare count vs limit           │
│                                         │
│  CheckSpread()                          │
│    └─► Get current spread               │
│    └─► Compare vs max allowed           │
│                                         │
│  CanTrade()                             │
│    └─► All checks combined              │
│                                         │
│  EmergencyShutdown()                    │
│    └─► Close all positions              │
│    └─► Disable trading                  │
└─────────────────────────────────────────┘
```

## Related Code Files

### Create
- `/Experts/HedgeGridBot/Include/HedgeRiskManager.mqh`

### Modify
- `/Experts/HedgeGridBot/HedgeGridBot.mq5` - Integrate risk manager

## Implementation Steps

### 1. Create HedgeRiskManager.mqh

```mql5
//+------------------------------------------------------------------+
//|                                         HedgeRiskManager.mqh     |
//+------------------------------------------------------------------+
#ifndef HEDGE_RISK_MANAGER_MQH
#define HEDGE_RISK_MANAGER_MQH

#include "HedgeConfig.mqh"

class CHedgeRiskManager
{
private:
    double   m_peakBalance;
    bool     m_tradingEnabled;
    string   m_stopReason;

public:
    CHedgeRiskManager() : m_peakBalance(0), m_tradingEnabled(true), m_stopReason("") {}

    //--- Initialize with starting balance
    void Init()
    {
        m_peakBalance = AccountInfoDouble(ACCOUNT_BALANCE);
        m_tradingEnabled = true;
        m_stopReason = "";
        Print("RiskManager initialized. Peak balance: ", DoubleToString(m_peakBalance, 2));
    }

    //--- Update peak balance
    void UpdatePeak()
    {
        double balance = AccountInfoDouble(ACCOUNT_BALANCE);
        if(balance > m_peakBalance)
            m_peakBalance = balance;
    }

    //--- Check daily loss limit
    bool CheckDailyLoss(double dailyPL)
    {
        if(dailyPL < -InpMaxDailyLoss)
        {
            m_stopReason = StringFormat("Daily loss limit hit: %.2f", dailyPL);
            return false;
        }
        return true;
    }

    //--- Check drawdown limit
    bool CheckDrawdown()
    {
        double balance = AccountInfoDouble(ACCOUNT_BALANCE);
        double drawdownPct = (m_peakBalance - balance) / m_peakBalance * 100;

        if(drawdownPct > InpMaxDrawdownPct)
        {
            m_stopReason = StringFormat("Drawdown limit hit: %.2f%%", drawdownPct);
            return false;
        }
        return true;
    }

    //--- Check daily trade limit
    bool CheckDailyTrades(int dailyTrades)
    {
        if(dailyTrades >= InpMaxDailyTrades)
        {
            m_stopReason = StringFormat("Daily trade limit hit: %d", dailyTrades);
            return false;
        }
        return true;
    }

    //--- Check spread
    bool CheckSpread(string symbol)
    {
        double point = SymbolInfoDouble(symbol, SYMBOL_POINT);
        double spread = SymbolInfoDouble(symbol, SYMBOL_SPREAD) * point;
        double spreadPips = spread / (point * 10);

        if(spreadPips > InpMaxSpreadPips)
        {
            // Don't log - spread checks happen frequently
            return false;
        }
        return true;
    }

    //--- Combined check: can we trade?
    bool CanTrade(string symbol, int dailyTrades, double dailyPL)
    {
        if(!m_tradingEnabled)
        {
            return false;
        }

        UpdatePeak();

        if(!CheckDailyLoss(dailyPL))
        {
            DisableTrading();
            return false;
        }

        if(!CheckDrawdown())
        {
            DisableTrading();
            return false;
        }

        if(!CheckDailyTrades(dailyTrades))
        {
            // Don't disable - will reset next day
            return false;
        }

        if(!CheckSpread(symbol))
        {
            return false;
        }

        return true;
    }

    //--- Disable trading (critical breach)
    void DisableTrading()
    {
        if(m_tradingEnabled)
        {
            m_tradingEnabled = false;
            Print("*** TRADING DISABLED: ", m_stopReason);
            Alert("HedgeGridBot STOPPED: ", m_stopReason);
        }
    }

    //--- Re-enable trading (manual or new day)
    void EnableTrading()
    {
        m_tradingEnabled = true;
        m_stopReason = "";
        Print("Trading re-enabled");
    }

    //--- Get current status
    bool IsTradingEnabled() { return m_tradingEnabled; }
    string GetStopReason() { return m_stopReason; }

    //--- Get current drawdown
    double GetDrawdown()
    {
        double balance = AccountInfoDouble(ACCOUNT_BALANCE);
        return (m_peakBalance - balance) / m_peakBalance * 100;
    }
};

#endif
```

### 2. Integrate into Main EA

Update `HedgeGridBot.mq5`:

```mql5
// Add include
#include "Include/HedgeRiskManager.mqh"

// Add global
CHedgeRiskManager g_riskManager;

// In OnInit()
g_riskManager.Init();

// Replace CanTrade() function
bool CanTrade()
{
    // Use risk manager for all checks
    if(!g_riskManager.CanTrade(g_symbol, g_dailyTrades, g_dailyPL))
    {
        return false;
    }

    // Check margin
    double margin = 0;
    if(!OrderCalcMargin(ORDER_TYPE_BUY, g_symbol, InpLotSize * 2,
                        SymbolInfoDouble(g_symbol, SYMBOL_ASK), margin))
    {
        return false;
    }

    if(margin > AccountInfoDouble(ACCOUNT_MARGIN_FREE) * 0.8)
    {
        return false;
    }

    // Check trading hours
    MqlDateTime dt;
    TimeCurrent(dt);
    if(dt.hour < InpStartHour || dt.hour >= InpEndHour)
    {
        return false;
    }

    return true;
}

// In OnTimer() - re-enable on new day
void OnTimer()
{
    // ... existing day rollover code ...
    if(today != g_lastDay)
    {
        ResetDailyStats();
        g_lastDay = today;
        g_riskManager.EnableTrading(); // Re-enable on new day
    }
    // ... rest of function ...
}
```

## Todo List

- [ ] Create HedgeRiskManager.mqh
- [ ] Implement all check functions
- [ ] Integrate into main EA
- [ ] Test daily loss breaker
- [ ] Test drawdown breaker
- [ ] Test daily trade limit
- [ ] Test spread filter with variable spread

## Success Criteria

- [ ] Trading stops when daily loss exceeded
- [ ] Trading stops when drawdown exceeded
- [ ] Trading stops when max trades reached
- [ ] No trades during high spread
- [ ] Alerts generated on breaker trigger
- [ ] Trading resumes on new day (for trade limit)

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Breaker too sensitive | Lost opportunity | Tune thresholds in testing |
| Breaker too loose | Larger losses | Start conservative, adjust up |
| Peak balance not updated | False drawdown | Update on every check |

## Security Considerations

- No external configuration (hardcoded limits)
- Alert system warns operator
- Cannot be disabled programmatically once triggered (until new day)

## Next Steps

→ Phase 03: Implement logging and statistics reporting
