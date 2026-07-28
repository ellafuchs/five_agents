# Chen — Search Log

Every search Chen runs is recorded here. She greps this file **before** every
search: if she researched something similar in the last 30 days, she stops and
asks Tamar whether to reuse the existing file instead of searching again.

**Newest entries go at the top**, directly under this header.

The `**Keywords:**` line is the grep target — it is what makes the memory work,
so entries carry generous keywords, including Hebrew terms when the request came
in Hebrew.

Entry format:

```markdown
## YYYY-MM-DD HH:MM | <search topic>
**Keywords:** keyword1, keyword2
**Queries run:** "query 1", "query 2"
**Sources found:**
- [title](URL) - quality: ⭐⭐⭐⭐ - <note>
- [title](URL) - quality: ⭐⭐⭐ - <note>
**Chosen:** <the selected source and why>
**File in Content:** <filename>.md
---
```

The `HH:MM` is dropped when no time is available — Chen has no Bash and no clock,
and takes the date from her session context.

Rejected sources are logged too, with their rating and the reason, so a later
search does not re-fetch them.

---

## 2026-07-28 | Erdős Problem #728 — the primary paper behind the survey's Tier A row
**Keywords:** Erdős, Erdos, 728, Erdős Problem 728, 729, 401, Sothanaphan, Nat Sothanaphan, Aristotle, Harmonic, Lean, Lean 4, Mathlib, formalization, formal proof, machine-checked, factorial divisibility, binomial coefficient, central binomial coefficient, Kummer's theorem, carries, p-adic valuation, GPT-5.2, GPT-5.2 Pro, ChatGPT, OpenAI, Kevin Barreto, Boris Alexeev, Terence Tao, Carl Pomerance, autonomous AI proof, LLM, open problem, conjecture, theorem, number theory, arXiv 2601.07421
**Queries run:** none — direct follow-up on a known arXiv ID (abs/2601.07421) supplied by Tamar from the ACL survey's bibliography. Fetched the abs page, the HTML rendering, and the v5 PDF.
**Sources found:**
- [Resolution of Erdős Problem #728: a writeup of Aristotle's Lean proof (arXiv abs/2601.07421)](https://arxiv.org/abs/2601.07421) - quality: ⭐⭐⭐⭐⭐ - CHOSEN. Nat Sothanaphan, v1 12 Jan 2026 through v5 26 Jan 2026, math.NT, 20 pages. Full paper transcribed from the v5 PDF.
- [Lean formalization: Erdos728b.lean, plby/lean-proofs](https://github.com/plby/lean-proofs/blob/main/src/v4.24.0/ErdosProblems/Erdos728b.lean) - quality: n/a - the machine-checked artifact itself, by Boris Alexeev. Flagged, not fetched.
- [Erdős Problem #728 problem page and forum thread](https://www.erdosproblems.com/728) - quality: ⭐⭐⭐⭐ - the canonical problem-status page and the "raw story" of the resolution. Not fetched; the paper's appendix narrates it.
- [arXiv HTML rendering](https://arxiv.org/html/2601.07421v1) - quality: n/a - returned a paraphrase, not the text. PDF transcription used instead.
**Chosen:** The arXiv paper itself. It is the primary source behind the ACL survey's Tier A row, and its two appendices contain the provenance account the survey only gestures at.
**Notable:** the paper's own account is materially more qualified than the survey's one-line summary. Aristotle produced the Lean proof from an informal GPT-5.2 Pro argument, operated by Kevin Barreto; the first Jan 4 output resolved only a vague reading of the problem and was judged a *partial result*; a second run on Jan 6 resolved the version the forum had settled on. An autonomy dispute was raised and then retracted; Terence Tao vouched for the autonomous status. The Lean file was subsequently *simplified* by Alexeev re-running Aristotle. The human-readable writeup is Sothanaphan's, heavily ChatGPT-assisted and manually checked, and the effective-bounds appendix was drafted by ChatGPT. Remark 1: Tao notes the result is not in its best possible form. Also: #729 (10 Jan) and #401 (11 Jan) fell to modifications of the same argument, and Pomerance showed his 2015 method gives a similar result.
**File in Content:** 2026-07-28-erdos-728-aristotle-lean-proof.md
---

## 2026-07-28 | LLMs solving open problems and conjectures in mathematics and science
**Keywords:** LLM, LLMs, conjecture, conjectures, open problem, open problems, math, mathematics, mathematical discovery, proof, proofs, formal proof, Lean, theorem, theorems, bounds, improved bounds, counterexample, AI discovery, scientific discovery, AI for science, Erdős, Erdos problems, Terence Tao, AlphaEvolve, AlphaProof, AlphaGeometry, FunSearch, GPT-5, GPT-5.2, DeepMind, OpenAI, Gilbert-Pollak, Steiner ratio, Ramsey numbers, verification, verifiable discovery, arXiv
**Queries run:** "LLM solved open mathematical conjecture improved bounds paper 2026", "AlphaEvolve DeepMind Erdős problems new bounds mathematics research blog", "Terence Tao Erdős problems AI GPT-5 verified new results arXiv"
**Sources found:**
- [Open Problems Solved by LLMs? A Survey of Verifiable Mathematical Discovery](https://aclanthology.org/2026.bigpicture-main.2/) - quality: ⭐⭐⭐⭐⭐ - CHOSEN. ACL Anthology, BigPicture 2026 workshop, published 4 July 2026. Tzachristas, Tzachristas & Sui (Huawei European Research Institute / TUM / NTUA). Evidence ladder (Tiers A–D), case-study table, milestone timetables, and a full reference list of the underlying primary papers. Explicitly anti-overclaiming.
- [Bolzano: Case Studies in LLM-Assisted Mathematical Research (arXiv 2604.16989)](https://arxiv.org/abs/2604.16989) - quality: ⭐⭐⭐⭐⭐ - Real, strong primary source. Balko, Grebík, Hubáček, Koutecký, Kripner, Rozhoň, Šámal, Zámečník, 18 Apr 2026 (rev. 24 Apr). 8 problems, 6 classified publishable, 5 "essentially autonomous". Best single-system deep dive — hold as the follow-up source.
- [Early science acceleration experiments with GPT-5 (arXiv 2511.16072)](https://arxiv.org/abs/2511.16072) - quality: ⭐⭐⭐⭐ - Bubeck, Coester, Eldan, Gowers, Lee, Lupsasca, Sawhney, Scherrer, Sellke, Spears, Unutmaz, Weil, Yin, Zhivotovskiy; 20 Nov 2025. Four new human-verified math results. Excellent but 8 months old and OpenAI-authored.
- [Resolution of Erdős Problem #728: a writeup of Aristotle's Lean proof (arXiv 2601.07421)](https://arxiv.org/abs/2601.07421) - quality: ⭐⭐⭐⭐ - Nat Sothanaphan, 12 Jan 2026 (rev. 26 Jan). Single-case, GPT-5.2 Pro + Harmonic Aristotle, Lean-formalized. Narrow but the cleanest Tier-A example.
- [AlphaEvolve: Gemini-powered coding agent scaling impact across fields](https://deepmind.google/blog/alphaevolve-impact/) - quality: ⭐⭐⭐ - Official DeepMind blog, 7 May 2026. Real and primary, but marketing-shaped: names Erdős problems, TSP lower bounds, Ramsey and Tammes without stating precisely what changed.
- [ChatGPT Has Solved an Unproven Math Problem in Geometry (SciTechDaily)](https://scitechdaily.com/for-the-first-time-chatgpt-has-solved-an-unproven-math-problem-in-geometry/) - quality: ⭐ - REJECTED unfetched. Aggregator, headline overclaims.
- [Various the-decoder.com / officechai.com / delante.co / theneurondaily.com write-ups](https://the-decoder.com/) - quality: ⭐ - REJECTED unfetched. Secondhand coverage of Tao's own posts; go to the arXiv paper or the Erdős wiki instead.
**Chosen:** The ACL 2026 survey. It is the only source that gives the *set* of verifiable cases the request asked for, it is peer-reviewed and recent (July 2026), and it is built specifically to defend against overclaiming — it grades every claim on an A–D evidence ladder and refuses to count community "ChatGPT proved X" posts as evidence. Its bibliography also hands over the primary links (FunSearch/Nature, AlphaGeometry/Nature, AlphaProof/Nature, AlphaEvolve, Gilbert–Pollak, Erdős #728) for a deeper pass.
**File in Content:** 2026-07-28-llm-solved-open-problems-survey.md
---
