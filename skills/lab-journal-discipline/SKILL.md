---
name: lab-journal-discipline
description: Use when designing a new experiment (read `experiments/NOTES.md` first to avoid repeating known-failed approaches) OR when a cell has finished and its metrics are committed (append an entry) — enforces read-before-design, append-only-after-completion, no pre-registration of expected results, no editing prior entries, and root-cause hypotheses for every failed variant.
---

# Lab Journal Discipline

## Overview

`experiments/NOTES.md` is an append-only journal of completed runs — the project's running notebook of what has actually been tried. Two operations only: read it before designing a new experiment, and append to it after a run finishes and its metrics are committed. Future-you treats it as primary evidence about what the project has learned, so it must reflect what the runs actually produced — not plans, not guesses, not later reinterpretations.

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

- Designing a new experiment — read `experiments/NOTES.md` before drafting the design
- A cell has finished and its metrics are committed — append a new entry
- Correcting a wrong number in a prior entry — do it via a NEW appended entry, never by editing the prior one

## When to Read It

Before drafting any new experiment design — this skill's "designing a new
experiment" trigger — open `experiments/NOTES.md` and skim:
- the running summary table of pipeline / metric evolution (if present)
- prior experiments on adjacent topics
- explicitly-recorded failed variants and their root causes

The point is to avoid re-running an experiment whose result is already on
the page (especially failures). If you're about to propose variant X and
NOTES.md already has a section explaining why X regressed and what the
root cause was, surface that to the user and propose the next step from
there instead.

## When to Append

Append a new entry **only after** a cell or experiment has actually run and
its metrics are committed. Do not pre-register expected results, do not
write the entry while the run is in flight, do not guess numbers, do not
write up an experiment that exists only as a plan.

If a cell crashed before producing metrics, that is also a recordable
result — write the entry with what actually happened (e.g. "OOM at step
3000, did not complete") rather than projected numbers.

## Entry Schema

Each entry covers one experiment (one `expNN_*` dir) and includes:

| Section | Content |
|---|---|
| **Goal** | What question this experiment was trying to answer. |
| **Hypothesis** | What you expected to see and why (1–3 sentences). |
| **Method** | What was actually run — which cells, which knobs varied, which were fixed. Reference the cell dirs by name. |
| **Results table** | One row per cell, columns for the metrics you care about, with a marked baseline / control row for comparison. |
| **Key findings** | The 2–5 things that would change someone's design choices going forward. |
| **Failed variants** | Any cell that regressed vs control. **Include a root-cause hypothesis for each failure** ("why this failed"), not just the numbers. This is the highest-value content in the journal — it is what prevents re-running the same losing experiment. |
| **Conclusion / shipped?** | Whether anything from this experiment was integrated into the root pipeline, and which cell won. |
| **Files** | Pointers to the cell dirs and the result JSONs. |

A worked example of a notebook with multiple entries lives at [`examples/NOTES.md`](examples/NOTES.md).

## Format

Markdown, append-only, newest entries at the bottom (or grouped by
experiment number — pick one convention per project and keep it). Tables
are encouraged for results — they're easy to skim and easy to diff. A
single running summary table at the top of the file ("Pipeline Evolution"
or similar) that captures the headline metric of each experiment is very
useful for spotting trends across experiments.

## What NOT to do

- **Don't** edit a prior experiment's NOTES.md entry to "correct" results
  after the fact. If a number turns out to be wrong, append a new entry
  noting the correction with the date — don't rewrite history.
- **Don't** delete entries for failed experiments. Failures are the most
  valuable content for the next designer.
- **Don't** record speculation as result. A line like "v6 will probably
  improve correctness by ~0.05" before v6 has run is forbidden. Wait,
  run it, then write what happened.
- **Don't** treat NOTES.md as a replacement for the per-cell artifacts
  (logs, result JSONs, configs). NOTES.md summarizes; the cell dirs are
  the primary evidence.

## Common Mistakes & Rationalizations

| Excuse / mistake | Reality |
|---|---|
| "I'll write the NOTES.md entry now while I set up the run, and fill in the numbers later" | Forbidden. NOTES.md is append-only-after-completion. A draft entry that gets numbers patched in later quietly turns into "what I expected" rather than "what I observed." Wait until the run finishes. |
| "v6 will probably hit ~0.05 better, let me note that" | Speculation never goes in NOTES.md. Hypotheses go in the experiment's own README before running; observed results go in NOTES.md after. |
| "I'll just fix the wrong number in the prior NOTES.md entry — it's a typo / I re-ran it / the judge changed" | Don't edit prior entries. Append a new entry noting the correction with the date. The journal preserves what was believed at the time, not the latest revision. |
| "I'll skip reading NOTES.md, I already know what I want to try" | Read it anyway. The whole point of the journal is that prior failures aren't always intuitive. Five minutes of reading saves a wasted run. |

## Red Flags — STOP and Reset

If you find yourself about to do any of these, STOP, surface the situation to
the user, and propose a non-destructive alternative:

- Writing to `experiments/NOTES.md` before the experiment has actually run and produced metrics
- Editing or deleting any prior entry in `experiments/NOTES.md` (corrections go in a new appended entry)
- Designing a new experiment without first reading `experiments/NOTES.md`

## Why These Rules Exist

The rules look pedantic. They exist because every weakening creates a path to
non-reproducible results.

- **NOTES.md append-only-after-completion rule:** A draft entry written
  before the run finishes silently turns into "what I expected to see"
  rather than "what I observed" — and once the entry is on the page, the
  next designer treats it as evidence. Pre-registering numbers, or editing
  prior entries to "fix" them, corrupts the journal's role as the project's
  source of truth about what has been tried.
- **NOTES.md read-before-design rule:** The most expensive failure mode in
  experimental work is re-running a variant that was already tried and
  documented as losing. The journal exists specifically to make that mistake
  catchable in the planning step instead of the result step.

## See also

- `experiment-layout` — where new experiments go
- `cell-source-isolation` — what files the entry's "Files" section should point at
