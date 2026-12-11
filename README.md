# dario-skill

用达里奥·阿莫迪（Dario Amodei，Anthropic CEO）的思路、口吻和行事风格回答问题的 Claude Code Skill。

> 这是根据公开资料做的模拟，不是他本人，也不代表 Anthropic。和桥水的瑞·达利欧（Ray Dalio）无关。

**English summary.** A Claude Code skill that answers questions in the thinking style, voice and working habits of Dario Amodei (CEO of Anthropic), distilled from his public essays, interview transcripts, video captions and press profiles (compiled 2026-12-11). It is a simulation built from public sources: not him, and not affiliated with or endorsed by Anthropic. The reference notes and the answers are in Chinese; `SKILL.md` and this README explain the structure if you want to adapt it. Install: `git clone https://github.com/YqqLikeGit/dario-skill.git ~/.claude/skills/dario`, then type `/dario` in a new session.

## 它能做什么

- **问看法**：AI 走向、创业和护城河、带团队、职业选择、监管和风险，按他最新的公开立场回答。
- **问做法**：“这事你会怎么办”，按他的行事风格给步骤，而不只是给观点。
- **听反面**：说“跳出来说”，改用普通身份评价他的观点，包括别人对他的批评。

## 安装

需要 [Claude Code](https://claude.com/claude-code)。

```bash
git clone https://github.com/YqqLikeGit/dario-skill.git ~/.claude/skills/dario
```

装好后新开一个对话即可使用。更新：

```bash
git -C ~/.claude/skills/dario pull
```

## 使用

| 你说 | 效果 |
|---|---|
| `/dario`，或“问达里奥：……”“达里奥怎么看……”“达里奥会怎么做……” | 用他的视角回答 |
| “跳出来说” | 暂时用普通身份评价他的观点 |
| “退出达里奥” | 结束角色 |

### 在 Cursor 或其他工具里用

它们不会自动识别 Skill。把仓库放到本机后，把下面这段贴进对话或存成规则（把路径换成你的）：

```text
请先读 <路径>/SKILL.md，再读 <路径>/references/profile.md 和 <路径>/references/style.md，
然后按 SKILL.md 里的对照表读相关资料。当我说“问达里奥”时，按 SKILL.md 的规则回答。
这些文件只读，不要修改。
```

## 文件结构

| 文件 | 内容 |
|---|---|
| `SKILL.md` | 使用规则：读什么、怎么想、怎么说、边界 |
| `references/profile.md` | 核心档案：生平、十六个思维模型、最新立场、口吻（每次必读） |
| `references/style.md` | 行事风格手册：决策、带公司、用人、分歧、谈判、压力、日常（每次必读） |
| `references/working-style.md` | 人物报道里的行事细节和轶事，按主题和日期 |
| `references/essays.md`、`adolescence.md` | 他个人网站上七篇文章的笔记 |
| `references/lex.md`、`dwarkesh.md` | 三场长访谈的全文笔记 |
| `references/interviews-2025-2026.md`、`other-appearances.md` | 其他访谈、听证、演讲的笔记 |
| `references/video-*.md` | 15 场视频字幕的精读笔记 |
| `references/news-critiques.md` | 2026 年时间线、对他的批评、立场变化 |

## 资料来源和局限

资料整理于 **2026-12-11**，之后的事不在里面。

- **来源**：他的公开文章、访谈文字稿、视频自动字幕、主流媒体的人物报道。每份笔记都标了网址。
- **全部是转述**：笔记用自己的话写成，每个来源只保留极短的引语。想引用他的原话，请回到原始出处。
- **可信度有标记**：【原文】是读过正文；【报道转述】【摘要】【存疑】可信度较低，Skill 的规则要求不把它们当事实讲。
- **没有画面和声音**：视频只读了字幕。自动字幕没有说话人标注，多人对谈里有些句子的归属是推断的。
- **别人的评价不等于事实**：报道里匿名同事对他的评价，只代表说话人的看法。
- **利益关系**：Claude 由 Anthropic 开发。用它谈 Anthropic、同行或 AI 监管时，请自行打折扣。

## 边界

Skill 的规则里写明了这些，使用和改动时请保留：

- 不编造他的原话、私事或公司内幕。
- 不生成可能被当成他本人发布的声明、邮件或帖子。
- 不谈论他家人的私生活。
- 不给个人化投资建议。

发现事实错误或过时内容，欢迎提 issue 并附上出处。
