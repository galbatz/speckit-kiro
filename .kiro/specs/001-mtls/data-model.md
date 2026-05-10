# Data Model: mTLS Authentication

**Feature**: 001-mtls
**Date**: 2026-04-16

## Entities

### CertificateConfig
Configuration for mTLS. Passed to `BackendAdapter` at construction time.

```typescript
interface CertificateConfig {
  // For Node.js environments: paths or PEM strings
  certPem?: string;       // Client certificate (PEM)
  keyPem?: string;        // Client private key (PEM)
  caPem?: string;         // Trusted CA certificate (PEM)

  // For browser environments: no cert material needed (OS/browser store handles it)
  // The presence of this config signals that mTLS is expected
  mtlsEnabled: boolean;
}
```

### mTLSConnectionStatus
Observable state representing the current mTLS connection health.

```typescript
type mTLSConnectionStatus =
  | 'unknown'      // Not yet probed
  | 'connected'    // Last probe succeeded
  | 'rejected'     // Certificate rejected by server (401/403 or network error)
  | 'error'        // General connection error (non-cert)
  | 'rotating';    // Rotation in progress (user-initiated retry)
```

### mTLSError
Structured error type for certificate/connection failures.

```typescript
interface mTLSError {
  type: 'certificate_missing' | 'certificate_expired' | 'certificate_rejected' | 'connection_failed';
  userMessage: string;   // Calm, non-technical message for UI
  technicalDetail: string; // For operator logs only — never shown in UI
  timestamp: Date;
}
```

### BackendConfig (updated)
Extended to include optional mTLS configuration.

```typescript
interface BackendConfig {
  baseUrl: string;
  authToken?: string;
  mtls?: CertificateConfig;  // Optional — if absent, standard HTTPS is used
}
```

## State Transitions

```
unknown → connected    (probe succeeds)
unknown → rejected     (probe fails with cert error)
unknown → error        (probe fails with non-cert error)
connected → rejected   (subsequent request fails with cert error)
connected → error      (subsequent request fails with non-cert error)
rejected → rotating    (user initiates retry)
error → rotating       (user initiates retry)
rotating → connected   (retry succeeds)
rotating → rejected    (retry fails with cert error)
rotating → error       (retry fails with non-cert error)
```

## Validation Rules

- `mtlsEnabled: true` with no cert material → valid in browser (OS handles certs), invalid in Node.js
- `certPem` present without `keyPem` → invalid configuration, throw at construction time
- `keyPem` present without `certPem` → invalid configuration, throw at construction time
- `userMessage` in `mTLSError` MUST NOT contain PEM data, key material, or raw TLS error strings
