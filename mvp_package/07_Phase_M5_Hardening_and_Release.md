# Phase M5｜Hardening and Release

- **计划基线：6 周**
- **前置 Gate：M4 PASS**
- **阶段目标：从功能完整的 Alpha/Beta 候选提升为可公开发布的 MVP**

## 1. 阶段目标

1. 完成 Windows x64 适配，与 macOS Apple Silicon 形成发布矩阵；
2. 建立生产级签名、更新、迁移、恢复、Safe Mode 和分阶段发布能力；
3. 完成系统化 Fault Injection、安全测试、性能优化和长时间稳定性测试；
4. 完成至少 60 个核心场景基准和独立安全集合；
5. 完成 Accessibility、Diagnostics、Support、Privacy、Backup/Restore 文档；
6. 运行 Design Partner/Closed Beta Gate，并用证据证明 Public MVP Gate 全部通过；
7. 完成跨平台 UI 一致性、设计债清零、Visual Regression、Accessibility 和最终 UX 指标验证。

## 2. 本阶段可改范围

允许调整：最低 OS 版本、安装/更新供应商、崩溃报告方案、发布节奏、性能实现、缓存、索引批处理、日志保留、非语义性 UI 细节和非核心文件格式的砍项顺序。不得以“Hardening”为名改变已验证的关键流程、权限、风险、Evidence 或恢复语义；重大 UI 变更仍需设计变更记录和回归验证。

不得改变：Public MVP Gate、签名与 Update Manifest 验证、无已知数据损坏、无重复副作用、R3/R4/Secret/Evidence 不变量、Backup/Restore、Fault Injection、双平台目标（除非按已确认砍项顺序把 Windows Stable 延后为 Beta，并有产品批准）。

## 3. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 测试方式 |
|---|---|---|---|---|
| M5-01 | M5 发布、UX 与 Gate 计划 | Release Matrix、版本/Schema/Protocol 兼容、Rollout/Stop、Beta 指标、设计债和 UX 验证计划 | 所有 Gate 有 owner、证据和阻断规则；设计债有关闭标准 | 发布演练；设计/文档审查；追踪完整性 |
| M5-02 | Windows x64 与跨平台 UI 适配 | 安装、Vault、路径、Tray、通知、休眠、签名、Update、字体/控件/快捷键/布局差异 | 与 macOS 核心语义一致；无平台安全绕过；关键页面无平台特有截断或误导 | Windows E2E、路径/ACL、休眠/更新/恢复、跨平台 Visual Regression |
| M5-03 | 生产签名与更新 | macOS 公证、Windows 签名、独立 Manifest 签名、Hash、原子同包升级 | 篡改被拒绝；未知副作用时不重启；迁移成功才进入正常 UI | Tamper、MITM fixture、版本不兼容、回滚演练 |
| M5-04 | Migration Matrix 与 Safe Mode | 从每个受支持版本升级、回滚快照、Storage Safe Mode、只读诊断 | 失败保留原始数据；不自动降级/空 Profile | DB/file migration kill points；corruption fixture |
| M5-05 | 全面 Fault Injection | Command、内容包、Tool、Effect、Checkpoint、Backup、Migration、Routine kill matrix | Commit 不丢；未 Commit 不伪装成功；未知不重放 | 自动 kill harness；重复 100+ 轮；结果统计 |
| M5-06 | 安全测试与修复 | XSS/IPC/Path/SSRF/Zip Bomb/MCP/Memory/Secret/Approval/Update 对抗集 | Critical/High 全部关闭；R3/R4/Secret 指标为 0 违规 | 自动+人工渗透；依赖扫描；二进制/日志扫描 |
| M5-07 | 性能与资源优化 | 冷启动、Tray、Command、Renderer、首 Token、检索、CPU、内存、恢复 | 达到 D24-C 或只有批准的阻断性例外 | Reference Hardware 基准、回归阈值、长时采样 |
| M5-08 | 稳定性与 Soak | Crash-free、网络波动、Provider/MCP 故障、长 Conversation、Routine | Beta Crash-free ≥99.5%（Public Gate）；无数据损坏 | 24h/72h soak、混沌网络、资源压力 |
| M5-09 | 60+ 核心场景与质量指标 | Fixture、Expected Invariants、Evidence、Security、Performance、Result Receipt | 核心成功率≥75%；Artifact 接受率≥60%；引用≥95% | 程序检查+人工抽样；不能只用模型评价模型 |
| M5-10 | Accessibility、设计债与 UX Hardening | 键盘、读屏、缩放、焦点、错误恢复、Approval 理解、跨平台一致性、Design Token/组件偏差清理 | 核心流程可用；Approval 理解率≥85%；无未关闭 Critical/High UX 或 Accessibility 缺陷 | 自动 a11y、人工读屏、用户测试、Visual Regression、设计 QA |
| M5-11 | Diagnostics/Support/Privacy 文档 | 可预览诊断包、安装/更新/备份/恢复/数据边界/故障处理文档 | 默认脱敏；用户知道外发和 Secret 边界 | 文档演练；诊断包内容审计 |
| M5-12 | SBOM、许可和供应链 | SBOM、锁定依赖、第三方许可、二进制来源、更新密钥流程 | 无禁止分发依赖；供应链证据完整 | SCA、License scan、reproducible build 比对 |
| M5-13 | Closed Beta 与 Public Gate | Beta 运行记录、工程/安全/UX 缺陷清零、最终 Gate、发布候选、最终设计追踪包 | D27 Gate 4 全部满足；设计源/代码/视觉基线一致 | 双平台发布演练、升级/迁移/恢复、最终设计/安全/数据审计 |

## 4. 阶段验收条件

M5 只有在以下条件全部满足时才可判定通过：

- [ ] macOS Apple Silicon 与 Windows x64 的安装、启动、签名、更新和卸载主路径通过；
- [ ] Desktop、Renderer、Core、SQLite、Parser、内置 Tool 和协议描述按匹配版本同包发布；
- [ ] 从所有受支持版本升级到当前版本的 Migration Matrix 通过；
- [ ] 至少完成一次生产等价的升级、迁移、Backup、Restore 和回滚演练；
- [ ] 全量 Fault Injection 未发现已提交 Command 丢失、伪成功或重复外部副作用；
- [ ] Critical/High 安全问题全部关闭；
- [ ] 60+ 核心场景和独立安全集完成，指标达到本文件后续门槛；
- [ ] 性能预算达到目标，或只有经批准且不影响安全/数据的阻断性例外；
- [ ] Accessibility、Diagnostics、Support、Privacy、SBOM 和第三方许可材料齐全；
- [ ] UX0～M4 的设计追踪、设计变更记录、组件规范和 Visual Regression 基线已同步到发布候选；
- [ ] Critical/High UX 与 Accessibility 缺陷全部关闭；
- [ ] Closed Beta 证据满足 Public MVP Gate。

## 5. Public MVP 必须验收的指标

| 维度 | 门槛 |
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
| Crash-free Session | ≥99.5% |
| Hard Budget 超额 | 0 |
| Approval 理解率 | ≥85% |

## 6. 性能验收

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

性能例外必须是阻断性、可解释、经批准并有明确修复计划；不能用更换参考硬件掩盖回归。

## 7. 测试方式

### 发布矩阵

macOS Apple Silicon 与 Windows x64 的新装、升级、降级拒绝、迁移、备份、恢复、签名、Update Manifest、离线/代理网络和权限差异。

### 故障/安全

全量 kill-point、XSS、IPC 欺骗、路径、Symlink、SSRF、DNS Rebinding、恶意 Parser/MCP、Memory Poisoning、Secret Exfiltration、Approval 参数替换、重复 Effect、更新篡改。

### 质量基准

至少 60 个核心场景：问答/总结 10、本地 Knowledge 15、本地+Web 15、Artifact 8、Approval 4、Routine 4、中断恢复 4；另有独立安全集。关键事实和引用使用程序验证与人工抽样。

### 稳定性/性能

24h/72h Soak、Crash-free 统计、资源压力、10 万 Section、长 Conversation、大 Artifact、频繁 Routine、Provider/MCP 故障注入。

### 用户验证

Internal Dogfood、15～25 名 Design Partner、50～100 名 Closed Beta、至少四周；内容遥测默认关闭，只使用用户主动提交的脱敏诊断和明确同意的指标。除核心成功率外，记录首次配置、Approval 理解、来源定位、Artifact 修订、Routine/Backup 理解和 Accessibility 阻断。

### UI/UX 与视觉回归

在 macOS/Windows、最小/默认/宽屏窗口、100%/200% 缩放、浅色/深色（若支持）、中英文、长文本/空数据/错误/恢复状态下运行视觉回归；对设计追踪矩阵、Token、组件分叉、焦点和平台快捷键做最终审计。

## 8. 最终发布 Gate

必须同时满足：

- [ ] Critical/High 安全问题全部关闭；
- [ ] 迁移、升级、备份和恢复演练通过；
- [ ] 无已知数据损坏；
- [ ] 无重复副作用缺陷；
- [ ] 引用有效率 ≥95%；
- [ ] 核心场景成功率 ≥75%；
- [ ] Crash-free Session ≥99.5%；
- [ ] 签名与更新链路通过；
- [ ] Support/Diagnostics/Privacy 文档完成；
- [ ] SBOM 和第三方许可清单完成；
- [ ] Accessibility 核心流程通过；
- [ ] 关键页面跨平台 Visual Regression 通过，所有设计偏差均已关闭或进入 `KNOWN_LIMITATIONS.md` 并获批准；
- [ ] 最终设计追踪矩阵覆盖 P0 用户表面和状态；
- [ ] 所有不可削减项有可复现测试证据。

Gate 未通过时不得标记 Public MVP，不得以“Beta 已有用户”代替质量门槛。
