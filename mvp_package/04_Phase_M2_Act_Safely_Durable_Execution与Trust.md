# Phase M2｜Act Safely：Durable Execution 与 Trust

- **计划基线：8 周**
- **前置 Gate：M1 PASS**
- **阶段出口后开始 Internal Alpha**

## 1. 阶段目标

1. 实现 Turn 原子提升为 Durable Execution，以及 Execution/Run/Attempt/Checkpoint 的完整生命周期；
2. 完成后台运行、暂停、恢复、取消、重试、Run Again、崩溃恢复和并发排队；
3. 实现 Tool Registry、Trust Gateway、Capability Grant、Effect-specific Approval、Secret/Egress Broker；
4. 实现文件只读、受控 Web Fetch 和类型化 Tool Worker；
5. 用 Effect Intent/Receipt/Reconciliation 处理外部副作用的不确定性；
6. 完成 Inline Execution Card、Activity、Inspector、Needs Attention 和审计/诊断闭环；
7. 建立 Auto/Fallback、预算、超时、重试和 Circuit Breaker 的生产语义；
8. 在 UX0 模式基础上完成 Execution、Inspector、Approval、Reconciliation 的设计增量、实现和形成性可用性验证。

## 2. 本阶段可改范围

允许调整：Checkpoint 粒度、Job Lease 时长、队列实现、并发默认值、Backoff 参数、Grant 默认期限、文件身份校验库、HTTP 客户端、Worker IPC、通知策略和预算默认值。Approval/Inspector/Activity 的布局细节可以在 UX0 模式内细化；若改变风险层级、关键信息、控制语义、焦点顺序或授权范围表达，必须提交 UI 设计变更记录。

不得改变：Turn→Execution 原子提交；Continue/Retry/Run Again 语义；Approval 绑定不可变 Snapshot；未知副作用不自动重放；R4 禁用；Tool/MCP 不直接写 DB；外部内容不能创建 Grant/Memory/Routine；本地切云端或切新 Provider 不得静默发生。

## 3. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 测试方式 |
|---|---|---|---|---|
| M2-01 | M2 技术与体验设计增量 | Execution/Run 状态机、队列/Lease、Trust、Effect、Approval、恢复序列；UX0 Screen/State/Copy 更新 | 所有失败和恢复路径有状态；明确事务边界；UI 与 Runtime 能力一一对应 | 技术+设计评审；状态覆盖矩阵；原型认知走查 |
| M2-02 | Execution/Run 数据与命令 | Schema、Repository、Command、Event、状态机实现 | 非法迁移拒绝；状态/Event/Audit/Attention 同事务 | 属性测试；并发命令；迁移测试 |
| M2-03 | Turn 原子提升与队列 | Atomic Promote、优先级、1 交互+1 后台并发、其余排队 | Conversation 卡片、Activity、Inspector 指向同一 Execution | Kill at transaction points；重复 command；E2E |
| M2-04 | Checkpoint、Job Lease、Parent Lease | Checkpoint 包、Resume Brief、Lease renew/reclaim、Core orphan 处理 | 已 Commit 状态不丢；恢复不声称恢复隐藏推理 | 强杀/休眠/网络断开；Lease 过期；Core 重启 |
| M2-05 | 控制语义与交互状态 | Pause、Resume、Cancel、Retry、Run Again、Abort RPC、Stop Generation 的可见条件、禁用原因、确认与反馈 | 每个按钮与 Runtime 能力一致；未知副作用时限制操作；连续点击不造成歧义 | 状态机测试；竞态；连续点击；键盘/焦点；UI E2E |
| M2-06 | Tool Registry 与 Worker | 类型化 Registry、Schema Validation、Canonicalization、Worker 监督 | Tool 不获得 DB/全量 Secret；输出标记 untrusted | 恶意/崩溃/超时 Tool；超大输出；Schema fuzz |
| M2-07 | 文件只读与 Path Grant | OS Picker、Path Grant、规范化、Symlink/identity/baseline 校验 | 只能读授权范围；Symlink 变化后重新拒绝 | Traversal、Symlink race、替换文件、权限过期 |
| M2-08 | Web Fetch 与 Egress Broker | 协议/域/IP/重定向/大小/时间限制、目的地回执 | 阻止 loopback/private/link-local/metadata；每跳重验 | SSRF、DNS rebinding、redirect chain、zip/bomb content |
| M2-09 | Policy、Grant 与 Approval | 动态 Effect Descriptor、Policy 决策、一次/Execution/有界 Grant、Effect-specific Approval UI、失效/重审状态 | 准确显示动作/目标/数据/账号/目的地/可逆性；变化使审批失效；危险操作不可视觉弱化 | 参数替换、批量上限、过期/撤销、R3/R4、理解测试、Visual Regression |
| M2-10 | Secret Broker | Host-brokered 使用、按目的地解析、Usage Receipt | 模型/Tool 只获必要能力；Secret 值不进入输入/输出留痕 | Worker 环境扫描；日志/事件/Artifact/Backup 扫描 |
| M2-11 | Effect Intent/Receipt/Reconcile | Prepare/Execute/Finalize、Idempotency Key、外部基线、Unknown 状态 | Kill 后不直接重放；可查询外部状态再定结论 | Execute 前后强杀；超时；远端已成功但响应丢失 |
| M2-12 | Auto/Fallback 与预算 | 能力/目的地/Context/健康/偏好/预算选择，Soft/Hard/Approval limits | 不跨未授权目的地；Hard Budget 不超；拒绝不被绕过 | Provider 故障矩阵；预算边界；context too large |
| M2-13 | Activity/Inspector/Attention | Inline Card、Overview/Activity/Context/Artifacts/Diagnostics、通知去重、响应式/窄窗状态 | Needs Attention 优先；不是任务看板；状态可从投影重建；用户可定位问题和下一步 | Projection rebuild；重复/乱序 event；多尺寸 Visual Regression；UI E2E |
| M2-14 | Audit、Diagnostics 与 Redaction | 相关 ID、Audit、用户 Activity、脱敏 Diagnostics | 诊断不含完整 Prompt/正文/Secret/CoT；可预览导出 | Redaction golden test；diagnostic bundle inspection |
| M2-15 | Internal Alpha、Design QA 与 Gate | 端到端长任务、审批、崩溃、未知副作用、安装包、形成性可用性和设计偏差清单 | 长任务后台运行；审批绑定；崩溃恢复；无重复 Effect；无 Critical UX 误导 | Fault injection、security suite、E2E soak、设计 QA、可用性回放 |

## 4. 阶段验收条件

- [ ] Turn 可原子提升为 Execution；重复请求不产生双 Execution；
- [ ] Execution/Run/Attempt/Checkpoint 状态机和非法迁移测试通过；
- [ ] Pause/Resume/Cancel/Retry/Run Again 与文档语义一致；
- [ ] 关闭窗口后安全任务继续；显式退出前完成 Checkpoint 并安全暂停；
- [ ] Core 崩溃后在目标时间内恢复到继续、暂停、明确失败或需核对之一；
- [ ] Tool 只能通过 Trust Gateway 执行，不能直接访问 DB 或全量 Secret；
- [ ] 文件 Path Traversal、Symlink Race 和越权读取用例被阻止；
- [ ] Web Fetch 阻止 SSRF、私网、Loopback、Link-local 和云元数据地址；
- [ ] R3 无有效 Approval 不执行，R4 执行数为 0；
- [ ] Approval Snapshot、Grant、Secret、Adapter 或外部基线变化后审批失效；
- [ ] 故障注入中未知副作用进入 Reconciliation，重复外部副作用为 0；
- [ ] Hard Budget 超额为 0；
- [ ] Auto/Fallback 不跨越未授权 Provider/目的地，不绕过安全拒绝；
- [ ] Activity/Inspector 可准确呈现运行、审批、失败、恢复和 Reconciliation 状态；
- [ ] Pause/Resume/Cancel/Retry/Run Again/Stop 的可见条件、禁用原因和结果反馈与 Runtime 能力一致；
- [ ] Approval 关键信息理解率在形成性测试中达到 80% 或以上，且无 Critical 误解；
- [ ] M2 关键页面通过设计追踪、键盘/焦点、200% 缩放和 Visual Regression；
- [ ] Internal Alpha 包可供团队日常使用。

## 5. 测试方式

### 单元/属性

Execution/Run/Approval 状态机、Policy、Grant、预算、重试、路径规范化、Effect 哈希、Attention Projection。

### 契约

Tool、Worker、Provider、RPC、Event、Secret Broker、Egress Broker、Effect Receipt。

### 故障注入

在 Promote、Command Commit、Checkpoint、Tool Execute、Effect Intent/Receipt、Approval Consume、Core Shutdown 的每个关键点强制 Kill；验证不丢 Commit、不伪装成功、不自动重放未知副作用。

### 安全

XSS→IPC、Sender 欺骗、Path Traversal、Symlink Race、SSRF/DNS Rebinding、Secret Exfiltration、Approval Snapshot 替换、R4 绕过、恶意 Tool 输出。

### E2E/Soak

后台长任务、窗口关闭/恢复、设备休眠/恢复、网络抖动、Provider 限流、用户审批/拒绝/撤销、Core 连续崩溃进入 Safe Mode。

### UX/Accessibility

对 Pause/Resume/Cancel/Retry/Run Again、Needs Attention、Approval 失效、未知副作用核对和 Safe Mode 进行任务测试；验证关键信息理解、键盘/焦点、读屏状态变化、窄窗和 200% 缩放。

## 6. 阶段出口

通过 M2 Gate 后可开始 Internal Alpha。出口必须证明：

```text
长任务后台运行
审批绑定 Snapshot
崩溃后恢复
未知副作用不重复
```
