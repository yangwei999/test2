# 管理员登录偶发 Token 错误问题分析

## 问题描述

系统管理员（社区管理员、企业管理员）登录时偶发出现 token 错误提示（前端弹窗"Token 无效，请重新登录"），第二次重试即可正常登录。发生频率低，客户端 IP 未变化。

## 结论（已实锤，抓包确认）

根因为 **token 每请求轮换机制 + 前端并发请求下的"错配对"竞态**：

- 前端每次请求虽从 cookie 现读 csrf_token，但 **JS 读取 `document.cookie`（生成 `Token` 头）与浏览器网络栈附加 httpOnly `access_token` cookie 不是原子操作**；
- 登录成功后首屏会**并发发出多个认证请求**，每个响应都会轮换 cookie 对；
- 若某个请求的"读 csrf 时刻 t1"与"网络栈附加 access_token 时刻 t2"之间，恰好有另一个并发请求的响应完成 Set-Cookie 应用，就会发出 `cookie=T新 + Token头=C旧` 的**错配对**；
- 后端 csrf 明文只存在对应 token 的 Redis 记录中，错配对必然校验失败 → 401 `unknown_token` → 前端弹"Token 无效，请重新登录"；
- 用户重新登录后生成全新配对一致的 cookie 对 → 正常。

## 实测证据（抓包实锤）

抓包时间线（clasign.test.osinfra.cn，全程约 2 秒内）：

| 请求 | 携带 cookie 对 | 响应 Set-Cookie | 结果 |
|---|---|---|---|
| 1（登录） | 无 | (T1=a654b339, C1=VQNlJEnt) | 成功 |
| 2 | (T1, C1) | (T2=a65ad98a, C2=Xyw53NU8) | 成功 |
| 3 | (T2, C2) | (T3=a66c71eb, C3=7YqPRC/P...) | 成功 |
| 4 | (T2, C2) | (T4=a66fd479, C4=tquLBFhh) | 成功 |
| 5 | (T2, C2) | 无 | ？ |
| 6 | (T3, C3) | 无 | **401 unknown_token** |

**决定性证据**——请求 6 的凭证构成：

| 组成部分 | 值 | 来源批次 |
|---|---|---|
| `Token` 请求头 | Xyw53NU8frCsVdQRQF6QbJeWTdh4QGjy（**C2**） | 请求 2 的响应（旧） |
| cookie `access_token` | a66c71eb（**T3**） | 请求 3 的响应（新） |
| cookie `csrf_token` | 7YqPRC/PFfMv2cNoV//euX2RBSi3YF7J（**C3**） | 请求 3 的响应（新） |

`Token` 头（C2）与 `access_token`（T3）**来自不同轮换批次**，即错配对。请求 3/4/5 携带同一对 (T2, C2) 并发（登录后首屏并发请求），请求 6 的 axios 拦截器读 `document.cookie` 时刻早于请求 3 响应的 Set-Cookie 应用（读到 C2），而网络栈附加 cookie 时刻晚于它（附加 T3），两个时刻之间恰好插入了请求 3 响应的 cookie 更新。

后端校验路径与抓包响应完全吻合：`getToken()` 取 `Token头=C2` + `cookie=T3`（controllers/token.go:61）→ `validate()` 中 Find(T3) 成功、Expiry 有效、**CSRF 比对 isSameToken(C2, T3 记录中的 C3 密文) 失败**（accesstokenservice/service.go:93）→ 401 `cla.unknown_token`，错误消息 `"access token invalid"`。

其他佐证：四个 UUID 尾部（clock_seq+node）完全相同（同节点生成，时间戳 11ms 内递增），排除 UUID 碰撞；请求 6 的 cookie 内部 (T3, C3) 配对一致，排除 cookie 间错配。

## Token/Session 机制全景

### 登录（创建 token）

```
Login() → genToken() → newApiToken()                          controllers/token.go:17
  ├─ payload 嵌入 RemoteAddr（x-forwarded-for 首个合法 IP）
  ├─ Redis SET(uuid, {expiry, payload, encrypted_csrf}, TTL=0)  signing/infrastructure/accesstokenimpl/impl.go:32
  └─ Set-Cookie: access_token(httpOnly) + csrf_token
       MaxAge=1800s（CookieTimeout 默认），Secure，SameSite=Strict   controllers/token.go:55
```

### 每个已认证请求（token 轮换）

```
checkApiReqToken                                             controllers/access_controller.go:102
  → ValidateAndRefresh                                        signing/domain/accesstokenservice/service.go:100
       1. validate 旧 token：Redis GET + DO.Expiry 有效 + CSRF 比对（pbkdf2+salt）
       2. Add 新 token（新 uuid + 新 CSRF，Redis SET 无 TTL）
       3. Delete 旧 token = Expire(旧 key, 60s) —— 60 秒宽限期，非立即删除
                                                                    signing/infrastructure/accesstokenimpl/impl.go:55
       4. 下发新 cookie 对（Set-Cookie）
  → ac.verify：payload 中 IP 与当前请求 x-forwarded-for 首比对    controllers/access_controller.go:39
```

### 前端请求方式（app-cla-webui）

- `src/util/http.js:16`、`src/util/_axios.js:10`：axios 请求拦截器每次现读 `Cookies.get('csrf_token')` 放入 `Token` 头
- `access_token` 为 httpOnly cookie，由浏览器网络栈自动附加

## 证据链

| # | 证据 | 位置 |
|---|------|------|
| 1 | csrf 每次现读 cookie（前端无缓存） | app-cla-webui `src/util/http.js:16`、`src/util/_axios.js:10` |
| 2 | 登录后首屏并发多请求：ManagerList 3 个、EmployeeList 2 个、LinkedRepo N 个 | `ManagerList.vue:340-344`、`EmployeeList.vue:330-331`、`LinkedRepo.vue:305` |
| 3 | 后端每个认证请求都轮换 token，旧 token 仅 60s 宽限 | `accesstokenservice/service.go:100`、`accesstokenimpl/impl.go:55` |
| 4 | csrf 明文存在 token 记录内，错配对必然校验失败 | `accesstokenservice/service.go:93` |
| 5 | 用户看到的弹窗文案即 token 错误提示 | app-cla-webui `src/i18n/tips/tips-zh.js:17-19`："Token 无效/已过期，请重新登录" |

## 根因时序

```mermaid
sequenceDiagram
    participant JS as JS线程(axios拦截器)
    participant NS as 浏览器网络栈
    participant S as 服务端
    JS->>NS: 请求A发出(cookie=T2)
    S-->>NS: 响应A: Set-Cookie(T3,C3)
    NS->>NS: cookie jar 更新为 T3 ★
    JS->>JS: 请求B拦截器读 document.cookie → C2(旧) ★★
    JS->>NS: 请求B send()
    NS->>NS: 附加 cookie=T3(新)
    NS->>S: 请求B: header=C2 + cookie=T3 错配对!
    S-->>JS: 401 unknown_token → 弹"Token无效请重新登录"
```

关键点：

- `Token` 头：JS 线程读 `document.cookie`（时刻 t1）
- `access_token` cookie：网络进程构建请求时读 cookie jar（时刻 t2 > t1，中间隔跨进程 IPC）
- t1~t2 间隙内若任何并发请求的响应完成 Set-Cookie 应用（登录后首屏 2~3 个并发请求各自响应都会换 cookie），即产生 `(T新, C旧)` 错配对
- Firefox/Safari 的 `document.cookie` 是渲染进程副本，与网络进程 cookie jar 异步同步，窗口更宽
- 60s 宽限（`Expire(key, 60s)`）只能救"整对旧 token 重放"，救不了错配对——csrf 只存在于对应 token 的记录里

**触发条件**：毫秒级窗口 + 恰好有响应插入 → 偶发低频，完全吻合症状。

**重试即好的原因**：重新登录生成全新 cookie 对，配对恢复一致。

## 验证方法

1. 服务端日志：查该时段 Warn 级 `api failed` 记录（`controllers/response.go:64`），确认 `err_code: unknown_token`
2. 抓包核对失败请求的 `Token` 头与 `access_token` cookie 是否来自不同轮换批次
3. 复现：登录后首屏页面（ManagerList 等）连续刷新多次，观察偶发 401

## 修复建议

### 后端治本（推荐）：惰性轮换

改 `ValidateAndRefresh` 为仅当 token 剩余有效期低于阈值时才轮换，否则原样返回旧 token：

```go
// 仅当token剩余有效期 < 阈值(如10min)时才轮换，否则原样返回旧token
if token.Expiry-util.Now() > rotateThreshold {
    return old, token.Payload, nil // 不轮换，不下发新cookie
}
```

并发请求共享同一 token，错配对无从产生。同时 `Add` 补上 `SetWithExpiry(key, v, AccessTokenExpiry)` 解决 token 永驻 Redis 的泄漏。

### 前端治标（可立即上）

`http.js` 响应拦截器对 `cla.unknown_token` 且为幂等 GET 请求时，重读 cookie 静默重试一次，失败才弹重新登录。

## 附带发现的设计缺陷（建议一并修复）

| 问题 | 位置 | 影响 |
|------|------|------|
| `Add` 的 Redis SET 无 TTL | `accesstokenimpl/impl.go:32` | 未再使用的 token 永驻 Redis（内存泄漏） |
| `Delete` = `Expire(60s)` | `accesstokenimpl/impl.go:55` | 登出后 token 仍有效 60 秒（安全隐患） |
| Cookie 1800s < token 3600s | `controllers/config.go:57` | 空闲 30 分钟后 cookie 先消失（`missing_token`） |
| 403/校验失败时新 cookie 已下发 | `access_controller.go:118` | `setToken` 在 `verify` 之前执行 |

## 相关文件索引

**后端（app-cla-server）：**
- `controllers/token.go` — token 创建/获取/cookie 设置
- `controllers/access_controller.go` — 请求 token 校验与轮换触发
- `signing/domain/accesstokenservice/service.go` — ValidateAndRefresh 轮换逻辑
- `signing/infrastructure/accesstokenimpl/impl.go` — Redis 存取实现（Add 无 TTL、Delete 为 Expire）
- `common/infrastructure/redisdb/dao.go` — Redis Set/Get/Expire

**前端（app-cla-webui）：**
- `src/util/http.js`、`src/util/_axios.js` — axios 封装与 csrf cookie 现读
- `src/views/CorporationManagerLogin.vue` — 登录流程（登录→getCorpManagerInfo→跳转）
- `src/views/ManagerList.vue`、`src/views/EmployeeList.vue`、`src/views/LinkedRepo.vue` — 登录后首屏并发请求
- `src/util/util.js` — catchErr 错误码到弹窗文案映射
