# 04 — Trading strategy and execution separation

**Original files:**
- `BtceStockHive/Btce/Btce.Extender/Trading/Trader/BulletShotTrade.cs`
- `BtceStockHive/Btce/Btce.Extender/Strategy/BulletShot.cs`

**Evidence type:** Original source excerpts  
**Relevant concepts:** Strategy component, trading lifecycle, execution gating.

## Strategy initialization

```csharp
public void Initialize(string directoryPath, BtcePair pair, double tradeLimitAmount, bool allowTrading)
{
    Holder.DefaultFileName = "_bulletShot_tradeOperateData.xml";
    base.Initialize(directoryPath, pair, tradeLimitAmount);
    AllowTrading = allowTrading;
}

public void SetStrategy(string directoryPath, double defaultShift, double defaultPrice, double timeout)
{
    BuyStrategy = new BulletShot(Holder.Pair, defaultShift, defaultPrice, timeout, true);
    ((BulletShot)BuyStrategy).Initialize(directoryPath + "bulletShot_buy_");
}
```

## Trading cycle

```csharp
public void TryTrade(
    TimeLimitedTimedQueueExtended tradesAsk,
    TimeLimitedTimedQueueExtended tradesBid)
{
    if ((tradesAsk.QueueList.Count <= 0) && (tradesBid.QueueList.Count <= 0))
        return;

    bool tmpIsNeedsToSave = false;
    bool tmpActionSituation = false;
    double tmpPureAmount = Holder.TradeLimitAmount;

    try
    {
        double tmpFee = ((BulletShot)BuyStrategy).Fee.Upds.Item2;
        TradePosition tmpPoint = new TradePosition();

        tmpActionSituation = ((BulletShot)BuyStrategy).Apply(
            tradesAsk,
            tradesBid,
            ref tmpPoint,
            Holder.GetBulletShotTradeLimitCount,
            Holder.MaxTradeLimitCount,
            ref Holder._controlPoint);

        if (!AllowTrading)
            return;

        if (SellOnlyTrading)
            return;

        if (!BaseOrders.Instance.UpdateActiveOrders(Holder.Pair))
        {
            System.Threading.Thread.Sleep(1000);
            if (!BaseOrders.Instance.UpdateActiveOrders(Holder.Pair))
                return;
        }

        // Subsequent order-management logic is in the original source.
    }
    catch (Exception ex)
    {
        ex.Exception();
    }
}
```

*The excerpt above is a shortened view of the original method: the final order-management body is intentionally not reproduced in this evidence item.*

## Strategy decision logic

The following excerpt is from the strategy's buy-condition evaluation. It uses the calculated price shift, fee-related control value and an optimal-median filter to decide whether a candidate buy point should be emitted.

```csharp
double tmpControlValue = BaseCalculator.Instance.GetSellFeeAmount(
    1, 3 * (_maxPrice + _minPrice), Fee.Upds.Item2);
double tmpShift = Math.Round(_maxPrice - _minPrice, 3);

if ((_maxPrice - _minPrice) > tmpShift)
    tmpShift = tmpShift - 0.001;

double tmpFilterOptimalMedian = _filter.GetOptimalMedian();
if (tmpFilterOptimalMedian == 0)
    tmpFilterOptimalMedian = Holder.FilterOptimalMedian;
else
    Holder.FilterOptimalMedian = tmpFilterOptimalMedian;

_filter.AddValue(Holder.CurPoint.UnixTime, tmpShift, tmpControlValue);

if (pointsListCount >= MaxTradeLimitCount)
    return false;

if (tmpShift < tmpControlValue)
    return false;

if ((tmpFilterOptimalMedian > 0) && (tmpShift >= tmpFilterOptimalMedian))
{
    controlPoint = Holder.CurPoint;
    buyPoint = new TradePosition(
        controlPoint.UnixTime,
        controlPoint.Price - tmpFilterOptimalMedian,
        controlPoint.Amount);
    return true;
}
```

**What this demonstrates:** strategy evaluation and trade execution were separate components. The execution layer checked trading permissions and active orders before continuing with order-management logic.

**Limitations:** the excerpt is not a complete trading strategy specification. No claim is made here about returns, risk-adjusted performance or independent strategy validation.
