# Phase UX0｜UI/UX 方案设计与交付基线

- **计划基线：3 周，可与 M0 后半段并行**
- **启动条件：产品方案 v3.0 已封版；M0-02、M0-03、M0-04、M0-05 已形成可评审草案**
- **进入 M1 的前置 Gate：M0 PASS + UX0 PASS**
- **阶段性质：产品交互与视觉实现基线，不替代任何功能 Phase 的真实实现和测试**

## 1. 为什么单独设置 UX0

产品方案已经确认 D14～D18 的桌面信息架构、Assistant 主页面、Activity/Inspector/Approval、Library/Settings 和核心端到端流程，但这些仍属于产品级体验决策，不足以直接指导前端逐像素、逐状态实现。

UX0 的职责是把已确认的产品语义转化为可编码、可测试、可追踪的 UI/UX 交付物。它解决以下风险：

1. M1 开始后才临时决定视觉语言、布局和组件，导致返工；
2. 只设计成功路径，遗漏 Loading、Empty、Partial、Failed、Offline、Needs Attention、Permission Denied、Approval Invalidated、Safe Mode 等状态；
3. UI 控件与 Core 状态机、权限和恢复语义不一致；
4. Approval、数据外发、Secret、Evidence 和不可逆风险被视觉弱化；
5. 各阶段各自发明组件和交互，造成设计系统失控；
6. Accessibility 和键盘操作被推迟到 M5 才补救。

UX0 可以在 M0 进行高风险技术验证的同时启动，但 M1 的产品化 UI 开发不得在 UX0 Gate 通过前开始。

## 2. 阶段目标

1. 将 D14～D18 和 P0 用户故事转化为完整的信息架构、用户流程、页面与状态清单；
2. 定义桌面窗口、导航、内容层级、布局断点、密度和响应式行为；
3. 完成 Assistant、Activity、Library、Settings 四入口的低保真全覆盖；
4. 完成 M1 关键路径的高保真设计和可交互原型；
5. 为 M2～M4 的 Execution、Approval、Evidence、Artifact、Memory、Routine、MCP、Backup 等复杂界面建立可扩展交互模式；
6. 建立 Design System 基础、Design Token、组件状态、内容设计和错误文案规范；
7. 建立键盘、焦点、读屏、缩放、对比度和减少动态效果的 Accessibility 基线；
8. 建立设计交付、设计变更、视觉回归、设计 QA 和可用性验证机制；
9. 证明设计与 Electron/React、Core 状态机、RPC/Event、权限和恢复约束可实现。

## 3. 本阶段可改范围

允许确定和调整：

- 视觉语言、字体层级、色彩、间距、圆角、图标、阴影和动效；
- 组件库、Design Token 组织、主题策略和样式工程方案；
- 四入口内部的导航细节、页面层级、面板宽度、响应式断点和信息密度；
- Composer、消息、卡片、表格、树、详情面板、Dialog、Drawer、Toast、Notification 的交互形式；
- 空状态、错误、恢复、权限、预算、数据外发、风险和帮助文案；
- 快捷键、焦点顺序、键盘操作、缩放和读屏标签；
- 非关键动效、过渡和加载反馈。

不得改变：

- 一级入口固定为 Assistant、Activity、Library、Settings；
- Activity 是关注优先的运营收件箱，不是 Project/Task 看板；
- 单一 Assistant MVP，不出现 Agent/Specialist/Team/Project/Task/Workflow Builder 页面；
- Conversation、Turn、Execution、Run、Approval、Artifact、Evidence、Memory、Routine 的产品语义；
- Continue、Retry、Run Again、Abort RPC、Stop Generation、Pause、Cancel 的区别；
- Approval 必须准确展示动作、目标、数据、目的地、账号、风险和可逆性；
- Secret、Core Endpoint、数据库和任意文件能力不得暴露给 Renderer；
- 未知副作用必须显示为需要核对，不能设计成“自动重试”；
- Search Result 摘要不能伪装为 Evidence；
- 关闭窗口、显式退出、休眠、恢复和 Safe Mode 的既定语义；
- R4 动作在 MVP 中禁用。

## 4. 必须产出的设计交付物

UX0 必须在仓库或受版本管理的设计空间中形成以下交付物，并在 `PROTOTYPE_HANDOFF_INDEX.md` 中记录来源、版本、更新时间和导出路径：

```text
docs/design/UI_UX_DESIGN_BRIEF.md
docs/design/INFORMATION_ARCHITECTURE_AND_NAVIGATION.md
docs/design/USER_FLOWS_AND_STATE_INVENTORY.md
docs/design/DESKTOP_LAYOUT_AND_RESPONSIVE_SPEC.md
docs/design/DESIGN_SYSTEM_FOUNDATIONS.md
docs/design/COMPONENT_AND_INTERACTION_SPEC.md
docs/design/CONTENT_DESIGN_AND_ERROR_COPY.md
docs/design/ACCESSIBILITY_AND_KEYBOARD_SPEC.md
docs/design/UI_ACCEPTANCE_AND_VISUAL_REGRESSION_SPEC.md
docs/design/PROTOTYPE_HANDOFF_INDEX.md
docs/design/DESIGN_TRACEABILITY_MATRIX.md
docs/design/USABILITY_TEST_REPORT_UX0.md
```

设计源可以使用 Figma、Penpot 或其他团队工具，但必须满足：

- 有固定版本或可追踪变更记录；
- 关键页面和组件可导出为 PNG/PDF/SVG 或等价静态产物；
- 交互原型链接、访问权限和失效替代方案有记录；
- 设计文件不是唯一事实源，关键语义和状态必须在仓库文档中可读；
- 不允许只交付截图而缺少状态、行为、数据和权限说明。

## 5. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 主要测试/证据 |
|---|---|---|---|---|
| UX0-01 | 设计基线审计与 Design Brief | D14～D18/P0 追踪、目标用户、设计原则、非目标、关键风险 | 不重新打开产品方向；每个 P0 体验领域有设计 Owner 和优先级 | 基线追踪检查；范围关键词审计；产品评审 |
| UX0-02 | 核心用户旅程与任务流 | 首次配置、Ask、Stop/Retry/Branch、长任务、Approval、Research、Artifact、Memory、Routine、Backup 流程 | 正常、取消、失败、恢复、权限和数据外发路径均覆盖 | Journey walkthrough；异常路径覆盖矩阵 |
| UX0-03 | 信息架构与导航 | 四入口 IA、二级导航、返回/深链、Recent/Attention、面包屑或上下文定位规则 | Activity 不变成任务看板；Library/Settings 不重复事实源 | Tree test；导航任务测试；范围负向检查 |
| UX0-04 | UI 状态清单与领域映射 | 页面/组件状态矩阵，映射 Core State/Event/Command/权限 | 每个可见状态有数据来源、允许动作、空/错/恢复状态；无虚假按钮 | State coverage review；状态机反向检查；乱序/重放演练 |
| UX0-05 | 桌面壳、窗口与响应式布局 | 窗口最小/默认/宽屏布局、侧栏、主区、Inspector、Drawer/Dialog、Tray 恢复 | 关键内容不因缩放/窄窗丢失；关闭窗口与退出区分 | 多尺寸走查；200% 缩放；窗口生命周期原型 |
| UX0-06 | 首次配置与 Provider Settings 高保真 | Profile、数据位置、Provider、Key 输入、连接测试、模型选择、失败恢复 | 15 分钟内可完成首次回答；Secret 只显示掩码/引用；错误可恢复 | 交互原型；任务完成率；错误理解测试 |
| UX0-07 | Assistant/Composer/Conversation 高保真 | 首页、Conversation、Composer、附件/Context、Streaming、Partial、Error、Usage、Branch | 不展示隐藏 CoT；Stop/Retry/Branch 语义清晰；失败保留已提交内容 | 原型可用性；流式状态走查；XSS/长内容视觉样例 |
| UX0-08 | Activity/Execution/Approval 模式 | Inline Card、Activity Item、Inspector、Needs Attention、Approval Review、Reconcile 状态 | 控制与 Runtime 能力一致；审批关键信息不可弱化；未知副作用不提供直接重放 | 高风险情景认知走查；审批理解测试；焦点顺序检查 |
| UX0-09 | Knowledge/Evidence/Artifact 模式 | Source-first Library、状态、Locator、Claim/Evidence、冲突、Artifact Version、审阅/修订 | 搜索摘要与 Evidence 视觉区分；来源可定位；版本与失效可解释 | 研究原型任务；引用定位测试；信息密度评审 |
| UX0-10 | Memory/Routine/MCP/Backup 模式 | Candidate Review、Conflict/Forget、Routine Editor、Occurrence、MCP Beta、Backup/Restore/Safe Mode | 高风险或高级能力有清晰边界；Routine 不自动启用；Restore 风险可理解 | 情景走查；时间/恢复状态原型；安全文案评审 |
| UX0-11 | Design System Foundations | Color/Typography/Spacing/Radius/Elevation/Icon/Motion/Focus Tokens、主题与平台差异 | Token 可映射到代码；不以颜色作为唯一状态信号；平台差异有规则 | Token lint 方案；对比度检查；前端可行性 Spike |
| UX0-12 | 组件与交互规范 | Button/Input/Select/Menu/Dialog/Drawer/Tabs/Table/Tree/Card/Message/Badge/Toast/Skeleton 等状态 | Default/Hover/Focus/Pressed/Disabled/Loading/Error/Selected 覆盖；危险操作层级明确 | 组件状态矩阵；Storybook/静态 Spike；视觉基线 |
| UX0-13 | 内容设计与安全/隐私文案 | 命名、语气、错误、权限、数据外发、预算、风险、空状态、帮助文案 | 不用模糊词隐藏目的地/副作用；用户能理解下一步和后果 | 文案走查；术语一致性；5 秒理解测试 |
| UX0-14 | Accessibility 与键盘规范 | 语义结构、焦点、快捷键、读屏、缩放、对比度、减少动态效果 | M1 关键路径可全键盘完成；焦点不丢失；关键状态可被读屏感知 | 自动检查方案；人工键盘/读屏走查；对比度报告 |
| UX0-15 | 可交互原型与形成性测试 | M1 高保真原型、M2～M4 中保真关键流、测试脚本、问题分级和修订 | 至少 5 名代表性参与者或非项目成员；无未解决 Critical UX 问题 | 任务完成率、关键错误、Approval 理解、观察记录 |
| UX0-16 | 交付、变更和 Design QA 机制 | Handoff Index、Traceability、Design Change Record、视觉回归和阶段设计 QA 规则 | 每个 M1 任务能定位到页面/组件/状态；后续变更可追踪 | 前端/产品联合签字；抽样实现 Spike；链接完整性 |
| UX0-17 | UX0 Gate | UX0 Gate 报告、已知设计债、M1 Ready 清单、M2～M4 Design Backlog | 所有硬验收项有证据；未决项不阻塞 M1 或明确 BLOCKED | Gate 复核；交付物完整性；负向范围检查 |

## 6. 阶段验收条件

UX0 Gate 必须全部满足：

- [ ] D14～D18、P0 用户故事和 M1～M4 主要用户表面已建立设计追踪；
- [ ] Assistant、Activity、Library、Settings 四入口均有完整低保真结构和状态清单；
- [ ] M1 的首次配置、Provider Settings、Ask/Streaming、Stop/Retry/Branch、Recent/Activity 已完成高保真和可交互原型；
- [ ] M2 的 Execution/Inspector/Approval/Reconciliation、M3 的 Evidence/Artifact、M4 的 Memory/Routine/Backup/MCP 至少有中保真关键流程和状态规范；
- [ ] 每个 UI 状态都能映射到 Core Query/Command/Event 或明确的本地临时展示状态；
- [ ] Loading、Empty、Partial、Failed、Offline、Needs Attention、Permission Denied、Approval Invalidated、Budget Exhausted、Reconciliation Required、Safe Mode 均有设计；
- [ ] Design Token、核心组件状态、布局断点和平台差异已定义并通过前端可行性评审；
- [ ] 关键流程具备键盘、焦点、读屏、缩放和对比度规范；
- [ ] Approval 原型准确展示动作、目标、数据、账号、目的地、可逆性和授权范围；
- [ ] 形成性测试至少完成 5 次；关键任务完成率达到 80% 或以上；无未解决 Critical UX 问题；Approval 关键信息理解率达到 80% 或以上；
- [ ] 设计中未出现 Agent/Specialist/Project/Task/Workflow Builder 或其他 P0 外页面；
- [ ] 设计交付物有版本、导出、链接和失效替代方案；
- [ ] M1 Frontend Owner、Product Owner 和 UX Owner 已完成交付评审；
- [ ] 已生成 `UX0_GATE.md`，结论为 PASS。

UX0 的原型、Storybook Spike 或静态页面不代表 M1 功能完成。M1 仍必须使用真实 Core 状态、持久化、权限、恢复和自动化测试完成垂直切片。

## 7. 测试与验证方式

### 设计追踪与一致性

- D14～D18/P0 → Journey → Screen → Component → State → Mx Task 的追踪检查；
- Core 状态机、错误码、Event、权限和 UI 状态双向映射；
- 产品范围负向关键词和页面清单审计；
- 术语、状态名、按钮动词和错误文案一致性检查。

### 原型可用性

- 首次配置和首次回答；
- 流式回答中 Stop、失败后 Retry、编辑历史创建 Branch；
- 识别 Needs Attention 并处理 Approval；
- 判断 Approval 的动作、数据、目的地和风险；
- 从 Evidence 跳转到冻结来源；
- 审阅并修订 Artifact；
- 创建/暂停 Routine；
- 执行 Backup/Restore 风险确认。

记录任务完成率、耗时、误操作、帮助请求、关键理解题和观察，不只记录主观偏好。

### Accessibility

- 键盘完整路径、焦点顺序、焦点陷阱和焦点恢复；
- 读屏语义、Live Region、状态变化和错误关联；
- 200% 缩放、最小窗口、长文本、中英文混排；
- 文本/非文本对比度、非颜色状态信号、减少动态效果；
- macOS/Windows 常用快捷键冲突检查。

### 技术可行性

- Electron 窗口/Tray/Deep Link/Notification 与设计一致性 Spike；
- React 组件库、Token、主题和安全 Markdown 渲染 Spike；
- 长 Conversation、流式 Delta、Inspector 和大型表格性能样例；
- Visual Regression 基线和截图环境可重复性验证。

## 8. 阶段出口与后续设计工作

UX0 通过后：

```text
M0 PASS + UX0 PASS
→ M1 实现 Design System 与 Assistant 垂直切片
→ M2 对 Execution / Trust 进行设计增量和实现
→ M3 对 Research / Evidence / Artifact 进行设计增量和实现
→ M4 对 Memory / Routine / MCP / Backup 进行设计增量和实现
→ M5 完成跨平台一致性、Accessibility 与 UX Hardening
```

UX0 不要求一次性完成所有后续页面的最终高保真。原则是：

- M1 关键路径在 UX0 冻结到可实施级；
- M2～M4 在 UX0 建立模式和中保真骨架，并在对应 Phase 开始前完成设计增量；
- 任何影响产品语义、安全、数据、权限或阶段 Gate 的 UI 变更必须写 Design Change Record；
- 纯视觉微调可以在对应 Phase 内完成，但必须同步设计源、组件规范和视觉回归基线。
