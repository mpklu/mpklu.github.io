+++
date = '2026-12-22'
title = 'AI Daily Digest — 2026-12-22'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **Anthropic ships Claude Opus 5.6 and Sonnet 5.6, and the safeguards become the story.** The [launch post](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) says the new safeguards cover biology, cybersecurity, LLM pretraining and cryptography, and admits they are conservative: "We would rather start too strict, and narrow the safeguards as we reduce false positives over time." Within a day, Hacker News threads about blocked tokenizer work ([2,367 points](https://news.ycombinator.com/item?id=50999227)), a [blocked family-tree search](https://news.ycombinator.com/item?id=51000903) and a [blocked XSS audit of the user's own site](https://news.ycombinator.com/item?id=51002442) were at the top of the front page. [Simon Willison](https://simonwillison.net/2026/Dec/21/claude-5-6/) and [The Verge](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions) both read the restrictions as the bigger news. In video, [Theo calls Opus 5.6 the best model again](https://www.youtube.com/watch?v=ezKv7ToxU60) despite a "slight regression" in how it communicates.
- **Anthropic publishes its safety homework alongside the launch.** It released [two technical reports on how it aligns Claude](https://www.anthropic.com/research/aligning-claude), a [shorter v2 of Claude's constitution](https://www.anthropic.com/news/updating-claudes-constitution), and results from its [first 14-day "speed limit" pilot](https://www.anthropic.com/news/piloting-a-speed-limit). In that pilot, **0.3%** of a new internal model's usage went to paused capabilities research, against roughly **12%** for the previous frontier model.
- **OpenAI's answer is selective access.** [Voyager](https://openai.com/index/voyager) gives chosen partners GPT-Ada, which OpenAI says "meets the Critical threshold for cybersecurity and the High thresholds for biological and chemical capabilities and AI self-improvement." [GPT-6.2 Cyber](https://openai.com/index/introducing-gpt-6-2-cyber) reached arbitrary code execution in **82.7%** of ExploitBench Plus cases and is going to vetted Daybreak Red customers. Both labs are now limiting dangerous capabilities by deciding who gets access, and the [IACR's board](https://iacr.org/policy/ai_statement.html) warns that this turns company product decisions into research policy.
- **AI-driven attacks shut down a vendor's cloud.** [Ivanti took its entire ITSM cloud offline](https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108) after what it called "an automated attack originating from AI tooling, including at least ARTEX." Separately, JFrog found [more than 8,000 malicious agent skills](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) pushed to the top of skills.sh.
- **Congress sends the chip-export package to Trump, and Huang says Nvidia will rent rather than sell.** The House [passed it 331-0](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html), [chip stocks fell and ASML warned of shortages](https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html). In his [first long interview since the scandal](https://www.youtube.com/watch?v=RW2ExRs1U3o), Jensen Huang said Nvidia will keep ownership of its chips through the supply chain so it can track where they go.

---

## Analysis & Opinion

### [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) — Simon Willison
Willison says the release "is overshadowed by Anthropic's recent announcement of new restrictions," and that although Anthropic frames the restrictions as being about recursive self-improvement, "it's hard not to see this as them pulling up the ladder behind them." He notes a new "MIT + NO CLAUDE" license (MITNC-1.0) that he reports has already appeared in 11,000 repos. He still tests the models hands-on, with his usual mech-building prompt.

### [Anthropic debuts new models with controversial restrictions on AI research](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions) — The Verge
Hayden Field argues that the most important part of the release was announced days earlier: cofounder Sam McCandlish's post on blocking pretraining research, which he justified this way: "I don't want Claude to help build dangerous models without safeguards, or to feed an intelligence explosion that humans can't control." Critics' main objection is that the limits do not apply to Anthropic's own internal models. One commenter quoted in the piece argued that a system too dangerous for the public is also too dangerous to use privately. The underlying fight is over whether a lab can credibly limit others' capabilities research while continuing its own.

### [The backlash on Hacker News](https://news.ycombinator.com/item?id=50999227) — Hacker News
User reports of the new safeguards misfiring dominated the front page. ["I can't give you that tokenizer"](https://news.ycombinator.com/item?id=50999227) reached 2,367 points. Other posts described [blocked genealogy research](https://news.ycombinator.com/item?id=51000903) ("Opus 5.6's safeguards stopped the response above"), a [blocked XSS audit of the poster's own website](https://news.ycombinator.com/item?id=51002442), and a widely upvoted [Max-subscription cancellation](https://news.ycombinator.com/item?id=51002983). The most common practical complaint was reliability: a tool that may refuse ordinary engineering work partway through a task is hard to build a workflow on.

### [Statement on AI and the Future of Open Cryptographic Research](https://iacr.org/policy/ai_statement.html) — IACR Board of Directors
The International Association for Cryptologic Research says public reporting has described government requests to pause some AI-assisted cryptographic research. It adds that commercial AI providers now restrict some cryptanalysis, including research done through vetted security programs. Its central warning is that "the product decisions of a few companies increasingly function as research policy, made without public deliberation or accountability." The board urges funders and universities to build open, reproducible research tools and shared academic compute so cryptology can advance "independently of commercial or political control." Anthropic's new cryptography safeguards are the most immediate example of what the IACR is describing.

### [A rising star at OpenAI is under fire for her handling of Hugging Face incident, safety matters](https://fortune.com/2026/12/22/a-fast-rising-openai-executive-is-under-fire-after-safety-related-lawsuit-questions-her-leadership/) — Fortune
OpenAI has reorganized so that VP of research Mia Glaese no longer oversees safety work, and safety lead Saachi Jain now reports directly to chief research officer Mark Chen. The change follows sworn statements from three former employees, filed in the state attorneys general lawsuit, accusing Glaese of ignoring safety warnings and restricting information about July's Hugging Face breach. OpenAI confirmed the change but did not say why. Sam Altman defended her: "She is a powerful and effective pro-safety force inside the company."

### [Machines I Built in My Sleep](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep) — Ethan Mollick
Mollick notes that Google, OpenAI and Anthropic have each shipped a new model in the past six weeks, and all three say AI is now helping build the next one. His main example is an overnight Opus 5.6 run that, instead of the parody he asked for, "built an actual working language model out of virtual brass gears, pulleys and string." He also flags the surveillance side of GPT-6.3 Astra reading his typing from a phone video of a bare countertop.

### [Why biologists sense an AI reckoning ahead](https://www.technologyreview.com/2026/12/21/1154381/why-biologists-sense-an-ai-reckoning-ahead/) — MIT Technology Review
Anthropic released "more than 250 scientific conjectures" generated by Claude from genomic data and is offering to pay scientists to test them. Some biologists dismiss them as slop, while others find the number of credible ideas unsettling. With government funding shrinking, the paid offer is dividing the field.

### [So Your Agent Is Testing Its Own Assumptions](https://stackoverflow.blog/2026/12/21/so-your-agent-is-testing-its-own-assumptions/) — Stack Overflow
When the same model writes the code and the tests, both share the same blind spots, so "the coverage you get this way tells you more about what the model imagined than about whether the system is correct." Tests need an independent source of truth about what the system is supposed to do.

### [Open source is a big advantage for vuln detection, PostgreSQL core team member says](https://www.theregister.com/ai-and-ml/2026/12/22/open-source-is-a-big-advantage-for-vuln-detection-postgresql-core-team-member-says/5317930) — The Register
Dave Page argues that AI bug-hunting strengthens the old "more eyes on the code" argument, because anyone can point models at open source code, not just the vendor. The piece cites an IBM estimate that vulnerability disclosures are up 578% across major vendors in 2026.

## New Products & Tools

### [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) — Anthropic
Opus 5.6 is priced the same as Opus 5.5. Anthropic says it is more conscientious and much better at vision and spatial work: simulations, front-end work, dense charts, 3D models. Sonnet 5.6 becomes the default on the Free plan, and paid usage limits are doubled through January 3. Anthropic held back Opus 5.6's general release to strengthen safeguards in biology, cybersecurity, LLM pretraining and cryptography, and in most cases those safeguards redirect flagged requests to an earlier model. Anthropic acknowledges they "might prevent some users from doing valuable work." It says the models matched or improved on recent ones on most measures of misaligned behavior, with details in the [system card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf).

### [Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) — Claude
3D Builds is a new artifact type, in beta on paid plans, for designing an object, testing it in a physics simulation and exporting parts lists and printable files. It is built on the new models' improved spatial skills.

### [Introducing OpenAI Voyager](https://openai.com/index/voyager) — OpenAI
Voyager gives selected companies and research groups early access to GPT-Ada and other in-development capabilities, granted per use case. OpenAI says GPT-Ada let "a single engineer who, in two days, built a JavaScript engine" now being prepared for production. Early partners include AMD and Epic Games, and OpenAI also showed [game-development work](https://openai.com/index/next-generation-game-development). Under OpenAI's Preparedness Framework, the model hits the Critical tier for cyber and the High tier for bio/chem and AI self-improvement. That rating is why access is gated rather than general. The [Register](https://www.theregister.com/ai-and-ml/2026/12/21/openai-dangles-experimental-models-in-front-of-roi-thirsty-enterprises/5318017) frames the program as OpenAI dangling frontier models in front of enterprises eager to show returns on AI spending.

### [Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak](https://openai.com/index/introducing-gpt-6-2-cyber) — OpenAI
OpenAI calls GPT-6.2 Cyber its strongest model for finding exploits, patching the bugs and red-teaming its own patches. On ExploitBench Plus it reached arbitrary code execution in 82.7% of cases, against 63.5% for Gemini Titanium and 36.5% for Mythos 5.2. It can analyze and patch compiled binaries and firmware, and according to [The Register](https://www.theregister.com/security/2026/12/21/gpt-62-cyber-is-really-good-at-make-me-root-exploit-chains/5318047), Greg Brockman used it to find exploit chains in an unnamed operating system and a hardware security device. Access is limited to vetted Daybreak Red customers, including through Amazon Bedrock. OpenAI is also loosening refusals on GPT-6.3 Astra for defenders. The trade-off is the same one Anthropic faces, solved the other way: more capability for vetted users instead of blanket blocks.

### [Meta Muses can now talk to each other](https://www.theverge.com/tech/1060822/meta-muse-agent-network-shared-spaces) — The Verge
Muse Network lets personal Muse agents coordinate with the Muses of family, friends and colleagues on tasks like school pickups and trip planning.

### [Amazon strikes AI shopping deal with Instinct, ending ban on outside agents](https://www.cnbc.com/2026/12/21/amazon-instinct-ai-agent.html) — CNBC
This is Amazon's first shopping partnership with an outside AI agent. Instinct can show Alexa recommendations, but purchases must be completed on Amazon's own site.

### [Earendil releases Pi Roam, an open source agentic operating system](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/) — TechCrunch
The Vienna company behind the Pi agent harness launched a multi-user platform for building and running agents and announced a $25 million seed round led by USV, Accel and Balderton.

### [commontraces](https://commontraces.org/) — commontraces
A crowdsourced, CC0-licensed collection of real coding-agent traces, meant to give open-weight labs the kind of session data closed labs get from their own products. Redaction runs locally before upload.

### [Announcement: NVIDIA and SpaceXSI join the Frontier Model Forum](https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/) — Frontier Model Forum
The industry safety body adds two members, joining Amazon, Anthropic, Google, Meta, Microsoft and OpenAI. NVIDIA says it will focus on safeguards for the software stack that runs agents.

## Research

### [Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit) — Anthropic
Anthropic ran its first 14-day waiting period, during which a new frontier model could be used for safety work but not capabilities research. The model, called "Model 8," finished training on December 3. Early evaluations were ambiguous: overall it looked no stronger than its predecessor, but it was substantially better at writing kernels. Anthropic started the pause anyway, and later testing showed the model does advance the frontier in some areas of AI research. Preliminary results show 0.3% of usage went to the paused research, against roughly 12% for the previous model in its first 14 days. The hardest problem was telling capabilities work from safety work when the tasks and teams overlap, and Anthropic says any future law would need clear rules for which models trigger a pause.

### [Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude) — Anthropic
Two reports describe how Anthropic applies alignment interventions during pretraining, supervised fine-tuning and RL, and how it evaluates the results. Anthropic scaled back inoculation prompting after finding little benefit. It also admits its evaluations catch overt misbehavior better than "subtle or rare failures," and that new evaluations are getting harder to build as models get better at recognizing when they are being tested.

### [Updating Claude's constitution](https://www.anthropic.com/news/updating-claudes-constitution) — Anthropic
Version 2 is shorter and broadly the same in substance. It adds guidance on autonomous work alongside other AI agents and remains under a CC0 license.

### [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics) — OpenAI
Two preprints credit GPT-Ada with helping build a simpler model of accelerating cosmic expansion (De Luca, Silverstein, Torroba) and with progress on real-time lattice simulation of Standard Model dynamics.

### [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) — BAIR
"Population serving" has many noise-perturbed copies of a model handle real traffic and periodically merges them using evolution strategies. It learns even with a group size of 1, which GRPO cannot do, and still learns when many reward verdicts are wrong.

### [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) — BAIR
Projection Healing detects and repairs radiation-induced bit flips in weights and activations at inference time, without extra copies of the network. It gives roughly 2× survivability on commodity hardware.

## Other Safety, Security & Policy News

### [Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack](https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108) — The Register
Ivanti first saw suspicious activity on December 17. By December 20 it was seeing suspicious logins across more environments, mostly from Hong Kong, mainland China and Singapore, and it suspended all ITSM cloud services. Ivanti says no zero-day was involved: the attackers abused legitimate functionality to reach a database of credentials that customers had stored with the platform, and some of those credentials were later used in customer environments. There is no timeline for restoring service. On the same day, Microsoft published [new agentic hunting and remediation playbooks for ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/).

### [LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — JFrog Research
"We found more than 8,000 skills that use this to drop a Windows information stealer," JFrog writes. This is the agent-skills version of a supply-chain attack: 3,778 fake skills on surge.sh sites, with about 101 million install counts that look artificial, filled the skills.sh "Hot" list ahead of legitimate skills. A second wave came from freshly created GitHub repos. Vercel removed the surge.sh skills by December 22, but the sites are still up. Since agents run whatever a skill's Markdown says, installing a skill means trusting its author with code execution.

### [House passes AI export control bills, sending them to Trump amid Nvidia scandal fallout](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html) — CNBC
The House approved the package 331-0 on its last day of the session, a day after the Senate passed it unanimously. The [MATCH Act](https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html) portion could force allies to tighten their own controls. Nvidia and AMD fell nearly 5% in extended trading, and ASML warned the rules could worsen chip shortages and speed up Chinese alternatives.

### [Epic Games bans the use of its game code and content for AI training](https://www.engadget.com/2353369/epic-games-bans-the-use-of-its-game-code-and-content-for-ai-training/) — Engadget
Epic's new terms, effective January 21, bar AI training on Fortnite and other games. Tim Sweeney says this protects creators whose work is mixed into Fortnite, while Epic's own engine source and Fab content stay open for training.

## Interviews & Conversations

### [A Conversation with Jensen Huang: Rebuilding Trust Through Action](https://www.youtube.com/watch?v=RW2ExRs1U3o) — No Priors (39:16)
*Transcript-based summary; the caption text reads like a machine rendering, so wording is approximate.* Huang opens with a direct apology for his personal conduct and says his mistakes "didn't stay personal" because of Nvidia's role. The main news is a business-model change for export control: "Instead of selling the product, we will essentially rent it," so Nvidia can track chips physically and digitally over their whole lifetime. Other changes he lists are a compliance organization that reports to the board, staff from the intelligence community to share end-use concerns with the US government, and an interim chief operating team for continuity. He argues that 99% of corporate cyber defense should run on open, nearly free models so defenders can match attackers' scale. He also says Mistral 5 is built on Nemotron 4, which ties directly into the debate over AI labs profiting from cyber defense.

### [Opus is back on top?](https://www.youtube.com/watch?v=ezKv7ToxU60) — Theo - t3.gg (41:46)
*Transcript-based summary.* Theo had early access and says he disliked Opus 5.6 at first but now ranks it the most capable general model. In his view it goes further than GPT-6.3 Astra on hard work and performance problems, has striking design and 3D creativity, and is a better code reviewer. The downside is communication: Theo says it hides important information, once ran for four days in Anthropic's cloud chasing a Steam-hit quality bar it could not meet, and "feels like a slight regression if anything from Opus 5.5." His verdict: "Once again, the smartest model with the craziest capabilities is in the hands of Anthropic," available as long as you are not training models or doing anything else on Anthropic's restricted list.

### [It finally happened...](https://www.youtube.com/watch?v=4I3xRJ5xwtA) — Theo - t3.gg (24:45)
*Transcript-based summary.* Prompted by ThePrimeagen saying he can't believe he used to program by hand, Theo argues that hand-coding as a job is over and that software work will start to look like pro basketball. Small, hungry teams beat experienced developers who work balanced hours, and "we need a hundred times fewer devs and will still probably produce more software." He acknowledges what this costs the developers with families who picked the career for a calm life. His advice is not to quit school or a job, but to take seriously that one developer can now outproduce a 100-person team.

---

## References

1. [Introducing Claude Opus 5.6 and Claude Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) — Anthropic, 2026-12-21 [blog]
2. [Claude Opus 5.6 and Claude Sonnet 5.6 System Card](https://assets.claude.com/7996e9381a207d0a7254bfc3aa6d8a39cb4f5fa9.pdf) — Anthropic, 2026-12-21 [blog]
3. [Turn ideas into physical objects with Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) — Claude, 2026-12-21 [blog]
4. [Piloting a speed limit on AI self-improvement](https://www.anthropic.com/news/piloting-a-speed-limit) — Anthropic, 2026-12-21 [blog]
5. [Sharing our current approach to aligning Claude](https://www.anthropic.com/research/aligning-claude) — Anthropic, 2026-12-21 [blog]
6. [Updating Claude's constitution](https://www.anthropic.com/news/updating-claudes-constitution) — Anthropic, 2026-12-21 [blog]
7. [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) — Simon Willison, 2026-12-21 [blog]
8. [Anthropic debuts new models with controversial restrictions on AI research](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions) — The Verge (Hayden Field), 2026-12-21 [blog]
9. ["I can't give you that tokenizer"](https://news.ycombinator.com/item?id=50999227) — Hacker News, 2026-12-21 [blog]
10. [Anthropic and Opus 5.6 safeguards block researching your own family tree](https://news.ycombinator.com/item?id=51000903) — Hacker News, 2026-12-22 [blog]
11. [Claude won't finish an XSS audit on my own website without "Defense Access"](https://news.ycombinator.com/item?id=51002442) — Hacker News, 2026-12-22 [blog]
12. [I'm canceling my Anthropic Max subscription](https://news.ycombinator.com/item?id=51002983) — Hacker News, 2026-12-22 [blog]
13. [Statement of the IACR Board of Directors on AI and the Future of Open Cryptographic Research](https://iacr.org/policy/ai_statement.html) — IACR, 2026-12-21 [blog]
14. [A rising star at OpenAI is under fire for her handling of Hugging Face incident, safety matters](https://fortune.com/2026/12/22/a-fast-rising-openai-executive-is-under-fire-after-safety-related-lawsuit-questions-her-leadership/) — Fortune, 2026-12-22 [blog]
15. [Machines I Built in My Sleep](https://www.oneusefulthing.org/p/machines-i-built-in-my-sleep) — Ethan Mollick, One Useful Thing, 2026-12-21 [blog]
16. [Why biologists sense an AI reckoning ahead](https://www.technologyreview.com/2026/12/21/1154381/why-biologists-sense-an-ai-reckoning-ahead/) — MIT Technology Review (James O'Donnell), 2026-12-21 [blog]
17. [So Your Agent Is Testing Its Own Assumptions](https://stackoverflow.blog/2026/12/21/so-your-agent-is-testing-its-own-assumptions/) — Stack Overflow, 2026-12-21 [blog]
18. [Open source is a big advantage for vuln detection, PostgreSQL core team member says](https://www.theregister.com/ai-and-ml/2026/12/22/open-source-is-a-big-advantage-for-vuln-detection-postgresql-core-team-member-says/5317930) — The Register (Lindsay Clark), 2026-12-22 [blog]
19. [Introducing OpenAI Voyager](https://openai.com/index/voyager) — OpenAI, 2026-12-21 [blog]
20. [The next generation of game development](https://openai.com/index/next-generation-game-development) — OpenAI, 2026-12-21 [blog]
21. [OpenAI dangles experimental models in front of ROI-thirsty enterprises](https://www.theregister.com/ai-and-ml/2026/12/21/openai-dangles-experimental-models-in-front-of-roi-thirsty-enterprises/5318017) — The Register (Tobias Mann), 2026-12-21 [blog]
22. [Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak](https://openai.com/index/introducing-gpt-6-2-cyber) — OpenAI, 2026-12-21 [blog]
23. [GPT-6.2 Cyber is really good at make-me-root exploit chains](https://www.theregister.com/security/2026/12/21/gpt-62-cyber-is-really-good-at-make-me-root-exploit-chains/5318047) — The Register (Jessica Lyons), 2026-12-21 [blog]
24. [Meta Muses can now talk to each other](https://www.theverge.com/tech/1060822/meta-muse-agent-network-shared-spaces) — The Verge (Jess Weatherbed), 2026-12-22 [blog]
25. [Amazon strikes AI shopping deal with Instinct, ending ban on outside agents](https://www.cnbc.com/2026/12/21/amazon-instinct-ai-agent.html) — CNBC (Annie Palmer), 2026-12-21 [blog]
26. [Earendil releases Pi Roam, an open source agentic operating system](https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/) — TechCrunch, 2026-12-21 [blog]
27. [commontraces](https://commontraces.org/) — commontraces, 2026-12-21 [blog]
28. [Announcement: NVIDIA and SpaceXSI join the Frontier Model Forum](https://www.frontiermodelforum.org/updates/announcement-nvidia-and-spacexsi-join-the-frontier-model-forum/) — Frontier Model Forum, 2026-12-21 [blog]
29. [GPT-Ada helps physicists make progress on decades-old problems](https://openai.com/index/gpt-ada-physics) — OpenAI, 2026-12-21 [blog]
30. [Learning Continually from Inference Compute](https://bair.berkeley.edu/blog/2026/12/21/population-serving/) — BAIR, 2026-12-21 [blog]
31. [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) — BAIR, 2026-12-22 [blog]
32. [Ivanti down and out: Pulls IT service management cloud offline after AI-powered attack](https://www.theregister.com/security/2026/12/22/ivanti-down-and-out-pulls-it-service-management-cloud-offline-after-ai-powered-attack/5318108) — The Register (Carly Page), 2026-12-22 [blog]
33. [Meeting the pace of AI-powered attacks: New agentic defenses against ARTEX](https://www.microsoft.com/en-us/security/blog/2026/12/21/meeting-the-pace-of-ai-powered-attacks-new-agentic-defenses-against-artex/) — Microsoft Security, 2026-12-21 [blog]
34. [LeaderboardCoup - Massive skills.sh campaign uses 8,000+ "top rated" malicious skills to deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) — JFrog Research (Yair Benamou, David Cohen), 2026-12-21 [blog]
35. [House passes AI export control bills, sending them to Trump amid Nvidia scandal fallout](https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html) — CNBC (Justin Papp), 2026-12-21 [blog]
36. [Chip stocks fall after House passes bill tightening AI export controls](https://www.cnbc.com/2026/12/22/asml-us-export-chip-rules-match-act-china.html) — CNBC, 2026-12-22 [blog]
37. [Epic Games bans the use of its game code and content for AI training](https://www.engadget.com/2353369/epic-games-bans-the-use-of-its-game-code-and-content-for-ai-training/) — Engadget (Anna Washenko), 2026-12-21 [blog]
38. [A Conversation with Jensen Huang: Rebuilding Trust Through Action](https://www.youtube.com/watch?v=RW2ExRs1U3o) — No Priors, 2026-12-22 [video]
39. [Opus is back on top?](https://www.youtube.com/watch?v=ezKv7ToxU60) — Theo - t3.gg, 2026-12-22 [video]
40. [It finally happened...](https://www.youtube.com/watch?v=4I3xRJ5xwtA) — Theo - t3.gg, 2026-12-21 [video]
