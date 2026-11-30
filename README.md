# master-prompt

A Claude Code skill that turns a rough, one-line prompt into a professionally engineered prompt for any task: coding, design, video and photo editing, writing, research, data, marketing, learning, planning and more.

## What it does
1. Reads the rough prompt for the real goal, the deliverable, the domain and what's missing.
2. Fills gaps with professional defaults (stated as assumptions) and asks at most 3 questions, only when the answer changes the result.
3. Writes a structured prompt: context, goal, inputs, expert approach, constraints, definition of done, pitfalls, output format.
4. Returns the prompt ready to copy, plus what was improved and which assumptions to check.

Modes: default, quick, system prompt / agent instructions, image/video generation, improve-and-run.

## Install
Works with Claude Code, Codex, Cursor, OpenCode, Amp, Cline and 70+ more agents. Needs Node.js.
```bash
npx skills add rushikotak007/master-prompt -g
```
Pick your agent(s) when asked. `-g` installs it for all your projects.

Claude Code only, without Node:
```bash
git clone https://github.com/rushikotak007/master-prompt.git ~/.claude/skills/master-prompt
```

Or just tell your coding agent: "Install the agent skill from https://github.com/rushikotak007/master-prompt".

## Use
- Claude Code: `/master-prompt <your rough prompt>`
- Other agents: "use master-prompt: <your rough prompt>"
- No coding agent? Copy the prompt in [PROMPT.md](PROMPT.md) into ChatGPT, Claude or Gemini.

## Files
- `SKILL.md`: workflow and quality gate
- `references/template.md`: prompt structure, sizing, system-prompt format
- `references/principles.md`: prompt-engineering principles
- `references/domains.md`: per-domain checklists and defaults
- `references/examples.md`: before → after examples
