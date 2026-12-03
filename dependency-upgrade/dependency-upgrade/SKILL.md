---
name: dependency-upgrade
description: Use when the user wants to upgrade outdated dependencies, deal with a long npm outdated / pip list --outdated / cargo outdated report, or asks why an upgrade broke something. Turns a wall of outdated packages into a safe, ordered upgrade plan with verification after each step.
---

# Dependency Upgrade Assistant

Upgrading dependencies is where small changes cause big, confusing breakage. This skill upgrades in small, verified steps instead of one giant leap.

## Before touching anything

1. **Establish the baseline.** Run the project's existing checks first: tests, build, typecheck. If the baseline is already red, tell the user and fix that before upgrading anything. Never upgrade on top of a broken baseline - you will not be able to tell what broke.
2. **Snapshot the current state.** Make sure the working tree is clean or the user knows what is uncommitted. The lockfile is the rollback plan; it must be in git.
3. **Get the outdated report.** Use the ecosystem's own tool: `npm outdated`, `pnpm outdated`, `pip list --outdated`, `cargo outdated`, `bundle outdated`. Capture the full output before starting.

## Order the upgrades by risk

Do not upgrade everything at once. Order the work:

1. **Patch versions first** (x.y.Z). Almost always safe.
2. **Minor versions next** (x.Y.z), within the same major.
3. **Tooling and dev-only packages** (linters, formatters, test runners) before anything that ships to production.
4. **Major versions last, one package at a time.** For each major upgrade, read that package's changelog or migration guide before running the install. If the package has no changelog, say so and treat the upgrade as higher risk.

Keep frameworks and their plugins together: if you upgrade a framework, check every plugin that lists it as a peer dependency in the same step.

## For each step

1. Install only that step's packages.
2. Run the verification: the project's tests, build and typecheck - whatever the baseline used.
3. If verification fails, do not continue to the next step. Diagnose first: read the actual error, check the package's issue tracker for the version pair involved, and only then propose a fix or a rollback. Report honestly: "upgrading X to 4.2 broke the build with <error>; I rolled it back" is a good outcome, not a failure.
4. Commit the step separately so a bad step can be reverted alone.

## What never to do

- Never run the ecosystem's "upgrade everything" command (`npm update` across majors, `pip install --upgrade` on everything) without the user's explicit approval.
- Never edit the lockfile by hand to force a resolution unless the user asked for that specific override.
- Never silence a peer-dependency warning with a force flag as the first response. Report the conflict and the options.
- Never claim the upgrade "worked" because the install command exited 0. Only the project's own checks prove that.

## Final report

End with a short summary the user can act on: what was upgraded and to which versions, what was skipped and why, what broke and how it was handled, and what remains (usually the risky majors) as an explicit, optional next step.
