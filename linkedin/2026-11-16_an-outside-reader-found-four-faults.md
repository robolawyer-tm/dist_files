# LinkedIn draft — 2026-11-16 — an outside reader found four faults
status: DRAFT — not posted

I gave my code to a second AI model to read cold, and it found four real faults in how the work checks itself.

The project reads accounts of conflict, such as wrongful-conviction cases and family court decisions, and records what it finds as measurements. Each measurement is taken three times and the majority is kept, so a reader can see how firm it is.

The outside reading, done by Google's Gemini from a single published file, made about twenty claims. I checked fourteen against the code. All fourteen held. Four mattered enough to fix the same day:

- When two of three readings failed, the one left was recorded as "unanimous". It is now marked as short.
- A batch run that stopped halfway reported the whole collection as finished. It now counts what it never reached.
- One instrument's answers skipped the check every other instrument passes through.
- Quotations were being thrown out when the only difference from the source was a curly apostrophe or a long dash.

None of these changed a published result, and the earlier records have not been re-measured yet. What they changed is how much a "3 out of 3" can be trusted from here on.

The fixes and the tests that hold them in place are public.

---
suggested link: https://wholesystemsmodel.org/repos/vivify-operators/README.md
hashtags: #ai #reproducibility #measurement #codereview #opensource
source: session of 2026-11-16, Gemini (AI Studio) reading of the ingest bundle; vivify-operators commit a1d26b4; capture entry 2026-11-16 "bundle and publish"
