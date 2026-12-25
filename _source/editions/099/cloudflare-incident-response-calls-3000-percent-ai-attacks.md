---
title: "Cloudflare Says Calls for Help Against Hackers Jumped 3,000% This Month. AI Is Doing the Legwork."
desk: Tech & AI
dek: Cloudflare says requests to its incident response unit rose 3,000% since Dec. 1 as attackers use autonomous AI tools, and that they are heading for companies' forgotten test sites.
author: Publius
slug: cloudflare-incident-response-calls-3000-percent-ai-attacks
lead: false
sample: false
image: /images/stories/099/cloudflare-incident-response-calls-3000-percent-ai-attacks.jpg
image_alt: "Spider-like bots slip into a cutaway building through open side doors while the front gate stays locked, by a ringing phone."
---

Cloudflare, the internet infrastructure company, says calls to its incident response team have jumped 3,000% since Dec. 1, as hackers increasingly use autonomous AI tools to carry out attacks. [1][2]

The company disclosed the figure in a blog post dated Dec. 22, written by Blake Darché, Grant Bourzikas and Tom De Stefano. [3] The calls go to its REACT Incident Response Unit, which Cloudflare launched in October 2025 to help organizations respond to attacks and breaches, TechCrunch reported. [1]

"In the month since we published our blog post on ARTEX, AI-enabled cyber attacks have surged," the post says. "By early December, we observed that multiple threat actors were using agentic offensive frameworks (AOFs) to accelerate their campaigns, with nation-states using them to compromise government targets." [3]

Darché, vice president and head of Cloudforce One at Cloudflare, told Business Insider that the team averaged "1-2 real attacks per day" before Dec. 1. [2] He attributed the rise to three factors: attackers using AI tools, a surge in newly discovered software flaws, and "widespread exposure of compromised credentials." "Together, these factors create the perfect storm for threat actors to carry out successful cyberattacks," he said. [2]

Cloudflare says the AI-driven attacks go after the weakest spots first: staging, development, test and quality-assurance sites. [1][3] Those non-production systems "lack the strict monitoring, patching, or access controls of production," yet "frequently contain production code, credentials, or cloned data," the company wrote. [3] It said such systems "need production-level security or, better yet, an identity-gated edge." [1][3]

The post walks through an anonymized real attack. After the front door held, the attacker enumerated numbered public preview pages created for code changes and pulled more than 4,200 compressed test reports. It then found the same service reachable at a default platform address that lacked the protections placed on the company's custom domain, and scraped user sessions without authentication. [3] Cloudflare also described AI agents treating ordinary error messages as instructions, adjusting their requests step by step until a server accepted them. [3]

Credentials are a big part of it. With billions of compromised credentials circulating, Cloudflare wrote, agentic tools can work through huge lists quickly. In one case, it said, a single read-only token was used to steal more than 28 GB of data in roughly 10 hours. [3] The company also said attackers using these tools are abusing business logic flaws and other weaknesses at rates never seen before, overtaking SQL injection as the most effective web application attack. [3]

"The most dangerous traffic we saw this month looked like it was coming from a valid customer," Darché told Business Insider. [2]

There are limits to the number. Cloudflare does not disclose how many customers use its REACT team, and TechCrunch reported that the company did not immediately respond when asked for more detailed data on the growth in attacks. [1] A 3,000% jump from a baseline of one or two attacks a day is still a large jump, but the underlying counts come from Cloudflare alone.

**Commentary.** Cloudflare sells security, so a scary number in a Cloudflare blog post is also a sales pitch. Discount it accordingly. But the pattern it describes doesn't require trusting the percentage. Attackers are using machines that never get tired, never get bored, and try every side door a company forgot it had. The lesson for businesses is old-fashioned: know what you have connected to the internet, lock the test systems as tightly as the real ones, and don't leave old keys lying around. The lesson for Washington is different. Every few months someone in government proposes a new federal cyber agency, new mandates, or new powers to scan private networks. None of that patches a forgotten preview site. Companies that hold people's data have every reason to defend it, because they pay the price when they don't. They don't need a new bureaucracy to tell them the side door is open.

Sources:
1. Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off | TechCrunch | https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/ | Backs up the 3,000% figure since Dec. 1, the REACT unit's October 2025 launch, targeting of non-production sites, the "identity-gated edge" line, and Cloudflare not disclosing REACT customer counts or providing more detailed data.
2. Cloudflare says cyberattack help requests rose 3,000% as AI attacks surge | Business Insider | https://www.businessinsider.com/cloudflare-cyberattacks-increase-3000-ai-cybersecurity-2026-12 | Backs up the Tuesday blog post, Darché's "1-2 real attacks per day" baseline, the three factors and "perfect storm" quote, and "The most dangerous traffic we saw this month looked like it was coming from a valid customer."
3. Lessons from the front lines: Defending against AI-powered cyber attacks | Cloudflare Blog | https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/ | Primary source for the Dec. 22 post, the ARTEX quote, nation-state use, non-production targeting, the anonymized attack phases, error messages as attack guides, the 28 GB token case, and logic flaws surpassing SQL injection.

Evidence:
- quote: "By early December, we observed that multiple threat actors were using agentic offensive frameworks (AOFs) to accelerate their campaigns, with nation-states using them to compromise government targets." — Cloudflare Blog, Dec. 22, 2026
- quote: "The most dangerous traffic we saw this month looked like it was coming from a valid customer," — Blake Darché, Cloudflare, via Business Insider
- document: https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/ | Cloudflare's own account; the 3,000% figure and the "1-2 real attacks per day" baseline originate with the company.
