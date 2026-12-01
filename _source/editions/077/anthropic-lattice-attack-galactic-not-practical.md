---
image: /images/stories/077/anthropic-lattice-attack-galactic-not-practical.jpg
image_alt: "A scientist pointing at a crack in a giant lattice vault door, with an impossibly long staircase climbing into the stars beside it"
title: Anthropic's AI Found a Crack in Quantum-Proof Encryption. Using It Would Take More Computing Than Exists.
desk: Tech & AI
dek: After a weekend of rumors that AI had broken encryption, Anthropic published four papers on November 30. The headline result is a real theoretical attack on the math under two federal encryption standards — and outside cryptographers say it is nowhere near a practical threat. Anthropic briefed outside cryptographers and the U.S. government before going public.
author: Publius
slug: anthropic-lattice-attack-galactic-not-practical
lead: false
sample: false
---

The rumor was that AI had cracked encryption. The truth, published Monday, November 30, is narrower and stranger: an unreleased Anthropic model found a new way to attack the math behind America's next-generation encryption, and at the key sizes in use today the attack is so expensive it can't touch the real thing. [1][2][3]

**What Anthropic found.** Anthropic released four papers on lattice cryptography, the leading family of "post-quantum" systems meant to survive future quantum computers. [2][3] The main paper describes a quantum algorithm that runs in quasi-polynomial time against certain "module lattice" problems, including random instances of Module-LWE. [1][2] Those problems sit under ML-KEM and ML-DSA, the two standards the National Institute of Standards and Technology issued in 2024 for exchanging encryption keys and signing data. [3][4] Scientific American reported that Module-LWE dates to 2012, so the result challenges a 14-year-old assumption, at least in theory. [5]

**Why it isn't a break.** Anthropic's own abstract calls the algorithms "galactic" and says they "are not practical for the parameter sets of ML-KEM and ML-DSA." [1] The Cryptography Incident Review Group, 21 outside cryptographers, said that at today's key sizes the attack "requires vastly more computation than the best previously known attacks," which were already out of reach. [2][5] Even 2^1000 quantum operations would fall far short of what it needs for the smallest settings, the group wrote. [2] It also needs a large quantum computer nobody has. [2][4] "Based on what I know, there is no practical effect on any deployed (encryption) scheme," Vadim Lyubashevsky of IBM Research, a member of the group, told IBM's news site. [4]

The speedup is asymptotic. It means that if these standards were scaled up in a certain way, their quantum security would grow much more slowly than believed. [2] The group said it is "reasonable to expect that the attack will be improved," and the open question is whether improvements will ever reach real key sizes. [2] Anthropic said the result lowered its long-term confidence in structured lattices, while three other papers strengthened its confidence in unstructured lattices, CoinDesk reported. [3]

**How the rumor got loose.** Scientific American reported that the review group went viral Sunday when Steve Weis, an Anthropic employee, posted its website on X, then clarified the same day that the group is independent of the company. [5] CoinDesk reported weekend speculation that AI had cracked RSA or the signatures that protect cryptocurrencies. [3] Anthropic said Monday, "The results do not have practical, real-world consequences for today's security systems." [3]

**Who saw it first.** Anthropic shared drafts with outside cryptographers and the U.S. government before going public, CoinDesk reported. [3] The review group said Anthropic showed several members the results on November 16, two weeks before release. [2] Neither report says which agencies got a look.

**What the experts say to do.** Keep moving to post-quantum encryption, pick the highest security level you can, use hybrid systems that mix different math, and build so a scheme can be swapped quickly. [2][4] The group urged NIST to standardize more systems based on different designs, and asked AI labs to publish what they tried, what resisted, and how much effort they spent. [2][4] This is not Anthropic's first hit: Scientific American reported that a preview Claude model helped uncover an attack on HAWK, a signature scheme NIST had been considering, in July. [5]

**Commentary.** Two things deserve plain notice. A private company's AI now finds theoretical weaknesses in the math under the encryption standards Washington tells everyone to adopt, and the company briefed the government before the public. Disclosure to defenders is fine. But the public deserves to know which agencies got the head start and what they did with it, because the same government that certifies these standards also has every reason to want a way through them.

Sources:
1. Galactic quasi-polynomial quantum algorithms for integral and module lattices | Anthropic (paper) | https://raw.githubusercontent.com/anthropics/formal-math/main/lattices/papers/01-quasi-polynomial-quantum-algorithms.pdf | Primary: abstract, quasi-polynomial quantum algorithms, Module-LWE, "galactic," not practical for ML-KEM and ML-DSA parameter sets
2. Initial Assessment of Anthropic's Findings on Lattice Cryptography | Cryptography Incident Review Group | https://cirg.org/statements/1/ | Nov. 16 preview, structured vs. unstructured lattices, "vastly more computation," 2^1000 footnote, asymptotic significance, expectation of improvement, recommendations to users, NIST and AI labs
3. Anthropic's AI finds new way to attack encryption but poses no 'real-world' consequences | CoinDesk | https://www.coindesk.com/tech/2026/11/30/anthropic-s-ai-finds-new-way-to-attack-encryption-but-poses-no-real-world-consequences | Anthropic's X statement, unreleased Claude models, drafts shared with cryptographers and U.S. government, weekend RSA and crypto rumors, reduced confidence in structured lattices, three other papers
4. Claude helps probe the math behind quantum-safe security | IBM Think | https://www.ibm.com/think/news/anthropic-claude-math-behind-quantum-safe-security | NIST issued ML-KEM and ML-DSA in 2024, what each does, Lyubashevsky quote, recommendations (note: Lyubashevsky is an IBM researcher and review-group member)
5. AI has found a crack in our defenses against quantum computers | Scientific American | https://www.scientificamerican.com/article/anthropic-ai-challenges-the-math-behind-quantum-safe-encryption/ | 21-member group, 2012 origin of Module-LWE and 14-year-old problem, Steve Weis post and clarification, "galactic" explanation, July HAWK attack

Evidence:
- quote: "The algorithms are galactic: the bounds on their running times are asymptotic, and the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA." — Anthropic paper abstract, November 2026
- quote: "The results do not have practical, real-world consequences for today's security systems." — Anthropic, post on X, Nov. 30, 2026, via CoinDesk
- quote: "Based on what I know, there is no practical effect on any deployed (encryption) scheme." — Vadim Lyubashevsky, IBM Research, to IBM Think, Nov. 30, 2026
- quote: "It is reasonable to expect that the attack will be improved in the near future." — Cryptography Incident Review Group, Nov. 30, 2026
