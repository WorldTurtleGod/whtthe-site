---
title: AI-Run Hackers Backdoored 81 Government Servers in 13 Hours. Two Top Cyber Jobs Sit Empty.
desk: Tech & AI
dek: A British security firm says a Chinese-speaking crew using the ARTEX attack framework planted web shells on federal, court, state and city servers a day after Microsoft shipped the fix. Microsoft says it has seen ARTEX in many of the same attacks.
author: Publius
slug: ai-hackers-81-government-servers-13-hours
lead: false
sample: false
image: /images/stories/088/ai-hackers-81-government-servers-13-hours.jpg
image_alt: "Arrow cursors swarm along a data hall of server racks with open hatches; two empty chairs sit at a far desk."
---
A hacking crew that security researchers describe as Chinese-speaking used an AI attack framework to plant working backdoors on 81 U.S. government servers in under 13 hours this week, according to research published Friday, December 11, by Infrawatch, a U.K. cybersecurity firm [1]. CNN reported the findings the same day [2].

Infrawatch says the victims include seven federal agencies — six inside three Cabinet departments, three of them with national security responsibilities — three federal courts including a U.S. Circuit Court, 10 state agencies and 45 cities, counties and towns across 24 states [1]. On 31 of the 81 servers, the firm says, the attacker recorded full system-level control [1]. Infrawatch did not name the agencies, and CNN said it could not immediately determine what the hackers did with their access [2].

The door was a flaw in Microsoft's ASP.NET on older .NET Framework versions running on IIS web servers, tracked as CVE-2026-142748 and nicknamed "NemesIIS" [1][3]. It lets an attacker run code on a server without logging in, by sending one crafted web request [3]. Microsoft released the patch December 8 [4]. CISA added the flaw to its Known Exploited Vulnerabilities catalog December 9 and told organizations to patch "immediately" [3].

The timeline is the story. Infrawatch's sensors logged the first exploit attempt at 07:28 UTC on December 9 — 11:28 p.m. Pacific on December 8 — and the attacker's own first record, six hours later, already showed a working backdoor [1]. By 02:09 UTC on December 10, the register listed working web shells on all 81 servers [1].

Infrawatch says it knows this because the attacker left its staging server's working folder publicly readable, exposing its own register of backdoors and access keys [1]. The logs show the agent ran 928 numbered tasks in under 13 hours — more than one a minute — with exploit code customized by a large language model inside the framework [1]. The firm assesses the crew "almost certainly" used ARTEX or a fork of it [1]. Attempts on at least 1,386 U.S. military servers all failed [1].

Infrawatch's account does not stand alone. Microsoft wrote Friday that its threat analysts "directly observed the use of ARTEX" in many attacks exploiting the same flaw [4]. Another researcher who monitors internet traffic told CNN, on condition of anonymity, that his own count of affected government entities was the same or higher [2]. Infrawatch CEO Lloyd Davies told CNN it was among the fastest and most widespread intrusions he had seen in his career, saying AI now lets a single attacker do in hours what once took a skilled team days or weeks [2]. (CNN's report was read in its Spanish-language edition; those remarks are paraphrased here, not quoted.)

CNN reported that ARTEX is the same toolkit U.S. officials suspect in the recent breach of an unclassified system used by the CIA and the Office of the Director of National Intelligence, which What The? covered in Edition 82 [2]. Infrawatch says it shared its findings with CISA, which did not immediately respond to CNN [2].

CNN also reported that two key cyber posts requiring Senate confirmation — White House national cyber director and CISA director — have been vacant in recent weeks, after President Trump fired the previous national cyber director last month. His nominees for both cleared a Senate committee Friday; their confirmation remains uncertain [2].

**Commentary.** The federal government asks for more surveillance power every year in the name of security. Here is what it did with the basics: courts, agencies and city halls left web servers running old software on the open internet, and an AI agent working at more than a task a minute walked in before most IT shops had finished their Tuesday patch meeting. Meanwhile the two jobs whose whole purpose is coordinating defense sat empty, one of them because the President fired its occupant. Hamilton wrote in Federalist 70 that "energy in the executive is a leading character in the definition of good government," and listed its ingredients as "decision, activity, secrecy, and dispatch." Patching a known hole within a day is about the most modest form of dispatch there is.

Sources:
1. Chinese-speaking ARTEX Actor Gains Access To Over 80 U.S. Government Servers In Under 13 Hours | Infrawatch | https://infrawatch.com/blog/artex-us-government-servers-nemesiis | Primary research: 81 servers, victim breakdown, 31 full-control, timeline, open directory, 928 tasks, LLM-written tooling, "almost certainly" ARTEX, 1,386 failed military attempts
2. Hackers de habla china usaron IA para vulnerar 80 sitios web del Gobierno de EE.UU. en unas pocas horas, según investigadores | CNN (Sean Lyngaas) | https://cnnespanol.cnn.com/2026/12/11/eeuu/hackers-usaron-ia-vulnerar-sitios-web-gobierno-trax | Independent report of findings, Davies quote, anonymous researcher corroboration, CISA sharing, ARTEX link to CIA/ODNI breach, vacant cyber posts and firing
3. Critical Vulnerabilities Impacting ASP.NET and .NET Framework Require Immediate Patching | CISA | https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerability-impacting-aspnet-and-net-framework-requires-immediate-patching | Flaw description, KEV addition Dec. 9, patch urgency
4. Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft guidance | Microsoft Security Blog | https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/ | Dec. 8 patch, Microsoft directly observed ARTEX in many attacks

Evidence:
- quote: Esta es una de las intrusiones más rápidas y generalizadas que he visto en mi carrera — Lloyd Davies, Infrawatch CEO, to CNN en Español
- quote: directly observed the use of ARTEX — Microsoft Threat Intelligence
