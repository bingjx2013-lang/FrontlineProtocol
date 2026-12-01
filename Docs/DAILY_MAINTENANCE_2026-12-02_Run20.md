# Daily Maintenance — 2026-12-02 — Run 20

## Result

- Verified current release: **v11.0.0.2** (A=11, B=0, C=0, D=2). The v12.0.0.0 handover reference was not present as a complete, verifiable source tree in the current accessible files or connected repositories; no version jump was inferred.
- Re-verified the Run 19 complete project ZIP: 1,631,499 bytes, 516 entries, CRC PASS, SHA-256 `77ae90174901414019bacdb95967220cbfb890434a63f17f624a9b8ca857a95d`.
- Re-verified the Run 19 network runtime patch ZIP: 104,349 bytes, 35 entries, CRC PASS, SHA-256 `ccf1bd6ffa56a6f2955f3900060fc25d1d47a61085ad2ac4678b04b9ba8877c8`. Its 32 manifest payload entries and 33 checksum records all pass.
- Client, server config, Unity bundleVersion and Admin Panel all identify v11.0.0.2. API Schema and Realtime Protocol remain v1; server node is 枢纽.

## Regression

- 13/13 self-contained test entry points passed individually.
- 4/4 isolated-server tests passed individually: network, WebSocket, HTTP smoke and v11 metadata/auth-boundary tests.
- Total: **17/17 independent regression entry points PASS**.
- Maintenance regression repeated 5/5; network discovery repeated 3/3.
- The aggregate runner did not return its final summary within the execution window. It remains **INCOMPLETE**, tracked as QA-AGG-001; it is not reported as PASS.

## Static and asset integrity

- Internal SHA256SUMS: 515/515 PASS.
- Integration manifest: 514/514 PASS.
- JSON: 63/63 parse PASS.
- Python compileall: 19/19 PASS.
- Unity .meta: 145/145 paired, 145 unique GUIDs, no orphan or missing importable metadata.
- OBJ: 28 files, 1,320 vertices, 928 faces, zero invalid face indices.
- C# lexical scan: 48 files, zero delimiter errors; this is not C# compilation.
- Inventory unchanged: 30 Prefabs, 184 Art files, 2 scenes, 7 materials and 4 animation clips.

## Findings and actions

- FP-CLI-001 and FP-NET-002 from Run 19 were revalidated; no new runtime defect was reproduced.
- Run 19's top-level `DELIVERY_SHA256SUMS.txt` mixed top-level files with paths that only existed inside ZIP archives. Its `sha256sum -c` check failed for 14 missing root-relative paths, while the actual ZIP/DOCX artifacts and their internal manifests verified. A corrected top-level checksum file was generated and passed 6/6.
- The repository's leading `VERSION.md` status block still described v11.0.0.0 despite the Run 19 v11.0.0.2 record. This status block and the artifact index were synchronized to the verified current release; older entries remain as history.
- No source, runtime, gameplay, art, API, Schema or Realtime Protocol changes were made. Formal version remains v11.0.0.2; no new full project ZIP or runtime network patch was generated.

## External acceptance not run

Unity Editor import, C# compilation, Play Mode, CI, Android APK/AAB build, Android installation/device test, Windows host test, production TLS/WSS, pressure and soak testing were not run.

## GitHub

The formal repository `We-MCS/Project_Frontline-Protocol` remains README-only and is not writable through the current connection. The legacy `We-MCS/Frontline-Protocol` repository contains only the Client directory and is not writable. This writable mirror contains documentation only; binary ZIP/DOCX artifacts remain in the ChatGPT file workspace.
