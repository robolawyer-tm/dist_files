# LinkedIn draft — 2026-10-25 — grading the graders
status: DRAFT — not posted

Before letting AI models judge our results automatically, we tested them against the verdicts we already had, and two of four passed, one only after a change in how we asked.

The test asks whether short accounts, written by a model that never saw the case, can be matched back to the real wrongful conviction they came from. Until this week the judging was done by hand in public chat tools: paste the case and two accounts, ask which one fits. That gave us sixteen verdicts with a known pattern of right and wrong answers, a ready-made exam for any automatic judge.

Four judges from four companies sat it. Google's Gemini Flash reproduced the hand-run pattern on all four tests. Two open models did on two and one: when the difference was faint, they picked whichever account was shown first. Cloudflare's decision model, which returns a probability for each answer instead of prose, first matched two of four, missing where one account came first. Sent the case and accounts as labelled fields instead of one block of text, it matched all four, and the order stopped mattering.

That fix was found after seeing the misses, so the next unseen test is its real exam. Models change monthly, so the exam stays fixed and every new judge sits it before its votes count.

---
suggested link: https://wholesystemsmodel.org/llms.txt
hashtags: #aievaluation, #measurement, #wrongfulconvictions, #llm
source: 2026-10-24/25 session — judge.py calibration (31c33f0, 5defbcb, 190294f); captures "judges calibrated, Clef" and "Clef structured state"

<!-- llm: claude-opus-5-5 | 2026-10-25 | repos/dist_files/linkedin/2026-10-25_grading-the-graders.md | created — LinkedIn draft on calibrating the automatic judges -->
<!-- llm: claude-opus-5-5 | 2026-10-25 | repos/dist_files/linkedin/2026-10-25_grading-the-graders.md | updated for Clef with labelled-field input passing 4/4 (two of four judges pass) -->
