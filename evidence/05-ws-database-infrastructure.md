# 05 — Reusable WS database infrastructure

**Original files from the supplied WS library archive:**
- `WS_deprecated/WS.DB/BaseProvider.cs`
- `WS_deprecated/WS.DB/SQLite/Provider.cs`

The BtceStockHive project files contain references to the WS database project. The supplied WS archive includes the corresponding generic provider and SQLite specialization.

## Generic provider abstraction

The generic provider is parameterized by connection, command, reader, transaction and exception types:

```csharp
public class BaseProvider<TConnection, TCommand, TDataReader, TTransaction, TException>
    where TConnection : DbConnection, IDbConnection, new()
    where TCommand : DbCommand, IDbCommand, new()
    where TDataReader : DbDataReader, IDataReader
    where TTransaction : DbTransaction, IDbTransaction
    where TException : DbException
{
    public BaseProvider(string dataSource)
    {
        DataSource = dataSource;
    }

    private string _dataSource = "";

    public string DataSource
    {
        get { return _dataSource; }
        set { _dataSource = value; }
    }

    public void ExecuteCommand(TConnection cnn, string commandText = "")
    {
        if (string.IsNullOrEmpty(commandText))
            return;

        try
        {
            cnn.Open();
            using (TCommand cmd = new TCommand())
            {
                cmd.Connection = cnn;
                cmd.CommandText = commandText;
                cmd.ExecuteNonQuery();
            }
            cnn.Close();
        }
        catch (TException ex)
        {
            ex.Message.Exception();
        }
        finally
        {
            cnn.Close();
        }
    }
}
```

## SQLite specialization

```csharp
public class Provider : BaseProvider<SQLiteConnection, SQLiteCommand, SQLiteDataReader, SQLiteTransaction, SQLiteException>
{
    public Provider(string dataSource) : base(dataSource)
    {
    }

    public Provider() : base("Data Source=\"C:\\test.db3\";synchronous=Full;pooling=True;cache=shared")
    {
    }

    public SQLiteConnection NewConnection
    {
        get
        {
            if (!string.IsNullOrEmpty(DataSource))
            {
                try
                {
                    return new SQLiteConnection(DataSource);
                }
                catch (SQLiteException ex)
                {
                    ex.Exception();
                    return null;
                }
            }

            return null;
        }
    }
}
```

**What this demonstrates:** a reusable database-access abstraction was implemented separately from BtceStockHive's pair-specific schema and query layer. SQLite was one concrete provider implementation.

**Source-history note:** the supplied archive directory is named `WS_deprecated`; this evidence records source found there and does not claim that this folder name was the deployed assembly/package name.
