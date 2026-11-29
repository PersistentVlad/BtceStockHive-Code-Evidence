# 03 — Per-pair SQLite persistence and communication

**Original file:** `BtceStockHive/DB/DB.Extender/DB/BaseProvider_pair.cs`  
**Evidence type:** Original source excerpts  
**Relevant concepts:** Shared state, persistence, database-mediated inter-process communication.

## Database configuration

```csharp
private Provider _provider = new Provider(
    "Data Source=\"C:\\tick_pair.db3\";synchronous=Full;pooling=True;cache=shared");
private string _path = "C:\\tick_pair.db3";

public void UpdateProvider(string path)
{
    SetPath = path;
    _provider = new Provider(
        "Data Source=\"" + Path + "\";synchronous=Full;pooling=True;cache=shared");
}

public void Initialize()
{
    _provider = new Provider(
        "Data Source=\"" + Path + "\";synchronous=Full;pooling=True;cache=shared");

    CreateTradesAskTable(Provider);
    CreateTradesBidTable(Provider);
    CreateDepthsAskTable(Provider);
    CreateDepthsBidTable(Provider);
    CreateTickTable(Provider);
    InsertFirstTickRecord(Provider, new Tuple<uint, double, double>(0, 0.0, 0.0));
}
```

## Ticker update and batch inserts

```csharp
private void UpdateTickRecord(Provider provider, Tuple<uint, double, double> entry)
{
    provider.InsertEntry(
        provider.NewConnection,
        provider.GetUpdateTableCmd(new string[] {
            "RollTick",
            "UnixTime = " + entry.Item1.ToString() + ", " +
                 "Buy = " + entry.Item2.ToString().Replace(",", ".") + ", " +
                 "Sell = " + entry.Item3.ToString().Replace(",", "."),
            "Key = " + 0.ToString()
        })
    );
}
```

```csharp
private void InsertTradesRecords(
    Provider provider,
    string tableName,
    List<Tuple<uint, uint, double, double>> entries)
{
    List<string> commandsList = new List<string>();
    foreach (Tuple<uint, uint, double, double> entry in entries)
    {
        string command = provider.GetInsertTableCmd(new string[] {
            tableName,
            "Tid, UnixTime, Price, Amount",
            entry.Item1.ToString() + ", " +
                entry.Item2.ToString() + ", " +
                entry.Item3.ToString().Replace(",", ".") + ", " +
                entry.Item4.ToString().Replace(",", ".")
        });

        if (!string.IsNullOrEmpty(command))
            commandsList.Add(command);
    }

    if (commandsList.Count > 0)
        provider.InsertMultipleEntries(provider.NewConnection, commandsList);
}
```

## Ticker read

```csharp
public Tuple<uint, double, double> SelectTickRecord()
{
    try
    {
        List<Tuple<uint, double, double>> list =
            Provider.GetValuesByCommand<Tuple<uint, double, double>>(
                Provider.NewConnection,
                Provider.GetSelectTableCmd(new string[] { "*", "RollTick" }),
                new Provider.IDataReaderHandler<Tuple<uint, double, double>>(TickValuesDelegate));

        return list.FirstOrDefault();
    }
    catch (Exception ex)
    {
        ex.Message.Exception();
    }
    return new Tuple<uint, double, double>(0, 0, 0);
}
```

## Architecture interpretation

The Unit writes market-data records and the corresponding Bot reads from the same pair-specific SQLite database. This is **database-mediated inter-process communication**: the database is both persistent storage and the shared interface between independently executing processes.

The source configures SQLite with `synchronous=Full`, connection pooling and `cache=shared`. This alone does not establish that all concurrency edge cases were solved; transaction boundaries, busy handling and journal configuration require separate evaluation.

**Security/quality note:** these excerpts preserve the historical implementation, including its string-built SQL command construction. They are evidence of the architecture, not a recommendation for a new system. A modern implementation should use parameterized commands and review concurrency behavior.
