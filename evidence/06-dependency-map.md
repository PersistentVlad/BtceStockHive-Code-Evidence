# 06 — Dependency map

This file summarizes project references found in the supplied BtceStockHive `.csproj` files. It is a source-structure map, not a runtime call graph.

## Application and domain references

The project files show references among the following components:

- Bot projects reference `Btce.Extender`, `DB.Extender` and `Forms.Extender`.
- Unit projects reference the database and form extension layers, plus API and WS dependencies.
- `DB.Extender` references the WS database library and shared utility/math components.
- The source uses `WS.Extensions`, `WS.Utils`, `WS.Math`, `WS.Controls` and `WS.DB` namespaces.

## High-level view

```mermaid
flowchart TB
  subgraph Apps[Executable applications]
    Units[Unit applications]
    Bots[Bot applications]
    UI[Monitoring / UI]
    Stats[Statistics and simulators]
  end

  subgraph Domain[Application-specific layers]
    Forms[Forms.Extender]
    Trading[Btce.Extender]
    DBExt[DB.Extender]
  end

  subgraph Shared[Reusable WS libraries]
    Utils[WS.Utils]
    Extensions[WS.Extensions]
    Math[WS.Math]
    Controls[WS.Controls]
    DB[WS.DB]
  end

  subgraph External[External dependencies]
    Exchange[Exchange API projects]
    SQLite[SQLite provider]
  end

  Units --> Forms
  Units --> DBExt
  Bots --> Forms
  Bots --> Trading
  Bots --> DBExt
  UI --> Forms
  Stats --> Trading
  Stats --> DBExt

  Forms --> Utils
  Forms --> Extensions
  Forms --> Controls
  DBExt --> DB
  DBExt --> Utils
  DBExt --> Extensions
  Trading --> Utils
  Trading --> Extensions
  Trading --> Math
  Units --> Exchange
  DB --> SQLite
```

## Dependencies not fully inspectable

The supplied BtceStockHive archive references API project paths including the BTC-e and Bitcoincharts API projects, but their full source is not present in the supplied archives. Consequently, this repository does not reproduce or claim to verify the internal implementation of those API clients.

The WS library archives contain several generations/variants of components. Only dependencies corroborated by project references or direct source usage should be treated as part of the BtceStockHive evidence.
