# LinkedIn draft — 2026-10-17 — Blind judges tell real from scrambled
status: DRAFT — not posted

Three AI models from three different companies, working blind, could tell which description of a wrongful-conviction case came from our real reading of it and which came from a scrambled copy.

The test is simple. We reduce a case record, here Josiah Sutton's 1999 conviction in Houston, to a short set of coded observations: who holds authority, how far the conflict has gone, whether anyone is pushing back. No names, no quotations. Then we scramble those observations into a version that no longer fits the case. A model that never sees the case writes a short account from each set.

Fresh judges from Anthropic, OpenAI and Google got the real case record and both accounts, unlabelled, and picked which account matched the case. If our observations carried nothing, they could only guess. Every valid verdict picked the real one, and swapping which account came first changed nothing.

Our first attempt leaked: one account remarked on its own inputs, and a judge decided on that remark instead of the case. We counted that verdict as void, fixed the leak and reran the test.

It is one case so far. The question it opens is how far a small set of coded observations about a conflict can carry what actually happened, and that question now has a first, checkable answer.

---
suggested link: https://wholesystemsmodel.org/
hashtags: #wrongfulconvictions #ai #evaluation #socialscience
source: 2026-10-17 session, capture entry "Blind round two passes"

<!-- llm: claude-opus-5-5 | 2026-10-17 | repos/dist_files/linkedin/2026-10-17_blind-judges-tell-real-from-scrambled.md | created LinkedIn draft for blind round-two result -->
