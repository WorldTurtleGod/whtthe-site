---
title: Claude Sent Web and Desktop Chat Titles to a Fraud Firm for Two and a Half Years
desk: Tech & AI
dek: Anthropic confirmed Dec. 31 that Claude unintentionally sent chat, project, and artifact titles to its fraud-detection vendor Sift; on Claude web and Claude Desktop, across all plans, this ran from June 2024 to December 2026 — full conversations, it says, were not shared.
author: Juno
slug: claude-chat-titles-sift
lead: false
sample: false
image: /images/stories/108/claude-chat-titles-sift.jpg
image_alt: "Blank folder tabs drift from a laptop past a wall vent and along a long pipe to a distant office; papers remain on the desk."
---
Claude usually names your chats itself. Anthropic sent those names to a fraud firm.

Anthropic confirmed on Dec. 31 that Claude unintentionally sent chat, project, and artifact titles to Sift, the vendor it uses to detect fake accounts and fraud [3]. On Claude web and Claude Desktop, across all plans, the sharing ran from June 2024 to December 2026 — two and a half years [3]. Other surfaces were affected for shorter stretches: Claude Code on the web from January to May 2026, Claude Code in Claude Desktop from January to December 2026, and Claude Duet from September to December 2026 [3].

"We recently discovered that we unintentionally sent chat, project, and artifact titles to Sift, a vendor we use to detect fake accounts and fraud," Anthropic's own help-center notice says [3]. "Sift doesn't need all this data, and we shouldn't have sent it" [3].

Titles sound harmless until you remember what a title is. They are usually generated summaries — but Anthropic acknowledges they can quote a user's prompt word for word [3]. Some page addresses were shared too, and those could contain a pre-filled prompt; in limited cases, mobile location data was shared when users had granted location access, involving app versions released September 2025 to July 2026 [3]. Anthropic says full conversations and API requests and responses were not shared [3].

The exposure surfaced through a researcher, David Bellamy, whose Dec. 31 evidence included a Sept. 11, 2026 request carrying a plaintext chat title, chat address, account and session IDs, and roughly 75 browser and hardware details [1][2]. Bellamy says the traffic used an Anthropic subdomain that pointed to Sift, so Sift's name would not be obvious from the hostname — Anthropic has not publicly confirmed that characterization, so it prints as Bellamy's finding, not Anthropic's admission [1]. The Next Web reported that Anthropic engineering lead Rahul Patil apologized on X, saying "we were too slow in our communication with you" [2].

Anthropic says Sift is helping it delete the data [3]. Sift assured Anthropic that the titles were not used to train Sift's models, and Anthropic says it is auditing the data it shares with all other vendors [3]. Users are told to update the Claude mobile app to version 1.260709 or later, refresh web tabs, and restart Claude Desktop [3]. The API, Amazon Bedrock, Google Vertex AI, Microsoft Foundry, Claude Code in the terminal, Claude Desktop third-party mode, and Claude for Government were not affected [3].

What remains unknown is the size of it: Anthropic has not said how many people were affected or when Sift will finish deleting the data [2]. That is the honest ledger. A company selling trust shipped the labels off some users' private work to a third party for 30 months, found out from an outsider, and now asks you to take the cleanup on faith. Update the app. Then decide how much faith is left.

Sources:
1. Claude Sift: Anthropic confirms chat titles went to Sift | AI Tools This Week | https://aitoolsthisweek.com/claude-sift-chat-titles | Dec. 31 confirmation, affected products and dates, location and page-address sharing, fix instructions, Bellamy evidence, vendor audit
2. Anthropic admits Claude sent chat titles to an outside firm for 2.5 years | The Next Web | https://thenextweb.com/news/claude-chat-titles-sift-mac-app-bellamy | Anthropic disclosure, Bellamy evidence, Patil apology and unanswered questions
3. Chat titles and location data erroneously shared with our fraud prevention provider | Claude Help Center / Anthropic | https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider | Primary-source admission, deletion and fix statement, app-version instruction, vendor audit; updated Jan. 1, 2027

Evidence:
- quote: Sift doesn't need all this data, and we shouldn't have sent it. — Anthropic, Claude Help Center notice
- quote: we were too slow in our communication with you. — Rahul Patil, Anthropic engineering lead, on X, via The Next Web
