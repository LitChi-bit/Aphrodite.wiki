# Roadmap

> [中文](开发路线) | English

## Sprint 0: Mobile Foundation ✅ Complete

- [x] Flutter scaffold, layered architecture
- [x] Riverpod, Dio, WebSocket client
- [x] Material 3 theme, Telegram-style UI
- [x] Drift local database, secure storage
- [x] Auth flow (login / device management UI)
- [x] Chat list / chat room / message bubble UI
- [x] Go backend REST API (auth, devices, KeyPackage, MLS state)
- [x] PostgreSQL database (7 migrations, 10 tables)
- [x] Rust/OpenMLS native engine (RFC 9420) — fully implemented, FFI-integrated
- [x] Dart FFI bindings (14 exported functions)

## Sprint 0.5: Platform Capabilities

- [ ] Android: FCM, notifications, foreground service
- [ ] iOS: CallKit, VoIP Push, background audio
- [ ] APK/AAB device builds

## Sprint 1: Real-time Communication

- [ ] Backend WebSocket server (message push, online presence)
- [ ] Client message sync & offline compensation
- [ ] Backend Redis cache layer

## Sprint 2: Text Messages + E2EE End-to-End

- [x] MLS device identity, KeyPackage generation ✅
- [x] Group bootstrap, encrypt/decrypt ✅ (native layer)
- [ ] Flutter message encrypt-send / receive-decrypt (Dart ↔ Rust FFI integration)
- [ ] Offline message sync

## Sprint 3: Voice Messages

- [ ] Recording permissions, waveform capture
- [ ] AES-GCM encrypted upload & playback

## Sprint 4: Audio/Video Calls

- [ ] LiveKit signaling integration
- [ ] Frame-level E2EE media encryption
- [ ] Android/iOS incoming call integration

## Sprint 5: Plugin System

- [ ] Manifest, permissions, JS runtime, UI descriptors

## Sprint 6: Stability & Release

- [ ] APK/AAB, IPA/TestFlight
- [ ] Load testing, security audit, staged rollout

## Future

- Windows/Linux desktop clients
- WeChat Mini Program
- Community content feed
