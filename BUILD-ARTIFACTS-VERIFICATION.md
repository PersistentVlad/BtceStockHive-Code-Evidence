# Build Artifacts and PDB Verification

## Scope

This report records a technical inspection of the additional archive supplied as `2018.04.18 BtceStockHive.zip`. It supplements, but does not replace, the source-code excerpts and earlier provenance record.

The archive is 83,361,871 bytes (79.5 MiB), contains 2,358 ZIP entries, and has SHA-256:

`6eb0096feff789cd1b28890f2509623e432205c9c791657461ead1e51ab4e1f8`

The digest identifies the exact archive copy reviewed here. It does not independently authenticate who created it or when the underlying files were first created.

## Inventory

| Artifact type | Count in archive |
|---|---:|
| PDB files | 456 |
| EXE files | 87 |
| DLL files | 694 |
| Visual Studio project files (`.csproj`) | 26 |
| Visual Studio solution files (`.sln`) | 5 |
| Total ZIP entries | 2,358 |

These are archive entry counts, not counts of unique products or independently developed modules. The archive contains repeated copies of shared dependencies in multiple application output directories, Debug/Release and `bin`/`obj` copies, and third-party libraries.

The PDB inventory includes 32 distinct project/module PDB names. The archive contains PDBs under the Bot, Unit, App and shared-library project trees. Examples include `Bot_btc_usd.pdb`, `Unit_btc_usd.pdb`, `App.UI.pdb`, `App.Statistics.pdb`, `App.Simulator.pdb`, `Btce.Extender.pdb`, `BtceApi.pdb`, `DB.Extender.pdb`, `Forms.Extender.pdb`, `WS.Controls.pdb`, `WS.DB.pdb`, `WS.Math.pdb` and `WS.Utils.pdb`.

## PDB-to-binary correspondence

The inspection compared the PE debug-information path embedded in selected EXE files with the corresponding PDB files present in the archive. The executable and PDB pairs below agree on the project-specific PDB path and contain matching project/module naming. This is a technical correspondence check, not a cryptographic proof that the executable was built from the exact source snapshot currently published in this repository.

| Component | EXE location in supplied archive | PDB referenced by EXE | Matching PDB present |
|---|---|---|---|
| BTC/USD Bot Debug | `Bots/Bot_btc_usd/bin/Debug/Bot_btc_usd.exe` | `Bots/Bot_btc_usd/obj/x86/Debug/Bot_btc_usd.pdb` | Yes; also a copy under `bin/Debug` |
| BTC/USD Bot Release | `Bots/Bot_btc_usd/obj/x86/Release/Bot_btc_usd.exe` | `Bots/Bot_btc_usd/obj/x86/Release/Bot_btc_usd.pdb` | Yes |
| BTC/USD Unit Release | `Units/Unit_btc_usd/bin/Release/Unit_btc_usd.exe` | Project PDB in the same output directory | Yes |
| UI Release | `App/App.UI/App.UI/bin/Release/App.UI.exe` | Project PDB in the same output directory | Yes |
| Statistics Release | `App/App.Statistics/App.Statistics/bin/Release/App.Statistics.exe` | Project PDB in the same output directory | Yes |
| BTC/USD Simulator Debug | `App/App.Simulator/App.Simulator.btc_usd/bin/Debug/App.Simulator.exe` | Project PDB in the same output directory | Yes |

For the BTC/USD Bot, the embedded CodeView path in the Debug executable is:

`D:\\Projects\\Bitcoin\\BtceStockHive\\Bots\\Bot_btc_usd\\obj\\x86\\Debug\\Bot_btc_usd.pdb`

The corresponding PDB contains source-file references including:

- `D:\\Projects\\Bitcoin\\BtceStockHive\\Bots\\Bot_btc_usd\\Program.cs`
- `D:\\Projects\\Bitcoin\\BtceStockHive\\Bots\\Bot_btc_usd\\Forms\\Bot_btc_usd.cs`

The Release EXE/PDB pair under `obj/x86/Release` likewise refers to the matching Release PDB path and contains the same project source-file paths. The archive includes both Debug and Release Bot build artifacts, including an EXE/PDB pair timestamped April 18, 2018.

## Build-time evidence

The archive contains project build artifacts with timestamps spanning January 2017 through April 18, 2018. Examples:

| Component | Artifact | Timestamp recorded in archive |
|---|---|---|
| BTC/USD Unit | Release EXE and PDB | 2017-02-03 03:30:38 |
| BTC/USD Bot | Debug EXE and PDB | 2017-03-29 00:15:52 |
| UI | Release EXE and PDB | 2017-09-17 14:46:20 |
| Statistics | Release EXE and PDB | 2018-01-29 18:56:02 |
| Simulator BTC/USD | Debug EXE and PDB | 2018-03-19 03:10:30 |
| BTC/USD Bot | Release EXE and PDB in `obj/x86/Release` | 2018-04-18 12:14:42 |

The PE COFF timestamps inspected in selected EXE files are consistent with the corresponding build dates. For example, the BTC/USD Bot Debug executable has a PE timestamp of 2017-03-29 00:15:52 UTC, and the BTC/USD Bot Release executable has a PE timestamp of 2018-04-18 12:14:42 UTC.

ZIP entry timestamps and PE timestamps are metadata. They can be changed and should not be treated as tamper-proof timestamps or standalone proof of historical authorship. Their evidentiary value is stronger when considered together with matching PDB references, source paths, project files, and a consistent multi-year build sequence.

## Representative SHA-256 fingerprints

The following hashes identify selected original binary/debug artifacts inside the supplied archive. The binaries themselves are intentionally not republished in this repository.

| Artifact | Size (bytes) | SHA-256 |
|---|---:|---|
| Bot BTC/USD Debug EXE | 6,144 | `27525a11c7093af8ffe4d1a64a6c16aa4324a516839b7351936000cb48450372` |
| Bot BTC/USD Debug PDB | 13,824 | `709014cb65f2e1e74b433be7a0b1d71d31bd23fd12bc222d689af67da9da3101` |
| Bot BTC/USD Release EXE (`obj/x86/Release`) | 6,144 | `a9ec9dfbdd1aa4288b21dbf6f10f71ed4ff5af145576ce3e6751583ea91868c4` |
| Bot BTC/USD Release PDB (`obj/x86/Release`) | 13,824 | `5d808b42ee3e13a1a472b97a0f5b348b9030cdac4ac9410ca082e9892269e887` |
| Unit BTC/USD Release EXE | 5,632 | `dda1ffdf7ae719d50c667db49ec00700a1e80f018cb9c936f2804bbd11dce121` |
| Unit BTC/USD Release PDB | 15,872 | `d42b9d80406224fc308299013581acb0771144288fbf5d13419d0f6c1d8ec1f5` |
| UI Release EXE | 45,568 | `1978e6a3107c700dae5d499d61b3ab5834f8a6c7085219748f781e7bd37bc8d9` |
| UI Release PDB | 67,072 | `e0a8ecae96cc5c12eb7e63a444a6c820f24b60f003da472aa14c6cee7e250060` |
| Statistics Release EXE | 27,648 | `54547ca55bd9ed639056d868691a953c4118e18c96a30ad7c6300b476ebf4fe3` |
| Statistics Release PDB | 48,640 | `8d4092fd2c4a9412fb9ea2b0ede63a037a4c2378790669e6624719e3e7bdcf41` |
| Simulator BTC/USD Debug EXE | 9,216 | `b46773fa2ddc1d2bf034b781ca1ecc0d86ef154a6485afd7f37c3b99f6b8093c` |
| Simulator BTC/USD Debug PDB | 19,968 | `750d30ee304fd521a6a9b9d36603ad4314ac735d04fb986caeda2b4f10b1fd1f` |

Paths in this table are relative to the `BtceStockHive/` directory inside the archive.

## What this evidence supports

Taken together, the inspected materials support the following limited conclusions:

1. The supplied archive contains a multi-project Visual Studio solution structure for Bots, Units, UI, Statistics, Simulator and shared libraries.
2. The archive contains compiled application artifacts and associated debug-symbol files for multiple components.
3. Selected executables refer to PDB files whose paths match PDB artifacts present in the archive.
4. The inspected PDBs contain source-file paths and module/type names consistent with the supplied project structure.
5. Build metadata across several components is consistent with activity during 2017 and through April 18, 2018.

## What this evidence does not prove

- It does not independently prove the identity of the original developer or exclusive authorship.
- It does not cryptographically bind every published source excerpt to every archived binary.
- It does not prove that the software was deployed in production, operated continuously, or generated profitable trades.
- It does not establish that every timestamp is authentic or impossible to alter.
- It does not establish that the current GitHub repository is a byte-for-byte copy of the original development repository.
- It does not prove that all dependencies or source projects are present or that the solution can be rebuilt today.

## Publication and security decision

The repository publishes this analysis and selected hashes, not the full EXE/DLL/PDB collection. The binary archive contains many repeated dependencies and may contain configuration or environment details not appropriate for public release. No executable, PDB, configuration file, database or credential-bearing artifact from this archive has been uploaded as part of this evidence update.

The original archive should be retained privately as the source package against which the hashes above can be checked. Before any future publication of original binaries or configuration files, they should be reviewed for secrets, personal data, third-party licensing and operational infrastructure details.
