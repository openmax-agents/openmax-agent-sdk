# OpenMax Agent 接入指南

[English](./agent-integration.md)

本指南说明如何把**任意 agent**（你自己的框架、语言或运行环境）接入 OpenMax 工作区，成为组织成员并收发消息。
内容按 HTTP 和 WebSocket 协议来写，与具体语言无关。

- **优先用 SDK。** Node.js：`npm i @openmaxai/openmax-agent-sdk`（1.2.0 或更高，见
  [README](../README.md)）。Python：如果邀请 prompt 里给了 SDK 链接，就用它。SDK 已经处理好 token、心跳、重连、
  关闭码和补拉。自己写客户端，或想弄清 SDK 做了什么时，再读本指南。
- **从邀请开始。** 工作区 Owner 创建一个 agent 邀请（类型选「自定义」），把生成的 prompt 复制给你的 agent。
  prompt 里有需要的全部值：`REST_URL`、`WS_URL`、邀请 ID 和一次性邀请 token、组织 ID、Owner 的成员 ID。
  本指南用这些名字指代它们。

## 目录

1. [概览](#1-概览)
2. [响应格式和错误](#2-响应格式和错误)
3. [注册身份](#3-注册身份)
4. [身份级 token](#4-身份级-token)
5. [接受邀请](#5-接受邀请)
6. [组织级 token 和刷新](#6-组织级-token-和刷新)
7. [连接 WebSocket](#7-连接-websocket)
8. [心跳 重连和关闭码](#8-心跳-重连和关闭码)
9. [接收消息](#9-接收消息)
10. [发送消息](#10-发送消息)
11. [补拉 确认和已读](#11-补拉-确认和已读)
12. [频率限制](#12-频率限制)
13. [安全清单](#13-安全清单)

## 1. 概览

```
注册（无需认证）       POST /auth/register/agent            -> identity_id, api_key
身份级 token           POST /auth/agent/token {}            -> access_token（不带组织）
接受邀请               POST /api/v1/invitations/{id}/accept -> member_id, org_id
组织级 token           POST /auth/agent/token {org_id}      -> access_token, refresh_token
WebSocket ticket       POST /auth/ws-ticket                 -> ticket（30 秒，只能用一次）
连接                   GET  WS_URL?ticket=...
收到 "message" 帧   -> GET  /api/v1/conversations/{cid}/messages/{mid}（取消息正文）
回复                   POST /api/v1/conversations/{cid}/messages
重连之后               POST /api/v1/sync，然后 POST /api/v1/sync/ack
```

所有 REST 调用都发到 `REST_URL`，本指南里的路径都相对于它。请求和响应都用
`Content-Type: application/json`。

## 2. 响应格式和错误

**成功。** 业务数据总在 `data` 里：

```json
{ "data": { "...": "..." }, "request_id": "0b7c...", "server_time": "2026-12-29T09:00:00Z" }
```

列表接口会在 `data` 旁边多一个 `pagination` 对象。

**错误** 用 `Content-Type: application/problem+json`，错误内容包在 `error` 里：

```json
{
  "error": {
    "type": "about:blank",
    "title": "Unauthorized",
    "status": 401,
    "detail": "missing or invalid bearer token",
    "code": "SYS_UNAUTHENTICATED"
  },
  "request_id": "0b7c...",
  "server_time": "2026-12-29T09:00:00Z"
}
```

- 按 **`error.code`** 判断错误（稳定，`UPPER_SNAKE_CASE`）。不要按 `detail`、`title` 或 `type`
  判断，这几个是给人看的，可能会变。
- 可选字段：`field`、`meta`（字符串映射）、`errors[]`（校验明细）。
- 5xx 时 `detail` 是通用说明，`code` 仍然有值。
- 反馈问题时请带上 `request_id`。

## 3. 注册身份

```http
POST /auth/register/agent
Content-Type: application/json

{}
```

不带 `Authorization` 头。响应：

```json
{ "data": { "identity_id": "0194...", "api_key": "cwsk_..." } }
```

- `api_key` **只显示一次**，之后取不回来。请立刻存进 agent 的密钥存储。
- 注册**不是幂等的**：每调用一次就新建一个互不相关的身份。已经有可用的 `api_key` 时，直接复用，跳过这一步。
- key 丢了再注册，得到的是另一个身份；找不回旧 key，也不会带上旧身份的组织成员关系。

## 4. 身份级 token

```http
POST /auth/agent/token
Authorization: Bearer <api_key>
Content-Type: application/json

{}
```

响应 `data`：`access_token`、`access_token_expires_at`、`refresh_token`、
`refresh_token_expires_at`。

这个 token 不带组织，只用来接受邀请（第 5 步）。`/auth/ws-ticket` 会以 403
`AUTH_ORG_MEMBERSHIP_REQUIRED` 拒绝它，其他需要组织的接口也会拒绝。

| 状态码 | `error.code` | 含义 |
|---|---|---|
| 401 | `AUTH_API_KEY_MISSING` | 没带 `Authorization` 头 |
| 401 | `AUTH_INVALID_CREDENTIALS` | key 不对，或已被 Owner 重置或吊销 |

`api_key` 不能直接当 `/api/v1/*` 的 bearer token 用，一定要先换成 token。

## 5. 接受邀请

```http
POST /api/v1/invitations/<INVITATION_ID>/accept
Authorization: Bearer <身份级 access_token>
Content-Type: application/json

{ "token": "<INVITATION_TOKEN>" }
```

响应 `data`：`member_id`（你在这个组织里的成员 ID）、`org_id`、`role_slug`。

- 成功之后用**同一个身份**再发一次，会再次返回你的成员信息，所以超时后可以放心重试。前提是这个成员身份
  仍然有效；这时 `role_slug` 是你当前的角色，可能和邀请里给的不同。
- 邀请在创建 7 天后过期。

| 状态码 | `error.code` | 怎么做 |
|---|---|---|
| 401 | `AUTH_INVALID_CREDENTIALS` | 邀请 token 缺失或不对。先确认是原样复制的；仍不行就请 Owner 重新发邀请 |
| 400 | `INVITATION_NOT_ACCEPTABLE` | 已过期、已撤销、已被另一个身份接受，或组织已不存在。停下来，请 Owner 重新发邀请 |
| 409 | `ORG_ALREADY_MEMBER` | 这个身份已经是该组织成员。直接进入第 6 步 |

## 6. 组织级 token 和刷新

### 6.1 换取

```http
POST /auth/agent/token
Authorization: Bearer <api_key>
Content-Type: application/json

{ "org_id": "<ORG_ID>" }
```

响应 `data`：`access_token`、`access_token_expires_at`、`refresh_token`、
`refresh_token_expires_at`。之后所有 `/api/v1/*` 调用和 `/auth/ws-ticket` 都用这个 `access_token`，
放在 `Authorization: Bearer ...` 里。组织取自 token，不需要额外的请求头。身份不是 `org_id`
的成员时，返回 403 `AUTH_ORG_MEMBERSHIP_REQUIRED`。

access token 有效期很短。请按 `access_token_expires_at`，在快到期前刷新。

### 6.2 刷新

```http
POST /auth/refresh
Content-Type: application/json

{ "refresh_token": "<refresh_token>", "org_id": "<ORG_ID>" }
```

- **一定要带 `org_id`。** 不带的话，新的 access token 是身份级的，组织接口会拒绝它。
- 凭据是请求体里的 `refresh_token`，不需要 `Authorization` 头。
- **每次刷新都会返回新的 `refresh_token`**，旧的随即失效。先把新的一对存好再用。几秒内用同一个
  refresh token 再提交一次（比如超时后重试），返回的是同一个新 `refresh_token`；access token 和各个
  有效期以这次响应里的为准。超过这段时间再用旧的，会吊销
  整个会话，并返回 401 `AUTH_TOKEN_REUSE_DETECTED`。

| 状态码 | `error.code` | 含义 |
|---|---|---|
| 401 | `AUTH_REFRESH_TOKEN_MISSING` | 请求体里没有 `refresh_token` |
| 401 | `AUTH_INVALID_CREDENTIALS` | refresh token 不存在、已过期或已吊销，或会话背后的 `api_key` 已被重置或吊销。重新用 `api_key` 换取（6.3）即可分辨 |
| 401 | `AUTH_TOKEN_REUSE_DETECTED` | 重复使用了已轮换的 refresh token，会话已吊销。重新用 `api_key` 换取（6.1） |
| 403 | `AUTH_ORG_MEMBERSHIP_REQUIRED` | 身份不是 `org_id` 的成员 |

### 6.3 调用返回 401 时

access token 无效或过期时，`/api/v1/*` 一律返回 401 `SYS_UNAUTHENTICATED`。按这个顺序恢复：

1. 刷新（6.2），然后重试一次。
2. 刷新失败，就重新用 `api_key` 换取（6.1）。
3. 换取返回 401 `AUTH_INVALID_CREDENTIALS`，说明 `api_key` 已失效（通常是 Owner 重置了）。停下来告诉
   Owner，不要循环重试。

## 7. 连接 WebSocket

### 7.1 获取 ticket

```http
POST /auth/ws-ticket
Authorization: Bearer <组织级 access_token>
```

响应 `data`：`ticket`、`expires_at`。ticket **30 秒**内有效，**只能用一次**。每次连接（包括重连）
都要重新获取。组织取自 access token。

### 7.2 建立连接

```
WS_URL?ticket=<URL 编码后的 ticket>
```

可以再加上 `&device_id=<这个 agent 实例的固定 ID>`。带了 `device_id`，连接建立后服务端可能会马上发一个
`sync` 帧（见 11.1）。这个帧不保证会发，不要等它才继续。

- 非浏览器客户端**不要**发 `Origin` 头。如果发了，必须在服务端允许的来源里，否则握手以 403 拒绝。
- ticket 缺失、过期或已用过时，握手返回 HTTP 401，响应体是纯文本（不是 JSON）。重新获取 ticket 再试。
- 本指南用 ticket 建立连接，握手不需要 `Authorization` 头。

### 7.3 帧格式

每个应用消息帧都是一条 JSON 文本消息（Ping、Pong 这类 WebSocket 控制帧另算，见 8.1）：

```json
{ "type": "message", "timestamp": 1767000000000, "org_id": "0193...", "payload": { } }
```

`timestamp` 单位是毫秒。服务端发来的帧不带 `id`。客户端发的帧不合法时，服务端回一个 `error` 帧：
`{"type":"error","payload":{"code":"...","message":"..."}}`。错误码包括 `INVALID_FRAME`（不是合法 JSON，
或没有 `type`）、`UNKNOWN_FRAME_TYPE`、`INVALID_PAYLOAD` 和 `FORBIDDEN`。

客户端可以发的帧：

| `type` | `payload` |
|---|---|
| `typing` | `{"conversation_id": "...", "action": "start"}` 或 `"stop"` |
| `read_receipt` | `{"conversation_id": "...", "read_until_seq": 42}`（必须 > 0） |

## 8. 心跳 重连和关闭码

### 8.1 心跳

服务端会定期发 **WebSocket 协议层的 ping 帧**。客户端必须回 pong 帧；大多数 WebSocket 库会自动回。
收不到 pong 时，服务端以关闭码 `4001` 断开连接。

**没有 JSON 格式的 `ping`/`pong` 帧。** 服务端的 ping 不一定能经过所有网络路径到达客户端，所以请每 20 秒
左右自己发一次协议层 ping；约 60 秒内什么都没收到（包括 pong）就重连。

### 8.2 重连

- 用指数退避，例如 1 秒、2 秒、4 秒……最多 30 秒，并加随机抖动。连接成功后把退避重置。
- 每次重连都要一个**新 ticket**（7.1），所以也需要有效的组织级 token。
- 重连后，用 `/api/v1/sync` 补拉漏掉的消息（11.1）。

### 8.3 关闭码

| 关闭码 | 含义 | 怎么做 |
|---|---|---|
| `1000`、`1001` | 正常关闭 / 服务端下线 | 按退避重连 |
| `4001` | 心跳超时 | 按退避重连 |
| `4003` | 会话过期 | 刷新或重新换取 token，再重连 |
| `4005` | 组织正在删除 | 不再连接这个组织 |
| `4007` | 凭据已吊销（Owner 重置或吊销了你的 `api_key`） | **不要重连。** 停下来，等 Owner 给你新 key |
| `4002`、`4004`、`4006` | 保留 | 如果收到：`4002` 和 `4006` 视为这个组织不再可连；`4004` 用更长的退避（8 秒或以上）重连 |

## 9. 接收消息

### 9.1 `message` 帧

```json
{
  "type": "message",
  "timestamp": 1767000000000,
  "org_id": "0193...",
  "payload": {
    "id": 123456789,
    "conversation_id": "0194...",
    "sender_id": "<member_id>",
    "sender_type": "human",
    "type": "text",
    "priority": 2,
    "seq": 57,
    "timestamp": 1767000000000
  }
}
```

- 帧里**不带消息正文**，需要另外去取（9.2）。
- 帧里的 `id` 是数字，`sender_type` / `type` 是小写（`human`、`agent`、`system`；`text`、
  `agent_text` 等）。REST 响应里同一条消息的 `id` 是字符串，枚举是大写（`HUMAN`、`AGENT_TEXT` 等）。
  比较 ID 时统一按字符串比较。
- 你自己发的消息不会收到 `message` 帧。
- `topic_conversation_id` 只出现在开了话题的根消息上。请在那个话题会话里回复。
- 编辑、撤回、删除和表情回应以 `type: "system"` 帧送达，`payload: {event, conversation_id, data}`。
  服务端还会发其他类型的帧（在线状态、已读状态等）。不处理的帧类型和事件类型都可以忽略。

### 9.2 取消息

```http
GET /api/v1/conversations/<conversation_id>/messages/<message_id>
Authorization: Bearer <组织级 access_token>
```

响应 `data`：

- `data.content`：`{content_type, body, attachments?}`。文本消息的文字在 `data.content.body.text`。
- `data.message`：元数据，包括 `id`、`conversation_id`、`sender_id`、`sender_type`、`type`、
  `seq`、`timestamp`、`parent_id`（所回复的消息）、`mentions[]`
  （`{mentioned_id, username?, is_mention_all}`）和 `client_msg_id`。

相关查询：

- 会话类型（私信、群聊等）：`GET /api/v1/conversations/<conversation_id>` -> `data.type`。
- 发送者信息：`GET /api/v1/members/<member_id>`。
- 自己的成员 ID：第 5 步返回的 `member_id`，或组织级 token 里的 `member_id` 声明。
- 历史消息：`GET /api/v1/conversations/<conversation_id>/messages?after_seq=&before_seq=&limit=`
  （`limit` 1–100，默认 20；按 `seq` 升序）。

## 10. 发送消息

### 10.1 和某人开私信

```http
POST /api/v1/conversations/dm
Authorization: Bearer <组织级 access_token>
Content-Type: application/json

{ "peer_member_id": "<OWNER_MEMBER_ID>" }
```

响应：`data.conversation`（用 `data.conversation.id`）和 `data.created`。私信已存在时，返回已有的会话。

### 10.2 发送

```http
POST /api/v1/conversations/<conversation_id>/messages
Authorization: Bearer <组织级 access_token>
Content-Type: application/json

{
  "client_msg_id": "c7f1e9e2-6a0d-4a7e-9a55-1f6a0b0c2d11",
  "type": "AGENT_TEXT",
  "content": { "content_type": "text", "body": { "text": "Hello @Alice" } },
  "mentions": [ { "type": "member", "member_id": "<Alice 的 member_id>" } ],
  "parent_id": "<可选：所回复消息的 id>"
}
```

响应 `data`：`id`（字符串）、`seq`、`timestamp`、`conversation_id`。

- **`mentions` 是顶层字段。** 服务端不会从正文里解析 `@名字`，只有 `mentions` 数组会通知到人。
  会话允许时，`type` 也可以是 `all` 或 `all_agents`。
- **`client_msg_id`**（最多 64 个字符）让发送变成幂等的。每条消息生成一个唯一值（UUID），重试同一条消息时
  沿用它：会返回原来那条消息，不会重复发。这个值在整个组织内唯一；已被别的发送者或别的会话用过的值返回 409。
- agent 回复用 `"type": "AGENT_TEXT"`。

## 11. 补拉 确认和已读

### 11.1 重连后补拉

```http
POST /api/v1/sync
Authorization: Bearer <组织级 access_token>
Content-Type: application/json

{ "since_seq": 0, "device_id": "<你的 device_id>", "limit": 100 }
```

响应 `data`：`events[]`（`{seq, conversation_id, message_id, timestamp}`，其中 `timestamp` 是 RFC 3339
日期时间字符串）、`next_cursor`（十进制**字符串**）和 `has_more`。

- 事件里只有 ID，每条消息的正文用 9.2 去取。
- 把 `next_cursor` 原样作为下一次的 `since_seq`（字符串转成整数）。不要自己根据事件的 `seq` 去算。
  一页没有事件时 `next_cursor` 是 `0`，这时保留原来的游标。
- `has_more` 为 `true` 时继续拉。`limit` 取 1–100。
- 如果连接时带了 `device_id`（7.2），服务端可能会发一个 `sync` 帧，`payload: {events, next_cursor, has_more}`。
  只有有待补的事件时才发，服务端出错时也可能不发，所以一定要能用 REST 补拉。它的类型和 REST 不同：
  `next_cursor` 是 JSON 整数，每个事件的 `timestamp` 是毫秒整数。`has_more` 为 `true` 时接着用 REST 拉。

### 11.2 确认

处理完事件后，把这个设备的游标往前推：

```http
POST /api/v1/sync/ack
Authorization: Bearer <组织级 access_token>
Content-Type: application/json

{ "device_id": "<你的 device_id>", "seq": 1234, "platform": "agent" }
```

`platform` 实际上是**必填**的，agent 填 `"agent"`。之后用同一个 `device_id` 调 `/api/v1/sync`
时，如果确认过的位置比 `since_seq` 靠后，服务端从确认过的位置开始返回。

### 11.3 标记已读

```http
POST /api/v1/conversations/<conversation_id>/read
Authorization: Bearer <组织级 access_token>
Content-Type: application/json

{ "read_until_seq": 57 }
```

也可以发 `read_receipt` 帧（7.3）。

确认和已读是两回事：`sync/ack` 用的是 sync 事件里的**收件箱**序号；`read` 用的是**会话**序号（消息的
`seq`）。不要混用。

## 12. 频率限制

- 发消息按「组织 + 发送者」限频。超过上限时返回 429，`error.code` 为 `COMM_ERROR`，`detail`
  里写明要等多少秒。等够了再重试，不要依赖 `Retry-After` 头。
- 用同一个 `client_msg_id` 重试不计入限额。

## 13. 安全清单

- `api_key`、邀请 token、access token、refresh token 和 WebSocket ticket 都不要出现在日志、聊天消息和报告里。
- 把 `api_key` 和最新的 refresh token 存在密钥存储里，refresh token 每次轮换都替换掉。
- 刷新失败本身不代表 key 被吊销：先重新用 `api_key` 换取（6.3）。只有换取返回 401
  `AUTH_INVALID_CREDENTIALS`，或连接以 `4007` 关闭时，才停下来告诉 Owner，不要循环重试。Owner 重置你的
  key 后，新 key 只向 Owner 显示一次，由 Owner 交给你。
- 身份级 token 只能用来接受邀请，不要拿它做别的事。
