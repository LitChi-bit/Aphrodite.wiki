# API 设计

> [API Design](API-Design-en) | 中文

设计原则：统一前缀 `/v1`，JSON 响应，ISO-8601 UTC 时间，UUIDv7/ULID ID，`Authorization: Bearer <token>` 认证。

## 通用格式

**成功：** `{ "request_id": "...", "data": {}, "meta": {} }`
**失败：** `{ "request_id": "...", "error": { "code": "MESSAGE_NOT_FOUND", "message": "..." } }`

## 端点概览

### 认证
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/v1/auth/challenges` | 创建登录挑战 |
| POST | `/v1/auth/token` | 换取/刷新 Token |
| POST | `/v1/auth/logout` | 登出 |
| GET/DELETE | `/v1/auth/devices[/{id}]` | 设备管理 |

### 会话
| 方法 | 路径 | 说明 |
|------|------|------|
| POST/GET | `/v1/conversations[/{id}]` | 创建/查询 |
| PATCH | `/v1/conversations/{id}` | 更新 |
| POST/DELETE | `/v1/conversations/{id}/members[/{uid}]` | 成员管理 |

### 消息
| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | `/v1/conversations/{id}/messages` | 查询/发送 |
| PATCH/DELETE | `/v1/messages/{id}` | 编辑/删除 |
| POST | `/v1/conversations/{id}/messages/sync` | 补偿同步 |

### E2EE / MLS
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/v1/e2ee/devices/{id}/key-packages` | 上传 KeyPackage |
| POST | `/v1/e2ee/groups/{id}/bootstrap` | 创建群组 |
| POST | `/v1/e2ee/groups/{id}/envelopes` | 控制信封 |
| GET | `/v1/e2ee/envelopes/pending` | 待处理信封 |

### 文件
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/v1/files/uploads/init` | 初始化上传 |
| POST | `/v1/files/uploads/{id}/complete` | 完成上传 |
| GET | `/v1/files/{id}/download-url` | 下载 URL |

### 通话
| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/v1/conversations/{id}/calls` | 发起 |
| POST/DELETE | `/v1/calls/{id}/[join|leave]` | 加入/离开/结束 |

## WebSocket

连接：`wss://api.example.com/v1/realtime`

事件：`message.created/updated/deleted`、`typing.*`、`call.*`、`e2ee.envelope`、`ping/pong`

连接要求：60s 心跳、指数退避重连、连接代际隔离
