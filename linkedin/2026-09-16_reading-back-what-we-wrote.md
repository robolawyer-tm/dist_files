# LinkedIn draft — 2026-09-16 — Outside readers caught our documentation drifting from our code
status: DRAFT — not posted

We asked three AI systems to read our software and describe it back to us. Two of them described a calculation we had deleted two months earlier.

They weren't wrong to. Our own documentation still described it, in four separate places across two projects. The code had moved on; the writing hadn't. One reader spent its longest section carefully explaining why that calculation couldn't work — correct reasoning about something that no longer existed. Another praised it as the core idea.

That failure is worth naming plainly. The thing itself was right, every description of it was wrong, and nobody inside noticed. It took outside readers to surface it.

The fix had two parts. First, correct the four documents and add a test that fails if the deleted calculation ever reappears in writing, so the documents cannot quietly drift from the code again.

The second part was harder. Our checks could compare a text against itself, but not against anything outside it — so a confidently wrong statement passed every one of them. We built a check that takes a claim, compares it against a named source document, and reports whether it holds, is contradicted, or is not settled. On its first run it caught the false statement and quoted the line that disproves it.

A measurement system can be read for how honestly it describes itself.

---
suggested link: https://wholesystemsmodel.org/repos/vivify-operators/README.md
hashtags: #softwarequality #documentation #ai #measurement #engineering
source: 2026-09-16 capture entry "Documentation drift, external claim adjudication" — the four stale instances, the guard test, and the external-baseline check built to catch what no existing check could see.
