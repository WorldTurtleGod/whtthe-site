---
title: "OpenAI's Machine Says It Proved the Riemann Hypothesis. The Proof Checkers Agree. No Number Theorist Has Signed Off Yet."
desk: Tech & AI
dek: Two outside mathematicians ran OpenAI's formal proofs through every checker they had, and the Riemann proof passed. That settles that the computer code is valid. It does not settle whether the code says what the 145-page paper claims, and one professor calls the math "very, very weird."
author: Publius
slug: openai-riemann-abc-proofs-checked
lead: false
sample: false
image: /images/stories/089/openai-riemann-abc-proofs-checked.jpg
image_alt: "A scroll of geometric marks flows from a machine as checker figures stamp it and a mathematician squints with a lens."
---
OpenAI on Saturday, December 12, posted twelve new manuscripts to its public openai/math repository, dated December 11 and written by an unreleased internal model [1][2]. Two of them claim to settle some of the hardest open problems in mathematics: the extended Riemann hypothesis for Dedekind zeta functions, which contains the original Riemann hypothesis as a special case, and the abc conjecture about how prime factors behave when two whole numbers add up to a third [2][3].

Each claim came with a formal proof written in Lean, a programming language in which a proof either checks mechanically or it doesn't [1][3]. Within hours, people outside OpenAI ran those files.

**What passed.** Andrew Sutherland of MIT built OpenAI's Riemann proof in a sandbox with no network access on a 192-core machine and ran it through every check on his list; his page, last updated 21:00 UTC Saturday, reads "all pass" [4]. Michael Rubinstein of the University of Waterloo ran his own check separately and reported "every check passed": 1,083 files compiled with no errors, the theorems rest only on Lean's three standard axioms, and five independent checkers accepted the exported proof [5]. Both used Claude Code to run the checks [4][5]. The tech outlet sysnote noted the two runs landed on the same count, 820,536 declarations, which suggests they checked the same proof [6].

**What didn't.** For abc, three of four of OpenAI's formal challenges passed Sutherland's checks; the fourth, a supporting result called MinimalFourTermException, was rejected by the Comparator tool OpenAI itself ships, because of a mismatch in an auxiliary piece of the proof rather than the statement, according to sysnote's account of his logs [6]. Sysnote also reported that OpenAI's explicit abc bound is a tower of numbers with 9.6 million near the top [6].

**The catch.** Both checkers say plainly what they did not test. "The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks," Sutherland's page says [4]. Rubinstein's says the same: the checks show the Lean statements follow from Lean's axioms, and confirming they say what the Riemann hypothesis says is "a separate matter" [5]. As of early Sunday, sysnote found no published reading of the 145-page manuscript by a number theorist [6].

Abhishek Saha, a math professor, wrote on X that the Riemann paper "reads like a psychedelic dream conjured up by a superhuman AI, bearing little resemblance to recognisable human mathematics," The Decoder reported; it leans on two more AI-written papers of over 200 and over 100 pages [3]. "Yes, it is very, very weird," Saha wrote [3].

**The race.** OpenAI's own release notes acknowledge that on December 7, Levent Alpöge announced he and a colleague had used Anthropic's Claude to get results on the same problems [2]. The Decoder reported that after Alpöge's Riemann proof was formally verified in November, the Clay Mathematics Institute said formal correctness alone wasn't enough and called for thorough human understanding and an unhurried review [3].

OpenAI is not claiming perfection. Its repository calls the manuscripts "raw research data, rather than polished academic papers," and warns "some of the unformalized results could have issues" [1]. Its history file records three earlier manuscripts withdrawn after a sign error broke the argument [2]. The README says each result took on average three hours of ChatGPT Pro thinking compute, out of roughly 4,000 problems posed [1].

**Commentary.** Credit OpenAI for posting everything in public, free, where anyone with a big enough computer can check it, and credit Sutherland and Rubinstein for checking it within a day and publishing their logs. That is how trust should be earned: show your work. But a theorem nobody can read is a strange kind of knowledge. The founders built a republic on the idea that citizens could understand the rules they lived under. Mathematics has worked the same way for 2,000 years. A machine check tells you the formal statement follows; it doesn't yet tell any person why, or confirm that statement is the one the paper claims. Until a human can say why, call it what it is: a very strong claim.

Sources:
1. openai/math repository README | OpenAI (GitHub) | https://github.com/openai/math | Primary: unnamed internal model; "raw research data"; "could have issues"; three hours of compute per result; ~4,000 problems
2. Release history | OpenAI (GitHub) | https://github.com/openai/math/blob/main/history.md | Primary: twelve new manuscripts; families 383 (abc) and 384 (ERH); Alpöge Dec. 7 note; earlier withdrawals over a sign error
3. Math professor calls OpenAI's new extended Riemann hypothesis proof "a psychedelic dream conjured up by a superhuman AI" | The Decoder | https://the-decoder.com/math-professor-calls-openais-new-extended-riemann-hypothesis-proof-a-psychedelic-dream-conjured-up-by-a-superhuman-ai/ | Saha quotes; supporting 200- and 100-page papers; Clay Institute call for human review
4. The extended Riemann hypothesis: verification status | Andrew Sutherland, MIT | https://math.mit.edu/~drew/erh/ | Independent check: all pass; sandbox, 192 cores, Claude Code; statements-vs-papers caveat
5. OpenAI's proof of the Extended Riemann Hypothesis | Michael Rubinstein, University of Waterloo | https://www.math.uwaterloo.ca/~mrubinst/openai_erh/ | Independent check: every check passed; 1,083 files; 145-page manuscript; five checkers; "separate matter" caveat
6. OpenAI's ERH and abc Lean proofs pass outside checks by Sutherland and Rubinstein; one abc challenge fails Comparator | sysnote | https://sysnote.net/news/openai-s-erh-and-abc-lean-proofs-pass-outside-checks-by-sutherland-and-rubinstei | 820,536 declarations in both runs; abc 3 of 4 pass, MinimalFourTermException rejected; 9.6 million tower; no number theorist reading found

Evidence:
- quote: The statements checked are those in OpenAI's challenge files; whether they say what the papers claim is a separate question, not settled by these checks. — Andrew Sutherland, MIT verification page
- quote: Yes, it is very, very weird. — Abhishek Saha on X, via The Decoder
- quote: these manuscripts are best understood as a form of raw research data, rather than polished academic papers — OpenAI repository README
