# Implementation Plan: mTLS Authentication

**Branch**: `001-mtls` | **Date**: 2026-04-16 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `.kiro/specs/001-mtls/spec.md`

## Summary

Add mutual TLS (mTLS) support to the `BackendAdapter` so that all API connections authenticate both client and server via X.509 certificates. Due to browser security constraints, client certificate presentation is handled by the OS/browser certificate store (operator-managed), while the app layer handles connection status tracking, error detection, and calm user-facing error messages. The implementation is fully isolated within the adapter layer per the Adapter-Driven Architecture principle.

## Technical Context

**Language/Version**: TypeScript (React 18, react-scripts 5)
**Primary Dependencies**: Built-in `fetch` API (browser), Jest (via react-scripts) for testing
**Storage**: N/A — mTLS config is runtime configuration, not persisted
**Testing**: Jest (via react-scripts) — mock `fetch` to simulate TLS error scenarios
**Target Platform**: Browser (Chrome, Firefox, Safari — latest versions)
**Project Type**: Web application (React SPA)
**Performance Goals**: Certificate probe completes within 2 seconds (per SC-004)
**Constraints**: Browser security model prevents programmatic client cert injection — OS/browser certificate store is the only mechanism for browser-based mTLS
**Scale/Scope**: Applies to `BackendAdapter` only — `LocalStorageAdapter` is unaffected

## Constitution Check

| Principle | Status | Notes |
|-----------|--------|-------|
| I. Calm-First UX | ✅ Pass | Certificate errors surface as calm, non-technical messages. No raw TLS errors in UI. |
| II. Privacy by Default | ✅ Pass | Private key material never exposed in UI or logs visible to users. |
| III. Adapter-Driven Architecture | ✅ Pass | All mTLS logic isolated in `BackendAdapter`. No components or hooks are aware of cert handling. |
| IV. Optimistic UI with Graceful Rollback | ✅ Pass | Connection failures trigger calm error state with retry path. |
| V. Simplicity Over Premature Optimization | ✅ Pass | No CRL/OCSP, no cert rotation automation — operator manages certs. Minimal scope. |

## Project Structure

### Documentation (this feature)

```text
.kiro/specs/001-mtls/
├── plan.md          ← this file
├── spec.md
├── research.md
├── data-model.md
└── tasks.md         (created by /speckit.tasks)
```

### Source Code Changes

```text
src/
├── types/
│   ├── mtls.ts                  ← NEW: CertificateConfig, mTLSConnectionStatus, mTLSError
│   └── services.ts              ← UPDATE: extend BackendConfig with mtls?: CertificateConfig
├── services/
│   ├── adapters/
│   │   └── BackendAdapter.ts    ← UPDATE: add mTLS config, status tracking, error handling
│   └── CertificateConfigService.ts  ← NEW: probe connection, validate config, expose status
└── (no component changes — error messages flow through existing error handling)

tests/
└── services/
    ├── adapters/
    │   └── BackendAdapter.mtls.test.ts  ← NEW: unit tests for mTLS error handling
    └── CertificateConfigService.test.ts ← NEW: unit tests for probe and status
```

## Phase 0: Research ✅ Complete

See [research.md](./research.md) for full findings. Key decisions:

- **Browser constraint**: Client certs are OS/browser-managed. JavaScript cannot inject them into `fetch`.
- **Error detection**: All network-level `fetch` failures are treated as potentially cert-related. No reliable way to distinguish cert rejection from other network errors in browsers.
- **Rotation**: Operator re-installs cert in OS store; user refreshes or retries. App exposes `checkConnection()` to probe after rotation.
- **Node.js path**: `CertificateConfig` includes `certPem`/`keyPem`/`caPem` fields for future Node.js/SSR use, but these are unused in the browser build.

## Phase 1: Design

### New Types (`src/types/mtls.ts`)

```typescript
export interface CertificateConfig {
  mtlsEnabled: boolean;
  certPem?: string;    // Node.js only
  keyPem?: string;     // Node.js only
  caPem?: string;      // Node.js only
}

export type mTLSConnectionStatus =
  | 'unknown'
  | 'connected'
  | 'rejected'
  | 'error'
  | 'rotating';

export interface mTLSError {
  type: 'certificate_missing' | 'certificate_expired' | 'certificate_rejected' | 'connection_failed';
  userMessage: string;
  technicalDetail: string;
  timestamp: Date;
}
```

### Updated `BackendConfig` (`src/types/services.ts`)

```typescript
import type { CertificateConfig } from './mtls';

interface BackendConfig {
  baseUrl: string;
  authToken?: string;
  mtls?: CertificateConfig;
}
```

### `CertificateConfigService` (`src/services/CertificateConfigService.ts`)

Responsibilities:
- Validate `CertificateConfig` at construction (throw if cert present without key)
- Expose `probeConnection(baseUrl): Promise<mTLSConnectionStatus>` — makes a lightweight HEAD/GET request and maps the result to a status
- Expose `getStatus(): mTLSConnectionStatus` — current cached status
- Map fetch errors to `mTLSError` with calm `userMessage` values

### Updated `BackendAdapter` (`src/services/adapters/BackendAdapter.ts`)

Changes:
- Accept `mtls?: CertificateConfig` in constructor
- Instantiate `CertificateConfigService` if `mtls` is provided
- Wrap the private `fetch()` helper to catch network errors and map them through `CertificateConfigService` error mapping
- Expose `getConnectionStatus(): mTLSConnectionStatus`
- Expose `checkConnection(): Promise<mTLSConnectionStatus>` for operator-triggered probes

### Error Message Map

| Error Type | User Message |
|------------|-------------|
| certificate_missing | "We're having trouble connecting securely. Please check your connection settings." |
| certificate_expired | "Your secure connection has expired. Please contact your administrator." |
| certificate_rejected | "We're having trouble connecting. Please try again or contact support." |
| connection_failed | "We're having trouble reaching the server. Please check your connection and try again." |

All messages are calm, non-technical, and consistent with the app's supportive tone.

## Complexity Tracking

No constitution violations. No complexity justification required.
