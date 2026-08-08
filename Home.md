# Aphrodite 项目 Wiki

> [English](Home‐en) | 中文

Aphrodite 是一个移动端优先的端到端加密即时通讯应用，支持文字消息、语音消息及实时语音/视频通话。

## 当前状态

**后端**：Go REST API + PostgreSQL — 认证（Ed25519 JWT）、设备管理、MLS KeyPackage 分发、群组状态、限流 — 已完整实现并通过测试。
**原生层**：Rust/OpenMLS 引擎（RFC 9420）— 设备身份、KeyPackage、群组创建、加解密、成员增删 — 已编译、已测试、通过 FFI 集成。
**Flutter**：认证流程、聊天 UI（Telegram 风格）、Drift 本地数据库、Riverpod 状态管理、设备管理 — UI 完整。MLS Dart FFI 绑定已就绪。

## 页面导航

- [架构设计](架构设计) · [Architecture](Architecture)
- [安全模型](安全模型) · [Security Model](Security-Model)
- [开发指南](开发指南) · [Getting Started](Getting-Started)
- [API 设计](API-设计) · [API Design](API-Design)
- [开发路线](开发路线) · [Roadmap](Roadmap)
- [贡献指南](贡献指南) · [Contributing](Contributing)
