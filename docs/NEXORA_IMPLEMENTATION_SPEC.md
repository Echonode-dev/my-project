# NEXORA — Product, Security & Android Implementation Specification

**Status:** Architecture baseline / implementation plan  
**Platform:** Android first  
**Working name:** NEXORA  
**Product:** Private messaging without mandatory phone-number or email registration

> This document specifies intended architecture and acceptance criteria. It is not evidence that the cryptographic protocol has been implemented or audited. Do not advertise NEXORA as quantum-safe, anonymous, or independently secure until the complete protocol and implementation have been reviewed.

## 1. Product goals

NEXORA is a privacy-first communication application with:
- Local cryptographic account creation; no mandatory phone number or email.
- One-to-one and group messaging with end-to-end encryption (E2EE).
- Hybrid relay and peer-to-peer (P2P) networking.
- Offline message delivery through recipient-specific relay queues.
- Optional audio/video calls.
- User-controlled account recovery using both a recovery phrase and an encrypted recovery file.
- QR-based device linking with explicit approval.
- Minimal metadata collection and no public searchable user directory.

Non-goals for the first release: public feeds, stories, advertising, payments, bots, large public channels, and large-scale conferencing.

## 2. Product UX and navigation

Use a restrained, modern, dark-first visual system: charcoal surfaces, a subtle green/blue accent, readable typography, restrained motion, accessible contrast, and no decorative hacker/terminal styling.

Primary navigation:
1. **Chats** — conversation list, search, unread state, pinned and archived chats, new-chat action.
2. **Contacts** — QR invitation scanner, one-time invitation links, contact verification and blocking.
3. **Calls** — call history and one-to-one audio/video calling.
4. **Privacy** — encryption/session status, safety-code verification, linked devices, recovery, network privacy and storage controls.
5. **Settings** — appearance, notifications, downloads, language, storage and app information.

Required screens:
- Welcome and privacy explanation.
- Create local identity and display name.
- Recovery phrase display and verification.
- Encrypted backup export.
- Optional application PIN and biometric unlock.
- Chats and conversation detail.
- Contact invitation, QR scanner and verification.
- Group creation, member approval and administration.
- Incoming/outgoing call and in-call controls.
- Privacy center and authorized-device management.
- Restore account and link-device flows.

Conversation UI should show a clear E2EE status, verification status, delivery state and controls for disappearing messages. Do not show a “quantum secure” badge unless the selected end-to-end protocol profile has been implemented and independently validated.

## 3. Identity model

Keep account, device, contact-connection and conversation identities separate.

### 3.1 Account authority
- Generate account recovery authority from high-entropy cryptographic randomness on-device.
- Derive or provision an account signing authority using a reviewed key hierarchy.
- Keep account identifiers random and non-searchable; do not use them as public routing names.
- Never transmit recovery material or account private keys to relays.
- Do not reuse account recovery keys for message encryption.

### 3.2 Device identity
Each device independently generates:
- A device signing key pair.
- Device encryption/key-agreement material required by the selected protocol.
- A random device identifier.
- A device authorization certificate signed by account authority after approval.

Device private keys are non-exportable where practical and protected using Android Keystore. Do not copy a device's private keys when linking another device.

### 3.3 Contact identity
Contacts are added using a QR invitation or one-time invitation link exchanged out-of-band. Invitations must be high entropy, short-lived, revocable and single-use by default. Do not provide a global searchable directory. Contact identity changes must trigger a visible verification warning.

## 4. Account recovery

Support both recovery methods:

### 4.1 Recovery phrase
- Generate a high-entropy secret using a CSPRNG.
- Encode using a documented, standardized mnemonic format; do not invent a word list or encoding.
- Display only during explicit setup/recovery.
- Require verification of selected words before setup completes.
- Warn that possession of the phrase can confer account recovery authority.
- Never log, analyze, upload or place the phrase on the clipboard automatically.

### 4.2 Encrypted recovery file
Use a versioned `.nexora-backup` archive containing only the minimum account recovery material, encrypted contact/conversation metadata, authorized-device records and protocol-approved recovery state. No plaintext messages, plaintext private keys or unencrypted file keys.

- Encrypt with authenticated encryption and authenticated metadata.
- Use a reviewed password-based KDF or a dedicated backup secret with documented parameters.
- Include format version, cryptographic profile identifier, KDF parameters, salt, nonce and integrity/authentication data.
- Apply strict size, nesting, parsing and version limits.
- Validate the complete archive before committing restored state.
- Fail closed on malformed, tampered or unsupported archives.
- Never silently restore revoked devices.

The recovery phrase and backup-file password/secret must have clearly documented semantics. Avoid an undocumented single-secret design that creates ambiguity about whether the phrase alone can decrypt a backup. If the phrase is the backup secret, use a reviewed KDF and clearly explain that anyone with the phrase can restore the account.

### 4.3 Recovery procedure
1. User chooses recovery phrase or encrypted backup.
2. Validate format, integrity and recovery authority.
3. Generate fresh device keys on the new installation.
4. Restore account authority and permitted metadata.
5. Reconcile device authorization and revocation state.
6. Re-establish messaging sessions and delivery queues as required by the protocol.
7. Notify existing authorized devices when possible.
8. Require explicit user confirmation for any action that revokes or replaces other devices.

Recovery must not imply that old ratchet state or old device secrets can always be reconstructed. Sessions may need to be re-established, and old devices may need to be revoked.

## 5. QR-based multi-device linking

The QR code must not contain permanent account private keys or long-lived bearer credentials.

1. New device creates fresh device keys and a short-lived pairing challenge.
2. New device displays a QR code containing only public pairing data and a high-entropy, one-time secret bound to the challenge.
3. Existing trusted device scans the QR code.
4. Devices establish an authenticated encrypted pairing channel and verify the pairing transcript.
5. Existing device displays new device details and asks the user to approve.
6. Account authority signs a device authorization certificate.
7. New device receives only explicitly approved encrypted account data.
8. New device independently establishes its own messaging sessions and relay credentials.

Synchronize only data needed by the user and permitted by protocol design. Device private keys, app PINs and biometric credentials are never transferred. Conversation history transfer is optional and must be end-to-end encrypted.

### Device management
Show device name, device identifier, creation/last-active information where available, trust state and current-device marker. Allow explicit revocation. Revocation must invalidate authorization and rotate/revoke affected queue credentials and sessions. Relays must reject revoked credentials; a stale device must not be able to re-authorize itself.

## 6. Cryptographic architecture

Use maintained, audited implementations of published protocols. Do not implement primitives, key combiners, handshakes, ratchets, group encryption or custom cryptographic serialization from scratch.

### 6.1 Primitive candidates
- Classical key agreement: X25519.
- Post-quantum KEM: ML-KEM-768 (NIST FIPS 203).
- Post-quantum signatures: ML-DSA-65 (NIST FIPS 204), where the selected protocol profile requires/supports it.
- KDF: HKDF-SHA-256.
- Hash: SHA-256.
- Message AEAD: ChaCha20-Poly1305 or the AEAD mandated by the selected protocol.
- Randomness: Android/platform CSPRNG.
- File encryption: chunked authenticated encryption with unique nonces and authenticated chunk metadata.

Pin maintained library versions, track NIST errata and protocol updates, and document supported cryptographic profiles.

### 6.2 One-to-one protocol requirements
Select a published, reviewed asynchronous hybrid handshake and ratcheting protocol that provides:
- Hybrid classical + post-quantum key establishment.
- Authenticated transcript binding and identity authentication.
- Forward secrecy.
- Post-compromise recovery.
- Per-message key evolution.
- Replay and duplicate protection.
- Session versioning and safe downgrade handling.
- Key rotation and device-change handling.

X25519 + ML-KEM-768 are candidate components, not a complete protocol. Do not concatenate secrets or invent a combiner. Use the combiner and authentication rules specified by the chosen reviewed protocol. A PQ KEM at initial setup alone does not make all future messages post-quantum protected; ratchet updates must be covered by the selected design.

### 6.3 Groups
Use an established MLS implementation (RFC 9420) for group key management rather than a custom group-key protocol. Verify the selected MLS ciphersuite and implementation's actual PQ/hybrid support. MLS adoption alone does not prove post-quantum security. Group membership changes must be authenticated and advance group state/epoch so removed members cannot decrypt future messages.

### 6.4 Verification
Provide safety-code/fingerprint verification bound to the authenticated identity transcript. Clearly distinguish “encrypted” from “verified.” Identity-key changes require user-visible warnings and re-verification.

### 6.5 File transfer
Encrypt files on-device before upload. Use streaming/chunked authenticated encryption, random file keys, unique nonces, authenticated metadata and recipient-specific key delivery inside the E2EE conversation. Storage receives ciphertext only. Support expiry and deletion, while explaining that recipients may retain downloaded copies.

## 7. Hybrid networking

Use three transport paths with privacy-aware selection:

1. **Relay messaging (default):** asynchronous delivery via recipient-specific queues. Relay stores ciphertext temporarily and deletes after acknowledged delivery or expiry.
2. **Direct P2P (optional):** use when reachable and appropriate. Warn that direct connectivity can reveal peer IP addresses. Offer relay-only privacy mode.
3. **WebRTC + TURN (calls):** direct media where possible, TURN fallback where required. Encrypt media end-to-end and minimize signaling/relay metadata.

Do not claim that P2P is always more private. Relay servers can observe IP addresses, timing, packet sizes and traffic volume. Minimize and document metadata retention.

### Message delivery lifecycle
Encrypt locally → submit packet → relay validates scoped queue credential/limits → recipient fetches → recipient authenticates/decrypts → recipient acknowledges → relay deletes packet.

Use unique message IDs, authenticated acknowledgements, idempotent delivery, duplicate detection, bounded queues, message expiry and exponential retry. Distinguish “sent to relay,” “delivered” and “read”; never infer recipient delivery from server acceptance.

## 8. Backend services

Keep services independently deployable but start with the smallest practical deployment:
- Message relay and queue service.
- Pairing/rendezvous service.
- Call signaling and TURN infrastructure.
- Ciphertext file relay/object storage.

Backend must not store readable message content, plaintext contact lists, recovery phrases, private identity keys or unencrypted file keys. Use scoped, expiring credentials, rate limits, bounded packet sizes, strict input validation and minimal operational logs. Database records should be operational metadata only.

Suggested implementation: Go or Rust for relay services; PostgreSQL or SQLite for operational metadata; object storage for ciphertext; Docker for deployment. Avoid premature microservices.

## 9. Android implementation

### Technology baseline
- Kotlin.
- Jetpack Compose and Navigation.
- ViewModel and Kotlin coroutines/Flow.
- SQLCipher-backed SQLite for encrypted local persistence.
- Android Keystore for key protection.
- WorkManager for deferrable background work.
- OkHttp/WebSocket for relay transport.
- WebRTC for calls.
- Manual dependency injection initially; add a DI framework only if justified.
- JUnit and Android instrumented tests.

Keep cryptographic operations, database work and networking off the main thread. Avoid unnecessary dependencies and long-running background services. Respect Android background execution limits and battery restrictions.

### Suggested modules
- `app`: startup, lifecycle and navigation.
- `core-ui`: design system and shared components.
- `core-model`: domain models and result types.
- `identity`: account and device identity.
- `recovery`: phrase and encrypted backup.
- `pairing`: QR pairing and approval.
- `contacts`: invitations and verification.
- `messaging`: conversations and delivery state.
- `crypto`: adapter to selected audited protocol library.
- `groups`: MLS adapter and group state.
- `network`: connection selection and monitoring.
- `relay`: queue client and acknowledgements.
- `p2p`: direct connectivity.
- `calls`: WebRTC.
- `storage`: encrypted database and migrations.
- `privacy`: device revocation, app lock and security events.

Suggested package root: `com.nexora`.

### Core interfaces
Define interfaces for IdentityManager, RecoveryManager, DevicePairingManager, MessagingEngine, CryptoProvider, GroupCryptoProvider, ConnectionManager and BackupRepository. The crypto interfaces must delegate to vetted libraries; they are not permission to implement cryptography internally.

## 10. Local data model

Suggested tables:
- `account_metadata`
- `device_authorizations`
- `contacts`
- `contact_connections`
- `conversations`
- `messages` (encrypted-at-rest payload or carefully scoped plaintext cache protected by database encryption)
- `sessions` (encrypted protocol state)
- `groups` (encrypted MLS state)
- `attachments` (ciphertext metadata and encrypted file-key envelope)
- `security_events` (minimal, privacy-preserving records)

Use schema migrations, database integrity checks and strict transaction boundaries. Do not store private key material in plaintext preferences or ordinary database columns. Exclude sensitive files from Android cloud backup unless an explicit, reviewed encrypted-backup design is implemented. Protect notifications, screenshots, clipboard, temporary files and app-switcher previews.

## 11. Performance and reliability

- Render from local storage first; do not block app launch on network availability.
- Use bounded in-memory caches and queues.
- Stream large files; do not load full attachments into memory.
- Use exponential backoff and network-change recovery.
- Avoid constant polling and unnecessary background services.
- Keep UI responsive during encryption and database operations.
- Measure cold start, idle battery, memory, message latency and attachment throughput on low-end devices.
- Set numeric performance budgets only after measuring representative hardware; do not claim a 512 MB process budget without profiling and validating it.

## 12. Threat model and limitations

Protect against relay/content disclosure, passive network interception, message tampering/replay, unauthorized device linking, stolen-device access (within Android platform limits), malicious invitations and group-member removal.

Explicit limitations:
- A compromised endpoint can expose messages while displayed or typed.
- Recipients can copy, photograph or forward content.
- Direct P2P can expose IP addresses.
- Relays can observe traffic metadata.
- Push notification providers may observe delivery metadata.
- Recovery authority compromise can compromise the account.
- No app can guarantee absolute anonymity or security.

Document trust boundaries, metadata collected, retention periods and incident response. Obtain an independent cryptographic protocol and implementation audit before production claims.

## 13. Testing and release gates

### Identity and recovery
- Create account without phone/email.
- Recovery phrase verification and restore.
- Export/import encrypted backup.
- Tampered, truncated, oversized and unsupported backup rejection.
- Recovery on a clean installation.
- Device revocation survives restart and reconnect.

### Pairing
- QR expiration and single-use enforcement.
- Pairing transcript authentication.
- User approval required.
- QR replay and interception tests.
- Device private keys never leave their device.
- Revoked device cannot rejoin without fresh authorization.

### Messaging and crypto
- Published known-answer test vectors.
- Cross-device interoperability.
- Hybrid handshake authentication and downgrade tests.
- Tampering, replay and duplicate tests.
- Forward secrecy and post-compromise recovery tests.
- Ratchet state rollback/recovery tests.
- Identity-key change warnings.
- Fuzzing of parsers and protocol inputs.

### Network and Android
- Relay outage and reconnect.
- Offline queue delivery and expiry.
- Wi-Fi/mobile-data switching.
- P2P failure and relay fallback.
- TURN call fallback.
- Background restrictions and process death.
- Encrypted database migration and corruption handling.
- Notification/privacy leakage tests.
- Low-memory and battery profiling.

Release only after the selected protocol profile is implemented, interoperability and security tests pass, and independent review findings are resolved.

## 14. Delivery roadmap

1. **Foundation:** Android app shell, design system, local identity and encrypted storage.
2. **Recovery:** recovery phrase, encrypted backup format, restore tests.
3. **Pairing:** QR device linking, authorization and revocation.
4. **Secure messaging:** select and integrate reviewed hybrid E2EE protocol; one-to-one messaging.
5. **Relay:** asynchronous queues, acknowledgements, retries and expiry.
6. **P2P:** direct transport, privacy controls and relay fallback.
7. **Groups/files:** MLS integration and encrypted attachment transfer.
8. **Calls:** WebRTC signaling, TURN and call privacy.
9. **Hardening:** threat-model validation, independent audit, performance testing and release builds.

## 15. Definition of done for the first usable release

The first usable release is limited to:
- Local account creation without phone or email.
- Recovery phrase and encrypted recovery file.
- QR-based device linking and device revocation.
- Verified one-to-one E2EE messaging using a reviewed protocol.
- Relay-based offline delivery.
- Encrypted local storage.
- Contact invitation and identity verification.
- Reliable reconnect, retry and duplicate handling.

P2P, groups and calls can follow after the core identity, recovery and messaging system is stable.

## 16. Standards and references

- NIST FIPS 203 — ML-KEM: https://csrc.nist.gov/pubs/fips/203/final
- NIST FIPS 204 — ML-DSA: https://csrc.nist.gov/pubs/fips/204/final
- IETF RFC 9420 — Messaging Layer Security: https://www.rfc-editor.org/rfc/rfc9420
- IETF RFC 9750 — MLS Architecture: https://www.rfc-editor.org/rfc/rfc9750
- Signal Double Ratchet specification: https://signal.org/docs/specifications/doubleratchet/
- Signal PQXDH specification: https://signal.org/docs/specifications/pqxdh/

Track standards errata and protocol/library updates before each release.
