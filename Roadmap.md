# Roadmap

> [中文](开发路线) | English

## Sprint 0: Mobile Foundation (80%)

- [x] Flutter scaffold, layered architecture
- [x] Riverpod, Dio, WebSocket, Telegram-style UI
- [ ] CI, device builds

## Sprint 0.5: Platform Capabilities

- [ ] Android: FCM, notifications, foreground service
- [ ] iOS: CallKit, VoIP Push, background audio

## Sprint 1: Auth & Sessions

- [ ] Login/refresh/logout, device management
- [ ] Direct chats, conversation list
- [ ] Local DB, basic WebSocket

## Sprint 2: Text Messages + E2EE

- [ ] MLS identity, KeyPackage, group bootstrap
- [ ] Encrypt/send/receive/decrypt, offline sync

## Sprint 3: Voice Messages

- [ ] Recording permissions, waveform, AES-GCM upload
- [ ] Playback, caching, progress

## Sprint 4: Audio/Video Calls

- [ ] LiveKit signaling, frame-level E2EE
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
