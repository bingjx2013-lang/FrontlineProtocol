# Daily Maintenance — 2026-12-03 — Run 21

## Result
- Verified formal release: **v11.0.0.2** (A=11, B=0, C=0, D=2). No verified complete v12.0.0.0 source tree was found; no version jump inferred.
- Run 19 complete project: 1631499 bytes; 516 entries; CRC PASS; SHA-256 `77ae90174901414019bacdb95967220cbfb890434a63f17f624a9b8ca857a95d`.
- Run 19 network runtime patch: 104349 bytes; 35 entries; CRC PASS; SHA-256 `ccf1bd6ffa56a6f2955f3900060fc25d1d47a61085ad2ac4678b04b9ba8877c8`.
- Patch reconciliation: 31/31 payload files match manifest and complete project; 1 deletion record is correctly absent; patch checksums 33/33 PASS.
- Client, Unity bundleVersion, 枢纽 config and Admin Panel all report v11.0.0.2; API Schema v1; Realtime Protocol v1.

## GitHub
- `We-MCS/Project_Frontline-Protocol`: size 0, README-only, push=false.
- `We-MCS/Frontline-Protocol`: size 2, Client directory only, push=false.
- `bingjx2013-lang/FrontlineProtocol`: size 319, Docs/README/VERSION documentation mirror, push=true.
- Latest pre-Run21 mirror commit: `ba3fe0f473351c1f587473bd4612e79269a19605`.

## Regression
- 13/13 self-contained + 4/4 isolated-server entries passed independently: **17/17 PASS**.
- Maintenance repeat 5/5; network discovery repeat 3/3.
- Aggregate runner did not return its final summary within the 240-second execution window; **INCOMPLETE**, QA-AGG-001 remains OPEN. No deterministic cause established; no runner/product code change.

## Static integrity
- Internal SHA256SUMS 515/515; integration manifest 514/514; JSON 63/63; Python compileall 19/19.
- Unity .meta 145/145 paired; 145 unique GUIDs; no missing/orphan metadata.
- OBJ 28 files, 1320 vertices, 928 faces, zero invalid indices.
- C# lexical scan 48/48 (not compilation); Art folder 184 files including .meta; 30 Prefabs, 2 scenes, 7 materials, 4 animation clips.

## Findings and actions
- FP-CLI-001 and FP-NET-002 revalidated; no regressions.
- Repaired Run20 packaging: restored two missing Markdown files and corrected Run19 checksum paths. Run20 local checksum list now passes 8/8; Run19 artifact list passes 6/6.
- No source/runtime/gameplay/art/API/Schema/Realtime Protocol change; formal release remains v11.0.0.2.

## Not run
Unity Editor import/compile/Play Mode, CI, Android build/install/device test, Windows 枢纽 host, production TLS/WSS, pressure/soak, and Stage B final visual acceptance were not run.


## GitHub documentation sync
- Updated `VERSION.md`, `Docs/ARTIFACT_INDEX.md`, and added this Run 21 report in the writable documentation mirror.
- Commits: VERSION `9458d084c4e571d94f6bb6662fb04a38100e71de`; artifact index `782c96fd42b204f1ca3576d78ddb80fdd0e89f02`; daily report `b882dd9d1f524c175d85e7560568c0bfb1165252`.
- Latest mirror branch head at initial publication: `b882dd9d1f524c175d85e7560568c0bfb1165252`. Only Markdown docs were committed; no source or binary artifacts were uploaded.

- Final artifact-hash correction commits: Run 21 report `2bae951172a249ed3a6d8644b82511f8517e0438`; artifact index `10bd823b6596a349ec596c043ea44fa812b67b66`. Initial hash-correction branch head: `10bd823b6596a349ec596c043ea44fa812b67b66`; final index correction is recorded in `GITHUB_DOCS_SYNC_CHANGELOG.md`.
- Final artifact-index checksum refresh commit: `5c1cfe039d3c450e11cd36b68e2b63e81e466464`.
