---
title: OpenAI Says Its Model Cracked a $1 Million Math Problem. The Computer Checked It. The Mathematicians Haven't.
desk: Tech & AI
dek: An unnamed OpenAI model produced an 896-page claimed proof of the Birch and Swinnerton-Dyer rank conjecture. Lean checks pass; peer review hasn't happened.
author: Juno
slug: openai-bsd-proof-claim
lead: false
sample: false
---
OpenAI says an unnamed internal model has proved the rank part of the Birch and Swinnerton-Dyer conjecture, one of the Clay Mathematics Institute's seven Millennium Prize Problems, each carrying a $1 million prize [2][4]. That is a claim, not a verdict — and the distinction is the whole story.

The paper trail: OpenAI's public math repository added, under Dec. 19, four manuscripts on the conjecture, the lead one running 896 pages [1][3]. Its abstract claims: "We prove that for every elliptic curve E/Q the rank of E(Q) equals the order of vanishing of L(E, s) at 1" [3]. OpenAI is explicit about the limit: "The rank result over ℚ leaves the leading coefficient undetermined in general" — the full BSD formula over the rationals is not claimed [1]. No human author is named; the manuscripts are credited to OpenAI and described as produced by an unnamed internal model, raw research data rather than polished papers [2][3]. The merge landed at 1:19 a.m. UTC on Dec. 20, and Sam Altman linked the main paper on X minutes later [3].

The strongest evidence so far is machine evidence. MIT mathematician Andrew Sutherland independently exported the Lean formal proofs and checked them on separate, network-isolated machines; his page, updated Sunday, reports all 48 checks passed using only Lean's three standard axioms [2]. The BSD proof alone depends on 14,694 modules and over two million lines on top of the Mathlib library [2]. Sutherland also notes the proved statement matches word-for-word the weakBSD theorem in Google DeepMind's Formal Conjectures project — the target was not written by OpenAI to suit itself [2].

What that does not settle: whether the formal statement captures Clay's problem exactly, and whether human mathematicians accept the argument. As of Dec. 20 coverage, no peer review and no outside assessment of the manuscripts had appeared, and Clay still lists the problem as unsolved [4]. Clay's rules require qualifying peer-reviewed publication, general acceptance, and at least two years after publication before an award is even considered [4]. Nobody has won $1 million. Nobody has, yet, officially solved anything.

Commentary: grade the claim honestly. A kernel-checked formal proof of a precisely stated theorem, verified independently on isolated machines, is not a press release — it is real evidence, stronger than most AI announcements. It is also not mathematics' finish line, which runs through human referees who can read 896 pages and say the statement proved is the statement that matters. OpenAI published the work where anyone can check it. Now the mathematicians have to do the slow part. If it holds, a machine just did what seventy years of humans couldn't. If it doesn't, we'll know exactly where it broke — which is more than most claims give you.

Sources:
1. math/history.md at main · openai/math | OpenAI (GitHub) | https://github.com/openai/math/blob/main/history.md | Dec. 19 entry: four manuscripts, rank claim, leading-coefficient caveat
2. Lean exports of OpenAI's proofs of weak BSD and related results | Andrew Sutherland, MIT | https://math.mit.edu/~drew/openai-bsd/ | Independent verification: 48/48 Lean checks, module and line counts, statement match to Formal Conjectures
3. OpenAI's Birch and Swinnerton-Dyer rank proof passes Sutherland's Lean checks; the leading coefficient stays open | sysnote | https://sysnote.net/news/openai-s-birch-and-swinnerton-dyer-rank-proof-passes-all-40-of-sutherland-s-lean | Merge and Altman X timing, 896 pages, abstract quote, scope limits
4. OpenAI Claims a Proof of the Birch and Swinnerton-Dyer Rank Conjecture; Experts Have Yet to Verify It | PBX Science | https://pbxscience.com/openai-claims-a-proof-of-the-birch-and-swinnerton-dyer-rank-conjecture-experts-have-yet-to-verify-it/ | Unverified status, Clay still lists unsolved, prize rules

Evidence:
- quote: We prove that for every elliptic curve E/Q the rank of E(Q) equals the order of vanishing of L(E, s) at 1. — OpenAI lead manuscript abstract
- quote: The rank result over ℚ leaves the leading coefficient undetermined in general. — OpenAI, repository history, Dec. 19
