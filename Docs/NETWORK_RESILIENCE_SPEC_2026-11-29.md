# v12 Network Resilience & Node Discovery — Implementation Specification
Date: 2026-11-29 · Design only · Not an installable patch

## Objective
Close the reproduced v11 findings FP-NET-002 (occupied fixed port terminates the Hub) and FP-CLI-001 (Unity client ignores the advertised WebSocket path). Implementation must be coordinated across Client, Hub Server (枢纽), Web Admin, API Schema, version metadata, tests and deployment documentation.

## Hub bind contract
- Add backward-compatible configuration for preferred port, fallback enablement and bounded fallback attempts/range.
- Do not perform a port-availability pre-check followed by bind. Attempt bind atomically and retry only on address-in-use errors to avoid check-then-bind races.
- Support port 0 for OS-selected ephemeral ports.
- After bind, treat server.server_address[1] as the single authoritative ACTUAL_PORT.
- Publish ACTUAL_PORT consistently in startup logs, /health, /api/meta and Admin diagnostics.
- If the fallback range is exhausted, exit with a structured error and no partially initialized background threads.

## API and discovery metadata
- Introduce API Schema v2 with a compatibility window for v1 clients.
- Candidate v2 fields: actual_port, stable node_id, preferred_port, port_fallback_used, discovery_enabled, discovery_protocol_version.
- Keep Realtime Protocol v1 if WebSocket message semantics remain unchanged.
- Never trust arbitrary Host or X-Forwarded-* headers to construct an external endpoint; external URLs require explicit trusted configuration.

## LAN discovery
- UDP broadcast or mDNS may announce project ID, node ID, actual port, protocol version and a short TTL only.
- Discovery packets contain no credentials, session tokens or passwords.
- Treat broadcasts as untrusted candidates. Client must fetch /api/meta and validate project, Schema compatibility, Realtime Protocol and node identity before use.
- On discovery timeout, keep the manually configured ServerConfig endpoint; support rescanning and network-switch recovery.
- Document Windows Firewall and Android local-network/multicast permission behavior. Public deployment must not depend on LAN broadcast.

## Unity client
- Fetch /api/meta and complete API/Realtime compatibility checks before applying websocket_path.
- Accept only a safe origin-relative path. Reject absolute URLs, host/protocol replacement, query/fragment, CR/LF, backslashes, traversal and control characters.
- Inject the validated path into RealtimeClient.WebSocketPath.
- Preserve /health and configured-path fallback for legacy nodes without /api/meta.
- Revalidate node metadata after reconnect or port changes; do not send tokens to an unverified host.

## Web Admin and operations
- Display preferred port, actual port, fallback state, node ID, discovery state and active WebSocket path.
- Keep diagnostics authenticated and CSRF-protected.
- Update Windows setup, firewall, Android LAN, reconnect and troubleshooting documentation.

## Acceptance matrix
1. Preferred port available: bind and publish the same actual port everywhere.
2. Preferred port occupied: select the next configured port and remain healthy.
3. Fallback range exhausted: explicit failure, no stale threads or false metadata.
4. Port 0: publish the OS-selected port.
5. Custom /ws-alt: Unity client uses metadata path and completes handshake.
6. Invalid metadata paths: rejected before credentials are sent.
7. Legacy v1 node without /api/meta: configured fallback still works.
8. Valid, spoofed and expired discovery packets: candidates are verified; spoofed packets never create authenticated sessions.
9. Admin diagnostics stay authenticated through fallback/restart.
10. Windows and Android LAN tests cover firewall/permissions, Wi-Fi changes and rediscovery.

## Release gate
Target v12.0.0.0 (A=12, B/C/D=0). Synchronize Client, Hub, Admin, API Schema v2, VERSION, Unity bundleVersion, Bug Register/Counter, Integration Manifest and SHA256SUMS. Restore and reconcile the 2026-11-20 formal source, the v11.0.0.1 candidate, and the complete v12 source/art overlay before implementing. Unity Editor, Play Mode, CI, Android/Windows and production TLS/WSS acceptance must be reported separately.
