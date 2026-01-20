# Phase 03: Logging & Statistics Reporting

## Context

- Parent: [plan.md](plan.md)
- Depends on: [Phase 02](phase-02-risk-management.md)

## Overview

| Field | Value |
|-------|-------|
| Date | 2026-01-20 |
| Priority | P2 |
| Effort | 1h |
| Status | ⬜ Pending |

Implement CSV trade logging for rebate verification and on-chart statistics display.

## Key Insights

- CSV logs essential for rebate claims - brokers may ask for proof
- MQL5 Files/ folder is sandbox - use FileOpen() not direct paths
- On-chart comments provide real-time monitoring
- Daily/total stats help track performance

## Requirements

### Functional
- Log every trade cycle to CSV file
- Display real-time stats on chart
- Track daily and cumulative statistics
- Export-friendly format for spreadsheets

### Non-Functional
- File writes must not block
- Handle file errors gracefully
- Auto-create new file daily (optional)

## Architecture

```
CSV Log Format:
DateTime,Symbol,BuyTicket,SellTicket,LotSize,HoldTime,SpreadCost,NetPL,DailyTotal

On-Chart Display:
┌────────────────────────────────┐
│  HEDGE GRID BOT v1.0           │
│  Symbol: EURUSD                │
│  ─────────────────────────     │
│  Today:                        │
│    Trades: 45                  │
│    Volume: 9.0 lots            │
│    P/L: -$4.32                 │
│    Est. Rebate: $270           │
│  ─────────────────────────     │
│  Total:                        │
│    Cycles: 1,234               │
│    Volume: 246.8 lots          │
│    Est. Rebate: $7,404         │
│  ─────────────────────────     │
│  Status: ACTIVE                │
│  Spread: 0.04 pips ✓           │
│  Drawdown: 2.3%                │
└────────────────────────────────┘
```

## Related Code Files

### Create
- `/Experts/HedgeGridBot/Include/HedgeLogger.mqh`

### Modify
- `/Experts/HedgeGridBot/HedgeGridBot.mq5` - Add logging calls & chart display

## Implementation Steps

### 1. Create HedgeLogger.mqh

```mql5
//+------------------------------------------------------------------+
//|                                              HedgeLogger.mqh     |
//+------------------------------------------------------------------+
#ifndef HEDGE_LOGGER_MQH
#define HEDGE_LOGGER_MQH

#include "HedgeConfig.mqh"

class CHedgeLogger
{
private:
    int      m_fileHandle;
    bool     m_enabled;
    string   m_filename;

public:
    CHedgeLogger() : m_fileHandle(INVALID_HANDLE), m_enabled(false), m_filename("") {}

    //--- Initialize logger
    bool Init(string prefix, bool enabled)
    {
        m_enabled = enabled;

        if(!m_enabled)
            return true;

        // Create filename with date
        MqlDateTime dt;
        TimeCurrent(dt);
        m_filename = StringFormat("%s_%04d%02d%02d.csv",
                                  prefix, dt.year, dt.mon, dt.day);

        // Open file (append mode)
        m_fileHandle = FileOpen(m_filename, FILE_WRITE|FILE_CSV|FILE_READ|FILE_SHARE_READ, ',');

        if(m_fileHandle == INVALID_HANDLE)
        {
            Print("Failed to open log file: ", m_filename, " Error: ", GetLastError());
            m_enabled = false;
            return false;
        }

        // If new file, write header
        if(FileSize(m_fileHandle) == 0)
        {
            FileWrite(m_fileHandle,
                "DateTime",
                "Symbol",
                "BuyTicket",
                "SellTicket",
                "LotSize",
                "HoldSeconds",
                "SpreadPips",
                "GrossPL",
                "DailyTradeNum",
                "DailyVolume",
                "DailyPL"
            );
        }
        else
        {
            FileSeek(m_fileHandle, 0, SEEK_END);
        }

        Print("Logger initialized: ", m_filename);
        return true;
    }

    //--- Log a trade cycle
    void LogTrade(string symbol,
                  ulong buyTicket,
                  ulong sellTicket,
                  double lotSize,
                  int holdSeconds,
                  double spreadPips,
                  double grossPL,
                  int dailyTradeNum,
                  double dailyVolume,
                  double dailyPL)
    {
        if(!m_enabled || m_fileHandle == INVALID_HANDLE)
            return;

        FileWrite(m_fileHandle,
            TimeToString(TimeCurrent(), TIME_DATE|TIME_SECONDS),
            symbol,
            (long)buyTicket,
            (long)sellTicket,
            DoubleToString(lotSize, 2),
            holdSeconds,
            DoubleToString(spreadPips, 3),
            DoubleToString(grossPL, 2),
            dailyTradeNum,
            DoubleToString(dailyVolume, 2),
            DoubleToString(dailyPL, 2)
        );

        FileFlush(m_fileHandle);
    }

    //--- Close logger
    void Deinit()
    {
        if(m_fileHandle != INVALID_HANDLE)
        {
            FileClose(m_fileHandle);
            m_fileHandle = INVALID_HANDLE;
            Print("Logger closed: ", m_filename);
        }
    }

    //--- Destructor
    ~CHedgeLogger() { Deinit(); }
};

//+------------------------------------------------------------------+
//| Chart display helper                                              |
//+------------------------------------------------------------------+
void DisplayStats(string symbol,
                  int dailyTrades,
                  double dailyVolume,
                  double dailyPL,
                  int totalCycles,
                  double totalVolume,
                  double totalPL,
                  double rebatePerLot,
                  double drawdownPct,
                  bool tradingEnabled,
                  string stopReason = "")
{
    double currentSpread = SymbolInfoDouble(symbol, SYMBOL_SPREAD) *
                           SymbolInfoDouble(symbol, SYMBOL_POINT) /
                           (SymbolInfoDouble(symbol, SYMBOL_POINT) * 10);

    string spreadStatus = (currentSpread <= InpMaxSpreadPips) ? "✓" : "✗";
    string statusText = tradingEnabled ? "ACTIVE" : "STOPPED";
    color statusColor = tradingEnabled ? clrLimeGreen : clrRed;

    double dailyRebateEst = dailyVolume * rebatePerLot;
    double totalRebateEst = totalVolume * rebatePerLot;

    string display = StringFormat(
        "═══════════════════════════════════\n"
        "  HEDGE GRID BOT v1.0\n"
        "  Symbol: %s\n"
        "═══════════════════════════════════\n"
        "  TODAY:\n"
        "    Trades: %d\n"
        "    Volume: %.2f lots\n"
        "    Spread P/L: $%.2f\n"
        "    Est. Rebate: $%.2f\n"
        "───────────────────────────────────\n"
        "  TOTAL:\n"
        "    Cycles: %d\n"
        "    Volume: %.2f lots\n"
        "    Est. Rebate: $%.2f\n"
        "───────────────────────────────────\n"
        "  Status: %s\n"
        "  Spread: %.3f pips %s\n"
        "  Drawdown: %.1f%%\n"
        "═══════════════════════════════════",
        symbol,
        dailyTrades,
        dailyVolume,
        dailyPL,
        dailyRebateEst,
        totalCycles,
        totalVolume,
        totalRebateEst,
        statusText,
        currentSpread,
        spreadStatus,
        drawdownPct
    );

    if(!tradingEnabled && stopReason != "")
    {
        display += "\n  REASON: " + stopReason;
    }

    Comment(display);
}

#endif
```

### 2. Integrate into Main EA

Update `HedgeGridBot.mq5`:

```mql5
// Add include
#include "Include/HedgeLogger.mqh"

// Add global
CHedgeLogger g_logger;

// Add rebate constant (for display only)
input double InpRebatePerLot = 30.0;  // Rebate per lot (USD)

// Track daily volume
double g_dailyVolume = 0;

// In OnInit()
if(!g_logger.Init(InpLogFile, InpEnableLogging))
{
    Print("Warning: Logging disabled due to initialization failure");
}

// After CloseHedgePositions() updates stats, add logging
void CloseHedgePositions()
{
    // ... existing close logic ...

    // Calculate spread at close
    double spreadPips = SymbolInfoDouble(g_symbol, SYMBOL_SPREAD) *
                        SymbolInfoDouble(g_symbol, SYMBOL_POINT) /
                        (SymbolInfoDouble(g_symbol, SYMBOL_POINT) * 10);

    // Log the trade
    g_logger.LogTrade(
        g_symbol,
        g_buyTicket,  // Before zeroing
        g_sellTicket,
        InpLotSize,
        (int)(TimeCurrent() - g_openTime),
        spreadPips,
        pl,
        g_dailyTrades,
        g_dailyVolume,
        g_dailyPL
    );

    // ... reset tickets ...
}

// In OnTimer() or OnTick(), update display
DisplayStats(
    g_symbol,
    g_dailyTrades,
    g_dailyVolume,
    g_dailyPL,
    g_totalCycles,
    g_totalVolume,
    g_totalPL,
    InpRebatePerLot,
    g_riskManager.GetDrawdown(),
    g_riskManager.IsTradingEnabled(),
    g_riskManager.GetStopReason()
);

// In OnDeinit()
g_logger.Deinit();
Comment(""); // Clear chart display
```

## Todo List

- [ ] Create HedgeLogger.mqh
- [ ] Implement CSV writing
- [ ] Implement chart display function
- [ ] Integrate logging into close cycle
- [ ] Integrate display into timer
- [ ] Test CSV output format
- [ ] Verify file in MT5 Files folder
- [ ] Test chart display visibility

## Success Criteria

- [ ] CSV file created with headers
- [ ] Each trade cycle logged correctly
- [ ] File readable in Excel/Sheets
- [ ] Chart shows real-time stats
- [ ] Display updates every second
- [ ] File persists after EA removal

## Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| File write fails | No audit trail | Graceful degradation, continue trading |
| Large log file | Disk space | Daily file rotation |
| Chart clutter | UX issue | Compact display format |

## Security Considerations

- Files stored in MT5 sandbox
- No sensitive data in logs (no account numbers)
- Read-only share for external access

## Next Steps

→ Phase 04: Testing and optimization on demo account
