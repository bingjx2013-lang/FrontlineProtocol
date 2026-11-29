# Daily Maintenance — 2026-11-30 — Run 19

- Verified actual complete baseline: v11.0.0.0, 1,517,723 bytes, 497 ZIP entries, CRC PASS, SHA-256 `ed2c4420a2f0616aef295548c4146cb69f5888a6a603536767011b841c3c333e`.
- GitHub formal repository `We-MCS/Project_Frontline-Protocol` main contains only README.md (28 bytes) and is not writable; legacy `We-MCS/Frontline-Protocol` root contains only Client; docs mirror is documentation-only.
- Pre-fix reproduction confirmed FP-CLI-001 and FP-NET-002. Both fixed across Unity client, 枢纽, Admin Panel, API metadata/schema and release docs.
- Formal version: v11.0.0.2 (A=11, B=0, C=0, D=2); 2 runtime bugs newly registered and fixed.
- Regression: 17/17 individual PASS; maintenance repeat 5/5; network discovery repeat 3/3.
- Static integrity: 63/63 JSON; 514/514 integration manifest; 515/515 SHA256SUMS; 19/19 Python compile; 145/145 .meta with unique GUIDs; 28 OBJ / 1,320 vertices / 928 faces / zero invalid indices; 48 C# lexical scans (not compilation).
- Complete project ZIP: 1,631,499 bytes, 516 entries, CRC PASS, SHA-256 `77ae90174901414019bacdb95967220cbfb890434a63f17f624a9b8ca857a95d`.
- Network runtime patch ZIP: 104,349 bytes, 35 entries, CRC PASS, SHA-256 `ccf1bd6ffa56a6f2955f3900060fc25d1d47a61085ad2ac4678b04b9ba8877c8`.
- QA-AGG-001 remains OPEN. Unity Editor import/compile, Play Mode, CI, Android build/install/device, Windows host, production TLS/WSS, pressure/soak tests were not run.
- Binary packages remain in the ChatGPT file workspace; this GitHub mirror commit contains this Markdown report and the updated artifact index only.
