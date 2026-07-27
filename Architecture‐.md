# Architecture

> [中文](架构设计) | English

## Overview

```
Flutter Client (mobile-first)
├── Presentation     UI layer (screens, widgets, animations)
├── Application      Business logic (sender, sync, call control)
├── Domain           Models (message, conversation, call contracts)
├── Infrastructure   HTTP, WebSocket, SQLite, MLS engine
└── Platform         Adapters (Android/iOS)

Backend (Go)
├── API Gateway      Auth, routing, rate limiting
├── Conversation     Chat room management
├── Message          Ciphertext relay
├── Key Directory    MLS key directory
├── Realtime         Push (WebSocket + NATS)
├── Media Signaling  Call signaling (LiveKit)
└── Storage          PostgreSQL + Redis + MinIO/LiveKit
```

## Core Principles

- Client owns plaintext, keys, and encryption
- Server stores only ciphertext and routing metadata
- Layers communicate via interfaces; UI never calls Dio, database, MLS, or LiveKit directly

## Client Tech Stack

| Layer | Choice |
|---|---|
| UI | Flutter 3.x / Dart 3.x |
| State | Riverpod |
| HTTP | Dio |
| Realtime | WebSocket |
| Local DB | Drift / SQLite |
| Secure Store | flutter_secure_storage |
| E2EE | OpenMLS (RFC 9420) |
| Audio | record / just_audio |
| Calls | livekit_client + flutter_webrtc |

## Backend Tech Stack

| Component | Choice |
|---|---|
| Server | Go 1.24+ |
| Database | PostgreSQL 16+ |
| Cache | Redis 7+ |
| Message Bus | NATS JetStream |
| Object Store | S3 / MinIO |
| Media | LiveKit Server |

## UI Design

- Main layout: Telegram-style, no bottom tabs — pure chat list + drawer navigation
- Material 3 + seed color #5967D8
- Future: bottom community content feed (reserved)
