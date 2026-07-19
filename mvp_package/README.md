# AI Agent 桌面应用｜MVP 工程任务包

- **任务包版本：v1.1**
- **基线日期：2026-07-19**
- **上位基线：`baseline/AI_Agent桌面应用_产品方案主文档_v3.0.md`**
- **实施范围：MVP / P0，M0、UX0、M1～M5**
- **建议团队：1 产品、1 产品设计/UX、6 工程、1 QA/安全/发布（角色可合并，但职责不可缺失）**
- **v1.1 主要变更：新增 UX0 UI/UX 方案设计与交付基线；M1 前置 Gate 改为 `M0 PASS + UX0 PASS`**

## 1. 使用目的

本任务包把已经封版的产品方案转换为可执行的工程与设计阶段、任务、验收门槛和测试证据要求。它解决四个问题：

1. 先补齐当前缺失的实施级技术方案、领域模型、契约、Schema、Threat Model、测试规范和 ADR；
2. 在 M1 编码前形成可实施、可测试、可追踪的 UI/UX 设计基线；
3. 以垂直切片而不是“先后端、后前端”的方式完成 MVP；
4. 让 Codex 或工程团队在不重新打开产品决策的前提下，能够逐项实现、验证和留痕。

## 2. UI/UX 在路线中的位置

产品方案 v3.0 已经确认 D14～D18 的产品级桌面交互，包括四入口、Assistant、Activity/Inspector/Approval、Library/Settings 和端到端闭环；原 v1.0 任务包也在 M1～M4 分散列出了 UI 实现任务，并在 M5 安排 Accessibility/UX Hardening。

v1.0 的缺口是：没有一个在 M1 编码前完成的、带独立 Gate 的 UI/UX 方案设计阶段。v1.1 采用以下安排：

```text
M0：技术与风险基线
  └─ 当 M0-02/03/04/05 有可评审草案后，可并行启动 UX0

UX0：UI/UX 方案、Design System、原型、状态规范、可用性验证

M0 PASS + UX0 PASS
  ↓
M1～M4：按垂直切片实现真实 UI，并持续完成设计增量
  ↓
M5：跨平台一致性、Accessibility、视觉回归和 UX Hardening
```

UX0 计划基线为 3 周。若产品设计/UX 角色与 M0 工程角色可以并行工作，通常不需要把总排期顺延 3 周；若同一人员串行承担，则应显式增加排期，不得压缩设计 Gate。

## 3. 阶段总览

| 阶段 | 名称 | 计划基线 | 核心出口 |
|---|---|---:|---|
| M0 | 工程定义、技术设计与高风险 PoC | 4 周 | 实施级技术方案、12 个 ADR、高风险链路可行，并向 UX0 提供状态/契约/技术约束 |
| UX0 | UI/UX 方案设计与交付基线 | 3 周，可并行 | IA、用户流、状态清单、Design System、M1 高保真原型、后续模式、可用性与交付 Gate |
| M1 | Ask：Assistant 垂直切片 | 6 周 | 安装→配置 Provider→提问→流式回答→重启后保留 Conversation，真实实现通过设计 QA |
| M2 | Act Safely：Durable Execution 与 Trust | 8 周 | 长任务可后台运行、审批绑定快照、崩溃可恢复、未知副作用不重复 |
| M3 | Research and Deliver | 8 周 | 本地资料+公开网页→Evidence→Artifact→Verification→用户审阅 |
| M4 | Remember and Repeat | 6 周 | Memory、Routine、Backup/Restore、本地 stdio MCP Beta 闭环 |
| M5 | Hardening and Release | 6 周 | 双平台、故障注入、安全、性能、迁移、签名更新、Accessibility、UX 与 Public MVP Gate |

时间只用于资源规划，不是通过 Gate 的依据。某阶段未通过 Gate，不得以日历到期为理由进入下一阶段。

## 4. Gate 依赖

```text
M0-02/03/04/05 可评审草案
          ↓
        UX0 启动

M0 PASS ─────┐
             ├→ M1 PASS → M2 PASS → M3 PASS → M4 PASS → M5/Public MVP
UX0 PASS ────┘
```

M0 与 UX0 可以并行，但 M1 不得只凭 M0 PASS 开始产品化 UI 开发。UX0 的原型或 Storybook Spike 也不能被当作 M1 功能完成。

## 5. 文件说明

```text
README.md
00_执行规则与变更边界.md
01_Phase_M0_工程定义_技术设计与高风险PoC.md
02_Phase_UX0_UIUX方案设计与交付基线.md
03_Phase_M1_Ask_Assistant垂直切片.md
04_Phase_M2_Act_Safely_Durable_Execution与Trust.md
05_Phase_M3_Research_and_Deliver.md
06_Phase_M4_Remember_and_Repeat.md
07_Phase_M5_Hardening_and_Release.md
08_需求追踪与阶段验收矩阵.md
09_CODEX_MASTER_PROMPT.md
CHANGELOG_v1.1.md
baseline/
  AI_Agent桌面应用_产品方案主文档_v3.0.md
templates/
  ADR模板.md
  UI设计变更记录模板.md
  任务完成报告模板.md
  可用性测试记录模板.md
  阶段Gate报告模板.md
  测试证据索引模板.md
  设计证据索引模板.md
MANIFEST.sha256
```

## 6. 推荐执行顺序

1. 阅读基线主文档和 `00_执行规则与变更边界.md`；
2. 从 M0 开始，先完成技术文档与 PoC，尽快形成 M0-02/03/04/05 的可评审草案；
3. 满足 UX0 启动条件后，由产品、UX 和前端负责人并行执行 UX0；
4. M0 和 UX0 分别生成 Gate 报告；只有两者均为 `PASS` 才进入 M1；
5. M1～M4 每项任务遵循“设计增量→状态/契约→测试先行→真实垂直切片→设计 QA→故障/安全验证→证据”的闭环；
6. 每个阶段结束时使用模板生成 Gate 报告；
7. M5 完成后，使用 `08_需求追踪与阶段验收矩阵.md` 做最终反向核查。

## 7. UI/UX 事实源与变更规则

优先级为：

```text
产品方案 v3.0 的产品/安全/数据语义
> 已批准工程 ADR 与 Core 契约
> UX0 设计规范、状态清单和 Design System
> 已批准的 UI 设计变更记录
> 代码中的临时实现偏好
```

设计不能覆盖产品、安全或状态机语义；代码也不能在没有设计记录的情况下静默改变关键流程。M1～M5 的 UI 变更必须同步：

- 设计源或静态导出；
- `DESIGN_TRACEABILITY_MATRIX.md`；
- 组件/交互规范；
- Visual Regression 基线；
- 必要的 UI 设计变更记录。

## 8. 关键范围提醒

MVP 是**单一 Assistant**，不是多 Agent 管理平台。不得创建 Agent/Specialist/Profile/Team/Invocation/Agent Scheduler/Project/Task 工作台，也不得把模型原生 subagent 变成用户侧功能或验收条件。

工程和 UX 可以决定具体库、组件、视觉语言和交互细节，但不得改变：Core 唯一写入、Trust Gateway、Secret 隔离、Effect Intent/Receipt/Reconciliation、不可变 Evidence/Artifact、Backup/Restore、R4 禁用及最终发布 Gate。

## 9. 阶段状态记录

建议在目标代码仓库维护：

```text
docs/status/PROJECT_STATUS.md
docs/status/M0_GATE.md
docs/status/UX0_GATE.md
docs/status/M1_GATE.md ... M5_GATE.md
docs/status/TEST_EVIDENCE_INDEX.md
docs/status/DESIGN_EVIDENCE_INDEX.md
docs/adr/ADR-001-*.md ...
docs/design/DESIGN_TRACEABILITY_MATRIX.md
```

状态只允许使用：`NOT_STARTED`、`IN_PROGRESS`、`BLOCKED`、`DONE`、`ACCEPTED`。`DONE` 表示产物完成，`ACCEPTED` 表示验收与证据均通过。
