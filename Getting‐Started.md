# Getting Started

> [中文](开发指南) | English

## Prerequisites

| Tool | Version |
|------|------|
| Flutter | >= 3.22.0 |
| Dart | >= 3.4.0 |
| Java | JDK 17+ |
| Android SDK | API 35+ |

## Quick Start

```bash
git clone https://github.com/LitChi-bit/Aphrodite.git
cd Aphrodite
flutter pub get
flutter analyze
flutter run -d chrome
flutter run -d android
flutter test
```

## Project Structure

```
lib/
├── main.dart
├── app/                  # App config (routing, theme)
├── auth/                 # Authentication
├── chat/                 # Chat core
│   ├── models/
│   ├── data/
│   ├── application/
│   ├── e2ee/
│   ├── providers/
│   └── widgets/
├── core/                 # Infrastructure
└── plugins/              # Plugin system (reserved)
```

## Commit Convention

`feat:` | `fix:` | `refactor:` | `docs:` | `test:` | `chore:`
