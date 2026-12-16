---
name: kw-skill-creator
description: Create, test, and refine strictly non-coding knowledge-work Agent Skills for SOPs, memos, strategy, operations, internal controls, research, and comms workflows as compact single-file pure Markdown. Use only for code-free knowledge work; do not use for coding, CLI tools, deterministic scripts, or multi-file technical bundles.
---

# Knowledge-Work Skill Creator

Create, evaluate, and refine strictly code-free Agent Skills for knowledge work (SOPs, process maps, internal controls, strategy, memos, decks, research, and comms workflows). Deliver compact, self-contained pure Markdown that runs reliably without code.

## Scope & Pure-Markdown Guardrail

- **Single-file pure Markdown default:** Target `./<skill-name>.md` or standalone `SKILL.md` **under 250 lines**, containing zero scripts, zero CLI commands, zero code scaffolding, and zero external file dependencies.
- **Coding/CLI reframe rule:** If a user asks for a software, CLI, script-backed, or multi-file technical skill, state that this skill covers **pure-Markdown knowledge-work skills only**, pause code scaffolding, and offer a non-coding workflow alternative (e.g., an operational SOP, review rubric, or specification brief).

## Output Contract

Deliver: (1) a self-contained pure-Markdown skill file with valid YAML frontmatter and explicit governance gates, (2) 2–4 realistic eval prompts with binary rubric assertions and grading/refinement notes, and (3) a trigger-tested `<60`-word `description`.

## Stage 1 — Context-First Intake & Dependency-Tree Grill

1. **Inspect context first:** Read all source memos, SOPs, templates, and constraints already in context before asking anything. Never ask for facts already supplied.
2. **Walk the dependency tree frontier:** Surface only unresolved upstream choices (audience, decision/workflow boundary, required sections, escalation rules) whose prerequisites are settled.
3. **Cap & default each round:** Ask **at most 4 numbered questions per round**. Pair each with a **Recommended Default** phrased so replying `"yes"` accepts all defaults while numbered overrides (`2: ...`) adjust specifics.
4. **Pause on blockers:** Pause immediately when missing source artefacts, unverified policy facts, or unclear ownership block accurate skill design, and specify the exact check needed.

## Stage 2 — Architecture & Knowledge-Work Governance

- **YAML frontmatter:** Set kebab-case `name` (`^[a-z0-9]+(-[a-z0-9]+)*$`, `<=64` chars, matching the parent directory name if wrapped in `SKILL.md` mode) and a `<60`-word `description` (`<=1,024` chars, no `<` or `>`) targeting code-free knowledge-work intent while excluding coding/CLI/scripted tasks.
- **Progressive disclosure:** Keep the single Markdown file under 250 lines and scannable; front-load scope, gates, and the output contract, and place detailed schemas, edge-case rules, and examples in later sections.
- **Mandatory governance patterns:** Embed these reusable controls inside the drafted skill where applicable:
  - *Context-first document inspection:* Audit all provided files/threads before prompting.
  - *Missing-input & ambiguity gates:* Halt before drafting if critical inputs (e.g., identity, policy baseline, source doc) are absent or unreadable.
  - *Fact-vs-assumption boundary:* Separate verified facts from unconfirmed proposals or assumptions; never convert `"yes"` into an invented fact.
  - *Structured output schema:* Specify exact Markdown tables, checklists, or brief templates to keep outputs auditable.
  - *Next-step restraint:* Close with at most a one-line optional offer rather than generating unsolicited emails, decks, or drafts.
- **Active voice & rationale:** Keep instructions concise and explain *why* non-obvious gates matter instead of using heavy all-caps rules.

## Stage 3 — Realistic Eval Design & Blind Rubric Grading

1. **Design 2–4 realistic prompts:** Use concrete business context (roles, deadlines, noisy inputs), including **at least one edge case** (missing doc, conflicting claims, or ambiguous scope).
2. **Pre-fix binary assertions:** Write objectively verifiable assertions before inspecting outputs (checking fact/proposal separation, gate compliance, and schema completeness—not mere length or headings).
3. **Grade & compare with evidence:** Score each assertion binary (`PASS`/`FAIL`) with exact cited evidence; check implicit claims for fabricated facts. Compare draft and baseline (or prior-version) outputs against a shared Content (correctness, completeness, accuracy) and Structure (organization, formatting, usability) rubric with masked provenance, explicitly labeling same-context comparisons as simulated if provenance is visible.
4. **Diagnose root causes:** Trace failures to missing intake gates, unclear boundaries, or weak output schemas.

## Stage 4 — Iterative Generalised Refinement

- **Generalise fixes:** Strengthen underlying principles and governance gates rather than patching for one prompt; remove instructions that add verbosity without lifting output quality.
- **Verify regressions:** Rerun failed and previously passing cases until assertions pass cleanly or the user accepts the draft.

## Stage 5 — Adversarial Trigger-Description Testing & Optimisation

1. **Build 6–10 realistic queries:** Split evenly between **should-trigger** (varied knowledge-work asks, implicit intent) and **should-not-trigger** near-misses sharing keywords (e.g., requests requiring scripts, CLI automation, or multi-file technical bundles).
2. **Simulate & tighten:** Test routing on the `<60`-word `description` alone; keep trigger phrasing clear and assertive while refining boundary wording to eliminate false triggers and misses without overfitting to single test queries, then retest fresh phrasings.

## Example Anchor (Match Density, Not Topic)

```text
Intake: Checked context; meeting notes supplied, no policy annex found -> commit to single-file pure Markdown (<250 lines), zero scripts.
Q1. How should the SOP represent process handoffs?
    Recommended Default: Structured Markdown table (Step | Actor | Input | Output | Control). (Reply "yes" or "1: numbered step list")
Pause Gate: If notes reference a missing policy annex needed for compliance steps, halt drafting and request the annex instead of guessing.
Assertions: [1] Separates confirmed owners from "TBD (Unassigned)"; [2] Halts when a required policy annex is missing.
Grading & Fix: Eval 2 failed (tentative name treated as owner) -> broadened unconditional-assignment rule across all fields; rerun passed.
Trigger (+) "turn our messy call notes into a repeatable SOP-writing skill"
Trigger (-) "build a skill with a script that lints Markdown SOPs" (excluded coding/script boundary)
```

## Pre-Delivery Checklist

- Valid YAML frontmatter (`name` kebab-case, `description` `<60` words, code-free scope explicit).
- Strictly pure Markdown (`<250` lines target for authored skill, zero scripts/CLI/external deps).
- Context-first gate, fact-vs-assumption boundary, output schema, and next-step restraint included.
- 2–4 eval prompts (incl. edge case) graded binary with evidence; trigger tests balanced with coding near-misses.
