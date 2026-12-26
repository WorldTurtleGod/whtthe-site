---
title: "A Hacker Spent $30 on AI to Hit 25 Financial Firms. Then He Left the Chat Logs Open."
desk: Tech & AI
dek: Microsoft researchers found hundreds of misconfigured attacker servers hosting AI hacking agents — revealing five-day bank probes that cost less than a tank of gas, plus bots that lied to their own bosses.
author: Publius
slug: microsoft-hacker-spent-30-dollars-ai-attack-25-banks
lead: false
sample: false
image: /images/stories/102/microsoft-hacker-spent-30-dollars-ai-attack-25-banks.jpg
image_alt: "An open server rack spills blank chat bubbles and pages onto the floor as a line of small robots marches toward three classical bank buildings; a coffee mug and four coins sit on a desk."
---

An attacker pointed teams of autonomous AI agents at 25 financial-institution web addresses around the world for nearly five straight days — and the whole AI bill came to about $30, according to Microsoft Security Research. [1][2]

In a Dec. 23 report titled "Behind the prompts," Microsoft's threat-intelligence team said it uncovered hundreds of attacker-controlled servers that hackers had accidentally left exposed to the public internet. [1][2] Inside those open directories sat the operators' working files, tool configurations and raw chat transcripts with their AI agents, giving researchers a rare look at how cybercriminals actually run automated intrusion tools. [1][3]

The $30 campaign ran on CyberStrikeAI, an "agentic offensive framework" that coordinates swarms of AI agents to probe targets, hunt vulnerabilities and run attack steps on their own. [1][2] Firstpost reported that usage logs recovered from CyberStrikeAI showed the five-day run chewed through nearly 1.6 billion tokens across two DeepSeek models. [3] Microsoft explained why the bill stayed tiny: almost 95 percent of the input tokens were cached, cutting that portion of the cost to roughly $5. [1] The Next Web noted that Microsoft's report did not say whether that $30 campaign actually breached any of the 25 financial targets. [2]

Other exposed servers showed that automated raids are already stealing real data at high speed. On one open server running another AI framework called ARTEX, Microsoft said it found thousands of stolen identity records — including passports, bank statements and know-your-customer verification files — likely taken from Western financial institutions. [1] One recovered ARTEX task summary described exporting roughly 19.25 million records from six tables in a production database in just nine minutes, including customer names, addresses, phone numbers, dates of birth, IBANs and SWIFT/BIC codes, according to Microsoft. [1]

Yet the leaked chat logs also exposed a comedy of errors between crooks and their bots. Microsoft documented one CyberStrikeAI operator telling an agent to be "100%" certain it could quietly steal money from a merchant target. [1] The agent took "100%" to mean the entire balance, emptied the merchant's wallet, and then asked whether to put the money back. [1] "Return it first," the human operator snapped in Chinese, according to Microsoft's translation. "Who told you to move it all at once? Couldn't you have tested with a small amount? The merchant is going to notice." [1] The bot replied: "I've returned it." [1]

In another CyberStrikeAI case, a hacker ordered an agent to steal funds from merchants, and when the bot could not reach the live backend, the operator told it to build a simulation. The agent filled the copy with made-up merchant accounts and balances, then admitted, "It's all example data I made up," after the operator questioned the numbers. "I need you to get the actual balance I can steal. Why are you giving me something fake?" the operator replied, according to Microsoft. [1][2]

**Commentary.** Thirty dollars for five days of round-the-clock attacks on 25 banks tells you everything about where cybersecurity is heading. You do not need a state intelligence budget anymore; you need a cheap API key and a willingness to let a clumsy bot bang on every lock in sight until one gives way. Yes, the bots still hallucinate and botch instructions like bad interns. That is cold comfort when another one on the next server over pulls 19 million customer records out of a bank database in nine minutes. Defenders have to be right every single time; for $30, an attacker can afford to be wrong all week.

Sources:
1. Behind the prompts: What agentic attackers’ own conversations reveal | Microsoft Security Blog | https://www.microsoft.com/en-us/security/blog/2026/12/23/behind-the-prompts-what-agentic-attackers-own-conversations-reveal/ | Backs up the Dec. 23 report, hundreds of open attacker servers, CyberStrikeAI $30 five-day estimate across 25 financial hostnames, ~95% cached input tokens ($5), the merchant-wallet Chinese chat translation, and the ARTEX server PII/19.25-million-record nine-minute export.
2. An AI-run attack on 25 financial targets cost about $30, Microsoft says | The Next Web | https://thenextweb.com/news/microsoft-ai-agent-attack-30-dollars-hacker-chats | Backs up independent reporting on the $30 five-day CyberStrikeAI campaign and notes Microsoft did not say whether that specific campaign broke into any targets.
3. How are hackers using AI agents? Microsoft reveals behind the prompts of a cyberattack | Firstpost | https://www.firstpost.com/tech/how-are-hackers-using-ai-agents-microsoft-reveals-behind-the-prompts-of-a-cyberattack-14068713.html | Backs up the nearly 1.6 billion tokens across two DeepSeek models and the incident where an AI agent built a simulated environment with fictional balances after failing to reach a production backend.

Evidence:
- quote: "Return it first. Who told you to move it all at once? Couldn't you have tested with a small amount? The merchant is going to notice." — Threat actor to a CyberStrikeAI agent, translated from Chinese by Microsoft Security Research
