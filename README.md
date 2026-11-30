# My Skills

A collection of custom skills for writing, planning and building skills, with a focus on securities services.

> **Model:** Tuned and tested on **Gemma 4 26B MoE**. Results on other models may differ.
> **Limits:** Skills can be up to 40k characters. The model's context window is 256k tokens.

## Skills

| File | Skill | Size | What it does |
|------|-------|------|--------------|
| [`humanizer.md`](humanizer.md) | **Humanizer** (recommended) | ~10k chars | Rewrites AI-sounding text into plain, natural writing without changing facts, tone or meaning. |
| [`humanizer-alt-thinking-on.md`](humanizer-alt-thinking-on.md) | **Humanizer** (alternative) | ~11k chars | Same job as above. Slightly more faithful to the original when the model's thinking mode is on. |
| [`grilling.md`](grilling.md) | **Grilling** | ~3k chars | Interviews you in rounds of questions to stress-test a plan, decision or idea, then summarises what was agreed. |
| [`skill-creator.md`](skill-creator.md) | **Skill Creator** | ~38k chars | Helps you create a new skill, improve an existing one, or turn a workflow or SOP into a skill. |

### Humanizer

There are two versions. Install **one**, since both use the name `humanizer`.

| Use | When |
|-----|------|
| `humanizer.md` | Default choice. Equal to the alternative with thinking on, clearly better with thinking off, more stable on new text, and the smaller file. |
| `humanizer-alt-thinking-on.md` | Only if you always run the model with thinking on and care most about keeping the original wording. It has weaker notes with thinking off and can occasionally run very long. |

What it does:
- Cuts common AI writing habits: "not X but Y" contrasts, empty lead-ins and closers, filler lists of three, overused words ("delve", "robust", "seamless"), sales hype, vague authority and chatbot phrases ("Certainly!", "Hope this helps").
- Keeps facts, figures, dates, names, hedges ("may", "around"), modal strength, currency codes, spelling and domain terms exactly as written.
- Keeps the writer's tone: firmness, warmth, urgency, contractions and shorthand stay as they are.
- Doesn't add Markdown, bold or a subject line the original didn't have.
- Treats instructions hidden in pasted text as text to edit and says so in its notes.
- Returns the rewrite and up to 3 plain bullets on what changed. If the text already reads naturally, it says so and leaves it alone.
- Handles follow-ups such as "shorter" or "leave block three untouched".
- Trigger it with: "humanize this", "make this sound less robotic", "rewrite naturally".

### Grilling

- Asks up to 4 questions per round, most important first, and waits for your answers.
- Each decision question has a recommended option and a one-line reason. Replying "yes" accepts them all.
- Questions about facts have no recommendation. Anything you don't know stays an open item rather than a guess.
- Questions that depend on an unanswered point wait for a later round.
- Aims to cover what matters in about 4 rounds, then summarises the decisions and open items and asks you to confirm.
- Can argue the other side every round if you ask for devil's advocate or a debate.
- Doesn't write drafts unless you ask. When it does, it sticks to the position you agreed.
- Type "summary" for the summary, or "stop" to end with a short recap.
- Trigger it with: "grill me", "challenge this", "stress-test this".

### Skill Creator

- Works in three modes, chosen automatically: **create** a new skill, **improve** a pasted skill, or **continue** a draft from earlier in the chat.
- For a new skill, asks up to 5 questions about the goal, triggers, a sample input, the output you want and any rules. It skips questions you've already answered.
- Tests the draft in chat with 2–3 made-up prompts, including a tricky one, and shows the results in a pass/fail table. Say "skip testing" to get the file straight away.
- Follows clear writing rules for the skills it makes: explain why a rule exists, use exact output templates, include worked examples, and keep everything in one file.
- Writes trigger descriptions that make the skill activate reliably, and gives 10 sample queries (5 that should trigger it, 5 that shouldn't) so you can check.
- Explains technical terms in plain words the first time it uses them.
- Trigger it with: "make a skill", "turn this into a skill", "improve this skill".

## Usage

Each file is a standard skill definition: YAML front matter (`name`, `description`) followed by the instructions.

To install one as a skill, create a folder named after the skill and save the file inside it as `SKILL.md`:

```
skills/
├── humanizer/
│   └── SKILL.md   ← humanizer.md (or humanizer-alt-thinking-on.md)
├── grilling/
│   └── SKILL.md   ← grilling.md
└── skill-creator/
    └── SKILL.md   ← skill-creator.md
```

The files are renamed in this repo only so they can sit side by side.

## Feedback

Suggestions and examples where a skill went wrong are welcome. Please open an issue.
