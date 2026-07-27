# Security Model

> [中文](安全模型) | English

Aphrodite uses client-side encryption. The server cannot decrypt communications.

## Message Encryption (MLS 1.0 / RFC 9420)

| Component | Algorithm |
|------|------|
| Key Exchange | DHKEM X25519 |
| AEAD | AES-128-GCM |
| Hash | SHA-256 |
| Signature | Ed25519 |

## File Encryption

Each file is encrypted independently; keys never leave the client:

```
file_key  = random(32 bytes)
nonce     = random(12 bytes)
ciphertext = AES-256-GCM(file_key, nonce, plaintext)
```

File keys are delivered via MLS-encrypted message envelopes.

## Call Media Encryption

- Transport: DTLS-SRTP
- Application: LiveKit E2EE Frame Cryptor
- Per-call `call_media_key`, distributed via MLS
- Server forwards encrypted frames only

> Transport encryption ≠ end-to-end encryption. Call E2EE requires verified frame-level encryption.

## Key Storage

| Key | Storage |
|------|------|
| Device identity key | OS Keychain / Keystore |
| MLS DB password | flutter_secure_storage |
| Tokens | Secure storage |
| File keys | Memory only |

## Device Management

- New devices join via QR code or trusted device approval — no server-side key recovery
- Revoked devices are immediately blocked from API/WebSocket; MLS groups remove them
