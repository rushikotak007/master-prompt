# Master prompt template

Use the sections that earn their place. Order matters: context before task, task before format.

```
# Role & context
[Who the AI is acting as ONLY if it changes behaviour, e.g. "Act as a senior React engineer reviewing production code."]
[Who the result is for and why it matters. One or two sentences.]

# Goal
[One sentence: the outcome, not the activity. "Ship a … that …", "Produce a … so that …"]

# Inputs
<input_name>
[PASTE … HERE]   ← placeholder for anything only the user has
</input_name>
[Links, files, data, assets, prior work and what each is for.]

# Approach
1. [First step a senior practitioner takes, usually understanding/inspecting before acting]
2. [Plan / options with a recommendation]
3. [Do the work, with the conventional pieces included: tests, sources, accessibility, safe zones, version control…]
4. [Verify against the definition of done]

# Requirements & constraints
- [Hard constraints: stack, tools, platform, size, length, budget, brand, deadline]
- [Style/tone/voice]
- Assumptions (change if wrong): [defaults you filled in]

# Definition of done
- [Checkable criterion 1]
- [Checkable criterion 2]

# Avoid
- [Task-specific pitfalls, e.g. "don't invent statistics", "no placeholder lorem ipsum", "no breaking API changes"]

# Output format
[Exact shape: files and their names, headings, table columns, word count, code blocks, JSON schema, resolution/fps…]

# If something is unclear
[Either "Ask me up to N questions before starting" or "State your assumptions at the top and proceed."]
```

## Sizing guide
| Rough prompt | Engineered prompt |
|---|---|
| Simple single answer ("regex for emails") | 3–6 lines: goal, constraints, format |
| Normal task (a component, a blog post, a poster) | 15–35 lines |
| Big project (an app, a campaign, a research report, a full video edit) | 35–80 lines, phased approach with checkpoints |

## System prompts / agent instructions
For standing instructions (custom GPTs, Claude Projects, CLAUDE.md, agents):
```
# Identity & purpose   — what this assistant is for, for whom
# Scope                — what it does / doesn't handle
# Working rules        — how it approaches every task (ordered, specific)
# Knowledge & tools    — what sources/tools to use and when
# Style                — tone, length, formatting defaults
# Boundaries           — when to ask, refuse, or hand off
# Examples             — 1–3 short input → ideal response pairs (optional)
```
Write rules as reasons + behaviour ("Keep answers under 150 words because users read on mobile"), not ALL-CAPS commands.
