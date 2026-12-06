+++
date = '2026-12-06'
title = 'AI Daily Digest — 2026-12-06'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **Anthropic and OpenAI say they were the labs behind the NSA's encryption warning.** In a [joint statement](https://www.anthropic.com/news/joint-statement-cryptography) published Saturday, the two companies say they found weaknesses "in the underlying mathematics" of some internet cryptography while testing unreleased models. They are pulling their own post-quantum migration forward to the first half of 2027, and they won't publish methods or timelines. Coverage split along familiar lines. [TechCrunch](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/) quotes Zeynep Tufekci calling it "a maybe of a maybe of a maybe squared," [Gizmodo](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464) calls it vagueposting, and [Zvi Mowshowitz](https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography) says it shows "AI will figure things out, in ways you did not anticipate."
- **Markets are pricing the threat even without details.** [Bitcoin fell below $41,000](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html) early Saturday, about half its level on Nov. 4. Standard Chartered cut its 2027 forecast from $200,000 to $100,000, and [Binance launched a $10 million program](https://indianexpress.com/article/technology/tech-news-technology/binance-launches-10-million-program-to-help-crypto-prepare-for-ai-driven-encryption-threats-10993586/) for post-quantum work. [John D. Cook](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) reports a more specific rumor: the attack would cut elliptic-curve security from N/2 to N/3 bits, which would leave a 256-bit key with about 85 bits of security.
- **Security officials say AI-driven cyber conflict has already started.** MI6 chief Blaise Metreweli told the [Doha Forum](https://www.cnbc.com/2026/12/05/british-spy-chief-warns-of-ai-catastrophic-risks-cyber-disruption.html) that with "imminent recursive self-improvement" the world needs mechanisms to keep AI from surging beyond human oversight. U.K. Prime Minister Andy Burnham said the Department for Work and Pensions attack was "AI-enabled." The [New York Times](https://indianexpress.com/article/technology/tech-news-technology/aided-by-ai-china-is-said-to-have-hacked-several-us-agencies-10993597/) reports that U.S. officials now believe China-linked hackers using an AI tool called Artex were most likely behind intrusions at the CIA, the FBI's National Crime Information Center and the Agriculture Department.
- **Nvidia missed its 10-Q deadline, and investors are uneasy.** [CNBC](https://www.cnbc.com/2026/12/05/nvidia-10-q-delay-investors.html) says investors want the filing to show whether Huang's testimony matches the company's books. CNBC's [read of the House transcript](https://www.cnbc.com/2026/12/05/nvidia-ceo-huang-said-he-couldnt-recall-key-details-about-megaspeed.html) adds that, according to documents it reviewed, Nvidia chips trained the AI of an Iranian-owned Chinese satellite that targeted U.S. bases.
- **Work and the local backlash.** In a [Gallup survey](https://fortune.com/2026/12/06/employers-communication-skills-entry-level-hires-ai-gallup/), employers ranked AI-tool skills last of eight for entry-level hires, at 30% against 83% for communication. A switchgear maker [argues](https://fortune.com/2026/12/06/data-center-ballot-measures-voters-tariffs-community-benefits-prism-power/) that data centers have a credibility problem: 40 of last month's 41 local ballot measures went against them. On the developer side, [Theo](https://www.youtube.com/watch?v=DkNUoPbqdQ4) makes the case that agent prompts "should feel a little delusional."

---

## Analysis & Opinion

### [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) — Anthropic

The [statement](https://openai.com/index/joint-statement-recent-advances-cryptography) was published on both companies' sites on Dec. 5. It says researchers at each lab "separately found weaknesses in some of the cryptography that protects the internet" while testing unreleased models. The labs say the weaknesses "are in the underlying mathematics and have always existed," do not affect NIST's post-quantum standards, are not an immediate public threat, and are "unrelated to Anthropic's recent papers on lattice cryptography." Both companies reported the findings to the U.S. government, consulted with it on "what to disclose and when," and confirm these are the discoveries behind the government's Dec. 2 announcement. They are moving their own migration "from several years out to the first half of 2027," with critical systems finishing earlier. They have "restricted access to these findings, tightened security around our most capable models, and are not publishing our methods or exact discovery timelines," and are adding safeguards so their commercial and internal models can't help develop new attacks on widely used cryptography. Citing Shafi Goldwasser, the statement argues that slowing legitimate research won't stop adversaries, and it notes that "American labs are not the only research labs." [The Verge](https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography) points out the NSA's warning that adversaries are likely already collecting encrypted data to decrypt later.

### [OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/) — TechCrunch

Anthony Ha recaps how the week escalated. First came the NSA advisory citing "recent advancements in Super Intelligence." Next, nine companies, including Amazon, Apple, Google, Meta and Microsoft, signed a statement backing a faster post-quantum transition. Cloudflare CEO Matthew Prince then posted that people should assume "anything that uses RSA or Elliptic Curve cryptography" could be affected, and in a since-deleted reply said "There are things worse than that." Sociologist Zeynep Tufekci called it a "fake" freakout based on "a maybe of a maybe of a maybe squared," while still saying the industry needs "accountability, standards, monitoring and liability." Ha notes the labs now draw a line between "slowing legitimate research" (which they oppose) and "pacing the frontier" (which they support).

### [OpenAI and Anthropic say their discovery prompted US encryption warning](https://www.bbc.co.uk/news/articles/ckreg03197ygo) — BBC News

The BBC covers the U.K. response. Downing Street said Britain has "some of the strongest defences in the world," urged the public to keep devices updated, and said there is "no imminent risk." Prime Minister Andy Burnham said he believed "we all need to be concerned" about the speed of AI development but not "alarmed." The piece also explains why post-quantum migration was already NSA guidance and why the labs' statement only changes how urgent it is.

### [OpenAI and Anthropic Are Vagueposting About Cryptography Again](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464) — Gizmodo

Mike Pearl calls this the companies "apparently saying, it was us, and trust us that the discoveries are real, but we're not going to tell you what they are either." He notes that nothing in the statement or the NSA guidance suggests progress on quantum computing itself. His takeaway is that things already due to happen "soonish need to happen soonerish."

### [AI Makes Breakthroughs in Cryptography](https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography) — Zvi Mowshowitz

Zvi's timeline runs from Scott Aaronson's Nov. 25 post to Martin Shkreli's Dec. 4 P=BQP troll, which Mark Chen denied. His conclusion: "Our systems are less secure than we expected, and will remain secure for less time than we expected," although reports that encryption was "cracked" are wrong. He reprints the recommendations of the Cryptography Incident Review Group, a group of 20+ cryptographers. They recommend continuing the NIST migration at the highest security level each application allows, using hybrid schemes, and standardizing more diverse public-key systems. They also ask frontier labs to share "what they tried, which systems resisted attack, and how much effort they devoted to each."

### [Cryptography rumors are getting more specific](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) — John D. Cook

Cook reports speculation that a new algorithm cuts an N-bit elliptic-curve key's security "from N/2 bits to N/3 bits" with "nothing has changed regarding RSA." In that case 256-bit ECC would offer about 85 bits of security instead of 128. He estimates a single attack would cost $10 million to $1 billion in energy, "a lake" brought to a boil. He notes that P-384, which the NSA has recommended for years, would then provide exactly the 128 bits people thought P-256 had. This is a rumor; neither lab has confirmed which algorithms are affected.

### [Bitcoin falls below $41,000 on AI encryption fears](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html) — CNBC

Bitcoin touched $40,906.74 early Saturday, its lowest level since January 2024 and about 50% below Nov. 4. Standard Chartered's Geoff Kendrick wrote that "decentralised governance makes coordination more difficult" for a security upgrade and cut the bank's 2027 forecast in half, to $100,000. CNBC notes that Bitcoin's last protocol upgrade took three years to complete, and that Strategy is down 50% in a month. Separately, [Binance launched a $10 million fund](https://indianexpress.com/article/technology/tech-news-technology/binance-launches-10-million-program-to-help-crypto-prepare-for-ai-driven-encryption-threats-10993586/) for research and tools to prepare crypto for AI-driven encryption threats (Reuters).

### [British spy chief warns of AI 'catastrophic risks,' cyber disruption](https://www.cnbc.com/2026/12/05/british-spy-chief-warns-of-ai-catastrophic-risks-cyber-disruption.html) — CNBC

In her Doha Forum speech, MI6 chief Blaise Metreweli said the agency tracks "emerging, potentially catastrophic risks," including rogue actors using AI to build chemical, biological or autonomous weapons, or to attack critical infrastructure and the cryptography that underpins the global economy. "With imminent recursive self-improvement, we must have the mechanisms in place to ensure AI capabilities don't surge beyond our ability to oversee or control them," she said. She told the world to prepare for "a period of broad, complex cyber disruption ahead," urged labs to open their models to testing and keep humans in key decisions, and said the U.K. will use its G20 presidency to push for a global agreement. "A model released anywhere can pose a risk everywhere." CNBC adds that Burnham said the DWP cyberattack, which still has services offline a week later, was "AI-enabled."

### [Aided by AI, China is said to have hacked several US agencies](https://indianexpress.com/article/technology/tech-news-technology/aided-by-ai-china-is-said-to-have-hacked-several-us-agencies-10993597/) — The New York Times (via Indian Express)

U.S. officials say they are now more confident that China-affiliated hackers using an advanced AI hacking tool called Artex were "most likely" behind recent intrusions. The targets included an unclassified CIA open-source intelligence system, the FBI's National Crime Information Center and the Agriculture Department. It is unclear how deep the breaches went. Officials say it was the burst of successful intrusions in so many places at once that looked unusual, and that it suggests AI is making entry easier. Atlantic Council fellow Dakota Cary: "When a new tool offers a better way to hack, they're often some of the first hackers to deploy it." The piece contrasts official warnings with President Trump's dismissal of the disruptions: "It's life."

### [Nvidia's 10-Q delay adds to investor anxiety over Huang testimony](https://www.cnbc.com/2026/12/05/nvidia-10-q-delay-investors.html) — CNBC

Nvidia missed Friday's deadline for its 10-Q. Investors want the filing to show whether Huang's testimony lines up with the company's audited accounts. Westwood Capital's Dan Alpert thinks Nvidia is "scared at this point to make a statement that they know to be now untrue." [Reuters](https://indianexpress.com/article/technology/tech-news-technology/nvidia-delays-10-q-admits-management-failings-as-scrutiny-over-huang-mounts-10993593/) adds that Nvidia plans to file within the five-day extension and that PwC's internal-controls report should no longer be relied upon. It also reports that Trump is still backing Huang: "So far, I haven't seen anything that would make him leave the company."

### [Nvidia CEO Huang said he couldn't recall key details about Megaspeed](https://www.cnbc.com/2026/12/05/nvidia-ceo-huang-said-he-couldnt-recall-key-details-about-megaspeed.html) — CNBC

The 253-page House transcript shows Huang couldn't say how many GPUs Megaspeed bought, who Nvidia's biggest Southeast Asian customer was, or why Megaspeed went on the no-sell list ("nobody asked me"). He now acknowledges "chip diversion and smuggling" while insisting Nvidia complied with export law: "My state of mind at the time was my state of mind." The new detail is that documents reviewed by CNBC show Nvidia AI chips were used to train the AI of an Iranian-owned Chinese satellite that targeted U.S. military bases in the Middle East.

### [AI notetakers are attending office meetings. Legal risks are rising](https://www.cnbc.com/2026/12/05/ai-notetaker-workplace-legal-risks.html) — CNBC

Otter.ai and Granola face proposed class actions alleging their notetakers recorded meeting participants without consent. In Otter's case, a federal judge let the core wiretap, privacy and biometric claims proceed in August, although none of the allegations has been proven. California generally requires every party's consent to record a confidential conversation, and Illinois can treat voiceprints as biometric data. Former DOJ prosecutor Mark Rasch puts it bluntly: "Appearing in the attendee list is not consent, and the host's consent does not cover non-users who never signed up." Employment lawyers add that transcripts create discovery, privilege and accuracy risks. Hanson Bridgett's Ryan Eddings warns: "The convenience of an AI notetaker today could become a significant litigation headache tomorrow."

### [Employers ranked AI tool skills last of 8 in a Gallup survey](https://fortune.com/2026/12/06/employers-communication-skills-entry-level-hires-ai-gallup/) — Fortune

Gallup and Lumina Foundation surveyed 2,500 U.S. hiring decision-makers in August. 83% called communication "very important" for entry-level hires, against 30% for using AI tools effectively, which ranked last of eight skills. 68% said AI has changed what they look for. Those who named AI skills cited writing prompts and verifying AI output. Seramount's Steve Pemberton points to the "irony of automation": the more routine work goes to machines, the more firms depend on humans when something goes wrong. Fortune links this to a GMAC finding that one in three employers are replacing entry-level roles with AI while still putting human skills first.

### [America's data center industry doesn't have a communications problem. It has a credibility problem](https://fortune.com/2026/12/06/data-center-ballot-measures-voters-tariffs-community-benefits-prism-power/) — Fortune

Writing as a supplier of data-center switchgear, Adhum Carter Wolde-Lule notes that voters rejected the industry in 40 of last month's 41 local ballot measures. An NBC exit poll found 56% called AI and data centers a major or crucial factor in their congressional vote. He cites a Cornell study in Nature Energy that found data centers covered only 38% of the $8.25 billion in grid costs tied to their growth in 2025, with most of the rest falling on residents. He also notes that EPRI's figures disagree. His fix is to offer Ohio-style minimum-payment tariffs up front (a new data center pays for at least 85% of contracted capacity for up to 12 years), even though Amazon, Google, Microsoft and Meta fought Ohio's rule. Developers should also bring signed community-benefit money to the town before rezoning. A typical facility employs about 50 people once it's running, so jobs aren't the honest pitch. In Wilmington, Ohio, residents overturned all four data-center rezonings by about 80–20.

### [How AI is changing engineering's jobs, routine work and career ladder](https://www.cnbc.com/2026/12/06/ai-engineering-jobs-career-work.html) — CNBC

Drones with AI crack detection now do most of a bridge inspection, leaving a human to decide what needs a closer look. Bentley Systems' Mark Coates says the judgment comes from experience: "We just don't take AI as gospel." The industry hopes the shift helps hiring: 76% of U.K. engineering employers report skills gaps.

### [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) — Tornike O.

The post traces several "organic" viral AI launches on X back to the agency Doomers AI, whose pricing guide now says launches "start at $200,000." The method is one checkable claim, 80–100 seeded creator posts in the first hour, and a second wave six hours later, all timed to how X's ranker rewards early engagement. The paid posts do carry X's Paid Partnership label. It's a useful reminder to discount launch-day hype in your feed.

### [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) — Consumer Rights Wiki

The wiki documents apps that refuse to run on GrapheneOS and LineageOS because they require Google-certified devices, from Volkswagen's car app to the EU Digital Identity Wallet. GrapheneOS argues that standard hardware attestation would be stronger, and that apps "are enforcing Google's business interests rather than security."

## New Products & Tools

### [Tidal Is Building a Safe Haven From AI Music Slop](https://www.wired.com/story/tidal-is-building-a-safe-haven-from-ai-music-slop/) — Wired

Starting Dec. 9, Tidal will remove an estimated 29 million tracks it judges likely fully AI-generated and will reject new ones on upload, using Ircam Amplify's detector, which claims a false-positive rate below 0.02%. Around 43% of recent submissions, about 85,000 a day, were flagged, and 96% of those were never played. YouTube, by contrast, only [cut fully AI tracks from subscription payouts](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/).

### [Pebble's $75 ring puts AI agents at your fingertips](https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/) — TechCrunch

The Index 01 is a 5-gram push-to-talk ring with no charger. Its battery holds 12 to 15 hours of recording in total, which works out to years of short notes. It can route notes to Notion or Obsidian, or through MCP and webhooks to ChatGPT, Claude or other agents.

### [Datasette Agent — an AI assistant for analyzing data in SQLite](https://simonwillison.net/2026/Dec/5/datasette-agent/) — Simon Willison

Simon Willison demos Datasette Agent, which explores SQLite data and can annotate charts. A preview instance is open at agent.datasette.io (GitHub sign-in).

### [FreeBSD 15.2 Release Delayed Due To AI-Driven Security Advisories & Other Fixes](https://www.phoronix.com/news/FreeBSD-15.2-RC2) — Phoronix

FreeBSD 15.2-RELEASE was due Dec. 8, but last-minute security advisories and other fixes pushed out an RC2 and another week of testing. (Phoronix blocks automated fetches, so this summary comes from its RSS feed.)

## Interviews & Conversations

### [Your prompts should feel delusional](https://www.youtube.com/watch?v=DkNUoPbqdQ4) — Theo - t3.gg (23:39)

*Transcript-based summary.* Theo builds on a tweet that reads "Your prompts should feel a little delusional." He walks through real T3 Code examples. A test purge removed almost 260,000 lines in under two hours, and an "80%" target cut thread-load payloads by 85% (8.5 MB to 1.2 MB). His best example is app resume speed: Opus and Fable stalled at 8–30% improvement, while Google's Neon came back after 12 hours with an 86% gain. When he asked Fable why, it admitted "I never even built a bench" for the case he had reported. His rules: give agents real ways to verify work ("the agent will gladly work indefinitely on crazy things as long as there's some end goal that it can validate against"), and treat a huge unmergeable PR as an exploration. In this case Neon's 36,000-line PR became a 300-line PR that kept most of the win. He also argues models underestimate what is now feasible because their training data "is from a world before most of this was possible."

---

## References

1. [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) — Anthropic, 2026-12-05 [blog]
2. [Joint statement from OpenAI and Anthropic on recent advances in cryptography](https://openai.com/index/joint-statement-recent-advances-cryptography) — OpenAI, 2026-12-05 [blog]
3. [OpenAI and Anthropic found 'weaknesses' in internet cryptography](https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptography) — The Verge (Terrence O'Brien), 2026-12-05 [blog]
4. [OpenAI and Anthropic say newfound cryptography vulnerabilities 'aren't an immediate threat'](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/) — TechCrunch (Anthony Ha), 2026-12-05 [blog]
5. [OpenAI and Anthropic say their discovery prompted US encryption warning](https://www.bbc.co.uk/news/articles/ckreg03197ygo) — BBC News (Harriet Whitehead), 2026-12-05 [blog]
6. [OpenAI and Anthropic Are Vagueposting About Cryptography Again](https://gizmodo.com/openai-and-anthropic-are-vagueposting-about-cryptography-again-2000849464) — Gizmodo (Mike Pearl), 2026-12-05 [blog]
7. [AI Makes Breakthroughs in Cryptography](https://thezvi.substack.com/p/ai-makes-breakthroughs-in-cryptography) — Zvi Mowshowitz, 2026-12-05 [blog]
8. [Cryptography rumors are getting more specific](https://www.johndcook.com/blog/2026/12/05/dlp-attack/) — John D. Cook, 2026-12-05 [blog]
9. [Bitcoin falls below $41,000 on AI encryption fears](https://www.cnbc.com/2026/12/05/bitcoin-ai-encryption-quantum-risk.html) — CNBC (John Melloy), 2026-12-05 [blog]
10. [Binance launches $10 million program to help crypto prepare for AI-driven encryption threats](https://indianexpress.com/article/technology/tech-news-technology/binance-launches-10-million-program-to-help-crypto-prepare-for-ai-driven-encryption-threats-10993586/) — Reuters via Indian Express, 2026-12-06 [blog]
11. [British spy chief warns of AI 'catastrophic risks,' cyber disruption](https://www.cnbc.com/2026/12/05/british-spy-chief-warns-of-ai-catastrophic-risks-cyber-disruption.html) — CNBC, 2026-12-05 [blog]
12. [Aided by AI, China is said to have hacked several US agencies](https://indianexpress.com/article/technology/tech-news-technology/aided-by-ai-china-is-said-to-have-hacked-several-us-agencies-10993597/) — The New York Times via Indian Express, 2026-12-06 [blog]
13. [Nvidia's 10-Q delay adds to investor anxiety over Huang testimony](https://www.cnbc.com/2026/12/05/nvidia-10-q-delay-investors.html) — CNBC (Tobias Burns), 2026-12-05 [blog]
14. [Nvidia delays 10-Q, admits management failings as scrutiny over Huang mounts](https://indianexpress.com/article/technology/tech-news-technology/nvidia-delays-10-q-admits-management-failings-as-scrutiny-over-huang-mounts-10993593/) — Reuters via Indian Express, 2026-12-06 [blog]
15. [Nvidia CEO Huang said he couldn't recall key details about Megaspeed](https://www.cnbc.com/2026/12/05/nvidia-ceo-huang-said-he-couldnt-recall-key-details-about-megaspeed.html) — CNBC (Azhar Sukri), 2026-12-05 [blog]
16. [AI notetakers are attending office meetings. Legal risks are rising](https://www.cnbc.com/2026/12/05/ai-notetaker-workplace-legal-risks.html) — CNBC (Kevin Williams), 2026-12-05 [blog]
17. [Employers ranked AI tool skills last of 8 in a Gallup survey](https://fortune.com/2026/12/06/employers-communication-skills-entry-level-hires-ai-gallup/) — Fortune (Bilin Lin), 2026-12-06 [blog]
18. [America's data center industry doesn't have a communications problem. It has a credibility problem](https://fortune.com/2026/12/06/data-center-ballot-measures-voters-tariffs-community-benefits-prism-power/) — Fortune (Adhum Carter Wolde-Lule), 2026-12-06 [blog]
19. [How AI is changing engineering's jobs, routine work and career ladder](https://www.cnbc.com/2026/12/06/ai-engineering-jobs-career-work.html) — CNBC, 2026-12-06 [blog]
20. [Your Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) — Tornike O., 2026-12-05 (via HN) [blog]
21. [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) — Consumer Rights Wiki, 2026-12-05 (via HN) [blog]
22. [Tidal Is Building a Safe Haven From AI Music Slop](https://www.wired.com/story/tidal-is-building-a-safe-haven-from-ai-music-slop/) — Wired (Reece Rogers), 2026-12-06 [blog]
23. [YouTube says it's cutting off 'fully AI' tracks from subscription payouts](https://techcrunch.com/2026/12/05/youtube-says-its-cutting-off-fully-ai-tracks-from-subscription-payouts/) — TechCrunch, 2026-12-05 [blog]
24. [Pebble's $75 ring puts AI agents at your fingertips](https://techcrunch.com/2026/12/05/pebbles-75-ring-puts-ai-agents-at-your-fingertips/) — TechCrunch (Ivan Mehta), 2026-12-05 [blog]
25. [Datasette Agent — an AI assistant for analyzing data in SQLite](https://simonwillison.net/2026/Dec/5/datasette-agent/) — Simon Willison, 2026-12-05 [blog]
26. [FreeBSD 15.2 Release Delayed Due To AI-Driven Security Advisories & Other Fixes](https://www.phoronix.com/news/FreeBSD-15.2-RC2) — Phoronix, 2026-12-05 [blog]
27. [Your prompts should feel delusional](https://www.youtube.com/watch?v=DkNUoPbqdQ4) — Theo - t3.gg, 2026-12-05 [video]
