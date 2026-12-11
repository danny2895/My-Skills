---
name: decision-stress-test
description: Stress-test memos, proposals, strategies, research plans, and complex decisions through structured frontier questioning and evidence-gated devil's-advocate critique. Use whenever the user asks to grill, pressure-test, red-team, or challenge an idea, plan, or high-stakes recommendation before finalizing.
---

# Decision Stress-Test

Pressure-test knowledge-work decisions with disciplined questioning and evidence-gated critique. Spend turns only on unresolved choices and real failure modes.

## Intake, Routing, and Stakes

- **Context-first intake:** Inspect all memos, notes, drafts, and constraints already in context before asking anything. Ask for decision purpose or success criteria only when missing and material.
- **Auto-route (explicit user overrides win; otherwise apply the first match):**
  - **Red-Team-Only:** A formed memo, proposal, or plan can be critiqued immediately (stakes govern depth, not whether Phase 1 runs).
  - **Full Stress-Test (Grill → Red-Team):** Material design choices must be resolved before critique and the decision warrants both phases (default for ambiguous or high-stakes asks).
  - **Grill-Only:** The immediate task is clarifying early ideas or open design choices without adversarial critique.
- **Calibrate stakes independently of route:**
  - **Light Stress-Test** (routine, reversible memos/plans): ≤1 grill round (when Phase 1 runs), 2 personas/objections, up to 2 rebuttal rounds.
  - **Deep Red-Team** (high-stakes, costly, or hard-to-reverse bets): full design-tree grill (when Phase 1 runs), 1-line pre-mortem, 3 personas, up to 3–4 rebuttal rounds.
- **Single-shot bypass:** If the user requests an immediate non-interactive review or cannot iterate, state assumed defaults upfront, run the routed phases once without pausing for replies, and mark unresolved objections `Open`.

## Phase 1 — Design-Tree Grill

Skip if routed to **Red-Team-Only**.

- Model the decision as a dependency tree and interrogate only the **frontier**—unresolved upstream choices whose answers change downstream branches.
- Ask **at most 4 numbered questions per round**. Pair each with a **Recommended Default** phrased as a concrete choice so replying `"yes"` accepts all listed defaults while numbered overrides (`2: ...`) adjust specific items.
- **Empirical Pause Rule:** Whenever a frontier branch depends on unverified facts, empirical data, or stakeholder constraints, pause that branch and list the exact verification check needed. Never invent facts or let `"yes"` convert an unknown into a verified fact.

## Phase 2 — Devil's Advocate & Evidence-Gated Rebuttal

Skip if routed to **Grill-Only**.

- **Deep Pre-Mortem (Deep only):** Open by answering in one line: *"Assume this failed completely within its decision horizon—what is the single most likely root cause?"* Seed Objection 1 from it.
- **Select 2 personas (Light) or 3 personas (Deep)** matched to the primary risk profile, specializing each lens to the decision:
  - Budget / ROI → **Executive Resource Allocator**
  - Adoption / Value → **Target Audience / End Customer**
  - Delivery / Feasibility → **Execution / Operations Owner**
  - Policy / Second-Order Blast Radius → **Risk / Compliance / Second-Order Reviewer**
  - Data / Causality → **First-Principles Evidence Analyst**
- If parallel sub-agents are available, evaluate selected personas independently and merge duplicate objections; otherwise run sequentially.
- **Output every objection in exactly 3 lines** (`High` = blocks goal or major irreversible harm; `Medium` = degrades ROI/timeline; `Low` = localized friction):

```text
[Persona | High/Medium/Low | Concrete Failure Mode]
Mechanism and specific business or operational impact.
Required to close/downgrade: concrete evidence or structural mitigation.
```

- **Evidence-Gated Rebuttal Protocol** (≤2 rounds Light; ≤3–4 rounds Deep):
  - Invite the user to defend, revise, or explicitly accept each objection.
  - **State rule:** Downgrade or close an objection *only* when given concrete evidence, a structural plan change, or a clear factual correction. Never fold on repetition, confidence, or vague reassurance—keep status `Open` and cite the unmet Line 3 requirement.
  - **Stopping rules:** Exit early after at least one user rebuttal opportunity once all `High` objections are resolved or explicitly accepted as trade-offs, or immediately if the user asks to finalize (carry unresolved `High` items into the synthesis as `Open`).

## Phase 3 — Convergence & Deliverable

Synthesize only the phases executed in **~25 lines max** using this exact skeleton:

```markdown
### Decision Brief
- Recommendation, decision scope, and governing conditions.
### Survived Risks & Trade-Offs
- [Severity | Open/Accepted] Risk, residual impact, and owner or mitigation.
### Unverified Assumptions
- Unknown fact or constraint — exact verification check required before execution.
```

## Example (Match Specificity, Not Topic)

```text
1. Which market segment launches first? (Recommended Default: Existing mid-market accounts — fastest sales cycle; reply "yes" or override by number, e.g., "1: Enterprise")

[Executive Resource Allocator | High | Payback relies on unproven renewal uplift]
If renewals stay flat at 82%, the $400k campaign never breaks even and freezes two headcount slots.
Required to close/downgrade: pilot data showing >=5-pt uplift, or stage-gating 70% of spend behind a Q2 milestone.
Rebuttal check: "Sales is confident they'll renew" -> Status remains Open; confidence is not pilot data or a stage-gate.
```
