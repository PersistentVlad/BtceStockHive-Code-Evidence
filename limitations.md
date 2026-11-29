# Scope, limitations and verification notes

## Historical deployment

- The developer reports operation on one computer with 13 market-data Units and 4 trading Bots running simultaneously.
- The architecture could potentially be placed on multiple machines using a shared network directory or VPS, but such a deployment is not claimed as tested.
- The reported Unit/Bot lifecycle included manual start, pause/resume and stop controls.
- The developer reports adaptive retry/slowdown for Units and stale-ticker suspension for Bots.

## Testing and validation

- There was no formal automated unit-test suite.
- The developer reports manual testing, simulation/virtual trading and application-level logging of key actions.
- No independently verified profit, uptime, throughput, recovery-time or reliability benchmark is available in this evidence set.

## Technical limitations

- Historical technology stack: C#, .NET Framework 4.0, Windows Forms and SQLite.
- The shared SQLite database acted as inter-process communication and persistence; no dedicated broker or streaming platform is evidenced.
- Multi-machine concurrency and network-share behavior were not validated.
- Some API project source files and external dependencies are absent from the archives; full solution reconstruction is not established.
- Historical SQL construction uses string composition in places. This code is included as historical evidence, not as a modern secure coding recommendation.

## Provenance

Evidence excerpts were selected from three archives supplied by the developer:
- `BtceStockHive.zip`
- `WS.zip`
- `WS_deprecated.zip`

Each evidence page identifies its original source path. Excerpts are intentionally partial and may rely on types, project references or supporting code not included here.

## Rights and third-party code

This repository is a technical portfolio presentation. Third-party libraries and dependencies remain subject to their own licenses. The source excerpts are not offered under an open-source license; see `LICENSE`.
