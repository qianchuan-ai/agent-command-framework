# Changelog

## v0.2.2 · 2027-01-01

- `docs/compatibility.md`: Codex CLI 0.171.0 tested on `xing4.1-preview` through a `/v1/responses` provider — skill loads when named in the prompt and changes the answer (five-block template, cases C01 + C03, time box, rollback); one plain prompt answered generically. Codex test notes added
- `docs/installation.md`: Codex section gains the provider notes from the test (`wire_api = "responses"`, `web_search = "disabled"` when the endpoint rejects the `web_search` tool)

## v0.2.1 · 2027-01-01

- `docs/compatibility.md`: Claude Code 2.1.309 tested — skill loads and is usable when invoked; automatic selection fired once in five prompts; naming the skill in the prompt worked. Codex 0.171.0: installed, `codex exec` could not complete (model provider connection errors), marked not verified
- `docs/validation.md`: replication log added — one paired prompt on Claude Code, no difference between arms when the skill was not selected
- `README.md`: two SVG diagrams (the five-stage loop, one-round two-ways comparison), plus a note on naming the skill if a host does not select it
- `docs/assets/loop.svg`, `docs/assets/good-vs-bad.svg`

## v0.2.0 · 2026-12-31

- `SKILL.md` rewritten as an English execution layer (skill 3.0): the loop, eight moves, per-round template, heuristics, falsifiable claims, declared boundaries; trimmed to fit a single skill load
- Full Chinese methodology (v2.3) moved to `references/zh-guide.md`; the bilingual trigger phrases stay in the frontmatter description
- New `CASE_STUDY.md`: the 13-round build, with three failure types (new layer hides old layer, plausible wrong diagnosis, misleading status signals) and what each changed in the method
- New `examples/` — four worked instruction exchanges from the same record
- New `templates/` — project constraints, iteration report, regression checklist
- New `docs/` — installation, compatibility (tested / format-compatible / planned), validation notes
- New `CONTRIBUTING.md`, `SECURITY.md`, `CITATION.cff`, and three issue templates (bug, compatibility, feature request)
- README updated: file guide, repo map, English skill notice
## v0.1.0 · 2026-12-31

- First tagged release of Agent Collaboration Loop
- README rewritten: English-first screen, five-stage loop diagram (Mermaid), preliminary-evaluation wording, install placeholder fixed
- Repo: topics added, Discussions enabled

## 2.3 · 2026-12-09

- **反向复审补丁**：招式 2「只报现象」补分界线——零猜测禁的是原因假设，事实性已试清单（「重启过、旧版本正常」）必须报，防 agent 重复踩死胡同（多个独立调试指南交叉印证）
- README 顶部 slogan 补「单战役复盘归因」出处，防 n=1 数字被读成定律

## 2.2 · 2026-12-09

- **宿主模型泛化**：从「对话式平台 + 本地 CLI 两类」扩为**所有对话型 agent 四形态**——web 端构建平台 / 桌面端通用 agent（WorkBuddy、DeepSeek Harness）/ CLI（补 Codex）/ IDE 内嵌（补 Qoder）；回路平台无关，坑清单按形态区分
- 锚定判定按「有无可编程产物」重述：CLI/IDE/桌面端判产物，纯对话形态锚定自己消息原文
- 占坑保底补桌面端对应物（已发布/已存档产物版本）；README 盲评表述去「独立」歧义（标明自测性质）；安装节补对话式平台替代装法（粘贴进项目规则）
- 触发语与边界申报同步扩展；README 宿主表改四形态，English 段同步

## 2.1 · 2026-12-09

- 新增：**一轮指令的固定结构**——五段模板（锁定/任务/证据/验收/回归）+ 坏指令对照示例
- 新增：**什么会推翻现在的结论**——四条可证伪条件，对应结论的降级路径
- 修正：三臂盲评数字口径——「18/20 vs 10/20」为任务测试与封存题两卷合计（9+9 vs 6+4），原表述误标为任务测试单项
- 修正：验证报告薄弱项 #1（保底升级机制已入招式正文）与 #2（案例库规模表述改为通用语言）
- 边界申报补显：本地 CLI 侧无一手战役案例，坑清单全部二手、换宿主必须重验
- README 增补 English 概览段

## 2.0 · 2026-12-09

- 初次公开发布版本：从单一实战复盘泛化为通用 AI agent 指挥回路（对话式平台 + 本地 CLI 两类宿主）
- 结构：SKILL.md 主框架 + casebook / voice / holdout 三个 references + FIDELITY 验证报告

## 1.0 · 2026-12-08

- 13 轮实战复盘初稿（单一宿主内部使用）
