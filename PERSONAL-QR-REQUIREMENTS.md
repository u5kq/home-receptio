# HOME RECEPTION — PERSONAL QR SYSTEM
## Formal requirements / v2.0

Status: Formally adopted; implementation preparation

### Confirmed operating policy
- QR type: one persistent QR per registered individual.
- Lifecycle: configurable expiration, suspend/resume, revoke, and reissue.
- Distribution: export as PNG image or PDF; administrator may share through any channel.
- Check-in: scan at the reception device; create a check-in record only after successful server-side validation.

### Required data model
- Internal visitor identifier
- Random, high-entropy token identifier (store a secure hash server-side where practical)
- Issued-at and expires-at timestamps
- Status: active / suspended / revoked / expired
- Created-by and last-modified audit metadata
- Check-in event records

Do not place names, addresses, or other personal information directly in the QR payload.

### Required security controls
1. Server-side token validation; never trust a browser-generated QR as proof of identity.
2. HTTPS for all application and API traffic.
3. Atomic validation and event creation to avoid duplicate/racing scans.
4. Rate limiting and audit logging for invalid scans and administrative changes.
5. Strong administrator authentication and role-based access.
6. Data retention and deletion policy for visitor records.
7. QR revocation must take effect server-side, not only in local browser storage.

### Front-end publication boundary
The current GitHub Pages site is a static, browser-local prototype. The PERSONAL QR page published with this release is a specification/UX preview only. It does not issue valid credentials, authenticate visitors, notify administrators, or synchronize records across devices.

### Backend prerequisites before production QR activation
- Managed database and API
- Secure admin authentication
- Token issuance, hashing, expiry, revocation, and validation endpoints
- QR image/PDF rendering
- Camera permission flow and scanner UI
- Server-side check-in event creation
- Deployment secrets and environment configuration
- End-to-end tests for expiry, suspension, revocation, invalid tokens, and concurrent scans

### Release acceptance criteria
- QR codes are unique per person and remain stable until reissued.
- Expired, suspended, and revoked codes are rejected by the server.
- PNG and PDF exports contain no sensitive personal information in the QR payload.
- Valid scans create one auditable check-in event.
- Invalid scans reveal no personal information.
- Administrator controls require secure authentication.


## Prototype implementation update
A browser-local demo has been added to the PERSONAL QR admin screen:
- Create one persistent demo QR per person with optional expiry date.
- Display the QR and export it as PNG.
- Print a PDF-style sheet through the browser print dialog.
- Suspend/resume and delete a demo QR record.
- Scan using the browser BarcodeDetector API where supported, or enter the demo token manually.
- A successful demo validation creates a normal reception record in the same browser's local storage.

This is intentionally a mock implementation. QR records and reception records are stored only in localStorage; the demo token is not a production credential. Camera scanning depends on browser support and a secure context (HTTPS/localhost). QR rendering uses a client-side library loaded from a CDN. No server authentication, cross-device sync, remote notifications, or production identity verification is provided.
