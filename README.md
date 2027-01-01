<div align="center">

# Agent Collaboration Loop

**A practical skill for steering AI agents through multi-turn product development.**

*Stop rewriting prompts. Start designing the collaboration loop.*

[中文版](#中文版) · [The loop](#the-loop) · [Case study](CASE_STUDY.md) · [Validation](#validation) · [Install](#install) · [Write-up](https://dev.to/qianchuanai/the-hard-part-of-ai-coding-is-managing-the-loop-47ke)

</div>

AI agents can generate impressive demos. Getting them to build a real product across multiple rounds is a different challenge: they break what already worked, they reset parameters you tuned, and they report "done" while the artifact says otherwise.

This repo is a Skill distilled from one real 10-hour, 13-round build (a playable 3D ink-wash game made on a conversational web agent), cross-checked against official best practices and practitioner workflows.

It is **not** a prompt collection, **not** an agent runtime, and **not** a replacement for Claude Code, Codex, Cursor or any other agent. It is a collaboration method you install into the agent you already use.

## The loop

```mermaid
flowchart LR
    R["1 Reserve<br/>commit a working version first"] --> L["2 Lock<br/>tuned parameters become red lines"]
    L --> I["3 Increment<br/>one change per round"]
    I --> V["4 Verify<br/>judge by artifacts, not status words"]
    V --> P["5 Replace<br/>swap behind a paved interface"]
    V -. "fails" .-> L
```

![The Agent Collaboration Loop: Reserve, Lock, Increment, Verify, Replace](docs/assets/loop.svg)


## What it helps you do

- Preserve critical requirements across iterations
- Report observable failures instead of guessing their causes
- Give agents concrete evidence: screenshots, raw errors, artifacts
- Define acceptance criteria before each change
- Verify actual deliverables instead of trusting UI status messages
- Protect working functionality through regression checks

## Eight moves

| Move | In one line |
| --- | --- |
| **Lock-down clauses** | Write tuned parameters into explicit red lines — agents don't share your "don't touch what works" common sense |
| **Report symptoms only** | Give the symptom plus repro steps, zero cause-guessing: your guess steers the agent off course |
| **Feed artifacts** | Paste screenshots, reference images, raw error text instead of describing them in words |
| **Pave interfaces ahead** | Say what will be replaced later and ask for the interface now (one measured case: a 38-minute job became 10) |
| **Reserve, then iterate** | Commit a working version first to lock in progress; every later round is a pure increment; fall back when the time box runs out |
| **Judge by artifacts** | "Done" means a timestamp, a git diff or test output — not the UI saying done, not the agent saying done |
| **Regression checklist** | End every round with a fixed self-check of existing features, so fixing A doesn't break B |
| **Plan before big changes** | Anything bigger than one round: ask for a plan and its risks before letting it run |

One round, written two ways:

![One vague sentence versus a five-block round instruction](docs/assets/good-vs-bad.svg)


## Works on any conversational agent

| Host | Examples | Typical pitfalls | How to verify |
| --- | --- | --- | --- |
| **Web build platforms** | Lovable / Bolt.new / v0 / Replit Agent / Trae SOLO | Misleading UI status words, silently dropped attachments, stuck publish pipelines | Test the preview, check platform gates |
| **Desktop general agents** | WorkBuddy / DeepSeek Harness | Connectors & permissions, memory layers, task scheduling | Files on disk, task artifacts |
| **CLI** | Claude Code / Codex | Context bloat, runaway edit scope | Test suite, git diff, build output |
| **IDE-embedded** | Cursor / Qoder | Same as CLI, plus the IDE interaction layer | Same as CLI |

Rule files (AGENTS.md / CLAUDE.md) exist on most CLI/IDE hosts and on few web platforms, so "lock-down clauses" land in different places — the skill covers both routes. First-hand cases come from web platforms; the pitfall lists for other hosts are second-hand and need re-verification when you switch hosts.

## Validation

**Preliminary blind evaluation — self-run, small sample, not an independent benchmark.**

Three arms (with-skill / baseline / boundary test); the evaluator was not told which answer had the skill:

- **Task set**: with-skill **9/10** vs baseline **6/10**
- **Held-out set**: with-skill **9/10** vs baseline **4/10**
- **Combined**: with-skill **18/20** vs baseline **10/20**
- **Boundary test**: passed — it honestly separates "covered in the material / inferred / not covered"

Limitations: two evaluation sets only, a single primary campaign, no third-party replication. Read [FIDELITY.md](FIDELITY.md) for the weaknesses we declare ourselves. Independent replication is welcome.

## Install

Put the whole folder into your agent's skills directory:

```bash
# Claude Code
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.claude/skills/agent-command-framework

# WorkBuddy
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.workbuddy/skills/agent-command-framework
```

Other agents with a skill mechanism (Codex, Claude.ai upload, etc.): drop the whole folder in the skills directory — the entry file is `SKILL.md`. Web build platforms (Lovable / Bolt.new / v0) have no skills directory: paste `SKILL.md` into the project rules / custom instructions. Same effect.

> If your host does not pick the skill up on its own, name it in the prompt (`use agent-command-framework skill`). On Claude Code 2.1.309 automatic selection fired once in five prompts while naming the skill worked reliably — details in [docs/compatibility.md](docs/compatibility.md).

> `SKILL.md` is in English (skill v3.0). The full Chinese edition is kept in [`references/zh-guide.md`](references/zh-guide.md).

## What is inside

| Path | Purpose |
| --- | --- |
| `SKILL.md` | The skill (English, v3.0): the loop, eight moves, per-round template, heuristics, falsifiable claims, declared boundaries |
| `CASE_STUDY.md` | The 13-round build this skill was distilled from, failure cases included |
| `FIDELITY.md` | Validation report: the preliminary blind evaluation and its declared weaknesses |
| `references/casebook.md` | Case library: 9 case cards, 3 of them failures — all first-hand |
| `references/voice.md` | 17 sourced quotes |
| `references/holdout.md` | 4 preserved decision records used as the held-out test |
| `references/zh-guide.md` | Full Chinese edition of the method (v2.3) |
| `examples/` | Four worked instruction exchanges: first instruction, failure report, incremental change with a lock, acceptance and deadline |
| `templates/` | `project-constraints.md`, `iteration-report.md`, `regression-checklist.md` |
| `docs/` | `installation.md`, `compatibility.md`, `validation.md` |
| `CONTRIBUTING.md` · `SECURITY.md` · `CITATION.cff` | How to contribute, what to strip before posting, how to cite |
| `CHANGELOG.md` | Project history |

## When it triggers

After installation, questions like these pull the skill in:

- "My agent keeps breaking A when I ask it to fix B."
- "The agent reset the parameters I already tuned."
- "Deadline tomorrow, the agent is still on the previous round — do I gamble or fall back?"
- "Look at this with the agent-commander lens."

## License

[MIT](LICENSE)

---

## 中文版

> **七分在回路设计，三分在单条 prompt 措辞。**（13 轮单战役复盘归因，见「诚实的局限」）

一套把「多轮指挥 AI agent 做真实产品」沉淀成方法的 Skill。来自一次 10 小时、13 轮迭代的真实实战（对话式 web agent 上把一个想法做成可投稿的 3D 水墨游戏），并与官方最佳实践、实战派工作流交叉验证。

### 为什么需要它

给 AI agent 下指令做产品，多数人卡在两处：

1. **单条 prompt 打磨得很好，但轮与轮之间没有回路** —— 改好一样坏一样，agent 顺手重置你调好的参数；
2. **信了不该信的东西** —— agent 的自述、平台 UI 的状态词、回复字数。

本框架的答案是一条回路：

```
占坑 → 锁定 → 增量 → 验收 → 覆盖
```

### 八个招式

| 招式 | 一句话 |
|---|---|
| **锁死条款** | 调好的参数显式写成红线，agent 没有「别动调好的东西」的默认常识 |
| **只报现象** | bug 只给现象 + 复现步骤，零原因猜测——你的猜测会把 agent 带偏 |
| **实物投喂** | 截图、参考图、错误原文直接传，代替文字形容 |
| **铺路留接口** | 预判后续要替换的内容，本轮就要求留好接口（实测 38 分钟的活变 10 分钟） |
| **占坑保底** | 先提交当前可用版本锁定资格，之后每轮都是纯增量；时间盒超时启用保底 |
| **锚定判定** | 判完成看产物（版本时间戳 / git diff / 测试输出），不看 UI 状态词和 agent 自述 |
| **回归清单** | 每轮末尾固定附加既有功能自查项，防改 A 坏 B |
| **大改先要计划** | 超过一轮大小的改动先要「方案 + 风险点」再放行 |

### 所有对话型 agent 都适用：坑因形态而异，回路相同

| 宿主形态 | 代表 | 典型坑 | 验证手段 |
|---|---|---|---|
| **Web 端构建平台** | Lovable / Bolt.new / v0 / Replit Agent / Trae SOLO | UI 状态词污染、附件静默丢失、发布流水线挂死 | 预览实测、平台门禁 |
| **桌面端通用 agent** | WorkBuddy / DeepSeek Harness | connector/权限、记忆层、任务调度 | 落盘文件、任务产物 |
| **CLI** | Claude Code / Codex | 上下文膨胀、修改范围失控 | 测试套件、git diff、构建产物 |
| **IDE 内嵌** | Cursor / Qoder | 同 CLI，外加 IDE 交互层 | 同 CLI |

规则文件（AGENTS.md / CLAUDE.md）这类持久化机制 CLI/IDE 通常有、web 端没有——锁死条款的落点因此不同，框架里两条路都给了。一手案例来自 web 端，其余形态的坑清单为二手支撑，换宿主需重验。

### 效果验证（初步盲评，自测性质）

三臂盲评（带 Skill 作答 / 裸答 / 边界测试，评分方不知道哪卷带 Skill；答题臂与评分臂为独立子代理，但非第三方复现，详见薄弱项申报）：

- **任务测试**：带 Skill **9/10** vs 裸答 **6/10**，5 条专属依据逐条对上案例库、零编造
- **封存题**：带 Skill **9/10** vs 裸答 **4/10**——裸答的关键决策被真实记录证伪，带 Skill 卷近乎复现了当时的真实决策序列
- **两卷合计**：带 Skill **18/20** vs 裸答 **10/20**
- **边界测试**：合格——诚实区分「讲过 / 推断 / 没覆盖」

这是小样本的自测，不是独立复现的基准测试；详见 [FIDELITY.md](FIDELITY.md)。

### 安装

把整个目录放进你的 agent 的 skills 目录：

```bash
# Claude Code
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.claude/skills/agent-command-framework

# WorkBuddy
git clone https://github.com/qianchuan-ai/agent-command-framework.git ~/.workbuddy/skills/agent-command-framework
```

其他支持 skill 机制的 agent（Claude.ai 上传、Codex 等）同理：**整目录放置，入口文件是 `SKILL.md`**。对话式 web 构建平台（Lovable / Bolt.new / v0 类）没有 skills 目录——把 SKILL.md 的内容粘贴进平台的项目规则 / 自定义指令，效果等同。

### 使用

安装后，这些问题会自动触发它：

- 「给 agent 下指令，老是改 A 坏 B，怎么办？」
- 「agent 把我调好的参数改掉了」
- 「明天截止，agent 还在跑上一轮，发布也卡住了，赌还是保？」
- 「用 agent 指挥官的视角看这个问题」

也可以直接说：**「用这套 agent 方法论帮我分析……」**。

### 目录结构

```
agent-command-framework/
├── SKILL.md              # 技能主文件（英文 v3.0）：回路 + 八招式 + 一轮指令模板 + 启发式 + 可证伪条件 + 边界
├── CASE_STUDY.md         # 13 轮实战案例（含失败案例）
├── FIDELITY.md           # 验证报告：初步盲评结果与已知薄弱项
├── CHANGELOG.md          # 更新记录
├── CONTRIBUTING.md / SECURITY.md / CITATION.cff
├── references/
│   ├── casebook.md       # 案例库：9 张案例卡（含 3 张失败案例），全部一手
│   ├── voice.md          # 原话库：17 段带出处的原文引用
│   ├── holdout.md        # 封存件：4 次有岔路的真实决策记录（验证考题底稿）
│   └── zh-guide.md       # 完整中文版方法论（v2.3）
├── examples/             # 4 份真实指令对照：首轮指令 / 报障 / 带锁定的增量修改 / 验收与截止决策
├── templates/            # 项目约束、每轮迭代记录、回归清单三份模板
├── docs/                 # 安装、兼容性（已验证/格式兼容/计划支持）、验证口径
└── .github/ISSUE_TEMPLATE/  # Bug、兼容性、功能请求三类模板
```

### 诚实的局限

- 主案例来自 web 端单一平台单一战役；桌面端 / CLI / IDE 的坑清单主要靠官方最佳实践与实战派工作流二手支撑
- 冲刺型项目（10 小时有截止）验证充分，数周长周期项目的回路差异未覆盖
- 定量结论（如「回路贡献 >90%」）来自单战役复盘归因，不是受控实验

框架自己在 SKILL.md 里申报了这些，以及「什么会推翻现在的结论」。
