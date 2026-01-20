# Phase 01: Core EA Skeleton & Hedge Logic

## Context

- Parent: [plan.md](plan.md)
- Brainstorm: [brainstorm report](../reports/brainstorm-260120-1322-forex-volume-rebate-bot.md)

## Overview

| Field | Value |
|-------|-------|
| Date | 2026-01-20 |
| Priority | P1 |
| Effort | 2h |
| Status | ⬜ Pending |

Build core Expert Advisor structure with hedge position opening/closing logic.

## Key Insights

- MQL5 uses CTrade class for modern order management
- Hedging accounts allow simultaneous opposing positions
- OnTimer() more reliable than OnTick() for time-based logic
- Position magic numbers track EA-specific trades

## Requirements

### Functional
- Open BUY+SELL positions simultaneously on same symbol
- Hold positions for configurable minimum duration
- Close both positions together
- Handle partial fills and execution errors
- Cooldown period between cycles

### Non-Functional
- No blocking operations in OnTick()
- Clean error messages
- Graceful shutdown

## Architecture

```
┌─────────────────────────────────────────┐
│           HedgeGridBot.mq5              │
├─────────────────────────────────────────┤
│  OnInit()                               │
│    └─► Verify hedging allowed           │
│    └─► Initialize CTrade                │
│    └─► Set timer (1 second)             │
│                                         │
│  OnTick()                               │
│    └─► Skip if positions open           │
│    └─► Check spread                     │
│    └─► OpenHedge() if conditions met    │
│                                         │
│  OnTimer()                              │
│    └─► Check hold duration              │
│    └─► CloseHedge() when ready          │
│                                         │
│  OnDeinit()                             │
│    └─► Close any open positions         │
│    └─► Print summary                    │
└─────────────────────────────────────────┘
```

## Related Code Files

### Create
- `/Experts/HedgeGridBot/HedgeGridBot.mq5` - Main EA file
- `/Experts/HedgeGridBot/Include/HedgeConfig.mqh` - Input parameters

## Implementation Steps

### 1. Create HedgeConfig.mqh (Input Parameters)

```mql5
//+------------------------------------------------------------------+
//|                                              HedgeConfig.mqh     |
//+------------------------------------------------------------------+
#ifndef HEDGE_CONFIG_MQH
#define HEDGE_CONFIG_MQH

// Trading parameters
input group "=== Trading Settings ==="
input double   InpLotSize = 0.1;              // Lot size per leg
input string   InpSymbol = "";                // Symbol (empty = current)

// Timing parameters
input group "=== Timing Settings ==="
input int      InpMinHoldSeconds = 60;        // Min hold time (seconds)
input int      InpCooldownSeconds = 30;       // Cooldown between cycles

// Filter parameters
input group "=== Filters ==="
input double   InpMaxSpreadPips = 0.1;        // Max spread (pips)
input int      InpStartHour = 0;              // Trading start hour
input int      InpEndHour = 24;               // Trading end hour

// Risk parameters (Phase 02)
input group "=== Risk Management ==="
input double   InpMaxDailyLoss = 50.0;        // Max daily loss (USD)
input int      InpMaxDailyTrades = 200;       // Max daily trades
input double   InpMaxDrawdownPct = 10.0;      // Max drawdown %

// Logging (Phase 03)
input group "=== Logging ==="
input bool     InpEnableLogging = true;       // Enable CSV logging
input string   InpLogFile = "HedgeGridBot";   // Log file prefix

// Magic number for this EA
input ulong    InpMagicNumber = 123456;       // Magic number

#endif
```

### 2. Create HedgeGridBot.mq5 (Main EA)

```mql5
//+------------------------------------------------------------------+
//|                                            HedgeGridBot.mq5      |
//+------------------------------------------------------------------+
#property copyright "2026"
#property version   "1.00"
#property description "Hedge Grid Volume Bot for rebate farming"
#property strict

#include <Trade/Trade.mqh>
#include "Include/HedgeConfig.mqh"

// Global objects
CTrade         g_trade;
string         g_symbol;

// State tracking
ulong          g_buyTicket = 0;
ulong          g_sellTicket = 0;
datetime       g_openTime = 0;
bool           g_inCooldown = false;
datetime       g_cooldownEnd = 0;

// Statistics
int            g_totalCycles = 0;
double         g_totalVolume = 0;
double         g_totalPL = 0;
int            g_dailyTrades = 0;
double         g_dailyPL = 0;
datetime       g_lastDay = 0;

//+------------------------------------------------------------------+
//| Expert initialization                                             |
//+------------------------------------------------------------------+
int OnInit()
{
    // Verify hedging allowed
    if(!AccountInfoInteger(ACCOUNT_MARGIN_MODE) == ACCOUNT_MARGIN_MODE_RETAIL_HEDGING)
    {
        Print("ERROR: Account does not support hedging!");
        return INIT_FAILED;
    }

    // Set symbol
    g_symbol = (InpSymbol == "") ? _Symbol : InpSymbol;

    // Initialize trade object
    g_trade.SetExpertMagicNumber(InpMagicNumber);
    g_trade.SetDeviationInPoints(10);
    g_trade.SetTypeFilling(ORDER_FILLING_IOC);

    // Start timer for position management
    EventSetTimer(1);

    // Reset daily stats
    ResetDailyStats();

    Print("HedgeGridBot initialized on ", g_symbol);
    Print("Lot size: ", InpLotSize, " | Max spread: ", InpMaxSpreadPips, " pips");

    return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
//| Expert tick function                                              |
//+------------------------------------------------------------------+
void OnTick()
{
    // Skip if positions already open
    if(g_buyTicket > 0 || g_sellTicket > 0)
        return;

    // Skip if in cooldown
    if(g_inCooldown && TimeCurrent() < g_cooldownEnd)
        return;

    g_inCooldown = false;

    // Check trading conditions
    if(!CanTrade())
        return;

    // Open hedge
    OpenHedgePosition();
}

//+------------------------------------------------------------------+
//| Timer function - manage position hold time                        |
//+------------------------------------------------------------------+
void OnTimer()
{
    // Check day rollover for daily stats
    MqlDateTime dt;
    TimeCurrent(dt);
    datetime today = StringToTime(StringFormat("%04d.%02d.%02d", dt.year, dt.mon, dt.day));

    if(today != g_lastDay)
    {
        ResetDailyStats();
        g_lastDay = today;
    }

    // Check if time to close positions
    if(g_buyTicket > 0 && g_sellTicket > 0)
    {
        int holdTime = (int)(TimeCurrent() - g_openTime);
        if(holdTime >= InpMinHoldSeconds)
        {
            CloseHedgePositions();
        }
    }
}

//+------------------------------------------------------------------+
//| Check if trading conditions are met                               |
//+------------------------------------------------------------------+
bool CanTrade()
{
    // Check spread
    double spread = SymbolInfoDouble(g_symbol, SYMBOL_SPREAD) * SymbolInfoDouble(g_symbol, SYMBOL_POINT);
    double spreadPips = spread / (SymbolInfoDouble(g_symbol, SYMBOL_POINT) * 10);

    if(spreadPips > InpMaxSpreadPips)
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

    // Check margin
    double margin = 0;
    if(!OrderCalcMargin(ORDER_TYPE_BUY, g_symbol, InpLotSize * 2,
                        SymbolInfoDouble(g_symbol, SYMBOL_ASK), margin))
    {
        return false;
    }

    if(margin > AccountInfoDouble(ACCOUNT_MARGIN_FREE) * 0.8)
    {
        Print("Insufficient margin for hedge");
        return false;
    }

    return true;
}

//+------------------------------------------------------------------+
//| Open hedge position (BUY + SELL)                                  |
//+------------------------------------------------------------------+
void OpenHedgePosition()
{
    double ask = SymbolInfoDouble(g_symbol, SYMBOL_ASK);
    double bid = SymbolInfoDouble(g_symbol, SYMBOL_BID);

    // Open BUY
    if(!g_trade.Buy(InpLotSize, g_symbol, ask, 0, 0, "HedgeBot BUY"))
    {
        Print("Failed to open BUY: ", g_trade.ResultRetcode(), " - ", g_trade.ResultRetcodeDescription());
        return;
    }
    g_buyTicket = g_trade.ResultOrder();

    // Open SELL
    if(!g_trade.Sell(InpLotSize, g_symbol, bid, 0, 0, "HedgeBot SELL"))
    {
        Print("Failed to open SELL: ", g_trade.ResultRetcode(), " - ", g_trade.ResultRetcodeDescription());
        // Close orphan BUY
        ClosePosition(g_buyTicket);
        g_buyTicket = 0;
        return;
    }
    g_sellTicket = g_trade.ResultOrder();

    g_openTime = TimeCurrent();

    Print("Hedge opened: BUY #", g_buyTicket, " SELL #", g_sellTicket, " at ", TimeToString(g_openTime));
}

//+------------------------------------------------------------------+
//| Close hedge positions                                             |
//+------------------------------------------------------------------+
void CloseHedgePositions()
{
    double pl = 0;

    // Close BUY
    if(g_buyTicket > 0)
    {
        pl += ClosePosition(g_buyTicket);
        g_buyTicket = 0;
    }

    // Close SELL
    if(g_sellTicket > 0)
    {
        pl += ClosePosition(g_sellTicket);
        g_sellTicket = 0;
    }

    // Update statistics
    g_totalCycles++;
    g_totalVolume += InpLotSize * 2;
    g_totalPL += pl;
    g_dailyTrades++;
    g_dailyPL += pl;

    Print("Hedge closed. Cycle: ", g_totalCycles,
          " P/L: ", DoubleToString(pl, 2),
          " Volume: ", DoubleToString(g_totalVolume, 2), " lots");

    // Start cooldown
    g_inCooldown = true;
    g_cooldownEnd = TimeCurrent() + InpCooldownSeconds;
}

//+------------------------------------------------------------------+
//| Close single position by ticket                                   |
//+------------------------------------------------------------------+
double ClosePosition(ulong ticket)
{
    if(!PositionSelectByTicket(ticket))
    {
        Print("Position not found: ", ticket);
        return 0;
    }

    double profit = PositionGetDouble(POSITION_PROFIT);

    if(!g_trade.PositionClose(ticket))
    {
        Print("Failed to close position ", ticket, ": ", g_trade.ResultRetcodeDescription());
        return 0;
    }

    return profit;
}

//+------------------------------------------------------------------+
//| Reset daily statistics                                            |
//+------------------------------------------------------------------+
void ResetDailyStats()
{
    g_dailyTrades = 0;
    g_dailyPL = 0;
    Print("Daily stats reset");
}

//+------------------------------------------------------------------+
//| Expert deinitialization                                           |
//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
    EventKillTimer();

    // Close any remaining positions
    if(g_buyTicket > 0 || g_sellTicket > 0)
    {
        Print("Closing remaining positions on shutdown...");
        CloseHedgePositions();
    }

    // Print summary
    Print("=== HedgeGridBot Summary ===");
    Print("Total cycles: ", g_totalCycles);
    Print("Total volume: ", DoubleToString(g_totalVolume, 2), " lots");
    Print("Total P/L: ", DoubleToString(g_totalPL, 2));
}
```

## Todo List

- [ ] Create Include folder structure
- [ ] Implement HedgeConfig.mqh
- [ ] Implement HedgeGridBot.mq5 main file
- [ ] Test compilation in MetaEditor
- [ ] Verify hedge opens correctly on demo
- [ ] Verify positions close after hold time
- [ ] Test orphan position handling

## Success Criteria

- [ ] EA compiles without errors
- [ ] Hedge positions open simultaneously
- [ ] Positions hold for minimum duration
- [ ] Positions close correctly
- [ ] Orphan protection works
- [ ] Cooldown enforced between cycles

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Compilation errors | Blocks progress | Use MetaEditor for syntax checking |
| Order rejection | No volume | Add retry logic with delay |
| Partial fill | Orphan position | Close remaining leg immediately |

## Security Considerations

- Magic number isolates EA positions
- No external inputs (secure)
- No network calls (offline capable)

## Next Steps

→ Phase 02: Add risk management circuit breakers
