# Research: mTLS for Lifestyle Circle App

**Feature**: 001-mtls
**Date**: 2026-04-16

## Critical Finding: Browser mTLS Constraints

### Decision
mTLS client certificate handling in a browser-based React app cannot be done programmatically via JavaScript. The browser's `fetch` API and `XMLHttpRequest` do not expose APIs to load or inject client certificates at runtime. Client certificates for browser-based mTLS must be installed in the OS/browser certificate store by the operator.

### Rationale
- Browsers intentionally restrict access to private key material for security reasons
- The `fetch` API has no `clientCertificate` option
- Client certificate selection during TLS handshake is handled entirely by the browser/OS layer
- This is a fundamental browser security boundary, not a library limitation

### Implications for this feature
The mTLS implementation splits into two distinct layers:

1. **Browser layer (operator-managed)**: Client certificates are installed in the OS/browser certificate store. The browser automatically presents them during the TLS handshake when the server requests a client certificate. No JavaScript code is involved.

2. **BackendAdapter layer (app-managed)**: The adapter must:
   - Detect when a request fails due to a certificate error (network error, 401, 403 with cert-related headers)
   - Surface calm error messages to the user
   - Provide a `CertificateConfigService` that validates whether a certificate is present and valid (by making a probe request)
   - Support a `mTLSConnectionStatus` state that components can observe

3. **Node.js / server-side rendering context** (if ever applicable): Node.js `https` module and `node-fetch` do support programmatic certificate loading via `key`, `cert`, `ca` options. This is relevant if the app ever runs server-side (e.g., Next.js SSR, Electron). The `CertificateConfig` type should be designed to support this path.

### Alternatives Considered
- **Custom fetch wrapper with cert injection**: Not possible in browsers — no API exists
- **Service Worker interception**: Cannot modify TLS handshake parameters
- **WebCrypto API**: Handles cryptographic operations but not TLS handshake certificate presentation

## Certificate Error Detection in Browsers

### Decision
Certificate errors in browsers manifest as network-level failures (the `fetch` promise rejects with a `TypeError: Failed to fetch`). There is no browser API to distinguish a certificate rejection from a DNS failure or network outage. The adapter will treat all network-level failures as potentially certificate-related and surface a unified calm error message.

### Rationale
- Browser security model intentionally obscures the reason for TLS failures
- Attempting to distinguish error types via heuristics is fragile and unreliable
- A unified "connection problem" message is safer and aligns with Calm-First UX

## Certificate Rotation Strategy

### Decision
Certificate rotation is an operator concern (re-installing the certificate in the OS/browser store). The app supports rotation by:
1. Providing a `checkConnection()` method on the adapter that probes the backend
2. Exposing `mTLSConnectionStatus` as observable state
3. Allowing the user to manually retry after a certificate is rotated

### Rationale
- Browser apps cannot hot-swap certificates programmatically
- Rotation without restart is achievable by the user refreshing the page after the operator installs the new certificate
- This is consistent with how browser-based mTLS works in enterprise environments

## TypeScript Testing Strategy

### Decision
Use Jest (already available via react-scripts) for unit tests. Mock `fetch` to simulate certificate errors, successful connections, and rotation scenarios.

### Rationale
- Jest is already in the project via `react-scripts`
- No additional test dependencies needed
- `fetch` can be mocked at the module level to simulate all TLS error scenarios
