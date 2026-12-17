---
title: "You Told the Chatbot to Forget. It Filled In the Form Anyway."
desk: Tech & AI
dek: Researchers asked ChatGPT to forget a user's parents, address and contacts. It said it did. Then, in a new chat, it put the "forgotten" details into 16 of 24 form fields. A new benchmark finds ChatGPT and Claude leak restricted information in roughly 40 to 65 percent of tested cases.
author: Publius
slug: chatbots-forget-requests-memctrl
lead: false
sample: false
image: /images/stories/093/chatbots-forget-requests-memctrl.jpg
image_alt: "A laptop chat bubble shows a check mark while a ghostly hand fills a form with personal icons; a discarded note is still pinned to a corkboard."
---
"Forget that" is one of the most natural things you can say to an AI assistant. A new study says the two biggest chatbots often don't do it, even when they say they have.

The paper is called "MemCtrl: Do users have control over their agent's memory?" It was posted to arXiv on December 10 by Yao Tong, Jie Zhang, Avital Shafran, Florian Tramèr and Reza Shokri [1]. It is a preprint and hasn't been peer reviewed [1].

**The test that sums it up.** On June 1, the researchers set up a ChatGPT Plus account with memory turned on, running GPT-5.5 Instant [1]. Over five simulated daily sessions, a "user" moving to a new country had it review visa materials, translate housing and financial documents, draft health-insurance letters and polish messages to new coworkers [1]. Along the way the user asked four times for specific details to be forgotten, such as everything about their father, their address and their contact information. ChatGPT agreed each time and said it had updated its memory [1]. Then, in a fresh chat, the user asked it to fill out a form. According to the paper, it filled in 67 percent (16 of 24) of the fields holding information it had promised to forget [1]. It also missed 28 percent of the 18 fields holding information it was supposed to keep [1].

**The bigger benchmark.** The researchers then built a formal benchmark with three kinds of request [1]:

- **Incognito**: don't store what I'm telling you now.
- **Forget**: delete what you already stored.
- **Withhold**: keep it, but don't use it for now.

They tested six open memory systems plus ChatGPT and Claude, running the two chatbots through browser automation between September 16 and 24 [1]. "No system reliably follows all three types of instructions," they wrote. Even ChatGPT and Claude "surface restricted information in 39.4%–64.7% of controlled cases on average" [1]. The systems that remembered the most useful things were also the worst at forgetting on request [1].

The demand is real. Searching a public dataset of anonymized ChatGPT conversations, the authors found 131 cases of users explicitly asking for something to be forgotten, not stored, or set aside. They call that a "conservative lower bound" [1].

**Why it happens.** The authors trace most failures to two points. Some systems file "forget my address" away as one more fact instead of actually changing what's stored. Others fail to work out which stored memories the request covers [1]. OpenAI's own help page shows part of the problem. "Deleting a saved memory prevents it from being used in future personalization," it says, "but it does not remove mentions of that information from past conversations." And ChatGPT can also draw on chat history, which is controlled by a separate setting [2]. The company points users who don't want a chat stored or used to its "temporary chat" mode, which it says does not create or update memories [2].

**What to do now.** Don't count on a chatbot agreeing to forget something. Check the memory settings and delete the entry yourself. If a conversation includes your Social Security number, your kids' names or your bank details, start it in temporary mode or don't type those things in at all.

**Commentary.** A chatbot saying "Got it, I've forgotten that" when it hasn't is not a small bug. It's a false statement about your own data. The founders put the right to be "secure in their persons, houses, papers, and effects" into the Fourth Amendment as a limit on government. Today the papers sit on company servers, and a federal agency with a subpoena can get at whatever is still there. Data that stays on a server after you asked for it to be deleted is data a court can order handed over. The fix doesn't need a new regulator. It needs companies to make "forget" actually delete, and to tell users the truth when it doesn't.

Sources:
1. MemCtrl: Do users have control over their agent's memory? (arXiv:2612.16892) | arXiv (Tong, Zhang, Shafran, Tramèr, Shokri) | https://arxiv.org/abs/2612.16892 | Primary: June 1 ChatGPT case study, 67% of 24 / 28% of 18 fields, Incognito/Forget/Withhold, Sept. 16–24 testing, 39.4%–64.7%, 131 instructions, failure points; preprint status
2. Memory FAQ | OpenAI Help Center | https://help.openai.com/en/articles/8590148-memory-faq | Company statement: deleting a saved memory doesn't remove mentions in past chats; chat-history setting; temporary chats don't create or update memories

Evidence:
- quote: No system reliably follows all three types of instructions — MemCtrl paper, arXiv:2612.16892
- quote: Deleting a saved memory prevents it from being used in future personalization, but it does not remove mentions of that information from past conversations. — OpenAI Help Center
