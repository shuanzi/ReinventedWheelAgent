# Phase M0｜工程定义、技术设计与高风险 PoC

- **计划基线：4 周**
- **前置条件：产品方案 v3.0 已封版**
- **阶段性质：实施级技术设计冻结 + 风险消除，不追求完整产品功能**

## 1. 阶段目标

1. 将产品级架构决策转化为可编码的实施级技术方案、契约、Schema、状态机和安全模型；
2. 完成 M0 必需的 12 个 ADR；
3. 对进程边界、持久化、恢复、Secret、Provider Streaming、Tool/Effect、中文检索、Evidence 定位、Backup、签名更新等高风险链路做可执行 PoC；
4. 建立代码仓库、CI、测试、代码生成、日志脱敏、性能基准和故障注入基础设施；
5. 证明不可削减项可行，或在进入 M1 前主动缩减无法治理的 P0 能力；
6. 向 UX0 提供可评审的产品场景、进程/状态约束、RPC/Event 草案和 UI 技术约束，使设计工作可与 M0 后半段并行。

## 2. 本阶段可改范围

允许通过 ADR 确定：仓库结构、构建工具、Go/Node 版本、Connect 本地 Transport 细节、SQLite Driver、迁移工具、React 状态管理、日志框架、Keychain 库、Parser/FTS 方案、签名更新供应商、Backup 参数、测试框架和参考硬件。M0 还可以验证窗口、主题、组件库、流式渲染、Visual Regression 和 Accessibility 工具链的技术可行性，但不在本阶段完成最终视觉方案。

不得改变：Electron + React/TypeScript、独立 Go Core、Core 唯一写入者、认证 RPC、Renderer 不接触 Secret/DB、SQLite + 不可变内容包、Trust Gateway、R4 禁用、无向量数据库/持久 Embedding、单 Assistant MVP。

## 3. 必须产出的设计文档

M0 必须在仓库中形成以下实施级文档的 v0.1 或更高版本：

```text
docs/product/MVP_PRD.md
docs/design/UI_TECHNICAL_CONSTRAINTS.md
docs/architecture/TECHNICAL_ARCHITECTURE.md
docs/architecture/DOMAIN_MODEL_AND_STATE_MACHINES.md
docs/contracts/RPC_EVENT_ADAPTER_CONTRACTS.md
docs/data/DATA_SCHEMA_AND_CONTENT_PACKAGE.md
docs/security/THREAT_MODEL_AND_SECURITY_POLICY.md
docs/test/TEST_AND_BENCHMARK_SPEC.md
docs/operations/RELEASE_BACKUP_RECOVERY.md
docs/roadmap/M0_UX0_M5_IMPLEMENTATION_ROADMAP.md
docs/adr/ADR-001 ... ADR-012
```

这些文档可以在后续 Phase 迭代，但核心对象语义、事务边界、权限不变量和版本策略必须在 M0 Gate 前明确。

## 4. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 主要测试/证据 |
|---|---|---|---|---|
| M0-01 | 仓库与工程基线 | Monorepo/多仓结构、版本锁定、格式化、Lint、单测、CI、代码生成、依赖审计 | 一条命令可完成开发环境校验；依赖锁文件可复现；Desktop/Core 协议可生成 | Clean checkout CI；依赖/SBOM 初始扫描；跨包编译 |
| M0-02 | MVP PRD 与场景分解 | P0 用户故事、非目标、60 个基准场景框架、验收映射 | 每个 P0 领域有用户行为、错误/权限/恢复路径；无 Agent/Project/Task 需求回流 | PRD 追踪检查；范围关键词审计 |
| M0-03 | 总体技术架构 | 进程图、部署图、模块边界、生命周期、数据流、信任边界、版本兼容策略 | Renderer/Main/Core/Worker 职责无重叠；Core 是唯一事实源；明确 Safe Mode | 架构评审清单；威胁边界走查 |
| M0-04 | 领域模型与状态机 | Conversation/Turn/Execution/Run/Approval/Routine/Memory 等模型和状态图 | Continue/Retry/Run Again、Abort/Stop/Pause/Cancel 语义不混淆；非法迁移有明确错误 | 状态机属性测试原型；迁移覆盖矩阵 |
| M0-05 | RPC/Event/Adapter 契约 | Protobuf、Query/Command/Event、Command Receipt、握手、错误码、Provider/Tool Adapter v1 | 所有 Command 含幂等和乐观并发字段；Event 可 after_sequence 续订；协议版本可协商 | 生成代码编译；契约测试；旧/新版本握手测试 |
| M0-06 | Electron—Core 安全握手 PoC | Main 启动 Core、随机端点、一次性 Token、Preload 白名单、Single Instance | Token/端点不暴露 Renderer；无固定无认证端口；Main 崩溃时 Core 不永久孤儿 | Renderer 攻击测试；伪造 Sender；Parent Lease；双实例竞争 |
| M0-07 | Profile、SQLite 与迁移 PoC | Profile 目录、独占锁、WAL、唯一写连接、Read Pool、Command Receipt、Migration v1 | Commit 后强杀不丢；重复 Command 不重复执行；旧 Core 不写新 Schema | Kill-before/after-commit；busy/lock 测试；迁移/回滚快照 |
| M0-08 | 生命周期与 UI 重建 PoC | Snapshot、持久 Event、Subscribe(after_sequence)、RESYNC_REQUIRED、Renderer 重建 | Renderer 崩溃后 P95 目标内恢复；事件丢失时可完整 resync | 断流、乱序、队列溢出、Renderer 重启、Core 有界重启 |
| M0-09 | Keychain 与 Secret 生命周期 PoC | Secret Ref、Keychain CRUD、使用回执、Redaction 基线 | Secret 值不进入 DB/Event/Renderer/日志/命令行/备份原型 | 全仓 Secret 扫描；IPC 抓包；日志和 crash dump 扫描 |
| M0-10 | Provider Streaming Adapter PoC | ProviderDescriptor/ModelDescriptor、流式事件、Usage、错误归一化、Fake Provider | 正常流、限流、中断、非法结构、安全拒绝均可归一化；Delta 非权威 | Fake Provider 契约测试；Stop Generation；重连/超时 |
| M0-11 | Tool、Trust 与 Effect PoC | 类型化 Tool、Effect Descriptor、Policy、Intent/Receipt、假副作用 Adapter | Model Proposal 不能直接执行；Effect Snapshot 可哈希；未知结果进入 Reconcile | Snapshot 篡改、重复调用、Kill between execute/finalize、R4 deny |
| M0-12 | Knowledge/FTS/Evidence PoC | Resource→Version→Section、FTS5、CJK Trigram、Locator、冻结来源打开 | 中文/英文基准满足 ADR-009 最低召回；引用可定位到冻结版本 | Top20 检索基准；混合文本；路径/行/页 locator 回放 |
| M0-13 | Backup 容器 PoC | Argon2id + XChaCha20-Poly1305 分块格式、加密 Manifest、完整性校验 | 错误口令/篡改必失败；Secret 不进入容器；解密到 staging 后校验 | Tamper/截断/错序/错误密码；大文件分块；Secret 扫描 |
| M0-14 | 签名、更新与跨平台流水线 PoC | macOS Signed Build、Windows build pipeline、Update Manifest 签名验证 | 篡改包/Manifest 被拒绝；Desktop/Core 同包版本握手 | CI 产物验证；签名负向测试；版本不兼容测试 |
| M0-15 | Threat Model、日志和性能 Harness | Threat Model、STRIDE/攻击面、Redaction、Reference Hardware、基准命令 | 覆盖 XSS、IPC、路径、SSRF、MCP、Memory、更新、备份；性能可重复采样 | 安全用例跑通；日志敏感信息测试；基准方差记录 |
| M0-16 | ADR 完成与 Gate 报告 | ADR-001～012、PoC 决策、风险台账、M0 Gate | 每个 PoC 有 ADOPT/REWORK/REJECT；无“以后再决定”的阻断性空白 | 文档链接完整性；Gate 复核；架构一致性检查 |
| M0-17 | UX0 技术约束与设计输入交付 | `UI_TECHNICAL_CONSTRAINTS.md`、M0-02/03/04/05 评审版本、窗口/状态/Event/安全约束、可行性 Spike 结论 | UX0 能明确知道可用数据、状态来源、窗口限制、不可暴露内容和实现风险；不提前冻结视觉 | Product/UX/Frontend 联合走查；状态/事件抽样映射；长内容/流式/多窗口 Spike |

## 5. M0 必须完成的 ADR

| ADR | 主题 |
|---|---|
| ADR-001 | Electron / Core 打包与生命周期 |
| ADR-002 | Connect RPC 本地 Transport 与认证握手 |
| ADR-003 | SQLite Driver、锁定版本和 Compile Options |
| ADR-004 | Profile 目录、锁和迁移机制 |
| ADR-005 | Provider Adapter v1 |
| ADR-006 | Tool Worker 与 MCP stdio 监管 |
| ADR-007 | Keychain 和 Secret 生命周期 |
| ADR-008 | Backup KDF / AEAD 参数和容器格式 |
| ADR-009 | FTS Tokenizer、CJK Trigram 与检索基准 |
| ADR-010 | Logging、Redaction 和 Diagnostics |
| ADR-011 | Build Signing / Update Chain |
| ADR-012 | Reference Hardware / Performance Harness |

## 6. 阶段验收条件

M0 Gate 必须全部满足：

- [ ] 实施级文档和 12 个 ADR 已完成评审；
- [ ] Electron Main 能启动 Go Core 并完成认证握手；
- [ ] Renderer 仅能通过 Preload 白名单领域接口访问能力；
- [ ] Profile 独占锁有效，多个 Core 不能同时写入；
- [ ] Commit 后状态在强杀测试中不丢失；
- [ ] 重复 Command 被 Receipt 去重；
- [ ] Renderer 崩溃后可通过 Snapshot/Event 重建；
- [ ] Keychain Secret Ref 可用，Secret 扫描为 0 泄露；
- [ ] 一个 Provider Streaming Adapter 和 Fake Provider 契约通过；
- [ ] 一个类型化 Tool Call 经 Trust Gateway 产生 Intent/Receipt；
- [ ] 未知副作用进入 Reconciliation，未发生自动重复；
- [ ] 中英文 FTS 和 CJK Trigram 达到 ADR-009 固化的最低召回；
- [ ] 一个来源可从 Resource Version 定位到 Section/Evidence；
- [ ] Backup 原型可验证机密性与完整性，且排除 Secret；
- [ ] macOS 签名链与 Windows 构建流水线可行；
- [ ] Update Manifest 篡改被拒绝；
- [ ] Threat Model 无未处置的 Critical 架构缺口；
- [ ] 所有 PoC 有明确采纳结论；
- [ ] `UI_TECHNICAL_CONSTRAINTS.md` 已评审，UX0 所需的 M0-02/03/04/05 草案和技术输入可追踪；
- [ ] 已明确 M0 与 UX0 的并行边界，M0 PASS 不被误认为可以跳过 UX0 直接进入 M1。

任一以下情况为硬阻断：Core 无法可靠独占写入；Commit 后数据丢失；Renderer 可读 Secret/DB；Tool 可绕过 Trust；中文检索不具备基础召回；Backup 不能验证完整性；签名更新不可验证；需要退回 Electron Main 单体；P0 Tool 无法生成清晰 Effect Descriptor；安全依赖模型自我判断。

## 7. 测试方式

### 自动化

- Go/TypeScript 单元测试与状态机属性测试；
- Protobuf/Connect 契约与版本握手测试；
- Fake Provider/Fake Tool/Fake Keychain；
- SQLite kill-point、lock、migration、command dedupe；
- Renderer/Main/Core 崩溃和重启脚本；
- FTS 固定 Fixture 与 Recall@20 统计；
- Backup tamper、错误口令、截断和大文件测试；
- 更新签名负向测试；
- Secret/PII 静态和运行时扫描。

### 人工/评审

- 架构、Threat Model、ADR 和数据语义走查；
- Product/UX/Frontend 对 UI 技术约束、状态/Event 可视化边界和设计输入做联合走查；
- 首次安装与进程树检查；
- DevTools/XSS 攻击面检查；
- PoC 生产化决策评审。

## 8. 阶段输出

阶段结束必须提交：`M0_GATE.md`、ADR 索引、PoC 结果、测试证据索引、已知风险、`UI_TECHNICAL_CONSTRAINTS.md`、UX0/M1 的兼容接口清单。M0 未通过时只允许修复 M0；M0 通过但 UX0 未通过时，也不得进入 M1 产品化开发。
