# Security

HookLarder verifies HMAC signatures on raw bytes before storing events. Source configuration defines rotation, redaction, retention and permitted delivery destinations.

| Control | Implementation |
| --- | --- |
| Authentication | API bearer tokens with constant-time hash comparison; OIDC with viewer and operator roles |
| CSRF | Same-origin mutation checks and session-bound tokens |
| Browser security | Per-response nonce CSP, no-store private responses and secure encrypted session cookies |
| Input | Typed MongoDB filters, validated identifiers, bounded raw-body size and uncompressed intake |
| Availability | Peer and aggregate intake rate limits, bounded concurrency, retry hints, API and web proxy rate limits |
| Replay | Stable event IDs, idempotency keys and version-checked baseline updates |
| Data at rest | AES-256-GCM payload encryption and source-defined retention |
| Destination protection | Private addresses blocked by default; checked DNS and bounded HTTP deadlines |

Webhook bodies are preserved as inert bytes. The console displays redacted JSON as text. Installations receiving file content need downstream malware scanning and validation. An ingress proxy and source retention help bound distributed attacks and storage growth.

Read the [security policy](https://github.com/ahmershahdev/hooklarder/blob/main/SECURITY.md) for private vulnerability reporting, and [configuration reference](https://github.com/ahmershahdev/hooklarder#readme) for deployment controls.

## Release integrity

Both catalogs provide Sigstore-signed release assets; Helm charts also provide OpenPGP provenance. See the [catalog verification guide](https://github.com/ahmershahdev/hooklarder/blob/main/docs/artifact-hub.md).
