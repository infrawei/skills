# infrawei skills

Agent skills published by [infrawei](https://infrawei.com/). Each top-level folder is one skill with its own license.

| Skill | What it does | License |
|---|---|---|
| [wright-dair](wright-dair/) | Joshua Wright's Dynamic Incident Response (DAIR) model: prepare, detect, verify and triage, the response loop, debrief | CC BY 4.0 |

## Install

```bash
npx skills add https://github.com/infrawei/skills --skill wright-dair
```

Or without Node, straight from GitHub:

```bash
curl -L https://github.com/infrawei/skills/archive/refs/heads/main.tar.gz | tar -xz -C ~/.agents/skills --strip-components=1 skills-main/wright-dair
```

Claude Code reads `~/.claude/skills`, so link it there too:

```bash
ln -sfn ~/.agents/skills/wright-dair ~/.claude/skills/wright-dair
```
