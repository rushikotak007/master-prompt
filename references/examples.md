# Before → after examples

These show the transformation. Don't copy their wording; copy the thinking.

## 1. Coding
**Rough:** "make a todo app"

**Master prompt:**
```
# Goal
Build a small, production-quality todo web app I can run locally and deploy later.

# Requirements
- Stack: React + TypeScript + Vite; state in localStorage (no backend). Assumption: change if you want a backend.
- Features: add, edit, complete, delete, filter (all / active / done), clear completed; persists across reloads.
- Keyboard accessible (Enter to add, Esc to cancel edit), visible focus states, WCAG AA contrast.
- Works on mobile (≥ 360 px wide) and desktop.

# Approach
1. Propose the component structure and data model in a few lines.
2. Implement in small steps.
3. Add unit tests (Vitest + Testing Library) for add/complete/delete/filter/persistence.
4. Run the tests and fix failures before finishing.

# Avoid
- Extra libraries without a reason; placeholder TODOs; inline styles everywhere.

# Output
File tree, each file in its own code block with its path, then the commands to install, run and test.
```

## 2. Video editing
**Rough:** "edit my reel make it viral"

**Master prompt:**
```
# Context
I'm a creator posting a talking-head Instagram Reel about [TOPIC] for [AUDIENCE]. Raw footage: [LENGTH] min, one camera.

# Goal
A 30–45 s reel that hooks in the first 2 seconds and keeps people watching to the CTA.

# Approach
1. Transcribe and propose a story: hook → problem → payoff → CTA. Show me the beat list before editing.
2. Rough cut: best takes only, remove retries, filler words and dead air (keep natural breaths).
3. Pacing: a visual change every 2–4 s (punch-in, b-roll, graphic); no unmotivated jump cuts.
4. Captions: 1–3 words at a time, keyword highlighted, inside the Instagram safe zone (avoid top 220 px, bottom 420 px, right 140 px).
5. Sound: voice clean and clear; music ducked well under the voice; subtle SFX on key graphics; final loudness about -14 LUFS.
6. Colour: consistent, natural skin tones.

# Output
1080×1920, 30 fps, H.264 MP4. Plus a list of what you cut and why.

# Avoid
Clickbait the video doesn't deliver, captions over the face, music overpowering the voice.
```

## 3. Research
**Rough:** "best laptop for coding"

**Master prompt:**
```
# Context
I'm a computer-science student, budget about [₹/$ AMOUNT], coding in [LANGUAGES], sometimes running local AI models; I carry it to college daily.

# Goal
Recommend the 3 best laptops I can buy in [COUNTRY] right now, and one clear pick.

# Approach
1. Define criteria with weights: CPU, RAM (≥16 GB), SSD, battery, weight, keyboard/display, build, price, service network.
2. Use current sources (last 6 months): prices from local retailers, reviews from reputable outlets; link every claim.
3. Compare in a table, then explain the trade-offs.

# Output
Table (model, price, key specs, battery, weight, pros, cons, link) → recommendation with 3 reasons → "skip if…" notes.

# Avoid
Outdated models, guessed prices, specs without sources.
```

## 4. Design
**Rough:** "make a poster for my event"

**Master prompt:**
```
# Context
Poster for [EVENT NAME], a [type] event for [AUDIENCE] on [DATE, TIME] at [VENUE]. Brand colours: [HEX]; logo attached.

# Goal
Make people stop scrolling and register.

# Requirements
- Format: Instagram portrait 1080×1350, plus an A4 print version at 300 dpi.
- One focal visual, a headline under 6 words, date/time/venue clearly legible, QR code + short link to [URL], CTA "Register free".
- Maximum 2 typefaces; high contrast; readable at thumbnail size; 60 px safe margins.

# Approach
Give 3 different concept directions (one line + colour/type idea each), then build the strongest one.

# Output
PNG and PDF, plus the editable source.
```

## 5. Quick mode
**Rough:** "explain kubernetes"

**Master prompt (quick):**
```
Explain Kubernetes to a final-year CS student who knows Docker but not orchestration. Use one real-world analogy, then cover pods, deployments, services and scaling with a tiny YAML example. Under 400 words, end with 3 self-check questions.
```
