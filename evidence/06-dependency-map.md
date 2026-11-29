# 06 — Dependency map

This map is based on `ProjectReference` entries in the supplied BtceStockHive `.csproj` files. Arrows represent direct project references, not runtime message flow.

## Direct project references

| Project | Direct project references observed |
|---|---|
| Unit applications | `Forms.Extender`, BTC-e API, `WS.Controls`, `WS.Utils` |
| Bot applications | `Btce.Extender`, `Forms.Extender`, BTC-e API, `WS.Controls`, `WS.Utils` |
| Monitoring UI | `Btce.Extender`, `DB.Extender`, BTC-e API, `WS.Controls`, `WS.Utils` |
| Statistics application | `Btce.Extender`, `DB.Extender`, BTC-e API, Bitcoincharts API, `WS.Controls`, `WS.Math`, `WS.Utils` |
| Simulator applications | `Btce.Extender`, `Forms.Extender`, BTC-e API, `WS.Utils` |
| `Forms.Extender` | `Btce.Extender`, `DB.Extender`, BTC-e API, Bitcoincharts API, `WS.Controls`, `WS.Math`, `WS.Utils` |
| `Btce.Extender` | `DB.Extender`, BTC-e API, Bitcoincharts API, `WS.Math`, `WS.Utils` |
| `DB.Extender` | BTC-e API, `WS.DB`, `WS.Utils` |

## High-level direct-reference view

```mermaid
flowchart TB
  subgraph Apps[Executable applications]
    Units[Unit applications]
    Bots[Bot applications]
    UI[Monitoring UI]
    Stats[Statistics application]
    Sim[Simulator applications]
  end

  subgraph AppLayers[Application-specific libraries]
    Forms[Forms.Extender]
    Trading[Btce.Extender]
    DBExt[DB.Extender]
  end

  subgraph WS[Reusable WS libraries]
    Utils[WS.Utils]
    Math[WS.Math]
    Controls[WS.Controls]
    DB[WS.DB]
  end

  API[BTC-e API project]
  Charts[Bitcoincharts API project]
  SQLite[SQLite provider]

  Units --> Forms
  Bots --> Forms
  Bots --> Trading
  UI --> Trading
  UI --> DBExt
  Stats --> Trading
  Stats --> DBExt
  Sim --> Trading
  Sim --> Forms

  Forms --> Trading
  Forms --> DBExt
  Trading --> DBExt
  DBExt --> DB

  Units --> API
  Bots --> API
  UI --> API
  Stats --> API
  Sim --> API
  Forms --> API
  Trading --> API
  DBExt --> API

  Stats --> Charts
  Forms --> Charts
  Trading --> Charts

  Units --> Controls
  Bots --> Controls
  UI --> Controls
  Stats --> Controls
  Forms --> Controls

  Stats --> Math
  Forms --> Math
  Trading --> Math

  Units --> Utils
  Bots --> Utils
  UI --> Utils
  Stats --> Utils
  Sim --> Utils
  Forms --> Utils
  Trading --> Utils
  DBExt --> Utils

  DB --> SQLite
```

The executable projects also have direct references to the API and WS projects listed in the table. The diagram is a simplified overview; the table is the authoritative direct-reference summary.

## Dependencies not fully inspectable

The supplied BtceStockHive archive references API project paths including the BTC-e and Bitcoincharts API projects, but their full source is not present in the supplied archives. Consequently, this repository does not reproduce or claim to verify the internal implementation of those API clients.

The WS library archives contain several generations/variants of components. Only dependencies corroborated by project references or direct source usage should be treated as part of the BtceStockHive evidence.
