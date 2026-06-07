# 🚀 Kickoff — Claude Code 新项目启动工作流

> 先想清楚 → 再计划好 → 一步一步验证着做 → 最后反省改进。不急于写代码。
>
> *Think first → Plan well → Execute & verify step by step → Reflect & improve. Don't rush to code.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## What is Kickoff?

Kickoff is a **Claude Code skill** that orchestrates the complete project development lifecycle — from brainstorming through delivery and retrospective. It chains together 9 Claude Code skills into a disciplined 7-phase workflow, ensuring every project starts right and ends with lessons learned.

### The 7 Phases

```
Phase 0 (初始化/Init) → Phase 1 (头脑风暴/Brainstorm) → Phase 2 (制定计划/Plan)
    → Phase 3 (逐步执行/Execute) ⇄ Phase 4 (上下文压缩/Compact)
    → Phase 5 (最终验证/Verify) → Phase 6 (完成收尾/Wrap Up) → Phase 7 (自我反省/Retrospective)
```

| Phase | 名称 | 目标 | 核心技能 |
|-------|------|------|----------|
| 0 | 项目初始化 | 建立基础设施、目录结构、进度跟踪 | `claude-mem` |
| 1 | 头脑风暴 | 深入理解需求，输出设计文档 | `brainstorming` |
| 2 | 制定计划 | 设计→细粒度实现计划（2-5分钟/步） | `writing-plans` |
| 3 | 逐步执行 | 按计划执行+验证+记录，循环直到完成 | `executing-plans` |
| 4 | 上下文管理 | 对话过长时自动压缩，保持连贯 | `/compact` |
| 5 | 最终验证 | 端到端验证：需求覆盖、测试、边界、代码质量 | `verification-before-completion` |
| 6 | 完成收尾 | 合并分支、清理工作区 | `finishing-a-development-branch` |
| 7 | 自我反省 | 回顾全过程，记录遗漏、技术债务、经验教训 | — |

## Installation

### Prerequisites

- [Claude Code](https://claude.ai/code) installed
- The following skills installed in `~/.claude/skills/`:
  - `brainstorming`
  - `writing-plans`
  - `executing-plans`
  - `subagent-driven-development`（可选，大型项目推荐）
  - `verification-before-completion`
  - `finishing-a-development-branch`
  - `using-git-worktrees`（已有项目推荐）
  - `claude-mem`

### Install Kickoff

```bash
# Clone this repo into your Claude Code skills directory
git clone https://github.com/YOUR_USERNAME/kickoff.git ~/.claude/skills/kickoff
```

Or manually:

```bash
mkdir -p ~/.claude/skills/kickoff
cp -r . ~/.claude/skills/kickoff/
```

Once installed, restart Claude Code or reload skills. Kickoff will automatically trigger when you say things like:

- "新项目" / "开始项目" / "启动项目" / "创建项目"
- "I have an idea" / "Let's build..."
- "开新坑" / "我想做..." / "我要开发..."

## Usage

### Scenario 1: Brand New Project

```
User: "我想做一个房价预测的 Kaggle 项目"
```

Kickoff triggers automatically:
- **Phase 0**: Initialize directory structure + progress tracker
- **Phase 1**: Brainstorm — understand dataset, choose metrics (RMSLE vs RMSE)
- **Phase 2**: Plan — EDA → Feature Engineering → Model Training → Ensemble → Submission
- **Phase 3**: Execute step by step, verifying each (feature correlations, CV scores)
- **Phase 4**: Compact context during model tuning
- **Phase 5**: Final verification — check submission format, confirm score reproducibility
- **Phase 6**: Wrap up code and notebooks
- **Phase 7**: Retrospective on feature engineering choices, model selection decisions

### Scenario 2: New Feature on Existing Project

```
User: "我要给现有项目加一个用户认证系统"
```

- **Phase 0**: Isolate with `using-git-worktrees`
- **Phase 1**: Choose JWT vs Session, OAuth needs, security requirements
- **Phase 2**: Decompose into Middleware → Login/Register → Token Refresh → Authorization
- **Phase 3**: TDD execution — write tests first, then implement
- **Phase 4**: Compact after completing middleware + login
- **Phase 5**: Security testing, edge case testing
- **Phase 6**: Merge to main branch
- **Phase 7**: Review security considerations, token management strategy

## File Structure

```
kickoff/
├── SKILL.md                              # 主技能定义（工作流核心）
├── README.md                             # 本文件
├── LICENSE                               # MIT License
└── references/
    ├── context-summary-template.md       # Phase 4 上下文摘要模板
    ├── retrospective-template.md         # Phase 7 反省报告模板
    └── RETROSPECTIVE-skill-creation.md   # 本技能的创建反省记录
```

## Key Design Principles

1. **Phase gates are mandatory** — No skipping. Each phase has explicit exit criteria.
2. **Verify everything** — "It should be fine" is forbidden. Every step must produce verifiable evidence.
3. **Anti-pattern awareness** — Common rationalizations ("this project is too simple for brainstorming") are called out and debunked.
4. **Context management is proactive** — Don't wait until context is lost; compress early and save critical state.
5. **Retrospective is not optional** — Phase 7 is the most important phase. Without reflection, the same mistakes repeat.

## Anti-Patterns This Skill Prevents

| What you might think... | Reality |
|-------------------------|---------|
| "This project is simple, skip brainstorming" | "Simple" projects waste the most time on unchecked assumptions |
| "Plans always change, let's just start coding" | Without a plan, you can't tell if you're off track |
| "Verification takes too long, the last step just passed" | Not re-verifying is lying to yourself |
| "Context isn't that long yet, I'll deal with it later" | By the time it's too long, key info is already lost |
| "Everything is done, retrospective is useless" | No reflection = same mistakes on the next project |

## License

MIT © 2026

## Contributing

This is a Claude Code skill configuration. If you have ideas for improving the workflow, feel free to open an issue or PR!
