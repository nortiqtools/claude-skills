# Dependency Upgrade

A Claude Code skill that upgrades a project's outdated dependencies one step at a time, running your tests and build after each step, instead of upgrading the whole list at once and debugging for a week.

It is for the repo you inherited, the one with forty packages behind and no record of why they were pinned. It works with npm, pnpm, yarn, pip, cargo and bundler.

## What it does

Full instructions: [dependency-upgrade/SKILL.md](dependency-upgrade/SKILL.md)

- Runs the project's tests and build first. If the baseline is already red, it stops and says so instead of upgrading on top of a broken tree.
- Orders the work: patch versions, then minors, then dev tooling, then major versions one at a time.
- Runs the same checks after every step and stops at the first failure.
- Commits each step on its own, so a bad step can be reverted without unwinding the rest.
- Ends with a report: what moved, what broke, what it skipped and why.

## Example

A real `npm outdated` from a small Express app:

```text
Package  Current  Wanted  Latest
chalk      4.1.2   4.1.2   6.0.1
express   4.22.3  4.22.3   5.3.0
```

Everything else in that project was already current inside its range, so the work is those two major upgrades. What the skill does with that report:

1. Baseline first: run the tests and the build. If they fail, stop and report that, because nothing after it would be trustworthy.
2. `chalk` 4 to 5 on its own, checks, commit.
3. `chalk` 5 to 6 on its own, checks, commit.
4. `express` 4 to 5 on its own, after reading its migration guide, checks, commit.
5. Any step that fails gets reverted and named in the final report rather than carried forward.

## Install

As a plugin, from this repo:

```bash
/plugin marketplace add nortiqtools/claude-skills
/plugin install dependency-upgrade@nortiqtools
```

By hand, for every project:

```bash
git clone https://github.com/nortiqtools/claude-skills.git
cp -r claude-skills/dependency-upgrade ~/.claude/skills/
```

By hand, for one project only:

```bash
git clone https://github.com/nortiqtools/claude-skills.git
mkdir -p .claude/skills
cp -r claude-skills/dependency-upgrade .claude/skills/
```

Then ask Claude Code something like "upgrade the outdated dependencies in this repo safely".

## Why it is free

This skill is free and MIT licensed. We also sell packs of ready-made skills for specific jobs, at [nortiqtools.github.io/ai-ccskills](https://nortiqtools.github.io/ai-ccskills/). Nothing in this repository is a cut-down version of them.

## Contributing

If the skill handles a case badly, open an issue with the project state and what Claude did. Pull requests that improve it are welcome. Keep the plain, instruction-first writing.

## License

MIT. See [LICENSE](LICENSE).
