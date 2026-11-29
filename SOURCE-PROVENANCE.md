# Source Provenance

## Purpose

This document records the origin and editorial handling of the code excerpts published in this repository. It is intended to distinguish the supplied historical project material from the evidence collection prepared for this portfolio.

## Source archives reviewed

The evidence collection was prepared from the following archives supplied by the developer for this review:

| Archive | Content used |
|---|---|
| `BtceStockHive.zip` | Original application, Unit/Bot, trading, database-extension and Visual Studio project files |
| `WS.zip` | Reusable WS library source files |
| `WS_deprecated.zip` | Additional/older WS library projects and database provider implementation |

The archives were supplied in this conversation. Their availability to the reviewer establishes the source material used for this collection, but does not independently establish when the original archives or their contents were first created.

## Source-to-evidence mapping

| Published evidence | Source archive | Original source path / material |
|---|---|---|
| [01 — Market-data collection](evidence/01-market-data-collection.md) | `BtceStockHive.zip` | `Forms/Forms.Extender/BaseTrayForm.cs` |
| [02 — Bot data consumption](evidence/02-bot-data-consumption.md) | `BtceStockHive.zip` | `Forms/Forms.Extender/BaseBotForm.cs` |
| [03 — SQLite data layer](evidence/03-sqlite-data-layer.md) | `BtceStockHive.zip` | `DB/DB.Extender/DB/BaseProvider_pair.cs` |
| [04 — Strategy and execution](evidence/04-strategy-and-execution.md) | `BtceStockHive.zip` | `Btce/Btce.Extender/Trading/Trader/BulletShotTrade.cs`; `Btce/Btce.Extender/Strategy/BulletShot.cs` |
| [05 — WS database infrastructure](evidence/05-ws-database-infrastructure.md) | `WS_deprecated.zip` | `WS.DB/BaseProvider.cs`; `WS.DB/SQLite/Provider.cs` |
| [06 — Dependency map](evidence/06-dependency-map.md) | `BtceStockHive.zip` | Visual Studio `.csproj` project-reference entries |

## Editorial handling

- Each evidence document identifies the original source path.
- Published code excerpts were selected for relevance and placed into Markdown evidence pages.
- Explanatory headings, annotations and surrounding prose were written for this repository.
- Some excerpts are shortened and explicitly marked where context has been omitted.
- No claim is made that the excerpts constitute complete source files or a buildable version of the original system.
- The repository does not include the original ZIP archives.

## Historical date and authorship

The project period of **2013–2018** and the role **Lead Developer / System Architect** are stated by the developer and are consistent with the historical project description. The source archives and code excerpts provide technical material for review, but the current evidence collection does not independently prove the original creation dates or exclusive authorship of every file.

Potential additional provenance evidence, if available, could include original version-control history, dated project backups, contemporaneous release packages, screenshots, original logs, or other records from the period. Such artifacts should be described with their actual origin and limitations.

## Integrity hashes

SHA-256 hashes and archive sizes have not been added in this version. They should only be published after calculating them directly from the exact original archive files retained by the developer. No hash or original-file timestamp is inferred from the upload or repository preparation date.
