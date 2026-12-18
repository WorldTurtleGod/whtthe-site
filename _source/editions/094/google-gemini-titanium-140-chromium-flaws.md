---
title: "Google's New Cyber AI Found 140 Unknown Bugs in Chrome. Five Outsiders Found 100 More in Two Days."
desk: Tech & AI
dek: Google DeepMind unveiled Gemini Titanium, a specialized cybersecurity model built with Wiz and locked behind a vetted access tier. Early tests show automated bug-hunting is moving faster than human teams can patch.
author: Publius
slug: google-gemini-titanium-140-chromium-flaws
lead: false
sample: false
image: /images/stories/094/google-gemini-titanium-140-chromium-flaws.jpg
image_alt: "A robotic arm lights up cracks across a gear machine while five researchers work at monitors by a vault door."
---

Google DeepMind has rolled out its most aggressive cybersecurity model yet, and the early bug count reads like a warning shot for every software shop on the internet. [1][2]

Unveiled Wednesday, Gemini Titanium is a specialized AI model trained to run autonomous penetration tests, hunt down software vulnerabilities, reverse-engineer malware and binaries, and test the security of other AI systems. [1][2][3] Google built and evaluated Titanium over three months alongside Wiz, the cloud-security company Google acquired, heise online reported. [2]

Google says it is already aiming Titanium at its own code. Chrome's security team plugged the model into CodeMender, Google's automated bug-finding and patching agent, and turned it loose on Chromium's sprawling multi-process C++ codebase. [1][3] According to Google, Titanium turned up five times as many verified vulnerabilities as competing models in its class—including 140 previously unknown flaws, some spanning multiple browser components that earlier models missed—and produced better patches than rival models in more than 97 percent of tested cases. [1][2][3]

The outside trial was just as startling. Google gave five external security researchers and research groups 48 hours of early access to Titanium; in those two days, they found and reported more than 100 previously unknown zero-day vulnerabilities in critical internet systems, according to Google, heise online and The New Stack. [1][2][3] Those bugs are currently going through coordinated disclosure so maintainers can patch them before details go public. [2][3]

On benchmarks, Google reported that Titanium scored 92.2 percent on SEC-bench Pro for vulnerability discovery and 63.5 percent on ExploitBench PLUS, which tests whether a model can exploit known flaws in Chrome's JavaScript engine. [2][3] On ExploitBench PLUS, Google compared Titanium's 63.5 percent against 40.4 percent for GPT-6.2 Astra, 36.5 percent for Claude Mythos 5.2, and 7.7 percent for Gemini 4 Neon. [2] Worth noting: heise online pointed out from Google's methodology paper that the models were run with safety filters turned off in different agent setups, and that OpenAI's newer GPT-6 Cyber and GPT-6.3 Astra models were left out of the comparison. [2]

Because a model that can find 100 zero-days in a weekend is equally dangerous in the wrong hands, Google is not releasing Titanium to the general public. Access is gated behind "Fairwind Beacon," a tighter, vetted tier inside Google's Fairwind cyber-defense program for approved partners. [1][2][3] Wiz is also wiring Titanium into its Red Agent tool, initially restricting launch partners to verified domains they own. [3]

**Commentary.** Automated bug-hunters that can chew through C++ browser engines and spit out 100 zero-days in 48 hours change the math of computer security overnight. Defenders clearly need tools like this, because attackers are already running autonomous AI scanners of their own. Just don't mistake a corporate vetting tier for a permanent lock on the door: every frontier capability in AI eventually leaks, gets cloned, or gets built by someone who doesn't care about "coordinated disclosure." The only real defense is patching faster and writing less fragile code in the first place.

Sources:
1. Advancing frontier cyber defense with Gemini Titanium | Google Blog | https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/ | Official announcement, Fairwind Beacon tier, CodeMender Chromium results (5x bugs, 140 unknown flaws, >97% patch quality)
2. Gemini Titanium: Google's new cyber AI finds 140 unknown Chromium flaws | heise online | https://www.heise.de/news/Gemini-Titanium-Googles-neue-Cyber-KI-findet-140-unbekannte-Chromium-Luecken-11564194.html | Wiz 3-month collaboration, malware reverse-engineering training, ExploitBench PLUS comparisons and methodology caveats (safety filters off, excluded OpenAI models), 100+ flaws in 48 hours
3. Google gave researchers 48 hours with Gemini Titanium — they found more than 100 zero-days | The New Stack | https://thenewstack.io/gemini-titanium-cybersecurity-model/ | 48-hour researcher test, SEC-bench Pro 92.2% score, Wiz Red Agent integration, Sundar Pichai quote

Evidence:
- stat: 140 previously unknown vulnerabilities found by Gemini Titanium via CodeMender in Chromium's C++ codebase (Google Blog, heise online, The New Stack)
- stat: 100+ zero-day vulnerabilities found by five external researchers/groups in 48 hours of early access (heise online, The New Stack)
