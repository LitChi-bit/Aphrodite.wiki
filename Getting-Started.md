# Getting Started

> [中文](开发指南) | English

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Flutter | >= 3.44.0 | Mobile UI |
| Dart | >= 3.12.0 | Flutter language |
| Java | JDK 17+ | Android build |
| Android SDK | API 35+ | Android target |
| Go | >= 1.22 | Backend server |
| Rust | >= 1.91 | Native MLS engine |
| PostgreSQL | 16+ | Backend database |

## Quick Start

```bash
# Clone
git clone https://github.com/LitChi-bit/Aphrodite.git
cd Aphrodite

# Flutter frontend
flutter pub get
flutter analyze
flutter test
flutter run -d chrome    # Web debug
flutter run -d android   # Android device

# Go backend
cd backend
go build ./cmd/api/
go test ./...

# Rust native layer
cd native/aphrodite_openmls
cargo build
cargo test
```

## Project Structure

```
Aphrodite/
├── lib/                       # Flutter source
│   ├── main.dart              # Entry point
│   ├── app/                   # App config (routing, theme)
│   ├── auth/                  # Authentication
│   ├── chat/                  # Chat core
│   │   ├── models/            # Messages, conversations, attachments, calls
│   │   ├── data/              # API, Drift DB, repositories
│   │   ├── application/       # Sender, sync, call control
│   │   ├── e2ee/              # MLS FFI bindings, crypto interfaces
│   │   ├── providers/         # Riverpod state
│   │   └── widgets/           # UI components
│   ├── core/                  # Network, storage, exceptions
│   └── plugins/               # Plugin system (reserved)
├── backend/                   # Go backend
│   ├── cmd/api/               # API server entry
│   ├── cmd/migrate/           # DB migration CLI
│   ├── internal/
│   │   ├── auth/              # Auth service
│   │   ├── chat/              # Conversations & messages
│   │   ├── config/            # Environment config
│   │   ├── httpapi/           # HTTP transport
│   │   ├── keypackage/        # MLS KeyPackage
│   │   ├── mlsstate/          # MLS group state
│   │   └── migrations/        # Migration engine
│   └── migrations/            # SQL migration files
├── native/                    # Rust native layer
│   └── aphrodite_openmls/     # MLS 1.0 engine
└── test/                      # Dart tests
```

## Commit Convention

`feat:` | `fix:` | `refactor:` | `docs:` | `test:` | `chore:`
