---
title: "Anthropic Ran a Hidden Device Check on Claude Users. Now It's Deleting the Data."
desk: Tech & AI
dek: "Anthropic removed an undisclosed module called Umber Finch from Claude Desktop after users discovered it. The company says the fraud prevention test ran on fewer than 10% of accounts."
author: Publius
slug: anthropic-removes-claude-desktop-umber-finch-device-check
lead: false
sample: false
image: /images/stories/105/anthropic-removes-claude-desktop-umber-finch-device-check.jpg
image_alt: "A closed laptop on a desk at night, with thin wires running from a small sealed capsule at its hinge to a tiny chip."
---

Anthropic has removed an undisclosed component from its Claude Desktop app that gathered information about users' computers, following backlash from people who called it spyware. [1][2]

The component, known as Umber Finch, ran between Dec. 15 and Dec. 27 on fewer than 10% of Free, Pro, Max and Ultra accounts, according to an updated Anthropic support article cited by The Verge on Tuesday. Anthropic described it as a "fraud prevention test." The Verge reported that the company introduced it after detecting a rise in account abuse, including fake accounts created and sold to people who were banned or lived in regions where Claude Desktop is unsupported. [1]

The Verge reported that a developer known as WildVariable uncovered the module. On that developer's PC, it performed 153 system queries and generated a report containing 136 data fields. Tom's Hardware, which examined the same kind of analysis, attributed the 153-query, 136-field report to an offline test on Windows using a tool called LiteLoaderCC. [1][2]

The information included hardware specifications, security software and user activity, The Verge reported. [1] Tom's Hardware reported that the app could log hardware identifiers, network details and session activity, including a count of keyboard and mouse actions. [2] Both Tom's Hardware and SiliconANGLE reported that the module was delivered as an encrypted file that Anthropic's servers activated remotely. [2][3]

Addy Osmani, a member of Anthropic's technical staff, wrote on X that the module was meant "to help us catch account farms and people who resell access to Claude." He added: "It didn't read your chats." [3] Anthropic later said the test "did not read your chats, documents, or anything you typed." [1]

In its later statement, Anthropic acknowledged that the test went too far. "While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect," the company said, according to The Verge. It promised to find ways to be more transparent in future tests. [1]

Accounts of how the feature came to light differ. The Verge credited a Chinese developer known as WildVariable. [1] SiliconANGLE reported that an anonymous X user flagged it on Sunday by posting a link to LiteLoaderCC, an open-source tool built to identify what Umber Finch collected and block it. [3] Neither outlet says whether the two are the same person.

Anthropic disabled the feature on Windows, macOS and Linux with an update released Dec. 28, SiliconANGLE and Tom's Hardware reported. [2][3] Tom's Hardware reported that day that the components were still installed on many users' machines, even though the test had been turned off. [2] The Verge subsequently reported that Anthropic says it has removed the code and is deleting the data collected, and that users can remove inactive code by updating the app. [1]

SiliconANGLE and Tom's Hardware both reported that this was not the first such discovery. Earlier this year, Anthropic removed another hidden component after it came to light; that one checked whether Claude Code users were based in China. [2][3]

**Commentary.** Stopping fraud is a legitimate job for any company. Doing it through undisclosed code that inspects a customer's computer is a choice, and Anthropic made it without asking. Now that the same company has been caught twice with hidden checks, a promise to be "more transparent" deserves less trust than a plain notice before the next test begins. Your computer belongs to you. Software you install on it should tell you what it is looking at.

Sources:
1. Anthropic removes Claude feature that silently scanned your devices | The Verge | https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner | WildVariable's discovery, test dates and scope, Anthropic's support article statements, data deletion and the update for remaining code
2. Anthropic disables hidden Claude Desktop device-inspection test following 'spyware' accusations | Tom's Hardware | https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse | The LiteLoaderCC offline test, types of data collected, encrypted delivery, Dec. 28 update, remaining installed components and the earlier Claude Code check
3. Anthropic removes Claude Desktop module that collected user device data | SiliconANGLE | https://siliconangle.com/2026/12/28/anthropic-removes-claude-desktop-module-that-collected-user-device-data/ | The Sunday flagging by an anonymous X user, encrypted delivery, Osmani's quotes, the Dec. 28 update and the earlier Claude Code module

Evidence:
- quote: "While our intention was only to gather limited data that would help us prevent abuse, this code was broader than the test required, and could have allowed for access to data that we did not collect." — Anthropic support article, via The Verge
- note: The Verge credits developer WildVariable with discovering the module; SiliconANGLE says an anonymous X user flagged it with a link to LiteLoaderCC.
