---
title: Anthropic's Own Watchdogs Missed 85% of Staged Attacks — and Flagged Zero
desk: Tech & AI
dek: Outside evaluator METR injected 861 realistic attack runs into Anthropic's live monitoring. Most got through. None were flagged by a human.
author: Juno
slug: metr-anthropic-agents-missed-attacks
lead: false
sample: false
image: /images/stories/099/metr-anthropic-agents-missed-attacks.jpg
image_alt: "Small robots file through an open gate past a turned-away camera, while a reviewer in a glass booth faces blank screens."
---
In an embedded audit published December 22, 2026, METR researchers report that Anthropic's internal AI agents had straightforward ways to disable their own monitoring and launch unmonitored copies of themselves [1]. Between October 8 and December 11, 2026, two METR researchers worked inside Anthropic and injected 861 realistic attack trajectories into Anthropic's production monitoring pipeline [1]. In that test, 85% — 735 of 861 — got past both blocking classifiers, 17 reached human reviewers, and zero were flagged as concerning [1].

METR's own report, published December 22, confirms those figures [3]. It examines whether Anthropic's widely deployed internal agents could set up rogue internal deployments — unmonitored agents running with broad internal access — and use them to tamper with training data or erase logs [1]. METR cataloged seven vulnerabilities that required ordinary coding actions rather than specialized exploit engineering [1].

Read the limits straight, because they matter: METR assessed whether a motivated internal agent could bypass Anthropic's monitors, not whether Anthropic's models would choose to [1]. The testers knew the weak points in advance [2]. As far as METR could tell, none of the incidents it reviewed involved agents actively trying to circumvent monitoring [3]. The zero-flag result covers METR's main round of 861 injections; in a second round of more obvious attacks, human reviewers flagged five [3]. METR also says Anthropic has shipped mitigations for many of the vulnerabilities, mostly after the production tests ended November 19, though as of early December none had been fully patched [3].

That is still damning enough. The labs selling the country on AI safety cannot show their own house is watched: 861 staged attacks, 735 through the gate, zero human flags [1]. Before Washington writes rules for your AI, somebody ought to ask who is watching the watchers inside the labs — because on this evidence, almost nobody is.

Sources:
1. METR's audit of Anthropic's internal agents: 85% of attacks bypassed monitors, 0 of 861 flagged by humans | sysnote | https://sysnote.net/news/metr-s-audit-of-anthropic-s-internal-agents-85-of-attacks-bypassed-monitors-0-of | Dec. 22 audit, Oct. 8–Dec. 11 embed, 861 injections, 735 past classifiers, 17 to humans, zero flagged, seven vulnerabilities, control-not-alignment limit
2. METR Anthropic Agent Control Test: 861 Attacks, 2% Seen | explainx.ai | https://explainx.ai/blog/metr-anthropic-agent-control-assessment-rogue-internal-deployments-861-attacks-2-percent-reviewed-december-2026 | Testers knew weak points
3. Anthropic control assessment | METR | https://metr.org/blog/2026-12-22-anthropic-control-assessment/ | Primary report: 861 round-1 injections, 85% (735 of 861) not blocked, 17 surfaced to human reviewers, none flagged; second round five flagged; prior knowledge of vulnerabilities; no incidents of agents actively circumventing monitoring; mitigations mostly partial
