# lab-notebook-skills Plugin Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Repurpose the `lab-notebook-skills` repo (currently a copy of the `nchc-cluster-skills` template) into a plugin that ships three decomposed researcher-discipline skills, and register it in the existing `nchc-marketplace`.

**Architecture:** A Claude Code plugin in the standard layout. Three skills under `skills/`, each a single `SKILL.md` with frontmatter (`name`, `description`) plus a body of rules / red flags / rationalizations / why-these-rules-exist. One skill ships a worked example file under `examples/`. Plugin metadata, README, and CD workflow are rewritten from the template.

**Tech Stack:** Markdown (skill bodies, README, example notebook), JSON (`plugin.json`, `package.json`), YAML (GitHub Actions workflow), `jq` (workflow filter).

**Source-of-truth references:**
- Spec: `docs/superpowers/specs/2026-04-29-lab-notebook-skills-plugin-design.md`
- **Source meta-skill (verbatim):** `docs/superpowers/specs/2026-04-29-source-meta-skill.md`. This file holds the `isolating-experiment-cells` body verbatim plus a decomposition map showing which section of the source goes into which new skill. **Read it before authoring Tasks 5, 6, 7** — the new skill bodies should reuse its wording verbatim where applicable rather than paraphrasing.

---

## File Structure

```
lab-notebook-skills/
├── .claude-plugin/plugin.json                          # rewrite
├── package.json                                        # rewrite
├── README.md                                           # rewrite
├── .github/workflows/sync-marketplace.yml              # fix jq + URLs
└── skills/
    ├── experiment-layout/
    │   └── SKILL.md                                    # new
    ├── cell-source-isolation/
    │   └── SKILL.md                                    # new
    └── lab-journal-discipline/
        ├── SKILL.md                                    # new
        └── examples/
            └── NOTES.md                                # new (worked example)
```

External (separate change in another repo, Task 9):

```
nchc-marketplace/.claude-plugin/marketplace.json        # add entry
```

---

## Task 1: Rewrite `plugin.json`

**Files:**
- Modify: `.claude-plugin/plugin.json`

- [ ] **Step 1: Rewrite the file**

Replace the entire contents with:

```json
{
  "name": "lab-notebook-skills",
  "description": "Claude Code skills that turn a code agent into a responsible researcher: experiment isolation, lab-notebook journaling, and (future) hypothesis registration, literature review, and data provenance.",
  "version": "0.1.0",
  "author": {
    "name": "whats2000"
  },
  "homepage": "https://github.com/whats2000/lab-notebook-skills",
  "repository": "https://github.com/whats2000/lab-notebook-skills",
  "license": "MIT",
  "keywords": [
    "research",
    "experiments",
    "lab-notebook",
    "reproducibility",
    "skills"
  ]
}
```

- [ ] **Step 2: Verify the JSON is valid**

Run: `jq . .claude-plugin/plugin.json`
Expected: pretty-printed JSON identical in shape to what was written. No parse error.

- [ ] **Step 3: Commit**

```bash
git add .claude-plugin/plugin.json
git commit -m "chore: rename plugin to lab-notebook-skills, reset to v0.1.0"
```

---

## Task 2: Rewrite `package.json`

**Files:**
- Modify: `package.json`

- [ ] **Step 1: Rewrite the file**

Replace the entire contents with:

```json
{
  "name": "lab-notebook-skills",
  "version": "0.1.0",
  "description": "Claude Code skills that turn a code agent into a responsible researcher: experiment isolation, lab-notebook journaling, and (future) hypothesis registration, literature review, and data provenance.",
  "type": "module"
}
```

- [ ] **Step 2: Verify**

Run: `jq . package.json`
Expected: valid JSON, name matches `plugin.json`.

- [ ] **Step 3: Commit**

```bash
git add package.json
git commit -m "chore: align package.json with new plugin identity"
```

---

## Task 3: Fix `sync-marketplace.yml` (CD workflow)

**Files:**
- Modify: `.github/workflows/sync-marketplace.yml`

The workflow currently mutates `.plugins[0]` in `marketplace.json`, which is `nchc-cluster-skills`. With our new entry being added to the same marketplace (Task 9), this repo's workflow must update **its own** entry by name.

- [ ] **Step 1: Replace the `jq` filter in the "Update marketplace.json" step**

Find this block:

```yaml
      - name: Update marketplace.json
        run: |
          cd marketplace
          jq --arg ver "${{ steps.meta.outputs.version }}" \
             --arg desc "${{ steps.meta.outputs.description }}" \
             '.plugins[0].version = $ver | .plugins[0].description = $desc' \
             .claude-plugin/marketplace.json > tmp.json && mv tmp.json .claude-plugin/marketplace.json
```

Replace with:

```yaml
      - name: Update marketplace.json
        run: |
          cd marketplace
          jq --arg ver "${{ steps.meta.outputs.version }}" \
             --arg desc "${{ steps.meta.outputs.description }}" \
             '(.plugins[] | select(.name == "lab-notebook-skills")).version = $ver
              | (.plugins[] | select(.name == "lab-notebook-skills")).description = $desc' \
             .claude-plugin/marketplace.json > tmp.json && mv tmp.json .claude-plugin/marketplace.json
```

- [ ] **Step 2: Replace every `nchc-cluster-skills` URL/string in the workflow**

In the "Create PR" step, the body strings reference `nchc-cluster-skills`. Replace all three branches:

```yaml
          if [ -n "$TAG" ]; then
            BODY="Automated sync from [lab-notebook-skills ${TAG}](https://github.com/whats2000/lab-notebook-skills/releases/tag/${TAG})."
          elif [ "${{ github.event_name }}" = "push" ]; then
            BODY="Automated sync from lab-notebook-skills v${VERSION} (plugin.json push on main, [${SHA:0:7}](https://github.com/whats2000/lab-notebook-skills/commit/${SHA}))."
          else
            BODY="Automated sync from lab-notebook-skills v${VERSION} (manual trigger)."
          fi
```

Leave the `repository: whats2000/nchc-marketplace` reference unchanged — that is the marketplace repo and is correct.

- [ ] **Step 3: Dry-run the new `jq` filter locally**

Verifies the filter produces the right output BEFORE committing, using a synthetic marketplace.json that contains both plugins:

```bash
cat > /tmp/test-marketplace.json <<'EOF'
{
  "plugins": [
    {"name": "nchc-cluster-skills", "version": "1.4.0", "description": "old"},
    {"name": "lab-notebook-skills", "version": "0.0.0", "description": "old"}
  ]
}
EOF

jq --arg ver "0.1.0" --arg desc "new-desc" \
   '(.plugins[] | select(.name == "lab-notebook-skills")).version = $ver
    | (.plugins[] | select(.name == "lab-notebook-skills")).description = $desc' \
   /tmp/test-marketplace.json
```

Expected: `nchc-cluster-skills` row unchanged at version `1.4.0` / description `"old"`. `lab-notebook-skills` row updated to version `0.1.0` / description `"new-desc"`.

If on Windows where `/tmp` is unavailable, use a path under the user's temp dir or skip this step and rely on a `workflow_dispatch` test post-merge.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/sync-marketplace.yml
git commit -m "ci: target lab-notebook-skills entry by name in marketplace sync"
```

---

## Task 4: Rewrite `README.md`

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Rewrite the file**

Replace the entire contents with:

````markdown
# Lab Notebook Skills

Claude Code skills plugin that turns a code agent into a responsible
researcher. Today the plugin enforces experiment isolation and
lab-notebook journaling discipline; it is designed to grow into a broader
researcher-hygiene toolkit (hypothesis registration, literature review,
data provenance, statistical rigor, reproducibility checklist).

## Skills

| Skill | Triggers on |
|-------|-------------|
| `experiment-layout` | Creating a new experiment dir, adding a variant cell, or tempted to rename / delete / edit a prior `experiments/expNN_*` directory |
| `cell-source-isolation` | Writing or editing source files inside an `experiments/expNN_*/eNNx/` cell directory, or about to add a `_lib/` / `utils/` / `helpers/` directory under `experiments/` |
| `lab-journal-discipline` | Designing a new experiment (read `experiments/NOTES.md` first) or a cell run just finished and its metrics are committed (append entry) |

### Planned

Names are illustrative and may change.

| Skill | Purpose |
|-------|---------|
| `literature-review-before-design` | Before drafting an experiment, surface prior work that already answers (or constrains) the question. |
| `hypothesis-pre-registration` | Record the hypothesis and the metric that decides it *before* the run, separately from results. |
| `data-provenance` | Track dataset version, preprocessing, and split definitions as first-class artifacts of each cell. |
| `statistical-rigor` | Multiple-comparison discipline, effect-size reporting, noise-vs-signal sanity checks. |
| `reproducibility-checklist` | Pre-publish / pre-merge checklist that the code another reader runs produces the recorded numbers. |

## Installation

### Via marketplace

Open Claude Code by running `claude` in your terminal, then:

```bash
/plugin marketplace add whats2000/nchc-marketplace
/plugin install lab-notebook-skills@nchc-marketplace
```

### Updating

```bash
/plugin marketplace update nchc-marketplace
/plugin update lab-notebook-skills@nchc-marketplace
```

### Local development

```bash
claude --plugin-dir /path/to/lab-notebook-skills
```

### Reload after changes

```bash
/reload-plugins
```

## Why these skills

Reproducibility usually fails for prosaic reasons: a shared helper file
got edited mid-experiment and silently changed the behavior of three
prior cells; the lab-notebook entry was drafted before the run and
quietly turned into "what I expected" instead of "what I observed"; a
prior failed variant gets re-run because nobody read the notes. The
skills here are written to make those specific failures hard.

## License

MIT
````

- [ ] **Step 2: Spot-check the install commands**

Read the two `/plugin install` and `/plugin update` lines back. Confirm both reference `lab-notebook-skills@nchc-marketplace`. Confirm no stray `nchc-cluster-skills` text remains anywhere in the file.

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: rewrite README for lab-notebook-skills"
```

---

## Task 5: Author `skills/experiment-layout/SKILL.md`

**Files:**
- Create: `skills/experiment-layout/SKILL.md`

This skill is a scoped extraction of rules 1–3 of the `isolating-experiment-cells` meta-skill (numbering, prior-experiments-read-only, variant naming).

- [ ] **Step 1: Create the directory**

```bash
mkdir -p skills/experiment-layout
```

- [ ] **Step 2: Write `SKILL.md`**

Frontmatter (verbatim):

```markdown
---
name: experiment-layout
description: Use when creating a new experiment directory, adding a variant cell, or tempted to rename / delete / edit a prior `experiments/expNN_*` directory — enforces next-unused-number rule, prior-experiments-are-read-only, variant naming `eNNa/b/c…`, and the principle that reservations are not free for re-use.
---
```

Body sections (in order):

1. **# Experiment Layout** — title.
2. **## Overview** — 2–3 sentences: experiments are independently reproducible snapshots; the layout rules exist to keep prior runs from being mutated. State that violating the letter of the rules is violating the spirit.
3. **## When to Use** — bullet list of triggers (covers the description field's situations plus "asked 'where should I put this experiment?'").
4. **## Terminology** — define *root files*, *experiment*, *cell*. Same definitions as the meta-skill but trim out anything specific to runner scripts (covered by `cell-source-isolation`).
5. **## The Rules** — three numbered rules, copied with light tightening:
   - Rule 1: New experiment → new directory with the next unused number. Include the "Numbers are reservations. Reserved ≠ unused. Reserved ≠ free for re-use." line verbatim.
   - Rule 2: Previous experiments are READ-ONLY. Include the empty-stub / wrong-name / "ask the user" guidance.
   - Rule 3: Variants live as `eNNa, eNNb, eNNc, …`. Include the "one variant of one knob" sentence and the five-cell-default note.
6. **## Quick Reference** — the layout tree, trimmed to layout concerns (no `_lib/`, no per-file detail inside cells — point at `cell-source-isolation` for those).
7. **## Common Mistakes & Rationalizations** — table. Include only entries about layout: the rename / repurpose / delete-empty / wrong-named-dir-i-just-created excuses.
8. **## Red Flags — STOP and Reset** — the bullet list, filtered to layout-only items (`mv`, `rm -rf`, `cp -r ... overwrite`, edit-prior-dir).
9. **## Decision Flow** — the "where does this work go?" portion of the meta-skill's flow chart, ending at "create `expNN_<topic>/` and `eNNx/`". Hand off to other skills for what goes inside.
10. **## Why These Rules Exist** — keep just the read-only-prior and rename-breaks-references explanations.
11. **## See also** — bullet list pointing at `cell-source-isolation` (what goes inside a cell) and `lab-journal-discipline` (what to record after a run).

The full source text for each section is in the meta-skill body (search the brainstorming conversation or the spec doc for `isolating-experiment-cells`). Reuse wording verbatim where it applies — do not paraphrase the rule statements; paraphrasing erodes precision.

- [ ] **Step 3: Verify the trigger does not overlap**

Read the description field aloud. Confirm:
- It does NOT mention writing source files (that's `cell-source-isolation`).
- It does NOT mention `NOTES.md` (that's `lab-journal-discipline`).
- It DOES mention creating dirs / variants / renaming prior experiments.

- [ ] **Step 4: Commit**

```bash
git add skills/experiment-layout/SKILL.md
git commit -m "feat: add experiment-layout skill"
```

---

## Task 6: Author `skills/cell-source-isolation/SKILL.md`

**Files:**
- Create: `skills/cell-source-isolation/SKILL.md`

Scoped extraction of rules 4, 5, 6, 7 of the meta-skill (cell directory contents, function reuse, runner script, cache scope).

- [ ] **Step 1: Create the directory**

```bash
mkdir -p skills/cell-source-isolation
```

- [ ] **Step 2: Write `SKILL.md`**

Frontmatter (verbatim):

```markdown
---
name: cell-source-isolation
description: Use when writing or editing source files inside an `experiments/expNN_*/eNNx/` cell directory, or about to add a `_lib/` / `utils/` / `helpers/` directory under `experiments/` — enforces root-canonical filename rule (cell source files must mirror project-root filenames), forbids shared helper directories, and gates function reuse to two options: import unmodified from root, or copy the entire root file into the cell and edit the copy.
---
```

Body sections (in order):

1. **# Cell Source Isolation** — title.
2. **## Overview** — 2–3 sentences: a cell is a frozen snapshot; source files inside it are evidence; duplication across cells is the point because it guarantees independent reproducibility.
3. **## When to Use** — triggers from the description plus "writing the runner script for a new cell" and "deciding where a cache should live".
4. **## Terminology** — root files, runner script, root-canonical filename. (Cell / experiment terms can be referenced briefly with a pointer to `experiment-layout`.)
5. **## The Rules** — copy rules 4–7 of the meta-skill verbatim:
   - Rule 1 (was 4): Cell directories contain ONLY root-canonical filenames. Keep the allowed/not-allowed table.
   - Rule 2 (was 5): Function reuse — import or copy. Keep the table and the "duplication is the point" sentence.
   - Rule 3 (was 6): Each cell has its own runner script.
   - Rule 4 (was 7): Caches — cell-local or shared at experiment level. Keep the path table.
6. **## Common Mistakes & Rationalizations** — only the entries about source files / helpers / runner / caches:
   - "I'll add a `_lib/` for shared helpers"
   - "I'll edit the root pipeline file"
   - "I'll just put a `utils.py` in the cell"
7. **## Red Flags — STOP and Reset** — only the entries about source files inside a cell:
   - source file in a cell whose name does not exist at root
   - source-code subdirectory under a cell
   - new function added to a root source file "to support an experiment"
8. **## Why These Rules Exist** — keep the `_lib/` rule explanation and the copy-don't-share rule explanation.
9. **## See also** — point at `experiment-layout` (where the cell dir comes from) and `lab-journal-discipline` (what to record about which files were touched).

- [ ] **Step 3: Verify the trigger does not overlap**

Confirm the description:
- Does NOT mention creating new experiment dirs (that's `experiment-layout`).
- Does NOT mention `NOTES.md`.
- DOES mention source files inside a cell, or shared-helper directories.

- [ ] **Step 4: Commit**

```bash
git add skills/cell-source-isolation/SKILL.md
git commit -m "feat: add cell-source-isolation skill"
```

---

## Task 7: Author `skills/lab-journal-discipline/SKILL.md`

**Files:**
- Create: `skills/lab-journal-discipline/SKILL.md`

Scoped extraction of rule 8 of the meta-skill (`NOTES.md` discipline).

- [ ] **Step 1: Create the directory**

```bash
mkdir -p skills/lab-journal-discipline/examples
```

(`examples/` is created here so Task 8 can write into it without an extra mkdir.)

- [ ] **Step 2: Write `SKILL.md`**

Frontmatter (verbatim):

```markdown
---
name: lab-journal-discipline
description: Use when designing a new experiment (read `experiments/NOTES.md` first to avoid repeating known-failed approaches) OR when a cell has finished and its metrics are committed (append an entry) — enforces read-before-design, append-only-after-completion, no pre-registration of expected results, no editing prior entries, and root-cause hypotheses for every failed variant.
---
```

Body sections (in order):

1. **# Lab Journal Discipline** — title.
2. **## Overview** — 2–3 sentences: `experiments/NOTES.md` is an append-only journal of completed runs. Two operations: read before designing, append after running. The journal is treated as primary evidence by future-you.
3. **## When to Use** — designing a new experiment; cell finished and metrics committed; correcting a wrong number in a prior entry.
4. **## When to Read It** — verbatim from rule 8's "When to read it" subsection.
5. **## When to Append** — verbatim from rule 8's "When to append" subsection. Include the "crashed before producing metrics" exception.
6. **## Entry Schema** — the table of sections (Goal, Hypothesis, Method, Results table, Key findings, Failed variants, Conclusion / shipped?, Files). Add a sentence: "An entry concretized in this schema lives at `examples/NOTES.md`."
7. **## Format** — markdown, append-only, running summary table at top.
8. **## What NOT to do** — the four bullets verbatim (no edits to prior entries, no deleting failed-experiment entries, no speculation, NOTES.md is summary not primary artifact).
9. **## Common Mistakes & Rationalizations** — only the journal-related rows from the meta-skill:
   - "I'll write the entry now and fill in numbers later"
   - "v6 will probably hit ~0.05 better, let me note that"
   - "I'll just fix the wrong number in a prior entry"
   - "I'll skip reading NOTES.md"
10. **## Red Flags — STOP and Reset** — only the journal-related items:
    - writing to NOTES.md before metrics are committed
    - editing or deleting any prior entry
    - designing a new experiment without first reading NOTES.md
11. **## Why These Rules Exist** — keep the append-only-after-completion explanation and the read-before-design explanation.
12. **## See also** — point at `experiment-layout` and `cell-source-isolation`.
13. **## Example** — single line: "A worked example notebook lives at [`examples/NOTES.md`](examples/NOTES.md)."

- [ ] **Step 3: Verify trigger does not overlap**

Confirm the description:
- Does NOT mention creating dirs.
- Does NOT mention writing source files inside a cell.
- DOES mention `NOTES.md` and the design / post-run triggers.

- [ ] **Step 4: Commit**

```bash
git add skills/lab-journal-discipline/SKILL.md
git commit -m "feat: add lab-journal-discipline skill"
```

---

## Task 8: Author `skills/lab-journal-discipline/examples/NOTES.md`

**Files:**
- Create: `skills/lab-journal-discipline/examples/NOTES.md`

A worked example showing the entry schema, a running summary table, a failed variant with root-cause hypothesis, and a correction-via-new-entry pattern.

- [ ] **Step 1: Write the file**

Use the following structure. The numbers and topic are illustrative — the goal is shape, not realism. The example pretends to be from a small ML training project so the metrics are concrete.

```markdown
# Experiments — Lab Notebook

This file is append-only. Entries are recorded after a cell or experiment
finishes and its metrics are committed. To correct an earlier entry,
append a new dated entry — never edit prior text.

## Pipeline Evolution (running summary)

| Date       | Experiment           | Headline metric  | Δ vs previous |
|------------|----------------------|------------------|---------------|
| 2026-02-04 | exp00_baseline       | val/acc 0.781    | (anchor)      |
| 2026-02-11 | exp01_lr_sweep       | val/acc 0.793    | +0.012        |
| 2026-02-19 | exp02_aug_strength   | val/acc 0.788    | -0.005        |
| 2026-03-02 | exp03_loss_reweight  | val/acc 0.802    | +0.014        |

---

## exp00_baseline — 2026-02-04

**Goal.** Establish a reproducible baseline before any tuning.

**Hypothesis.** A vanilla ResNet-18 with the default optimizer should reach
~0.78 val/acc on this dataset; we want a number to compare against.

**Method.** Single cell `e00a/`. No variants. Default config from `train.py`.

**Results.**

| Cell  | val/acc | val/loss | epochs to best |
|-------|---------|----------|----------------|
| e00a  | 0.781   | 0.612    | 22             |

**Key findings.**
- Baseline reproduces across 3 seeds within ±0.004.
- Run takes ~38 min on one A100 — small enough to iterate on.

**Failed variants.** None.

**Conclusion / shipped?** Anchor recorded. No code changes.

**Files.** `experiments/exp00_baseline/e00a/`.

---

## exp01_lr_sweep — 2026-02-11

**Goal.** Find a learning-rate that cleanly beats the baseline.

**Hypothesis.** The default 1e-3 is too high; warmup + 5e-4 should give
~0.79 val/acc.

**Method.** Five cells varying base LR; fixed seed, fixed epochs, fixed aug.

**Results.** (control = e01a, baseline LR.)

| Cell  | base LR | val/acc | val/loss | notes               |
|-------|---------|---------|----------|---------------------|
| e01a  | 1e-3    | 0.781   | 0.612    | control             |
| e01b  | 5e-4    | 0.793   | 0.594    | best                |
| e01c  | 2e-4    | 0.789   | 0.598    |                     |
| e01d  | 1e-4    | 0.776   | 0.621    | underfits           |
| e01e  | 2e-3    | 0.704   | 0.851    | diverges at epoch 6 |

**Key findings.**
- 5e-4 is a clear win; the curve is flat between 5e-4 and 2e-4.
- 2e-3 diverges — confirms the prior intuition that the default LR is on
  the edge.

**Failed variants.**
- **e01d (1e-4):** underfits visibly. **Why:** epoch budget too small for
  a halved LR; the model is still on the descending side of the loss
  curve at the cutoff. Re-running with longer schedule would be
  informative but is out of scope for this sweep.
- **e01e (2e-3):** diverges. **Why:** loss explodes from epoch 6 — gradient
  norms balloon. Default warmup is 500 steps; doubling LR without
  doubling warmup is the prime suspect. Not pursued — 5e-4 already wins.

**Conclusion / shipped?** Default LR in `train.py` updated to 5e-4
(separate PR). Cell e01b is the new anchor for downstream experiments.

**Files.** `experiments/exp01_lr_sweep/e01[a-e]/`.

---

## exp02_aug_strength — 2026-02-19

**Goal.** Test whether stronger augmentation closes the train/val gap.

**Hypothesis.** RandAugment magnitude 9 (vs current 5) should improve
val/acc by ~0.01 by reducing overfitting.

**Method.** Three cells varying RandAugment magnitude on top of e01b's LR.

**Results.**

| Cell  | RA mag | val/acc | val/loss | train/val gap |
|-------|--------|---------|----------|---------------|
| e02a  | 5      | 0.793   | 0.594    | 0.071         |
| e02b  | 7      | 0.790   | 0.601    | 0.052         |
| e02c  | 9      | 0.788   | 0.604    | 0.041         |

**Key findings.**
- Stronger aug **does** close the gap as predicted, but val/acc gets
  slightly *worse*, not better. The gap was a feature, not a bug, on
  this dataset.

**Failed variants.**
- **e02c (mag 9):** loses 0.005 val/acc vs control. **Why:** stronger aug
  destroys class-discriminative features in this dataset (small inter-class
  variation; the model needs the fine-grained pixel cues that RA at
  magnitude 9 erases). Hypothesis-disconfirming result; do not raise
  RA magnitude further.

**Conclusion / shipped?** Nothing shipped. Hypothesis disconfirmed.

**Files.** `experiments/exp02_aug_strength/e02[a-c]/`.

---

## exp03_loss_reweight — 2026-03-02

**Goal.** Address the class imbalance flagged in exp00 analysis.

**Hypothesis.** Inverse-frequency reweighting on the loss should improve
minority-class recall by ~0.05 with negligible overall val/acc cost.

**Method.** Four cells: control + three reweighting strengths.

**Results.**

| Cell  | reweight α | val/acc | minority recall | majority recall |
|-------|------------|---------|-----------------|-----------------|
| e03a  | 0          | 0.793   | 0.612           | 0.831           |
| e03b  | 0.5        | 0.798   | 0.671           | 0.825           |
| e03c  | 1.0        | 0.802   | 0.704           | 0.819           |
| e03d  | 2.0        | 0.781   | 0.741           | 0.771           |

**Key findings.**
- α=1.0 is the sweet spot: minority recall up 0.092, overall val/acc up
  0.009.
- α=2.0 over-corrects.

**Failed variants.**
- **e03d (α=2.0):** majority recall drops 0.060. **Why:** the loss is
  dominated by minority examples once α exceeds the empirical class-ratio
  imbalance (~1.7 in this dataset), so the model trades majority for
  minority. Predictable in hindsight; the dataset's imbalance ratio
  should be the upper bound on α.

**Conclusion / shipped?** α=1.0 reweighting integrated into `train.py`.
Cell e03c is the new anchor.

**Files.** `experiments/exp03_loss_reweight/e03[a-d]/`.

---

## exp02_aug_strength — correction — 2026-03-04

The val/acc number reported for **e02b** (mag 7) on 2026-02-19 was
0.790. On re-checking the result JSON during the exp03 writeup, the
correct number is **0.791** — a typo, not a re-run. The summary table
above has not been edited; this entry is the authoritative correction.
The qualitative conclusion (stronger aug does not help on this dataset)
is unchanged.

---
```

- [ ] **Step 2: Verify the example demonstrates each required element**

Read it back and confirm presence of:
- A running summary table at top.
- ≥3 completed experiment entries with the full schema.
- ≥1 entry with a "Failed variants" section that includes a root-cause hypothesis (e02 and e03 both qualify).
- A correction entry that appends rather than rewrites.

- [ ] **Step 3: Commit**

```bash
git add skills/lab-journal-discipline/examples/NOTES.md
git commit -m "docs: add worked-example NOTES.md for lab-journal-discipline"
```

---

## Task 9: Register plugin in `nchc-marketplace` (separate repo)

**Files:**
- Modify: `d:/GitHub/nchc-marketplace/.claude-plugin/marketplace.json`

This change lives in a different repo. Follow the same care: local edit + commit, but **do not push** without explicit confirmation from the user (per `CLAUDE.md`, push is a shared-state action).

- [ ] **Step 1: Add the new plugin entry**

In `nchc-marketplace/.claude-plugin/marketplace.json`, append a second object to the `plugins` array. After the change the file should read:

```json
{
  "name": "nchc-marketplace",
  "description": "Skills for working with TWCC / NCHC HPC clusters",
  "owner": {
    "name": "whats2000"
  },
  "metadata": {
    "version": "1.0.0"
  },
  "plugins": [
    {
      "name": "nchc-cluster-skills",
      "source": {
        "source": "url",
        "url": "https://github.com/whats2000/nchc-cluster-skills.git"
      },
      "description": "Claude Code skills for TWCC / NCHC HPC cluster usage: SLURM job submission, debugging, GPU allocation, pricing, and post-job review",
      "version": "1.3.0"
    },
    {
      "name": "lab-notebook-skills",
      "source": {
        "source": "url",
        "url": "https://github.com/whats2000/lab-notebook-skills.git"
      },
      "description": "Claude Code skills that turn a code agent into a responsible researcher: experiment isolation, lab-notebook journaling, and (future) hypothesis registration, literature review, and data provenance.",
      "version": "0.1.0"
    }
  ]
}
```

- [ ] **Step 2: Verify**

Run from the marketplace repo root:

```bash
cd d:/GitHub/nchc-marketplace
jq '.plugins | length' .claude-plugin/marketplace.json
```

Expected: `2`.

```bash
jq '.plugins[].name' .claude-plugin/marketplace.json
```

Expected (order matters):
```
"nchc-cluster-skills"
"lab-notebook-skills"
```

- [ ] **Step 3: Commit (in the marketplace repo)**

```bash
cd d:/GitHub/nchc-marketplace
git add .claude-plugin/marketplace.json
git commit -m "feat: register lab-notebook-skills plugin"
```

- [ ] **Step 4: STOP and surface to user**

Do not push. The push to `nchc-marketplace` is a shared-state action and
needs the user's explicit per-instance approval per `CLAUDE.md`. Report
the local commit hash and ask whether to push.

---

## Final Verification

After all 9 tasks complete:

- [ ] **Plugin metadata sanity**

```bash
cd d:/GitHub/lab-notebook-skills
jq -r '.name, .version, .description' .claude-plugin/plugin.json
```

Expected: `lab-notebook-skills`, `0.1.0`, the canonical description.

- [ ] **Skill files present**

```bash
ls skills/*/SKILL.md skills/lab-journal-discipline/examples/NOTES.md
```

Expected: four files listed, no errors.

- [ ] **No template residue**

```bash
grep -ril "nchc-cluster-skills" .claude-plugin package.json README.md skills .github/workflows
```

Expected: no matches. (If `nchc-marketplace` is matched in the workflow file, that's correct — the marketplace repo name is unchanged. Only `nchc-cluster-skills` should be absent.)

- [ ] **Marketplace entry**

```bash
cd d:/GitHub/nchc-marketplace
jq '.plugins[] | select(.name == "lab-notebook-skills")' .claude-plugin/marketplace.json
```

Expected: prints the new entry.

If all four checks pass, the plugin is ready for an initial release tag
(`v0.1.0`) — but do not tag/push without user approval.
