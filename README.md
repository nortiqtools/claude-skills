# NortiQ Claude Skills

Free, open-source skills for Claude Code, written and tested by the NortiQ team.

Each skill is a folder with a `SKILL.md` that Claude Code picks up automatically. This repository is also a Claude Code plugin, and a marketplace that lists it.

## Install

**As a plugin, straight from this repo:**

```bash
/plugin marketplace add nortiqtools/claude-skills
/plugin install dependency-upgrade@nortiqtools
```

**Personal (available in every project):**

```bash
git clone https://github.com/nortiqtools/claude-skills.git
cp -r claude-skills/dependency-upgrade ~/.claude/skills/
```

**Project only (shared with your team via git):**

```bash
git clone https://github.com/nortiqtools/claude-skills.git
mkdir -p .claude/skills
cp -r claude-skills/dependency-upgrade .claude/skills/
```

Then start Claude Code and describe what you want, for example: "help me upgrade the outdated dependencies in this repo safely."

## Skills in this repo

| Skill | What it does |
| --- | --- |
| [dependency-upgrade](dependency-upgrade/SKILL.md) | Turns a wall of outdated dependencies into a safe, ordered upgrade plan with a verification checklist after each step. |

## Why free?

We sell curated Claude skill packs at [nortiqtools.github.io/ai-ccskills](https://nortiqtools.github.io/ai-ccskills/). The skills in this repo are original, complete and useful on their own - they are not samples, trials or cut-down versions of the paid packs. We publish them because good skills should be shared, and because it is the honest way to show how we write them.

## Contributing

Found a bug in a skill or a case it handles badly? Open an issue with the repo state and Claude's output. Pull requests that improve an existing skill are welcome; please keep the plain, instruction-first writing style.

## License

MIT. See [LICENSE](LICENSE).
