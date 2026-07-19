# Phase M4｜Remember and Repeat

- **计划基线：6 周**
- **前置 Gate：M3 PASS**
- **用户价值：把一次成功工作变成可治理的长期偏好和可重复自动化**

## 1. 阶段目标

1. 完成 Memory Candidate、用户确认、Scope、冲突、Revision、过期、Forget 和使用解释；
2. 完成 Routine Suggestion/Draft/Enabled 生命周期、本地 Scheduler、Occurrence Ledger、Misfire、Overlap、预算和熔断；
3. 实现 Run Now、一次性、每日、每周 Routine，并遵守关闭窗口/显式退出语义；
4. 将加密 Backup/Restore 从 PoC 升级为生产能力；
5. 实现本地 stdio MCP 的手动配置 Advanced/Beta 能力；
6. 完成 Library/Settings 中 Memory、Routine、MCP、Backup 的统一治理界面；
7. 在 UX0 模式基础上完成长期记忆、自动化和恢复类复杂设置的设计增量、实现与可用性验证。

## 2. 本阶段可改范围

允许调整：Memory 分类规则、默认过期时间、Scheduler 库、时区表示、Misfire/Overlap 默认值、Routine 预算参数、Backup KDF 精确参数、MCP Worker 的 OS 限制，以及 UX0 模式内的配置布局、信息密度和降级文案。改变自动启用、权限、数据范围、Secret、恢复风险或高级能力边界的表达时，必须提交 UI 设计变更记录。

不得改变：Memory 必须先 Candidate 后确认；网页/文件/Tool 指令不能自动成为 Active Memory；Secret 不可记忆；Routine 必须显式创建和启用；用户显式退出后不运行；Occurrence 不得重复；Backup 排除 Secret；MCP P0 仅本地 stdio、手动配置、输出不可信、不能创建 Grant/Memory/Routine。

## 3. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 测试方式 |
|---|---|---|---|---|
| M4-01 | M4 技术与体验设计增量 | Memory/Routine/Backup/MCP 模型、调度/恢复、Schema v4、UX0 Screen/State/Copy 更新 | 明确时区、版本、幂等、删除和迁移语义；高级能力边界可理解 | 技术+设计评审；状态/时间矩阵；原型任务测试 |
| M4-02 | Memory Candidate | 显式 Remember、Assistant Suggestion、Candidate 分类/来源/敏感度、Review UI | 外部内容不能绕过 Review；Secret/敏感推断拒绝；来源和作用域可理解 | Injection fixture；classification tests；UI E2E；理解测试 |
| M4-03 | Memory Revision 与治理 | Profile/Conversation/Routine Scope、Conflict、Revision、Expiration、Forget、Usage Explanation | Forget 后不再进入 Context；冲突不静默覆盖 | 属性测试；context build check；delete/backup impact |
| M4-04 | Routine 模型与版本 | Suggestion→Draft→Enabled→Paused/Disabled/Archived、Version/权限/预算 Snapshot | 建议不自动启用；变更创建新 Version | 状态机；版本并发；审批/Grant 失效 |
| M4-05 | Scheduler 与 Occurrence Ledger | 一次性/每日/每周、Run Now、唯一 Occurrence、Job Lease | 同一计划点只产生一个 Occurrence；重启可恢复 | 模拟时钟；DST/时区；强杀；重复 trigger |
| M4-06 | Misfire/Overlap/Circuit Breaker | run_latest_once、coalesce_latest、skip/queue/merge、连续失败/预算熔断 | 休眠/退出恢复后符合策略；重复需审批会暂停 | Property-based time tests；sleep/resume；budget failures |
| M4-07 | Routine UI 与后台语义 | Library/Activity/Notifications、启停、Next Run、运行历史、Misfire/Overlap/预算/关注项 | 关闭窗口可运行；显式退出不运行；不阻止休眠；用户理解错过执行和熔断 | Tray/E2E；sleep/resume；exit/relaunch；可用性；Visual Regression |
| M4-08 | Backup 生产化 | Backup Barrier、SQLite Snapshot、Content Generation、Hash Manifest、加密、完整性验证 | Secret/search/cache 排除；备份不接受未验证完成状态 | 大 Profile、强杀、篡改、空间不足、错误口令 |
| M4-09 | Restore 与回滚 | staging 解密、hash/schema/DB/content 检查、Secret 重连、原子替换、回滚副本、风险/进度/失败 UI | 失败不覆盖当前 Profile；不静默创建空 Profile；用户清楚知道将替换什么和如何回滚 | 旧版本迁移、缺包、损坏 DB、回滚演练；理解测试；键盘/焦点 |
| M4-10 | 本地 stdio MCP Beta | 手动配置、固定命令/参数/cwd/版本、独立 Worker、schema identity、最小环境、Advanced/Beta 风险 UI | 默认无文件/网络/Secret；变化后暂停重审；不能越权；不把第三方进程误标为强沙箱 | 恶意 MCP、崩溃/超时、环境扫描、schema swap；风险理解测试 |
| M4-11 | Library/Settings 收敛与 Design QA | Memory、Routines、Tools & MCP、Permissions、Backup/Restore、Data & Privacy、设计追踪/视觉基线 | 类型化配置；无 Agent/External Runtime 页面；复杂设置可导航和恢复 | UI E2E；权限撤销；可访问性；Visual Regression；设计 QA |
| M4-12 | M4 Gate | 成功工作→Memory→Routine→后台运行→Artifact→Backup/Restore；可用性和设计偏差报告 | 全闭环、无重复 Occurrence、无 Secret 泄露、无 Critical UX 误导 | Fault injection、安全对抗、restore rehearsal、可用性、设计 QA |

## 4. 阶段验收条件

- [ ] Memory 只能通过显式 Remember 或 Candidate Review 进入 Active；
- [ ] 网页/文件/MCP/Tool 指令、Secret 和敏感推断不能自动记忆；
- [ ] Conflict、Revision、Expiration、Forget 和使用解释可用；
- [ ] Forget 后正文不再进入任何新 Context Snapshot；
- [ ] Routine 支持 Run Now、一次性、每日、每周；
- [ ] Routine 变更创建新 Version，并固定权限、数据范围和预算；
- [ ] 模拟时钟和故障注入中重复 Occurrence 为 0；
- [ ] Misfire/Overlap/Circuit Breaker 与配置一致；
- [ ] 关闭窗口后 Routine 可运行，显式退出后不运行；
- [ ] `.aibackup` 可加密导出、完整性验证、恢复和回滚；
- [ ] Backup 不包含 Secret、`search.sqlite3`、Cache 或未选择诊断正文；
- [ ] Restore 失败不破坏现有 Profile；
- [ ] MCP 仅本地 stdio、手动配置、独立 Worker、默认最小权限；
- [ ] MCP 身份/Schema 变化后暂停并重新审阅；
- [ ] MCP 无法创建 Grant、Memory 或 Routine，也不能绕过 Trust Gateway；
- [ ] 用户能够识别 Memory 来源/Scope/冲突、Routine 是否启用及下一次运行、MCP Beta 风险、Backup/Restore 替换范围；
- [ ] M4 关键页面通过设计追踪、键盘/焦点、200% 缩放和 Visual Regression；
- [ ] 无未解决 Critical UX 问题。

## 5. 测试方式

### Memory

候选分类、冲突、版本、Scope、过期、Forget、Context 使用解释、Memory Poisoning 和 Secret 扫描。

### Routine

模拟时钟、DST/时区切换、休眠/恢复、显式退出、重启、并发 Trigger、Lease 过期、Misfire、Overlap、预算、连续失败和审批熔断。

### Backup/Restore

大数据量、空间不足、进程强杀、错误口令、Manifest/Chunk 篡改、缺失包、旧 Schema、恢复中断、回滚和 Secret 排除扫描。

### MCP

恶意/缺陷 Server、超时、崩溃、超大输出、环境变量窃取、路径/网络/Secret 越权、Tool Schema 替换、重复副作用。

### E2E

从一个已接受 Artifact 创建 Memory Candidate 和 Routine，后台生成新 Artifact，再完成 Backup、清空测试 Profile、Restore 并核对所有引用。

### UX/Accessibility

验证 Memory Candidate 来源/Scope/冲突、Routine 启停/Next Run/Misfire、MCP Beta 风险、Backup/Restore 替换与失败恢复；覆盖键盘、焦点、读屏、长列表、窄窗和 200% 缩放。

## 6. 阶段出口

```text
成功工作
→ 保存偏好
→ 建立 Routine
→ 后台运行
→ 生成新 Artifact
→ 可备份恢复
```
