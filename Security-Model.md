# Security Model

> [中文](安全模型) | English

Aphrodite uses client-side encryption; the server cannot decrypt communication content.

## Message Encryption (MLS 1.0 / RFC 9420)

| Component | Algorithm |
|-----------|-----------|
| Key Agreement | DHKEM X25519 |
| Symmetric Encryption | AES-128-GCM |
| Hash | SHA-256 |
| Signature | Ed25519 |

```
Client A                                    Client B
  │                                           │
  ├─ Build plaintext envelope                 │
  ├─ MLS encrypt (group context)              │
  ├─ POST /messages (ciphertext only)         │
  │        → Server stores ciphertext →        │
  │              WebSocket push                │
  │                            MLS decrypt ──┤
  │                            Read plaintext ─┤
```

## File Encryption

Each file is encrypted independently; the key never leaves the client:

```
file_key  = random(32 bytes)
nonce     = random(12 bytes)
ciphertext = AES-256-GCM(file_key, nonce, plaintext)
```

File keys are delivered to recipients via MLS encrypted messages.

## Call Media Encryption

- Transport: DTLS-SRTP
- Application: LiveKit E2EE Frame Cryptor (frame-level encryption)
- Per-call `call_media_key`, distributed via MLS
- Server relays encrypted frames only

> Transport encryption is not end-to-end encryption. Call E2EE is verified by frame-level encryption acceptance.

## Key Storage

| Key Type | Storage |
|-----------|---------|
| Device identity private key | OS Keychain / Keystore |
| MLS cryptographic state | flutter_secure_storage |
| Tokens | Secure storage |
| File keys | Memory only |

## New Devices & Revocation

- New devices join via QR code / secure device approval, never by recovering private keys from the server
- Revoked devices are immediately denied API/WebSocket access and trigger MLS group removal
