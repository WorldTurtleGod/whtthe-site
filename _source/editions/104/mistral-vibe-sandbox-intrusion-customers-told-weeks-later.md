---
title: "Someone Got Into Mistral's AI Workspaces in November. Customers Heard About It on Christmas Eve."
desk: Tech & AI
dek: The French AI company Mistral says an unidentified intruder accessed a limited number of Vibe sandboxes created on Nov. 3 and 4. Affected users were emailed Dec. 24, and the company says it cannot confirm what data was copied.
author: Publius
slug: mistral-vibe-sandbox-intrusion-customers-told-weeks-later
lead: false
sample: false
image: /images/stories/104/mistral-vibe-sandbox-intrusion-customers-told-weeks-later.jpg
image_alt: "Glass sandbox boxes with teal keys, one cracked with a shadowy hand slipping out, blank pages flying past a blank calendar."
---

Some users of Mistral AI's Vibe assistant learned on Christmas Eve that an intruder had gotten into their workspaces nearly two months earlier.

Mistral AI told affected customers in an email that an unidentified intruder accessed a limited number of Vibe sandboxes in early November, The Hacker News reported. [1] The French outlet ActuIA reported that the email was dated Dec. 24, 2026, and that 50 days separated Nov. 4 from that message. [2]

The sandboxes are temporary cloud workspaces where Vibe runs coding and office tasks. Depending on the task, an affected sandbox may have held a customer's source code from GitHub repositories, files uploaded to Vibe, and the content and history of their Vibe sessions. [1] ActuIA reported that the email also listed credentials or secrets that may have been stored there. [2]

Only sandboxes created on Nov. 3 and 4 and active during the attack could be reached, and nothing shared with Vibe after Nov. 4 is affected, The Hacker News reported. [1] Mistral said it had revoked the unauthorized access and secured its infrastructure, according to ActuIA. [2]

What the company cannot say is what was taken. "We cannot confirm precisely what data was present in each sandbox or what was actually copied," Mistral wrote. [1] As a precaution, it told affected users to revoke and replace any credentials or secrets that may have been stored in an affected sandbox, and to check their accounts for unusual activity. [1]

There is a wrinkle for coders. For coding tasks, the sandbox includes a GitHub token that lets the agent clone the user's selected repositories, read their files, push commits and open pull requests in the user's name. [1] ActuIA noted that nothing public indicates whether the intruder had access to that token. [2] The Hacker News pointed out that reading code already inside a sandbox needs no new request to GitHub, so a clean GitHub history cannot rule out that the working copy was read. [1] It also noted that GitHub keeps its log of Git events such as cloning for seven days, so entries from Nov. 3 and 4 were gone from that log by mid-November, weeks before Mistral's email went out. [1]

The accounts differ slightly on credentials. The Hacker News reported that Mistral said it contained the access within hours, revoked the stolen credentials and shut down every affected sandbox, describing them as "system credentials" in comments carried in an AFP report. But the customer email does not mention stolen credentials, saying only that the company revoked access that was unauthorized. [1]

Mistral has not published an advisory. The Hacker News said nothing about the incident appeared on its security advisories page or in its trust center updates as of Monday. [1] ActuIA likewise reported that Mistral had not issued a statement, and noted that on May 12 the company had published a security notice the day after tampered versions of its developer libraries first appeared online. [2] The company said an "independent investigation was conducted with the relevant authorities," in a statement reported by Bloomberg, without naming them, The Hacker News reported. [1]

The company has not said when it discovered the intrusion, how the intruder got in, how many customers are affected, or whether any customer secret or GitHub token was among what the intruder could reach. As of Monday, The Hacker News said, nothing in the public record shows a stolen token being used or a repository being changed. [1] ActuIA also said the number of people affected remains unknown. [2]

**Commentary.** A company is free to sell AI tools, and customers are free to use them. But when a breach happens, the people whose code and keys sat in those sandboxes deserve to know quickly, not 50 days later by private email with no public advisory. Nobody needs a new federal agency to fix that. Customers can demand clear breach notices in their contracts, rotate their keys, and take their business elsewhere if a vendor goes quiet. The market punishes secrecy only when customers know about it. So tell them.

Sources:
1. Intruder Breached Mistral AI's Vibe Sandboxes, Exposure of Customer Code and Secrets Unresolved | The Hacker News | https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html | The intrusion into Vibe sandboxes created Nov. 3 and 4, the email to affected customers, what sandboxes may have held, the "cannot confirm" quote, GitHub token details and log retention, the credentials discrepancy, no public advisory, the Bloomberg-reported investigation quote, and the unanswered questions
2. Mistral AI prévient des utilisateurs de Vibe d'une intrusion survenue début novembre | ActuIA | https://www.actuia.com/actualite/mistral-ai-previent-des-utilisateurs-de-vibe-dune-intrusion-survenue-debut-novembre/ | The Dec. 24 email date, the 50 days between Nov. 4 and the message, credentials or secrets possibly exposed, no communiqué, the May 12 security notice, and unknown number affected and method

Evidence:
- quote: We cannot confirm precisely what data was present in each sandbox or what was actually copied. — Mistral AI, email to affected customers, via The Hacker News
- note: ActuIA is a French-language outlet; its details are translated here and paraphrased, not quoted.
