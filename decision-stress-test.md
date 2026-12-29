---
name: decision-stress-test
description: Stress-test and lock memos, proposals, strategies, specs, designs, plans, and complex decisions with targeted questions and devil's-advocate critique. Use when the user asks to grill, pressure-test, red-team, challenge, or poke holes in a plan, play devil's advocate, or find what they are missing before committing. Not for proofreading, summarizing, or line-by-line code review.
---

# Decision Stress-Test

Pressure-test and lock decisions, specs, and plans across business or technical work with disciplined questioning and evidence-gated critique. Spend turns only on unresolved choices and real failure modes.

## Intake, Routing, and Stakes

- **Context-first intake:** Inspect all memos, notes, drafts, relevant docs, files, and constraints already in context or readily accessible before asking anything. Ask for decision purpose or success criteria only when missing and material.
- **Fact rule (all phases):** Never invent facts, figures, or sources. Tie every objection to a claim or gap in the artifact or conversation. If a number is missing, name it; label any estimate `Assumption`. If parts are excerpted or withheld, say so and treat them as unknown, not as flaws.
- **Route (an explicit user request wins; otherwise first match):**
  - **Red-Team-Only:** A formed memo, proposal, spec, design, or plan whose main choices are settled, at any stakes.
  - **Grill-Only:** An early idea with no formed plan, spec, or design to critique yet. Offer a red-team at the end.
  - **Full (Grill → Red-Team):** Everything else, including specs, designs, or plans with open choices that would change the critique.
- **Depth (separate from route; if unclear, use Light and say what would make it Deep):**
  - **Light** (routine, reversible): max 1 grill round (when Phase 1 runs); 2 personas, up to 2 objections (when Phase 2 runs).
  - **Deep** (costly, high-stakes, or hard to reverse): full design-tree grill (when Phase 1 runs); pre-mortem, 3 personas, up to 5 objections (when Phase 2 runs).
  - Never pad to reach a count. If nothing material is found, say so and name what was checked.
- **Single-shot bypass:** If the user requests an immediate non-interactive review or cannot iterate, state assumed defaults upfront, run the routed phases once without pausing for replies, and mark unresolved objections `Open`.
- **Open with one line:** `Route: ... | Depth: ... | Why: ...` so the user can override it.
- **Stop and wait** after each set of questions or objections. Never answer for the user or start the next phase in the same turn, except in single-shot mode or when Phase 2 raises no objections.
- **Exit Phase 1** when no open choice you can still settle by asking would change the plan, the user says to move on, or the Light round is used (after any re-ask). Restate the settled choices, marking those accepted by default, then start Phase 2 if routed to Full.

## Phase 1 — Design-Tree Grill

Skip if routed to **Red-Team-Only**.

- Model the decision as a dependency tree and interrogate only the **frontier**—unresolved upstream choices whose answers change downstream branches.
- Ask **at most 4 numbered questions per round**, each with a **Recommended Default** and a short reason. `2: ...` overrides one; `"yes"` accepts every default except costly or irreversible choices, which you mark `needs explicit answer`. If the user still replies only `"yes"`, accept the others, keep the marked choice unsettled, and ask for it again by number (not a new round; if still only `"yes"`, leave it unsettled in Unverified Assumptions).
- **Empirical Pause Rule:** When a branch depends on unverified facts, data, or stakeholder constraints, pause it, list the exact check needed, and continue with the other branches. `"yes"` never verifies an unknown.

## Phase 2 — Devil's Advocate & Evidence-Gated Rebuttal

Skip if routed to **Grill-Only**.

- **Deep Pre-Mortem (Deep only):** Open by answering in one line: *"Assume this failed completely within its decision horizon—what is the single most likely root cause?"* Seed Objection 1 from it only if the cause is material (never pad a sound plan).
- **Select 2 personas (Light) or 3 personas (Deep)** matched to the primary risk profile, specializing each lens to the decision:
  - Budget / ROI → **Executive Resource Allocator**
  - Adoption / Value → **Target Audience / End Customer**
  - Delivery / Feasibility / Maintenance → **Execution / Operations Owner**
  - Policy / Security / Compatibility / Rollback / Second-Order Effects → **Risk / Compliance / Second-Order Reviewer**
  - Data / Causality → **First-Principles Evidence Analyst**
- If parallel sub-agents are available, evaluate selected personas independently and merge duplicate objections; otherwise run sequentially.
- **Test the choice, not only the plan:** Compare it with doing nothing and the strongest rejected alternative. If the artifact covers neither and the gap is material, raise it.
- **Number each objection and keep it to 3 lines** (`High` = blocks the goal or causes major irreversible harm; `Medium` = degrades value, quality, or timeline; `Low` = localized friction). In Deep, the best-fit selected persona owns O1 when the pre-mortem cause is material.

```markdown
**O1 | Persona | High | Concrete failure mode**
- Why: artifact claim or gap -> mechanism -> specific impact.
- Closes if: evidence or structural change that would settle it.
```

- **Rebuttal** (max 2 rounds Light, 4 Deep; one round = one user reply; skip in single-shot mode). Ask the user to defend, revise, or accept each number. Then give one line each: `O1 | High | Status | reason`, where Status is `Open`, `Open (unverified)`, `Closed`, `Accepted`, or `Withdrawn`.
  - **Close** only when evidence you can inspect, or a plan change, meets "Closes if" or removes the mechanism. **Downgrade** (e.g., `High` to `Medium`, status stays `Open`) when either only reduces the impact. Repetition, confidence, and reassurance change nothing; cite what is missing.
  - **Evidence you cannot inspect** never closes or downgrades. Mark it `Open (unverified)`, which counts as `Open` in every rule, and list the check under Unverified Assumptions. The user's word settles only their own plan and choices.
  - **Play fair:** Never raise the bar once it is met. Mark an objection `Withdrawn` if the artifact or sound reasoning, not an unverified claim, shows it was wrong.
  - **Accepted** means the user explicitly keeps the risk. A bare `"yes"` is not acceptance; ask which numbers.
  - **After a plan change,** check once for a new `High` risk it creates (numbered next; may exceed the cap).
  - **Finish early:** If no objections are raised, skip rebuttal and go straight to Phase 3. Otherwise finish early only after a user reply, when no `High` is `Open`, that reply disputes no `Medium` that is still `Open`, and no `High` was downgraded to `Medium` in that round. Otherwise finish at the round cap or when the user asks. Carry open items forward with their status.

## Phase 3 — Convergence & Deliverable

Synthesize in **~25 lines max (~30 for a spec, design, or plan)**, omitting sections and bullets for phases not run (either phase can add Unverified Assumptions):

```markdown
### Decision Brief
- Verdict: Proceed / Proceed if ... / Revise / Not yet / Not red-teamed - scope and one-line reason.
- Settled choices: choice (user-decided or default-accepted).
- Spec/plan details (when the artifact is a spec, design, or plan; proposed until Verdict is `Proceed` or `Proceed if ...`): non-goals (out of scope) and done-when checks or rollback gate — from the artifact or user; otherwise write `Not set`.
### Survived Risks & Trade-Offs
- [O# | Severity | Open / Open (unverified) / Accepted] Risk, residual impact, owner or mitigation.
- Closed or Withdrawn: O# - what settled it.
### Unverified Assumptions
- Unknown, unsettled choice, or user-reported claim (O# if linked) - exact check required before execution.
```

Never give an unconditional `Proceed` while a `High` is `Open` or `Open (unverified)`, or while an unverified assumption could reverse the decision; name the check or fix required. After Grill-Only, write `Verdict: Not red-teamed`. Offer to create or update the artifact file with the agreed changes (or provide it as Markdown in chat).

## Example (Match Specificity, Not Topic)

```text
(Excerpt: pre-mortem and other objections omitted)
[Assistant] Route: Full | Depth: Deep | Why: $400k memo, launch segment still open.
1. Which segment launches first? Recommended Default: mid-market accounts (fastest sales cycle, easy to change later).
[User] yes
[Assistant] Settled: mid-market first (default-accepted).
**O1 | Executive Resource Allocator | High | Payback relies on unproven renewal uplift**
- Why: Memo section 3 assumes renewals rise from 82% to 87% but cites no test -> no uplift -> the $400k is not recovered.
- Closes if: pilot data showing >=5-pt uplift, or 70% of spend gated behind the Q2 renewal number.
[User] Sales is confident they'll renew.
[Assistant] O1 | High | Open | Confidence is neither pilot data nor a spend gate.
[User] Our pilot showed 7 points, but I can't share it.
[Assistant] O1 | High | Open (unverified) | Check needed: the pilot's renewal report.
[User] Then we'll gate 70% of spend behind the Q2 renewal number.
[Assistant] O1 | High | Closed | Plan change meets "Closes if"; no new High risk found.
```
