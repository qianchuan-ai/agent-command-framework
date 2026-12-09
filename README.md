# Agent Command Framework · AI Agent 指挥回路

> **七分在回路设计，三分在单条 prompt 措辞。**（13 轮单战役复盘归因，见「诚实的局限」）

一套把「多轮指挥 AI agent 做真实产品」沉淀成方法的 Skill。来自一次 10 小时、13 轮迭代的真实实战（对话式 web agent 上把一个想法做成可投稿的 3D 水墨游戏），并与官方最佳实践、实战派工作流交叉验证。

English one-liner: *A skill that turns multi-round AI agent collaboration into a repeatable loop — lock, feed evidence, verify, fall back — instead of polishing single prompts.*

## English

A methodology Skill distilled from a real 10-hour, 13-round battle (building and shipping a playable 3D ink-wash game on a conversational web agent), cross-checked against official best practices and practitioner workflows.

- **Core claim**: in multi-round agent collaboration, the loop between rounds (lock / evidence / verify / pave) contributes far more than polishing any single prompt.
- **Eight moves**: Lock-down clauses · Report symptoms only (zero cause-guessing) · Feed artifacts (screenshots, raw errors) · Pave interfaces ahead · Occupy-then-iterate with a fallback · Judge by artifacts, not UI status words · Regression checklist every round · Demand a plan before big changes.
- **Works on any conversational agent** — web build platforms (Lovable / Bolt.new / v0 / Replit Agent / Trae SOLO), desktop agents (WorkBuddy / DeepSeek Harness), CLI (Claude Code / Codex), and IDE-embedded (Cursor / Qoder). Same loop, pitfalls differ by form factor.
- **Validated** by a blind three-arm evaluation: with-skill 18/20 vs baseline 10/20 on two tests; honest boundary reporting. See [FIDELITY.md](FIDELITY.md).
- **Install**: put the whole folder into your agent's skills directory; entry file is `SKILL.md`.

## 为什么需要它

给 AI agent 下指令做产品，多数人卡在两处：

1. **单条 prompt 打磨得很好，但轮与轮之间没有回路** —— 改好一样坏一样，agent 顺手重置你调好的参数；
2. **信了不该信的东西** —— agent 的自述、平台 UI 的状态词、回复字数。

本框架的答案是一条回路：

```
占坑 → 锁定 → 增量 → 验收 → 覆盖
```

## 八个招式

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

## 所有对话型 agent 都适用：坑因形态而异，回路相同

| 宿主形态 | 代表 | 典型坑 | 验证手段 |
|---|---|---|---|
| **Web 端构建平台** | Lovable / Bolt.new / v0 / Replit Agent / Trae SOLO | UI 状态词污染、附件静默丢失、发布流水线挂死 | 预览实测、平台门禁 |
| **桌面端通用 agent** | WorkBuddy / DeepSeek Harness | connector/权限、记忆层、任务调度 | 落盘文件、任务产物 |
| **CLI** | Claude Code / Codex | 上下文膨胀、修改范围失控 | 测试套件、git diff、构建产物 |
| **IDE 内嵌** | Cursor / Qoder | 同 CLI，外加 IDE 交互层 | 同 CLI |

规则文件（AGENTS.md / CLAUDE.md）这类持久化机制 CLI/IDE 通常有、web 端没有——锁死条款的落点因此不同，框架里两条路都给了。一手案例来自 web 端，其余形态的坑清单为二手支撑，换宿主需重验。

## 效果验证

三臂盲评（带 Skill 作答 / 裸答 / 边界测试，评分方不知道哪卷带 Skill；**自测性质**——答题臂与评分臂为独立子代理，但非第三方复现，详见薄弱项申报）：

- **任务测试**：带 Skill **9/10** vs 裸答 **6/10**，5 条专属依据逐条对上案例库、零编造
- **封存题**：带 Skill **9/10** vs 裸答 **4/10**——裸答的关键决策被真实记录证伪，带 Skill 卷近乎复现了当时的真实决策序列
- **两卷合计**：带 Skill **18/20** vs 裸答 **10/20**
- **边界测试**：合格——诚实区分「讲过 / 推断 / 没覆盖」

详见 [FIDELITY.md](FIDELITY.md)。

## 安装

把整个目录放进你的 agent 的 skills 目录：

```bash
# Claude Code
git clone https://github.com/<you>/agent-command-framework.git ~/.claude/skills/agent-command-framework

# WorkBuddy
git clone https://github.com/<you>/agent-command-framework.git ~/.workbuddy/skills/agent-command-framework
```

其他支持 skill 机制的 agent（Claude.ai 上传、Codex 等）同理：**整目录放置，入口文件是 `SKILL.md`**。对话式 web 构建平台（Lovable/Bolt.new/v0 类）没有 skills 目录——把 SKILL.md 的内容粘贴进平台的项目规则/自定义指令，效果等同。

## 使用

安装后，这些问题会自动触发它：

- 「给 agent 下指令，老是改 A 坏 B，怎么办？」
- 「agent 把我调好的参数改掉了」
- 「明天截止，agent 还在跑上一轮，发布也卡住了，赌还是保？」
- 「用 agent 指挥官的视角看这个问题」

也可以直接说：**「用这套 agent 方法论帮我分析……」**。

## 目录结构

```
agent-command-framework/
├── SKILL.md              # 主框架：8 招式 + 一轮指令五段模板 + 4 心智模型 + 9 案例 + 可证伪条件 + 边界申报
├── FIDELITY.md           # 验证报告：三臂盲评结果与已知薄弱项
└── references/
    ├── casebook.md       # 案例库：9 张案例卡（含 3 张失败案例），全部一手
    ├── voice.md          # 原话库：17 段带出处的原文引用
    └── holdout.md        # 封存件：4 次有岔路的真实决策记录（验证考题底稿）
```

## 诚实的局限

- 主案例来自 web 端单一平台单一战役；桌面端/CLI/IDE 的坑清单主要靠官方最佳实践与实战派工作流二手支撑
- 冲刺型项目（10 小时有截止）验证充分，数周长周期项目的回路差异未覆盖
- 定量结论（如「回路贡献 >90%」）来自单战役复盘归因，不是受控实验

框架自己在 SKILL.md 里申报了这些，以及「什么会推翻现在的结论」。

## License

[MIT](LICENSE)
