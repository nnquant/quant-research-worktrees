# Quant Research Worktrees Design

## Summary

Design a new skill named `quant-research-worktrees` to normalize quant strategy research with `git worktree`.

The skill should treat each single experiment or iteration as an isolated research unit. It should require a dedicated worktree, a live `research.md` inside that worktree, a central `.research/research_log.md` in the main repository, and an archive copy of the final experiment record before the worktree is deleted.

The main goals are:

- prevent different research ideas from contaminating each other
- make each experiment traceable from start to finish
- force a clean lifecycle for experiment branches and worktrees
- preserve conclusions after deleting experiment worktrees

## Problem

Current quant research flow tends to become messy in two ways:

1. Multiple hypotheses and experiments get mixed in the same working directory.
2. Experiment branches and worktrees do not have a consistent lifecycle, so they accumulate, drift, or become impossible to review later.

The result is a research tree that is hard to reason about, hard to clean up, and hard to turn into a stable baseline.

## Goals

- Make `git worktree` the default isolation mechanism for quant research experiments.
- Define one worktree as one experiment that answers one research question.
- Require a structured experiment record from the start of the experiment, not only at the end.
- Preserve detailed experiment history after deleting the worktree.
- Maintain a repository-level experiment ledger that makes all experiments scannable.
- Define explicit outcomes for each experiment: `promote`, `discard`, or `archive`.
- Define how successful experiments return to the main research line or baseline.
- Make the skill usable on its own, including key `git worktree` safety guidance.

## Non-Goals

- Teach quant research methodology itself.
- Define factor design, backtest framework, or model evaluation details beyond the experiment record structure.
- Preserve every experiment worktree indefinitely.
- Automate the process with scripts in v1.

## Skill Scope

The skill `quant-research-worktrees` should combine two layers:

1. Research lifecycle rules for quant experiments.
2. Worktree setup and safety rules needed to run that lifecycle safely.

This means the skill should be usable by itself without depending on a separate `using-git-worktrees` skill.

## Core Model

### Research Unit

The basic unit is a single experiment or iteration, not a broad project and not a long-lived topic branch.

Each experiment must have:

- its own branch
- its own worktree
- its own `research.md`
- exactly one parent baseline or parent branch
- exactly one final status

### Core Rule

One worktree can answer only one experiment question.

If the experiment question changes, the current experiment must be concluded and a new worktree must be created.

## Repository Layout

When this skill is first used in a repository, it should initialize a hidden `.research/` directory in the repository root.

```text
<repo>/
  .research/
    .gitignore
    research_log.md
    archive/
      2026-03-27-exp-20260327-order-imbalance-open.md
    worktrees/
      exp-20260327-order-imbalance-open/
```

### Directory Roles

- `.research/worktrees/`
  - stores active experiment worktrees
- `.research/archive/`
  - stores final archived experiment records after worktrees are removed
- `.research/research_log.md`
  - stores the repository-wide experiment ledger
- `.research/.gitignore`
  - ignores `worktrees/` only

### Ignore Rule

The skill should ensure `.research/worktrees/` is ignored by git before creating worktrees under it.

Recommended `.research/.gitignore`:

```gitignore
worktrees/
```

This keeps active worktree directories out of git while allowing `.research/archive/` and `.research/research_log.md` to be tracked.

## Naming Rules

Use a single experiment identifier across branch, worktree, and archive file.

- branch name: `exp-YYYYMMDD-<slug>`
- worktree path: `.research/worktrees/<branch>`
- archive file: `.research/archive/YYYY-MM-DD-<branch>.md`

Example:

- branch: `exp-20260327-order-imbalance-open`
- worktree: `.research/worktrees/exp-20260327-order-imbalance-open`
- archive file: `.research/archive/2026-03-27-exp-20260327-order-imbalance-open.md`

This makes the experiment easy to identify and trace even after the worktree is deleted.

## Experiment Lifecycle

Each experiment should follow this lifecycle:

1. Define the experiment.
2. Create the experiment worktree.
3. Execute the experiment.
4. Reach a final decision.
5. Persist the record to archive and ledger.
6. If promoted, merge the validated change back to the target baseline.
7. Delete the experiment worktree.

### Step 1: Define the Experiment

Before implementation or backtesting begins, the skill should require the experiment metadata to be defined up front. The worktree-local `research.md` should then be initialized immediately after the worktree is created.

Required before execution begins:

- `hypothesis`
- `parent`
- `branch`
- `change`
- `expectation`
- `evaluation`

### Step 2: Create the Experiment Worktree

The skill should include key worktree setup instructions:

- verify the current directory is inside a git repository
- initialize `.research/` if missing
- verify `.research/worktrees/` is ignored
- create a branch using the experiment naming rule
- create the worktree under `.research/worktrees/<branch>`
- initialize `research.md` inside the new worktree using the predefined experiment metadata

### Step 3: Execute the Experiment

The agent may code, run backtests, generate charts, and inspect results, but material findings should be reflected back into `research.md` as the experiment evolves.

### Step 4: Reach a Final Decision

Each experiment must end in exactly one status:

- `promote`
- `discard`
- `archive`

There should be no default indefinite holding state.

### Step 5: Persist the Record

Before the worktree can be deleted:

- finalize `research.md`
- archive it into `.research/archive/YYYY-MM-DD-<branch>.md`
- update `.research/research_log.md`

### Step 6: Merge Validated Results When Promoted

If the experiment status is `promote`, the validated change must be integrated back into the target baseline or parent line.

### Step 7: Delete the Experiment Worktree

After the record is archived, the ledger is updated, and any required promotion work is complete, delete the experiment worktree.

## Status Model

Use `status` in the ledger rather than `decision`, because experiments should be visible while they are still active.

Allowed values:

- `active`
- `promote`
- `discard`
- `archive`

Rules:

- add the experiment to the ledger with `status=active` when it starts
- change the status to one final value when the experiment concludes
- only fill `promoted_to` when `status=promote`

## `research.md` Template

The worktree-local `research.md` is the detailed source of truth for one experiment.

Suggested template:

```markdown
# hypothesis
add order imbalance factor to improve open-session stock selection

## parent
baseline/strong-stock-v1

## branch
exp-20260327-order-imbalance-open

## change
- add factor: order_imbalance_20
- keep label unchanged
- keep exit logic unchanged

## expectation
improve rankic and reduce false positives at open

## evaluation
- compare against baseline/strong-stock-v1
- focus on rankic, OOS pnl, turnover, drawdown
- require improvement in OOS, not only IS

## result
- in-sample: slightly better
- out-of-sample: worse
- turnover: higher

## status
discard

## reason
likely noise factor, unstable across months
```

Rules for `research.md`:

- initialize it at experiment start
- keep it inside the active worktree during execution
- archive it before deleting the worktree
- use it for detailed reasoning, not the ledger

## `research_log.md` Template

The ledger should stay compact and scannable.

Suggested schema:

```markdown
| branch | parent | hypothesis | status | promoted_to | note |
|---|---|---|---|---|---|
| exp-20260327-order-imbalance-open | baseline/strong-stock-v1 | add order imbalance factor | active |  | validating OOS stability |
| exp-20260328-add-open-filter | baseline/strong-stock-v1 | add open filter | promote | baseline/strong-stock-v2 | sharpe improved |
| exp-20260329-change-label-t2open | baseline/strong-stock-v1 | change label to T+2 open | discard |  | improvement unstable |
```

Rules for the ledger:

- one row per experiment
- add the row when the experiment starts
- update the row when the experiment concludes
- keep `note` to one short conclusion
- do not turn the ledger into a long narrative record

## Archive Behavior

Deleting the worktree must not delete the experiment record.

To preserve the record:

1. maintain a live `research.md` inside the experiment worktree
2. archive that record into `.research/archive/YYYY-MM-DD-<branch>.md` before cleanup
3. update `.research/research_log.md`
4. delete the worktree only after steps 1 to 3 are complete

This makes the worktree disposable while keeping the research record durable.

## Commit Message Template

The final experiment commit should be searchable from `git log`.

Suggested format:

```text
[RESEARCH][discard] add order imbalance factor

parent: baseline/strong-stock-v1
branch: exp-20260327-order-imbalance-open
hypothesis: microstructure imbalance improves open selection
result: oos worse, turnover higher
reason: likely noise factor, unstable across months
```

For promoted experiments, add:

```text
merged-to: baseline/strong-stock-v2
```

The commit message is a searchable summary, not a replacement for `research.md` or the ledger.

## Promotion Flow

Successful experiments should not remain as long-lived experiment worktrees.

For `promote`, the skill should require:

1. finalize `research.md`
2. archive the record
3. update the ledger with `status=promote`
4. merge the validated minimum necessary change back into the target baseline
5. record `promoted_to`
6. delete the experiment worktree

Promotion guidance:

- avoid merging the entire noisy experimentation history into the main research line
- prefer a clean minimal integration path such as squash or cherry-pick when appropriate
- treat the baseline as the clean current best version
- treat the experiment worktree as disposable once the result has been integrated

If the target baseline is ambiguous, the agent should stop and ask rather than guess.

## Reuse Rules

### Allowed to Continue in the Same Worktree

- fix bugs inside the current experiment
- rerun backtests for the same hypothesis
- add diagnostics or charts for the same evaluation standard
- make small corrections without changing the parent, hypothesis, or evaluation criteria

### Must Start a New Worktree

- the hypothesis changes
- the parent baseline changes
- the evaluation criteria change
- a new idea is being tried on top of the current experiment
- the current experiment already reached `promote`, `discard`, or `archive`
- a follow-up iteration begins after a successful promotion

Hard rule:

One worktree can answer only one experiment question.

## Safety Checks

The skill should stop and correct the setup in these situations:

- current directory is not in a git repository
- `.research/` is missing and has not been initialized
- `.research/worktrees/` is not ignored by git
- required fields in `research.md` are missing before execution starts
- `research.md` has not been archived before deletion
- `.research/research_log.md` has not been updated before deletion
- status is `promote` but the validated change has not been merged back

## v1 Recommendation

Version 1 should be documentation-first, not automation-first.

That means:

- create the skill with procedural rules and templates
- do not add scripts unless repeated usage shows they are necessary
- optimize first for clean research behavior, then for automation

This reduces the risk of hard-coding an immature workflow too early.

## Implementation Implications

The future skill should contain:

- a concise `SKILL.md`
- clear trigger conditions in the frontmatter description
- inline templates for `.research/research_log.md`, `research.md`, and final commit messages
- worktree setup guidance, including ignore verification
- explicit lifecycle rules for `promote`, `discard`, and `archive`

Optional later additions, but not required for v1:

- a script to initialize `.research/`
- a script to scaffold a new experiment worktree and `research.md`
- a script to archive `research.md` and update the ledger

## Acceptance Criteria

The design is successful if the resulting skill leads an agent to do all of the following:

- start each experiment in a dedicated worktree
- initialize and maintain a structured `research.md`
- maintain `.research/research_log.md` as a compact experiment ledger
- archive the final experiment record before deleting the worktree
- promote successful experiments back to a clean baseline
- avoid reusing one worktree for multiple experiment questions
- keep the research tree small, legible, and recoverable
