# Project: Frontline Protocol — Daily Maintenance
Date: 2026-11-29 (Asia/Shanghai)
Run: 18
Server node: 枢纽

## Release decision
- Formal release remains **v11.0.0.0** (A=11, B=0, C=0, D=0).
- No runtime source/config/art/API/Schema/Realtime Protocol or art asset changes were made.
- v12.0.0.0 remains a blocked milestone; do not promote it.

## Current source provenance
This run re-opened and re-verified the 2026-11-20 complete package from the current conversation file workspace. This corrects the environment-specific Run 17 note that the binary was unavailable in that earlier run.
- Complete ZIP: `FrontlineProtocol_v11.0.0.0_Complete_Maintenance_2026-11-20.zip`
- 1,517,723 bytes; 497 entries; ZIP CRC PASS.
- SHA-256: `ed2c4420a2f0616aef295548c4146cb69f5888a6a603536767011b841c3c333e`
- Integration manifest: 495/495 exact.
- SHA256SUMS: 496/496 exact.
- The historical v11.0.0.1 candidate binary remains unavailable; its rebase cannot be confirmed. Do not overwrite it or skip to v11.0.0.2.

## GitHub repositories
- Formal `We-MCS/Project_Frontline-Protocol`: main contains only a 28-byte README; repo size 0; current connection pull=true / push=false.
- Legacy `We-MCS/Frontline-Protocol`: repo size 2; root exposes only a Client directory; push=false.
- Test mirror `bingjx2013-lang/FrontlineProtocol`: push=true; latest pre-Run18 commit was Run17 documentation. This repository is a documentation mirror, not the full source repository.

## Regression
- 12/12 self-contained tests PASS individually.
- 4/4 isolated-server tests PASS individually.
- Total: 16/16 individual entry points PASS.
- `maintenance_regression_test.py`: five consecutive PASS.
- Admin Cookie probes: 3/3 PASS.
- Aggregate `Tests/run_regression_suite.py`: INCOMPLETE; outer 300-second command timeout occurred at the WebSocket regression phase without final exit code. The WebSocket entry passed when run independently.

## Static integrity and assets
- Complete archive: 497 entries; CRC PASS.
- JSON: 57/57.
- Python compileall: 18/18.
- Unity .meta: 145/145 paired; 145 unique GUIDs.
- OBJ: 28 files, 1,320 vertices, 928 faces, zero invalid indices.
- C# lexical delimiter scan: 48 files, no structural errors; this is not C# compilation.
- Asset inventory: 30 Prefabs, 184 Art files, 2 Unity scenes, 7 materials, 4 animation clips.
- Root VERSION, Client VERSION, Unity bundleVersion, Hub config, Web Admin banner and PowerShell banner agree on v11.0.0.0; API Schema=1; Realtime Protocol=1.

## Confirmed findings
- **FP-CLI-001 / P2 / OPEN:** with `websocket_path=/ws-alt`, `/api/meta` publishes `/ws-alt`; `/ws-alt` accepts a handshake and returns welcome; default `/ws` returns HTTP 404. Unity Bootstrap still uses `config.websocketPath` and does not apply `meta.websocket_path`.
- **FP-NET-002 / P2 / OPEN:** an occupied configured TCP port causes Hub startup to exit with `OSError: [Errno 98] Address already in use`; no automatic fallback or actual-port metadata exists.
- **QA-AGG-001 / QA / OPEN:** aggregate runner has no clean final result within the 300-second outer execution window; independent entries pass.
- **FP-SEC-002 / deployment hardening note:** Cookie probes pass, but the server accepts `X-Forwarded-Proto=https` without validating the proxy source. It only forces the Secure attribute; it does not remove Secure. Production should use a trusted proxy that overwrites/strips this header or set `admin_cookie_secure=true`.

## Network patch provenance
- 2026-11-19 runtime overlay: 132,194 bytes; 33 ZIP entries; CRC PASS; SHA-256 `3b5c4be9e4909fb3756bf62c594bf3d3b0b617c5911a025dd807c1ca86637afc`; 31/31 payload files match the current complete package byte-for-byte. This is the historical v10.0.0.2 → v11.0.0.0 release overlay, not an update patch for an already-v11 installation.
- 2026-11-20 network regression patch: 41,530 bytes; 5 entries; CRC PASS; SHA-256 `c4fa943e9a42f86885522aff3a1b33c067c19902454d090cc6200f0ee4a556c3`; test harness only.

## External acceptance not run
Unity Editor import/C# compile, Play Mode, CI, Android APK/AAB build/install/device test, Windows Hub host validation, production TLS/WSS, pressure and soak tests were not run.

## Deliverables
- Daily Word report: 42,328 bytes; SHA-256 `798f6ce39a799e99ec4120cf270fe21208d097537b6f15abbe100efc7162a566`.
- No-code Word update log: 39,190 bytes; SHA-256 `ffe8924d8cc07cb63754506a73ee6e763c88ec59ac48e63fcc96a5251c7284d9`.
- Evidence ZIP: 85,484 bytes; 13 entries; CRC PASS; SHA-256 `010dfec6b1bf572bc1746b6c298c143fb5045134b70df8c5dc72d5c1c5f0969b`.
- No new complete project ZIP or deployable runtime network patch was generated because no runtime source was changed.
