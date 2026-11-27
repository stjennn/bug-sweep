# bug-sweep

An agent skill that fixes the cause of a bug everywhere it occurs, instead of patching the one place it was reported. Nothing is changed until you approve a specific fix.

## How you use it

Tell the agent the bug and how it is supposed to work:

> /bug-sweep The export button downloads an empty file when the date range crosses a month boundary. It should export every row in the range.

The agent reproduces it, finds the cause, searches the repo for every other place the same cause applies, and shows you a short proposal: the cause, the siblings it found, and fix options (reported place only, the whole class, or your own approach). It then waits.

You reply with what to fix and how, for example "do B", "A only", or "fix it by validating in the parser instead, and leave the CLI alone". Only then does it write a regression test, make the change and run the tests.

To scan without a specific bug:

> /bug-sweep sweep src/billing

This produces a report of findings grouped by shared cause and fixes nothing. Pick the groups you want and it continues from the proposal step.

## Install

This repository is private, so you need to have been added as a collaborator and be signed in to GitHub on your machine (`gh auth login`, or an SSH key).

With the skills CLI, for all your projects:

```bash
npx skills add stjennn/bug-sweep -g -a claude-code
```

Or by hand:

```bash
git clone https://github.com/stjennn/bug-sweep.git ~/.claude/skills/bug-sweep
```

For one project only, clone into `<repo>/.claude/skills/bug-sweep` instead. To update later, run `npx skills update bug-sweep -g` or `git pull` in the folder.

It is a single `SKILL.md` with no scripts or dependencies, and it works in any repository and language. Other agents that read the `SKILL.md` format can use it from their own skills folder.
