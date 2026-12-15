---
title: AI-Speed Hackers Hit NASA, Energy, and Some 80 Government Bodies Through One Microsoft Crack
desk: Tech & AI
dek: Microsoft patched the IIS flaw December 8. A public exploit appeared December 9, and within hours government servers were being taken over without passwords. Patching now does not remove the backdoors already planted.
author: Juno
slug: nemesiis-ai-hacking-wave
lead: false
sample: false
image: /images/stories/091/nemesiis-ai-hacking-wave.jpg
image_alt: "A technician holds a panel to a cracked server rack as small robot intruders swarm out and open backdoor hatches."
---
One crack in Microsoft's web server software. Patched December 8. Weaponized in public December 9. By December 14, Reuters was reporting AI-powered intrusions at NASA, the Department of Energy, the Patent Office, and nearly 80 other federal, state, and local government agencies [1].

The flaw is NemesIIS, CVE-2026-142748, rated CVSS 9.8, in classic ASP.NET on Microsoft Internet Information Services; it lets an unauthenticated attacker run code on a server without credentials or passwords [2][4]. Microsoft patched it December 8, a public proof-of-concept appeared December 9 at 07:58 UTC, CISA added it to its Known Exploited Vulnerabilities list the same day, and one operator's logs show activity from 13:24 UTC December 9 — about five and a half hours later [3][4].

The victims in the data Reuters reviewed included the National Park Service, Oak Ridge National Laboratory, the Nevada National Security Site, federal courts, Mississippi's health department, and New Mexico's environment department [1]. The intrusions surfaced because a pair of hackers inadvertently exposed their own data online; SOCRadar, Hudson Rock, and Infrawatch tracked it, and Reuters reviewed the underlying records [1]. SOCRadar's count, from files through December 11, was 150 webshells on 92 hosts at 78 organizations, SYSTEM-level execution on 38 hosts, and code execution at 96 organizations total — figures from the operator's own logs, not independently confirmed [3]. Hudson Rock and SOCRadar put potential victims from the two hackers alone above 300 [1].

Here is the part that should worry every agency running old Microsoft servers: patching does not clean a hit machine. Webshells survive the update, and ASP.NET MachineKeys were recorded for more than 30 compromised hosts, giving the attackers a way back in after patching [3]. NASA-specific data indicated stolen credentials and mailbox files, but NASA did not confirm that, and Reuters could not immediately ascertain the severity; the Patent Office confirmed a "deliberate intrusion" detected December 10 with "very limited" impact [1]. Print those exactly as graded: indicated, not confirmed.

Attribution is unknown. Notes in Simplified Chinese are not attribution on their own, and SOCRadar rates an agentic AI framework driving the main operator at only low-to-moderate confidence, though ARTEX AI framework use was detected on two other staging servers [3]. What is not in doubt is the speed. SocRadar chief executive Huzeyfe Onal told Reuters: "AI is enabling attackers to operate up to 100 times faster than before" [1]. Hudson Rock cofounder Alon Gal called the vulnerability "almost tailor-made for mass exploitation" and asked the right question: "How many other attackers were doing exactly the same thing without leaving their infrastructure exposed?" [1]

By December 14 it had already spread beyond the original operators: ESET Research reported on X a self-spreading worm, "NemesIIS Autohunt," scanning for IIS and ASP.NET servers to exploit and download next-stage malware [5]. Researcher Anurag Sen counted at least 1,800 unpatched federal .gov servers [2].

The take is not that AI is magic. It is that the federal government runs critical systems on aging server software, patches on Microsoft's schedule, and now faces attackers who move in hours. Who pays for that? You do — for the servers, the cleanup, and whatever was in those mailboxes. The fix is not another agency. It is patching fast, hunting for backdoors already planted, and admitting that a server you cannot maintain is a door you left open.

Sources:
1. Exclusive-US space, energy and patent agencies hit by new AI hacking wave, data shows | Reuters via SRN News | https://srnnews.com/exclusive-us-space-energy-and-patent-agencies-hit-by-new-ai-hacking-wave-data-shows/ | Victim list of some 80 agencies, exposed hacker data, NASA indication unconfirmed, Patent Office statement, Onal and Gal quotes, severity unknown
2. A fresh wave of AI-led hacks hit dozens of US government websites | TechCrunch | https://techcrunch.com/2026/12/14/a-fresh-wave-of-ai-led-hacks-hit-dozens-of-u-s-government-websites/ | NemesIIS and CVE-2026-142748, no-credentials takeover, December 8 patch, at least 1,800 unpatched federal .gov servers
3. U.S. Government Hit by NemesIIS (CVE-2026-142748) Hours After PoC | SOCRadar | https://socradar.io/blog/us-government-exploitation-nemesiis-cve-2026-142748/ | December 9 timeline, webshell and host counts from operator logs, MachineKey theft, patch-not-enough, low-to-moderate AI-agent confidence, no attribution
4. NemesIIS Exploitation Hits 96 Organizations, Including US Government | SecurityAffairs | https://securityaffairs.com/205454/hacking/nemesiis-exploitation-hits-96-organizations-including-us-government.html | CVSS 9.8, December 8 fix and December 9 proof-of-concept, CISA listing, caveats on log-based figures
5. ESET identified a self-spreading worm that exploits the NemesIIS vulnerability | IT-Sentinel | https://it-sentinel.com/article/eset-identified-a-self-spreading-worm-that-exploits-the-nemesiis-vulnerability | ESET Research December 14 X posts on the NemesIIS Autohunt worm and spread beyond original operators

Evidence:
- quote: AI is enabling attackers to operate up to 100 times faster than before. — Huzeyfe Onal, SocRadar chief executive, to Reuters
- quote: How many other attackers were doing exactly the same thing without leaving their infrastructure exposed? — Alon Gal, Hudson Rock cofounder, to Reuters
