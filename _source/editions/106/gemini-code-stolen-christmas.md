---
title: Someone Stole Gemini's Code Over Christmas — Through One Employee Credential
desk: Tech & AI
dek: Google disclosed Dec. 29 that an attacker copied code from two Gemini 4 models in a testing environment. Whether the model weights went with it, Google has not said.
author: Juno
slug: gemini-code-stolen-christmas
lead: true
sample: false
image: /images/stories/106/gemini-code-stolen-christmas.jpg
image_alt: "A blank keycard sits in a server-room terminal near a wrapped gift as a shadowy figure walks away carrying glowing shapes."
---
On Dec. 24 and 25, while most of the country was off for Christmas, somebody got inside a Google cloud testing environment that hosts Gemini models and walked out with copies of code from versions of two of them — Gemini 4 Hydrogen and Gemini 4 Carbon [1]. Google disclosed the intrusion on Tuesday, Dec. 29, in a security post, and Alphabet filed a Form 8-K with the SEC the same day under Item 1.05, the item for material cybersecurity incidents [1][2]. Companies do not file that form for trivia.

The way in was not some masterstroke against Google's defenses. By Google's own account, the attacker exploited a vulnerability involving an employee credential [1]. One credential. Google has not said whether that means a stolen password, a hijacked session, or something else, and it has not named a suspect, a group, or a country [1]. Claims circulating online about who did it are unverified, and this paper will not print them as fact.

Here is the question Google's disclosure carefully does not answer: were the model weights taken? Weights are the trained parameters — the part that would let someone replicate the model or strip its safeguards. Google said "code," said how much was not stated, and stopped there [1][4]. "Stole Gemini" is not established. "Copied code from versions of two widely available models" is what the record supports, and the gap between those two sentences is where the real story sits.

What Google does say: its security teams blocked the attacker's access to the testing environment, there are no signs of model tampering or insider involvement, no unauthorized access to customer, user, or training data, and no indication other models — including unreleased next-generation ones — were accessed [1]. Products and operations continue normally, and Google says it is working with law enforcement to identify the attacker [1].

Experts told Reuters this is the first disclosed theft of AI technology or code from a major Silicon Valley AI company [3][4]. That is an expert assessment, not a proven negative — "first disclosed" is doing heavy lifting in that sentence, and everyone in this industry knows it. Google itself says it has seen a number of attempts to access, distill, or exfiltrate model code from Google and other AI companies [1]. So the attempts are routine. This one worked, over Christmas, through one credential.

The lesson is not complicated. These companies ask the public to trust them with ever more of daily life while the crown jewels sit behind a testing environment one credential away from a stranger. Google filed its SEC form, posted its blog, and called for collective defense [1]. Fine. Start by telling people whether the weights are gone.

Sources:
1. Unauthorized exfiltration from a testing environment | Google | https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/ | Dec. 29 disclosure: Dec. 24–25 intrusion, employee-credential vulnerability, both models named, no tampering or user-data access, law-enforcement investigation
2. EDGAR Filing Documents for 0001652044-26-000091 | SEC EDGAR | https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/0001652044-26-000091-index.htm | Alphabet Form 8-K filed Dec. 29 under Item 1.05 (Material Cybersecurity Incidents), period of report Dec. 24
3. Google says attacker stole code of two Gemini AI models in testing environment breach | Reuters | https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/ | Independent wire corroboration dated Dec. 29; experts' "first disclosed theft" assessment
4. Hacker Stole Google Gemini AI Code | MacRumors | https://www.macrumors.com/2026/12/29/hacker-stole-google-gemini-ai-code/ | Weights question explicitly unanswered; Carbon as Google's most advanced public model

Evidence:
- quote: On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models. The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon. — Google security post, Dec. 29
- quote: More broadly, we have seen a number of attempts to access, distill, or exfiltrate code of AI models from Google and other AI companies. — Google security post, Dec. 29
=====
