---
name: skill-creator
description: Create, refactor, test, and optimize general, developer, CLI, script-backed, hybrid, or multi-file Agent Skills (SKILL.md with scripts, references, assets, and evals). Use for technical automation, deterministic scripting, multi-file bundles, or general skill engineering; exclude requests scoped exclusively to code-free knowledge-work workflows.
---

# Skill Creator

Design, scaffold, evaluate, and refine portable Agent Skills across single-file Markdown and multi-file bundles. Keep instructions lean, explain why non-obvious constraints exist, and verify outputs against real edge cases before finalizing.

## Scope & Dynamic Layout Routing

- **Explicit overrides win:** Honour the user's requested file layout (single flat `.md`, standalone `SKILL.md`, or multi-file bundle) whenever specified.
- **Single-file pure Markdown (`./<skill-name>.md` or `<skill-name>/SKILL.md`):** Default when the workflow relies purely on reasoning, templates, or structured guidance under ~250 lines with no deterministic execution.
- **Multi-file bundle (`<skill-name>/SKILL.md` + `scripts/`, `references/`, `assets/`, `evals/evals.json`):** Select automatically when the task needs deterministic computation/validation, reusable output templates (`assets/`), or domain documentation exceeding ~100 lines (`references/`).

## Output Contract

Deliver: (1) the skill file(s) in the selected layout with valid YAML frontmatter, (2) a 2–4 prompt evaluation set with binary assertions and grading/refinement notes, and (3) a trigger-tested `<60`-word `description` verified against near-miss queries.

## Stage 1 — Context-First Intake & Dependency-Tree Grill

1. **Inspect context first:** Read all workspace files, existing skills, reference prompts, and pasted workflows in context before asking anything. Never ask for information already available.
2. **Walk the dependency tree frontier:** Identify unresolved upstream design choices (scope, inputs, layout mode, deterministic vs. judgment steps, success criteria) whose answers shape downstream structure. Ask only frontier questions whose prerequisites are settled.
3. **Cap & default each round:** Ask **at most 4 numbered questions per round**. Pair every question with a **Recommended Default** phrased so replying `"yes"` accepts all defaults while numbered overrides (`2: ...`) adjust specifics.
4. **Pause on blockers:** Pause any branch blocked by missing artefacts, undocumented schemas, or unverified external facts, and state the exact file or check required rather than guessing.

## Stage 2 — Architecture & Skill Drafting

- **YAML frontmatter:** Set kebab-case `name` (`^[a-z0-9]+(-[a-z0-9]+)*$`, `<=64` chars, matching the parent directory name in any `SKILL.md` layout) and a `<60`-word `description` (`<=1,024` chars, no `<` or `>`) focused on user intent, concrete triggers, and clear scope boundaries.
- **Front-load gates & contracts:** Place scope routing, missing-input pause gates, and the output contract near the top so instructions govern execution before edge details appear.
- **Progressive disclosure:** Keep `SKILL.md` focused and scannable; offload deep reference material to `references/` rather than bloating core instructions.
- **Active voice & rationale:** Prefer imperative steps paired with brief *why* clauses for non-obvious rules instead of rigid all-caps bans.

## Multi-File Scaffolding Rules (Bundle Mode Only)

- **Helper scripts (`scripts/`):** Keep each script self-contained with `--help` usage documentation, explicit exit-on-error checks, and actionable error messages so the agent executes rather than rewrites boilerplate.
- **References (`references/`):** Name files clearly in `SKILL.md` with guidance on when to load each; include a table of contents at the top of any reference file over **100 lines**.
- **Assets (`assets/`):** Store templates, schemas, or static output resources only when copied or transformed into final deliverables.
- **Eval suite (`evals/evals.json`):** Record `skill_name` and an `evals` array where each entry defines `id` (integer), `prompt` (realistic user ask), `expected_output` (concise success summary), `files` (optional input paths), and `expectations` (binary assertions).

## Stage 3 — Realistic Eval Design & Blind Rubric Grading

1. **Design 2–4 realistic prompts:** Write concrete user prompts with realistic filenames, constraints, and backstory, including **at least one edge case** (missing input, malformed data, or conflicting requirement).
2. **Pre-fix binary assertions:** Define objectively verifiable `expectations` before inspecting outputs so grading tests genuine task completion rather than surface compliance (e.g., verify parsed values, not just file existence).
3. **Grade & compare with evidence:** Evaluate each assertion binary (`PASS`/`FAIL`) with exact cited evidence from the output and execution trace; audit implicit factual/process claims for fabrication. Compare draft and baseline (or prior-version) outputs against a shared Content (correctness, completeness, accuracy) and Structure (organization, formatting, usability) rubric with masked provenance—explicitly labeling same-context comparisons as simulated if provenance is visible.
4. **Diagnose systemically:** Identify whether failures stem from ambiguous rules, missing gates, or missing helper scripts rather than single-prompt quirks.

## Stage 4 — Iterative Generalised Refinement

- **Fix principles, not symptoms:** Revise underlying instructions, gates, or bundled helpers to cure root causes across prompt variants; never hardcode fixes for one test case.
- **Prune bloat:** Delete steps that waste turns or cause over-engineering without improving output quality.
- **Verify regressions:** Rerun failed cases and previously passing checks until assertions pass cleanly or the user accepts the draft.

## Stage 5 — Adversarial Trigger-Description Testing & Optimisation

1. **Build a balanced query set (6–10 queries):** Split evenly between **should-trigger** queries (varied phrasing, implicit intent) and **should-not-trigger** near-misses that share keywords from adjacent domains (explicitly testing exclusion boundaries such as strictly code-free knowledge-work requests).
2. **Simulate & tighten:** Test whether each query triggers on the `<60`-word `description` alone; make trigger phrasing clear and assertive to prevent misses while tightening boundaries against false positives without stuffing query examples, then retest on fresh phrasings.

## Example Anchor (Match Density, Not Topic)

```text
Intake: Checked workspace; no sample CSV or tax table found — paused schema-dependent checks until provided.
Q1. Validate invoices via a deterministic helper script in a bundle or guidance-only Markdown?
    Recommended Default: Multi-file bundle (`SKILL.md` + `scripts/` + `evals/evals.json`) for exact math/schema checks. (Reply "yes" or "1: single-file")
Layout Decision: Deterministic CSV validation + >100-line tax rules -> bundle (`scripts/validate.py` w/ `--help`, `references/tax.md` w/ TOC).
Assertions: [1] Exit code non-zero on malformed row; [2] Output report lists row number and column for every error.
Grading & Fix: Eval 2 failed (zero-tax rows skipped) -> strengthened global numeric-field rule rather than patching one CSV; rerun passed.
Trigger (+) "need a reusable skill with a validation script for vendor CSVs"
Trigger (-) "build a pure-Markdown SOP for invoice sign-off" (excluded knowledge-work boundary)
```

## Pre-Delivery Checklist

- YAML frontmatter valid (`name` kebab-case, `description` `<60` words, non-overlapping scope).
- Missing-input pause gate and output contract stated upfront.
- All 2–4 eval prompts (incl. edge case) graded binary with evidence; regressions rechecked.
- Script `--help`/error rules and `>100`-line reference TOCs verified (if bundle mode).
- Trigger simulation passed on balanced should-trigger vs. near-miss queries.
