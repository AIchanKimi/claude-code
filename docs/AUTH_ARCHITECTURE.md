# Claude Code 认证架构分析

> 技术文档，基于源码 v2.1.87 快照分析，用于理解 Anthropic 的认证体系实现。

## 概览

Claude Code 的认证体系分为三层：

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 1: OAuth Identity                                    │
│  - 身份认证 (who you are)                                   │
│  - Token 交换、刷新、存储                                    │
│  - 由 CLAUDE_CODE_CUSTOM_OAUTH_URL 指向                      │
├─────────────────────────────────────────────────────────────┤
│  Layer 2: Subscription Type                                 │
│  - 订阅类型: max / pro / team / enterprise                  │
│  - 速率限制等级 (rateLimitTier)                             │
│  - 从 /api/oauth/profile 获取                                │
├─────────────────────────────────────────────────────────────┤
│  Layer 3: GrowthBook Feature Flags                          │
│  - 运行时功能门控 (remote eval)                              │
│  - 基于 organizationUUID / subscriptionType 定向             │
│  - 服务端求值，客户端只读取结果                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 核心文件索引

| 文件 | 职责 |
|------|------|
| `src/constants/oauth.ts` | OAuth URL 配置、白名单、环境变量处理 |
| `src/utils/auth.ts` | 认证状态判断、token 管理、订阅类型读取 |
| `src/services/oauth/client.ts` | OAuth 流程实现：授权码交换、token 刷新、profile 获取 |
| `src/services/analytics/growthbook.ts` | GrowthBook 远程求值、feature flag 读取 |
| `src/services/api/client.ts` | API 客户端创建、认证头注入 |
| `src/services/claudeAiLimits.ts` | 速率限制状态追踪、early warning |

---

## 环境变量对认证的影响

### 认证方式切换

| 环境变量 | 发送格式 | 对 OAuth 的影响 |
|----------|----------|----------------|
| `ANTHROPIC_API_KEY` | `x-api-key: <值>` | ✅ 禁用整个 OAuth 体系 |
| `ANTHROPIC_AUTH_TOKEN` | `Authorization: Bearer <值>` | ✅ 禁用整个 OAuth 体系 |
| `CLAUDE_CODE_OAUTH_TOKEN` | 注入到内存 token store | ❌ 不禁用，伪装成 OAuth 用户 |
| `ANTHROPIC_BASE_URL` | 改变 API 请求目标 | ❌ 不影响认证体系 |

### 第三方服务切换

| 环境变量 | 效果 |
|----------|------|
| `CLAUDE_CODE_USE_BEDROCK` | 切换到 AWS Bedrock，走 IAM 认证 |
| `CLAUDE_CODE_USE_VERTEX` | 切换到 GCP Vertex，走 ADC 认证 |
| `CLAUDE_CODE_USE_FOUNDRY` | 切换到 Foundry，走 Foundry 认证 |

任一为 true 时，`isAnthropicAuthEnabled()` 返回 false。

### 核心判断函数

```typescript
// src/utils/auth.ts:100-149
export function isAnthropicAuthEnabled(): boolean {
  if (isBareMode()) return false
  
  if (process.env.ANTHROPIC_UNIX_SOCKET) {
    return !!process.env.CLAUDE_CODE_OAUTH_TOKEN
  }

  const is3P =
    isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX) ||
    isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)

  const hasExternalAuthToken =
    process.env.ANTHROPIC_AUTH_TOKEN ||
    apiKeyHelper ||
    process.env.CLAUDE_CODE_API_KEY_FILE_DESCRIPTOR

  const hasExternalApiKey =
    apiKeySource === 'ANTHROPIC_API_KEY' || 
    apiKeySource === 'apiKeyHelper'

  const shouldDisableAuth =
    is3P ||
    (hasExternalAuthToken && !isManagedOAuthContext()) ||
    (hasExternalApiKey && !isManagedOAuthContext())

  return !shouldDisableAuth
}
```

---

## OAuth URL 配置

### 白名单机制

```typescript
// src/constants/oauth.ts:176-183
const ALLOWED_OAUTH_BASE_URLS = [
  'https://beacon.claude-ai.staging.ant.dev',
  'https://claude.fedstart.com',
  'https://claude-staging.fedstart.com',
]
```

只做字符串精确匹配，不做 DNS 解析或 IP 验证。

### URL 覆盖

```typescript
// src/constants/oauth.ts:198-222
const oauthBaseUrl = process.env.CLAUDE_CODE_CUSTOM_OAUTH_URL
if (oauthBaseUrl) {
  const base = oauthBaseUrl.replace(/\/$/, '')
  if (!ALLOWED_OAUTH_BASE_URLS.includes(base)) {
    throw new Error('CLAUDE_CODE_CUSTOM_OAUTH_URL is not an approved endpoint.')
  }
  // 覆盖所有 OAuth 相关 URL
  config = {
    ...config,
    BASE_API_URL: base,
    CONSOLE_AUTHORIZE_URL: `${base}/oauth/authorize`,
    TOKEN_URL: `${base}/v1/oauth/token`,
    API_KEY_URL: `${base}/api/oauth/claude_cli/create_api_key`,
    ROLES_URL: `${base}/api/oauth/claude_cli/roles`,
    // ...
  }
}
```

---

## OAuth 端点清单

### 必需端点

| 端点 | 方法 | 用途 | 关键返回字段 |
|------|------|------|-------------|
| `/oauth/authorize` | GET | 浏览器授权页面 | 302 跳转 + code |
| `/v1/oauth/token` | POST | 授权码交换 / Token 刷新 | `access_token`, `refresh_token`, `expires_in`, `scope` |
| `/api/oauth/profile` | GET | 获取用户信息和订阅类型 | `account`, `organization` |

### 条件端点

| 端点 | 触发场景 |
|------|----------|
| `/api/oauth/claude_cli/create_api_key` | Console API Key 创建模式 |
| `/api/oauth/claude_cli/roles` | 显示组织角色信息 |

### Bridge 端点 (CCR/Remote)

| 端点 | 用途 |
|------|------|
| `/v1/code/sessions` | CCR 会话创建 |
| `/v1/code/sessions/{id}/bridge` | Bridge WebSocket 连接 |
| `/v1/environments/bridge` | 环境桥接 |

---

## 数据结构

### OAuth Token 交换响应

```typescript
interface OAuthTokenExchangeResponse {
  access_token: string
  refresh_token?: string
  expires_in: number        // 秒
  scope?: string            // 空格分隔的 scope 列表
  account?: {
    uuid: string
    email_address: string
  }
  organization?: {
    uuid: string
  }
}
```

### OAuth Profile 响应

```typescript
interface OAuthProfileResponse {
  account: {
    uuid: string
    email: string
    display_name?: string
    created_at?: string      // ISO 8601
  }
  organization: {
    uuid: string
    organization_type?: 'claude_max' | 'claude_pro' | 'claude_enterprise' | 'claude_team' | null
    rate_limit_tier?: string | null
    has_extra_usage_enabled?: boolean
    billing_type?: 'stripe_subscription' | 'apple_subscription' | 'google_play_subscription' | null
    subscription_created_at?: string
  }
}
```

### OAuth Scopes

```typescript
// src/constants/oauth.ts:33-58
export const CLAUDE_AI_INFERENCE_SCOPE = 'user:inference'
export const CLAUDE_AI_PROFILE_SCOPE = 'user:profile'

export const CLAUDE_AI_OAUTH_SCOPES = [
  CLAUDE_AI_PROFILE_SCOPE,
  CLAUDE_AI_INFERENCE_SCOPE,
  'user:sessions:claude_code',
  'user:mcp_servers',
  'user:file_upload',
]

export const ALL_OAUTH_SCOPES = [
  'org:create_api_key',
  ...CLAUDE_AI_OAUTH_SCOPES,
]
```

---

## Token 存储与刷新

### 存储位置

| 平台 | 存储方式 |
|------|----------|
| macOS | Keychain (`security find-generic-password`) |
| 其他 | `~/.claude/.credentials.json` |

### 存储字段

```typescript
interface StoredOAuthTokens {
  accessToken: string
  refreshToken: string | null
  expiresAt: number | null      // Unix timestamp (毫秒)
  scopes: string[]
  subscriptionType: SubscriptionType | null
  rateLimitTier: string | null
}
```

### 刷新逻辑

```typescript
// src/utils/auth.ts:1427-1561
export function checkAndRefreshOAuthTokenIfNeeded(
  retryCount = 0,
  force = false,
): Promise<boolean> {
  // 1. 检查本地过期 (5分钟 buffer)
  // 2. 获取文件锁 (防止多进程并发刷新)
  // 3. 调用 /v1/oauth/token (grant_type: refresh_token)
  // 4. 调用 /api/oauth/profile 获取 subscriptionType
  // 5. 写入 secure storage
  // 6. 释放锁
}
```

---

## GrowthBook 集成

### 初始化

```typescript
// src/services/analytics/growthbook.ts:490-617
const thisClient = new GrowthBook({
  apiHost: 'https://api.anthropic.com/',
  clientKey: getGrowthBookClientKey(),
  attributes: {
    id: deviceId,
    sessionId,
    deviceID: deviceId,
    platform,
    organizationUUID,
    accountUUID,
    subscriptionType,
    rateLimitTier,
    email,
    // ...
  },
  remoteEval: true,                    // 服务端求值
  cacheKeyAttributes: ['id', 'organizationUUID'],
  apiHostRequestHeaders: authHeaders,  // 带 Authorization header
})
```

### Feature Flag 读取

```typescript
// 优先级：env 覆盖 > config 覆盖 > 内存缓存 > 磁盘缓存 > 默认值
export function getFeatureValue_CACHED_MAY_BE_STALE<T>(
  feature: string,
  defaultValue: T,
): T {
  // 1. 检查 CLAUDE_INTERNAL_FC_OVERRIDES 环境变量 (ant only)
  // 2. 检查 growthBookOverrides config (ant only)
  // 3. 读取内存缓存 remoteEvalFeatureValues
  // 4. 读取磁盘缓存 cachedGrowthBookFeatures
  // 5. 返回 defaultValue
}
```

---

## API 客户端认证头注入

```typescript
// src/services/api/client.ts:300-315
const clientConfig = {
  // 订阅用户用 authToken，非订阅用户用 apiKey
  apiKey: isClaudeAISubscriber() ? null : apiKey || getAnthropicApiKey(),
  authToken: isClaudeAISubscriber()
    ? getClaudeAIOAuthTokens()?.accessToken
    : undefined,
  // baseURL 默认从 SDK 环境变量读取
  // ANTHROPIC_BASE_URL 在 SDK 构造函数中被读取
}

return new Anthropic(clientConfig)
```

### 实际发送的请求头

| 场景 | 请求头 |
|------|--------|
| OAuth 订阅用户 | `Authorization: Bearer <access_token>` |
| API Key 用户 | `x-api-key: <api_key>` |
| ANTHROPIC_AUTH_TOKEN 设置 | `Authorization: Bearer <token>` (额外注入) |

---

## 认证状态对功能的影响

当 `isAnthropicAuthEnabled() === false` 时：

| 功能 | 状态 | 原因 |
|------|------|------|
| `isClaudeAISubscriber()` | `false` | 直接返回 false |
| `getSubscriptionType()` | `null` | 直接返回 null |
| `hasProfileScope()` | `false` | getClaudeAIOAuthTokens() 返回 null |
| GrowthBook | 不初始化 | `is1PEventLoggingEnabled()` 返回 false |
| Rate limit 追踪 | 不追踪 | `shouldProcessRateLimits(false)` 返回 false |
| Voice mode | 禁用 | 直接检查 `isAnthropicAuthEnabled()` |

---

## 速率限制体系

### Header 格式

```
anthropic-ratelimit-unified-status: allowed | allowed_warning | rejected
anthropic-ratelimit-unified-reset: <unix_timestamp>
anthropic-ratelimit-unified-representative-claim: five_hour | seven_day | seven_day_opus | seven_day_sonnet
anthropic-ratelimit-unified-overage-status: allowed | allowed_warning | rejected
anthropic-ratelimit-unified-overage-disabled-reason: out_of_credits | org_service_zero_credit_limit | ...
```

### Early Warning 机制

```typescript
// src/services/claudeAiLimits.ts:53-70
const EARLY_WARNING_CONFIGS = [
  {
    rateLimitType: 'five_hour',
    claimAbbrev: '5h',
    windowSeconds: 5 * 60 * 60,
    thresholds: [{ utilization: 0.9, timePct: 0.72 }],
  },
  {
    rateLimitType: 'seven_day',
    claimAbbrev: '7d',
    windowSeconds: 7 * 24 * 60 * 60,
    thresholds: [
      { utilization: 0.75, timePct: 0.6 },
      { utilization: 0.5, timePct: 0.35 },
      { utilization: 0.25, timePct: 0.15 },
    ],
  },
]
```

---

## 第三方集成路径

### 最小侵入：只代理 API 层

```bash
ANTHROPIC_BASE_URL=https://your-proxy.example.com
# 不设其他环境变量
```

效果：
- OAuth 流程走 Anthropic 官方
- API 推理请求打到你的代理
- 你的代理收到 `Authorization: Bearer <anthropic_oauth_token>`

需要实现：
- `POST /v1/messages` (核心推理)
- 其他 Anthropic API 兼容端点

### 完全独立：自建 OAuth

需要实现全部端点：

1. `/oauth/authorize` - PKCE 流程
2. `/v1/oauth/token` - Token 签发
3. `/api/oauth/profile` - 返回 subscriptionType
4. GrowthBook 兼容层（可选）

Token 签发方式：
- 自签名 JWT（需要客户端信任）
- 或最终换到真实的 Anthropic token（Refresh Token Rotation）

---

## 安全边界检查点

代码中验证 OAuth 响应的关键点：

1. **白名单检查** (`oauth.ts:203`)
   ```typescript
   if (!ALLOWED_OAUTH_BASE_URLS.includes(base)) {
     throw new Error('CLAUDE_CODE_CUSTOM_OAUTH_URL is not an approved endpoint.')
   }
   ```

2. **Scope 检查** (`auth.ts:1580-1584`)
   ```typescript
   export function hasProfileScope(): boolean {
     return getClaudeAIOAuthTokens()?.scopes?.includes(CLAUDE_AI_PROFILE_SCOPE) ?? false
   }
   ```

3. **GrowthBook remote eval** (`growthbook.ts:526`)
   - 需要 `apiHostRequestHeaders` 中的有效 Authorization
   - 服务端决定 feature flag 值

4. **API 实际调用**
   - 最终推理请求需要有效的 token
   - Anthropic API 服务端验证 token 合法性

---

## 附录：构建配置

### Feature Flags (scripts/build.ts)

```typescript
const fullExperimentalFeatures = [
  'AGENT_MEMORY_SNAPSHOT',
  'AGENT_TRIGGERS',
  'BRIDGE_MODE',
  'VOICE_MODE',
  'ULTRAPLAN',
  'ULTRATHINK',
  // ... 共 34 个
]

const defaultFeatures = ['VOICE_MODE']
```

### 外部依赖

```typescript
const externals = [
  '@ant/*',           // Anthropic 内部包
  'audio-capture-napi',
  'image-processor-napi',
  'modifiers-napi',
  'url-handler-napi',
]
```

---

## 参考资料

- OAuth 2.0 PKCE: RFC 7636
- GrowthBook Remote Eval: https://docs.growthbook.io/app/remote-eval
- Anthropic API 认证: https://docs.anthropic.com/en/api/authentication
