# Phase M1｜Ask：Assistant 垂直切片

- **计划基线：6 周**
- **前置 Gate：M0 PASS + UX0 PASS**
- **用户价值：用户能够安装应用、配置自己的 Provider、提问并获得可恢复的流式回答**

## 1. 阶段目标

1. 按 UX0 已批准的 Design System、布局、组件和状态规范，建立 Assistant、Activity、Library、Settings 四入口的可运行桌面壳；
2. 完成单 Profile 的渐进式首次配置和 Provider/Model Settings；
3. 实现 Conversation、Branch、Turn、Message、附件和显式 Context 范围；
4. 完成 Core 权威的 Streaming、Usage、Provider Attempt 和错误处理；
5. 支持重启后恢复 Conversation，Renderer 可无状态重建；
6. 至少完成两个正式 Provider Adapter 的基础问答能力；
7. 建立可持续的组件文档、Visual Regression、Accessibility 和 Design QA 基线。

M1 不要求完整 Durable Execution、Tool 副作用、Knowledge 导入、Artifact、Memory 或 Routine，但其数据和接口不得阻碍后续阶段。

## 2. 本阶段可改范围

允许调整：实现级状态管理、路由、样式工程、组件内部结构、模型列表缓存、消息渲染库和附件预览技术。视觉语言、导航、Composer、文案和组件行为应以 UX0 为基线；需要改变关键流程、状态、风险表达或 Accessibility 时，必须提交 UI 设计变更记录并同步设计源。

不得改变：四个一级入口、单 Assistant、无强制产品账号、Provider Key 只存 Keychain、Core 权威消息提交、Conversation 历史不可原地改写、用户编辑历史消息必须创建分支、Renderer 不直接调用 Provider。

## 3. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 测试方式 |
|---|---|---|---|---|
| M1-01 | M1 详细设计与 UX0 交付映射 | Assistant/Conversation API、UI 状态、错误与流式序列图、迁移 v2、Screen/Component/State/Copy 追踪 | 与 M0 契约和 UX0 兼容；明确 partial/final message 语义；无未记录设计缺口 | Product/UX/Frontend 走查；契约编译；追踪矩阵检查 |
| M1-02 | Design System 实现、桌面壳与四入口 | Token、主题、核心组件 Harness、Assistant/Activity/Library/Settings 路由、窗口/Tray、响应式布局 | 无 Agent/Project/Task 页面；关闭窗口与显式退出语义区分；禁止散落硬编码样式 | 组件状态测试；Visual Regression；导航 E2E；窗口生命周期 |
| M1-03 | Profile 与渐进式首次配置 | 按 UX0 原型实现数据位置、Profile 创建、Provider 引导、首次回答入口 | 不强迫配置高级能力；核心能力无产品账号；关键任务与原型一致 | 新装/重装/损坏路径 E2E；可用性回放；可访问性检查 |
| M1-04 | Provider/Model Settings | Provider CRUD、Keychain Secret Ref、模型发现/手填、连接测试、固定模型选择 | UI 只能看到 secret_ref/掩码；删除/失效 Key 有清晰状态 | Fake Keychain；认证失败；Secret 扫描；设置重启恢复 |
| M1-05 | Conversation 领域模型 | Conversation、Branch、Turn、Message、乐观并发、分页 Query | 历史不可原地覆盖；编辑旧消息创建新 Branch | Schema/迁移测试；分支属性测试；并发版本冲突 |
| M1-06 | Composer 与上下文选择 | 文本、文件/目录选择入口、附件记录、显式 Context 范围、输出偏好占位 | Renderer 不直接读任意文件；通过 OS Picker 和 Core 受控引用 | Path grant stub；取消 Picker；大附件元数据；E2E |
| M1-07 | Core Streaming 管线 | ModelRequest、Provider Attempt、Delta 合并、final/partial commit、Stop Generation | Delta 不是权威；中断不伪装 final；Stop 与 Cancel Execution 不混用 | Fake Provider 全事件矩阵；断流/重复 Delta/乱序测试 |
| M1-08 | Assistant 消息体验 | 流式文本、阶段状态、错误卡、重试 Turn、复制/分支、Markdown 安全渲染、长内容/代码/引用样式 | 不展示隐藏 CoT；HTML/链接安全；失败保留已提交消息；Partial/Failed/Offline 状态可理解 | XSS Fixture；流式 UI E2E；Visual Regression；键盘/读屏 |
| M1-09 | Usage 与 Provider 透明度 | Provider/Model、Token、费用估算、耗时、Attempt 历史 | 展示真实使用记录；日志不含正文/Secret | Usage 契约；缺失 Usage；费用精度/时区测试 |
| M1-10 | 基础 Activity 与 Recent | 最近 Conversation、运行中 Turn、失败/认证 Attention、通知去重基础 | Activity 是投影，不复制业务状态；徽标只计未解决关注项 | Projection 重建；重复事件；已解决 Attention 测试 |
| M1-11 | 第二个正式 Provider Adapter | OpenAI 与 Anthropic（或按基线替代顺序）基础 Streaming | 两个 Adapter 通过同一规范化契约；厂商私有会话非事实源 | Live Canary（专用测试 Key）+ Fake Contract；限流/错误 |
| M1-12 | M1 端到端、Design QA 与 Gate | 安装→Profile→Provider→Ask→Stream→Stop/Retry/Branch→Restart；设计追踪、视觉基线和 Accessibility 报告 | macOS 主路径稳定；无 Secret 泄露；Core/Renderer 可恢复；关键页面无未批准设计偏差 | 全链 E2E、崩溃恢复、安装冒烟、Visual Regression、设计 QA、日志扫描 |

## 4. 阶段验收条件

- [ ] 新用户可在 15 分钟内创建 Profile、配置 Provider 并获得有效回答；
- [ ] 至少两个正式 Provider Adapter 可完成基础 Streaming；
- [ ] Conversation、Branch、Turn、Message 均由 Core 持久化；
- [ ] 编辑历史消息创建 Branch，不修改旧历史；
- [ ] Stop Generation 只停止当前 Provider Attempt，不误取消未来 Execution；
- [ ] 流中断后消息为 `partial` 或明确失败，不伪装最终答案；
- [ ] 重启 Desktop/Core 后 Conversation、Usage 和 Attempt 记录仍在；
- [ ] Renderer 崩溃可在目标时间内重建当前页面；
- [ ] Secret 不进入 Renderer、数据库正文、事件、日志和诊断；
- [ ] Activity 可展示需要处理的 Provider 认证失败和最近工作；
- [ ] Assistant 主路径具备完整键盘操作、明确焦点、200% 缩放和读屏标签；
- [ ] M1 页面、组件、状态和文案可追踪到 UX0，关键偏差均有已批准设计变更记录；
- [ ] Design Token 和核心组件状态已落地，无未说明的颜色/间距/危险动作样式分叉；
- [ ] 核心页面 Visual Regression 基线可重复生成并通过；
- [ ] E2E 主路径连续运行通过，未发现数据损坏。

## 5. 测试方式

### 单元/属性

Conversation 分支、乐观并发、消息状态、Usage 归一化、错误分类、Activity Projection、Markdown Sanitization、Design Token 和组件状态。

### 契约

Provider Adapter、Keychain、RPC、Event Stream、模型能力元数据、Stop Generation。

### 集成/E2E

新装、首次配置、无效 Key、流式回答、网络中断、重试、分支、重启、Renderer 崩溃、Core 有界重启、窗口关闭/重新打开；按最小/默认/宽屏窗口和 200% 缩放运行关键路径。

### 安全

Renderer XSS、恶意 Markdown/HTML、IPC Sender 欺骗、Secret/Token 日志扫描、Provider 错误正文脱敏；危险动作和数据外发文案不得被截断或视觉弱化。

### 性能

记录冷启动、Tray 恢复、首 Token 增量开销、长 Conversation 渲染、组件截图和布局稳定性基线；M1 允许未达最终预算，但必须有可复现测量与回归阈值。

## 6. 阶段出口

生成 `M1_GATE.md`。通过标准是：

```text
安装
→ 配置 Provider
→ 提问
→ 获得流式回答
→ 停止/重试/分支
→ 重启后保留 Conversation
```

M1 不得用临时 Renderer 状态、直接厂商 SDK、未持久化 Provider Session、UX0 原型或只有 Storybook 的静态组件伪造闭环。
