# Contributing

> [中文](贡献指南) | English

## Code of Conduct

Be respectful. Focus on the code.

## Reporting Bugs

1. Search existing issues first
2. Include platform version, steps to reproduce, expected vs actual behavior
3. Attach logs/screenshots (sanitize sensitive data)

## Submitting Code

1. Fork → branch `feat/xxx` or `fix/xxx`
2. Flutter: `flutter analyze` + `flutter test` must pass
3. Go: `go vet ./...` + `go test ./...` must pass
4. Rust: `cargo test` + `cargo clippy` must pass
5. Open PR with description

## Commit Messages

```
feat: brief description

Optional details
```

## Security

- **Never commit** keys, tokens, passwords, certs
- **Never commit** production URLs or DB connection strings
- Use placeholder values in tests
- `.env` files are excluded via `.gitignore`
