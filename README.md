# My Skills

Portable, provider-agnostic Agent Skills formatted with [`agentskills.io`](https://agentskills.io/specification) YAML frontmatter and self-contained Markdown instructions.

## Skills

| File | Skill | Size | What it does |
|------|-------|------|--------------|
| [`decision-stress-test.md`](decision-stress-test.md) | **Decision Stress-Test** | 77 lines | Stress-tests memos, proposals, strategies, research plans, and complex decisions through frontier questioning and evidence-gated devil's-advocate critique. |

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

## Usage

Each skill uses standard YAML frontmatter (`name`, `description`) followed by Markdown instructions.

To install in runtimes that expect directory-based `agentskills.io` discovery, place the file at `decision-stress-test/SKILL.md`:

```text
skills/
└── decision-stress-test/
    └── SKILL.md   ← decision-stress-test.md
```
