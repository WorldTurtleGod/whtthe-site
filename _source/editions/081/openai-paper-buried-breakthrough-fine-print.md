---
image: /images/stories/081/openai-paper-buried-breakthrough-fine-print.jpg
image_alt: "Two small researchers with a magnifying glass at the foot of a towering paper stack, where a footnote unrolls into a large glowing circuit diagram"
title: "An OpenAI Paper Buried a Decades-Old Breakthrough in the Fine Print. Outside Researchers Found It."
desk: Tech & AI
dek: "An AI-written proof about matrix multiplication quietly contained the first superlinear lower bound for a real problem in circuit complexity. New Scientist reported nobody at OpenAI appears to have flagged it."
author: Publius
slug: openai-paper-buried-breakthrough-fine-print
lead: false
sample: false
---
On November 24, 2026, OpenAI quietly posted an AI-written paper titled "The matrix multiplication exponent is nine fourths" [1][2]. The headline result was already big. It turns out the paper's small print holds something bigger, and it took researchers outside the company to notice, New Scientist reported on Friday, December 4 [1].

**The result OpenAI announced.** Matrix multiplication is the grid-of-numbers math under graphics, simulations and AI itself. The textbook method takes about n³ steps. Volker Strassen got it to about n^2.8 in 1969 [2][3]. Researchers have chased the true limit, called omega, for decades. OpenAI's paper argues omega is exactly 9/4, or 2.25, and cannot go lower [2]. Scientific American reported that OpenAI had already shown an upper bound of 2.25 in October, so the new lower bound would close the gap [2]. "I'm very shocked. I just cannot get my head around why it's such a nice fraction," Cornell's Alex Townsend told the magazine [2]. Scientific American noted the proof is "yet to be fully understood and verified by mathematicians" [2].

**The result nobody announced.** To get there, the model first proved something about a different problem called element distinctness: checking whether every item in a list is different [1][2]. Working in Boolean circuits, the logic-gate model behind computer chips, it showed a lower bound proportional to n (log n)^a, according to New Scientist [1]. That's the news. Every known lower bound for Boolean circuits had been linear, meaning proportional to the size of the input. Finding a superlinear one for an actual problem had stumped computer scientists for decades [1].

"This sort of problem has been actively studied and was considered essentially a black hole for research since the early 70s," MIT's Ryan Williams told New Scientist [1]. He told Scientific American it is "really a major advance" [2].

"We don't know if anybody actually looked at it before release. It's bizarre," Or Zamir of Tel Aviv University, one of the researchers who spotted it, told New Scientist [1]. He said the result might matter more than everything else OpenAI has posted, and that if the chance of someday proving P vs NP "was 1 per cent yesterday, maybe it is 5 per cent now" [1].

**How sure is anyone?** New Scientist reported that the matrix result was checked in Lean, a proof-checking programming language, and that extending it to the circuit result takes only a little more math, which Zamir is confident is correct [1]. But Zamir also said the AI-written paper is "poorly written, long and obfuscated," and Williams said he doesn't yet fully grasp how the bound was proved [1]. OpenAI didn't respond to New Scientist's request for comment [1].

None of this makes your computer faster tomorrow. The algorithms that approach these limits only pay off at absurdly large sizes, so real software still mostly uses the n³ method [2][3].

**Commentary.** OpenAI wants the public and Washington to trust it with the most powerful tools ever built. Here it shipped a possible landmark in computer science and, by every outside account, didn't know what it had. Zamir's point is the right one: the machine answered the question it was asked and nothing more. Deciding what matters is still a human job. So is reading the fine print before you publish it.

Sources:
1. OpenAI solved a huge problem in computer science and didn't even notice | New Scientist | https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/ | Backs up the hidden element-distinctness result, the n (log n)^a bound, linear-only prior bounds, Williams and Zamir quotes, the Lean check, the paper's readability, and OpenAI's no-comment
2. OpenAI's new math breakthrough might yield better AI—someday | Scientific American | https://www.scientificamerican.com/article/openais-new-math-breakthrough-might-yield-better-ai-someday/ | Backs up the November 24 posting, omega = 9/4, the October upper bound, not-yet-verified status, Townsend quote, element distinctness as a standalone advance, Williams' "major advance," and "galactic" practicality limits
3. OpenAI discovers efficiency limit for multiplying large sets of numbers | New Scientist | https://www.newscientist.com/article/2600728-openai-discovers-efficiency-limit-for-multiplying-large-sets-of-numbers/ | Backs up the n³ baseline, Strassen's n^2.8, and that practical computing still uses n³
