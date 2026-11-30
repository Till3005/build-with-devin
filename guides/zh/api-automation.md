# 指南 22 — 用 API 自动化 Devin

**目标：** 从代码里创建、驱动、观察 Devin 会话——开通一个最小权限的 service user、调 v3 REST API、管理组织知识、排程周期会话。
**级别：** 中级 · **时间：** ~40 分钟到第一个脚本化会话
**来源：** [API reference](https://docs.devin.ai/api-reference/overview) + [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) + [Common flows](https://docs.devin.ai/api-reference/common-flows) · 官方文档核验于 2026-11-30

> **证据状态：** 基于官方文档的来源支撑操作指南。下文每个 endpoint 都引自 v3 API 参考；运行成本即套餐的常规会话 ACU。

## 什么时候用

调用方是*系统*而不是人时用 API：

- **舰队自动化**——内置集成覆盖不到的事件，用调度器或队列开会话（指南 6 讲内置触发器；API 覆盖其余一切）。
- **外部编排**——你自己的工具决定跑什么、何时跑、用什么 prompt，Devin 只做执行层（V2EX 那位「Devin 管三个 CLI」的反向版）。
- **资源即代码**——知识、automation、密钥用脚本在组织间下发，而不是 UI 里逐个点。
- **会话分析**——把会话状态、消息、附件拉进你自己的仪表盘。

如果 automation（指南 6）或 Bot（指南 1–4）已覆盖这个触发器就**别**用 API——它是兜底层，而且它开的每个会话都按手动会话正常计费。

## 心智模型

```text
service user（API 身份，Member 角色）
        ↓
cog_ API key  +  org id
        ↓
v3 REST 调用  →  sessions / messages / knowledge / automations
        ↓
会话与 UI 手动开的完全一样——同样的 ACU、同样的工作区
```

service user 是带 API key 的非人类组织成员。它开的会话和别人一样出现在组织里；除非你以真实用户身份开（仅 Admin），否则归属默认是 service user。

## 第 1 步 — 开通最小权限 service user

**Settings → Devin API → Service users**：

1. **Provision service user**，起个见名知意的名字（`ci-pipeline`、`monitoring-bot`）。
2. 选角色——没有逐项权限勾选，只有角色：
   - **Member**——创建/管理会话和大部分组织资源（知识、密钥）。*几乎所有场景用它。*
   - **Admin**——加组织设置、成员管理和 `ImpersonateOrgSessions`。只有必须管设置或要把会话归到真人名下时才用。
3. **Expiration** 默认 30 天（可选 7 / 90 / Never，视账号而定）。有效期越短，key 泄露后可被利用的窗口越小——选 30 或 90 天并在日历上记轮换。

`cog_…` key 立刻复制——只显示一次。存进环境变量或密钥管理器，永远不进 repo。

## 第 2 步 — 第一个会话

```bash
export DEVIN_API_KEY="cog_your_key_here"
export DEVIN_ORG_ID="your_org_id"   # Settings → Devin API 页面顶部

curl -X POST "https://api.devin.ai/v3/organizations/$DEVIN_ORG_ID/sessions" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Create a simple Python script that prints Hello World"}'
```

响应里带 `session_id` 和可直接在 web app 打开的 `url`——这是个真实的、可见的、正常计费的会话。

```bash
# 继续驱动它
curl -X POST ".../sessions/$SESSION_ID/messages" \
  -H "Authorization: Bearer $DEVIN_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"message": "Please also add unit tests"}'
```

## 第 3 步 — 轮询与取回产物

轮询 `GET .../sessions/$SESSION_ID` 直到 `status` 变成 `exit`、`error` 或 `suspended`。取产出文件：先 `GET .../sessions/$SESSION_ID/attachments` 列清单，再逐个走附件下载 endpoint——它返回 `307` 跳转到短时效 URL：

```bash
curl -L ".../organizations/$DEVIN_ORG_ID/attachments/$ATTACHMENT_ID/$ENCODED_NAME" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -o "$ATTACHMENT_NAME"
```

附件列表里的 `url` 字段是 *web app* 地址——要浏览器登录态，不认 API key。下载 endpoint 才是脚本通道。

## 第 4 步 — 知识与上下文即代码

```bash
curl -X POST ".../organizations/$DEVIN_ORG_ID/knowledge/notes" \
  -H "Authorization: Bearer $DEVIN_API_KEY" -H "Content-Type: application/json" \
  -d '{"name": "Coding standards", "trigger": "When writing code",
       "body": "Use TypeScript strict mode. Run lint before committing."}'
```

note 支持增删改查——当基础设施对待：在 repo 里版本化，用 CI 下发。舰队保持各组织规范一致就靠这个，而不是手工改每个组织。

## 第 5 步 — 用 automations 排周期会话

API 里的 cron 走 **automations** endpoint，`schedule:recurring` 触发器接受 iCalendar `RRULE`（按 UTC 求值）：

```bash
# 工作日 13:00 UTC ≈ 美东夏令时 9 AM
'{"trigger": "schedule:recurring", "rrule": "FREQ=WEEKLY;BYDAY=MO,TU,WE,TH,FR;BYHOUR=13;BYMINUTE=0", ...}'
```

需要 `ManageOrgAutomations` 权限（Member 没有——这个要 Admin 或企业自定义角色）。

## 已弃用面——别在上面建东西

| Endpoint | 状态 | 改用 |
| --- | --- | --- |
| `POST /playbooks` | 2026-10-24 后创建且无 playbook 的账号返回 `410`；写入迁移到 Skills | [Skills](skills-and-plugins.md) |
| `POST /schedules` | 2026-09-24 起迁移过的组织返回 `403` | `/automations` + `schedule:recurring` |
| 附件 `url` 字段 | 要 web app 登录态 | `GET /attachments/{id}/{name}` 下载 endpoint |

## 会话归属

API 创建的会话属于 service user——不会出现在你个人的会话列表里。要以真人身份运行，在创建 body 里加 `"create_as_user_id": "user_…"`；需要 Admin 角色的 `ImpersonateOrgSessions` 权限。审计提示：代开的会话仍可追溯到创建它的 service user。

## SDK 替代方案

TypeScript 优先用官方 **`@cognition-ai/sdk`**（beta）：一个 `createDevin` 会话 API 同时驱动云端和本地 CLI 会话，外加类型化的 `devin.api` REST 客户端——类型和重试开箱即有，不用手写 fetch。还有 Cloudflare Agents、AI SDK 的配套包。本指南的 REST 层就是 SDK 封装的东西；两层都该懂。

## 验证

- [ ] service user 已建，角色 **Member**，有效期 ≤90 天
- [ ] `GET /v3/self` 返回你的 service user 身份
- [ ] 脚本创建的会话出现在组织会话列表且能查到 `status`
- [ ] 后续 API 消息落在同一会话里（web app 可见）
- [ ] 附件通过 `307` endpoint 下载成功，而不是 `url` 字段
- [ ] `cog_` key 在密钥管理器里，不在 repo 或 CI 日志里

## 坑

- **默认上 Admin。** Member 已覆盖会话+知识+密钥。Admin 多出组织设置和身份代开——key 泄露时爆炸半径大得多。
- **忘记有效期。** key 默认 30 天静默失效；不记轮换的生产 cron 会在某个周二随机挂掉。
- **用附件 `url` 下载。** API key 走那条 URL 会 401/跳登录——只有下载 endpoint 能无头工作。
- **在 `/playbooks` 或 `/schedules` 上搭东西。** 两个都是弃用面，现代组织上返回 `410`/`403`。
- **期待会话进自己的列表。** 会话属于 service user；要让人看到是自己的会话，用 `create_as_user_id`（Admin）。
- **把 API 当免费编排。** 它开的每个会话都是套餐里的完整会话——写坏的 retry 循环会无人值守地烧光周额度。

## 知识检查

1. 为什么 CI 的 service user 选 Member 不选 Admin？*（Member 已能建会话和管资源——Admin 多出组织设置和身份代开，key 泄露时危害大得多而 CI 完全用不到。）*
2. cron 跑了一个月突然全 401。第一嫌疑？*（service user key 过期——默认就 30 天。）*
3. 为什么拿 API key 下载 `attachment.url` 会失败？*（那个 URL 要 web app 会话态，不认 Bearer——脚本该走 `GET /attachments/{id}/{name}`，它 307 到签名 URL。）*
4. 什么时候 API 是错误工具？*（有内置触发器可用时——automation 和 Bot 已覆盖定时、Slack/GitHub/Linear 事件和持续 ownership；API 是给其余场景的。）*

## 来源

- [Teams quick start](https://docs.devin.ai/api-reference/getting-started/teams-quickstart) — service user、角色、第一个会话
- [Common flows](https://docs.devin.ai/api-reference/common-flows) — auth → session → attachments → knowledge → automations 全流程含 Python
- [API overview](https://docs.devin.ai/api-reference/overview) — 会话归属与 `create_as_user_id`
- [Automations endpoint](https://docs.devin.ai/api-reference/v3/automations/post-organizations-automations) — `schedule:recurring` 与 RRULE 语义
- [API release notes](https://docs.devin.ai/api-reference/release-notes) — `/schedules`、`/playbooks` 弃用时间
- [@cognition-ai/sdk](https://docs.devin.ai/sdk) — 官方 TypeScript SDK（beta），封装以上全部

## 变更记录

- 2026-11-30 — 依据官方 v3 API 文档初版。独立复现证据待补；curl 路径均逐字引自文档。
