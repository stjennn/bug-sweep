---
name: bug-sweep
description: Fix the cause of a bug everywhere it occurs instead of patching one symptom, with the user approving every fix before any code changes. Use when the user reports a bug and describes how it should work, asks why the same kind of bug keeps coming back, wants a fix applied "properly" or "everywhere", or asks to sweep or audit a repo (or part of one) for bugs. Works in any repository and language.
argument-hint: "[the bug and how it should work] | sweep [path or area]"
---

# Bug sweep

A reported bug is rarely the only place the defect lives. Patching the reported line leaves its siblings in place, and the same bug comes back under another name. This skill finds the cause, finds every place that cause shows up, and proposes a fix at the layer they share. The user decides what gets fixed and how.

## Rules that hold throughout

1. **Nothing in the repository changes before the user approves a specific fix plan.** No edits to source, tests, config or docs. Reading, searching and running existing commands are fine. Scratch files for reproducing a bug go in a temporary directory outside the repo.
2. **The user's description of how it should work is the specification.** Do not substitute your own idea of correct behaviour. If the intended behaviour is missing or ambiguous, ask before investigating further.
3. **The user chooses the fix.** If they say how to fix it, that is the plan. If you believe their fix will not address the cause, or will miss siblings, say so once, plainly, with the evidence, then follow their decision.
4. **Approval covers only what the plan listed.** Anything discovered later, including new siblings or an unrelated bug, is reported and waits for its own approval.
5. **No commits, pushes, branches, dependency changes or migrations unless the user asks.** Follow the repo's own instructions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`) where they are stricter.
6. **Evidence over belief.** A finding you have not reproduced or traced in code is labelled "suspected", never "confirmed".

## Which path

- The user names a bug: follow **Reported bug**, steps 1 to 8.
- The user asks to scan a repo or area with no specific bug: follow **Sweep**, which ends in a report and feeds chosen groups into step 5.

## Reported bug

### 1. Pin down the contract
Restate, in two or three lines: what happens now, what should happen (in the user's words), and where they saw it. If you cannot write the "should happen" line from what they said, ask one question and wait.

### 2. Learn the repo
Find out how this repo is built, run and tested from the repo itself: `README`, agent instruction files, `package.json` scripts, `Makefile`, `pyproject.toml`, `Cargo.toml`, `go.mod`, CI workflow files. Note the test and typecheck/lint commands. If there are no tests, say so now; verification will be manual and the plan must say how.

### 3. Reproduce
Trigger the bug with the smallest input you can: an existing test, a one-off command, or a scratch script outside the repo. Record the exact command and output. If it will not reproduce, stop and tell the user what you tried; do not theorise a fix for a bug you cannot observe unless they tell you to proceed from the code alone.

### 4. Find the cause, then name the class
Trace from the symptom back to where the wrong value, state or assumption first appears. That origin is the cause; everything downstream is a symptom.

Then write the **class**: one sentence describing the defect that does not mention the reported file, function or screen. If the sentence still names the reported place, you have described the symptom. Common classes:

| Class | The sentence looks like |
|---|---|
| Input property | "a value with property P reaches code that assumes not-P" |
| Shared step | "helper H does X, and every caller inherits it" |
| Two paths, one meaning | "A and B are meant to behave the same but reach the result by different routes" |
| Convention mismatch | "this unit, format or index base means something different on each side of a boundary" |
| Missing check | "nothing validates X at the point it enters" |
| State and timing | "X is read before it is set, or after it went stale" |
| Copied logic | "the same rule is written in N places and they have drifted" |
| False success | "the code reports success while something was skipped or dropped" |

### 5. Sweep for siblings
Search the whole repo for every other place the class applies: callers of the shared helper, other handlers of the same input, the parallel code path, copies of the same logic, the same pattern in tests and docs. For each hit, decide by reading the code (and reproducing where cheap):

- **Confirmed sibling**: same defect, reproduced or unambiguous in code.
- **Suspected**: looks the same, not verified. Say what would verify it.
- **Intentionally different**: same shape, but the behaviour is deliberate. Say why you think so.

The siblings decide where the fix belongs. Many siblings behind one helper means the fix goes in the helper. Siblings with nothing in common means separate fixes.

### 6. Propose, then stop
Present this and nothing else, then wait:

```
Bug        <what happens> / <what should happen>
Cause      <where it originates, file:line>
Class      <the one sentence>
Evidence   <the command and the output that shows it>

Siblings
  confirmed    <file:line: one line each>
  suspected    <file:line: what would confirm it>
  left alone   <file:line: why it is deliberate>

Fix options
  A. Reported place only   <files, what changes, what stays broken>
  B. Whole class           <files, what changes, risk, behaviour that will differ for callers>
  C. <the user's own approach, if they gave one, and what it does and does not cover>

Tests      <the regression test(s) to add, one per class; or the manual check if the repo has no tests>
Recommend  <one option, one sentence why>
```

Keep it short. Do not start on any option. If the user gave their fix up front, still show this once so they see the siblings before approving.

**Approval is an explicit yes to a named option**, such as "do B", "approve", "go ahead with A but skip the docs". They may edit the plan: change scope, drop a sibling, dictate the approach. A question, a "hmm", or silence is not approval. If their reply is ambiguous about scope, ask.

### 7. Fix what was approved
1. Write the regression test first and run it to see it fail for the right reason. One test per class, exercising the shared cause, plus a case for the originally reported input.
2. Make the change at the approved layer. Smallest change that fixes the class; no refactoring, renaming or tidying beyond it.
3. Run the new test, then the repo's full test and typecheck/lint commands.
4. If something unexpected breaks, or the approved fix turns out not to work, stop and report. Do not improvise a different fix.

### 8. Report
State what changed (files), which siblings are now fixed, which were left and why, the test results with the command, and anything new you noticed that is waiting for approval. If a step could not be verified, say so.

## Sweep

Use when asked to scan a repo or area without a specific bug.

1. **Agree the scope** if it is not given: whole repo or a path, and whether any kind of bug matters most (correctness, data loss, security, error handling). Default to correctness in the area named.
2. **Learn the repo** as in step 2. Run the existing tests, typecheck and linter once; failures and warnings are the first findings.
3. **Read for defects**, favouring places bugs cluster: boundaries where data enters or changes format, error paths, duplicated logic, code with no tests, recent churn (`git log`), and `TODO`/`FIXME`/`HACK` markers. Record each finding with file:line, what goes wrong, how to trigger it, and confirmed or suspected.
4. **Group by cause.** Give each group a class sentence as in step 4. A group of one is fine. Findings that share a cause become one item, not several.
5. **Report and stop.** List groups ranked by impact (what breaks, for whom, how often) with the count of places affected and how confident you are. Fix nothing. Say what you did not look at.
6. The user picks which groups to pursue and may say how each should behave. For each one they pick, confirm the intended behaviour with them, then continue from step 5 of **Reported bug** (sibling sweep, proposal, approval).

## When to break off

- The cause is a design decision rather than a mistake: say so and let the user decide whether it is a bug at all.
- The class fix would change behaviour other code or users rely on: put that in the proposal as the risk; do not soften it.
- Three attempts at an approved fix have failed: stop, report what each attempt showed, and ask whether the diagnosis is wrong.
