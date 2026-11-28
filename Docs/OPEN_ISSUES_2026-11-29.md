# Frontline Protocol — Open Findings Register
Date: 2026-11-29 · Run 17 · Formal baseline v11.0.0.0

| ID | Priority | Status | Component | Evidence | Required coordinated scope |
|---|---|---|---|---|---|
| FP-CLI-001 | P2 | OPEN (carried) | Unity Client / 枢纽 | /api/meta advertises /ws-alt; authenticated /ws-alt returns 101; /ws returns 404; Bootstrap still uses config.websocketPath. | Client metadata validation/application, fallback, regression and compatibility docs |
| FP-NET-002 | P2 | OPEN (confirmed) | 枢纽 / Client / Admin / API | Occupied configured port causes Hub exit code 1 with address-in-use error; no fallback or actual-port discovery. | Atomic bind retry, actual-port metadata, Client discovery/reconnect, Admin diagnostics, docs and regression |
| QA-AGG-001 | QA infrastructure | OPEN | Tests | Aggregate runner exceeded the 300-second outer window; child tests passed individually after the timeout. | Per-test timing, child-process/pipe lifecycle cleanup, reliable exit-code propagation |
| FP-SEC-001 | P1 for public deployment | OPEN risk | 枢纽 / Admin | Local default admin_cookie_secure=false; production TLS/WSS and trusted-proxy acceptance not run. | Trusted TLS termination, Secure cookie, proxy trust validation, WSS acceptance |

## Counting
- FP-CLI-001 is carried forward; not counted again.
- FP-NET-002 was already registered in Run 16; Run 17 independently reproduced it and does not increment the counter again.
- QA-AGG-001 is test infrastructure, not a runtime gameplay bug.
- No source/config/art/API/protocol/Schema file changed in Run 17.
- Bug Counter new/fixed/closed this run: 0/0/0.
