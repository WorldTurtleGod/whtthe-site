---
image: /images/stories/082/artex-ai-hack-cia-fbi-china.jpg
image_alt: "A mechanical spider in a server room sends streams of folders flying out of racks over scattered documents"
title: "An AI Hacking Kit Got Into CIA and FBI Systems, the Times Reports. China Says It Wasn't Them."
desk: Tech & AI
dek: "U.S. officials told The New York Times that China-linked hackers likely used Artex, an open-source AI attack framework, against the CIA, FBI and Agriculture Department. No agency has said so on the record."
author: Publius
slug: artex-ai-hack-cia-fbi-china
lead: false
sample: false
---
Hackers tied to China are suspected of using an AI-powered tool called Artex to break into computer systems at several U.S. agencies, including networks used by the CIA and FBI, The New York Times reported Friday, December 4, citing U.S. officials [1][2]. Fox News, relaying the Times, said the breaches also hit the Department of Agriculture [2]. Reuters said the White House did not immediately respond, and CISA and the FBI declined to comment [1].

Be clear about what that rests on. The attribution to China comes from anonymous officials quoted by the Times and passed along by Reuters, Fox and others [1][2]. No U.S. agency has blamed China on the record. Trevor Hilligoss, chief intelligence officer at the security firm SpyCloud, told the Times that multiple forensic clues point directly to a Chinese state actor, Fox reported [2]. A spokesperson for China's embassy in Washington told Reuters that China "consistently opposes and cracks down on hacking activities" and is "even more opposed to the dissemination of disinformation for political purposes and the use of cybersecurity issues to smear China" [1].

**What Artex is.** It isn't an AI model. It's a harness that lets any large language model drive real hacking tools, Decrypt reported [3]. The FBI warned about it in a November 13 flash alert, saying it can "automate multiple phases of cyber intrusions at machine speed, from reconnaissance through data exfiltration," with some intrusions going from first targeting to privileged access "in under three hours" [4]. The FBI said Artex plugs into frontier models from Anthropic and OpenAI as well as Chinese-origin models, and that attacker-run copies mostly use DeepSeek models because they are cheap and show no "observable guardrails" when a request is framed as penetration testing [4].

It was posted on GitHub by an account called "Autumn-27" in July 2026, according to the FBI; The Record put the release in August [4][5]. The Record identified the developer as Chinese security engineer Li Puhua, who said in October the tool had been abused, denied responsibility, and took the repository down [5]. The FBI said that didn't matter: Artex "continues to proliferate through community forks, localized variations, archived copies, and a commercial version," and researchers had found more than 1,600 exposed Artex consoles on the open internet by early November [4].

The damage has already reached real allies. The FBI tied Artex to attacks on South Korean financial institutions that took personal information on about 67,000 people [4], and The Record reported it was implicated in attacks on Japanese financial firms too [5].

**This is not the first federal hit.** Decrypt reported in November that an earlier intrusion touched a shared analysis system used by the CIA, the Office of the Director of National Intelligence and the National Geospatial-Intelligence Agency, a system that pulls in social media, commercial satellite imagery and data-broker records [3]. A source told Nextgov/FCW that classified systems were not affected, according to Decrypt [3].

Rep. Bennie Thompson, the top Democrat on House Homeland Security, called the news "a call to action" and told the administration to rebuild CISA, which Reuters described as depleted by job cuts and without a Senate-confirmed leader for nearly two years [1]. Last month, Trump told Fox News: "We spy on China. They spy on us. I think we spy better than they do" [2].

**Commentary.** Here's the part that should bother everybody. The same government that pipes social media and data-broker records into a shared intelligence system couldn't keep that system closed to a free hacking kit anybody can download. Every pile of data Washington collects "for security" is a pile somebody else can steal. The answer to "we spy better" is to hold less, guard what you hold, and tell the public on the record when it's been taken.

Sources:
1. China-linked hackers suspected of using AI tool Artex to breach CIA and FBI networks, officials say (Reuters) | Yahoo Finance / Reuters | https://finance.yahoo.com/technology/ai/articles/china-linked-hackers-suspected-using-113000170.html | NYT report citing U.S. officials, CIA and FBI networks, no comment from White House/CISA/FBI, Chinese embassy quotes, Thompson's "call to action," CISA depleted and without Senate-confirmed leader
2. China-linked hackers likely behind AI-driven breaches of CIA, FBI and USDA networks: report | Fox News | https://www.foxnews.com/us/china-linked-hackers-likely-behind-ai-driven-breaches-cia-fbi-usda-networks-report | USDA among targets per NYT, Hilligoss quote to the Times, Trump "We spy on China" quote
3. What Is Artex? The AI Hacking Tool Linked to the US Spy Agency Breach | Decrypt | https://decrypt.co/383997/what-is-artex-ai-hacking-tool-us-spy-agency-breach | Artex is a harness not a model; earlier CIA/ODNI/NGA shared-system intrusion and what that system ingests; Nextgov/FCW source on classified systems
4. Threat Overview of ARTEX Autonomous Penetration Testing Framework (FLASH-20261113-001) | FBI / IC3 | https://www.ic3.gov/CSA/2026/261113.pdf | Machine-speed quote, under three hours, models supported, DeepSeek prevalence and guardrails, proliferation quote, 1,600+ exposed consoles, ~67,000 South Koreans affected
5. FBI flash alert says Artex tool automating cyberattacks at 'machine speed' | The Record | https://therecord.media/artex-ai-tool-fbi-flash-alert | Autumn-27 account, developer identified as Li Puhua, October statement and repo removal, attacks on Japanese financial institutions

Evidence:
