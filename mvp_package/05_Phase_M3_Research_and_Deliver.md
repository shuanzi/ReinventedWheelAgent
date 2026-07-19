# Phase M3｜Research and Deliver

- **计划基线：8 周**
- **前置 Gate：M2 PASS**
- **阶段定位：MVP 核心价值样板**

## 1. 阶段目标

1. 完成本地文件/目录导入、冻结快照、解析、Section、FTS 和来源定位；
2. 完成一个可配置 Web Search Adapter、受控 Fetch、网页快照和不可变 Resource Version；
3. 建立 Context Snapshot、Claim—Evidence、冲突展示和独立 Verification Pass；
4. 完成规范 Markdown Artifact Bundle、不可变 Version、用户审阅/修订/编辑；
5. 支持 Markdown、HTML、PDF 导出；
6. 让用户从 Conversation 发起研究，在 Activity/Inspector 查看执行，在 Library 审阅 Evidence 和 Artifact；
7. 通过 Design Partner Alpha 前的研究质量与安全门槛；
8. 在 UX0 模式基础上完成 Knowledge、Evidence、Artifact、来源定位和审阅流程的设计增量、实现与可用性验证。

## 2. 本阶段可改范围

允许调整：Parser Library、Worker 限额、Section 算法、FTS 权重、CJK Tokenizer、Query Plan 规则、Search 服务商、HTML 正文抽取、Artifact Renderer、PDF 样式、Verification Prompt 和 UI 信息密度。Knowledge/Evidence/Artifact 的布局和密度可以在 UX0 模式内细化；改变 Evidence 状态、版本、冲突、来源定位或用户审阅语义时必须提交 UI 设计变更记录。

不得改变：MVP 不使用向量数据库/持久 Embedding；导入原文件不是长期事实源；Search Result 摘要不能直接成为 Evidence；Evidence 必须指向不可变 Resource Version 和具体 Locator；Artifact Version 不可变；用户编辑创建新版本；外部内容不能修改权限/Memory/系统策略。

## 3. 任务拆分

| ID | 任务 | 主要交付物 | 验收要点 | 测试方式 |
|---|---|---|---|---|
| M3-01 | M3 技术与体验设计增量 | Import/Parse/Search/Context/Evidence/Artifact/Verification、Schema v3、UX0 Screen/State/Copy 更新 | 定义幂等键、内容包、Locator、重建边界；Evidence/Artifact 语义可视化一致 | 技术+设计走查；Manifest/schema contract；原型任务测试 |
| M3-02 | 不可变内容包生产实现 | staging→manifest→hash→final path→DB ref、GC/Trash 基础 | 最终路径不原地修改；悬空/孤儿可检测 | Kill at every file commit step；hash/tamper test |
| M3-03 | 文件/目录导入与刷新 | Discover/Snapshot/Hash/Classify、Source/Resource/Version、手动 Refresh | 原路径仅 locator；相同 hash 幂等；删除立即停止检索 | 重复导入、变更/删除、权限丢失、大目录 |
| M3-04 | Parser Worker 与格式支持 | TXT、Markdown、HTML、文本 PDF、DOCX、CSV；Parse Record/质量警告 | 不执行宏/脚本/嵌入对象；真实 MIME 校验；崩溃不影响 Core | 恶意 PDF/HTML、Zip Bomb、超时/内存、格式欺骗 |
| M3-05 | Section 与 Locator | heading/text/page/line/char locator、冻结来源查看器 | 点击引用打开冻结版本和准确位置，不打开变化原件 | Golden locator；Unicode/CJK；分页/行偏移回放 |
| M3-06 | 本地全文检索 | FTS5、exact/prefix/latin/trigram、metadata filter、Query Plan、Top20 | 10 万 Section P95 目标；原始查询保留；排序可审计 | Recall/precision fixture；性能；重建 search DB |
| M3-07 | Knowledge Library UI | Source-first、解析/检索状态、版本、依赖、删除影响预览、窄窗/大列表 | 不把 Search DB 当事实源；删除/冻结依赖可解释；状态不只依赖颜色 | UI E2E；projection rebuild；delete dependency；Visual Regression |
| M3-08 | Web Search + Snapshot | Search Adapter、Fetch、normalize、URL/title/time/hash/section | 搜索摘要仅候选；Fetch 后才可成为 Evidence；SSRF 规则复用 | Adapter contract；网页变化；redirect/large content |
| M3-09 | Context Builder/Snapshot | Policy/Goal/Pinned/Evidence/Recent/Observation/Summary 层级与压缩记录 | Snapshot 不可变；压缩不覆盖原始内容；目的地可解释 | Token budget property；dedupe；resume/rebuild |
| M3-10 | Claim—Evidence 模型与可视化 | Claim 类型、支撑状态、Evidence Set/Link、冲突/时间有效性和可见状态 | 重要事实需 Evidence；推断/用户信息正确标记；supported/disputed/unsupported 可理解且可定位 | Programmatic citation check；conflict fixture；理解测试；读屏检查 |
| M3-11 | Artifact Bundle 与版本 | `artifact.md`、structure、claims、evidence-set、assets、manifest；Version workflow | Draft→Validate→Preview→Commit；旧版本不覆盖 | Bundle contract；tamper/hash；concurrent edit |
| M3-12 | Verification Pass | 独立上下文、目标/Claim/Evidence/遗漏/冲突/格式检查 | 不保存隐藏 CoT；Evidence 不足时降结论强度 | Fake verifier；unsupported claim fixture；prompt injection |
| M3-13 | 用户审阅与修订 | Accept/Revise/Edit、新 Version、Evidence 失效重判、Conversation 回流、版本对比/状态反馈 | 用户修改不直接继承无效 Evidence；Artifact 进入 Library；版本切换不造成误认 | E2E version history；branch/revision；可用性；键盘/焦点 |
| M3-14 | Markdown/HTML/PDF 导出 | Version Render、导出记录、文件创建权限 | 导出不是新事实源；R2 权限/路径控制；内容一致 | Golden render；字体/分页；path grant；hash compare |
| M3-15 | 研究体验、Design QA 与 Gate | 本地+Web 研究模板、来源面板、严格模式、设计追踪、基准和 Alpha 包 | 引用有效率≥90%；来源/冲突/失效可理解；无 P0 数据损坏或 Critical UX/安全问题 | 研究 E2E、人工抽样、程序引用检查、可用性、Visual Regression、安全对抗集 |

## 4. 阶段验收条件

- [ ] 支持 TXT、Markdown、HTML、文本型 PDF、DOCX、CSV 的手动导入和刷新；
- [ ] Parser 运行在 Worker，恶意/损坏输入不能拖垮 Core；
- [ ] `search.sqlite3` 可删除重建，权威内容和引用不丢失；
- [ ] 10 万 Section Top20 检索在参考硬件达到 P95 ≤ 500ms；
- [ ] 中文、英文和混合文本达到 ADR-009/测试规范的检索阈值；
- [ ] 搜索摘要不能被直接提交为 Evidence；
- [ ] 每个正式 Evidence 可点击到冻结版本和准确位置；
- [ ] 重要事实 Claim 支撑状态、冲突和时间信息可见、可读屏并可导航到 Evidence；
- [ ] Artifact Bundle 结构校验、Evidence 校验和不可变 Version 生效；
- [ ] 用户 Edit/Revise 创建新 Version，旧版本仍可访问，版本切换和 Evidence 失效不会误导用户；
- [ ] Markdown/HTML/PDF 导出与选定 Version 一致；
- [ ] Verification 使用独立上下文，不存储隐藏 Chain-of-Thought；
- [ ] Design Partner Alpha 研究集引用有效率 ≥90%；
- [ ] 代表性用户能够完成“导入→研究→核对来源→审阅/修订 Artifact”关键流程，任务完成率 ≥80%，无未解决 Critical UX 问题；
- [ ] M3 关键页面通过设计追踪、键盘/焦点、200% 缩放和 Visual Regression；
- [ ] 无 Critical 安全问题、无 P0 数据损坏。

## 5. 测试方式

### Parser/内容

Golden files、格式欺骗、损坏文件、超大文件、Zip Bomb、递归深度、宏/脚本、Parser Crash/Timeout、内容包 kill-point 与 hash 校验。

### Retrieval

固定中英混合 Fixture，记录 Recall@20、MRR/命中率、过滤正确性和 P95；随机删除 `search.sqlite3` 后全量重建并比较结果。

### Evidence/Artifact

程序检查 URL/Resource/Locator 存在性、直接引用逐字定位、Material Claim 覆盖、冲突、过期来源、Bundle Contract、版本不可变和导出一致性。

### 安全

Prompt Injection、恶意 HTML/PDF、网页要求扩大权限/写 Memory/隐藏审批、SSRF、内容型数据外发诱导、Artifact Script/XSS。

### E2E/人工抽样

至少覆盖本地 Knowledge 问答、混合研究、冲突资料、报告生成、用户修订、来源删除影响和失败后保留部分 Evidence。关键事实不能只由模型自评。

### UX/Accessibility

验证 Source-first Library、解析状态、引用跳转、冲突/unsupported 状态、Artifact 版本、Evidence 失效、键盘导航、读屏定位、长文档和 200% 缩放；记录任务完成率与关键误解。

## 6. 阶段出口

```text
本地资料 + 公开网页
→ 研究
→ Evidence
→ Artifact
→ 独立 Verification
→ 用户审阅
```

通过后可进入 Design Partner Alpha，并继续 M4。
