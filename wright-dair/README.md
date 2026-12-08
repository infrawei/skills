# wright-dair: Dynamic Incident Response as an agent skill

An agent skill built from *Dynamic Incident Response: A Framework for Security Teams* by Joshua Wright (SANS Institute, 2026). It gives a coding or ops agent the book's DAIR model: Prepare, Detect, Verify and Triage, the Response Actions Loop (Scope, Contain, Eradicate, Recover) and Debrief, plus the decision rules for ransomware, cloud and OT incidents.

Published by [infrawei](https://infrawei.com/skills/wright-dair/). Generated with [book-to-skill](https://github.com/virgiliojr94/book-to-skill), then reviewed.

## Install

Any host that reads `~/.agents/skills` (Copilot CLI, Amp, Codex, OpenCode):

```bash
curl -L https://github.com/infrawei/skills/archive/refs/heads/main.tar.gz | tar -xz -C ~/.agents/skills --strip-components=1 skills-main/wright-dair
```

Claude Code also needs a link:

```bash
ln -sfn ~/.agents/skills/wright-dair ~/.claude/skills/wright-dair
```

Or with the skills CLI:

```bash
npx skills add https://github.com/infrawei/skills --skill wright-dair
```

## What's inside

| File | What it holds |
|---|---|
| `SKILL.md` | Core frameworks, chapter index, topic index |
| `chapters/` | 20 chapter files: frameworks, anti-patterns, one worked example each |
| `cheatsheet.md` | Decision rules, thresholds and tells |
| `patterns.md` | Techniques, when to use them, trade-offs |
| `glossary.md` | Key terms with chapter references |

The files are summaries and restructured notes, not the book's text. Command listings, vendor console walkthroughs and dated figures were cut on purpose; read the book for those.

## License and attribution

Based on "Dynamic Incident Response: A Framework for Security Teams" by Joshua Wright, © 2026 The Escal Institute of Advanced Technologies, Inc. d/b/a SANS Institute, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Source: https://dl.dynamicincidentresponse.com/dynamicir.pdf

Changes: the book was condensed into summaries, decision rules, patterns and a glossary; tool walkthroughs and statistics were removed. This skill is released under CC BY 4.0 as well. It is not endorsed by Joshua Wright or SANS Institute; the SANS name and logo are SANS trademarks and are not covered by the license.
