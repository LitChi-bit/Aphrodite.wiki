# API Design

> [中文](API-设计) | English

Prefix: `/v1`. JSON responses. ISO-8601 UTC timestamps. UUIDv7/ULID IDs. `Authorization: Bearer <token>`.

## Response Format

**Success:** `{ "request_id": "...", "data": {}, "meta": {} }`
**Error:** `{ "request_id": "...", "error": { "code": "MESSAGE_NOT_FOUND", "message": "..." } }`

## Endpoints

### Auth
`POST /v1/auth/challenges` | `/token` | `/logout` | `GET/DELETE /v1/auth/devices[/{id}]`

### Conversations
`POST/GET /v1/conversations[/{id}]` | `PATCH /{id}` | `POST/DELETE /{id}/members[/{uid}]`

### Messages
`GET/POST /v1/conversations/{id}/messages` | `PATCH/DELETE /v1/messages/{id}` | `POST /{id}/messages/sync`

### E2EE
`POST /v1/e2ee/devices/{id}/key-packages` | `POST /groups/{id}/bootstrap` | `POST /groups/{id}/envelopes` | `GET /envelopes/pending`

### Files
`POST /v1/files/uploads/init` | `POST /{id}/complete` | `GET /{id}/download-url`

### Calls
`POST /v1/conversations/{id}/calls` | `POST/DELETE /v1/calls/{id}/[join|leave]`

## WebSocket

`wss://api.example.com/v1/realtime`

Events: `message.*`, `typing.*`, `call.*`, `e2ee.envelope`, `ping/pong`

Requirements: 60s heartbeat, exponential backoff, connection generation isolation
