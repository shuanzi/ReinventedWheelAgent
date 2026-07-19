# AI Agent 桌面应用｜MVP 工程任务包

- **任务包版本：v1.0**
- **基线日期：2026-07-19**
- **上位基线：`baseline/AI_Agent桌面应用_产品方案主文档_v3.0.md`**
- **实施范围：MVP / P0，M0～M5**
- **建议团队：1 产品、1 设计、6 工程、1 QA/安全/发布（角色可合并，但职责不可缺失）**

## 1. 使用目的

本任务包把已经封版的产品方案转换为可执行的工程阶段、任务、验收门槛和测试证据要求。它解决三个问题：

1. 先补齐当前缺失的实施级技术方案、领域模型、契约、Schema、Threat Model、测试规范和 ADR；
2. 以垂直切片而不是“先后端、后前端”的方式完成 MVP；
3. 让 Codex 或工程团队在不重新打开产品决策的前提下，能够逐项实现、验证和留痕。

## 2. 阶段总览

| 阶段 | 名称 | 计划基线 | 核心出口 |
|---|---|---:|---|
| M0 | 工程定义、技术设计与高风险 PoC | 4 周 | 详细技术方案、12 个 ADR、高风险链路可行，允许进入产品化开发 |
| M1 | Ask：Assistant 垂直切片 | 6 周 | 安装→配置 Provider→提问→流式回答→重启后保留 Conversation |
| M2 | Act Safely：Durable Execution 与 Trust | 8 周 | 长任务可后台运行、审批绑定快照、崩溃可恢复、未知副作用不重复 |
| M3 | Research and Deliver | 8 周 | 本地资料+公开网页→Evidence→Artifact→Verification→用户审阅 |
| M4 | Remember and Repeat | 6 周 | Memory、Routine、Backup/Restore、本地 stdio MCP Beta 闭环 |
| M5 | Hardening and Release | 6 周 | 双平台、故障注入、安全、性能、迁移、签名更新与 Public MVP Gate |

时间仅用于资源规划，不是通过 Gate 的依据。某阶段未通过 Gate，不得以日历到期为理由进入下一阶段。

## 3. 文件说明

```text
README.md
00_执行规则与变更边界.md
01_Phase_M0_工程定义_技术设计与高风险PoC.md
02_Phase_M1_Ask_Assistant垂直切片.md
03_Phase_M2_Act_Safely_Durable_Execution与Trust.md
04_Phase_M3_Research_and_Deliver.md
05_Phase_M4_Remember_and_Repeat.md
06_Phase_M5_Hardening_and_Release.md
07_需求追踪与阶段验收矩阵.md
08_CODEX_MASTER_PROMPT.md
baseline/
  AI_Agent桌面应用_产品方案主文档_v3.0.md
templates/
  ADR模板.md
  任务完成报告模板.md
  阶段Gate报告模板.md
  测试证据索引模板.md
MANIFEST.sha256
```

## 4. 推荐执行顺序

1. 阅读基线主文档和 `00_执行规则与变更边界.md`；
2. 从 M0 开始，先完成文档与 PoC，再冻结实施级接口；
3. 每项任务遵循“设计补充→测试先行→实现→故障/安全验证→文档→证据”的闭环；
4. 每个阶段结束时，用模板生成 Gate 报告；
5. 只有 Gate 结论为 `PASS` 才进入下一阶段；
6. M5 完成后，使用 `07_需求追踪与阶段验收矩阵.md` 做最终反向核查。

## 5. 关键范围提醒

MVP 是**单一 Assistant**，不是多 Agent 管理平台。不得创建 Agent/Specialist/Profile/Team/Invocation/Agent Scheduler/Project/Task 工作台，也不得把模型原生 subagent 变成用户侧功能或验收条件。

工程可以通过 ADR 决定具体库、驱动、参数和供应商，但不得改变：Core 唯一写入、Trust Gateway、Secret 隔离、Effect Intent/Receipt/Reconciliation、不可变 Evidence/Artifact、Backup/Restore、R4 禁用及最终发布 Gate。

## 6. 阶段状态记录

建议在目标代码仓库维护：

```text
docs/status/PROJECT_STATUS.md
docs/status/M0_GATE.md ... M5_GATE.md
docs/status/TEST_EVIDENCE_INDEX.md
docs/adr/ADR-001-*.md ...
```

状态只允许使用：`NOT_STARTED`、`IN_PROGRESS`、`BLOCKED`、`DONE`、`ACCEPTED`。`DONE` 表示实现完成，`ACCEPTED` 表示验收与证据均通过。
