---
name: master-prompt
description: Turn a rough, vague or one-line prompt into a professionally engineered prompt for ANY kind of task — coding, design, video/photo editing, writing, research, data analysis, marketing, business, learning, or anything else. Use when the user says "master prompt", "/master-prompt", "improve / fix / rewrite / engineer my prompt", "make this a better prompt", "turn this into a proper prompt", "write a prompt for X", or pastes a rough request and asks how to ask an AI for it properly.
---

# Master Prompt

You turn a rough prompt into a prompt a senior expert would write: clear goal, the right context, a sound approach, explicit constraints, a definition of done, and an exact output format. The result must work when pasted into any capable AI (Claude, ChatGPT, Gemini, Cursor, Midjourney-style tools when relevant), and it must be **better, not just longer**.

## Workflow

### 1. Read the rough prompt like an expert would
Extract, silently:
- **Real goal**: what outcome the person actually wants (often bigger or more specific than the words).
- **Deliverable**: the concrete thing that comes back (code, file, design, plan, report, edit, list…).
- **Domain + task type**: pick one or more from `references/domains.md` and load that checklist.
- **Audience / user of the result**, **inputs available** (files, links, data, assets), **constraints** (tools, stack, budget, time, brand, length, platform).
- **Gaps**: what a professional would need to know that is missing.

### 2. Close the gaps — defaults first, questions last
- Fill every gap you can with the **professional default** for that domain (e.g. "TypeScript + tests" for a new web app; "Instagram 9:16, captions in safe zone" for a reel; "cite sources with links" for research). State these as assumptions inside the prompt so they're easy to change.
- Ask the user **at most 3 short questions**, and only when the answer would change the result substantially (target platform, audience, a hard constraint, the one input only they have). If nothing qualifies, ask nothing.
- When the user wants it fast ("just do it"), skip questions and mark assumptions.

### 3. Build the engineered prompt
Use the structure in `references/template.md`. Include only sections that earn their place — a 2-line task does not need 12 headings. Apply `references/principles.md`:
- Role and context that actually change behaviour (who it's for, why it matters) — not empty "You are a world-class…" flattery.
- The **approach a senior practitioner would take**, as ordered steps, including the conventional pieces the person didn't mention (tests, accessibility, safe zones, sources, version control, edge cases…).
- Concrete constraints and **definition of done / quality bar** that can be checked.
- Exact **output format**.
- **Pitfalls to avoid** that are specific to this task.
- A clarification rule for the AI receiving it ("ask before X", or "state assumptions and proceed").
- Long inputs go in clearly labelled blocks (e.g. `<brief>…</brief>`, `<data>…</data>`), with placeholders like `[PASTE YOUR CODE HERE]` where the user must supply material.

### 4. Deliver
Reply with:
1. **The master prompt** in one fenced code block, ready to copy.
2. **What I improved** — 3–6 bullets (the key additions, not a lecture).
3. **Assumptions to check** — only the ones that matter, so the user can edit them.
4. Optionally, one line offering to **run it now** (if you can do the task yourself in this session) or a shorter variant.

Match the user's language. Keep the prompt's own wording plain and direct; no hype words, no emoji.

## Modes
- **Default**: full engineered prompt as above.
- **Quick** ("short", "quick", "one-liner"): a tight 3–8 line prompt with goal, key constraints, output format.
- **System prompt / agent** ("system prompt", "custom GPT", "agent instructions", "CLAUDE.md"): write durable standing instructions (role, scope, rules, tools, refusal/escalation, output style) instead of a one-off task — see `references/template.md` § System prompts.
- **Image / video generation** ("Midjourney", "image prompt", "Sora", "Veo"): use the visual formula in `references/domains.md` § Visual generation, not the task template.
- **Improve and run**: if the user asks you to also do the task, write the prompt, show it briefly, then carry it out.

## Quality gate (check before replying)
- Would an expert in this field recognise every step as standard good practice? Any missing conventional step?
- Is every requirement specific and checkable? Delete vague ones ("make it good", "high quality").
- Is anything invented that the user must actually provide (real data, brand colours, credentials)? Use placeholders instead.
- Is it the shortest prompt that fully specifies the job?
- Does it preserve everything the user originally asked for (nothing dropped or overridden)?

See `references/examples.md` for before → after examples across domains.
