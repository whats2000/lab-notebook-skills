# lab-notebook-skills — Plugin Design

**Date:** 2026-04-29
**Status:** Design (pre-implementation)
**Owner:** @whats2000

## Goal

Turn this repo (currently a copy of the `nchc-cluster-skills` template) into a
focused Claude Code plugin called **`lab-notebook-skills`** whose purpose is to
push a code agent toward the behaviors of a responsible researcher.

The plugin starts by decomposing one large meta-skill
(`isolating-experiment-cells`) into three tightly-scoped skills, and reserves
namespace for future researcher-hygiene skills (literature review, hypothesis
pre-registration, data provenance, statistical rigor, reproducibility
checklist).

## Non-goals

- Writing the future researcher-hygiene skills. They are placeholders in the
  README only.
- Backporting any workflow fix to the sibling repo `nchc-cluster-skills`.
- Migrating any HPC / SLURM content into this repo.

## Plugin identity

| File | Change |
|---|---|
| `.claude-plugin/plugin.json` | `name` → `lab-notebook-skills`; new `description`; `version` reset to `0.1.0`; update `homepage` and `repository` URLs to `whats2000/lab-notebook-skills`; revise `keywords` (`research`, `experiments`, `lab-notebook`, `reproducibility`, `skills`). |
| `package.json` | `name` → `lab-notebook-skills`; `version` → `0.1.0`; `description` matches `plugin.json`. |
| `README.md` | Full rewrite. Drops SLURM/cluster content. New skills table + roadmap section. |

**Plugin description (canonical):**

> Claude Code skills that turn a code agent into a responsible researcher:
> experiment isolation, lab-notebook journaling, and (future) hypothesis
> registration, literature review, and data provenance.

## Skill decomposition

The source meta-skill `isolating-experiment-cells` is split into three skills,
each with a distinct trigger so a user hitting one trigger does not need to
load all three.

### Skill 1 — `experiment-layout`

**Path:** `skills/experiment-layout/SKILL.md`

**Description (frontmatter):**

> Use when creating a new experiment directory, adding a variant cell, or
> tempted to rename / delete / edit a prior `experiments/expNN_*` directory —
> enforces next-unused-number rule, prior-experiments-are-read-only, and
> variant naming `eNNa/b/c…`.

**Body covers:**

- Numbering: new experiment goes in next unused `expNN_<topic>/`.
  Reservations ≠ unused.
- Prior experiments are read-only (no `mv`, no `rm -rf`, no edits).
- Variants live as `eNNa, eNNb, …` inside the experiment.
- Decision flow: "where does this work go?"
- Red flags + rationalizations specific to layout
  (rename-to-fix, repurpose-empty-stub, delete-my-own-mistake).
- Why these rules exist (rename-breaks-references, reservations-are-evidence).

**Cross-references:** points at `cell-source-isolation` for what goes inside
the cell once the directory exists.

### Skill 2 — `cell-source-isolation`

**Path:** `skills/cell-source-isolation/SKILL.md`

**Description (frontmatter):**

> Use when writing or editing source files inside an `experiments/expNN_*/eNNx/`
> cell directory, or about to add a `_lib/` / `utils/` / `helpers/` directory
> under `experiments/` — enforces root-canonical filename rule, forbids shared
> helper directories, and gates function reuse to import-or-copy.

**Body covers:**

- Cell directory contents: only root-canonical filenames + a runner script.
- Forbidden: `_lib/`, `utils.py`, `helpers.py`, etc.
- Function reuse: import unmodified, OR copy the entire root file into the
  cell and edit the copy. Never edit root from inside an experiment.
- Per-cell runner script: runs from the cell's own directory.
- Cache scope: `eNNx/<artifact_dir>/` for one cell, `expNN_*/_shared_<name>_cache/`
  for caches shared across cells.
- Red flags + rationalizations specific to isolation
  (i'll-just-add-utils.py, edit-root-for-this-experiment).
- Why these rules exist (`_lib/`-edit-silently-changes-prior-cells).

**Cross-references:** points at `experiment-layout` for which cell dir applies,
and at `lab-journal-discipline` for what to record after the run.

### Skill 3 — `lab-journal-discipline`

**Path:** `skills/lab-journal-discipline/SKILL.md`

**Description (frontmatter):**

> Use when designing a new experiment (read `experiments/NOTES.md` first to
> avoid repeating known-failed approaches) OR when a cell has finished and its
> metrics are committed (append an entry) — enforces read-before-design,
> append-only-after-completion, no pre-registration of expected results, no
> editing prior entries.

**Body covers:**

- `experiments/NOTES.md` is an append-only journal of completed runs.
- Two operations only: read before designing, append after running.
- Entry schema: Goal, Hypothesis, Method, Results table, Key findings,
  Failed variants (with root-cause hypothesis), Conclusion / shipped?, Files.
- Recorded as observed, not as interpreted later.
- Forbidden: pre-registering numbers, editing prior entries to "correct" them
  (corrections go in a new dated entry), deleting failed-experiment entries,
  recording speculation.
- Red flags + rationalizations specific to journaling.
- Why these rules exist (draft-entries-become-what-i-expected, prior-failures-are-the-most-valuable-content).

**Examples directory:** `skills/lab-journal-discipline/examples/NOTES.md` — a
fully-worked example lab notebook with:
- Running summary table at top ("Pipeline Evolution")
- 3–4 completed experiment entries showing the entry schema in practice
- At least one failed variant with a root-cause hypothesis
- A correction entry (new dated entry, prior entry untouched) demonstrating
  how to fix a wrong number without rewriting history

The skill body references this file as the canonical shape of a healthy
notebook.

**Cross-references:** points at `experiment-layout` for where new experiments
go, and at `cell-source-isolation` for what artifacts the entry should point
at.

## Namespace headroom

`README.md` includes two tables:

1. **Skills (current):** the three skills above, with their triggers.
2. **Planned skills:** roadmap of researcher-hygiene skills the plugin will
   grow into. No code yet. Names are illustrative and may change:
   - `literature-review-before-design`
   - `hypothesis-pre-registration`
   - `data-provenance`
   - `statistical-rigor`
   - `reproducibility-checklist`

This signals plugin identity (responsible researcher, not "experiment dir
linter") on day one.

## Marketplace registration

Plugin is registered in the existing `whats2000/nchc-marketplace` repo as a
**second entry** alongside `nchc-cluster-skills`.

### `nchc-marketplace/.claude-plugin/marketplace.json`

Add a new object to the `plugins` array:

```json
{
  "name": "lab-notebook-skills",
  "source": {
    "source": "url",
    "url": "https://github.com/whats2000/lab-notebook-skills.git"
  },
  "description": "<canonical description from plugin.json>",
  "version": "0.1.0"
}
```

The marketplace's own `description` field stays as-is (it covers more than
just HPC now, but rewording the marketplace identity is out of scope).

### Sync workflow fix

`.github/workflows/sync-marketplace.yml` currently mutates `.plugins[0]`,
which is `nchc-cluster-skills`. With two plugins in the marketplace, this
repo's workflow must update **its own** entry by name.

Change the `jq` filter from:

```
.plugins[0].version = $ver | .plugins[0].description = $desc
```

to:

```
(.plugins[] | select(.name == "lab-notebook-skills")).version = $ver
| (.plugins[] | select(.name == "lab-notebook-skills")).description = $desc
```

Also update the PR body strings in the workflow that hard-code
`nchc-cluster-skills` URLs to use `lab-notebook-skills`.

The sibling repo `nchc-cluster-skills` keeps its existing workflow
unchanged for this design — we are not coordinating a cross-repo migration.

## File-level change list

```
.claude-plugin/plugin.json          rewrite (name, description, version, urls, keywords)
package.json                        rewrite (name, version, description)
README.md                           rewrite (skills table, planned roadmap, install/dev)
.github/workflows/sync-marketplace.yml
                                    fix jq filter to target plugin by name; update URLs
skills/experiment-layout/SKILL.md   new
skills/cell-source-isolation/SKILL.md
                                    new
skills/lab-journal-discipline/SKILL.md
                                    new
skills/lab-journal-discipline/examples/NOTES.md
                                    new (worked example)
docs/superpowers/specs/2026-04-29-lab-notebook-skills-plugin-design.md
                                    this file
```

External (separate PR in another repo):

```
nchc-marketplace/.claude-plugin/marketplace.json
                                    add lab-notebook-skills entry
```

## Required edits to template files (must not be skipped)

The repo was scaffolded from `nchc-cluster-skills`. Three template files
still carry the old identity and **must** be rewritten as part of this
work — not as follow-ups:

- [ ] **`package.json`** — `name`, `version`, `description` match the new
      plugin identity. The current `"name": "nchc-cluster-skills"` will
      mislead any tooling that reads it.
- [ ] **`README.md`** — full rewrite. The current content describes SLURM
      partitions and GPU pricing and is unrelated to this plugin's purpose.
      New README must include: skills table for the three current skills,
      planned-skills roadmap, install commands updated to
      `lab-notebook-skills@nchc-marketplace`, dev / reload instructions.
- [ ] **`.github/workflows/sync-marketplace.yml`** (the CD workflow) — fix
      the `jq` filter to target the plugin by name (see "Sync workflow fix"
      above), and update every hard-coded `nchc-cluster-skills` URL / PR
      body string to `lab-notebook-skills`. Without this, releases of this
      plugin will overwrite `nchc-cluster-skills`'s entry in the
      marketplace.

These three are independent of the skill content and are easy to forget
because the repo "looks fine" with the old values in place. The
implementation plan must include them as discrete tasks.

## Open questions resolved during brainstorming

- **Plugin scope:** option B — broader research hygiene, but ship only the
  three experiment-discipline skills today, with roadmap visible in README.
- **Repo / plugin name:** `lab-notebook-skills` (evocative, generalizes to
  the future skills, repo already named this).
- **Decomposition granularity:** three skills, not finer. Splitting
  e.g. import-or-copy out of `cell-source-isolation`, or read-before /
  append-after out of `lab-journal-discipline`, would force a user hitting
  one trigger to load multiple skills for a coherent answer.
- **Marketplace strategy:** reuse `nchc-marketplace` rather than create a
  new marketplace. Sync workflow needs the by-name fix.

## Risks / things to watch

- **Workflow regression:** the `jq` change is the only piece that can break
  release automation. Verify by running the workflow with `workflow_dispatch`
  on a no-op version bump after merge.
- **Cross-references between skills:** if the three skills' descriptions
  do not cleanly partition triggers, the agent may load the wrong one. The
  description fields above are written to be mutually exclusive on the
  observable trigger (creating a dir vs writing source vs reading/writing
  NOTES.md).
- **Example NOTES.md going stale:** the example is illustrative, not a
  schema. If the entry schema in the skill body ever changes, update the
  example in the same PR.
