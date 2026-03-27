# Quant Research Worktrees

`quant-research-worktrees` is a Codex skill for running quant strategy experiments with `git worktree` as a disciplined research workflow.

It is designed for the common failure mode where multiple hypotheses get mixed together, experiment branches never close cleanly, and research conclusions disappear when temporary worktrees are deleted.

## What This Skill Enforces

- One worktree answers one experiment question.
- Every experiment gets a live `research.md`.
- Every repository gets a durable `.research/` registry.
- Every experiment ends as `promote`, `discard`, or `archive`.
- Archive and ledger records must land on a durable branch before cleanup.

## Repository Layout

This repo contains:

- `SKILL.md`: the skill itself
- `agents/openai.yaml`: UI metadata
- `docs/quant-research-worktrees-design.md`: the approved design spec behind the skill

## Core Research Layout

The skill standardizes this repository structure inside a research repo:

```text
.research/
  .gitignore
  research_log.md
  archive/
  worktrees/
```

Where:

- `.research/worktrees/` stores active experiment worktrees
- `.research/archive/` stores durable archived experiment records
- `.research/research_log.md` stores the experiment ledger

## Why This Exists

Normal `git worktree` guidance is not enough for quant research. Research needs:

- isolation for each experiment
- a durable experiment record
- a clean rule for promoting successful results
- a clean rule for discarding failed ideas without losing the conclusion

This skill adds that missing lifecycle.

## Installation

Copy this folder into your Codex skills directory, for example:

```text
C:\Users\<user>\.agents\skills\quant-research-worktrees
```

Then invoke it explicitly:

```text
$quant-research-worktrees
```

Example prompt:

```text
Use $quant-research-worktrees to organize this factor experiment as a new isolated worktree and set up the research record.
```

## Notes

- This first version is documentation-first, not automation-first.
- It intentionally favors a strict lifecycle over convenience.
- It preserves research conclusions even when experiment worktrees are deleted.
