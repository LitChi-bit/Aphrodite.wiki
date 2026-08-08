# API Design

> [中文](API-设计) | English

Prefix: `/v1`. JSON responses. ISO-8601 UTC timestamps. UUIDv7/ULID IDs. `Authorization: Bearer <token>`.

## Response Format

**Success:** `{ "request_id": "...", "data": {}, "meta": {} }`
**Error:** `{ "request_id": "...", "error": { "code": "MESSAGE_NOT_FOUND", "message": "..." } }`

## Endpoints

✅ = Implemented　📋 = Planned

### Auth ✅
| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/auth/challenges` | Create login challenge |
| POST | `/v1/auth/challenges/{challenge_id}/verify` | Verify password |
| POST | `/v1/auth/token` | Exchange/refresh token (authorization_code / refresh_token) |
| POST | `/v1/auth/logout` | Logout |
| GET/DELETE | `/v1/auth/devices[/{id}]` | Device management |

### E2EE / MLS ✅
| Method | Path | Description |
|--------|------|-------------|
| POST | `/v1/e2ee/devices/{id}/key-packages` | Upload KeyPackage |
| GET | `/v1/e2ee/devices/{id}/key-packages` | Query KeyPackage |
| POST | `/v1/e2ee/groups/{id}/bootstrap` | Create group (MLS state) |
| POST | `/v1/e2ee/groups/{id}/envelopes` | Submit Proposal/Commit envelopes |
| GET | `/v1/e2ee/envelopes/pending` | Pending envelopes |

### Conversations 📋
`POST/GET /v1/conversations[/{id}]` | `PATCH /{id}` | `POST/DELETE /{id}/members[/{uid}]`

### Messages 📋
`GET/POST /v1/conversations/{id}/messages` | `PATCH/DELETE /v1/messages/{id}` | `POST /{id}/messages/sync`

### Files 📋
`POST /v1/files/uploads/init` | `POST /{id}/complete` | `GET /{id}/download-url`

### Calls 📋
`POST /v1/conversations/{id}/calls` | `POST/DELETE /v1/calls/{id}/[join|leave]`

## WebSocket 📋

`wss://api.example.com/v1/realtime`

Events: `message.*`, `typing.*`, `call.*`, `e2ee.envelope`, `ping/pong`

Requirements: 60s heartbeat, exponential backoff, connection generation isolation
