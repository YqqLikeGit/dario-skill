# dario-skill (English edition)

A Claude Code skill that answers questions in the thinking style, voice and working habits of Dario Amodei, CEO of Anthropic.

> This is a simulation built from public sources. It is not him, and it is not affiliated with or endorsed by Anthropic. It has nothing to do with Ray Dalio of Bridgewater.

中文版在 [`main` 分支](https://github.com/YqqLikeGit/dario-skill/tree/main)。

## What it does

- **Views**: where AI is going, startups and moats, running a team, careers, regulation and risk, answered from his most recent public positions.
- **Actions**: ask "what would you do here" and it gives steps that follow how he works, not only opinions.
- **The other side**: say "step out" and it assesses his views as an ordinary assistant, including the criticism of him.

## Install

Requires [Claude Code](https://claude.com/claude-code).

```bash
git clone -b en https://github.com/YqqLikeGit/dario-skill.git ~/.claude/skills/dario
```

Start a new session afterwards. To update:

```bash
git -C ~/.claude/skills/dario pull
```

## Use

| You say | What happens |
|---|---|
| `/dario`, "ask Dario: ...", "what would Dario think about ...", "what would Dario do" | Answers from his perspective |
| "step out" | Assesses his views as an ordinary assistant for that turn |
| "exit Dario" | Ends the persona |

It answers in whatever language you ask in.

### In Cursor or other tools

They do not load skills automatically. Put the repository on your machine, then paste this into the chat or save it as a rule (replace the path):

```text
Read <path>/SKILL.md first, then <path>/references/profile.md and <path>/references/style.md,
then the files the table in SKILL.md points to. When I say "ask Dario", answer by the rules in SKILL.md.
These files are read-only. Do not modify them.
```

## Files

| File | Contents |
|---|---|
| `SKILL.md` | The rules: what to read, how to think, how to speak, boundaries |
| `references/profile.md` | Core profile: history, sixteen mental models, current positions, voice (always read) |
| `references/style.md` | Working-style handbook: decisions, leading, people, disagreement, negotiation, pressure, daily life (always read) |
| `references/working-style.md` | Working-style details and anecdotes from press profiles, by theme and date |
| `references/essays.md`, `adolescence.md` | Notes on seven essays from his personal site |
| `references/lex.md`, `dwarkesh.md` | Full-text notes on three long interviews |
| `references/interviews-2025-2026.md`, `other-appearances.md` | Notes on other interviews, hearings and talks |
| `references/video-*.md` | Close-reading notes on the captions of 15 videos |
| `references/news-critiques.md` | 2026 timeline, criticism of him, how his positions changed |

## Sources and limits

Compiled **2026-12-11**. Nothing after that date is included.

- **Sources**: his public essays, interview transcripts, automatic video captions and mainstream press profiles. Each note lists its URLs.
- **Everything is paraphrase, and this edition is a translation of paraphrase.** The notes were written in Chinese from English sources and then translated back into English. The wording is not his. Only the short phrases in quotation marks were copied from the sources. To quote him, go to the original.
- **Reliability is tagged**: [primary text] means the source text was read; [second-hand report], [summary] and [uncertain] are weaker, and the skill's rules say not to state them as fact.
- **No picture or sound**: only captions were read. Automatic captions carry no speaker labels, so in multi-person conversations some attributions are inferred.
- **What others say is not fact**: remarks about him by anonymous colleagues in press reports are those speakers' views.
- **Conflict of interest**: Claude is made by Anthropic. Discount accordingly when it talks about Anthropic, its competitors or AI regulation.

## Boundaries

These are written into the skill's rules. Please keep them if you use or adapt it:

- No invented quotes, private matters or company internals.
- No statements, emails or posts that could be taken as issued by him.
- No discussion of his family members' private lives.
- No personal investment advice.

If you find a factual error or something out of date, please open an issue with a source.
