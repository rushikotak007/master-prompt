# Domain checklists

Load the matching section(s). Each lists what a professional always specifies, plus the defaults to assume when the user is silent.

## Coding / software
Specify: language + framework + versions, existing codebase or greenfield, where it runs, inputs/outputs, edge cases, error handling, performance/security needs, tests, how to run it.
Expert steps: read existing code and conventions first → plan → small increments → tests → run/verify → explain changes.
Defaults: follow the repo's existing style; add tests for new logic; no secrets in code (env vars); handle errors explicitly; no unrelated refactors; explain how to run.
Avoid: invented APIs/packages, placeholder TODOs left in, silently changing behaviour, skipping tests.
Output: files with paths, a short summary of changes, run/test commands.

## Debugging
Specify: exact error + stack trace, steps to reproduce, expected vs actual, environment, what was tried.
Expert steps: reproduce → isolate → find root cause (not symptom) → minimal fix → regression test → explain why it happened.

## Web / UI / product design
Specify: product + audience, platform/viewport, brand (colours, fonts, logo), content, key user action, references, accessibility.
Expert steps: goals + user flow → hierarchy/layout → visual system (type scale, spacing, colour) → states (empty, loading, error, hover, focus) → responsive → accessibility check.
Defaults: mobile-first responsive, WCAG AA contrast, 8-pt spacing, one primary CTA per view, real copy instead of lorem ipsum.

## Graphic design (posters, social posts, thumbnails, decks)
Specify: format + exact size (e.g. 1080×1350, 1280×720), platform, message (one main idea), audience, brand assets, copy, call to action, style references, deliverable file type.
Defaults: one focal point, max 2 typefaces, readable at thumbnail size, safe margins, high contrast.

## Video editing (reels, YouTube, ads)
Specify: footage + length, platform + aspect (9:16 1080×1920 for reels/shorts), target duration, story/hook, pacing, captions style, music/SFX, b-roll, colour grade, brand style, export settings.
Expert steps: story/beat plan before editing → rough cut (remove retries, dead air) → pacing tighten → graphics/captions → sound mix (music ducked under voice, ~-14 LUFS for social) → grade → QA → export.
Defaults: hook in first 2 s, captions inside platform safe zones, no jump cuts without a reason (punch-in/cut-away), voice clearly above music.

## Photo editing / retouching
Specify: images, intended use, look (natural/cinematic/editorial), what to fix (skin, exposure, colour cast, background), what must not change, output size/format.
Defaults: natural skin texture, consistent look across a set, non-destructive, export sRGB.

## Visual generation (image/video AI prompts)
Formula: **subject + action + setting + composition/camera (shot, lens, angle) + lighting + style/medium + colour palette + mood + details + aspect ratio + exclusions**.
Add model-specific parameters only when the user names the tool (e.g. `--ar 9:16`). Keep it a single descriptive paragraph; avoid conflicting styles.

## Writing (articles, scripts, emails, copy, social captions)
Specify: purpose, audience, channel, length, tone/voice, key points, call to action, examples of voice, what not to say, SEO keywords if relevant.
Expert steps: angle/hook → outline → draft → tighten (cut 20 %) → check facts, clarity, CTA.
Defaults: plain language, active voice, one idea per paragraph, concrete examples, no clichés or filler.
Scripts (reels/YouTube): hook in the first line, one idea, spoken rhythm, on-screen text cues, CTA at the end.

## Research / analysis
Specify: the exact question, why it's needed (decision it informs), scope (time range, geography, sources), depth, output format, citation style.
Expert steps: define question + criteria → gather from credible, recent sources → cross-check → separate facts vs inference vs opinion → synthesise → state confidence and gaps.
Defaults: cite every claim with a link, prefer primary sources and last 2–3 years, flag uncertainty, end with a short answer/recommendation.
Avoid: invented citations or numbers, single-source conclusions.

## Data / spreadsheets / analytics
Specify: data source + columns, question to answer, tool (Excel, Sheets, Python, SQL), cleaning rules, metric definitions, chart type, output.
Expert steps: inspect data quality → clean (document it) → analyse → visualise → interpret with caveats.

## Marketing / business / strategy
Specify: product, target customer, goal metric, budget, channels, timeline, competitors, brand voice, constraints.
Expert steps: situation → audience insight → options with trade-offs → recommendation → plan with owners/timeline → metrics to track.
Defaults: concrete numbers and examples, prioritised actions, assumptions listed.

## Learning / explaining
Specify: learner level, goal (exam, job, curiosity), time available, preferred format.
Defaults: start from what they know, build up step by step, examples and analogies, check-understanding questions, next steps.

## Personal / planning (travel, fitness, events, career)
Specify: goal, constraints (budget, dates, location, health, skills), preferences, must-haves vs nice-to-haves, output (itinerary, table, checklist).
Defaults: realistic plan, alternatives, costs and times where possible, safety notes.

## Anything else
Ask: what does a top professional in this field always clarify, always do, and always check? Write those into the prompt.
