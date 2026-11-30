# Prompt-engineering principles (what makes a prompt "professional")

1. **Outcome over activity.** "Write code for login" → "Add email+password login that a user can complete in under 30 s, with rate limiting and tests".
2. **Context that changes decisions.** Audience, purpose, platform, what already exists, why it matters. Skip context that changes nothing.
3. **Explicit beats implied.** Modern models follow instructions precisely; they do what is asked, not what is hoped. If you want "above and beyond", say what that means.
4. **Give the reason behind a rule.** "No ellipses, because a text-to-speech engine reads this" generalises better than "NEVER use ellipses".
5. **Say what to do, not only what not to do.** "Write in flowing paragraphs" works better than "don't use bullet points".
6. **Encode expert process.** Include the steps a senior practitioner would take that a beginner forgets (inspect first, plan, test, cite, check accessibility, version control, QA).
7. **Checkable success criteria.** Replace "high quality" with measurable checks (passes tests, under 150 words, WCAG AA contrast, 9:16 at 1080×1920, ≥5 sources from the last 2 years).
8. **Specify the output shape.** Format, length, sections, file names, schema. Ask for the format you want the answer in.
9. **Separate instructions from material.** Put pasted documents, code and data in labelled blocks (`<document>`, `<code>`, `<data>`), long material first and the question after it.
10. **Examples are powerful and get copied.** Use 1–3 varied examples when format/style matters; make clear they are illustrations, not templates to clone.
11. **Placeholders, not inventions.** Never fabricate the user's facts, numbers, brand, credentials. Use `[YOUR …]`.
12. **Decide the clarification policy.** Either "ask before starting" (high-stakes, ambiguous) or "state assumptions and proceed" (routine).
13. **Ask for verification.** "Before finishing, check X against Y" catches most errors.
14. **Right-size it.** Every line must change the output. Cut flattery ("world-class genius"), repetition and generic advice.
15. **Big jobs in phases.** Plan → confirm → build → verify, with a checkpoint where the human approves the direction before heavy work.
16. **Grounding for facts.** For research or factual work: cite sources, distinguish fact from inference, say "unknown" rather than guess, give dates.
17. **Tone by default is plain.** Neutral, direct wording in the prompt; set the desired tone of the OUTPUT explicitly.
