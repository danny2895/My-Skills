# My Skills

Portable, provider-agnostic Agent Skills formatted with [`agentskills.io`](https://agentskills.io/specification) YAML frontmatter and self-contained Markdown instructions.

## Skills

| File | Skill | Size | What it does |
|------|-------|------|--------------|
| [`decision-stress-test.md`](decision-stress-test.md) | **Decision Stress-Test** | 77 lines | Stress-tests memos, proposals, strategies, research plans, and complex decisions through frontier questioning and evidence-gated devil's-advocate critique. |
| [`email-thread-summariser.md`](email-thread-summariser.md) | **Email Thread Summariser & RACI Tracker** | 52 lines | Summarises single email chains and multi-file case bundles (`.msg`, `.eml`, `.html`, `.docx`, pasted text) into an auditable operational brief with chronological branches, action queues, RACI governance, and risk flags. |
| [`ppt-vba-generator.md`](ppt-vba-generator.md) | **Brand-Aware PPT VBA Generator** | 106 lines | Converts brand guidelines Markdown and a topic brief or outline into crash-proof, cross-platform PowerPoint VBA macros with anti-overflow geometry and a slide-by-slide visual asset guide. |

### Decision Stress-Test

- **Context-first intake & auto-routing** (honors explicit overrides):
  - **Red-Team-Only:** Formed memos, proposals, or plans ready for immediate critique.
  - **Full Stress-Test (Grill → Red-Team):** Ambiguous or high-stakes asks where upstream choices must be settled before critique.
  - **Grill-Only:** Early ideas or open design choices needing clarity without adversarial critique.
  - **Single-shot bypass:** When an immediate non-interactive review is requested or iteration isn't possible, states assumed defaults upfront and runs the routed phases once.
- **Stakes calibration (independent of route):**
  - **Light Stress-Test** (routine, reversible memos/plans): ≤1 grill round (when Phase 1 runs), 2 personas/objections, up to 2 rebuttal rounds.
  - **Deep Red-Team** (high-stakes, costly, or hard-to-reverse bets): full design-tree grill (when Phase 1 runs), 1-line pre-mortem, 3 personas, up to 3–4 rebuttal rounds.
- **Three-phase workflow:**
  1. **Design-Tree Grill:** Up to 4 frontier questions per round with recommended defaults (`"yes"` accepts all; numbered overrides like `2: ...` adjust specifics) and an **Empirical Pause Rule** for unverified facts.
  2. **Devil's Advocate & Evidence-Gated Rebuttal:** 2–3 domain-matched personas (`Executive Resource Allocator`, `Target Audience / End Customer`, `Execution / Operations Owner`, `Risk / Compliance / Second-Order Reviewer`, `First-Principles Evidence Analyst`) issuing 3-line objections that only downgrade or close on concrete evidence, structural changes, or factual corrections.
  3. **Convergence:** ~25-line synthesis covering **Decision Brief**, **Survived Risks & Trade-Offs**, and **Unverified Assumptions**.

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

## Usage

Each skill uses standard YAML frontmatter (`name`, `description`) followed by Markdown instructions.

To install in runtimes that expect directory-based `agentskills.io` discovery, place each file under `<skill-name>/SKILL.md`:

```text
skills/
├── decision-stress-test/
│   └── SKILL.md   ← decision-stress-test.md
├── email-thread-summariser/
│   └── SKILL.md   ← email-thread-summariser.md
└── ppt-vba-generator/
    └── SKILL.md   ← ppt-vba-generator.md
```
