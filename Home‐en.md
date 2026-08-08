# Aphrodite Wiki

> [中文](Home) | English

Aphrodite is a mobile-first end-to-end encrypted instant messaging app, supporting text messages, voice messages, and real-time audio/video calls.

## Current Status

**Backend**: Go REST API with PostgreSQL — auth (Ed25519 JWT), device management, MLS key package distribution, group state, rate limiting — fully implemented and tested.
**Native**: Rust/OpenMLS engine (RFC 9420) — device identity, key packages, group creation, encrypt/decrypt, member add/remove — compiled, tested, integrated via FFI.
**Flutter**: Auth flow, chat UI (Telegram-style), Drift local DB, Riverpod state management, device management — UI complete. MLS Dart FFI bindings operational.

## Pages

- [Architecture](Architecture) · [架构设计](架构设计)
- [Security Model](Security-Model) · [安全模型](安全模型)
- [Getting Started](Getting-Started) · [开发指南](开发指南)
- [API Design](API-Design) · [API 设计](API-设计)
- [Roadmap](Roadmap) · [开发路线](开发路线)
- [Contributing](Contributing) · [贡献指南](贡献指南)
