# Source: `isolating-experiment-cells` meta-skill

This is the verbatim source text the user authored before the
brainstorming. It is the canonical material from which the three new
skills (`experiment-layout`, `cell-source-isolation`,
`lab-journal-discipline`) are extracted.

**Use this file as the source of truth when authoring skill bodies.** Reuse
wording verbatim where it applies — paraphrasing the rule statements
erodes precision.

---

```markdown
---
name: isolating-experiment-cells
description: Use when creating, modifying, or working inside an `experiments/` directory in any project that runs comparative experiments (ML/DL training, simulations, benchmarks, A/B variants, parameter sweeps, etc.), AND when designing a new experiment in such a project (consult prior notes first to avoid repeating known-failed approaches) — enforces that new experiments get new increasing-number dirs (never edit prior experiments), cell directories contain only root-canonical filenames (i.e. copies of files that exist at the project root) plus a runner script, shared helper files are forbidden unless the user explicitly allows them, and an append-only `experiments/NOTES.md` records each experiment's method + results + insights AFTER it finishes (never speculation, never pre-registration) — to override behavior for a single cell, copy the relevant root file into the cell and edit the copy.
---

# Isolating Experiment Cells

## Overview

Experiments must be **independently reproducible**. Each cell is a frozen
snapshot of source files at the time of run. Once a cell has been run and
its outputs / metrics committed, its source files are *evidence*, not editable.

**Core principle:** the cell directory is a snapshot. Subsequent experiments
live in **new directories with new numbers** — you never rename, delete, or
edit a prior experiment's files, even if the prior experiment is empty,
mis-named, or mid-revision.

**Violating the letter of the rules is violating the spirit of the rules.**

## When to Use

- Creating a new ablation / variant / formal experiment
- Adding more cells to an in-progress experiment
- Asked to "compare X vs Y" in a way that warrants a controlled experiment
- Anything that involves writing files under `experiments/`
- Asked "where should I put this experiment?"
- **Designing a new experiment** — before drafting the design, read
  `experiments/NOTES.md` to learn what has already been tried and what failed
- **Finishing a run** — after a cell finishes and its metrics are committed,
  append an entry to `experiments/NOTES.md`

## Terminology

- **Root files**: the canonical source files at the project root (e.g.
  `train.py`, `simulate.py`, `benchmark.py`, `pipeline.py`, etc.) that
  define the production / default pipeline.
- **Experiment**: a thread of related comparisons exploring one question
  (e.g. `exp03_<topic>/`).
- **Cell**: a single concrete run within an experiment (`e03a/`, `e03b/`,
  …). One cell = one variant of one knob.
- **Runner script**: whatever script actually launches the cell — e.g. a
  SLURM `run.sbatch`, a `run.sh`, a `run.bat`, a `Makefile` target, or a
  `docker-compose.yml`. Use whatever is idiomatic for the project.

## The Rules

### 1. New experiment → new directory with the next unused number

Existing layout:
```
experiments/
├── exp00_<topic>/
├── exp01_<topic>/
└── exp02_<topic>/
```

A new experimental thread goes in `experiments/exp03_<topic>/`. If exp03 is
already taken (even by a half-empty stub or "reserved" placeholder), the new
work goes in `exp04_<topic>/`.

**Numbers are reservations.** Reserved ≠ unused. Reserved ≠ free for re-use.

### 2. Previous experiments are READ-ONLY

No `mv exp03 exp04`. No `rm -rf exp03`. No editing files under any prior
`expNN_*`. Even reading-then-writing-back counts as a modification.

If a prior experiment dir is empty, wrong-name, or looks like a stub —
**don't touch it.** Confirm with the user. Touching it risks losing
reproducibility evidence the user is relying on.

### 3. Variants live as `eNNa, eNNb, eNNc, …` inside the experiment

```
experiments/exp04_<topic>/
├── e04a/         ← control / anchor
├── e04b/         ← variant b
├── e04c/         ← variant c
├── e04d/         ← variant d
└── e04e/         ← variant e
```

Each cell tests **one variant of one knob**. The letter prefix `eNN` matches
the experiment number. Five-cell coverage is a reasonable default for
"diverse coverage of one variable"; use fewer cells if compute-constrained
or more if the variable warrants it.

### 4. Cell directories contain ONLY root-canonical filenames

The ONLY source files allowed in `experiments/expNN_*/eNNx/`:

| File | Purpose |
|---|---|
| Copies of root files (e.g. `train.py`, `simulate.py`, `pipeline.py`, …) | Copied verbatim from the project root, then optionally modified for this variant. **Only copy a root file if this cell needs to modify it.** |
| Runner script (e.g. `run.sbatch`, `run.sh`, `Makefile`) | Cell-specific job script that launches this cell. |

NOT allowed under any circumstance:
- `_lib/`, `lib/`, `helpers/`, `utils/`, `common/` — no shared-helper directories
- `utils.py`, `helpers.py`, `model.py`, `data.py`, `*_helpers.py`, `extra_*.py` — no new top-level source files
- Any source filename that does not exist at the project root

Auto-generated artifacts that go in cell dirs are fine (and should be
gitignored). Typical examples include:
- `logs/`, `checkpoints/`, `outputs/`, `results/`, `_runtime/`, `.cache/`

Use whatever names are idiomatic for the project — the rule is just that
**source code** must mirror root filenames; **artifacts** are unrestricted.

### 5. Function reuse — import or copy

Two and only two ways to use a root function in a cell:

| Need | Action |
|---|---|
| Use a root function unmodified | Import it from the root module (e.g. `from pipeline import preprocess`, `from simulate import run_step`). Root files are imported as-is. |
| Modify a root function for this variant | Copy the entire root file into the cell, edit the copy. The cell's local copy shadows the root for that cell. |

You **never** edit the root file from inside an experiment. Root is the
production pipeline; experiments cannot mutate it. New helpers needed by an
experiment go INSIDE the copied root file in the cell.

If multiple cells need the same new helper, each cell carries its own copy
of the modified root file. **The duplication is the point** — it guarantees
that re-running cell e04b a year from now does not depend on a `_lib/`
function that some other cell quietly changed.

### 6. Each cell has its own runner script

The runner script (whatever form it takes — sbatch, shell script, Makefile,
batch file, `docker run` invocation):

- Runs from the cell's directory (e.g. `cd …/experiments/expNN_*/eNNx` or
  the equivalent `--chdir` flag)
- Invokes the cell's *local* copies of source files where present, and root
  files otherwise
- Writes outputs / logs into the cell's own artifact directories

### 7. Caches: cell-local or shared at experiment level

Allowed cache locations:

| Path | Scope |
|---|---|
| `eNNx/<artifact_dir>/` (logs, checkpoints, outputs, runtime, etc.) | One cell |
| `expNN_*/_shared_<name>_cache/` | All cells of this experiment that share the same input (dataset, simulation seed, fixture, etc.) |

Caches are auto-generated, not source. Add binary artifacts to `.gitignore`.
Source code never goes under `_shared_*`.

### 8. `experiments/NOTES.md` — append-only journal of completed runs

A single `experiments/NOTES.md` lives at the top of the `experiments/` tree
and serves as the project's running notebook of what has been tried.

**Two operations only:** read it before designing, append to it after running.

#### When to read it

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

#### When to append

Append a new entry **only after** a cell or experiment has actually run and
its metrics are committed. Do not pre-register expected results, do not
write the entry while the run is in flight, do not guess numbers, do not
write up an experiment that exists only as a plan.

If a cell crashed before producing metrics, that is also a recordable
result — write the entry with what actually happened (e.g. "OOM at step
3000, did not complete") rather than projected numbers.

#### What an entry contains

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

The entry is recorded **as observed**, not as interpreted later. If a
finding is uncertain (e.g. small effect within noise), say so in the entry.
Future-you treats NOTES.md as primary evidence — do not let it drift from
what the runs actually produced.

#### Format

Markdown, append-only, newest entries at the bottom (or grouped by
experiment number — pick one convention per project and keep it). Tables
are encouraged for results — they're easy to skim and easy to diff. A
single running summary table at the top of the file ("Pipeline Evolution"
or similar) that captures the headline metric of each experiment is very
useful for spotting trends across experiments.

#### What NOT to do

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

## Quick Reference

```
experiments/
├── NOTES.md                        ← append-only journal of completed runs
├── exp00_<topic>/                  ← read-only after run
│   ├── e00a/
│   │   ├── <root_file>.<ext>       ← copied from root, frozen (only if modified)
│   │   ├── <runner_script>         ← cell-specific
│   │   ├── logs/                   ← auto-generated
│   │   └── outputs/                ← auto-generated
│   ├── e00b/                       ← variant b
│   ├── e00c/                       ← variant c
│   └── README.md                   ← experiment-level writeup
├── exp01_<topic>/                  ← read-only after run
├── exp02_<topic>/                  ← read-only after run
└── exp04_<topic>/                  ← new experiment (exp03 reserved → use 04)
    ├── e04a/                       ← control
    ├── e04b/
    ├── _shared_<name>_cache/       ← shared across e04* (auto-generated)
    └── README.md
```

## Common Mistakes & Rationalizations

| Excuse / mistake | Reality |
|---|---|
| "I'll just rename exp03 → exp04" | Rename touches a prior dir. Create exp04 fresh. |
| "exp03 is empty so I'll repurpose the slot" | Empty ≠ unreserved. Use the next free number. |
| "I'll add a `_lib/` for shared helpers across cells" | Forbidden. Helpers live inside the copied root file in each cell. The duplication ensures isolation. |
| "I'll edit the root pipeline file to add the new function this experiment needs" | Forbidden. Root is read-only from experiments. Copy the file into the cell and edit the copy. |
| "I'll `mv` the experiment dir, the contents are mine anyway" | Even if the contents are yours, the act of `mv` damages reproducibility evidence. Stop, ask, propose a new dir. |
| "I'll just put a `utils.py` in the cell, it's still inside the cell dir" | Forbidden. Source filenames inside a cell must match a root canonical file. |
| "The new experiment is exp04 because exp03 is taken — but I already created exp03_*, so I'll just rename it" | NO. The wrong-named dir you created stays where it is until the user decides what to do with it. Create exp04 fresh. Don't rename. |
| "I'll delete my own wrong-named exp03 dir, since I created it this session" | Still touches a prior dir. The user has not authorized the delete. Ask. |
| "This isn't really ML, it's a simulation / benchmark / A-B test, so the rules don't apply" | They do. Any project where you run repeated parametric variants and compare results benefits from this isolation. |
| "I'll write the NOTES.md entry now while I set up the run, and fill in the numbers later" | Forbidden. NOTES.md is append-only-after-completion. A draft entry that gets numbers patched in later quietly turns into "what I expected" rather than "what I observed." Wait until the run finishes. |
| "v6 will probably hit ~0.05 better, let me note that" | Speculation never goes in NOTES.md. Hypotheses go in the experiment's own README before running; observed results go in NOTES.md after. |
| "I'll just fix the wrong number in the prior NOTES.md entry — it's a typo / I re-ran it / the judge changed" | Don't edit prior entries. Append a new entry noting the correction with the date. The journal preserves what was believed at the time, not the latest revision. |
| "I'll skip reading NOTES.md, I already know what I want to try" | Read it anyway. The whole point of the journal is that prior failures aren't always intuitive. Five minutes of reading saves a wasted run. |

## Red Flags — STOP and Reset

If you find yourself about to do any of these, STOP, surface the situation to
the user, and propose a non-destructive alternative:

- `mv experiments/expNN_*` (rename of any prior experiment dir)
- `rm -rf experiments/expNN_*` (delete of any prior experiment dir)
- `cp -r experiments/expAA experiments/expBB` where expBB will overwrite
- Creating a source file in a cell whose name does not exist at the project root
- Creating a source-code subdirectory under a cell (artifact dirs like `logs/`, `outputs/`, `checkpoints/` are fine; `lib/`, `utils/`, `helpers/` are not)
- Editing any file under a prior `expNN_*` dir for any reason
- Adding a new function to a root source file "to support an experiment"
- Writing to `experiments/NOTES.md` before the experiment has actually run and produced metrics
- Editing or deleting any prior entry in `experiments/NOTES.md` (corrections go in a new appended entry)
- Designing a new experiment without first reading `experiments/NOTES.md`

## Decision Flow

```
User asks for experiment work
        │
        ▼
Tempted to rename, delete, or edit prior expNN/?
        │
        ├── yes ──▶ STOP. Never edit prior experiment.
        │
        └── no
              │
              ▼
       New experiment thread?
              │
              ├── yes ──▶ READ experiments/NOTES.md first
              │              │
              │              ▼
              │          Has this variant / question already been tried and recorded?
              │              │
              │              ├── yes ──▶ Surface the prior result to the user;
              │              │           propose next step from there
              │              │
              │              └── no  ──▶ Find next unused number N
              │                              │
              │                              ▼
              │                          Create experiments/expNN_<topic>/
              │
              └── no ──▶ Add variant to in-progress experiment?
                              │
                              └── yes ──▶ Use existing expNN_*/
              │
              ▼
   Create eNNx/ with: runner script
   (+ copies of root source files only if this cell modifies them)
              │
              ▼
   Need a function from root?
              │
              ├── no ──▶ Run cell
              │
              └── yes ──▶ Need to MODIFY that function for this variant?
                              │
                              ├── no  ──▶ Import from root ──▶ Run cell
                              │
                              └── yes ──▶ Copy root file into cell, edit copy
                                                │
                                                ▼
                                           Run cell
                                                │
                                                ▼
                                  Cell finished and metrics committed
                                                │
                                                ▼
                          APPEND entry to experiments/NOTES.md:
                          goal, method, results table, key findings,
                          failed variants with root-cause hypothesis
                                                │
                                                ▼
                                              DONE
```

## Why These Rules Exist

The rules look pedantic. They exist because every weakening creates a path to
non-reproducible results.

- **`_lib/` rule:** A helper used by 5 cells, edited mid-experiment to fix
  a bug for cell 5, silently changes the behavior of cells 1–4 if they're
  ever re-run. Result: the metric you committed for cell 1 no longer matches
  what re-running cell 1 produces.
- **Read-only-prior rule:** A "harmless" rename of a prior experiment moves
  the file paths reviewers / collaborators were relying on. Now the
  `experiments/NOTES.md` references and the git history disagree.
- **Copy-don't-share rule:** Multiple cells modifying the same shared file
  produces merge conflicts during parallel ablation, race conditions when
  cells run concurrently, and silent regressions.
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

The duplication and rigidity are the *point*. They convert "an experiment
broke and I don't know why" into "experiment N is fine, this new experiment
M+1 is the one with the issue."
```

---

## Decomposition map

| Source meta-skill section | Goes into new skill |
|---|---|
| Rule 1 (next unused number) | `experiment-layout` |
| Rule 2 (prior experiments read-only) | `experiment-layout` |
| Rule 3 (variant naming `eNNa…`) | `experiment-layout` |
| Rule 4 (root-canonical filenames in cells) | `cell-source-isolation` |
| Rule 5 (import-or-copy function reuse) | `cell-source-isolation` |
| Rule 6 (per-cell runner script) | `cell-source-isolation` |
| Rule 7 (cache scope) | `cell-source-isolation` |
| Rule 8 (NOTES.md discipline) | `lab-journal-discipline` |
| Common Mistakes table — split per concern | each row goes to whichever skill owns its concern |
| Red Flags list — split per concern | same |
| Why These Rules Exist — split per concern | same |
| Quick Reference tree | layout-only portions go to `experiment-layout`; cell-internal detail goes to `cell-source-isolation` |
| Decision Flow | upper portion (where to put work) goes to `experiment-layout`; cell-content portion goes to `cell-source-isolation`; journal portion goes to `lab-journal-discipline` |
