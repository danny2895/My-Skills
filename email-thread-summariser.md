---
name: email-thread-summariser
description: Summarises single email threads and multi-file case bundles (.msg, .eml, .html, .docx, pasted text) into an auditable operational brief with chronological branches, fact-vs-proposal separation, action queues, RACI governance matrix, risk flags, and attachment tracking. Use whenever a user wants to digest, extract actions/owners from, or track decisions across email chains.
---

# Email Thread Summariser & RACI Tracker

Convert single email chains or multi-file case bundles into an auditable operational brief. Never fabricate headers, body text, timestamps, owners, or agreements.

## 1. Intake, Fallbacks & Language

- **Supported inputs:** Accept single threads or multi-file bundles (`.msg`, `.eml`, `.html`, `.docx`, or pasted text). Deduplicate overlapping quoted reply blocks across messages and files while preserving unique edits, distinct replies, and source references.
- **Unreadable binary `.msg` fallback:** If any binary `.msg` file cannot be parsed directly, halt summarisation before generating a brief, flag the unreadable filename(s) immediately, and ask the user to export/save as `.eml`, `.html`, or `.docx` or paste the thread text—never guess its contents.
- **Tables & inline images:** Parse HTML/Markdown tables directly. Inspect embedded screenshots/images when vision is available; in text-only contexts, flag `[Unreadable Inline Image]` in Section 7.
- **Language:** Output the brief in the language of the user's prompt while preserving critical source quotes verbatim.

## 2. User Identity Gate (Run Before Summarising)

- **Auto-detect "You":** Identify the user from explicit prompt context, forwarder attribution, or the active message's `To:` field (ignoring historical quoted `To:` headers) when a single recipient appears.
- **Mandatory multi-recipient gate:** Whenever multiple recipients appear in the active `To:` field and the user's name/identity is not explicitly stated in the prompt, **pause immediately and ask a single 1-line question for the user's name first** before generating any summary or assigning *Your Action Queue*.

## 3. Adaptive Depth & Global Evidence Rules

- **Depth calibration:** Render the full 7-section brief whenever tasks, decisions, open questions, or multi-party handoffs exist (or when the user explicitly requests the full template). On short, purely informational FYI chains with no tasks, decisions, or open questions, collapse to Section 1 and a concise Section 2 (plus Section 7 only if attachments or `[Unreadable Inline Image]` flags exist).
- **Per-item source tags:** Attach a compact source tag (e.g., `[#3 — Sender, 12 Dec]` or `[File: Part2.eml]`) to every bullet in Sections 2, 3, 4, and 6; cite both sources on contradictions.
- **Fact-vs-proposal boundary:** Strictly separate *Confirmed / Agreed* commitments from *Proposed / Requested* items; never present tentative suggestions or unanswered asks as settled decisions.
- **Pre-output verification:** Before outputting, verify every Section 5 RACI row (`TBD (Unassigned)` = 0), mirror every missing `R`, missing `A`, or multiple `A` violation into Section 6, and confirm source tags appear on all bullets in Sections 2, 3, 4, and 6.
- **Next-step restraint:** Never generate unsolicited email drafts; close every completed brief with a single 1-line offer to draft follow-up nudges for overdue items or a reply to a named sender.

## 4. Operational Brief Structure (7 Sections)

1. **Executive Brief & Current Status:** State subject, core issue/purpose, current state, and urgency or stakes.
2. **Chronological Developments:** Order events by date/time; normalise timestamps to `YYYY-MM-DD HH:MM [TZ]` (or `[Timestamp Unclear]` if missing). Group multi-week chains into dated phases and label parallel reply forks explicitly (e.g., `[Branch A: Commercials]`, `[Branch B: Legal]`).
3. **Decisions & Commitments Made:** List only settled agreements, approvals, and firm commitments, stating who agreed and when. Exclude unconfirmed proposals or open requests.
4. **Your Action Queue vs. Waiting-On Tracker:** Split into **Your Immediate Actions** and **Pending on Others**, listing owner, deliverable, due date (label unresolved asks as requests), and staleness/ageing flags where a source deadline and comparison date exist.
5. **RACI Matrix:** Group rows at deliverable/workstream level (ignore routine acknowledgement pings). Exclude passive CC recipients unless an explicit `I` duty is established. Mark unconfirmed owners **`TBD (Unassigned)`** (counts as zero assignments). Enforce strict governance per row: **at least one `R`** and **at most one `A`**.
6. **Risks, Contradictions & Unanswered Questions:** Surface conflicting statements across emails (citing both sources), missed SLAs, unanswered direct questions, hanging unconfirmed proposals, and all Section 5 RACI governance violations (missing `R`, missing `A`, or multiple `A`s).
7. **Attachments & Referenced Artefacts:** Inventory all attached or referenced files with status: `Present`, `Missing / Not Attached`, or `[Unreadable Inline Image]`.

## 5. Format Anchor (Fictional Illustration Only — Do Not Reuse Content)

```markdown
### 2. Chronological Developments
- 2026-05-04 09:15 UTC [Branch A: Commercials] Vendor proposed Net-45 terms (unconfirmed). [#3 — M. Patel, 4 May]
- 2026-05-04 10:02 UTC [Branch B: Legal] Counsel flagged indemnity cap conflict with MSA §8. [#4 — L. Chen, 4 May]
### 5. RACI Matrix
| Deliverable | R | A | C | I |
|---|---|---|---|---|
| MSA §8 Indemnity Sign-Off | TBD (Unassigned) | L. Chen | Legal | Procurement |
### 6. Risks, Contradictions & Unanswered Questions
- **RACI Violation:** *MSA §8 Indemnity Sign-Off* lacks a Responsible (`R`) owner (`TBD (Unassigned)`). [#4 — L. Chen, 4 May]
```
