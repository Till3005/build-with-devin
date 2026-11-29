# 指南 7 — 企业级铺开模式

**目标：** 用已经产出公开数字的部署形态，把 Devin 铺到组织规模——不是试验，是已验证的打法。
**级别：** 中级（写给工程负责人）
**来源：** 已公开客户案例，[devin.ai/customers](https://devin.ai/customers)

六种部署形态，蒸馏自公布了结果的公司。成功的铺开大多用其中两三种，不是六种全上。

## 形态 1 — 遗留迁移引擎（Nubank、Comarch）

| | |
| --- | --- |
| 部署 | Nubank：数百万行、8 年 ETL 单体 → 子模块。Comarch：20 年、千万行 ERP 重建。Odyssey Logistics（Cognizant）：Access/VBA TMS → 云原生，**净成本节省 37%** |
| 结果 | 工程效率 8–12×、成本节省 20×（Nubank） |
| 机制 | 在*你的*代码库上 fine-tune Devin（Nubank 把 ~40 分钟/任务压到 ~10），然后把迁移当持续项目交给它——可追踪的小 PR，不是重写 |

**怎么抄：** 挑一个有边界的遗留系统；fine-tune 或用 playbook 教；跑 Migration Engineer 式循环——一次大迁移切成带进度面的小 PR。胜利是复利的：每个迁完的模块都让下一个 session 更聪明。

## 形态 2 — 主作者仓库（EBANX、Gumroad、Finch）

| | |
| --- | --- |
| 部署 | EBANX：**92% 已合并 PR 由 Devin 写**。Gumroad：Devin 是 repo **第一贡献者**（1,500+ PR）。Finch：3,000 PR，省 ~20 工程师月。Gamma：~10 agent 舰队 + 3 名工程师重建 PowerPoint 导入——**3,500+ merges**，工作量按 5–10 工程师×一年估算 |
| 机制 | Devin 在这些 repo 上不是助手——是默认作者。人类评审和指挥 |

**怎么抄：** 挑一个高吞吐 repo；ticket 默认路由给 Devin 会话；人类评审。要盯的指标是 authored-PR 占比——超过 ~50% 你就在这个形态里了；低于它，你还在试点期。

## 形态 3 — 常驻一线响应（Modal、Reducto、AngelList）

| | |
| --- | --- |
| 部署 | Modal：**80% 事故在工程师打开 thread 前已被调查**。Reducto：Devin Oncall 是一线；工程师几乎不再被 page。AngelList：Devin 在人工前定位 70% 事故根因 |
| 机制 | PagerDuty/Slack 触发 → 会话带日志/repo 权限调查 → 人醒来前报告已落地 |

**怎么抄：** [Devin Oncall](https://docs.devin.ai) 或 PagerDuty 触发的 automation（第 6 篇，配方：事故 → 调查）。度量"事故预调查占比"——每一点都是换回来的睡眠。

## 形态 4 — 维护舰队（Airbyte、Melius）

| | |
| --- | --- |
| 部署 | Airbyte：维持 **700+ connector** 运转。Melius：~100 PR/天 |
| 机制 | 没人想要的长尾——connector 腐化、依赖漂移、过期 flag——路由给持续吞吐的 Bot/automation |

**怎么抄：** 盘点你的维护积压（工程师躲着走的活）；用 Code Health Engineer / Code Reaper 式官方模板 Bot 包起来，按周节奏跑。

## 形态 5 — 全员席位（Wayfair、The Access Group、Citi）

| | |
| --- | --- |
| 部署 | Wayfair：1,600+ 工程师全上。Access Group：Devin 覆盖 250 个产品、2,000+ 工程师 → 产出 5×。Citi：40,000 开发者铺开，技术供应商支出砍 30% |
| 机制 | 不是更多 agent——是*席位*：每个工程师都有 Devin 访问权、共享 playbook、组织级知识 |

**怎么抄：** 公开案例里的铺开顺序高度一致——试点团队 → 量化结果 → playbook/知识标准化 → 席位扩张。跳过知识层是席位铺开卡死的原因：见 [playbooks 篇](playbooks-and-knowledge.md)。

## 形态 6 — 流程闸门（Hamming、Litera、Eight Sleep）

| | |
| --- | --- |
| 部署 | Hamming：Devin 写 25% 代码量。Litera：回归周期缩短 90%。Eight Sleep：交付量 8×。Zeb：NetSuite→Databricks 交付 **4 周 → 2.5 周**；另一家未具名财富 500 能源企业：**8 天 142 个对象** |
| 机制 | Devin 拥有管线的一个阶段——回归测试、QA——而不是整个产品 |

**怎么抄：** 找人力成本最痛的那个管线阶段（回归周期、QA）；指派给 Bot 或 automation；量这个阶段的前后周期时间。

**自托管执行说明。** [Devin Outposts](https://docs.devin.ai/cloud/outposts/overview) 是在自有基础设施上运行会话的独立面。把它当基础设施决策，而不是第七种推广形态：在 Devin 托管 VM 之外，你的 orchestrator 必须执行会话网络策略。

**事故工具更新。** 自 11 月 25 日起，[Incident.io](https://docs.devin.ai/release-notes/2026) 可以从告警/事故触发 automations 和 Devin Oncall responders，也能从 Incident.io 的 Slack 频道启动 Oncall incidents，并支持跨组织路由。把集成当管道——rollout 形状仍然是“一线响应 + 可度量的预调查率”。

**快照卫生。** 自 11 月 25 日起，仓库级 blueprints 支持 [`clone.filter`](https://docs.devin.ai/onboard-devin/environment/blueprint-reference)（如 `blob:none` 或 `tree:none`），并有 `depth`、tags、submodules、LFS 等 clone 控制。企业规模下，大仓库可用 partial clones 降低 snapshot build 成本——但要验证依赖完整 history、tags、submodule 内容或 LFS 对象的测试、codegen、迁移或发布步骤。

## 案例隐含的反面教材

- **是同事，不是工具。** 数字大的部署都给 Devin 所有权（repo、面、阶段），不是派活——和第 1–5 篇同一个教训。
- **永远试点。** 公开结果共享一个特征：一个*毕了业*的可量化试点。事先定好毕业标准（PR 占比、事故覆盖、节省工时）。
- **没有知识层。** 每个大部署都把规范编码在某处——fine-tune、playbook、bot 指令。没有它，质量随会话漂移。

## 验证

- [ ] 你的 rollout 文档写清楚了一个管线阶段、一个指标、一条毕业标准——在第一个会话之前
- [ ] 第二周检查点：不查任何人，你能说出 Devin 在该阶段的合并 PR 占比吗？

## 常见陷阱

- **把没毕业的 pilot 直接规模化。** 这里每个大数字都来自一个有退出标准的受测 pilot。
- **先买 seat 再想。** 先买席位后定归属阶段等于买架子上灰——正确顺序是 阶段 → pilot → 指标 → 再买 seat。

## 自检

1. 为什么六种部署形态都以「一个归属阶段」为原子？*（每个公开数字都来自有边界可测量的表面——「到处都用」的组织什么都没发出来。）*
2. 什么是毕业标准，为什么要在 pilot 之前定？*（一个指标 + 阈值，把 pilot 翻成生产；没有它，pilot 永远漂移或死于感觉。）*
3. 为什么每个大型部署都出现 knowledge layer？*（规模化的质量一致性需要共享上下文——替代方案是 N 个质量参差的会话。）*

## Sources

- [devin.ai/customers](https://devin.ai/customers) — 引用的全部案例与数字
- [Devin for Databricks Migrations](https://devin.ai/blog/devin-for-databricks-migrations)——Zeb 周期，以及另一起 142 对象能源企业迁移
- [built-with-devin — 企业索引](https://github.com/Till3005/built-with-devin#enterprise-deployments) — 登记表里的已核验案例表
- [Devin for Admins](https://learndevin.com/course/devin-for-admins) — 官方 11 课管理员课程：蓝图层级、密钥态势、ACU 治理、推广分析（课程免费，考试需 Enterprise）
