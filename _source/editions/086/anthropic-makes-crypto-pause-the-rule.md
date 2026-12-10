---
title: "Federal Agencies Hit the Alarm on AI Crypto Research. Anthropic Wrote the Ban Into Its Terms."
desk: Tech & AI
dek: "Anthropic now bans using Claude to find new ways to break widely used encryption, for every customer, including its vetted security researchers. The company's notice doesn't name the government pressure that framed the week."
author: Publius
slug: anthropic-makes-crypto-pause-the-rule
lead: false
sample: false
image: /images/stories/086/anthropic-makes-crypto-pause-the-rule.jpg
image_alt: "A researcher reaches for chalk at a chalkboard of abstract geometry clamped by a padlock; a gray-barred scroll on the desk."
---

Anthropic changed the rules for its Claude models on Tuesday, December 8. Its usage policy now prohibits "using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on." [1]

The company said the new safeguards are live on Claude Opus 5.5, Fable 5.2 and Mythos 5.2, and cover research aimed at "attacks on today's standard algorithms, their post-quantum replacements, or the design of secure communication protocols." [1] They apply to all customers, including members of Anthropic's Cyber Verification Program [1][2]. TechCrunch described that program as the vetted group of security professionals who normally get looser access to the models for security research [2]. Anthropic said it expects the change to affect less than 0.006 percent of Opus sessions [1].

What's still allowed, according to Anthropic: adding encryption to an app, building non-cryptographic quantum algorithms, and finding and fixing bugs in cryptography code, such as outdated cipher suites or weak random seeds [1][3]. The company admits the filter will catch some legitimate work. It said the safeguards "may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory." [1]

The notice gives no outside reason for the change beyond "the accelerating mathematical capabilities of advanced models." [1] It does not name the National Security Agency or any other federal agency. The reporting around it does. TechCrunch laid out the week before the policy change: an NSA warning on December 2 urging companies to adopt post-quantum algorithms, a statement from tech companies backing that advice a day later, and a December 5 joint statement from Anthropic and OpenAI saying research with their models had "set off alarm bells at federal agencies" [2]. TechCrunch also reported that The New York Times said both companies had found a weakness in elliptic curve cryptography, the public-key math behind a wide range of services, with Anthropic finding it first in October and OpenAI reproducing it the next month [2]. The Verge reported that the labs said the flaws do not pose an "immediate threat to the public." [4]

Computerworld reported the same policy text and noted a dedicated "Do Not Develop Cryptographic Attacks" section that still allows teaching published work, implementing cryptography and designing new schemes when those activities are not used for the banned purposes [3].

So the sequence is this. Federal agencies got alarmed by lab research. The labs said so in public. One lab has now written a stop into the terms every customer agrees to, with no public rule, no vote and no notice and comment.

**Commentary.** Anthropic is a private company and can sell whatever service it wants on whatever terms it wants. That isn't the issue. The issue is the government getting by pressure what it could never get by law. In the 1990s, the government required mathematician Daniel Bernstein to get a license before publishing his own encryption work, and he sued on First Amendment grounds [5]. Today nobody needs a license regime. Agencies raise alarms, companies freeze research, and one of them turns the freeze into a usage ban. Math is not a weapon any agency owns, and adversaries won't honor an American terms-of-service clause. If Washington believes this research must be restricted, Congress should write that law in public and defend it in court.

Sources:
1. Updates to our Usage Policy and cyber safeguards for cryptanalysis | Anthropic (Claude changelog) | https://claude.com/changelog/cyber-safeguards-cryptanalysis | Primary: policy wording, models covered, 0.006% figure, all customers incl. Cyber Verification Program, allowed work, false-positive admission, stated rationale; no agency named
2. Anthropic bans use of Claude to research vulnerabilities in widely used encryption | TechCrunch | https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/ | Cyber Verification Program description; Dec. 2-5 timeline; joint statement "alarm bells"; NYT report on elliptic curve weakness and October/November timing
3. Anthropic updates usage policy to ban breaking of cryptography | Computerworld | https://www.computerworld.com/article/4258157/anthropic-updates-usage-policy-to-ban-breaking-of-cryptography.html | Independent confirmation; "Do Not Develop Cryptographic Attacks" section; allowed teaching/implementation carve-outs
4. Anthropic blocks Claude from cybersecurity research that could crack encryption | The Verge | https://www.theverge.com/ai-artificial-intelligence/1052360/anthropic-claude-cryptography-encryption-research | Labs said flaws not an "immediate threat to the public"
5. Bernstein v. US Department of Justice | Electronic Frontier Foundation | https://www.eff.org/cases/bernstein-v-us-dept-justice | Government license requirement to publish encryption work; First Amendment suit
