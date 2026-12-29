# Turnstile 与 Twikoo 运维说明

> 核查日期：2026-12-29
>
> 适用基线：`twikoo-netlify` 与 Twikoo 客户端/服务端 `2.0.23`
>
> 上游固定版本：tag `2.0.23`，commit
> `df3051b38b6938a15ccb01cc1d1fb85ca702846e`

本文记录当前评论系统的 Turnstile 集成、故障判断和安全边界。它是长期运维说明，
不是 Cloudflare 或 Twikoo 的完整文档，也不保存生产密钥、管理凭据、数据库连接串或
评论数据。

## 1. 适用范围与版本快照

- 静态博客：GitHub Pages，正式站点为
  `https://kagaranakaki.top/`。
- 评论前端：博客静态资源中 vendored 的 Twikoo `2.0.23`。
- Netlify 适配器：`twikoo-netlify@2.0.23`，入口为
  `netlify/functions/twikoo.mjs`。
- 共享服务端业务逻辑：`@twikoojs/common@2.0.23`。
- 生产函数基线：Modern Netlify Functions，Node 24。
- 数据库：Twikoo 使用其配置的 MongoDB；本文不记录连接信息。

2026-12-18 升级前（2.0.19）的只读公开配置检查确认：`CAPTCHA_PROVIDER` 为 `Turnstile`，公开配置
包含 Site Key，且不包含 Secret。Managed widget、未启用 pre-clearance、widget 名称和
Dashboard 中的完整 hostname 列表来自现有生产快照；公开 API 无法独立证明这些字段。

2026-12-29 复核 `2.0.20 → 2.0.23` 上游差异：`TkSubmit.vue`、`spam.ts`、`http.ts`、`config.ts`、`mongo.ts` 与 `server-netlify main.ts` 未变；`comment-submit.ts` 增加了 URL 协议校验与 Cap 单例处理，Turnstile 分发与提交顺序未变。

版本变化后，应重新核对第 12 节列出的上游实现，而不是把本文当作永久行为保证。

## 2. 当前评论系统架构

```text
浏览器（正式博客 kagaranakaki.top）
  └─ 博客静态资源中的 Twikoo 2.0.23 客户端
       ├─ 从 challenges.cloudflare.com 加载 Turnstile 脚本并渲染 widget
       └─ POST COMMENT_SUBMIT
            └─ https://cybltwicom.netlify.app/.netlify/functions/twikoo
                 └─ twikoo-netlify 2.0.23
                      └─ @twikoojs/common 2.0.23
                           ├─ 请求 Cloudflare Siteverify
                           ├─ 读取 Twikoo 配置与评论数据库
                           └─ 异步派发垃圾检测和通知
```

博客自有适配层只负责选择公开 endpoint、加载固定版本客户端、传递评论容器与路径。
Turnstile 的浏览器交互和 Siteverify 验证均由 Twikoo 上游实现，博客没有另写验证码
provider。

## 3. Twikoo 原生 Turnstile 集成流程

Twikoo 2.0.23 的实际流程如下：

1. 客户端读取公开配置中的 `CAPTCHA_PROVIDER=Turnstile` 与
   `TURNSTILE_SITE_KEY`。Site Key 是公开标识，不是服务端密钥。
2. 评论组件挂载时预加载
   `https://challenges.cloudflare.com/turnstile/v0/api.js?render=explicit`。
   此时不会立即渲染 widget。
3. 用户点击发送后，客户端调用 `turnstile.render()`，传入 Site Key，并注册成功、
   错误、过期和交互超时四类回调。
4. 成功回调取得 `turnstileToken`，随后通过 `COMMENT_SUBMIT` 发给评论后端。
5. 服务端先做请求字段校验和评论频率限制，再使用已读取的 Turnstile 配置调用
   Siteverify。
6. Siteverify 成功后，服务端继续长度/屏蔽词预检、Markdown 处理和数据库写入，再把
   垃圾检测与通知作为 `POST_SUBMIT` 后置任务派发。

因此，“页面初次加载时没有可见验证按钮”是 Twikoo 当前设计的一部分；Managed 模式
在事后也可能由 Cloudflare 自动完成无交互验证。是否出现勾选框取决于 Cloudflare 的
风险评估，不能把“没有勾选框”单独判定为故障。

## 4. Site Key 与 Secret Key 的安全边界

- `TURNSTILE_SITE_KEY` 会下发到浏览器，属于公开配置。
- `TURNSTILE_SECRET_KEY` 只用于服务端 Siteverify，绝不能写入博客资源、浏览器日志、
  公开文档或 PR。
- Twikoo 2.0.23 通过 `database.getConfig()` 读取完整配置，并用
  `saveConfig()` 从登录后的管理界面写回。MongoDB 适配器读取 `config` 集合。
- Turnstile 的两个字段没有独立的 `process.env` 覆盖路径。不要误以为 Secret 自动来自
  Netlify 环境变量；当前实现依赖 Twikoo 管理员会话与 MongoDB 权限控制。
  数据库静态加密、备份加密和访问审计属于部署层控制，本文未验证当前生产是否启用。
- 公开 `GET_CONFIG` 只应返回 Site Key，不返回 Secret；管理员配置接口才返回完整字段。
- 文档只使用 `YOUR_SITE_KEY`、`YOUR_SECRET_KEY` 等占位符。实际 widget 名称、完整
  Dashboard 配置和密钥轮换记录留在私人运维归档。

## 5. 实际 Siteverify 实现与缺口

Twikoo 2.0.23 向
`https://challenges.cloudflare.com/turnstile/v0/siteverify` 发送
`secret`、`response` 和 `remoteip`，然后只判断响应中的 `success`。

| 检查项 | Twikoo 2.0.23 实际行为 | 结论 |
| --- | --- | --- |
| 服务端验证 token | 调用 Siteverify | 已实现 |
| 空白或伪造 token | Siteverify 失败后拒绝评论 | 失败关闭 |
| 网络错误、非 2xx | 抛出错误，阻止评论写入 | 失败关闭 |
| 显式请求超时 | `httpPost()` 调用未传 `timeout` | 未实现；最终受平台超时约束 |
| `hostname` 二次核对 | 丢弃响应的 `hostname` | 未实现 |
| `action` 二次核对 | 客户端未设置 action，服务端也不核对 | 未实现 |
| `error-codes` 诊断 | 丢弃，只返回通用验证码错误 | 可观测性不足 |
| `idempotency_key` | 未发送，也未实现自动重试 | 无幂等重试 |
| 并发/近时重放 | 依赖 Cloudflare 的最终一致性说明 | 不能自行宣称严格原子单次使用 |

Cloudflare 的 token 有效期为 300 秒，设计目标为单次验证。云端共享状态传播需要时间，
官方说明延迟五秒以上的重复验证目标至少 99% 被拒绝；近距离并发请求仍可能在传播完成
前成功。应用不能把“单次使用”误解为本地必须具备跨区域原子锁。

缺少 `hostname`/`action` 检查不表示当前系统没有验证 token。它是相对 Cloudflare
推荐做法的纵深防御缺口；在当前单一正式 widget、未设置 action 的前提下，不应把它
夸大成已证实可利用的验证码绕过。若未来多个站点共享同一 widget，或需要区分评论与
其他表单，应优先在隔离环境验证后再决定是否向上游提出 action 支持。

## 6. Hostname 与 action 的配置原则

Cloudflare Hostname Management 控制哪些主机可以加载并运行 widget。添加根域会同时
授权其子域，因此应尽可能使用实际需要的最窄主机名；本博客当前正式页面使用
`kagaranakaki.top`。

各地址的职责应分开判断：

| 地址 | 实际职责 | 是否作为 Turnstile widget hostname |
| --- | --- | --- |
| `kagaranakaki.top` | 正式博客与评论组件所在页面 | 需要 |
| `cyberl-ty02.github.io` | GitHub Pages 原始地址，当前 301 到正式域名 | 通常不需要 |
| `cybltwicom.netlify.app` | Netlify 评论函数与 API | 不需要；它不渲染博客 widget |
| `127.0.0.1:8081` | 博客允许的隔离 Twikoo 后端 endpoint | 仅测试时按隔离方案处理 |
| `localhost:8081` | 不是博客允许的 Twikoo endpoint 拼写 | 不应为 API endpoint 添加 |

本地开发与自动化应使用独立测试 widget，或使用 Cloudflare 官方的成对 dummy Site Key
与 dummy Secret。不要把生产 Site Key 允许到 `localhost`/`127.0.0.1` 来换取自动测试。
“评论 API endpoint 的主机名”和“浏览器渲染 widget 的 hostname”是两个不同边界。

`action` 目前未设置。官方 action 可用于区分表单类型并在 Siteverify 后校验；启用它
需要同时修改 Twikoo 客户端 render 参数和服务端验证逻辑。当前上游没有提供该配置，
不应只在博客适配层伪造结果。

当前生产快照为 Managed widget，且未启用 pre-clearance。该模式由 Cloudflare 在无
交互与勾选框挑战之间自动选择。管理域名列表、widget 名称与完整模式仍需在 Dashboard
只读核对；公开 API 无法证明这些 Dashboard 字段。

## 7. 客户端错误码与排障

主要客户端错误码如下：

| 错误码 | 含义 | 常见处理 |
| --- | --- | --- |
| `110100` / `110110` / `400020` | Site Key 无效或找不到 | 核对 Dashboard 与部署配置 |
| `110200` | 当前域名未授权 | 核对 Hostname Management |
| `110600` | 挑战超时 | 检查设备时钟、网络，重新加载 |
| `110620` | 交互超时 | 重新渲染或重置 widget |
| `200100` | 时钟或代理缓存问题 | 检查系统时间、代理与缓存 |
| `200500` | iframe 加载失败 | 检查 `challenges.cloudflare.com` 是否被拦截 |
| `300*` / `600*` | 通用挑战失败 | 重试；结合网络与风险信号调查 |
| `400021` | Site Key 区域与脚本区域不匹配 | 中国大陆 region 使用对应域名 |
| `400070` | Site Key 已禁用 | 检查 Cloudflare Dashboard 状态 |

不要反复用生产密钥触发真实挑战做自动健康检查。自动化测试使用官方测试密钥；生产
提交由人工在明确授权下执行。

## 8. Challenge outcome 与 Token validation

- **Challenge outcome** 统计挑战是否被发放、解决、放弃或失败，并显示 interactive、
  non-interactive 和 pre-clearance 等解决方式。它说明 Turnstile 在浏览器侧的表现。
- **Token validation** 统计服务端 Siteverify 请求及 `success:true/false`。它反映
  token 是否被后端接受。
- Solve rate 低可能是机器人活动、网络故障、配置错误或用户体验问题，不能单独证明
  评论后端不可用。
- Siteverify 失败但 challenge solved 高，可能表示 token 过期、重复使用、Secret
  不匹配、后端网络或服务器验证实现问题。

判断故障时必须组合 Page/Widget 错误、Siteverify 指标、Twikoo 函数日志和多网络人工
复测，不能用单个 Dashboard 百分比下结论。

## 9. 生产故障判断流程

1. 用浏览器开发者工具确认 Turnstile 脚本、iframe 和评论 endpoint 是否可达。
2. 以只读 `GET_CONFIG` 确认 `CAPTCHA_PROVIDER=Turnstile` 且公开 Site Key 存在；
   不要把 Site Key 复制到问题报告。
3. 确认博客加载的是固定 Twikoo 版本，Netlify 函数也返回预期版本。
4. 区分“Managed 无交互成功”和“脚本未加载”。前者没有可见勾选框也可正常提交，
   后者通常伴随网络错误、长时间等待或 `200500`。
5. 在隔离环境分别测试 dummy success/failure；生产密钥不用于自动挑战。
6. 若所有访客失败，检查 Cloudflare 状态、域名授权、Site Key/Secret 配对与函数日志；
   若只有部分设备失败，优先检查地区网络、代理、时钟、浏览器拦截。
7. 确认问题前，不在生产数据库写入测试评论，也不随意轮换 Secret。

Twikoo 2.0.23 当前会把不同 Siteverify 错误折叠成通用验证码失败消息。若用户反馈只
有“验证码检测失败”，还需要结合 Netlify/Cloudflare 时间窗和隔离复现判断原因。

## 10. 自动化测试与真实人工验收

可稳定自动化的范围：

- Build、TypeScript、单元测试和静态检查。
- Siteverify 调用函数的成功、失败与网络错误分支。
- 在内存数据库或隔离测试库中挂载评论组件、验证 DOM、PJAX 和响应式布局。
- 使用匹配的官方 dummy Site Key/Secret 测试 token 成功和失败。

官方 dummy 成功响应固定返回 `example.com`，且没有 action/cdata。因此不能只用 dummy
组合证明自定义 hostname/action 校验。真实 widget mode、域名列表、Secret 配对、真实
token 过期/重复与地区网络仍需单独验收。

公开博客的生产只读检查只能证明页面、配置和 widget 挂载。生产评论写入属于另一项
人工验收，必须得到当次授权。

## 11. Secret 安全轮换

Cloudflare Dashboard 支持 secret rotation；轮换过程持续约两小时，期间旧、新 Secret
均可验证。实际步骤：

1. 在私人变更记录中说明原因、时间窗、负责人和回滚判断，不记录 Secret 内容。
2. 在 Cloudflare Dashboard 发起轮换，取得新 Secret，并通过受控渠道更新 Twikoo 管理
   配置。Twikoo 2.0.23 的该字段保存在数据库配置中。
3. 在两小时过渡窗口内使用隔离测试和少量人工页面验收确认新 Secret 工作。
4. 观察 Siteverify 失败率、Netlify 错误与评论提交入口。
5. 完成后撤销不再需要的临时访问，清理本地临时材料；不要提交密钥、截图或浏览器
   profile。

若怀疑 Secret 泄露，应立即限制管理员和数据库访问、评估 Cloudflare 侧的禁用/轮换
操作，并保留最小必要审计记录。轮换、管理员会话变更、生产评论写入和数据库操作都
需要单独授权；本文不提供自动化执行。

## 12. 上游更新后的重新核查事项

升级 Twikoo 客户端或 `twikoo-netlify` 后，至少重新核对：

1. `TkSubmit.vue` 的脚本加载、render 参数和四类回调。
2. Siteverify 是否仍发送 `remoteip`，是否新增 timeout、idempotency、hostname/action
   校验。
3. `comment-submit` 中限流、CAPTCHA、预检、写库和 POST_SUBMIT 的执行顺序。
4. 公开配置是否仍只暴露 Site Key，完整 Secret 是否只在管理员路径。
5. 客户端与管理界面的 provider 白名单、翻译和旧配置推断逻辑。
6. Netlify 薄适配器是否仍委托 `@twikoojs/common`，以及 Modern Functions 入口是否
   保持兼容。
7. 以 dummy keys 重跑成功/失败分支；再在用户明确授权的隔离环境检查真实模式。

已知的上游健壮性风险也应随版本复查：

- 客户端预加载脚本的 Promise 若被拒绝，`getTurnstileToken()` 没有把该拒绝转交给外层
  Promise，脚本被拦截时可能一直等待。
- 成功回调会移除 widget，但错误、过期、超时回调以及组件卸载没有同样
  `turnstile.remove(widgetId)` 清理。
- Siteverify 没有显式超时，网络挂起只能依赖平台最终终止。
- Siteverify 的 `error-codes`、`hostname` 与 `action` 未用于诊断或二次校验。

这些问题需要上游修复或经独立评审的兼容补丁；当前站点不维护 Turnstile 私有 fork。

## 13. 官方资料与固定版本源码

固定版本源码：

- [Twikoo 2.0.23 tag](https://github.com/twikoojs/twikoo/tree/2.0.23)
- [TkSubmit.vue：Turnstile 加载、render 与回调](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/client/src/components/TkSubmit.vue#L389-L429)
- [comment-submit.ts：CAPTCHA 分发与提交顺序](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-common/src/handlers/comment-submit.ts#L138-L203)
- [spam.ts：Twikoo Siteverify 实现](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-common/src/services/spam.ts#L93-L113)
- [http.ts：未传入 timeout 时的 fetch 行为](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-common/src/utils/http.ts#L78-L112)
- [config.ts：公开 Site Key 与管理员配置白名单](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-common/src/services/config.ts#L18-L102)
- [mongo.ts：数据库 `config` 集合的读写](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-common/src/database/mongo.ts#L255-L266)
- [server-netlify main.ts：Netlify 薄适配器](https://github.com/twikoojs/twikoo/blob/df3051b38b6938a15ccb01cc1d1fb85ca702846e/packages/server-netlify/src/main.ts#L95-L174)
- [Cyberl Blog 的 Twikoo 适配层](https://github.com/Cyberl-ty02/cyberl-ty02.github.io/blob/13b94b67004de43338adf387f3858b5adf23603b/frontend/twikoo.ts#L255-L310)

Cloudflare 官方文档：

- [服务端验证与 token 生命周期](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/)
- [Widget 配置与回调](https://developers.cloudflare.com/turnstile/get-started/client-side-rendering/widget-configurations/)
- [Hostname Management](https://developers.cloudflare.com/turnstile/additional-configuration/hostname-management/)
- [Managed、Non-Interactive 与 Invisible 模式](https://developers.cloudflare.com/turnstile/concepts/widget/)
- [测试 Site Key 和 Secret Key](https://developers.cloudflare.com/turnstile/troubleshooting/testing/)
- [客户端错误码](https://developers.cloudflare.com/turnstile/troubleshooting/client-side-errors/error-codes/)
- [Secret Key 轮换](https://developers.cloudflare.com/turnstile/troubleshooting/rotate-secret-key/)
- [Token validation analytics](https://developers.cloudflare.com/turnstile/turnstile-analytics/token-validation/)
- [Challenge outcome analytics](https://developers.cloudflare.com/turnstile/turnstile-analytics/challenge-outcomes/)
- [Turnstile in China](https://developers.cloudflare.com/turnstile/get-started/turnstile-in-china/)
