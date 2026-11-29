# 01 — Market-data collection by independent Units

**Original file:** `BtceStockHive/Forms/Forms.Extender/BaseTrayForm.cs`  
**Evidence type:** Original source excerpts  
**Relevant concepts:** API ingestion, timer-driven processing, adaptive polling, persistence.

## Initialization and per-pair database

The Unit configures a pair-specific SQLite database and initializes separate timers for ticker, trades and order-book depth.

```csharp
public void Initialize()
{
    Provider.SetPath = "C:\\Program Files (x86)\\BtceStockHive\\tick_" + Pair.ToString() + ".db3";
    Provider.Initialize();

    CurrTicker = new BaseTicker(Pair);
    CurrTrades = new BaseRealTrades(Pair);
    CurrDepth = new BaseDepth(Pair);

    DefaultTimerInterval = 4; //slow down to 4 seconds

    // Tray menu setup omitted

    TickerTimer = new System.Timers.Timer(1000 * 30);
    TickerTimer.Elapsed += new System.Timers.ElapsedEventHandler(timer1_Tick);
    TickerTimer.Enabled = false;

    TradesTimer = new System.Timers.Timer(1000 * 35);
    TradesTimer.Elapsed += new System.Timers.ElapsedEventHandler(timer2_Tick);
    TradesTimer.Enabled = false;

    DepthsTimer = new System.Timers.Timer(1000 * 40);
    DepthsTimer.Elapsed += new System.Timers.ElapsedEventHandler(timer3_Tick);
    DepthsTimer.Enabled = false;
}
```

## Ticker ingestion and write

```csharp
public void timer1_Tick(object sender, EventArgs e)
{
    TickerTimer.Enabled = false;
    _counter1.Next();

    try
    {
        CurrTicker.Update();
        //UpdateDB
        if (CurrTicker.Updated)
        {
            Provider.UpdateTickRecord(CurrTicker.GetTicker());
            _counter1.Reset();
        }
    }
    catch (Exception ex)
    {
        ex.Message.Exception();
    }

    TickerTimer.Interval = 1000 * DefaultTimerInterval * _counter1.Value;
    TickerTimer.Enabled = true;
}
```

The interval is adjusted using a counter, and reset after a successful update. The developer describes this as a gradual slowdown/retry behavior when the external service or connectivity is unavailable.

## Trades and depth ingestion

The original class has separate timer handlers for trade-flow and depth snapshots. The following excerpts show the collection-to-persistence calls:

```csharp
CurrTrades.Update();
if (CurrTrades.Updated)
{
    Provider.InsertTradesAskRecords(CurrTrades.GetFlowAskEntries());
    CurrTrades.FlowAsk.Clear();

    Provider.InsertTradesBidRecords(CurrTrades.GetFlowBidEntries());
    CurrTrades.FlowBid.Clear();
}
```

```csharp
CurrDepth.Update();
if (CurrDepth.Updated)
{
    uint curTime = Convert.ToUInt32(Tardis.GetEpochNowUTC());
    Provider.InsertDepthsAskRecords(curTime, CurrDepth.GetAsks().Take(40).ToList());
    Provider.InsertDepthsBidRecords(curTime, CurrDepth.GetBids().Take(40).ToList());
    _counter3.Reset();
}
```

The full original handlers have individual exception handling around writes and adjust the next timer interval.

## Manual lifecycle controls

The tray menu enables and disables the three timers together:

```csharp
public void resumeItem_Click(object sender, EventArgs e)
{
    TickerTimer.Enabled = true;
    TradesTimer.Enabled = true;
    DepthsTimer.Enabled = true;
    // tray-menu state and icon update omitted
}

public void pauseItem_Click(object sender, EventArgs e)
{
    TickerTimer.Enabled = false;
    TradesTimer.Enabled = false;
    DepthsTimer.Enabled = false;
    // tray-menu state and icon update omitted
}
```

**What this demonstrates:** a Unit is a separate market-data collection process with its own lifecycle and independent collection schedules. It writes market state to the pair-specific database rather than calling the Bot directly.

**What this does not prove:** a multi-machine deployment, guaranteed delivery, transactional exactly-once ingestion, or measured recovery-time objectives.
