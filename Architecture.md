# Architecture

> [中文](架构设计) | English

## Overview

```
Flutter Client (mobile-first)
├── Presentation     UI layer (screens, widgets, animations)
├── Application      Business logic (sender, sync, call control)
├── Domain           Models (message, conversation, call contracts)
├── Infrastructure   HTTP, WebSocket, SQLite, MLS FFI
└── Platform         Adapters (Android/iOS)

Native Layer (Rust)
└── aphrodite_openmls  MLS 1.0 engine (RFC 9420)
    ├── Device Identity    Ed25519 signing keys
    ├── Group Management   Create, add/remove members, Proposal/Commit
    ├── Message Encryption AES-128-GCM
    └── Persistence        SQLite (embedded)

Backend (Go 1.22)
├── API Gateway      Auth (Ed25519 JWT), routing, rate limiting
├── Chat             Conversation & message persistence (PostgreSQL)
├── KeyPackage       Key package distribution
├── MLS State        Group state & Proposal management
├── Database         PostgreSQL (7 migrations, 10 tables)
└── [Planned]        WebSocket, Redis, NATS, LiveKit
```

## Core Principles

- Client owns plaintext, keys, and encryption
- Server stores only ciphertext and routing metadata
- Layers communicate via interfaces; UI never calls Dio, database, MLS, or LiveKit directly

## Client Tech Stack

| Layer | Choice | Status |
|---|---|---|
| UI | Flutter 3.44 / Dart 3.12 | ✅ |
| State | Riverpod | ✅ |
| HTTP | Dio | ✅ |
| Realtime | WebSocket | ✅ (client) |
| Local DB | Drift / SQLite | ✅ |
| Secure Store | flutter_secure_storage | ✅ |
| E2EE | OpenMLS (RFC 9420) / Rust FFI | ✅ Complete |
| Audio | record / just_audio | Reserved |
| Calls | livekit_client + flutter_webrtc | Reserved |

## Backend Tech Stack

| Component | Choice | Status |
|---|---|---|
| Server | Go 1.22 + net/http | ✅ |
| Database | PostgreSQL 16 + pgx | ✅ |
| Password Hash | bcrypt (golang.org/x/crypto) | ✅ |
| Cache | Redis 7+ | Planned |
| Message Bus | NATS JetStream | Planned |
| Object Store | S3 / MinIO | Planned |
| Media | LiveKit Server | Planned |

## UI Design

- Main layout: Telegram-style, no bottom tabs — pure chat list + drawer navigation
- Material 3 + seed color #5967D8
- Future: bottom community content feed (reserved)
