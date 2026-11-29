# Source Provenance

## Purpose

This document records the origin and editorial handling of the code excerpts published in this repository. It distinguishes supplied project material from the evidence collection prepared for this portfolio.

## Source archives reviewed

The evidence collection was prepared from three archives supplied by the developer for this review:

| Archive | Size | SHA-256 |
|---|---:|---|
| `BtceStockHive.zip` | 2,179,943 bytes | `3e168107e9b3f082106f3315a2b87f76ef07a14dc82203647ba57110ef22377b` |
| `WS.zip` | 3,397,722 bytes | `aa69a7977f887fef49b282bf73cec4f18f60305a152f10f1c984e263d5106e6b` |
| `WS_deprecated.zip` | 3,174,121 bytes | `ead9df19e83f815055064d11d51f146c700db53acfa446918aa5fcbb0fcb2551` |

The hashes identify the exact archive copies used to prepare this repository. They allow a later copy to be checked for byte-for-byte identity. They do **not** independently establish when the underlying source files were created or prove authorship.

## Source-to-evidence mapping

| Published evidence | Source archive | Original source path / material |
|---|---|---|
| [01 — Market-data collection](evidence/01-market-data-collection.md) | `BtceStockHive.zip` | `BtceStockHive/Forms/Forms.Extender/BaseTrayForm.cs` |
| [02 — Bot data consumption](evidence/02-bot-data-consumption.md) | `BtceStockHive.zip` | `BtceStockHive/Forms/Forms.Extender/BaseBotForm.cs` |
| [03 — SQLite data layer](evidence/03-sqlite-data-layer.md) | `BtceStockHive.zip` | `BtceStockHive/DB/DB.Extender/DB/BaseProvider_pair.cs` |
| [04 — Strategy and execution](evidence/04-strategy-and-execution.md) | `BtceStockHive.zip` | `BtceStockHive/Btce/Btce.Extender/Trading/Trader/BulletShotTrade.cs`; `BtceStockHive/Btce/Btce.Extender/Strategy/BulletShot.cs` |
| [05 — WS database infrastructure](evidence/05-ws-database-infrastructure.md) | `WS_deprecated.zip` | `WS_deprecated/WS.DB/BaseProvider.cs`; `WS_deprecated/WS.DB/SQLite/Provider.cs` |
| [06 — Dependency map](evidence/06-dependency-map.md) | `BtceStockHive.zip` | Visual Studio `.csproj` project-reference entries |
| [Original Bot project metadata](original-artifacts/Bot_btc_usd.csproj) | `BtceStockHive.zip` | `BtceStockHive/Bots/Bot_btc_usd/Bot_btc_usd.csproj` |

## Editorial handling

- Evidence documents identify the original source path.
- Published code excerpts were selected for relevance and placed into Markdown evidence pages.
- Explanatory headings, annotations and surrounding prose were written for this repository.
- Some excerpts are shortened and explicitly marked where context has been omitted.
- The original project metadata artifact is published separately. Its XML text has been retained with line endings normalized for repository publication.
- The original ZIP archives are not included in this public repository.

## Historical timestamps and project period

The project period of **2013–2018** and the role **Lead Developer / System Architect** are stated by the developer.

The supplied ZIP entries display timestamps on **November 29, 2026**. These timestamps are consistent with the archives being packaged for the current review; they are not evidence of the original source-file creation dates. No claim is made that the archive timestamps independently verify the 2013–2018 development period.

The source files and their project references provide technical material for review, but the current evidence collection does not independently prove the original creation dates or exclusive authorship of every file.

## Potential additional provenance evidence

If available, stronger historical evidence could include original version-control history, dated backups retained from the development period, contemporaneous release packages, dated screenshots, original operational logs, or other third-party records. Any such material should be described with its actual origin and limitations.

## Integrity verification

To verify a retained copy of any supplied archive, calculate its SHA-256 digest and compare it with the value above. A matching digest confirms that the archive copy is identical to the one used for this evidence collection; it does not authenticate historical origin or authorship.


## Additional build-artifact archive reviewed

A fourth archive was supplied for a separate build-artifact and PDB inspection:

| Archive | Size | SHA-256 |
|---|---:|---|
| `2018.04.18 BtceStockHive.zip` | 83,361,871 bytes | `6eb0096feff789cd1b28890f2509623e432205c9c791657461ead1e51ab4e1f8` |

The archive contains 2,358 ZIP entries, including 456 PDB files, 87 EXE files, 694 DLL files, 26 `.csproj` files and 5 `.sln` files. Counts include repeated copies of shared dependencies and build outputs; they are not counts of unique authored modules.

The inspection found project-specific PDBs across Bot, Unit, App and shared-library trees. Selected EXEs contain CodeView PDB paths that correspond to PDB files present in the archive. For example, the BTC/USD Bot Debug executable refers to:

`D:\\Projects\\Bitcoin\\BtceStockHive\\Bots\\Bot_btc_usd\\obj\\x86\\Debug\\Bot_btc_usd.pdb`

The corresponding PDB contains source paths for `Program.cs` and `Forms\\Bot_btc_usd.cs` under the same project directory. The Release EXE/PDB pair in `obj/x86/Release` shows the corresponding Release path. Selected build artifacts have timestamps spanning January 2017 through April 18, 2018.

Detailed inventory, representative SHA-256 fingerprints, PDB-to-EXE correspondence examples, and evidentiary limitations are recorded in [BUILD-ARTIFACTS-VERIFICATION.md](BUILD-ARTIFACTS-VERIFICATION.md).

As with the earlier archives, the digest authenticates only the exact archive copy reviewed. PE and ZIP timestamps and embedded source paths are technical metadata that can be modified; they strengthen consistency when considered together but do not independently prove authorship, original creation date, deployment, or profitability. No binary files from this archive were published.


## Availability for private verification

Original source and build archives are retained by the developer and can be made available for private technical verification upon reasonable request, subject to confidentiality and third-party licensing restrictions.
