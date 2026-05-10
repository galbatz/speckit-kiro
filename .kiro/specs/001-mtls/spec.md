# Feature Specification: mTLS (Mutual TLS) Authentication

**Feature Branch**: `001-mtls`
**Created**: 2026-04-16
**Status**: Draft
**Input**: User description: "add mtls to the app"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Secure Backend API Communication (Priority: P1)

As a system operator, I want all communication between the frontend app and the backend API to be secured with mutual TLS, so that both parties can verify each other's identity and prevent unauthorized access or man-in-the-middle attacks.

**Why this priority**: mTLS is the foundational security layer — without it, all other stories are blocked. This is the core of the feature.

**Independent Test**: Can be tested by configuring a test backend with mTLS enabled and verifying that only clients presenting a valid certificate can connect, while clients without certificates are rejected.

**Acceptance Scenarios**:

1. **Given** a client with a valid certificate, **When** it connects to the backend API, **Then** the connection is established successfully and the request is processed.
2. **Given** a client without a certificate, **When** it attempts to connect to the backend API, **Then** the connection is rejected with an appropriate error.
3. **Given** a client with an expired or revoked certificate, **When** it attempts to connect, **Then** the connection is rejected and an error is surfaced to the user.

---

### User Story 2 - Certificate Provisioning and Management (Priority: P2)

As a system operator, I want a clear process for provisioning, rotating, and revoking client certificates, so that I can manage the lifecycle of mTLS credentials without disrupting the app.

**Why this priority**: Without certificate management, the feature is not operationally viable long-term. Rotation and revocation are critical for security hygiene.

**Independent Test**: Can be tested by provisioning a new certificate, verifying it works, then revoking it and verifying the connection is rejected.

**Acceptance Scenarios**:

1. **Given** a new client certificate is provisioned, **When** it is loaded into the app, **Then** the app uses it for all subsequent API connections.
2. **Given** a certificate is nearing expiry, **When** a new certificate is provisioned, **Then** the app can rotate to the new certificate without downtime.
3. **Given** a certificate is revoked, **When** the app attempts to connect, **Then** the connection is rejected and the operator is notified.

---

### User Story 3 - Graceful Error Handling for Certificate Failures (Priority: P3)

As a user, I want the app to handle mTLS certificate errors gracefully, so that I receive a calm, informative message rather than a confusing technical error when something goes wrong with the connection.

**Why this priority**: Aligns with the Calm-First UX principle — certificate errors must not surface as alarming technical messages.

**Independent Test**: Can be tested by simulating certificate failures and verifying the UI displays a calm, non-technical error message consistent with the app's design language.

**Acceptance Scenarios**:

1. **Given** a certificate error occurs, **When** the app attempts an API call, **Then** the user sees a calm, non-technical message (e.g., "We're having trouble connecting. Please try again.").
2. **Given** a certificate error occurs, **When** the error is surfaced, **Then** no raw TLS error details or stack traces are shown to the user.
3. **Given** a certificate error is resolved, **When** the user retries, **Then** the connection succeeds and the app resumes normal operation.

---

### Edge Cases

- What happens when the certificate file is missing or corrupted at app startup?
- How does the system handle a certificate that is valid but issued by an untrusted CA?
- What happens if the server certificate changes (e.g., server-side rotation) while the app is running?
- How does the app behave in offline mode when mTLS cannot be established?
- What happens when the system clock is skewed, causing certificate validity checks to fail?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The BackendAdapter MUST establish all API connections using mutual TLS, presenting a client certificate and validating the server certificate.
- **FR-002**: The system MUST reject connections where the server certificate is not signed by a trusted Certificate Authority (CA).
- **FR-003**: The system MUST reject connections where the client certificate is missing, expired, or revoked.
- **FR-004**: The system MUST support loading client certificates and private keys from a configurable source (e.g., environment variables, secure storage).
- **FR-005**: The system MUST support certificate rotation without requiring an application restart.
- **FR-006**: WHEN a certificate error occurs, THE system MUST surface a calm, user-friendly error message and log the technical details for operator review.
- **FR-007**: The system MUST NOT expose raw certificate details, private keys, or TLS error messages in the user interface.
- **FR-008**: The mTLS configuration MUST be isolated within the adapter layer — no components or hooks outside the adapter MUST be aware of certificate handling.

### Key Entities

- **ClientCertificate**: Represents the client's X.509 certificate and private key used to authenticate to the backend. Attributes: certificate (PEM), privateKey (PEM), expiresAt, issuedBy.
- **TrustedCA**: The Certificate Authority whose certificates the client trusts for server validation. Attributes: caCertificate (PEM), name.
- **CertificateConfig**: Configuration object that specifies how and where to load certificates. Attributes: source (env/file/vault), certPath, keyPath, caPath.
- **mTLSConnectionStatus**: Represents the current state of the mTLS connection. Values: connected, rejected, error, rotating.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of API connections from the BackendAdapter use mTLS — no plaintext or one-way TLS connections are permitted.
- **SC-002**: Clients without a valid certificate are rejected 100% of the time — no unauthorized connections succeed.
- **SC-003**: Certificate rotation completes without dropping active connections or requiring a restart.
- **SC-004**: Certificate errors are surfaced to users within 2 seconds with a calm, non-technical message.
- **SC-005**: No private key material or raw TLS error details appear in the user interface or browser console.

## Assumptions

- The app is currently in Phase 1 (MVP) using `LocalStorageAdapter` — mTLS applies to the `BackendAdapter` which is used in Phase 2+. This spec prepares the adapter layer for mTLS ahead of the backend migration.
- The backend server is configured to require client certificates (mTLS enforced server-side).
- Certificate provisioning and CA management are handled by the operator/infrastructure team — this spec covers the client-side implementation only.
- The app runs in a browser environment; certificate and key material will be loaded via environment variables or a secure configuration mechanism (not the browser's certificate store).
- Mobile support is out of scope for this spec.
- Certificate Revocation List (CRL) or OCSP checking is a Phase 2 enhancement — initial implementation validates certificate expiry and CA trust only.
