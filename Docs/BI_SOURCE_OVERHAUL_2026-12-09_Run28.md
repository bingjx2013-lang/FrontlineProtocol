# Frontline Protocol — Periodic Source Overhaul Run28

Date: 2026-12-09  
Formal release: **v11.0.0.2** (A=11, B=0, C=0, D=2)  
Audited source candidate: **v11.0.0.0**, historical only

## Repository verification
- `bingjx2013-lang/FrontlineProtocol`: current main tree is a documentation mirror; no Client, 枢纽 Server or Admin source tree is present. Repository metadata reports a push on 2026-12-08 and the active connection reports push permission.
- `We-MCS/Frontline-Protocol`: 4 tree entries; `Client/Assets/Editor/FrontlineAndroidBuild.cs` is only 3 bytes.
- `We-MCS/Project_Frontline-Protocol`: one 28-byte README.
- The current formal v11.0.0.2 binaries recorded in ARTIFACT_INDEX (516 entries / 1,631,499 bytes; runtime patch 35 entries) were not available in the mounted workspace.

## Actual source scope
Audited the locally available v11.0.0.0 candidate ZIP only: 490 entries, 1,432,078 bytes, CRC PASS, SHA-256 `a2c1e21c12e9076c96394228dfa18be07b8c9a7260183b6bda995933aa1198c9`. It is not the current formal release. This is not a claim that all current release source was read.

## Checks
- ZIP CRC PASS; JSON 56/56; Python compileall 18/18.
- Unity .meta pairing 145/145; 145 unique GUIDs.
- OBJ 28; 1,320 vertices; 928 faces; zero invalid indices.
- Local isolated Hub tests on port 18080: maintenance regression PASS; network regression PASS; WebSocket regression PASS; v11 metadata regression PASS.
- Default port 8080 was already occupied by an unrelated container process; tests used an isolated copied config on 18080.
- Unity Editor import/C# compilation/Play Mode, CI, Android build/install/device, Windows production host, TLS/WSS and stress/soak were NOT RUN. Aggregate suite not run.

## Findings
| ID | Risk | Evidence / status |
|---|---|---|
| FP-CLI-001 | P2 | Historical candidate Bootstrap still sets WebSocketPath from local config instead of applying advertised meta.websocket_path. Recheck against v11.0.0.2 required. |
| FP-NET-002 | P2 | Historical candidate Hub binds configured port directly; no verified fallback/discovery path in this source. Current v11.0.0.2 release notes claim a fix, but its binary was unavailable for verification. |
| FP-SEC-001 | P1 for public deployment | Local config defaults admin_cookie_secure=false; production TLS termination, trusted proxy and WSS acceptance remain unverified. |
| FP-CODE-001 | P3 | Historical server.py has a duplicate unreachable return in revoke_sessions_for_player; cleanup deferred until current source is available. |
| QA-AGG-001 | QA | Aggregate runner not executed in this run; individual passes are not promoted to aggregate PASS. |

## Change decision
No runtime source/config/API/schema/realtime/art changes were made. Runtime bug counts: new 0 / fixed 0 / closed 0. Formal version remains v11.0.0.2. No current-version full project package or deployable network patch was generated because only an older v11.0.0.0 candidate was available; relabeling it would be unsafe.

## Next verifiable action
Obtain the recorded v11.0.0.2 complete archive and network patch, verify their hashes, then recheck FP-CLI-001 and FP-NET-002 against that exact source before any patch or version change.
