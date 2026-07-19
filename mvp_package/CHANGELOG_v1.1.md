# v1.1 变更说明｜新增 UI/UX 设计 Gate

## 背景

v1.0 已在 M1～M4 中按垂直切片安排 UI 实现，并在 M5 安排 Accessibility/UX Hardening；产品方案 v3.0 也已通过 D14～D18 确认桌面交互架构。

但 v1.0 没有把“实施级 UI/UX 方案设计”单独列为一个在 M1 前必须通过的 Gate。M1 仍允许在开发阶段临时决定视觉语言、组件库、导航和 Composer 布局，存在较高返工和状态遗漏风险。

## 决策

新增独立阶段：

```text
Phase UX0｜UI/UX 方案设计与交付基线
```

- 计划基线：3 周；
- 可在 M0-02/03/04/05 有可评审草案后与 M0 后半段并行；
- 不改变产品方案 v3.0 的 M0～M5 里程碑编号；
- M1 前置条件由 `M0 PASS` 调整为 `M0 PASS + UX0 PASS`；
- UX0 原型不替代 M1～M4 的真实垂直切片。

## 新增内容

1. `02_Phase_UX0_UIUX方案设计与交付基线.md`；
2. Design Brief、IA、Journey、State Inventory、Layout、Design System、Component、Content、Accessibility、Visual Regression、Prototype Handoff 和 Traceability 的任务与 Gate；
3. M0 新增 `M0-17 UX0 技术约束与设计输入交付`；
4. M1～M4 新增设计增量、Design QA、Visual Regression、Accessibility 和可用性要求；
5. M5 增加跨平台 UI、设计债清零和最终设计追踪要求；
6. `templates/UI设计变更记录模板.md`；
7. `templates/可用性测试记录模板.md`；
8. README、执行规则、追踪矩阵、Codex Prompt 和 package manifest 全面更新。

## 不变内容

- 产品方案 v3.0 仍是唯一上位基线；
- 单 Assistant MVP、四入口、无 Agent/Project/Task 工作台不变；
- Electron + React/TypeScript + Go Core 技术边界不变；
- M0～M5 的功能目标和发布 Gate 不降低；
- Trust、Secret、Durable Execution、Checkpoint、Reconciliation、Evidence、Backup/Restore、Fault Injection 不可削减；
- “不先做完后端再做 UI”的垂直切片原则不变。

## 对当前正在进行 M0 的影响

无需停止或重启 M0。建议执行顺序：

1. 继续完成 M0 主线；
2. 优先形成 M0-02、M0-03、M0-04、M0-05 的可评审草案；
3. 完成 M0-17，向 UX0 交付 UI 技术约束和状态/Event 输入；
4. 由产品、UX 和前端负责人并行启动 UX0；
5. 分别完成 `M0_GATE.md` 与 `UX0_GATE.md`；
6. 两个 Gate 均 PASS 后进入 M1。
