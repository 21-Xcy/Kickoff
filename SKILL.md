---
name: kickoff
description: 新项目启动完整工作流 — 从头脑风暴、制定计划、逐步执行、验证完整性、自动压缩上下文到最终自省的全流程管理。当用户说"新项目"、"开始项目"、"启动项目"、"创建项目"、"kickoff"、"new project"、"start project"、"init project"、"开新坑"、"我有一个想法"、"我想做"、"我要开发"等时触发。确保在任何涉及开始新开发工作的请求时使用此技能，即使没有明确说"新项目"。
---

# Kickoff — 新项目启动工作流

> 先想清楚 → 再计划好 → 一步一步验证着做 → 最后反省改进。不急于写代码。

## 硬性规则

<HARD-GATE>
1. 7 个 Phase 按顺序执行，不可跳过
2. 每个 Phase 必须有明确输出物，**Phase 转换前必须获得用户确认**
3. 每完成一个任务必须运行验证，禁止"应该没问题了"
4. Phase 0 在任何代码编写之前完成，Phase 7 在所有工作后执行
5. 上下文过长时（>~200 条消息或信息过载），触发 Phase 4 压缩
</HARD-GATE>

## 工作流总览

```
Phase 0 (初始化) → Phase 1 (brainstorming) → Phase 2 (writing-plans)
    → Phase 3 (逐步执行 + code-review) ⇄ Phase 4 (上下文压缩)
    → Phase 5 (最终验证) → Phase 6 (收尾) → Phase 7 (自省)
```

## 前置判断

| 场景 | 处理 |
|------|------|
| **全新项目** | 走完整流程 |
| **已有项目+新功能** | 走完整流程，Phase 0 侧重 worktree 隔离 |
| **已有 PROJECT-PROGRESS.md** | 从中断的 Phase 继续 |
| **小工具（<1天）** | Phase 1/2 可简化，但不可跳过 |
| **中型功能（1-5天）** | 标准流程，全部 Phase 完整执行 |
| **大型系统（>1周）** | Phase 1 必须拆分为子项目，每个子项目独立走完整流程 |

---

## Phase 0: 项目初始化

**目标：** 建立项目基础设施，为后续工作打好地基。

- [ ] **Step 0.1: 确认项目名称和根目录** — 与用户确认后，创建目录（如需要）
- [ ] **Step 0.2: 创建文档目录结构**
  ```bash
  mkdir -p docs/superpowers/specs
  mkdir -p docs/superpowers/plans
  ```
- [ ] **Step 0.3: Git 初始化**
  - 全新项目 → `git init`
  - 已有代码库 + 新功能 → 使用 `using-git-worktrees` 创建隔离工作区
- [ ] **Step 0.4: 创建项目上下文** — 创建/更新 `CLAUDE.md`，用 `claude-mem` 记录关键上下文
- [ ] **Step 0.5: 创建进度跟踪文件** `docs/superpowers/PROJECT-PROGRESS.md`：
  ```markdown
  # [项目名称] 进度跟踪

  **开始日期:** YYYY-MM-DD
  **预计规模:** [小/中/大]
  **当前 Phase:** Phase 0 - 项目初始化

  ## Phase 进度
  - [ ] Phase 0: 项目初始化
  - [ ] Phase 1: 头脑风暴
  - [ ] Phase 2: 制定计划
  - [ ] Phase 3: 逐步执行
  - [ ] Phase 4: 上下文管理 (按需触发)
  - [ ] Phase 5: 最终验证
  - [ ] Phase 6: 完成收尾
  - [ ] Phase 7: 自我反省

  ## 任务完成记录
  | 日期 | 任务 | 状态 | 验证结果 |
  |------|------|------|----------|
  ```

**出口条件：** 5 个 Step 全部完成，PROJECT-PROGRESS.md 已创建并提交（如用 git）。→ 用户确认后进入 Phase 1。

---

## Phase 1: 头脑风暴

> **REQUIRED SUB-SKILL:** `brainstorming`

**目标：** 深入理解需求，对比方案，输出设计文档。

Invoke brainstorming 技能，它将按以下流程引导：

1. 探索项目上下文
2. 提问澄清需求（**一次只问一个问题**）
3. 提出 2-3 种方案及权衡，推荐最优方案
4. 分段呈现设计（架构、组件、数据流、错误处理、测试），每段获取用户确认
5. 设计文档写入 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
6. 设计文档自审（占位符扫描、一致性检查、范围检查）
7. 用户审查设计文档

**关键纪律：**
- 即使是"简单"项目也必须走完完整流程——"简单"项目是不检查假设浪费最多时间的地方
- YAGNI 原则——无情地移除不必要功能
- brainstorming 的终点是调用 writing-plans，**不要在此之前写任何代码**

**输出物检查：**
- [ ] 设计文档已写入 `docs/superpowers/specs/`
- [ ] 文档无 TODO/TBD 占位符，内部一致
- [ ] 用户已审查并明确批准

**出口条件：** 用户批准设计文档，同意进入计划阶段。→ Phase 2

---

## Phase 2: 制定计划

> **REQUIRED SUB-SKILL:** `writing-plans`

**目标：** 将设计文档转化为细粒度、可执行的实现计划。

Invoke writing-plans 技能，它将按以下流程引导：

1. 范围检查——如果设计覆盖多个独立子系统，先拆分
2. 规划文件结构——明确每个文件的职责和接口
3. 将工作分解为 **2-5 分钟/步** 的细粒度任务
4. 自审计划：占位符扫描、类型一致性检查、规格覆盖检查
5. 保存到 `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`

**质量红线——每个步骤必须包含：**
- 精确的文件路径
- 完整的代码（禁止"类似 Task N"）
- 确切的命令和预期输出
- 🚫 禁止：TBD、TODO、"添加适当的错误处理"、"写好测试"

**执行方式选择（计划完成后决定）：**
1. **Subagent-Driven（推荐）** — 每任务独立 subagent，适合大项目
2. **Inline Execution** — 当前会话逐步执行

**输出物检查：**
- [ ] 实现计划已写入 `docs/superpowers/plans/`
- [ ] 计划无占位符，每个需求都有对应任务
- [ ] 已选择执行方式并记录

**出口条件：** 计划完整无占位符，用户确认。→ Phase 3

---

## Phase 3: 逐步执行

> **REQUIRED SUB-SKILL:** `executing-plans` 或 `subagent-driven-development`

**目标：** 按计划一步一步执行，每一步都验证通过才进入下一步。

### 执行-验证-记录循环

```
执行步骤 → 运行验证命令 → 检查结果
    ↓ 通过                    ↓ 失败
  记录到 PROJECT-PROGRESS    排查原因 → 修复 → 重新验证
    ↓
  进入下一步
```

### 验证铁律（来自 verification-before-completion）

**每次声称"完成"之前必须提供新的验证证据：**

| 场景 | 必须做 |
|------|--------|
| 测试通过 | 运行测试命令，展示 **0 failure** 的完整输出 |
| 编译通过 | 运行编译命令，展示 **exit 0** |
| Bug 修复 | 先重现 Bug（确认存在）→ 修复 → 再验证（确认消失） |
| 功能实现 | 运行实际场景，展示预期结果 |

**🚫 红牌行为——立即停止：**
- "应该没问题了" / "看起来正确" / "应该通过了"
- 在验证之前就表达满意（"完成了！"）
- 信任之前的运行结果而不重新运行
- 只做部分验证就声称通过

### 代码审查

每完成 3-5 个任务或一个完整模块后，使用 `/code-review` 检查：
- 代码是否符合设计文档方向
- 是否有重复代码可以简化
- 新代码是否遵循项目已有模式
- 是否有明显的 bug 或边界处理遗漏

### 阻断处理

**遇到以下情况立即停止并求助，不强行绕过：**
- 缺失依赖、测试持续失败
- 指令不清晰、计划有严重缺陷
- 验证失败反复出现

### 进度记录

每完成一个任务，在 PROJECT-PROGRESS.md 中记录：
```markdown
| YYYY-MM-DD | Task N: [任务名] | ✅ 完成 | 测试 X/X 通过 |
```

**出口条件：** 计划中所有任务完成且验证通过，PROJECT-PROGRESS.md 有完整记录。→ Phase 4 检查 → Phase 5

---

## Phase 4: 上下文管理

**目标：** 当对话上下文过长时自动压缩，保持工作连贯性。

### 触发条件（满足任一即触发）

1. 对话超过 ~150-200 条消息
2. 感觉到早期上下文开始丢失，回复质量下降
3. Phase 3 中每完成 5-8 个任务检查一次
4. 用户说"太长了"、"压缩"、"compact"、"summarize"

### 压缩步骤

- [ ] **Step 4.1: 保存状态** — 更新 PROJECT-PROGRESS.md，确保所有完成的任务已记录，标注当前任务和下一步
- [ ] **Step 4.2: 生成上下文摘要** — 创建 `docs/superpowers/CONTEXT-SUMMARY.md`，包含：
  - 项目概述（1-2 段）
  - 已完成的关键决策及原因
  - 当前架构（关键文件及职责）
  - 当前进度（已完成/进行中/下一步）
  - **关键注意事项**（约定、踩过的坑、用户偏好——压缩后最易丢失的信息）
  - 测试状态快照
  > 完整模板见 `references/context-summary-template.md`
- [ ] **Step 4.3: 执行压缩** — 使用 `/compact` 或平台对应机制
- [ ] **Step 4.4: 压缩后验证** — 立即读取 CONTEXT-SUMMARY.md，确认能访问关键文件，向用户确认后无缝继续

**出口条件：** 上下文已压缩，关键信息已保存到 CONTEXT-SUMMARY.md，工作可无缝继续。

---

## Phase 5: 最终验证

> **REQUIRED SUB-SKILL:** `verification-before-completion`

**目标：** 所有任务完成后，进行端到端验证，确保整体完整性。

- [ ] **Step 5.1: 需求覆盖** — 重新读取设计文档，逐条确认每项已实现且正常工作
- [ ] **Step 5.2: 全量测试** — 运行完整测试套件，确认 100% 通过，0 failure
- [ ] **Step 5.3: 集成验证** — 实际运行项目，验证主要功能路径端到端可用
- [ ] **Step 5.4: 边界和异常** — 检查错误处理、空输入、极端值、网络断开等
- [ ] **Step 5.5: 代码质量** — linter、遗留调试代码（console.log 等）、注释掉的代码、重复代码
- [ ] **Step 5.6: 文档检查** — README 是否更新？API/配置文档是否齐全？

在 PROJECT-PROGRESS.md 中记录验证报告：
```markdown
## 最终验证报告 (YYYY-MM-DD)
- 需求覆盖: N/N (100%)
- 测试结果: N pass, 0 fail
- 集成验证: [运行结果描述]
- 发现的问题: [列出，标记已修复/已知限制]
```

**出口条件：** 6 个 Step 全部完成，验证报告已写入，无关键问题遗留。→ Phase 6

---

## Phase 6: 完成收尾

> **REQUIRED SUB-SKILL:** `finishing-a-development-branch`

**目标：** 整理代码，合并分支，完成开发流程。

Invoke finishing-a-development-branch 技能，它将引导：
1. 最终运行测试确认一切通过
2. 呈现收尾选项（合并/PR/保留分支等）
3. 执行用户选择的操作
4. 清理工作区

**输出物检查：**
- [ ] 所有更改已提交
- [ ] 分支已合并或 PR 已创建
- [ ] 工作区已清理

**出口条件：** finishing-a-development-branch 流程完整执行。→ Phase 7

---

## Phase 7: 自我反省

> **这是最重要的 Phase 之一——没有反省就没有进步。**

**目标：** 回头审视整个项目过程，找出遗漏、不足和改进空间。

- [ ] **Step 7.1: 需求回顾** — 重读设计文档，对比最终交付物。偏差是合理演进还是方向偏离？
- [ ] **Step 7.2: 遗漏检查（8 维度）—** 逐一检查：
  - 功能遗漏、测试遗漏、文档遗漏
  - 错误处理、性能隐患、安全问题
  - 可访问性（如适用）、日志和监控
- [ ] **Step 7.3: 过程反省** — 哪些做得好（记下来复用）？哪些可改进（是沟通/技术/流程问题）？遇到了什么意外？各 Phase 时间分配合理吗？
- [ ] **Step 7.4: 技术债务记录** — 是否有临时方案？待重构代码？待升级依赖？
- [ ] **Step 7.5: 经验沉淀** — 学到了什么？可复用模式？下次要避免的坑？
- [ ] **Step 7.6: 写入反省报告** — 输出到 `docs/superpowers/RETROSPECTIVE.md`，包含：做得好的、需改进的、遗漏清单、技术债务、经验教训、下个项目建议
  > 完整模板见 `references/retrospective-template.md`
- [ ] **Step 7.7: 与用户讨论** — 呈现核心发现，遗漏项和技术债务加入 backlog

**出口条件：** 反省报告完成并与用户讨论过，所有文件已保存。→ 🎉 全流程结束

---

## 最终检查清单

```
□ Phase 0 → docs/superpowers/PROJECT-PROGRESS.md
□ Phase 1 → docs/superpowers/specs/[设计文档]
□ Phase 2 → docs/superpowers/plans/[计划文档]
□ Phase 3 → 全部任务验证通过，记录完整
□ Phase 4 → 压缩 N 次，CONTEXT-SUMMARY.md 已更新
□ Phase 5 → 验证报告在 PROJECT-PROGRESS.md
□ Phase 6 → 代码已合并/PR 已创建
□ Phase 7 → docs/superpowers/RETROSPECTIVE.md
```

---

## 反模式警告

| 你在想... | 现实 |
|-----------|------|
| "这个项目很简单，跳过头脑风暴直接写代码吧" | "简单"项目是不检查假设浪费最多时间的地方 |
| "计划赶不上变化，直接做吧" | 没有计划就无法判断是否偏离方向 |
| "验证太费时间了，上一步刚通过" | 不重新验证就是对自己的欺骗 |
| "上下文还不太长，先不管" | 等到太长时可能已经丢失了关键信息 |
| "都做完了，反省没啥用" | 不反省 = 同样的错误下个项目还会犯 |
| "这个 Phase 看起来可以跳过" | Phase 是串联的，跳过一个全流程断裂 |

---

## 技能关系

| 技能 | Phase | 角色 |
|------|-------|------|
| `brainstorming` | 1 | 需求→设计，终点自动调用 writing-plans |
| `writing-plans` | 2 | 设计→细粒度实现计划 |
| `executing-plans` | 3 | 按计划逐步执行 |
| `subagent-driven-development` | 3（备选） | 大项目每任务独立 subagent |
| `verification-before-completion` | 3, 5 | 每步验证 + 最终全面验证 |
| `code-review` | 3（定期） | 模块完成后审查方向和质量 |
| `finishing-a-development-branch` | 6 | 合并、清理、收尾 |
| `using-git-worktrees` | 0（条件） | 已有代码库隔离开发 |
| `claude-mem` | 0, 4 | 跨会话记忆关键上下文 |

---

## 使用示例

**示例 1 — 全新项目：**
> 用户: "我想做一个房价预测的 Kaggle 项目"
>
> Phase 0: 初始化 `房价预测/` 目录结构
> Phase 1: brainstorming — 理解数据集、确定评估指标（RMSLE vs RMSE）、选型方案
> Phase 2: writing-plans — 分解为 EDA → 特征工程 → 模型训练 → 集成 → 提交
> Phase 3: 逐步执行每个任务，每步验证结果（特征相关性、CV 分数等）
> Phase 4: 在模型调参阶段触发压缩
> Phase 5: 最终验证——检查提交文件格式、确认分数可复现
> Phase 6: 收尾整理代码和 notebook
> Phase 7: 反省特征工程选择、模型选型决策，记录经验

**示例 2 — 已有项目 + 新功能：**
> 用户: "我要给现有项目加一个用户认证系统"
>
> Phase 0: 使用 `using-git-worktrees` 创建隔离分支
> Phase 1: brainstorming — 选型 JWT vs Session、是否需要 OAuth、安全需求
> Phase 2: writing-plans — 分解为中间件 → 登录/注册接口 → Token 刷新 → 权限校验
> Phase 3: TDD 逐步执行——先写测试，再实现
> Phase 4: 在完成中间件和登录接口后压缩
> Phase 5: 最终验证——安全测试、边界测试
> Phase 6: 合并到主分支
> Phase 7: 反省安全考虑是否周全、Token 管理策略是否合理
