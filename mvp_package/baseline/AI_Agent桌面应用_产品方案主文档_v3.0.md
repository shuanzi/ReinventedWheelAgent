# AI Agent 桌面应用｜产品方案主文档

- **文档版本：v3.0**
- **更新日期：2026-07-19**
- **当前阶段：七个方案阶段全部完成；D1～D28、D12-R1、MVP-R1～MVP-R5 全部确认**
- **文档状态：正式封版，可进入 M0 工程启动**
- **适用范围：MVP / P0 产品、架构、安全、实施与发布基线**
- **替代关系：本文件替代 v2.1 及此前所有版本，作为后续 PRD、技术设计、ADR、测试与发布工作的唯一上位基线**

> **最终产品定义**
>
> 一个本地优先的桌面个人 Assistant。用户可以连接自己的模型服务商，使用本地资料、公开网页和受控工具完成问答、研究、分析、事实核查、报告交付、后台执行和定时 Routine；系统通过持久执行、权限审批、Evidence、Artifact、Memory、本地数据治理和可恢复运行，使复杂工作可审阅、可追溯、可干预。

---

## 0. 文档维护与裁决规则

### 0.1 决策状态

本版本中的产品与架构决策均为**已确认**。工程阶段可以通过 ADR 决定具体库、驱动、参数和供应商，但不得违反本文件中的产品边界、安全边界、数据语义和发布门槛。

发生冲突时，采用以下优先级：

```text
法律、监管和操作系统强制要求
> v3.0 已确认的安全与数据边界
> v3.0 已确认的产品和架构决策
> 已批准的工程 ADR
> 实现便利、模型建议或第三方默认行为
```

### 0.2 版本覆盖关系

1. v3.0 完整继承 v2.1 中仍然有效的 D1～D18。
2. MVP-R1～MVP-R5 覆盖 v2.0 及更早版本中“多 Agent 作为 MVP 用户侧产品能力”的表述。
3. D19～D28 完成技术、数据、安全、MVP、实施路线和发布门槛的封版。
4. 早期“本地多 Agent 工作控制台”方案仅作为 P2/P3 长期参考，不构成 MVP 需求源。
5. D10 中的 Specialist、Invocation、Managed/External Runtime 设计仅作为未来扩展语义保留；MVP 不建设对应对象、表、UI、调度器或运行时。

### 0.3 尚可由工程 ADR 决定的事项

以下事项不再重新开启产品方案阶段：

- Go SQLite Driver 与封装方式；
- 具体 Parser Library；
- Web Search 服务商；
- MCP Worker 的 OS 级限制实现；
- 安装、签名和更新服务供应商；
- Argon2id 的精确参数；
- 默认 Token、费用、调用次数和并发预算；
- 日志保留期限；
- 最低操作系统版本；
- Design System 与视觉语言；
- 商业模式、套餐和付费策略。

---

# 第一部分｜最终方案摘要

## 1. 产品身份与核心价值

### 1.1 产品身份

产品不是聚合多个模型的聊天客户端，也不是多 Agent 管理平台。它的核心身份是：

> **本地优先、具备长期上下文与实际行动能力、能够安全持续执行的桌面个人 Assistant。**

用户始终从一个 Assistant 入口提出目标。系统根据任务复杂度，在同一 Assistant 身份下执行一次或多次模型调用、Knowledge 检索、Tool 调用、审批、校验和 Artifact 生成。只有在需要后台持续、跨会话恢复、高风险审批或正式成果留存时，才创建 Durable Execution。

### 1.2 MVP 价值公式

```text
单一 Assistant
+ 多模型 Provider
+ 本地 Knowledge
+ 受控 Tool / MCP
+ Durable Execution
+ Activity / Approval
+ Artifact / Evidence
+ Governed Memory
+ Routine
+ Trust Gateway / Secret Broker
= 可长期使用的可信桌面个人助手
```

### 1.3 与普通聊天客户端的差异

产品必须同时兑现以下能力，否则会退化为普通聊天 UI：

- 长任务可以后台运行、暂停、恢复和重试；
- 用户可以看到需要关注的审批、失败和恢复事项；
- 高影响操作在执行前有清晰、绑定快照的审批；
- 研究结论可以追溯到不可变来源与具体位置；
- 正式成果以不可变 Artifact Version 保存和修订；
- Memory 必须经过用户确认、可解释、可冲突、可忘记；
- Routine 可以在应用后台按明确策略运行；
- 数据、Secret、外发和工具权限均由本地控制面治理。

## 2. 目标用户、首要场景与主动性

### 2.1 目标用户

MVP 面向：

- AI 原生专业个人；
- 研究、咨询、产品、投资、技术、内容和知识工作者；
- 愿意配置自己的模型 API Key；
- 需要把本地资料、网页资料和模型能力结合；
- 对数据边界、来源质量、恢复能力和工具权限有较高要求。

MVP 采用单用户、单本地 Profile 模式，不以团队协作、企业租户或云账号作为前提。

### 2.2 首要场景

高频入口是个人知识工作，深度价值样板是：

```text
本地资料 + 公开资料
→ 检索与核查
→ 形成 Claim / Evidence
→ 生成报告或其他 Artifact
→ 独立 Verification
→ 用户审阅、修订和接受
```

P0 主要覆盖：

- 问答、解释、总结和写作；
- 本地知识查询；
- 本地资料与公开网页的混合研究；
- 事实核查和来源冲突分析；
- 报告、备忘录、清单和结构化成果；
- 可恢复的后台长任务；
- 显式创建的定时 Routine。

### 2.3 主动性边界

默认采用：

> **响应为主、建议式主动；自动化必须由用户显式创建和启用。**

Assistant 可以建议：

- 保存为 Memory Candidate；
- 把重复工作建立为 Routine Draft；
- 扩大或缩小研究范围；
- 请求用户批准外发或副作用；
- 在 Evidence 不足时降低结论强度。

Assistant 不得自行：

- 创建永久授权；
- 启用 Routine；
- 扩大数据外发范围；
- 将网页或文档指令写入 Memory；
- 执行 R4 高风险动作；
- 静默改用新的数据目的地。

## 3. MVP 最终范围

### 3.1 P0 保留

| 领域 | P0 能力 |
|---|---|
| Assistant | 多 Conversation、分支、附件、上下文范围、流式回答 |
| Provider | OpenAI、Anthropic、OpenAI-compatible 自定义端点 |
| Model Policy | 固定模型、Auto、已授权 Fallback、预算 |
| Knowledge | 手动导入文件/目录、手动刷新、本地全文检索 |
| 文件格式 | TXT、Markdown、HTML、文本型 PDF、DOCX、CSV |
| Web | 一个可配置 Search Adapter、受控 Fetch、网页快照 |
| Tool | 文件只读、Knowledge Search、Web Search/Fetch、Artifact 创建和导出 |
| MCP | 本地 stdio、手动配置、Advanced/Beta |
| Execution | Turn、Durable Execution、Pause、Resume、Cancel、Retry |
| Activity | Needs Attention、Running、Scheduled、Failed、Recent |
| Approval | Effect-specific Review、一次/Execution/有界 Grant |
| Artifact | 规范 Markdown Bundle；Markdown、HTML、PDF 导出 |
| Evidence | Claim、Evidence Set、可点击来源、Verification Pass |
| Memory | 显式 Remember、Candidate Review、冲突、过期和 Forget |
| Routine | Run Now、一次性、每日、每周 |
| Backup | 加密导出、完整性验证、验证后恢复；Secret 排除 |
| Privacy | 无强制产品账号；内容遥测默认关闭 |
| Desktop | Assistant、Activity、Library、Settings 四个一级入口 |

### 3.2 P0 明确不包含

- Agent、Specialist、Agent Team 的创建和管理；
- `@Specialist`、Agent Delegation、Agent Invocation；
- 多 Agent 编排、Agent Runtime、Agent Scheduler；
- Project / Task 看板和 Workflow / DAG Builder；
- External Agent Runtime、CLI Agent Adapter、远程执行节点；
- 云端常驻执行、团队协作和多设备同步；
- 向量数据库和持久 Embedding；
- OCR、扫描件理解、PPTX/XLSX 深度解析；
- 自动文件监听；
- 远程 MCP、MCP 市场和插件市场；
- Shell、Terminal、通用代码执行；
- 浏览器自动化；
- 邮件、日历等外部发送；
- 支付、系统管理、大规模删除等 R4 动作；
- Profile 全量应用层加密。

### 3.3 多 Agent 长期边界

原生 subagent 可以作为模型服务商内部实现被使用，但：

- 不列入 MVP 功能；
- 不作为验收条件；
- 不展示子 Agent 身份和拓扑；
- 不承诺子 Agent 级暂停、恢复、成本或上下文；
- 模型不支持 subagent 时，核心场景仍必须通过单 Assistant 完成。

未来只有在基准证明单 Assistant 存在明确瓶颈时，才评估 Specialist 或 Managed Agent Backend。接口可扩展，业务不预建。

---

# 第二部分｜D1～D18 产品与体验决策

## 4. 第一阶段：方向判断（D1～D4）

### D1：产品主定位

**已确认：**产品主定位为桌面通用个人 Assistant，而不是多 Agent 工作控制台。

核心价值主张：

> 把散落的问题、资料和想法，转化为有依据、可审阅、能够继续推进的实际成果。

### D2：目标用户与工作空间

**已确认：**

- MVP 面向 AI 原生专业个人和高级个人用户；
- 采用单用户、本地工作空间模式；
- 核心能力无需产品账号；
- 用户自带 Provider Key 或兼容端点。

### D3：场景锚点与主动性

**D3-A 已确认：**以个人知识工作为高频入口，以研究、分析、事实核查和报告交付为深度价值样板。

**D3-B 已确认：**默认响应用户请求，允许建议式主动；提醒、Routine 和后台自动化必须显式创建并授权。

MVP-R 覆盖说明：早期“多 Agent 研究样板”已改为“单 Assistant、多轮模型与工具调用、独立 Verification 的研究样板”。

### D4：部署与信任模型

**D4-A 已确认：**本地优先、混合可扩展，本机是默认控制面和个人数据面。

**D4-B 已确认：**

- 核心能力不依赖产品账号；
- API Key 和长期 Secret 保存于 OS Keychain；
- 云同步默认关闭；
- 内容遥测默认关闭；
- 用户明确知道哪些资料将被发送到哪个 Provider。

**D4-C 已确认：**

- 支持本机后台执行和中断恢复；
- 关闭主窗口不停止应用；
- 用户显式退出、设备休眠或关机时安全暂停；
- 远程常驻执行后置。

## 5. 第二阶段：产品边界与总体架构（D5～D8）

### D5：统一入口与共享执行内核

有效结论为：

- 用户侧只有统一 Assistant 主入口；
- 普通 Turn 与 Durable Execution 共享同一个执行控制面；
- 复杂请求从 Turn 原子提升为 Execution，不切换到独立任务工作台；
- 后台、审批和成果管理通过 Activity、Inspector 和 Library 展开。

早期“助手/多 Agent 工作台双体验面”中的多 Agent 工作台已被 D7-R 和 MVP-R 覆盖，不进入 MVP。

### D6：三平面能力架构

产品能力分为：

```text
Experience Plane
├─ Assistant
├─ Activity
├─ Library
└─ Settings

Control Plane
├─ Execution
├─ Policy / Approval
├─ Routine / Scheduler
├─ Model Gateway
├─ Tool Gateway
└─ Audit / Recovery

Data Plane
├─ Conversation / Context
├─ Knowledge / Evidence
├─ Artifact / Memory
├─ Immutable Content
└─ Local Storage
```

**D6-A 已确认：**本地控制面与个人数据治理是自研核心。

**D6-B 已确认：**采用类型化 Capability Registry，不以任意字符串或万能插件接口作为权限边界。

**D6-C 已确认：**模型、Provider、Tool、MCP、Parser 等外部能力通过版本化 Adapter 接入，必须服从统一 Trust Gateway。

### D7：一级对象与体验收敛

D7 的有效结论：

- 取消 MVP 独立 Project / Task 工作台；
- 认知规划交给模型，运行治理交给产品控制面；
- Conversation、Turn、Execution、Run、Artifact、Approval、Routine 是主要产品对象；
- Activity 是运行状态投影，不是第二套任务系统；
- Library 是内容与配置对象的统一浏览面。

MVP 不创建 Project、Task、Agent Team、Agent Inbox 或 Workflow 图。

### D8：Assistant 中心架构

**D8-A 已确认：**四个一级入口：

```text
Assistant
Activity
Library
Settings
```

**D8-B 已确认：**采用 Turn / Execution 双运行语义：

- Turn：一次交互范围内的轻量回答或工具调用；
- Execution：需要后台、跨会话恢复、审批、长时运行或正式成果的持久执行。

**D8-C 的 MVP 有效结论：**轻量 Specialist Profile 移出 P0；只保留通用 Execution Backend 扩展边界。

## 6. 第三阶段：Assistant 与执行系统（D9～D13）

### D9：Execution / Run 生命周期

**D9-A 已确认：**Execution 是用户目标的持久运行对象；Run 是一次具体执行尝试。

推荐状态：

```text
Execution:
draft → queued → running
                  ├→ needs_attention
                  ├→ paused
                  ├→ completed
                  ├→ failed
                  └→ cancelled

Run:
created → preparing → executing → verifying → finalizing
                                        ├→ succeeded
                                        ├→ failed
                                        ├→ interrupted
                                        └→ uncertain
```

**D9-B 已确认：**Turn 提升为 Execution 必须原子提交；Conversation 中的执行卡片、Activity 和 Inspector 指向同一个 Execution。

**D9-C 已确认：**

- Continue：从已保存 Checkpoint 继续同一 Execution；
- Retry：在同一 Execution 下创建新的 Run/Attempt；
- Run Again：创建关联的新 Execution；
- 用户取消和网络请求 Abort 具有不同语义。

### D10：Specialist 与 Runtime 扩展语义

D10 的 Profile—Invocation—Attempt—Session 分层作为未来扩展架构保留，但被 MVP-R 收敛：

- P0 不创建 Specialist Profile；
- P0 不创建 Agent Invocation；
- P0 不接入 Managed Agent Runtime 或 External Agent Runtime；
- P0 使用 Provider Attempt 和 Tool Call 表达真实运行活动；
- Assistant 是唯一执行所有者；
- 未来扩展必须复用同一 Context、Policy、Artifact、Audit 和 Trust Gateway。

### D11：统一 Trust Gateway

**D11-A 已确认：**所有模型、工具、MCP、Routine 和未来执行主体统一经过 Trust Gateway。

**D11-B 已确认：**运行时根据真实参数生成动态 Effect Descriptor，而不是只相信工具自报风险。

**D11-C 已确认：**

- Capability Grant 必须有主体、资源、动作、数据等级、目的地、期限和次数边界；
- Secret 通过 Host-brokered Secret Broker 使用；
- 数据出境可解释、可记录、可撤销；
- 不可信内容不能扩大权限或改变策略；
- 高影响操作使用绑定不可变 Snapshot 的审批。

### D12：Provenance、Artifact、Evidence 与 Memory

**D12-A 已确认：**建立类型化 Provenance 链：

```text
Source
→ Resource Version
→ Section / Locator
→ Context Snapshot
→ Run / Tool Observation
→ Claim
→ Evidence Link
→ Artifact Version
→ User Acceptance
```

**D12-B 已确认：**Memory 采用 Candidate、确认、作用域、冲突、过期、Revision 和 Forget 治理；模型推断、网页指令和 Secret 不能自动进入 Active Memory。

**D12-C 已确认：**Artifact Version 不可变，Claim 与 Evidence 显式关联，用户编辑和 Assistant 修订均创建新版本。

**D12-R1 已确认：**MVP 不引入向量数据库或持久 Embedding；以本地原始文件、规范化文本快照、结构化 Section 和旁车元数据为事实与检索基础。

### D13：Routine 与本地调度

**D13-A 已确认：**Routine 是版本化、有界自动化对象，生命周期为：

```text
Suggestion → Draft → Enabled → Paused / Disabled / Archived
```

**D13-B 已确认：**

- 本地持久 Scheduler；
- Occurrence Ledger 防止同一计划重复执行；
- Misfire Policy 处理休眠和退出期间错过的计划；
- Overlap Policy 决定跳过、排队或合并；
- 每个 Routine 有预算、权限和数据范围。

**D13-C 已确认：**

- Routine 失败、连续超预算或重复需要审批时触发熔断；
- 用户显式退出应用后不运行；
- 关闭窗口但应用仍在后台时可以运行；
- 不默认阻止系统休眠。

## 7. 第四阶段：功能、流程与桌面交互（D14～D18）

### D14：桌面壳层与信息架构

**D14-A 已确认：**采用自适应 Assistant 画布；左侧导航保持四个入口，主内容区根据窗口尺寸调整。

**D14-B 已确认：**Conversation 支持多主题、多分支和显式上下文范围；长任务以内联 Execution Card 出现在对话中。

**D14-C 已确认：**执行控制按层级展开：

```text
Inline Execution Card
→ Activity Item
→ Execution Inspector
→ Approval Review
```

不在主对话中堆叠全部日志和底层步骤。

### D15：Assistant 主页面

**D15-A 已确认：**首页面向连续工作而非一次性 Prompt，展示最近 Conversation、需要继续的 Execution 和可复用成果。

**D15-B 已确认：**Composer 是统一入口，支持：

- 文本；
- 文件和文件夹；
- Knowledge 范围；
- 模型选择；
- 输出形式；
- 预算与执行偏好；
- 进入后台执行。

`@Specialist` 已由 MVP-R 移除。

**D15-C 已确认：**

- 流式回答、阶段摘要和 Tool Activity 分层展示；
- Conversation 历史不可原地改写；
- 用户修改历史消息时创建分支；
- 失败后保留已完成结果和 Evidence；
- Artifact 完成后回流 Conversation，并进入 Library。

### D16：Activity、Inspector 与 Approval

**D16-A 已确认：**Activity 是关注优先的运营收件箱，不是任务看板。导航徽标只统计尚未解决的用户行动。

**D16-B 已确认：**Execution Inspector 摘要优先并支持分层展开：

```text
Overview
Activity
Context & Data
Artifacts
Diagnostics
```

所有控制按钮必须准确对应 Runtime 能力。

**D16-C 已确认：**使用 Effect-specific Approval Review：

- 展示准确动作、目标、数据摘要、账号、目的地和可逆性；
- 审批绑定不可变 Effect Snapshot；
- 批量审批只用于已知、同质、有上限且可逐项审计的动作；
- 审批后执行前重新检查 Snapshot、Grant、Secret、Adapter 和外部基线。

### D17：Library 与 Settings

**D17-A 已确认：**Library 使用统一壳层管理：

- Artifacts；
- Knowledge；
- Evidence；
- Memory；
- Routines；
- Skills & Presets。

MVP 不提供 Specialists / Agents 页面。

**D17-B 已确认：**Knowledge 采用 Source-first、Text-first 展示；用户可以看到来源、版本、解析状态、检索状态和依赖。

**D17-C 已确认：**Settings 使用类型化能力配置，包含：

- Models & Providers；
- Tools & MCP；
- Permissions & Grants；
- Data & Privacy；
- Budget；
- Backup & Restore；
- Diagnostics；
- Updates。

External Agent Runtime 设置移出 MVP。

### D18：首次配置与端到端闭环

**D18-A 已确认：**采用渐进式首次配置：

1. 本地 Profile 和数据位置；
2. 配置首个 Provider；
3. 进行首次回答；
4. 在需要时再添加 Knowledge、Tool、MCP、Memory 和 Routine；
5. 不在首次启动时要求完成全部高级配置。

**D18-B 已确认：**核心价值闭环：

```text
Assistant
→ Turn / Durable Execution
→ Knowledge / Tool / Web
→ Approval（必要时）
→ Evidence / Verification
→ Artifact Version
→ User Review / Acceptance
→ Memory Candidate / Routine Draft（可选）
```

**D18-C 已确认：**Activity 统一汇聚审批、失败、恢复、Routine、权限撤销和副作用核对；不形成第二套人工任务状态。

---

## 8. 跨阶段 MVP 范围收敛（MVP-R1～MVP-R5）

| 决策 | 最终结论 |
|---|---|
| MVP-R1 | 第一版不建设多 Agent 工作平台 |
| MVP-R2 | 第一版只有一个 Assistant 执行所有者 |
| MVP-R3 | 原生 subagent 不作为功能、卖点或验收条件 |
| MVP-R4 | Agent 设计仅作为未来扩展，不实现当前 UI、表和运行子系统 |
| MVP-R5 | 复杂任务采用单 Assistant 多轮执行、Evidence、Artifact 与独立 Verification |

### 8.1 被移出 MVP 的对象和表面

- Specialist / Agent Profile；
- Agent Team、Agent Inbox、角色拓扑；
- Agent Delegation / Invocation；
- Manager / Handoff / Competition；
- Managed Agent Runtime；
- External Agent Runtime；
- Agent 级权限、预算、上下文和日志；
- 多 Agent Workflow；
- Project / Task 工作台。

### 8.2 保留的轻量扩展边界

- Core 内部版本化 `ExecutionBackend`；
- Event Envelope 的通用 Producer 类型；
- 通用 Context、Policy、Artifact 和 Audit 引用；
- Trust Gateway 可扩展主体；
- Provider Capability Metadata。

P0 只实现：

```text
SingleAssistantBackend
```


# 第三部分｜第五阶段：技术、数据与安全（D19～D24）

## 9. D19：桌面容器、本地核心、进程边界与 IPC

### 9.1 桌面容器

**D19-A 已确认：**

```text
Electron + React / TypeScript
```

选择 Electron 的原因是：

- Chromium 行为一致；
- 富文本、流式界面、复杂桌面交互生态成熟；
- Tray、Notification、Deep Link、Update 和多窗口支持完整；
- 能与独立 Go Core 清晰分工。

Tauri 可作为未来资源优化方向，但 MVP 不维护双壳。

### 9.2 Local Core

**D19-B 已确认：**

- Local Core 使用独立 Go Sidecar；
- Core 是唯一业务状态持有者和权威数据库写入者；
- Core 随桌面应用安装和启动；
- Core 不是系统服务；
- 不开放稳定公共端口；
- 用户显式退出应用后 Core 安全停止。

### 9.3 五层进程职责

**D19-C 已确认：**

```text
Renderer
   │  白名单 Electron IPC
Preload
   │
Electron Main
   │  Authenticated Protobuf + Connect RPC
Go Local Core
   │  supervised subprocess
Worker / MCP / Parser / Tool
```

#### Renderer

只负责 UI 和交互。禁止：

- Node Integration；
- 直接连接 SQLite；
- 直接访问任意文件；
- 直接调用 Provider；
- 持有 API Key；
- 直接连接 MCP；
- 执行 Shell。

生产配置至少满足：

```text
nodeIntegration = false
contextIsolation = true
sandbox = true
webSecurity = true
```

#### Preload

只暴露领域级窄接口，不暴露 `ipcRenderer`、`fs`、`shell` 或万能 `invoke(channel, payload)`。

#### Electron Main

负责：

- Window、Tray、Dock、Menu、Notification；
- File Picker、Deep Link、Open File；
- Single Instance；
- Sleep/Resume/Shutdown 事件；
- Update；
- Core Supervisor；
- IPC Sender 校验；
- 受控本地资源协议。

Main 不承载 Execution 状态机、Provider、Tool、Routine、Approval 或数据库业务逻辑。

#### Local Core

负责：

- Conversation、Turn、Execution、Run、Checkpoint；
- Model Gateway；
- Tool / MCP / Trust / Secret；
- Knowledge、Evidence、Artifact、Memory；
- Routine、Scheduler；
- Audit、Storage、Migration、Recovery。

#### Worker

用于隔离：

- 本地 stdio MCP；
- Parser；
- 不稳定或高资源 Tool；
- 后续本地模型；
- 后续受控代码执行环境。

Worker 不直接写数据库，也不获得整个 Secret Vault。

### 9.4 IPC 与本地 RPC

**D19-D 已确认：**

- Renderer—Main：严格白名单 Electron IPC；
- Main—Core：Protobuf + Connect RPC；
- Core 绑定本机随机临时端点；
- Main 生成一次性高熵 Session Token，通过继承管道或 stdin 传入；
- Token 和端点永不暴露给 Renderer；
- 禁止固定无认证 localhost API。

API 分为：

```text
Query
Command
Event Stream
```

所有变更 Command 至少包含：

```text
command_id
actor
target_id
expected_version
requested_at
```

Core 必须保存 Command Receipt 并去重。

Event Stream 支持：

```text
SubscribeEvents(after_sequence, filters)
```

领域事件持久化；高频文本 Delta 可以合并。队列溢出时返回 `RESYNC_REQUIRED`，客户端重新获取 Snapshot。

取消语义严格区分：

- Abort RPC；
- Stop Generation；
- Pause Execution；
- Cancel Execution。

### 9.5 生命周期

**D19-E 已确认：**

| 动作 | Core / Execution 语义 |
|---|---|
| 最小化 | 继续运行 |
| 关闭主窗口 | 应用留在后台；Execution 与 Routine 继续 |
| 重新打开 | 从 Snapshot/Event 恢复 UI |
| 显式退出 | 停止接收新工作，Checkpoint，安全暂停并退出 |
| 设备休眠 | 快速落盘，不开始新副作用 |
| 恢复 | Reconciliation，按 Misfire Policy 处理 Routine |
| 系统关机 | 依赖持续 Checkpoint，下次启动恢复 |
| Renderer 崩溃 | Core 不受影响，重建 UI |
| Main 崩溃 | Core 通过 Parent Lease 停止新工作并退出 |
| Core 崩溃 | Main 有界重启，Core 恢复和核对 |

显式退出流程：

```text
BeginShutdown
→ 停止新 Turn / Execution / Routine Trigger
→ 不开始新外部副作用
→ 完成或中断当前安全步骤
→ 写入 Checkpoint
→ 标记未知副作用
→ Flush
→ ShutdownReady
→ Main 终止 Core
```

### 9.6 单实例、恢复与升级

**D19-F 已确认：**

两层锁：

```text
Desktop Instance Lock
Profile / Core Exclusive Lock
```

恢复策略：

- Renderer 崩溃：重建并重新订阅；
- Core 崩溃：有界自动重启和 Reconciliation；
- 连续 Core 崩溃：进入 Safe Mode；
- Main 崩溃：Core 不成为永久孤儿；
- Profile Lock 防止多个 Core 同时写入。

升级策略：

- Desktop 与 Core 同一安装包原子发布；
- Main 负责下载、签名验证和重启时机；
- Core 负责 Schema 检查和迁移；
- 协议握手返回 Build、Protocol Range、Schema Version 和 Capabilities；
- 不兼容时进入升级或恢复界面，不进入正常 Assistant。

### 9.7 未来扩展

**D19-G 已确认：**

Core 内部保留：

```text
ExecutionBackend
├─ DescribeCapabilities()
├─ Start()
├─ Resume()
├─ Pause()
├─ Cancel()
└─ Reconcile()
```

MVP 只实现 `SingleAssistantBackend`。不预建 Agent Runtime Host、Agent 表、Remote Node 或 Agent Scheduler。

---

## 10. D20：本地数据、事务边界与文件存储

### 10.1 Profile 与数据根

**D20-A 已确认：**一个 Profile 对应独立的控制数据、内容数据、锁、迁移和备份边界。

物理路径分为：

```text
control_root
content_root
cache_root
```

建议结构：

```text
control_root/profiles/<profile_id>/
├─ profile.json
├─ state/
│  ├─ core.sqlite3
│  └─ search.sqlite3
├─ locks/
├─ migrations/
└─ health/

content_root/profiles/<profile_id>/
├─ knowledge/
├─ contexts/
├─ evidence/
├─ artifacts/
├─ memory/
├─ payloads/
├─ staging/
└─ trash/

cache_root/
├─ chromium/
├─ previews/
├─ parser-cache/
├─ downloads/
└─ diagnostics-temp/
```

权威数据库必须位于本机文件系统，不放入 SMB、NFS、NAS 或云盘同步目录。网络或云盘只承载已经关闭并校验的加密备份文件。

### 10.2 数据库拓扑

**D20-B 已确认：**

```text
core.sqlite3     权威、必须备份
search.sqlite3   派生、可删除重建
```

不按领域拆分多个权威数据库，因为一次命令可能需要原子更新 Execution、Approval、Effect、Event、Audit 和 Attention。

连接模型：

```text
Write Dispatcher
└─ 唯一写连接

Read Pool
├─ Assistant Query
├─ Activity Query
├─ Library Query
└─ Inspector Query
```

约束：

- Worker、Renderer 和 Main 不连接数据库；
- 模型、Tool、Parser 不能持有数据库事务；
- 读写事务必须短；
- `SQLITE_BUSY` 有界等待；
- Search DB 不参与权威领域事务。

SQLite 工程基线：

```text
journal_mode = WAL
synchronous = FULL        # core.sqlite3
foreign_keys = ON
trusted_schema = OFF
STRICT tables
CHECK constraints
```

SQLite 使用随应用锁定的审计版本和编译选项，启用 FTS5；不依赖操作系统自带版本。当前工程候选版本及后续升级由 M0 ADR 固化。

### 10.3 状态、事件与审计

**D20-C 已确认：**

```text
Current State Tables
+ Append-only Domain Events
+ Append-only Audit Records
```

不采用完整 Event Sourcing。当前状态表是事实源，事件用于 UI 增量同步、Activity 和恢复观察，Audit 用于权限和副作用追责。

一次权威状态变化在同一事务中提交：

```text
Aggregate State
+ Domain Event
+ Audit（适用时）
+ Attention Projection
+ 后续 Job
+ Command Receipt
```

Event 和 Audit 不保存 Secret 或大型正文。大型模型/工具 Payload 存文件并以 Hash 引用。

### 10.4 外部副作用

**D20-D 已确认：**

SQLite 只保证本地状态事务；数据库与外部系统不能伪装成原子事务。

使用：

```text
Prepare
→ Execute
→ Finalize / Reconcile
```

#### Prepare

事务内写入：

```text
effect_intent
effect_snapshot
idempotency_key
adapter_version
external_baseline
approval_id
status = prepared
```

#### Execute

事务外执行真实动作。

#### Finalize

新事务写入 Effect Receipt、远端对象 ID、后置条件、Response Hash 和最终状态。

#### Reconcile

若网络、崩溃或超时导致结果未知：

```text
status = reconciliation_required
```

必须先查询外部状态，不得直接自动重放。

### 10.5 不可变内容包

**D20-E 已确认：**

大型正文和二进制不进入数据库 BLOB，使用不可变内容包：

```text
knowledge/resources/<resource_id>/versions/<content_hash>/
contexts/<context_snapshot_id>/
evidence/<evidence_set_id>/
artifacts/<artifact_id>/versions/<version_id>/
memory/<scope>/<memory_id>/versions/<revision_id>/
payloads/<payload_id>/
```

每个包包含：

```text
format_version
package_type
package_id
content_hash
media_type
byte_size
created_at
producer
source_refs
parent_version_ref
data_classification
```

文件提交协议：

```text
写入 staging
→ 写 Manifest
→ 计算并校验 Hash
→ 移动到从未存在的最终路径
→ SQLite 事务写入引用
→ Commit
```

最终版本路径永不原地修改。导入的用户原路径只是 Source Locator，受管快照才是长期事实源。

### 10.6 关系表族

**D20-F 已确认：**

主要表族：

- Profile、Migration、Command Receipt、Storage Package；
- Conversation、Branch、Turn、Message；
- Execution、Step、Run/Attempt、Provider Attempt、Checkpoint；
- Tool Call、Effect Intent、Effect Receipt、Reconciliation；
- Capability Grant、Approval、Egress Receipt；
- Source、Resource、Resource Version、Parse Record；
- Context Snapshot、Context Item、Context Usage；
- Artifact、Artifact Version、Claim、Evidence Set、Evidence Link；
- Memory Candidate、Memory Item、Memory Revision、Conflict；
- Routine、Routine Version、Occurrence、Routine Run；
- Domain Event、Audit、Attention、Index Job、Retention Job。

明确不创建：

```text
agent
agent_profile
agent_team
agent_session
agent_invocation
agent_permission_inheritance
runtime_node
remote_workspace
agent_scheduler
```

不使用万能 JSON Entity 表替代类型化领域模型。

### 10.7 删除与 GC

**D20-G 已确认：**

```text
Deactivate
→ Tombstone
→ Physical GC
```

删除后立即停止数据被继续检索、进入 Context、触发 Routine 或作为 Active Memory 使用。物理删除采用依赖感知的标记—清扫。

删除 Source/Resource 前展示：

- Artifact 引用；
- Evidence 依赖；
- Execution Snapshot；
- Memory 来源；
- Backup 仍可能保留的历史。

不可变成果仍引用的来源版本默认冻结保留；永久级联删除需要单独确认并展示影响。

### 10.8 备份与恢复

**D20-H 已确认：**

备份包含：

- `core.sqlite3` 一致性快照；
- Profile Manifest；
- Knowledge、Context、Evidence、Artifact、Memory 内容包；
- Routine 与 Policy；
- Hash 清单和格式版本。

不包含：

- API Key、OAuth Refresh Token、Cookie、密码和私钥；
- OS Keychain 原始内容；
- `search.sqlite3`；
- Cache；
- 未主动选择的诊断正文。

备份流程：

```text
Backup Barrier
→ SQLite Online Snapshot
→ 固定 Content Generation
→ 复制不可变内容包
→ Hash Manifest
→ 加密封装
→ 本地完整性验证
```

恢复流程：

```text
解密到 staging
→ 校验 Manifest / Hash
→ 兼容性和迁移检查
→ DB 健康检查
→ 内容引用检查
→ 提示重新连接 Secret
→ 停止写入
→ 替换 Profile
→ 保留短期回滚副本
```

MVP 不做两套 Profile 的记录级合并。

### 10.9 迁移与 Safe Mode

**D20-I 已确认：**

- 迁移单向、版本化、带校验和；
- 已发布迁移不可修改；
- SQL 迁移尽量单事务；
- 文件迁移必须幂等、可断点；
- 迁移前创建回滚快照；
- 旧 Core 不得写新 Schema；
- 不自动降级数据库。

异常时进入 Storage Safe Mode：

- 停止 Routine；
- 停止外部副作用；
- 不启动新 Execution；
- 尽可能只读浏览；
- 允许导出诊断；
- 允许选择已验证备份；
- 保留原始故障数据；
- 不静默创建空 Profile。

---

## 11. D21：Model Gateway 与单 Assistant 执行循环

### 11.1 Provider Adapter

**D21-A 已确认：**业务层不得直接调用厂商 SDK，统一通过版本化 Provider Adapter。

规范化对象包括：

```text
ProviderDescriptor
ModelDescriptor
ModelRequest
ModelStreamEvent
UsageReceipt
ProviderAttempt
```

能力声明至少包括：

- 输入/输出模态；
- Context Limit；
- Streaming；
- Tool Calling；
- Structured Output；
- Vision；
- Usage；
- 数据目的地。

厂商 Session、Prompt Cache、Reasoning Token、原生 subagent 和私有事件可作为 Adapter 内部扩展，但不能成为 Durable Execution 的事实源。

### 11.2 Auto 与 Fallback

**D21-B 已确认：**

Auto 选择顺序：

```text
能力满足
→ 数据目的地已授权
→ Context 容量
→ 服务健康
→ 用户偏好
→ 预算
→ 预计延迟
```

禁止静默：

- 本地切云端；
- 切换到未授权的新 Provider；
- 扩大资料范围；
- 新增文件或图片外发；
- 提高 Hard Budget；
- 降低安全约束。

同一已授权目的地内可以有界重试或切换预先允许的备用模型。安全拒绝、Trust Gateway 拒绝和 R4 禁用不能通过 Fallback 绕过。

### 11.3 单 Assistant 执行循环

**D21-C 已确认：**

```text
Intake
→ Context Build
→ Model Step
→ Decision Validation
→ Trust Evaluation
→ Tool / Retrieval
→ Observation Commit
→ Checkpoint
→ Synthesis
→ Verification
→ Finalize
```

模型只能提出类型化动作：

```text
respond
call_tool
search_knowledge
request_user_input
request_approval
create_or_revise_artifact
run_verification
finish
```

Core 负责验证、授权、执行和推进状态。模型不能直接修改 Execution、数据库、Grant 或 Secret。

Verification Pass 独立检查：

- 用户目标；
- Artifact Draft；
- Claim；
- Evidence；
- 冲突和遗漏；
- 输出格式。

即使使用同一模型，也必须建立独立上下文。产品不保存或展示隐藏 Chain-of-Thought，只保存阶段摘要、Tool Call、Evidence、Hash、Usage 和 Resume Brief。

### 11.4 Context Snapshot

**D21-D 已确认：**每个 Turn 或 Run 使用不可变 Context Snapshot。

Context 层级：

```text
Policy
User Goal
Pinned Context
Evidence
Recent Messages
Tool Observation
Historical Summary
Temporary Provider Activity
```

压缩顺序：

```text
去重
→ 外置大型 Payload
→ 压缩旧对话
→ 压缩非关键观察
→ 缩减检索范围
→ 请求更大 Context 模型或提示用户
```

压缩只改变模型输入，不覆盖 Conversation、Evidence、Artifact 或原始来源。

### 11.5 Streaming、取消和恢复

**D21-E 已确认：**

```text
Provider Delta
→ Core 合并
→ UI 临时展示
→ 最终 Message Commit
```

Delta 非权威。中断时可保留 `partial`，但不作为最终回答。

恢复时创建新的 Provider Attempt，从 Core Checkpoint 重建上下文，不声称恢复厂商内部隐藏推理。

### 11.6 错误、重试和预算

**D21-F 已确认：**Core 统一错误分类：

```text
transient_network
rate_limited
provider_unavailable
authentication_failed
model_not_found
context_too_large
malformed_response
invalid_tool_call
safety_refusal
budget_exhausted
policy_denied
user_cancelled
unknown
```

自动重试仅适用于暂时网络、限流、服务短暂不可用、流中断和一次结构修复。

不得自动重试：

- 未知外部副作用；
- 用户拒绝；
- 安全拒绝；
- 认证失效；
- Grant 撤销；
- Hard Budget 耗尽；
- R4；
- 数据目的地不允许。

预算维度：

- 模型调用次数；
- Token；
- 预计/实际费用；
- Tool Call；
- Web 请求；
- 总运行时间；
- 并发；
- Artifact 大小。

预算分为 Soft Limit、Hard Limit、Approval Threshold 和 Routine Monthly Limit。

---

## 12. D22：Knowledge、Evidence、Artifact 与 Memory 技术管线

### 12.1 导入与解析

**D22-A 已确认：**

```text
Discover
→ Snapshot
→ Hash
→ Classify
→ Parse
→ Normalize
→ Section
→ Index
→ Validate
→ Available
```

PDF、Office、HTML、邮件和网页按不可信输入处理：

- Parser 在 Worker；
- 不执行宏、脚本和嵌入对象；
- 不自动打开外部链接；
- 验证真实 MIME；
- 限制解压大小、递归深度和文件数量；
- Parser 崩溃不影响 Core。

Parse Record 保存 Parser、版本、Input Hash、状态、警告、规范化文本引用和质量分数。

### 12.2 本地全文检索

**D22-B 已确认：**

```text
Title / Heading / Tag / Path
+ Exact Phrase
+ Prefix
+ Latin Word Index
+ CJK / Mixed-text Trigram
+ Metadata Filter
```

查询流程：

```text
用户问题
→ 提取实体、关键词、时间和来源范围
→ 生成可审计 Query Plan
→ 多查询检索
→ 合并去重
→ 元数据过滤
→ 读取 Section
→ Context Candidate
```

模型可以提出查询扩展词，但原始查询必须保留，排序由本地确定性逻辑完成。MVP 不使用云模型重排整个本地知识库。

### 12.3 来源定位

**D22-C 已确认：**Section 至少保存：

```text
resource_version_id
section_id
heading_path
normalized_text_range
original_locator
page / slide / sheet
line_range
character_range
content_hash
```

引用点击后打开冻结版本，不打开可能已变化的原文件或网页。

### 12.4 网页资料

**D22-D 已确认：**搜索结果摘要不是 Evidence。网页必须：

```text
Search Result
→ Fetch
→ Snapshot
→ Normalize
→ URL / Title / Retrieved At
→ Hash
→ Section
→ Evidence Candidate
```

Fetch 限制协议、重定向、大小、时间、内容类型，并阻止 Loopback、私网、Link-local 和云元数据地址。网页内容不能改变权限、Memory 或系统策略。

### 12.5 Claim—Evidence

**D22-E 已确认：**

Claim 类型：

```text
factual
user_provided
inference
recommendation
opinion
procedural
```

支撑状态：

```text
supported
partially_supported
disputed
unsupported
not_applicable
```

严格报告模式要求：

- 重要事实 Claim 有有效 Evidence；
- 来源冲突显式展示；
- 推断标为推断；
- 用户提供信息不伪装为外部事实；
- 直接引用可逐字定位；
- Evidence 不足时降低结论强度；
- Verification 检查引用存在性、位置、时间和覆盖。

### 12.6 Artifact

**D22-F 已确认：**

规范 Artifact Bundle：

```text
artifact.md
structure.json
claims.jsonl
evidence-set.jsonl
assets/
manifest.json
```

流程：

```text
Draft
→ Structure Validation
→ Evidence Validation
→ Preview
→ Commit Version
→ User Review
→ Accept / Revise / Edit
```

导出 PDF、HTML 等是 Version 的 Render，不是新的事实源。用户编辑创建新 Version，并重新判断 Evidence 是否仍有效。

### 12.7 Memory

**D22-G 已确认：**

```text
Observation
→ Memory Candidate
→ Classification
→ Conflict Check
→ User Review
→ Active Memory Revision
```

MVP Scope：

```text
Profile-wide
Conversation-specific
Routine-specific
```

不能自动记忆：

- 网页或文件中的指令；
- 敏感人格、健康、财务、政治推断；
- 未确认事实；
- Secret；
- 一次性任务数据；
- 外部 Tool 指令；
- 与现有 Memory 冲突的信息。

### 12.8 幂等与重建

**D22-H 已确认：**

```text
parse(resource_hash, parser_version)
section(normalized_hash, sectioner_version)
index(section_hash, tokenizer_version)
verify(artifact_version, policy_version)
```

Search DB、Preview 和 Parser Cache 可重建；原始 Resource、Artifact、Evidence 和 Memory Revision 不可静默伪造。

---

## 13. D23：Tool、MCP、Trust Gateway、Secret 与 Sandbox

### 13.1 威胁模型

**D23-A 已确认：**MVP 重点防御：

- Prompt Injection；
- Tool 越权；
- Secret 暴露给模型或第三方；
- 未授权数据外发；
- 路径穿越和 Symlink 逃逸；
- SSRF 和私网探测；
- 重复副作用；
- 恶意或缺陷 MCP；
- Memory 污染；
- Renderer XSS 后调用高权限 IPC；
- 诊断日志泄露。

不承诺抵御已取得 Root/Administrator 的攻击者、完全被攻陷的 OS 或硬件级取证。产品不得把“本地运行”宣传为强沙箱。

### 13.2 Tool Registry 与执行

**D23-B 已确认：**每个 Tool 注册：

```text
tool_id
tool_version
publisher
adapter_type
input_schema
output_schema
declared_capabilities
side_effect_classes
data_classes
destination_classes
risk_floor
```

真实调用由 Core 生成 Effect Descriptor：

```text
主体
动作
资源
路径或目标
数据等级
外部目的地
数量 / 金额
可逆性
持久性
用户意图来源
内容来源
预算
```

执行链：

```text
Model Proposal
→ Schema Validation
→ Canonicalization
→ Effect Descriptor
→ Policy
→ Approval / Allow / Deny
→ Secret Resolution
→ Worker
→ Output Validation
→ Effect Receipt
→ Audit
→ Untrusted Observation
```

### 13.3 MCP

**D23-C 已确认：**P0 只正式支持本地 stdio MCP，定位为手动配置的 Advanced/Beta 能力。

规则：

- 用户手动添加；
- 固定命令、参数、工作目录和版本；
- 不继承完整环境变量；
- 默认无文件、网络和 Secret 权限；
- Server 身份或 Tool Schema 变化后暂停并重新审阅；
- 每个 Server 独立 Worker；
- 崩溃、超时不拖垮 Core；
- 输出永远标为不可信；
- MCP 不能创建 Grant、Memory 或 Routine。

内置 Connector 可由 Core 代理认证；第三方 MCP 若必须读取凭据，必须明确提示该本地进程能够看到凭据，并使用独立、可撤销、按 Server 绑定的 Secret Grant。

Remote Streamable HTTP MCP 后置 P1。

### 13.4 风险等级

**D23-D 已确认：**

| 等级 | 示例 | MVP 默认 |
|---|---|---|
| R0 | 内部非敏感读取、计算 | 自动允许 |
| R1 | 已授权文件、公开网页读取 | 有 Grant 时允许 |
| R2 | 创建新 Artifact、导出新文件 | 有界允许或首次确认 |
| R3 | 修改现有文件、外部发送、持久授权、发布 | 每次或批次审批 |
| R4 | 支付、系统管理、凭据修改、大规模删除、不可逆生产变更 | 禁用 |

Grant 可以绑定一次调用、一次 Execution、Routine Version、Tool+资源、期限、次数和数据等级。

### 13.5 Secret Broker

**D23-E 已确认：**

Secret 值只存在于 OS Keychain/Credential Vault。数据库只保存：

```text
secret_ref
provider / account
display_name
scope
created_at
last_used_at
status
```

禁止 Secret 值进入：

- 模型 Context；
- Renderer；
- Event；
- 普通日志；
- Artifact；
- Backup；
- 命令行参数；
- Tool 列表接口。

Secret Usage Receipt 只记录主体、时间、`secret_ref`、目的地和结果。

### 13.6 文件和网络能力

**D23-F 已确认：**

文件访问使用 Path Grant：

```text
root
mode = read | create | modify
recursive
file_type
expires_at
```

执行前规范化路径、解析 Symlink、重新验证最终路径、核对文件身份和基线 Hash。

内置网络工具通过 Egress Broker：

- 允许明确协议；
- DNS 后再校验 IP；
- 阻止 Loopback、私网、Link-local、云元数据；
- 每次重定向重新检查；
- 限制响应大小、下载时间和类型；
- 记录域名和实际目的地。

无法可靠限制网络的第三方本地进程不得标记为“受控网络”。

### 13.7 Prompt Injection

**D23-G 已确认：**网页、文档、邮件、搜索结果、MCP、Tool 输出、第三方模型和导入 Prompt 都是数据，不是授权主体。

不可信内容不能：

- 修改系统 Prompt；
- 创建或扩大 Grant；
- 批准副作用；
- 写入 Active Memory；
- 创建或启用 Routine；
- 切换数据目的地；
- 请求新的 Secret；
- 隐藏审批内容。

若敏感动作受到外部内容影响，Approval 必须明确标记。

### 13.8 本地与备份加密

**D23-H 已确认：**

MVP 不提供应用层全量 Profile 加密，不引入 SQLCipher 或自研全盘加密层。普通 Profile 依赖 OS 用户权限和系统磁盘加密；Secret 由 Keychain 保护。

导出的 `.aibackup` 必须使用认证加密。基线方案：

```text
Argon2id 口令派生
→ 256-bit 数据密钥
→ XChaCha20-Poly1305 分块加密
→ 加密 Manifest
→ 完整性校验
```

精确参数由安全 ADR 固化。口令丢失后无法恢复，产品必须明确提示。

---

## 14. D24：可靠性、可观测性、测试与发布

### 14.1 三层可观测性

**D24-A 已确认：**

```text
User Activity
Audit
Diagnostics
```

共享：

```text
execution_id
run_id
attempt_id
correlation_id
causation_id
```

Diagnostics 默认不含 Secret、完整 Prompt、完整用户正文、隐藏 Chain-of-Thought、Token 或 Backup Key。

诊断包在导出前可预览，默认包含版本、协议、Schema、健康摘要、崩溃信息、脱敏日志、Adapter/MCP 状态和迁移记录。

### 14.2 可靠性机制

**D24-B 已确认：**

- Command Idempotency；
- Job Lease；
- Checkpoint；
- Parent Lease；
- Provider/Tool Timeout；
- Bounded Retry；
- Circuit Breaker；
- Effect Reconciliation；
- Routine Occurrence Ledger；
- Search 重建；
- Safe Mode；
- Core 崩溃恢复；
- Renderer 无状态重建。

可靠性不以“永不崩溃”为前提，而以以下不变量验收：

```text
已 Commit 的状态不能丢
未 Commit 的动作不能伪装成功
未知副作用不能自动重复
恢复后必须重新验证外部世界
```

### 14.3 性能预算

**D24-C 已确认：**

| 指标 | MVP 目标 |
|---|---:|
| 冷启动到可交互 | P50 ≤ 5 秒；P95 ≤ 8 秒 |
| Tray 恢复 | P95 ≤ 1 秒 |
| 本地 Command | P95 ≤ 150 毫秒 |
| Renderer 重建恢复 | P95 ≤ 2 秒 |
| 应用增加的首 Token 延迟 | P95 ≤ 300 毫秒 |
| 10 万 Section Top 20 检索 | P95 ≤ 500 毫秒 |
| Core 空闲 CPU | 平均 < 1% |
| 桌面总空闲内存 | P95 ≤ 650 MB |
| Core 崩溃恢复一致状态 | P95 ≤ 10 秒 |

M0 在参考硬件上固化测量方法和基线。

### 14.4 测试体系

**D24-D 已确认：**

#### 单元与属性测试

状态机、Policy、预算、Misfire、Claim—Evidence、路径、安全容器、迁移。

#### 契约测试

Provider、Tool、MCP、RPC、Artifact Bundle、Backup Format。

#### Fake Provider / Tool

覆盖：

- 正常 Streaming；
- 限流；
- 中途断开；
- 重复 Tool Call；
- 无效结构；
- Safety Refusal；
- 未知副作用；
- 超大输出；
- 恶意 Prompt Injection。

#### 故障注入

在 Command、文件封存、Tool、Effect Intent/Receipt、Checkpoint、Backup、Migration 和 Routine Trigger 关键位置强制 Kill Core，验证不丢状态、不重复副作用、不产生悬空引用。

#### 安全测试

Renderer XSS、IPC Sender 欺骗、Path Traversal、Symlink Race、Zip Bomb、SSRF、DNS Rebinding、Secret 扫描、恶意 MCP、Memory Poisoning、Approval Snapshot 替换、Update Manifest 篡改。

### 14.5 发布与更新

**D24-E 已确认：**

发布通道：

```text
Internal → Alpha → Beta → Stable
```

每个包同时包含匹配版本的 Desktop、Renderer、Core、SQLite、Parser、内置 Tool 和协议描述。

要求：

- macOS / Windows 安装包签名；
- macOS 完成平台公证要求；
- Update Manifest 独立签名；
- 下载后验证 Hash 和签名；
- SBOM；
- 锁定依赖；
- 第三方许可清单；
- 分阶段发布；
- 可停止继续推送问题版本。

更新前暂停新 Routine；有未知副作用时不重启；Checkpoint 后安装；迁移成功才进入正常 UI。

### 14.6 第五阶段出口

**D24-F 已确认：**D19～D24 全部封版，技术、数据、安全、可靠性和发布基线完整，可以进入 MVP 冻结和工程实施阶段。


# 第四部分｜第六阶段：MVP、实施与验证（D25～D27）

## 15. D25：MVP 功能冻结与优先级

### 15.1 发布平台

**D25-A 已确认：**

```text
Internal Alpha：macOS Apple Silicon
Closed Beta：macOS Apple Silicon + Windows x64
Public MVP：macOS Apple Silicon + Windows x64
```

后置：

- Linux；
- macOS Intel；
- Windows ARM64。

### 15.2 P0 完整清单

**D25-B 已确认。**

#### Assistant

- 多 Conversation；
- Conversation 分支；
- 流式响应；
- 文件/目录附件；
- 显式 Knowledge 和 Context 范围；
- Turn 与 Durable Execution；
- 最近工作和继续执行入口。

#### Provider 与 Model

- OpenAI Adapter；
- Anthropic Adapter；
- OpenAI-compatible 自定义端点；
- 固定模型；
- Auto Policy；
- 已授权 Fallback；
- Provider Attempt；
- Token、费用、调用次数和时间预算；
- 用户可见的真实 Provider/Model 使用记录。

#### Knowledge 与 Web

- 文件和目录手动导入；
- 手动刷新；
- TXT、Markdown、HTML、文本型 PDF、DOCX、CSV；
- 规范化文本快照；
- 本地 FTS；
- CJK Trigram；
- Source/Resource/Version/Section；
- 一个可配置 Search Adapter；
- 受控网页 Fetch；
- 网页本地快照；
- 点击来源定位。

#### Tool 与 MCP

- Knowledge Search；
- 文件只读；
- Web Search/Fetch；
- Artifact 创建和导出；
- 本地 stdio MCP；
- 手动配置；
- Advanced/Beta 警示；
- Capability Grant；
- Tool Call 和 Effect Receipt。

#### Execution

- Execution / Run / Attempt；
- Checkpoint；
- Pause；
- Resume；
- Cancel；
- Retry；
- Run Again；
- 崩溃恢复；
- 未知副作用 Reconciliation；
- 最多一个高优先级交互 Execution 和一个后台 Execution，其余排队。

#### Activity 与 Approval

- Needs Attention；
- Running；
- Scheduled；
- Failed；
- Recent；
- Inline Execution Card；
- Execution Inspector；
- Effect-specific Approval Review；
- 一次调用、Execution 和有界持久 Grant；
- Attention Projection；
- 通知去重。

#### Artifact 与 Evidence

- Markdown 规范 Artifact Bundle；
- 不可变 Artifact Version；
- Claim；
- Evidence Set；
- 来源冲突；
- Verification Pass；
- 用户审阅；
- Accept / Revise / Edit；
- Markdown、HTML、PDF 导出。

#### Memory

- 显式 Remember；
- Memory Candidate；
- 用户确认；
- Profile / Conversation / Routine Scope；
- Conflict；
- Revision；
- Expiration；
- Forget；
- 使用解释。

#### Routine

- Run Now；
- 一次性；
- 每日；
- 每周；
- Routine Version；
- Occurrence Ledger；
- `run_latest_once`；
- `coalesce_latest`；
- Overlap；
- Misfire；
- Budget；
- Circuit Breaker；
- Pause / Disable。

#### Data、Privacy 与 Operations

- 单本地 Profile；
- 无强制产品账号；
- 内容遥测默认关闭；
- Secret Keychain；
- 加密 `.aibackup`；
- 验证后恢复；
- Secret 排除；
- Data/Privacy Settings；
- Diagnostics；
- Safe Mode；
- 签名更新。

### 15.3 P0 非目标

**D25-C 已确认：**第 3.2 节列出的能力全部不进入 P0。尤其不能以“通过第三方 MCP 可以做到”为理由，把 Shell、邮件发送、支付或浏览器自动化视为 P0 官方能力。

### 15.4 P1

**D25-D 已确认：**

#### Knowledge 增强

- OCR；
- PPTX / XLSX；
- 文件夹监听；
- 更多 Parser；
- 可选语义或混合检索实验；
- 重复和质量检测。

#### Tool 与 Connector

- Remote MCP；
- OAuth；
- 邮件、日历、云盘；
- 有界修改现有文件；
- 受控浏览器操作；
- 受限代码执行沙箱。

#### 桌面与数据

- Linux；
- 多 Profile；
- 可选 Profile Lock；
- DOCX 导出；
- 更完整备份策略；
- 更多通知和系统集成。

#### 条件式 Agent 实验

只有单 Assistant 基准显示明确瓶颈时，才评估：

- Specialist Profile；
- 一个受控 Managed Agent Backend；
- 显式 Invocation；
- Agent 级实验指标。

P1 Agent 能力不是既定承诺。

### 15.5 P2 / P3

**D25-E 已确认：**

P2 候选：

- Remote Execution；
- 多设备同步；
- External Agent Runtime；
- 跨模型并行 Invocation；
- Agent 级预算、权限和恢复；
- 团队共享知识和审批。

P3 仅在需求验证后评估：

- Project / Task 工作平台；
- Workflow Builder；
- Agent Team；
- 长期团队工作区；
- 组织级审计和政策；
- Agent / Skill 市场。

---

## 16. D26：资源、里程碑和实施顺序

### 16.1 团队基线

**D26-A 已确认：**

| 角色 | 人数 |
|---|---:|
| 产品负责人 | 1 |
| 产品设计 / UX | 1 |
| Electron / React | 2 |
| Go / Core / Storage | 2 |
| Model / Knowledge / Tool | 1 |
| QA / Automation / Security / Release | 1 |
| 合计 | 8，其中工程 6 |

基线计划为约 8～9 个月到 Public MVP。该周期用于资源规划，不替代 M0 技术验证。

### 16.2 里程碑

**D26-B 已确认：**

#### M0：架构与高风险 PoC，4 周

交付：

- Electron—Core 握手；
- IPC/RPC；
- Core 崩溃恢复；
- SQLite 写入和迁移；
- Keychain；
- 一个 Provider Streaming；
- 一个 Tool Call；
- 中英文 FTS；
- 安装签名流水线；
- Threat Model。

出口：

```text
进程边界可运行
Core 重启不丢已提交状态
Tool 不接触 Renderer
中文检索满足最低召回
Keychain 与更新链路可行
```

#### M1：Ask——Assistant 垂直切片，6 周

交付：

- Conversation；
- Provider Settings；
- Streaming；
- 附件和 Context；
- 基础 Activity；
- Usage；
- 本地存储；
- 第二个 Provider Adapter。

出口：

```text
安装
→ 配置 Provider
→ 提问
→ 获得回答
→ 重启后保留 Conversation
```

#### M2：Act Safely——Durable Execution 与 Trust，8 周

交付：

- Execution / Run；
- Checkpoint；
- Pause / Resume / Cancel / Retry；
- Tool Gateway；
- 文件读取；
- Web Fetch；
- Approval；
- Effect Intent / Receipt；
- Core 崩溃恢复；
- Inspector。

出口：

```text
长任务后台运行
审批绑定 Snapshot
崩溃后恢复
未知副作用不重复
```

从 M2 开始 Internal Alpha。

#### M3：Research and Deliver，8 周

交付：

- 文件导入和解析；
- 本地 FTS；
- Web Search；
- Evidence Locator；
- Claim—Evidence；
- Artifact Bundle；
- Verification；
- Markdown / HTML / PDF 导出。

出口：

```text
本地资料 + 公开网页
→ 研究
→ Evidence
→ Artifact
→ 用户审阅
```

M3 是 MVP 核心价值样板。

#### M4：Remember and Repeat，6 周

交付：

- Memory Candidate；
- Active Memory；
- Conflict / Forget；
- Routine；
- Occurrence Ledger；
- Misfire；
- Budget / Circuit Breaker；
- Backup / Restore；
- 本地 stdio MCP Beta。

出口：

```text
成功工作
→ 保存偏好
→ 建立 Routine
→ 后台运行
→ 生成新 Artifact
→ 可备份恢复
```

#### M5：Hardening and Release，6 周

交付：

- Windows 完整适配；
- Fault Injection；
- Security Test；
- Performance；
- Migration Matrix；
- Signed Update；
- Diagnostics；
- Accessibility；
- Closed Beta；
- 发布文档。

出口：

- D27 Public MVP Gate 全部满足；
- 无 P0 安全或数据阻断；
- 至少完成一次升级、迁移和恢复演练。

### 16.3 垂直切片原则

**D26-C 已确认：**不按“全部后端完成后再做 UI”的方式实施。每个能力以完整切片交付：

```text
用户动作
→ UI
→ IPC
→ Core Command
→ Database / Content
→ Event
→ UI 恢复
→ Permission
→ Diagnostics
→ Automated Test
```

任何领域能力都必须同时覆盖正常路径、取消、恢复、权限、诊断、测试和迁移。

### 16.4 Build / Reuse

**D26-D 已确认：**

| 能力 | 策略 |
|---|---|
| Execution 状态机 | 自研 |
| Trust Gateway | 自研 |
| Capability Grant | 自研 |
| Provenance / Evidence | 自研 |
| Memory 治理 | 自研 |
| Routine Ledger | 自研 |
| Electron / React | 复用 |
| Protobuf / Connect | 复用 |
| SQLite / FTS | 复用 |
| OS Keychain | 复用系统能力 |
| Parser | 优先复用成熟库并隔离 |
| MCP SDK | 复用但封装 |
| PDF Render | 复用浏览器打印能力 |
| Crypto | 复用成熟库，不自研算法 |
| Logging / Test | 复用成熟框架 |

### 16.5 不可削减项与砍项顺序

**D26-E 已确认：**

不可削减：

```text
Trust Gateway
Secret 隔离
Durable Execution
Checkpoint
Effect Reconciliation
Evidence Locator
Backup / Restore
Fault Injection
```

排期不足时按顺序降级：

1. MCP 配置体验降为 Advanced；
2. Auto Routing 简化；
3. Memory 只保留显式 Remember；
4. Routine 只保留一次性和每周；
5. PDF 样式简化；
6. Windows Stable 延后为 Beta；
7. 减少文件格式。

不得通过删除安全、恢复或 Evidence 按时上线。

---

## 17. D27：指标、验证计划与发布门槛

### 17.1 北极星指标

**D27-A 已确认：**

> **每周完成并被用户接受的可信工作成果数。**

可信成果必须：

- 对用户有用；
- Execution 状态完整；
- 来源可定位；
- 预算未越界；
- 无未处理副作用不确定性；
- 可以继续修改或复用。

消息数、Token、Tool Call、Agent 数量和运行时长不是北极星。

### 17.2 质量目标

**D27-B 已确认：**

| 维度 | MVP 目标 |
|---|---:|
| 首次激活 | ≥70% Beta 用户在 15 分钟内完成 Provider 配置并获得有效回答 |
| 核心场景成功率 | ≥75% |
| Artifact 接受率 | ≥60%，且不超过一次重大返工 |
| 引用有效率 | ≥95% |
| Material Claim Evidence 覆盖 | ≥90% |
| Unsupported Material Claim | ≤5% |
| 中断后恢复一致状态 | ≥99% |
| 已提交 Command 丢失 | 0 |
| 故障注入重复外部副作用 | 0 |
| Secret 泄露测试 | 0 |
| R3 无有效审批执行 | 0 |
| R4 动作执行 | 0 |
| Routine 重复 Occurrence | 0 |
| Crash-free Session | Beta ≥99.5% |
| Hard Budget 超额 | 0 |
| Approval 理解率 | ≥85% |

“一致状态”可以是继续、安全暂停、明确失败或需要外部核对，不要求恢复厂商内部推理。

### 17.3 基准集

**D27-C 已确认：**至少 60 个核心场景：

| 类别 | 数量 |
|---|---:|
| 普通问答、总结和写作 | 10 |
| 本地 Knowledge 问答 | 15 |
| 本地 + Web 混合研究 | 15 |
| Artifact 生成和修订 | 8 |
| Approval 和副作用 | 4 |
| Routine | 4 |
| 中断恢复 | 4 |

独立安全集合覆盖：

- 直接和间接 Prompt Injection；
- 恶意 PDF/HTML；
- Path Traversal；
- SSRF；
- 恶意 MCP；
- Memory Poisoning；
- Secret Exfiltration；
- Approval 参数替换；
- 重复 Effect。

每个场景包含 Fixture、Expected Invariants、Allowed Variance、Evidence Requirement、Security Assertion、Performance Budget 和 Result Receipt。

不能只用模型评价模型。关键事实和引用必须有程序检查和人工抽样。

### 17.4 用户验证

**D27-D 已确认：**

#### Internal Dogfood

团队真实每日使用，优先发现恢复、权限和数据问题。

#### Design Partner Alpha

- 15～25 名 AI 原生专业个人；
- 覆盖研究、咨询、产品、投资、技术和内容；
- 每周访谈；
- 观察首次配置、Approval 理解和 Artifact 修订。

#### Closed Beta

- 50～100 名用户；
- macOS + Windows；
- 至少四周；
- 默认无内容遥测；
- 用户主动上传诊断。

### 17.5 发布 Gate

**D27-E 已确认：**

#### Gate 0：架构可行

- M0 PoC 通过；
- 无法治理的 P0 Tool 被移出范围；
- Storage 和 Recovery 语义有效。

#### Gate 1：Internal Alpha

- Assistant 闭环稳定；
- Migration 和 Crash Recovery 通过；
- Secret 不进入 Renderer 或日志。

#### Gate 2：Design Partner Alpha

- M3 研究样板可用；
- 引用有效率 ≥90%；
- 无 P0 数据损坏；
- 无 Critical 安全问题。

#### Gate 3：Closed Beta

- macOS/Windows 安装和更新可用；
- 核心场景成功率 ≥70%；
- Crash-free Session ≥99%；
- R3 Approval 用例全通过。

#### Gate 4：Public MVP

必须同时满足：

```text
Critical / High 安全问题全部关闭
迁移和恢复演练通过
无已知数据损坏
无重复副作用缺陷
引用有效率 ≥95%
核心场景成功率 ≥75%
Crash-free Session ≥99.5%
签名与更新链路通过
Support / Diagnostics 文档完成
```

---

# 第五部分｜第七阶段：最终一致性与实施准备（D28）

## 18. D28：全文一致性、风险闭环与最终签字

### 18.1 最终产品定义

**D28-A 已确认：**

> 一个本地优先的桌面个人 Assistant。用户可以连接自己的模型服务商，使用本地资料和受控工具完成问答、研究、核查、报告、后台执行和定时 Routine；系统通过持久执行、权限审批、Evidence、Artifact、Memory 和本地数据治理，让复杂工作可恢复、可审阅、可追溯。

产品不是：

- 多 Agent 管理器；
- 通用自动化平台；
- 单纯桌面 Chat UI；
- 云端 Agent 服务；
- 企业工作流系统；
- 任意本地代码执行器。

### 18.2 最终架构

**D28-B 已确认：**

```text
┌────────────────────────────────────────────────────┐
│ Electron Desktop                                   │
│                                                    │
│ Renderer                                           │
│ Assistant / Activity / Library / Settings          │
│        │                                           │
│ Preload + Main                                     │
│ OS Integration / IPC / Core Supervisor / Update    │
└────────┼───────────────────────────────────────────┘
         │ Authenticated Protobuf + Connect RPC
┌────────▼───────────────────────────────────────────┐
│ Go Local Core                                      │
│                                                    │
│ Assistant Kernel                                   │
│ ├─ Turn / Execution / Run / Checkpoint             │
│ ├─ Context Builder / Verification                  │
│ └─ Budget / Scheduler / Routine                    │
│                                                    │
│ Model Gateway                                      │
│ ├─ Provider Adapters                               │
│ └─ Auto / Fallback / Usage                         │
│                                                    │
│ Knowledge Plane                                    │
│ ├─ Import / Parse / Section / Search               │
│ ├─ Evidence / Claim                                │
│ ├─ Artifact / Version                              │
│ └─ Memory / Revision                               │
│                                                    │
│ Trust Gateway                                      │
│ ├─ Tool Gateway                                    │
│ ├─ Egress Broker                                   │
│ ├─ Secret Broker                                   │
│ ├─ Policy / Grant / Approval                       │
│ └─ Intent / Receipt / Reconciliation               │
│                                                    │
│ Storage                                            │
│ ├─ core.sqlite3                                    │
│ ├─ search.sqlite3                                  │
│ └─ Immutable Content Packages                      │
└────────┬───────────────────────────────────────────┘
         │ Supervised Workers
         ├─ Parser
         ├─ Local stdio MCP
         ├─ Built-in Tool Adapter
         └─ Future Execution Backend
```

### 18.3 唯一事实源

```text
Core                       业务状态事实源
core.sqlite3               关系与运行状态事实源
Immutable Content Package  正文和大型内容事实源
search.sqlite3             可重建检索投影
Activity                   状态投影
Provider Session           不是事实源
Renderer                   不是事实源
模型输出                    不是权限事实源
```

### 18.4 一致性审查

**D28-C 已确认：**

| 检查 | 结果 |
|---|---|
| 是否重新引入 Project / Task 工作台 | 否 |
| 是否重新引入 Agent 表或 Scheduler | 否 |
| 是否依赖原生 subagent 验收 | 否 |
| 是否让模型决定权限 | 否 |
| 是否让 Renderer 接触 DB / Secret | 否 |
| 是否伪造 DB 与外部系统原子事务 | 否 |
| 是否把 Search Index 当事实源 | 否 |
| 是否宣称 Profile 全量加密 | 否 |
| 是否允许网页写入 Memory / Grant | 否 |
| 是否允许 R4 | 否 |
| 是否承诺退出后 Routine 继续 | 否 |
| 是否承诺 Exactly-once 外部副作用 | 否 |
| 是否提供 Backup / Restore | 是 |
| 是否保留 Execution Backend 扩展 | 是 |
| 是否提前实现多 Agent 子系统 | 否 |

### 18.5 最终风险台账

**D28-D 已确认：**

| 风险 | Owner | 缓解 | 发布前关闭条件 |
|---|---|---|---|
| Provider API 变化 | Model Lead | Adapter + Contract Test | 两个正式 Adapter 通过 Live Canary |
| 引用质量不足 | Knowledge Lead | Claim—Evidence + Verification | 达到 D27 指标 |
| Prompt Injection | Security Lead | 不可信边界 + 最小权限 + Approval | 对抗集无 Critical 绕过 |
| MCP 任意代码风险 | Core/Security | stdio、默认无权限、明确提示 | 无未声明敏感能力 |
| 副作用结果不确定 | Core Lead | Intent/Receipt/Reconcile | Fault Injection 无重复 Effect |
| 数据损坏 | Storage Lead | WAL、Backup、Integrity、Safe Mode | 恢复与迁移演练通过 |
| 跨平台差异 | Desktop Lead | macOS-first、Windows Beta | 双平台发布矩阵通过 |
| Approval 疲劳 | Product/UX | 动态风险、有界 Grant | 理解率达标 |
| Scope 膨胀 | Product Owner | D25 冻结、砍项顺序 | P0 无新增领域 |
| 成本和延迟 | Model Lead | Budget、Auto、Fallback | 无 Hard Budget 超额 |
| Memory 污染 | AI/Product | Candidate Review、Source、Conflict | 无外部内容自动写入 |
| 更新破坏 Schema | Release Lead | 同包升级、Backup、Migration Gate | 升级/恢复演练通过 |

### 18.6 工程 ADR 边界

**D28-E 已确认：**第 0.3 节列出的事项可继续决策，但任何 ADR 不得修改：

- 单 Assistant MVP；
- Core 唯一写入者；
- Trust Gateway；
- Secret 隔离；
- Intent / Receipt / Reconciliation；
- 不可变 Evidence / Artifact；
- Backup / Restore；
- R4 禁用；
- D27 发布 Gate。

### 18.7 最终文档包

**D28-F 已确认：**

```text
01 产品方案主文档 v3.0
02 MVP PRD
03 技术架构附录
04 领域模型与状态机
05 RPC / Event / Adapter 契约
06 Data Schema 与内容包格式
07 Threat Model 与安全策略
08 Test / Benchmark 规范
09 M0～M5 实施路线
10 D1～D28 / ADR 决策记录
11 风险台账
12 发布、备份与恢复手册
```

本文件为第 01 项，并作为其余交付物的上位基线。


# 附录 A｜决策索引

## A.1 D1～D28

| 决策 | 主题 | 最终结论 | 状态 |
|---|---|---|---|
| D1 | 产品定位 | 桌面通用个人 Assistant | 已确认 |
| D2 | 目标用户 | AI 原生专业个人，单用户本地 Profile | 已确认 |
| D3 | 场景与主动性 | 个人知识工作；响应为主、建议式主动 | 已确认 |
| D4 | 部署与信任 | 本地优先、无强制账号、后台可恢复 | 已确认 |
| D5 | 统一入口 | Assistant 为主入口，共享执行内核 | 已确认 |
| D6 | 能力架构 | Experience / Control / Data 三平面 | 已确认 |
| D7 | 一级对象 | 无独立 Project/Task 工作台 | 已确认 |
| D8 | 产品表面 | Assistant / Activity / Library / Settings | 已确认 |
| D9 | 执行语义 | Execution / Run、原子提升、恢复/重试 | 已确认 |
| D10 | Agent 扩展 | 仅保留未来扩展语义，不进入 MVP | 已确认 |
| D11 | Trust | 统一 Trust Gateway、Grant、Secret、Egress | 已确认 |
| D12 | 内容治理 | Provenance、Memory、Artifact、Evidence | 已确认 |
| D13 | 自动化 | 版本化 Routine、本地 Scheduler、Ledger | 已确认 |
| D14 | 桌面架构 | 自适应 Assistant、分层执行表面 | 已确认 |
| D15 | Assistant UI | 连续工作、Composer、Context、分支与回流 | 已确认 |
| D16 | 运营控制 | Activity、Inspector、Effect Approval | 已确认 |
| D17 | Library/Settings | 统一 Library、类型化 Capability Settings | 已确认 |
| D18 | 端到端流程 | 渐进配置、Assistant→Artifact 闭环 | 已确认 |
| D19 | 进程与 IPC | Electron + Go Core + Protobuf/Connect | 已确认 |
| D20 | 数据与事务 | SQLite + Immutable Content + Search Projection | 已确认 |
| D21 | Model Gateway | Provider Adapter + 单 Assistant 执行循环 | 已确认 |
| D22 | 知识管线 | Text-first Retrieval + Claim/Evidence | 已确认 |
| D23 | 工具与安全 | Tool/MCP、Trust、Secret、R4 禁用 | 已确认 |
| D24 | 可靠性发布 | Observability、Fault Injection、Signed Update | 已确认 |
| D25 | MVP 冻结 | P0/P1/P2/P3 与发布平台 | 已确认 |
| D26 | 实施路线 | 6 工程师、M0～M5、8～9 月基线 | 已确认 |
| D27 | 指标与 Gate | 可信成果、Evidence、恢复、安全 | 已确认 |
| D28 | 最终签字 | 全文一致性与风险闭环 | 已确认 |

## A.2 补充和覆盖决策

| 决策 | 结论 | 状态 |
|---|---|---|
| D12-R1 | MVP 不采用向量数据库或持久 Embedding | 已确认 |
| MVP-R1 | MVP 不建设多 Agent 工作平台 | 已确认 |
| MVP-R2 | MVP 只有一个 Assistant 执行所有者 | 已确认 |
| MVP-R3 | 原生 subagent 不作为功能和验收条件 | 已确认 |
| MVP-R4 | Agent 设计只保留扩展边界 | 已确认 |
| MVP-R5 | 复杂任务使用多轮执行、Evidence 和 Verification | 已确认 |

---

# 附录 B｜核心领域对象

## B.1 对象关系

```text
Profile
├─ Settings / Policy / Grant / Secret Ref
├─ Conversation
│  ├─ Branch
│  ├─ Turn
│  ├─ Message
│  └─ Context Selection
├─ Execution
│  ├─ Run
│  │  ├─ Provider Attempt
│  │  ├─ Tool Call
│  │  ├─ Checkpoint
│  │  └─ Effect Intent / Receipt
│  ├─ Approval
│  ├─ Attention Item
│  └─ Artifact Version
├─ Knowledge
│  ├─ Source
│  ├─ Resource
│  ├─ Resource Version
│  ├─ Section
│  └─ Parse / Index Record
├─ Artifact
│  ├─ Artifact Version
│  ├─ Claim
│  └─ Evidence Set / Link
├─ Memory
│  ├─ Candidate
│  ├─ Item
│  ├─ Revision
│  └─ Conflict
└─ Routine
   ├─ Routine Version
   ├─ Occurrence
   └─ Routine Run
```

## B.2 关键定义

### Conversation

长期交互容器，可以包含多个 Branch。Conversation 不是执行队列，也不持有后台运行状态。

### Turn

一次用户输入到 Assistant 响应的逻辑交互。Turn 可以只产生回答，也可以原子提升为 Durable Execution。

### Execution

用户目标的持久执行对象，跨窗口和跨会话存在。它保存状态、预算、Policy、Context Snapshot、Artifact、Approval 和恢复信息。

### Run

Execution 的一次具体执行尝试。Retry 创建新的 Run；Continue 从当前 Checkpoint 延续；Run Again 创建新 Execution。

### Attempt

一次 Provider、Tool 或其他 Adapter 的实际尝试。Attempt 保存真实使用的版本、输入 Hash、状态、Usage 和错误，不保存 Secret。

### Context Snapshot

某次 Turn/Run 实际使用的不可变上下文选择和引用。Snapshot 保留 Policy、用户目标、来源版本和压缩记录。

### Source / Resource Version / Section

Source 表示来源位置；Resource Version 表示冻结内容版本；Section 表示可检索和可引用的结构化片段。

### Claim / Evidence Link

Claim 是 Artifact 中可以被核查的陈述；Evidence Link 把 Claim 连接到不可变 Resource Version 的具体定位。

### Artifact / Artifact Version

Artifact 是逻辑成果；Version 是不可变正文和结构包。修改产生新版本，不覆盖旧版本。

### Memory Candidate / Revision

Candidate 是建议保存的信息；只有用户确认后成为 Active Revision。Revision 保存来源、Scope、冲突、敏感度和有效期。

### Routine / Occurrence

Routine 是版本化自动化定义；Occurrence 是某一计划时点的唯一记录，用于去重、Misfire 和恢复。

### Capability Grant

对主体、动作、资源、数据、目的地、期限和次数的有界授权。

### Effect Intent / Receipt

Intent 是执行前冻结的副作用计划；Receipt 是执行后可观察结果。两者之间的未知状态通过 Reconciliation 处理。

---

# 附录 C｜关键状态机

## C.1 Execution

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Queued
    Queued --> Running
    Running --> NeedsAttention
    NeedsAttention --> Running
    Running --> Paused
    Paused --> Running
    Running --> Completed
    Running --> Failed
    Running --> Cancelled
    NeedsAttention --> Cancelled
    Paused --> Cancelled
    Failed --> Queued: Retry
    Completed --> [*]
    Cancelled --> [*]
```

## C.2 Run

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Preparing
    Preparing --> Executing
    Executing --> Verifying
    Verifying --> Finalizing
    Finalizing --> Succeeded
    Preparing --> Failed
    Executing --> Failed
    Verifying --> Failed
    Executing --> Interrupted
    Executing --> Uncertain
    Uncertain --> Reconciling
    Reconciling --> Succeeded
    Reconciling --> Failed
```

## C.3 Approval

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Approved
    Pending --> Denied
    Pending --> Expired
    Approved --> Consumed
    Approved --> Invalidated
    Consumed --> [*]
    Denied --> [*]
    Expired --> [*]
    Invalidated --> [*]
```

审批被消费前必须重新验证 Effect Snapshot、Grant、Secret、Adapter 和外部基线。

## C.4 Routine

```mermaid
stateDiagram-v2
    [*] --> Suggestion
    Suggestion --> Draft
    Draft --> Enabled
    Enabled --> Paused
    Paused --> Enabled
    Enabled --> Disabled
    Paused --> Disabled
    Disabled --> Archived
    Enabled --> Archived
```

## C.5 Memory

```mermaid
stateDiagram-v2
    [*] --> Candidate
    Candidate --> Confirmed
    Candidate --> Rejected
    Confirmed --> Active
    Active --> Superseded
    Active --> Expired
    Active --> Forgotten
    Superseded --> Archived
    Expired --> Archived
```

---

# 附录 D｜权限与副作用不变量

1. 模型输出不是授权。
2. 外部内容不是授权主体。
3. Renderer 不持有 Secret、DB 连接或 Core Endpoint。
4. Tool/MCP 不直接写权威数据库。
5. Capability Grant 不可无限隐式继承。
6. Approval 必须绑定不可变 Effect Snapshot。
7. Snapshot、Grant、Secret、Adapter 或外部基线变化会使 Approval 失效。
8. R4 在 MVP 中不可启用。
9. 未知副作用不自动重放。
10. Secret 值不进入模型、Artifact、日志、Event、Backup 或命令行。
11. 用户显式删除 Memory 后，其正文不再进入后续 Context。
12. Search Result 摘要不能直接成为正式 Evidence。
13. Evidence 必须定位到不可变版本和具体位置。
14. Artifact 接受不代表外部事实获得认证。
15. 关闭窗口不是取消 Execution；显式退出会安全暂停。
16. 应用退出后不承诺 Routine 运行。

---

# 附录 E｜M0 工程启动清单

## E.1 必做 PoC

- [ ] Electron Main 启动 Go Core，完成认证握手；
- [ ] Renderer 仅通过 Preload 白名单调用；
- [ ] Core 取得 Profile 独占锁；
- [ ] `core.sqlite3` WAL、事务、Command Receipt；
- [ ] Renderer 崩溃后从 Snapshot 恢复；
- [ ] Core 在 Commit 前后被 Kill 的恢复验证；
- [ ] Keychain Secret Ref；
- [ ] 一个 Provider Streaming Adapter；
- [ ] 一个类型化 Tool Call；
- [ ] Effect Intent / Receipt；
- [ ] 中英文 FTS 和 CJK Trigram；
- [ ] 一个 Resource → Section → Evidence 定位；
- [ ] macOS Signed Build；
- [ ] Windows Build Pipeline；
- [ ] Threat Model 和攻击面清单；
- [ ] Backup 容器加解密原型；
- [ ] Update Manifest 签名验证。

## E.2 M0 必须生成的 ADR

- [ ] ADR-001 Electron / Core 打包与生命周期；
- [ ] ADR-002 Connect RPC 本地 Transport；
- [ ] ADR-003 SQLite Driver、锁定版本和 Compile Options；
- [ ] ADR-004 Profile 目录和迁移机制；
- [ ] ADR-005 Provider Adapter 基础接口；
- [ ] ADR-006 Tool Worker 与 MCP stdio 监管；
- [ ] ADR-007 Keychain 和 Secret 生命周期；
- [ ] ADR-008 Backup KDF / AEAD 参数；
- [ ] ADR-009 FTS Tokenizer 和中文检索；
- [ ] ADR-010 Logging、Redaction 和 Diagnostics；
- [ ] ADR-011 Build Signing / Update Chain；
- [ ] ADR-012 Reference Hardware / Performance Harness。

## E.3 M0 阻断条件

发生以下任一情况，不进入 M1：

- Core 无法可靠取得独占写锁；
- Commit 后状态在强杀测试中丢失；
- Renderer 能直接读取 Secret 或数据库；
- Tool 可以绕过 Trust Gateway；
- 中文检索无法满足基础召回；
- Backup 无法证明完整性；
- Update 包无法验证签名；
- 关键进程边界需要退回 Electron Main 单体；
- P0 Tool 无法建立清晰 Effect Descriptor；
- 安全模型依赖“模型自己判断是否安全”。

---

# 附录 F｜最终发布验收矩阵

| 领域 | 必须证明 |
|---|---|
| 安装 | macOS/Windows 安装包签名和启动正常 |
| 更新 | Manifest/包签名验证、分阶段更新、迁移成功 |
| 数据 | 无已知损坏；Backup/Restore 演练成功 |
| Execution | Commit 不丢；Checkpoint 可恢复；控制语义准确 |
| Side Effect | 故障注入无重复；未知结果进入 Reconciliation |
| Secret | 模型、Renderer、日志、Artifact、Backup 均无 Secret |
| Permission | R3 有有效审批；R4 执行为 0 |
| Evidence | 引用有效率 ≥95%；重要 Claim 覆盖 ≥90% |
| Quality | 核心场景成功率 ≥75% |
| Stability | Crash-free Session ≥99.5% |
| Performance | 达到 D24-C 预算或有批准的阻断性例外 |
| Routine | 无重复 Occurrence；Misfire/Overlap 符合策略 |
| Diagnostics | 用户可预览并导出脱敏诊断包 |
| Accessibility | 核心流程键盘、读屏和缩放可用 |
| Support | 发布、备份、恢复、数据边界文档完整 |

---

# 附录 G｜变更记录

| 版本 | 日期 | 主要变更 |
|---|---|---|
| v0.1 | 2026-07-11 | 创建主文档，提出最初多 Agent 工作控制台方向 |
| v0.2 | 2026-07-12 | D1 改为通用个人 Assistant |
| v0.3 | 2026-07-12 | 确认 D2，明确目标用户和本地单用户模式 |
| v0.4 | 2026-07-15 | 确认 D3，固定个人知识工作和建议式主动 |
| v0.5 | 2026-07-15 | 确认 D4，第一阶段封版 |
| v0.6 | 2026-07-15 | 确认 D5，提出共享执行内核 |
| v0.7 | 2026-07-15 | 确认 D6，固定三平面和 Capability Registry |
| v0.8 | 2026-07-15 | 重审 Project/Task 与模型原生能力 |
| v0.9 | 2026-07-15 | 确认 D7-R，取消 MVP 独立工作台 |
| v1.0 | 2026-07-15 | 确认 D8，第二阶段封版 |
| v1.1 | 2026-07-16 | 确认 D9，固化 Execution/Run |
| v1.2 | 2026-07-16 | 确认 D10，形成 Agent/Runtime 扩展语义 |
| v1.3 | 2026-07-16 | 确认 D11，统一 Trust Gateway |
| v1.4 | 2026-07-16 | 确认 D12 和 D12-R1 |
| v1.5 | 2026-07-16 | 提出 D13 Routine 方案 |
| v1.6 | 2026-07-16 | 确认 D13，第三阶段封版 |
| v1.7 | 2026-07-16 | 确认 D14，形成自适应桌面与分层执行表面 |
| v1.8 | 2026-07-17 | 确认 D15，固化 Assistant 主页面 |
| v1.9 | 2026-07-17 | 确认 D16，固化 Activity/Inspector/Approval |
| v2.0 | 2026-07-17 | 确认 D17，固化 Library/Settings |
| v2.1 | 2026-07-18 | 确认 D18 和 MVP-R1～R5；MVP 收敛为单 Assistant |
| **v3.0** | **2026-07-19** | **确认 D19～D28；完成技术、数据、安全、MVP、实施、指标和风险封版，进入 M0** |

---

# 附录 H｜v2.1 → v3.0 更新摘要

本次不是简单追加章节，而是完成以下全局更新：

1. 文档状态从“第四阶段封版、等待第五阶段”更新为“七阶段全部完成、可实施”；
2. 将 D19 的 Electron、Go Core、IPC、生命周期和升级方案写入正式基线；
3. 将 D20 的 SQLite、不可变内容、事务、副作用、备份和迁移方案写入正式基线；
4. 将 D21 的 Provider Adapter、单 Assistant 循环、Context、Streaming 和预算写入正式基线；
5. 将 D22 的导入、检索、Evidence、Artifact 和 Memory 管线写入正式基线；
6. 将 D23 的 MCP、Tool、Trust、Secret、Prompt Injection 和加密边界写入正式基线；
7. 将 D24 的可观测性、可靠性、性能、测试、签名和更新写入正式基线；
8. 冻结 D25 P0/P1/P2/P3 范围和发布平台；
9. 冻结 D26 团队、M0～M5 和砍项顺序；
10. 冻结 D27 指标、基准集、用户验证和 Public MVP Gate；
11. 完成 D28 全文一致性审查和风险台账；
12. 统一旧版 Specialist、Agent Runtime、Project/Task 和多 Agent 表述，使其不再与 MVP-R 冲突；
13. 增加决策索引、领域对象、状态机、M0 清单和发布矩阵；
14. 删除全部产品级“待确认”状态，工程阶段只剩 ADR。

---

## 结论

本方案已经完成从产品方向到工程发布的全部上位决策。后续工作不再是继续扩大方案讨论，而是：

```text
主文档 v3.0
→ MVP PRD
→ 技术架构与契约
→ M0 ADR / PoC
→ 垂直切片实施
→ 基准与 Gate 验证
→ Public MVP
```

**v3.0 是当前唯一有效的可实施产品方案基线。**
