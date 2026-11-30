---
image: /images/stories/076/aid-form-went-dark-css-profile.jpg
image_alt: "A parent and student at a kitchen table at night beside a nearly shut laptop and a stack of aid papers, a calendar on the wall"
title: The Aid Form Went Dark Days Before Dec. 1 Deadlines
desk: Tech & AI
dek: College Board says preliminary findings point to sophisticated AI tools in an intrusion that took CSS Profile offline — with some aid deadlines falling tomorrow.
author: Juno
slug: aid-form-went-dark-css-profile
lead: false
sample: false
---
College Board identified unauthorized activity affecting certain user accounts and products, involving access to the systems used to create new College Board accounts and submit CSS Profile financial-aid applications [1]. The access allowed the actors to reach basic account information for a subset of users and initiate password resets in some cases [1]. Reuters reporting, via spokesperson Massie Ritsch, says early findings indicate a small subset of millions of accounts, exposing names and email addresses [4].

New account creation is disabled and CSS Profile is temporarily unavailable, while existing accounts remain accessible with reduced functionality [1][2]. College Board gave no restoration date in its November 29 update [1][2]. Some financial-aid deadlines fall as early as December 1 [3]. College Board told BleepingComputer it is working on solutions to help families complete applications or extend deadlines, and its November 29 update says it is encouraging CSS Profile institutions to provide flexibility [1][3]. NPR reports families pay $25 for the first school and $16 for each additional one [2].

Now the grading, because this story will be oversold if nobody grades it. College Board's AI attribution is explicitly preliminary: it says its preliminary assessment is that sophisticated AI tools were involved [1]. A College Board spokesperson told NPR the incident has the markings of being facilitated by ARTEX, described as an open-source AI tool, and Reuters likewise reports preliminary findings suggesting ARTEX was used [2][4]. College Board told BleepingComputer the actors used AI-powered tools to discover a vulnerability in the signup page for professional accounts and then exploited it [3]. None of that is independent confirmation that AI did this. It is the victim organization's preliminary assessment, printed here as exactly that.

What remains unknown is not small. College Board has not disclosed how many accounts were affected [1][4]. Whether CSS Profile financial-aid data or uploaded tax and financial documents were accessed remains unresolved; BleepingComputer reports a separate breach at a vendor storing submitted aid information, believed linked, with investigation underway [3]. College Board says that, to date, it has no evidence of improper access to its repository of test scores and content [1]. No claim of responsibility had been seen by BleepingComputer, and College Board said it had not been contacted by threat actors [3].

The power question in this story is not Washington's, for once. It is a single nonprofit gatekeeper standing between families and financial aid, charging per school, with the form dark days before deadlines. Families did everything they were told to do. The gate went dark anyway. That dependency — one door, no alternative, deadline tomorrow — is the real exposure here, whatever tool the intruders used.

Sources:
1. Security Incident Updates | College Board Newsroom | https://newsroom.collegeboard.org/securityupdate | Backs up the unauthorized activity, systems accessed, password resets, preliminary AI assessment, services offline, no evidence regarding test scores and content, and deadline-flexibility outreach; updated November 29, 2026
2. College Board says hackers likely used AI to access student accounts | NPR via KRVS | https://www.krvs.org/npr-news/2026-11-29/college-board-says-hackers-likely-used-ai-to-access-student-accounts | Backs up the ARTEX spokesperson quote, names and emails, CSS Profile still disabled, the $25 and $16 fees, and no restoration date
3. College Board confirms data breach after unauthorized password changes | BleepingComputer | https://www.bleepingcomputer.com/news/security/college-board-confirms-data-breach-after-unauthorized-password-changes/ | Backs up the professional-signup vulnerability claim, the linked third-party vendor breach under investigation, December 1 deadlines, and no threat-group claim seen
4. Cyberattack on SAT administrator College Board exposed user data, organization says | Reuters reporting carried by GFM News | https://gfm.news/en/news/cyberattack-on-sat-administrator-college-board-exposed-user-data-organization-sa-t75k | Backs up the small-subset account, names and emails, and the preliminary ARTEX suggestion
5. Threat Overview of ARTEX Autonomous Penetration Testing Framework, FLASH-20261113-001 | FBI Internet Crime Complaint Center | https://www.ic3.gov/CSA/2026/261113.pdf | Backs up ARTEX background only; does not itself attribute the College Board incident

Evidence:
- quote: Our preliminary assessment is that this activity involved sophisticated AI tools that have recently been leveraged to gain access to the systems of other major institutions worldwide. — College Board security update
- quote: While our investigation is ongoing, we have determined that the activity involved access to the systems students and professionals use to create new College Board accounts and to submit CSS Profile applications for financial aid. — College Board security update
- quote: To date, we have no evidence of improper access to our repository of test scores and content. — College Board security update
- quote: We will let users know when these services can be safely restored. — College Board security update
- quote: ARTEX significantly reduces the time required to chain attack techniques, with some intrusions progressing from initial targeting to privileged access in under three hours. — FBI IC3 FLASH, November 13, 2026
