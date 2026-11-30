+++
date = '2026-11-30'
title = 'AI Daily Digest — 2026-11-30'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **Cryptographers are getting ready for an AI-found encryption break.** Andrew Curran reported that Anthropic presented "a major breakthrough in theoretical cryptanalysis" at an invitation-only MIT CSAIL lattice workshop on November 17. On Sunday the workshop's public program renamed its "Understanding the Anthropic results" panel to "Discussion". Twenty-one cryptographers have formed a Cryptography Incident Review Group to advise "on how to disclose a break". Scott Aaronson says he has "specific information" that the coming result "will not lead to imminent danger for any currently deployed cryptosystems". Anthropic has published nothing. ([Rundown](https://therundownai.beehiiv.com/p/encryption-may-be-ai-next-math-target), [Aaronson](https://scottaaronson.blog/?p=10387), [Semafor](https://www.semafor.com/article/11/29/2026/ai-math-cyber-progress-raises-encryption-fears))
- **Jensen Huang faces Congress this week.** He testifies behind closed doors to three House committees on Tuesday and in public to Senate Banking on Thursday, over an affair with Alice Huang, a former Megaspeed executive whom US intelligence suspects of spying for China. Rep. Michael McCaul calls it "borderline espionage". Separately, CNBC reports a new BIS rule that shuts the overseas-data-center loophole Chinese labs used to rent Nvidia chips. ([CNBC](https://www.cnbc.com/2026/11/30/jensen-huang-congress-hearings-nvidia-china.html), [Fortune](https://fortune.com/2026/11/30/borderline-espionage-nvidia-jensen-huang-tim-teter-congress-committees/), [CNBC](https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html))
- **A LessWrong essay criticises Anthropic's strategy in detail.** "Comments on Anthropic's Strategy" (144 karma) argues the lab's revealed plan is to "race as fast as possible to the most capable AI it thinks it can control" and then burn its lead on alignment. The author doubts the lead will exceed a month. ([LessWrong](https://www.lesswrong.com/posts/pGey3PcpSkEhoKrnW/comments-on-anthropic-s-strategy))
- **An AI-automated campaign stole 50,000 credentials.** CloudSEK traced a ten-day "React2Keys" campaign that hit unpatched Next.js servers at 400 organisations. Among the secrets it took were Anthropic, OpenAI and Gemini API keys. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/))
- **An anti-AI "freeze" campaign is spending seven figures.** Irreplaceable modelled the campaign on the 1980s Nuclear Freeze. It is pushing local resolutions and a federal moratorium on frontier AI. ([Semafor](https://www.semafor.com/article/11/30/2026/anti-ai-group-launches-new-campaign))

## Analysis & Opinion

### [Encryption may be AI's next math target](https://therundownai.beehiiv.com/p/encryption-may-be-ai-next-math-target) — The Rundown AI

Today's Rundown leads with rumours that frontier labs hold math results that could weaken internet encryption. It reports that **21 cryptographers** have formed a body to review code-cracking advances and decide how a break would be made public. The group's site, [cirg.org](https://cirg.org/), says it will advise "on how to disclose a break, communicate with those affected, and plan for cryptographic resilience". Its members include Nadia Heninger, Justin Thaler and MIT's Vinod Vaikuntanathan. The Rundown says Vaikuntanathan called some of the online speculation "flat out wrong" but urged labs to point frontier AI at the field.

The trigger was an [Andrew Curran post](https://twitter.com/AndrewCurran_/status/2127127873802911864) on Sunday. It says Anthropic's results were presented on November 17 at the invitation-only Lattice Frontier Workshop at MIT CSAIL. The two-day program on [latticefrontier.org](https://latticefrontier.org/) included talks titled "Probing Lattices with AI Models" and "Automated Cryptanalysis of Digital Signatures" (Google DeepMind), plus a panel on "Public Perception and Responsible (Non)Disclosure" with two NIST researchers. A [commit to the site's repo](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) on Sunday afternoon renamed the second day's "Understanding the Anthropic results" panel to "Discussion". Anthropic has posted nothing on anthropic.com/research or red.anthropic.com. Treat the specifics as unconfirmed: we found no primary, and the stories rely on a tweet, a workshop agenda, and an anonymous expert quoted by the Financial Times via [Semafor](https://www.semafor.com/article/11/29/2026/ai-math-cyber-progress-raises-encryption-fears) ("We must expect that some of these methods will fail quickly and with little warning").

### [Every call](https://scottaaronson.blog/?p=10387) — Shtetl-Optimized (Scott Aaronson)

Aaronson's Thanksgiving post is a satirical dialogue with a finance-newsletter caller who asks whether "the AI labs broke RSA". It is the primary source for the line the Rundown quotes. He writes that he has "specific information that the labs will soon release a major breakthrough in theoretical cryptanalysis—which breakthrough, however, will not lead to imminent danger for any currently deployed cryptosystems". He adds that he is "forced to take such rumors seriously" about other, more dangerous breaks, "given how many previous rumors about mathematical breakthroughs at the labs have turned out to be correct". He also clears up a common confusion. The recent AI proofs that VP ≠ VNP are a step toward P ≠ NP, which "would ironically open up the first-ever possibility of proving modern cryptography secure". That is not the same as breaking it.

### [Comments on Anthropic's Strategy](https://www.lesswrong.com/posts/pGey3PcpSkEhoKrnW/comments-on-anthropic-s-strategy) — LessWrong (CA23)

This 38-minute frontpage essay is the most thorough recent critique of the lab. It argues that "Anthropic's revealed strategy is to race as fast as possible to the most capable AI it thinks it can control, pause to burn its lead on alignment research, and then finish the intelligence explosion to gamble on a pivotal act". Before attacking that plan, it makes a fair case for it. It notes that Anthropic's "models are obviously less prosaically misaligned than OpenAI's" and that the lab "has probably counterfactually improved some of the safety practices of its competitors". The object-level objections come next. The current race suggests Anthropic "will not end up with much lead to burn (i.e., <1 month)". Pausing late in an intelligence explosion is structurally hard. And nobody has said how the lab would know it had reached the most capable AI it can still control. The essay also attacks Anthropic's choice to play down existential risk in public, calling it a "dishonest public communications strategy" that resembles past power-seeking failures. The meta-level section adds that "Being at Anthropic reduces one's ability to seek truth" because of selection effects.

### [Preventing warning shots isn't what's wrong with prosaic alignment](https://www.lesswrong.com/posts/Gbsffo5YF4ABY2DZk/preventing-warning-shots-isn-t-what-s-wrong-with-prosaic) — LessWrong (Zephaniah Roe)

Zephaniah Roe answers a circulating argument: that prosaic alignment work could raise extinction risk because it suppresses the early "warning shots" that would build public support for a pause. Roe calls this "a lot of unnecessary, highly complex utilitarian thinking". A technique is worth doing if it scales to superintelligence and not worth doing if it doesn't. Any technique that does scale would also prevent warning shots, so the externality doesn't separate the two kinds of work.

### [Reclaiming AI for the Public Good](https://www.schneier.com/blog/archives/2026/11/reclaiming-ai-for-the-public-good.html) — Schneier on Security

In an essay first written for an MIT Press round table, Bruce Schneier argues that much of what we treat as natural features of AI are choices made by for-profit corporations. Chatbots are obsequious, for example, because they are "trained to provide an answer that will most satisfy the human, rather than the one that is correct". His remedies are liability for AI companies, breaking up tech monopolies, taxing and regulating away external harms, and "building public AI as an alternative to corporate AI".

### [Exclusive: Anti-AI group launches new campaign](https://www.semafor.com/article/11/30/2026/anti-ai-group-launches-new-campaign) — Semafor

Irreplaceable, a grassroots group that wants to freeze AI development, is launching a **seven-figure** campaign today modelled on the 1980s Nuclear Freeze. With UltraViolet, Public Citizen and Food and Water Watch, it will push local resolutions curbing AI and a federal moratorium on frontier development. It will also team up with groups that have already passed local limits on data centers, Flock cameras and AI in classrooms. Rep.-elect Will Lawrence (D-Mich.) backs it: "We're going to demand both parties act on an AI freeze."

### [Jensen Huang faces Congress this week. The embattled CEO is in for a rough ride](https://www.cnbc.com/2026/11/30/jensen-huang-congress-hearings-nvidia-china.html) — CNBC

Huang appears behind closed doors on Tuesday before the House Intelligence, China Select and Foreign Affairs committees, and in public before Senate Banking on Thursday. It is his first testimony since his affair with Alice Huang led to his resignation and his reinstatement 11 days later at President Trump's urging. Rep. Jim Himes framed the central question as "What information went from you to Alice Huang, and what influence came in the other direction?" [Fortune](https://fortune.com/2026/11/30/borderline-espionage-nvidia-jensen-huang-tim-teter-congress-committees/) adds that general counsel Tim Teter gives transcribed interviews on December 2, and quotes McCaul: "To me, it's borderline espionage". The [BBC](https://www.bbc.co.uk/news/articles/c6174w90yr4eo) notes three investigations are still open (Nvidia's own, a US probe of Megaspeed, and an FBI inquiry into Huang). The central concern is that Megaspeed, "the biggest buyer of Nvidia chips in South East Asia", could have funnelled advanced chips to China. On The Register's [Kettle podcast](https://www.theregister.com/ai-and-ml/2026/11/30/jensens-11-day-vacation-woke-people-up-to-the-fragility-of-the-ai-industry/5312215), the editors argue that the episode shows how much the US economy now hangs on a few AI CEOs.

### [The U.S. shut a chip loophole. Could China's AI momentum stall?](https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html) — CNBC

A BIS rule issued this month blocks Chinese firms from renting Nvidia chips in data centers outside China, mainly in Southeast Asia. Futurum's Nick Patience says it targets "the main workaround Chinese labs have relied on". Reuters has reported that Z.AI is behind schedule on its next flagship and that Moonshot expects longer development cycles. Patience expects the US–China frontier gap "to widen through 2027 until Huawei and other domestic chips arrive in sufficient volume". He also expects smaller open-weight models to suffer less, unless US labs' anti-distillation measures cut off the larger models they learn from. A separate [AI Lately analysis](https://ailately.com/articles/chip-smuggling-route-to-china) of four Justice Department cases counts **eleven people charged** since November 2025 and about **$974 million** in diverted chips and servers. All four cases follow the same route: a shell buyer, forged paperwork, then transit through Southeast Asia.

### [Nvidia-backed Sakana AI CEO says foundation models are among history's fastest-depreciating assets](https://www.cnbc.com/2026/11/30/nvidia-sakana-ai-foundation-models-depreciate.html) — CNBC

David Ha told CNBC that foundation models are "one of the fastest depreciating ... assets in human history". He also said AI-assisted research now makes training from scratch feasible on a smaller budget. Sakana plans to release an on-premises version of its Sawara model in 2027, with a larger version later that year.

### [Zendesk CEO says AI is already doing up to 90% of its customer service](https://fortune.com/2026/11/30/zendesk-ceo-says-ai-is-already-doing-up-to-90-of-its-customer-service-and-a-second-ipo-lurks-in-its-future/) — Fortune

Zendesk CEO Tom Eggemeier says that at the company's most advanced customers, AI agents resolve **80–90%** of support interactions. He expects AI-agent-to-AI-agent exchanges "could be the majority of interactions next year". Zendesk's own survey found **84%** of consumers still want a human option. Eggemeier argues the human share is shrinking because automated volume is exploding, not because jobs are being eliminated.

### ['Like Being Friends With Your Drug Dealer': Inside AA for AI](https://www.wired.com/story/like-being-friends-with-your-drug-dealer-inside-aa-for-ai/) — WIRED

WIRED sat in on Internet and Technology Addicts Anonymous (ITAA), a 12-step fellowship that now runs about 100 online and 30 in-person meetings a week. Members describe "the new AI wave" of people hooked on chatbots. One woman uses Claude for her whole eight-hour shift, then chats with ChatGPT for hours, and says: "I don't go to the gym, I'll cancel social events, I'll just sit in my apartment and talk to ChatGPT." Most health bodies don't recognise AI addiction. A small University of British Columbia study of Reddit posts found "typical reinforcement processes of behavioral addictions".

### [Lenny's Podcast: Coding is solved—now what do we do?](https://simonwillison.net/2026/Nov/29/lennys-podcast/) — Simon Willison

Simon Willison made his second Lenny's Podcast appearance. He argues that every engineering responsibility remains except one: "The only one that's sort of fading away is the ability to sit down and type out the code." He says his own speed with agents comes from those engineering skills. Checking his earlier prediction that half of engineers would write 95% of their code with AI, he says "we're there, at least among the engineers I can observe".

## New Products & Tools

### [Amazon unveils AI-powered word processor, spreadsheet apps to challenge Microsoft](https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html) — CNBC

Timed to re:Invent, AWS announced Quick Docs, Quick Sheets and Quick Slides, built for working alongside AI agents. AWS's Swami Sivasubramanian said Word "simply was not the right tool" for that work. Quick Docs enters preview in December, and Sheets and Slides follow in January 2027. They are free for AWS Quick subscribers and import and export Office formats ([The Verge](https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides)).

### [An Actual End-to-End Encrypted AI Chatbot Has Arrived—Sort Of](https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/) — WIRED

Belfort Labs, a KU Leuven spinout, released a research preview of Bel-0, an 8B Llama 3.1-based LLM that runs on fully homomorphic encryption. In principle the server never sees the prompt or the answer. It is about **70x slower** and **600x costlier** to run than a normal LLM. The public demo also uses one shared server-side key, so it is not yet private in practice. Even so, cryptographer Matthew Green calls it "a huge technical achievement".

### [Chinese giants use only local tech on best open-weight model to date](https://www.theregister.com/ai-and-ml/2026/11/30/chinese-giants-use-only-local-tech-on-best-open-weight-model-to-date/5313239) — The Register

China Mobile's Xing4.1 Preview has 285B parameters (17B active) and a one-million-token context window. It was trained on **8,192 Huawei Ascend 910C chips** with the MindSpore framework, with no Western hardware. The same Asia roundup reports that Australia passed a "Digital duty of care" law. It covers AI chatbots, bans material that "simulates emotional intimacy and encourages a child's dependence", and allows fines of up to 5% of global revenue.

### [Rocket, an Indian rival to Lovable and Replit, is shutting down](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) — TechCrunch

The vibe-coding startup closes on December 31. Investors cancelled a funding round after the CEO suffered a serious medical event in September, and Moneycontrol had reported revenue discrepancies in due diligence, which Rocket disputes.

## Research

### [AI-powered React2Keys campaign steals secrets from 400 organizations](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/) — BleepingComputer

CloudSEK got into the attacker's infrastructure and mapped a ten-day campaign (November 9–19). AI tools automated exploitation of the React2Shell RCE (CVE-2025-55182) and stole more than **50,000 credentials** from **19,000 hosts**. The attacker polled six Certificate Transparency logs every three minutes, so a newly certified Next.js site became a target within minutes of going live. Stolen secrets included AWS keys and **Anthropic, OpenAI and Gemini API keys**, and in some cases the attacker moved on into Git repositories and secrets managers.

### [Perplexity and Cloudflare Decision Models Carry China Bias](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias) — Hirundo

Hirundo, an AI security vendor, reports that Qwen-based "decision models" from Perplexity, Cloudflare, vLLM Semantic Router and others rate China-related requests **16–23 points** (out of 100) more "restrict-worthy" than matched requests about other places. It traces the bias to the Qwen base model. These are the vendor's own measurements, published alongside its paid patch.

---

## References

1. Zach Mink, [Encryption may be AI's next math target](https://therundownai.beehiiv.com/p/encryption-may-be-ai-next-math-target) — The Rundown AI, 2026-11-30 [blog]
2. Cryptography Incident Review Group, [CIRG](https://cirg.org/) — cirg.org, accessed 2026-11-30 [blog]
3. Andrew Curran, [Anthropic has made a major breakthrough in theoretical cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) — X, 2026-11-29 [blog]
4. MIT CSAIL / ZKProof.org, [Lattice Frontier Program](https://latticefrontier.org/) — latticefrontier.org, accessed 2026-11-30 [blog]
5. Giacomo Fenzi, [latticefrontier commit fc671dd](https://github.com/zkpstandard/latticefrontier/commit/fc671dd0f4bb6ebe8156477cb852e426be9b2fe3) — GitHub, 2026-11-29 [blog]
6. Brendan Ruberry, [AI math, cyber progress raise encryption fears](https://www.semafor.com/article/11/29/2026/ai-math-cyber-progress-raises-encryption-fears) — Semafor, 2026-11-29 [blog]
7. Scott Aaronson, [Every call](https://scottaaronson.blog/?p=10387) — Shtetl-Optimized, 2026-11-27 [blog]
8. CA23, [Comments on Anthropic's Strategy](https://www.lesswrong.com/posts/pGey3PcpSkEhoKrnW/comments-on-anthropic-s-strategy) — LessWrong, 2026-11-29 [blog]
9. Zephaniah Roe, [Preventing warning shots isn't what's wrong with prosaic alignment](https://www.lesswrong.com/posts/Gbsffo5YF4ABY2DZk/preventing-warning-shots-isn-t-what-s-wrong-with-prosaic) — LessWrong, 2026-11-29 [blog]
10. Bruce Schneier, [Reclaiming AI for the Public Good](https://www.schneier.com/blog/archives/2026/11/reclaiming-ai-for-the-public-good.html) — Schneier on Security, 2026-11-30 [blog]
11. Ashley Gold, [Exclusive: Anti-AI group launches new campaign](https://www.semafor.com/article/11/30/2026/anti-ai-group-launches-new-campaign) — Semafor, 2026-11-30 [blog]
12. Garrett Downs, [Jensen Huang faces Congress this week. The embattled CEO is in for a rough ride](https://www.cnbc.com/2026/11/30/jensen-huang-congress-hearings-nvidia-china.html) — CNBC, 2026-11-30 [blog]
13. Jim Edwards, ['Borderline espionage'? Nvidia CEO and corporate counsel will be interrogated by multiple congressional committees this week](https://fortune.com/2026/11/30/borderline-espionage-nvidia-jensen-huang-tim-teter-congress-committees/) — Fortune, 2026-11-30 [blog]
14. Michael Race, [Three questions facing Nvidia's Jensen Huang as he appears before Congress](https://www.bbc.co.uk/news/articles/c6174w90yr4eo) — BBC News, 2026-11-30 [blog]
15. Brandon Vigliarolo, [Jensen's 11-day vacation woke people up to the fragility of the AI industry](https://www.theregister.com/ai-and-ml/2026/11/30/jensens-11-day-vacation-woke-people-up-to-the-fragility-of-the-ai-industry/5312215) — The Register, 2026-11-30 [blog]
16. Arjun Kharpal, [The U.S. shut a chip loophole. Could China's AI momentum stall?](https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html) — CNBC, 2026-11-29 [blog]
17. Ryan Elliott Dennis, [Prosecutors Map Nvidia's Smuggling Route to China](https://ailately.com/articles/chip-smuggling-route-to-china) — AI Lately, 2026-11-29 [blog]
18. Jenny Lee, Shikhar Gupta, [Nvidia-backed Sakana AI CEO says foundation models are among history's fastest-depreciating assets](https://www.cnbc.com/2026/11/30/nvidia-sakana-ai-foundation-models-depreciate.html) — CNBC, 2026-11-30 [blog]
19. Anna Tutova, [Zendesk CEO says AI is already doing up to 90% of its customer service and a second IPO lurks in its future](https://fortune.com/2026/11/30/zendesk-ceo-says-ai-is-already-doing-up-to-90-of-its-customer-service-and-a-second-ipo-lurks-in-its-future/) — Fortune, 2026-11-30 [blog]
20. Sam Cunningham, ['Like Being Friends With Your Drug Dealer': Inside AA for AI](https://www.wired.com/story/like-being-friends-with-your-drug-dealer-inside-aa-for-ai/) — WIRED, 2026-11-30 [blog]
21. Simon Willison, [Lenny's Podcast: Coding is solved—now what do we do?](https://simonwillison.net/2026/Nov/29/lennys-podcast/) — Simon Willison's Weblog, 2026-11-29 [blog]
22. Jordan Novet, [Amazon unveils AI-powered word processor, spreadsheet apps to challenge Microsoft](https://www.cnbc.com/2026/11/30/aws-quick-docs-sheets-slides-microsoft.html) — CNBC, 2026-11-30 [blog]
23. Jess Weatherbed, [Amazon launches AI office apps to challenge Microsoft and Google](https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides) — The Verge, 2026-11-30 [blog]
24. Andy Greenberg, [An Actual End-to-End Encrypted AI Chatbot Has Arrived—Sort Of](https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/) — WIRED, 2026-11-30 [blog]
25. Simon Sharwood, [Chinese giants use only local tech on best open-weight model to date](https://www.theregister.com/ai-and-ml/2026/11/30/chinese-giants-use-only-local-tech-on-best-open-weight-model-to-date/5313239) — The Register, 2026-11-30 [blog]
26. Jagmeet Singh, [Rocket, an Indian rival to Lovable and Replit, is shutting down](https://techcrunch.com/2026/11/29/rocket-an-indian-rival-to-lovable-and-replit-is-shutting-down/) — TechCrunch, 2026-11-29 [blog]
27. Bill Toulas, [AI-powered React2Keys campaign steals secrets from 400 organizations](https://www.bleepingcomputer.com/news/security/ai-powered-react2keys-campaign-steals-secrets-from-400-organizations/) — BleepingComputer, 2026-11-30 [blog]
28. Michael Leybovich, [Perplexity and Cloudflare Decision Models Carry China Bias](https://www.hirundo.io/blog/perplexity-and-cloudflare-decision-models-carry-china-bias) — Hirundo, 2026-11-29 [blog]
