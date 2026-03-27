---
name: quant-research-worktrees
description: Use when running or cleaning up quant strategy experiments with git worktree, especially when hypotheses are mixing together, experiment branches lack a clean lifecycle, or a repository needs `.research/worktrees`, `research.md`, archive records, and promote/discard/archive rules.
---

# Quant Research Worktrees

## Overview

Treat each experiment as a disposable worktree backed by a durable research registry.

**Core principle:** one worktree answers one experiment question. The durable record lives under `.research/` on a long-lived branch, not only inside the temporary experiment branch.

**Announce at start:** "I'm using the quant-research-worktrees skill to organize this experiment."

## Hard Rules

- Use one worktree for one experiment question.
- Start a new worktree if the hypothesis, parent baseline, or evaluation standard changes.
- Keep the durable registry under `.research/`.
- Do not delete an experiment worktree until the archive record and ledger entry are persisted onto a durable branch.
- Do not merge the full noisy experiment history back to the baseline when a minimal integration will do.
- Ask the user if the durable target branch is ambiguous.

## Initialize The Repository

Before creating the first experiment in a repository, verify the current directory is inside a git repository.

If `.research/` does not exist at the repository root, create:

```text
.research/
  .gitignore
  research_log.md
  archive/
  worktrees/
```

Write `.research/.gitignore` as:

```gitignore
worktrees/
```

Initialize `.research/research_log.md` as:

```markdown
| branch | parent | hypothesis | status | promoted_to | note |
|---|---|---|---|---|---|
```

Verify the worktree directory is ignored before using it:

```bash
git check-ignore -q .research/worktrees
```

If the check fails, fix the ignore rules before creating any worktree.

## Name The Experiment

Use the same experiment id across branch, worktree, and archive file.

- Branch: `exp-YYYYMMDD-<slug>`
- Worktree: `.research/worktrees/<branch>`
- Archive: `.research/archive/YYYY-MM-DD-<branch>.md`

Example:

- Branch: `exp-20260327-order-imbalance-open`
- Worktree: `.research/worktrees/exp-20260327-order-imbalance-open`
- Archive: `.research/archive/2026-03-27-exp-20260327-order-imbalance-open.md`

## Start The Experiment

Before coding or backtesting, define these fields:

- `hypothesis`
- `parent`
- `branch`
- `change`
- `expectation`
- `evaluation`

Create the worktree from the parent baseline or parent branch:

```bash
git worktree add ".research/worktrees/<branch>" -b "<branch>" "<parent>"
```

Inside the new worktree, create `research.md` immediately.

Use this template:

```markdown
# hypothesis
<one falsifiable experiment question>

## parent
<baseline branch or parent branch>

## branch
<exp-YYYYMMDD-slug>

## change
- <change 1>
- <change 2>

## expectation
<what should improve and why>

## evaluation
- compare against <parent>
- list the metrics that decide pass or fail
- require out-of-sample evidence, not only in-sample improvement

## result
- <fill at conclusion>

## status
active

## reason
<fill at conclusion>
```

Add a new row to `.research/research_log.md` with `status=active` as soon as the experiment starts.

## Work Inside The Experiment

Keep `research.md` current while the experiment runs.

Update it whenever you:

- change the implementation direction inside the same hypothesis
- observe a material backtest result
- decide a metric matters more than expected
- discover a meaningful failure mode

Stay in the same worktree only when the experiment question is still the same.

Allowed in the same worktree:

- fix bugs in the current implementation
- rerun backtests for the same hypothesis
- add diagnostics, plots, and comparisons for the same evaluation standard
- make small corrections without changing the parent, hypothesis, or evaluation criteria

Start a new worktree when:

- the hypothesis changes
- the parent baseline changes
- the evaluation criteria change
- a new idea is being tried on top of the current experiment
- the current experiment already reached a final status
- a follow-up iteration begins after a successful promotion

## Close The Experiment

Every experiment must end in exactly one final status:

- `promote`
- `discard`
- `archive`

Do not leave experiments in an indefinite holding state.

At conclusion:

1. Complete `research.md` with `result`, final `status`, and `reason`.
2. Copy the final record to `.research/archive/YYYY-MM-DD-<branch>.md`.
3. Update the ledger row in `.research/research_log.md`.
4. Persist the archive and ledger changes onto a durable branch.
5. Remove the worktree.
6. Delete or merge the experiment branch only after persistence is complete.

## Persist The Durable Record

Writing `.research/archive/...` inside the experiment worktree is not enough by itself. Those changes are still on the experiment branch until they land on a durable branch.

Treat the durable branch as the branch that should still contain the research registry later, usually the mainline or the parent baseline.

Use these rules:

| Final status | What must land on the durable branch | Code changes? |
|---|---|---|
| `promote` | Archive file + ledger update + validated implementation | Yes |
| `discard` | Archive file + ledger update | No |
| `archive` | Archive file + ledger update | No |

For `promote`:

- integrate the minimum validated diff back into the target baseline
- include the archive file and ledger update in that durable history
- prefer a clean merge path such as squash or cherry-pick when appropriate

For `discard` or `archive`:

- persist only the registry changes onto the durable branch
- do not keep the archive file only on the experiment branch
- do not merge exploratory code just to preserve the experiment record

If the target branch for persistence is unclear, stop and ask.

## Final Commit Message

Write a searchable closing commit message for the experiment summary.

Use this template:

```text
[RESEARCH][<status>] <short summary>

parent: <parent>
branch: <branch>
hypothesis: <one-line hypothesis>
result: <one-line conclusion>
reason: <why this outcome happened>
```

For promoted experiments, add:

```text
merged-to: <durable target branch>
```

## Remove The Worktree Cleanly

After the durable record exists on the durable branch:

```bash
git worktree remove ".research/worktrees/<branch>"
```

If the experiment branch is no longer needed:

```bash
git branch -d "<branch>"
```

Use force deletion only if the user explicitly approves it.

## Quick Reference

| Situation | Action |
|---|---|
| Repo has no `.research/` | Initialize `.research/`, `.gitignore`, ledger, archive, worktrees |
| `.research/worktrees` is not ignored | Fix ignore rules before creating worktrees |
| New hypothesis | Start a new experiment worktree |
| New evaluation standard | Start a new experiment worktree |
| Experiment succeeds | Persist archive + ledger + minimal validated code to durable branch |
| Experiment fails | Persist archive + ledger only to durable branch |
| Worktree deleted but archive only exists on experiment branch | Cleanup is incomplete |
| Durable target branch unclear | Ask before persisting or merging |

## Common Mistakes

### Reusing one worktree for multiple ideas

- Problem: experiment boundaries blur and results stop being trustworthy
- Fix: close the current experiment and start a new worktree

### Using `.worktrees/` instead of `.research/worktrees/`

- Problem: worktree storage and research registry become disconnected
- Fix: keep active experiment worktrees under `.research/worktrees/`

### Writing `research.md` only at the end

- Problem: the agent backfills a story instead of recording real decisions
- Fix: create `research.md` immediately after creating the worktree

### Deleting the worktree before durable persistence

- Problem: archive and ledger updates may disappear with the experiment branch
- Fix: persist the registry changes to a durable branch before cleanup

### Merging the whole exploration history for a promoted result

- Problem: the baseline absorbs experiment noise and partial failures
- Fix: merge or cherry-pick the minimum validated diff

## Red Flags

Stop and reset the workflow if you catch any of these:

- "I can just try one more idea in this same worktree"
- "I'll write `research.md` after I see the results"
- "The archive file exists in the experiment branch, so it's durable enough"
- "I should merge the whole branch because the experiment succeeded"
- "I don't know which branch should hold the durable record, but I'll guess"

All of these mean the experiment lifecycle is drifting.
