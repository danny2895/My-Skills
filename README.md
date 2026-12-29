# My Skills

Portable, provider-agnostic Agent Skills formatted with [`agentskills.io`](https://agentskills.io/specification) YAML frontmatter and self-contained Markdown instructions.

## Skills

| File | Skill | Size | What it does |
|------|-------|------|--------------|
| [`decision-stress-test.md`](decision-stress-test.md) | **Decision Stress-Test** | 99 lines | Stress-tests and locks memos, proposals, strategies, specs, designs, plans, and complex decisions through frontier questioning and evidence-gated devil's-advocate critique. |
| [`email-thread-summariser.md`](email-thread-summariser.md) | **Email Thread Summariser & RACI Tracker** | 52 lines | Summarises single email chains and multi-file case bundles (`.msg`, `.eml`, `.html`, `.docx`, pasted text) into an auditable operational brief with chronological branches, action queues, RACI governance, and risk flags. |
| [`ppt-vba-generator.md`](ppt-vba-generator.md) | **Brand-Aware PPT VBA Generator** | 106 lines | Converts brand guidelines Markdown and a topic brief or outline into crash-proof, cross-platform PowerPoint VBA macros with anti-overflow geometry and a slide-by-slide visual asset guide. |
| [`skill-creator.md`](skill-creator.md) | **Skill Creator** | 78 lines | Designs, scaffolds, evaluates, and refines both single-file pure-Markdown Agent Skills and multi-file bundles (`scripts/`, `references/`, `assets/`, `evals/evals.json`). |
| [`kw-skill-creator.md`](kw-skill-creator.md) | **Knowledge-Work Skill Creator** | 73 lines | Creates, evaluates, and refines strictly non-coding knowledge-work Agent Skills (SOPs, memos, strategy, operations, research, comms) as compact single-file pure Markdown. |
| [`frontend-design.md`](frontend-design.md) | **Frontend Design** | 84 lines | Designs and builds distinctive, production-grade web interfaces (standalone single-file HTML/CSS/JS by default, or existing framework stacks) with token precedence, adaptive planning, accessibility, stateful interactions, and plain-verb UX copy. |

### Decision Stress-Test

- **Context-first intake, global fact rule & explicit turn control:** Inspects memos, notes, drafts, relevant docs, files, and constraints in context or readily accessible; announces `Route: ... | Depth: ... | Why: ...`; never invents facts or figures (treats excerpted/withheld parts as unknown, not flaws); stops and waits after each set of questions or objections (except single-shot mode or when Phase 2 raises no objections); and recaps settled choices when exiting Phase 1.
- **Route (honors explicit overrides; otherwise first match):**
  - **Red-Team-Only:** Formed memos, proposals, specs, designs, or plans whose main choices are settled, at any stakes.
  - **Grill-Only:** Early ideas with no formed plan, spec, or design to critique yet (offers a red-team at the end).
  - **Full (Grill → Red-Team):** Everything else, including specs, designs, or plans with open choices that would change the critique.
  - **Single-shot bypass:** When an immediate non-interactive review is requested or iteration isn't possible, states assumed defaults upfront, runs the routed phases once without pausing, and marks unresolved objections `Open`.
- **Depth (separate from route; defaults to Light when unclear):**
  - **Light** (routine, reversible): max 1 grill round (when Phase 1 runs); 2 personas, up to 2 objections (when Phase 2 runs), up to 2 rebuttal rounds.
  - **Deep** (costly, high-stakes, or hard to reverse): full design-tree grill (when Phase 1 runs); 1-line pre-mortem (`decision horizon`), 3 personas, up to 5 objections (when Phase 2 runs), up to 4 rebuttal rounds.
  - Never pads to reach a count; if nothing material is found, says so and names what was checked.
- **Three-phase workflow:**
  1. **Design-Tree Grill:** Up to 4 frontier questions per round with recommended defaults (`2: ...` overrides one; `"yes"` accepts defaults except costly/irreversible choices marked `needs explicit answer`) and an **Empirical Pause Rule** for unverified facts.
  2. **Devil's Advocate & Evidence-Gated Rebuttal:** Tests alternatives (doing nothing / strongest rejected option) when material; 2–3 domain-matched personas (`Executive Resource Allocator`, `Target Audience / End Customer`, `Execution / Operations Owner` covering delivery/feasibility/maintenance, `Risk / Compliance / Second-Order Reviewer` covering policy/security/compatibility/rollback/second-order effects, `First-Principles Evidence Analyst`) issuing numbered 3-line objections (`O1 | Persona | Severity | Failure mode`, `Why`, `Closes if`) tracked through `Open`, `Open (unverified)`, `Closed`, `Accepted`, and `Withdrawn`. Objections close only on inspectable evidence or a plan change; uninspectable evidence stays `Open (unverified)` and never closes or downgrades a risk.
  3. **Convergence:** ~25-line synthesis (~30 for a spec, design, or plan) covering **Decision Brief** (verdict: `Proceed` / `Proceed if ...` / `Revise` / `Not yet` / `Not red-teamed`, settled choices, and — for a spec, design, or plan — non-goals plus done-when checks or rollback gate, or `Not set`, proposed until `Proceed` / `Proceed if ...`; blocks unconditional `Proceed` while any `High` is `Open` or `Open (unverified)`), **Survived Risks & Trade-Offs** (plus `Closed`/`Withdrawn`), and **Unverified Assumptions**, offering to create or update the artifact file (or provide it as Markdown in chat).

### Email Thread Summariser & RACI Tracker

- **Multi-format intake & graceful fallbacks:** Accepts single chains or multi-file bundles (`.msg`, `.eml`, `.html`, `.docx`, or pasted text), deduplicating quoted replies, parsing HTML/Markdown tables, inspecting images (or flagging `[Unreadable Inline Image]`), and halting before summarising if any binary `.msg` file is unreadable.
- **User identity gate & adaptive depth:** Auto-detects `"You"` from prompt context, forwarder attribution, or a single active `To:` recipient; pauses with a single 1-line question when multiple active `To:` recipients exist without a stated name. Uses the full 7-section brief for actionable threads and collapses purely informational FYI chains.
- **7-section operational brief & strict governance:**
  1. **Executive Brief & Current Status**
  2. **Chronological Developments** (`YYYY-MM-DD HH:MM [TZ]`, dated phases, explicit `[Branch ...]` fork labels)
  3. **Decisions & Commitments Made** (strictly separated from unconfirmed proposals)
  4. **Your Action Queue vs. Waiting-On Tracker** (with ageing/staleness flags)
  5. **RACI Matrix** (`>= 1 R`, `<= 1 A`, `TBD (Unassigned)` = 0, passive CCs excluded unless explicit `I`)
  6. **Risks, Contradictions & Unanswered Questions** (mirrors all RACI violations and conflicting claims)
  7. **Attachments & Referenced Artefacts** (`Present`, `Missing / Not Attached`, or `[Unreadable Inline Image]`)

### Brand-Aware PPT VBA Generator

- **Mandatory brand gate & flexible parsing:** Pauses immediately if no brand guidelines `.md` or specification text is present; parses YAML frontmatter, Markdown tables, bullets, or prose for palette, fonts, dimensions (`960 x 540` pt default only when omitted), logo, and header/footer rules, disclosing every inferred minor layout setting.
- **Adaptive routing & 9-layout taxonomy:** Outputs a 5-column storyboard and pauses once for confirmation on rough briefs, or skips straight to complete VBA on structured outlines/preview skips. Selects light/dark theme polarity dynamically and maps slides across 9 non-repeating layout archetypes with margin-preserving proportional scaling.
- **Cross-platform VBA & visual asset guide:** Emits `Option Explicit`, `ActivePresentation`, `ppLayoutBlank`, modular `BuildSlideNN` routines, literal `RGB()`, `.Font.Name`, ASCII-only string literals, native `AddTable` / vector KPI shapes, dashed `[ICON: ...]` / `[IMAGE: ...]` placeholders (zero `AddPicture` paths or COM/ActiveX dependencies), followed by the **Slide-by-Slide Visual Asset Guide**, **Assumed Brand & Layout Defaults**, and **Quick Run Steps**.

### Skill Creator

- **Dynamic layout routing & bundle scaffolding:** Automatically selects single-file pure Markdown vs. a multi-file `agentskills.io` bundle (`SKILL.md` + `scripts/`, `references/`, `assets/`, `evals/evals.json`) while honouring explicit user layout overrides; specifies self-contained script `--help`/error rules, `>100`-line `references/` TOCs, and `evals/evals.json` fields.
- **5-stage authoring & verification loop:** Runs context-first dependency-tree intake (≤4 questions/round with `"yes"`-compatible defaults and blocker pause gates), `agentskills.io` frontmatter drafting (`^[a-z0-9]+(-[a-z0-9]+)*$`, `<60`-word `description`), 2–4 prompt evals with pre-fixed binary assertions and masked/simulated Content & Structure comparison, generalised refinement, and 6–10 query adversarial trigger testing.

### Knowledge-Work Skill Creator

- **Strict pure-Markdown & code-free guardrail:** Calibrated exclusively for non-coding knowledge work (SOPs, process maps, internal controls, strategy, memos, decks, research, comms), targeting compact single-file skills (`<250` lines) with zero scripts, CLI commands, or external dependencies, and reframing coding requests to non-coding workflow alternatives.
- **Governance patterns & 5-stage eval loop:** Embeds context-first document inspection, missing-input/ambiguity gates, fact-vs-assumption boundaries, structured Markdown output schemas, and one-line next-step restraint alongside the shared 5-stage frontier intake, binary rubric grading, generalised refinement, and near-miss trigger testing engine.

### Frontend Design

- **Context-first single-gate routing & dual-mode stacks:** Inspects existing brand guides, CSS tokens, and code first, then stops at the first matching branch: **(1) One-shot build** (`"build now"`, existing UI edit, or detailed spec), **(2) Missing-context pause** (1 concrete subject/audience/job proposal + ≤3 `"yes"`-compatible defaults), or **(3) Plan-first pause** (two-pass design plan before coding). Locks strictly to supplied brand/repo tokens, defaults to standalone single-file HTML/CSS/JS (switching to React/TS/Tailwind only when specified), scopes edits, and avoids unasked installs.
- **Taste, quality floor & plain-verb UX copy:** Distils 5 default looks, 3 typographic tells, template chrome, hero/numbering/motion restraint with a **brief-always-wins** override and no hardcoded font blacklists. Enforces mobile responsiveness (`360px`+), WCAG AA contrast, `:focus-visible`, `prefers-reduced-motion`, low-specificity CSS, working states (`Esc` + focus restoration), Google Fonts + system fallbacks / inline SVGs, explicit sample-data flags, runtime-aware static self-audit when headless, and a terse post-code output contract.

## Usage

Each skill uses standard YAML frontmatter (`name`, `description`) followed by Markdown instructions.

To install in runtimes that expect directory-based `agentskills.io` discovery, place each file under `<skill-name>/SKILL.md`:

```text
skills/
├── decision-stress-test/
│   └── SKILL.md   ← decision-stress-test.md
├── email-thread-summariser/
│   └── SKILL.md   ← email-thread-summariser.md
├── ppt-vba-generator/
│   └── SKILL.md   ← ppt-vba-generator.md
├── skill-creator/
│   └── SKILL.md   ← skill-creator.md
├── kw-skill-creator/
│   └── SKILL.md   ← kw-skill-creator.md
└── frontend-design/
    └── SKILL.md   ← frontend-design.md
```
