# Project: Frontline Protocol — Bi-Daily Milestone Maintenance
Date: 2026-11-29 (Asia/Shanghai)
Run: 17
Server node: 枢纽

## Release decision
- Formal release remains **v11.0.0.0**.
- Next major milestone target remains **v12.0.0.0** (A: 11 → 12; B/C/D reset to 0), but release is BLOCKED.
- No runtime source/config/art/API/protocol/Schema changes were made; no version increment.
- Bug counter this run: newly registered / fixed / closed = **0 / 0 / 0**. FP-CLI-001 and FP-NET-002 are carried-forward OPEN findings; QA-AGG-001 remains an infrastructure issue.

## Repository verification
- Formal main We-MCS/Project_Frontline-Protocol: main contains only a 28-byte README; repository size 0 KB; current connector permission pull=true / push=false.
- Legacy We-MCS/Frontline-Protocol: recursive tree has four entries, including only a 3-byte FrontlineAndroidBuild.cs source-like stub; push=false.
- Test mirror bingjx2013-lang/FrontlineProtocol: 29 documentation/text entries, no Client/Server/Admin source tree; push=true. This update is documentation-only and does not change the formal main repository.

## Source provenance
- Latest documented formal source: FrontlineProtocol_v11.0.0.0_Complete_Maintenance_2026-11-20.zip, 1,517,723 bytes, 497 entries, CRC PASS, SHA-256 ed2c4420a2f0616aef295548c4146cb69f5888a6a603536767011b841c3c333e; last reverified in Run 16. Its binary is not present in this run's current conversation files, full Library listing or mounted workspace.
- Latest physically accessible source: 2026-11-15 v11.0.0.0, 1,432,078 bytes, 490 entries, CRC PASS, SHA-256 a2c1e21c12e9076c96394228dfa18be07b8c9a7260183b6bda995933aa1198c9.
- Accessible 2026-11-15 network overlay: 132,041 bytes, 33 entries, CRC PASS, SHA-256 0e9478cc73271e5b51106111c2b8b15347d63557bcf474224ed30331a29088d5. This is the historical v10.0.0.2 → v11.0.0.0 release overlay, not an update patch for an already-v11 installation.
- Run 15 recorded a v11.0.0.1 candidate (508 entries; SHA-256 c918f99eb4370cc0814bea415a88761907597303d01b7b937a554c30444a243d) and 30-entry candidate patch (SHA-256 995e06544b226c842b738653dc0354d2674d3b9ec7910060689342dfa432f499). Run 16 and this run could not retrieve either binary; candidate remains unreconciled and not promoted.
- Complete v12 Client/Hub Server/Admin source, 12-group art overlay, FieldOperationsCatalog_v12.json and v12 manifests remain unavailable.

## Static verification on the accessible 2026-11-15 archive
- Integration manifest: 488/488 exact path/size/SHA matches.
- SHA256SUMS: 489/489 records match.
- JSON: 56/56 parse.
- Python compileall: 18 files, exit 0.
- Unity .meta: 145/145 paired; 145 unique GUIDs; missing/orphan/duplicate = 0.
- OBJ: 28 files; 1,320 vertices; 928 faces; invalid indices = 0.
- C# lexical delimiter scan: 48 files, 0 structural delimiter errors; this is not a C# compile.
- Root VERSION, Unity bundleVersion, Hub config and Web Admin banner agree on v11.0.0.0; API Schema=1; Realtime Protocol=1; server node=枢纽.
- No separate Android Gradle Admin project is present in the accessible archive.

## Regression
- 12/12 self-contained entries PASS individually.
- 4/4 isolated-server entries PASS individually.
- Total 16/16 individual entry points PASS.
- maintenance_regression_test.py repeated 5/5 PASS.
- Aggregate runner exceeded the 300-second outer execution window while running deep_maintenance_regression_test.py. That test and the remaining tests were run individually and passed; aggregate runner remains INCOMPLETE, not PASS.

## Confirmed findings
- **FP-CLI-001 / P2 / OPEN:** /api/meta advertises /ws-alt; authenticated /ws-alt handshake returns HTTP 101; /ws returns HTTP 404. Unity bootstrap still assigns config.websocketPath and does not apply meta.websocket_path.
- **FP-NET-002 / P2 / OPEN:** an occupied configured TCP port causes the Hub process to exit with code 1 and an address-in-use error. No automatic port fallback, actual-port metadata or client discovery exists.
- **QA-AGG-001 / QA infrastructure / OPEN:** aggregate runner does not return a clean exit within the 300-second execution window even though child tests pass individually.
- **FP-SEC-001 / production deployment risk:** local HTTP default has admin_cookie_secure=false; production TLS/WSS and trusted-proxy acceptance are untested.

## v12 milestone proposal
Implement atomic Hub port fallback, actual-port publication, safe Client adoption of websocket_path, LAN discovery that treats broadcasts only as untrusted candidates, and Admin diagnostics for preferred/actual port and node identity. Coordinate Client, Hub, Web Admin, API Schema v2, version metadata, tests and deployment documentation. Realtime Protocol can remain v1 if message semantics do not change. Detailed Word specification is delivered in the ChatGPT file workspace; no runtime patch was applied.

## Deliverables
- Word milestone report: FrontlineProtocol_BiDaily_Milestone_Report_2026-11-29.docx, 42,329 bytes, SHA-256 58cf9f46c1ea877a2107b5503c6487ee686eab90357d669172d320a83e6276e3.
- Word no-code update log: FrontlineProtocol_v11.0.0.0_No_Code_Change_Update_Log_2026-11-29.docx, 39,647 bytes, SHA-256 fb7ecde29bb90cef429414264c43800154a3d7fd16d7f40dfe09966ec5ce67e1.
- Word static audit: FrontlineProtocol_v11.0.0.0_Static_Audit_Report_2026-11-29.docx, 40,736 bytes, SHA-256 b455c94e0cc54b2c71c75472eb3a1c6f10138a51d4b47ce9dd1aa0ade1d1f0b4.
- Word v12 network resilience specification: FrontlineProtocol_v12.0.0.0_Network_Resilience_Implementation_Spec_2026-11-29.docx, 41,774 bytes, SHA-256 1b84ab69883511f30cca422c5fa72707dac73865057b8171258a7b78da6a5981.
- Test-only network probes ZIP: 5,086 bytes, four entries, CRC PASS, SHA-256 467923b436bac2bd4c37f5d90a1158cee33b65c43c138cbad104466f74bb6dc6. Not a runtime patch.
- Evidence ZIP: 218,153 bytes, 18 entries, CRC PASS, internal SHA 17/17, SHA-256 5bfc67671d08eb46527ac5e9af7d33e7ab6087c63b580f2586d981c7f84fcf8d.

## Not run
Unity Editor import/C# compile, Play Mode, CI, Android APK/AAB build/install/device test, Windows Hub host validation, production TLS/WSS, pressure/soak and visual art acceptance.

## Release gate
Do not create v12.0.0.0 until the 2026-11-20 formal source and v11.0.0.1 candidate binaries are restored and compared, and the complete v12 Client/Hub Server/Admin source, 12-group art overlay, catalog and manifests are available.
