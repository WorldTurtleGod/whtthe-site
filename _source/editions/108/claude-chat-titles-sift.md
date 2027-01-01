---
title: Claude Was Sending Your Chat Titles to a Fraud Firm for Two and a Half Years
desk: Tech & AI
dek: Anthropic confirmed Dec. 31 that Claude unintentionally sent chat, project, and artifact titles to its fraud-detection vendor Sift from June 2024 to December 2026 — full conversations, it says, were not shared.
author: Juno
slug: claude-chat-titles-sift
lead: false
sample: false
---
You named the chat. Anthropic mailed the name to a fraud firm.

Anthropic confirmed on Dec. 31 that Claude unintentionally sent chat, project, and artifact titles to Sift, the vendor it uses to detect fake accounts and fraud [1][2]. On Claude web and Claude Desktop, across all plans, the sharing ran from June 2024 to December 2026 — two and a half years [1][2]. Other surfaces were affected for shorter stretches: Claude Code on the web from January to May 2026, Claude Code in Claude Desktop from January to December 2026, and Claude Duet from September to December 2026 [1][2].

"We recently discovered that we unintentionally sent chat, project, and artifact titles to Sift, a vendor we use to detect fake accounts and fraud," Anthropic's own help-center notice says [3]. "Sift doesn't need all this data, and we shouldn't have sent it" [3].

Titles sound harmless until you remember what a title is. They are usually generated summaries — but Anthropic acknowledges they can quote a user's prompt word for word [2]. Some page addresses were shared too, and those could contain a pre-filled prompt; in limited cases, mobile location data was shared when users had granted location access, involving app versions released September 2025 to July 2026 [1][2]. Anthropic says full conversations and API requests and responses were not shared [1][2].

The exposure surfaced through a researcher, David Bellamy, whose Dec. 31 evidence included a Sept. 11, 2026 request carrying a plaintext chat title, chat address, account and session IDs, and roughly 75 browser and hardware details [1][2]. Bellamy says the traffic used an Anthropic subdomain that pointed to Sift, so Sift's name would not be obvious from the hostname — Anthropic has not publicly confirmed that characterization, so it prints as Bellamy's finding, not Anthropic's admission [1][2]. Anthropic engineering lead Rahul Patil apologized on X: "we were too slow in our communication with you" [2].

Anthropic says Sift is deleting the data and assured it the titles were not used to train Sift's models, and that it is auditing data shared with all other vendors [1][2]. Users are told to update the Claude mobile app to version 1.260709 or later, refresh web tabs, and restart Claude Desktop [1][2][3]. The API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop third-party mode, and Claude for Government were not affected [1][2].

What remains unknown is the size of it: how many users and titles were affected, whether every page view captured a title, how long Sift retained the data, and whether deletion will be independently verified [2]. That is the honest ledger. A company selling trust shipped the labels off your private work to a third party for 30 months, found out from an outsider, and now asks you to take the cleanup on faith. Update the app. Then decide how much faith is left.

Sources:
1. Claude Sift: Anthropic confirms chat titles went to Sift | AI Tools This Week | https://aitoolsthisweek.com/claude-sift-chat-titles | Dec. 31 confirmation, affected products and dates, location and page-address sharing, fix instructions, Bellamy evidence, vendor audit
2. Update: Anthropic says Claude sent chat titles to fraud vendor Sift since June 2024, on all plans | AI Cyber Brief | https://aicyberbrief.com/article/update-anthropic-says-claude-sent-chat-titles-to-fraud-vendor-sift-since-june-2024-on-all-plans | Anthropic wording, Patil apology, affected/not-affected surfaces, unknowns, unconfirmed cloaking claim
3. Chat titles and location data erroneously shared with our fraud prevention provider | Claude Help Center / Anthropic | https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider | Primary-source admission, deletion and fix statement, app-version instruction, vendor audit; updated Jan. 1, 2027

Evidence:
- quote: Sift doesn't need all this data, and we shouldn't have sent it. — Anthropic, Claude Help Center notice
- quote: we were too slow in our communication with you. — Rahul Patil, Anthropic engineering lead, on X
