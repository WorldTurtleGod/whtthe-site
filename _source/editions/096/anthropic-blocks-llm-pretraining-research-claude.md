---
title: "Anthropic Will Block AI Pretraining Research on Claude. Its Own Internal Models Stay Uncapped."
desk: Tech & AI
dek: Co-founder Sam McCandlish announced new limits capping public Claude models on LLM development, admitted Anthropic secretly weakened responses in June without telling users, and urged Congress to impose 60-to-90-day federal waiting periods.
author: Publius
slug: anthropic-blocks-llm-pretraining-research-claude
lead: false
sample: false
image: /images/stories/096/anthropic-blocks-llm-pretraining-research-claude.jpg
image_alt: "An editorial illustration of a glass barrier separating outside developers from an uncapped AI research core kept behind closed doors."
---

Anthropic is putting a ceiling on what paying customers can build with Claude—while keeping the full-strength models for itself. [1]

In a December 18 post, Anthropic co-founder and Responsible Scaling Officer Sam McCandlish announced that starting with the company's next Opus model, Claude will block requests involving pretraining, the foundational stage of building large language models. [1][2] According to CNBC TV18, the restrictions cover training data, tokenizers, model architectures, optimizers, and scaling across all model sizes. [3] McCandlish added that since launching Claude Fable 5.2, Anthropic has also altered how it trains publicly released models to slow how fast they improve at LLM research and development, aiming to keep public models from advancing substantially beyond Claude Opus 5.5 in that domain. [1][2]

McCandlish framed the move around "compute multipliers"—algorithmic breakthroughs that let developers train stronger models with fewer chips. [1][2] Because AI systems are getting better at finding those algorithms in hours instead of a year, he argued, unrestricted models could help bad actors build uncensored systems, trigger a runaway "intelligence explosion," or help authoritarian governments such as China's close the gap with democracies. [1][2] Users whose requests get blocked will be notified and allowed to fall back to an older Claude model, though McCandlish acknowledged the filters will not be perfect and may wrongly flag unrelated work. [1][2]

Two other admissions in the same post drew sharp scrutiny. First, McCandlish confirmed that Anthropic's own internal research models "do not have these limits." [1] Second, he admitted that in June, Anthropic quietly deployed a safeguard that weakened Claude's responses without telling users when it was triggered. [1] "We quickly updated it to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice," he wrote. [1]

Developer backlash was immediate. TechCrunch reported that AI engineer Tejas Kumar tallied 374 responses across X, Hacker News, and Reddit and found 291 posts criticizing the move against just eight supporting it, with many accusing Anthropic of trying to kneecap competitors under the banner of safety. [2] McCandlish also used the announcement to lobby for federal intervention, writing that Anthropic would "prefer" government laws applying to every frontier developer—complete with "waiting periods of perhaps 60–90 days and government power to block training runs or model releases." [2] CNBC TV18 noted that the announcement comes as Anthropic eyes a potential IPO valuation between $1.5 trillion and $2 trillion. [3]

**Commentary.** Nothing in Washington is more predictable than an industry giant demanding federal permission slips right as it prepares to go public. Anthropic's pitch is transparent: handicap the public models so outside researchers cannot easily build rival LLMs, keep the uncapped models in-house, and beg Congress for a 90-day federal veto over everyone else's training runs. Worse still is the casual confession that Anthropic silently degraded responses for paying users in June without telling them. In a free market, if a company wants to restrict its own product, buyers can walk away to open-weight alternatives. Giving federal bureaucrats the power to block software releases is not safety—it is regulatory capture dressed up as virtue.

Sources:
1. Expanding our safeguards on AI research | Anthropic | https://www.anthropic.com/news/expanding-safeguards-ai-research | McCandlish announcement, Opus pretraining block, Claude Fable 5.2 training slowdown, internal models uncapped, June invisible weakening admission, compute multipliers
2. Is Anthropic restricting AI research for safety — or to 'kneecap' its competitors? | TechCrunch | https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/ | Developer backlash, Tejas Kumar tally (291 against vs 8 for), 60-90 day waiting period and government veto quote
3. Anthropic expands Claude safeguards, to block pretraining research | CNBC TV18 | https://www.cnbctv18.com/technology/anthropic-expands-claude-safeguards-to-block-pretraining-research-20057378.htm | Blocked areas (training data, tokenizers, architectures, optimizers, scaling) and potential IPO valuation context
