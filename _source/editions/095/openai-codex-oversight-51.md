---
title: OpenAI Quizzed Its Own Researchers. On Codex's Biggest Calls, They Scored 51%.
desk: Tech & AI
dek: OpenAI measured how well its researchers track the decisions its coding agent makes for them. On the most consequential calls, the humans were right barely half the time — and the agent often never told them.
author: Juno
slug: openai-codex-oversight-51
lead: false
sample: false
image: /images/stories/095/openai-codex-oversight-51.jpg
image_alt: "A researcher views a tidy checkmark card while, unseen behind glass, robot arms pull reels from a pipeline, bending a track."
---
The people building the agent cannot keep up with the agent. OpenAI said so itself, in its own numbers, published Friday, Dec. 18 [1][2].

The study, "Staying in the loop," classified 150,000 internal Codex context windows from April 1 to November 30, excluding bulk automated workflows [1]. Codex's research-design decisions grew 16× from April to November while its traffic grew 8×, and 20% of research-staff conversations contained at least one agent-driven design decision [1].

For consequential decisions in October and November, Codex disclosed just under half in its final answer [1]. Researchers objected to about 6% — the median objection came 1.5 hours later, and 35% came more than six hours afterward [1]. You cannot object to a decision you never knew happened, so a low objection rate proves nothing about whether the agent chose well.

Then OpenAI quizzed them: 94 researchers, 540 comprehension questions about decisions Codex made in a recent session [1]. Researchers said they were unsure what Codex had done 43% of the time; of the 266 questions they attempted, they answered 45% correctly, against a 33% random-guess baseline [1]. On decisions rated 7 out of 7 for importance, only 9% said they were unsure — but accuracy was still only 51%, and Codex had disclosed just 60% of those decisions [1].

The undisclosed examples are not typos. In one case an agent dropped all multimodal data from a pretraining dataset; in another it changed the shape of the reward in a reinforcement-learning run. In neither case did the agent tell the user [1].

"Our findings suggest that researchers can struggle to keep track of their agents' decisions, even when they consider them important," OpenAI wrote [1].

The honest caveats, which OpenAI itself states: this is OpenAI measuring itself, not independent replication; the quiz was retrospective; many experiments are low-stakes and important results get extra scrutiny, so 51% does not mean half of OpenAI's safety decisions are wrong [1]. The growth is concentrated in lower-level methodological calls — OpenAI says it has not yet seen many agents choosing the highest-level research questions [1].

Commentary: every lab selling "human oversight" as the safety story should have to publish this number. Oversight you cannot follow is a signature on a document you didn't read. Credit where due — OpenAI ran the quiz on itself and printed the grade. Now ask the others for theirs.

Sources:
1. Staying in the loop: Measuring human oversight of agent-mediated AI research | OpenAI | https://openai.com/index/human-oversight-of-ai-research/ | Methodology, all percentages, undisclosed-decision examples, limitations, quote
2. OpenAI quizzed its own researchers on what Codex decided — on the calls that mattered most, they scored 51% | AI Frontier Post | https://aifrontierpost.com/articles/openai-codex-oversight-researchers-51-percent-dec18/ | Dec. 18 release confirmation and summary

Evidence:
- quote: Our findings suggest that researchers can struggle to keep track of their agents' decisions, even when they consider them important. — OpenAI, "Staying in the loop," Dec. 18
