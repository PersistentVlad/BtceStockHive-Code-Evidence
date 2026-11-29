# 02 — Bot-side data consumption and autonomous cycle

**Original file:** `BtceStockHive/Forms/Forms.Extender/BaseBotForm.cs`  
**Evidence type:** Original source excerpts  
**Relevant concepts:** Independent polling, database reads, incremental processing, strategy invocation.

## Pair-specific store and independent timer

```csharp
public void Initialize(double tradeLimitAmount)
{
    Provider.SetPath = "C:\\Program Files (x86)\\BtceStockHive\\tick_" + Pair.ToString() + ".db3";
    Provider.Initialize();

    BulletShotTrader.Initialize("C:\\Program Files (x86)\\BtceStockHive\\Data\\", Pair, tradeLimitAmount, false);

    // Tray controls omitted

    UpdateTimer = new System.Timers.Timer(1000 * 20);
    UpdateTimer.Elapsed += new System.Timers.ElapsedEventHandler(timer1_Tick);
    UpdateTimer.Enabled = false;
}
```

The Bot opens the database corresponding to its assigned pair. Its update cycle is independent of the Unit's timers.

## Periodic read and trading-strategy call

```csharp
public void timer1_Tick(object sender, EventArgs e)
{
    UpdateTimer.Enabled = false;
    uint tmpCurTime;
    try
    {
        tmpCurTime = Convert.ToUInt32(Tardis.GetEpochNowUTC());
        UpdateValues(tmpCurTime);
        BulletShotTrader.TryTrade(_tradesAsk, _tradesBid);
    }
    catch (Exception ex)
    {
        ex.Message.Exception();
    }

    UpdateTimer.Interval = (1000) * (20);
    UpdateTimer.Enabled = true;
}
```

## Reading recent trades and the current ticker

```csharp
private void UpdateValues(uint curTime)
{
    List<Tuple<uint, uint, double, double, OperationType>> tmpTrades =
        Provider.SelectTrades(
            Convert.ToUInt32(Tardis.GetEpochNowUTCMinutes(-30)),
            curTime);

    UpdateTrades(tmpTrades);
    _rollTick = Provider.SelectTickRecord();
}
```

The Bot requests a recent time window of trades, merges new records into its local queues and reads the current ticker from the shared store.

```csharp
private void UpdateTrades(List<Tuple<uint, uint, double, double, OperationType>> trades)
{
    if (trades.Count <= 0)
        return;

    foreach (Tuple<uint, uint, double, double, OperationType> one in
        trades.Where(item => item.Item1 > Last_tid).OrderBy(item => item.Item1))
    {
        if (Last_tid < one.Item1)
            Last_tid = one.Item1;

        if (one.Item5 == OperationType.Sell)
            _tradesAsk.AddTimedValue(one.Item2, one.Item3, one.Item4);
        else if (one.Item5 == OperationType.Buy)
            _tradesBid.AddTimedValue(one.Item2, one.Item3, one.Item4);
    }
}
```

## Freshness behavior — operational note

The developer reports that the Bot monitored the latest ticker timestamp and suspended trading when the ticker was no longer current, resuming when fresh data returned. That operational behavior is included as a developer-provided description; the excerpts above establish the independent read cycle but do not, by themselves, expose the complete stale-ticker guard.

**What this demonstrates:** independent Bot execution, database-mediated consumption, incremental trade processing and separation between data acquisition and trading logic.
