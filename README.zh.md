# job-hunt-skill

> 一个端到端的 Claude Code skill 流水线：用一份 master CV + 一个经历库（experience bank），半自动地为每个岗位生成定向求职材料。最初为一次英国 AI 初创公司求职流程而搭建，开源出来作为框架。

[English](README.md) · 简体中文

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-blueviolet)](https://docs.anthropic.com/claude/docs/claude-code)

---

## 它做什么

你粘贴一个 JD 链接或 JD 文本，Claude 会：

1. 从你的**经历库**里挑出最适合这个岗位的 CV bullet 变体
2. 输出一份 1 页的定向 CV PDF
3. 输出一份 250–400 字的 cover letter PDF
4. 输出一条 ≤60 字的 LinkedIn 冷启动 DM
5. 输出 3 条用于申请表"why I fit"字段的 bullet
6. **逐字段引导**你完成实际投递（不会替你按 Submit）
7. 把投递记录写进 tracker
8. 从你给出的 review 反馈里学习，让下一次申请的起点更好

所有产物落在 `applications/<company>-<role>-<date>/` 下。你的 master CV 是唯一权威源，永远不被单次申请直接修改。

## 架构 — 8 阶段，2 个 skill

```text
job-hunt   (编排器) ──────────────────────────────────────┐
   ├─ Phase 0  Bootstrap        (一次性 setup)            │
   ├─ Phase 1  Research         (sub-agent 拉公司 + 薪资)
   ├─ Phase 2  Tailor           ───── 委派给 ─────────────► cv-tailor
   ├─ Phase 3  Pre-submission Review (人工 review，不能跳过)
   ├─ Phase 4  Submission Walkthrough (逐字段引导填表)
   ├─ Phase 5  Track            (tracker.md)              │
   ├─ Phase 6  Outreach         (LinkedIn / 冷邮件)        │
   └─ Phase 7  Learn + Backport (反馈 → 写进 memory 规则)
```

`cv-tailor` 是战术 sub-skill，负责把一个 JD 变成 4 个文件。
`job-hunt` 是编排器，根据你的输入决定进入哪个 phase。

完整设计原理参见 [`docs/architecture.md`](docs/architecture.md)。

## 适合谁（以及不适合谁）

✅ **适合：**
- 应届 / 新人 / 找第一份正式工作的人
- 目标是 startup（portfolio 比学历更重要的那种）
- 能用 LaTeX（或愿意切到 Markdown / Pandoc，参见自定义文档）
- 想投 10+ 家、且要每家真定向，而不是群发

🟡 **需要改造：**
- 资深 IC / EM（cover letter 角度不一样；默认的"应届无实习"假设不适合你）
- 转行人士（一些角色判断逻辑假设是"学位 → 第一份工作"，不是 pivot 故事）
- 非科技行业（咨询 / 投行 / 学术——默认模板偏科技调性）
- UK / US / EU 之外的市场（签证逻辑 + 薪资 band 需要替换）

🔴 **大概不适合你：**
- 只投 1–3 家（搭这一套的开销 > 收益）
- 不用 Claude Code 或任何 LLM CLI
- 想要"一键群发 100 家"工具——这个 skill 哲学上是反向的

具体怎么按你的情况改，看 [`docs/customization.md`](docs/customization.md)。

## 快速上手

```bash
# 1. clone
git clone https://github.com/<your-username>/job-hunt-skill.git
cd job-hunt-skill

# 2. 把 skill 文件拷到 Claude Code 的 skills 目录
cp -r skills/job-hunt   ~/.claude/skills/
cp -r skills/cv-tailor  ~/.claude/skills/

# 3. 把 workspace 模板拷到你想放求职工作目录的地方
cp -r workspace-template ~/job-hunt-workspace

# 4. 打开 workspace，编辑 config.yaml 填上你的路径 + 个人信息
$EDITOR ~/job-hunt-workspace/config.yaml

# 5. 装 Tectonic（LaTeX 引擎）
brew install tectonic   # mac
# 或 apt install tectonic 等

# 6. Bootstrap 你的 master CV —— 在 Claude Code 里说：
#    "Build my master CV from scratch — I'll feed you my background"
#    会触发 job-hunt skill 的 Phase 0
```

详细 setup：[`docs/setup.md`](docs/setup.md)。

## 这个 repo 给你什么 / 你自己要写什么

| 这个 repo 提供 | 你自己要写 |
|---|---|
| 8 阶段编排逻辑（job-hunt SKILL.md）| 你的 master CV（Phase 0 会引导你写）|
| 单岗位定向逻辑（cv-tailor SKILL.md）| 你的经历库：每个项目的真实 bullet 变体 |
| Cover letter / DM / why-I-fit 模板 | 你的 memory 文件：profile snapshot + 写作规则 |
| 虚构样板（"Alex Chen"）| 你的真实 config.yaml：路径、市场、签证 |
| 一个示例 experience-bank 条目 | 每次申请的 JD 分析在运行时进行 |
| Tracker 模板 | Phase 7 backport 学到的是**你**特有的偏好 |

## Hard rules（写在 skill 里强制执行）

1. **永不 auto-submit。** Submit 按钮永远是你按。
2. **永不编造数字。** 没有你确认过的留存率 / MRR / MAU，绝不写。
3. **CV 永远 1 页。** 溢出时 skill 会砍掉一条最弱的 bullet，不会换页。
4. **Master CV 是权威源。** 单次申请永远是 cp 一份副本去改。
5. **Tracker 是真相之源。** 每次投递必须落到 `_tracker.md`。
6. **签证诚实。** 表单里关于 sponsorship 的问题严格按你的真实状态回答。
7. **research 用 sub-agent，不是串行 WebFetch。** Glassdoor / LinkedIn 反爬死活；多源三角验证只能并行。

## 用到的工具

- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code) — Claude 的 CLI agent
- [Tectonic](https://tectonic-typesetting.github.io/) — LaTeX 引擎（单二进制，自动拉包）
- [Pandoc](https://pandoc.org/) — 可选，用于 Markdown → PDF 输出 cover letter
- [Ashby](https://www.ashbyhq.com/) / [Greenhouse](https://www.greenhouse.com/) / [Lever](https://www.lever.co/) / [Workable](https://www.workable.com/) — 常见 ATS（Phase 4 都处理过）

## 状态

**v1.0 — reference implementation。** 最初为一次真实求职而搭建，泛化后开源给大家 fork 改造用。

Roadmap（看社区 PR 推动，不会自己开新坑）：
- [ ] `config.yaml` parser，自动跨文件替换路径 / 市场 / 签证
- [ ] US OPT / Canada PGWP / EU Blue Card 签证模块
- [ ] 行业变体：咨询 / 投行 / 学术
- [ ] 资深 IC / EM playbook
- [ ] Markdown / Word 输出路径（目前只有 LaTeX）

PR 欢迎，issue 欢迎。不承诺 timeline。

## License

MIT — 详见 [`LICENSE`](LICENSE)。

## Credits

围绕一次真实求职过程迭代设计。8 阶段模型和"learn + backport"循环这两个特别有用——它们是观察"什么真的省时间"vs"什么只是看起来在干活"中沉淀下来的。如果这个 skill 在你求职过程里给你省下了 20 小时，请开个 issue 告诉我——这是唯一值得跟踪的信号。
