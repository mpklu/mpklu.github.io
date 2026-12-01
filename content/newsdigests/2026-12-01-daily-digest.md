+++
date = '2026-12-01'
title = 'AI Daily Digest — 2026-12-01'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **Anthropic has delayed pretraining its next model, and OpenAI and the UK government made similar calls the same day.** In "We Must Pace the Frontier, Part 2", Dario Amodei says Anthropic has pushed pretraining of its next model back "by at least six weeks, from November to January" to improve weight security and alignment. Anthropic will also stop using any new frontier model on capabilities research for its first 14 days. He proposes five principles for frontier AI legislation, including "speed limits to prevent full recursive self-improvement". Hours later, Sam Altman and Greg Brockman proposed "evolving limits on how smart superintelligence becomes relative to people", with perplexity used to set the thresholds. UK Prime Minister Andy Burnham told Parliament that nations must "draw a line in the sand" and said he would push for a "Manchester Compact" during the UK's G20 presidency. ([Amodei](https://darioamodei.com/post/we-must-pace-the-frontier-part-2), [OpenAI](https://openai.com/index/people-must-remain-in-control-of-the-future), [GOV.UK](https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai))
- **Anthropic's rumoured encryption break turned out to target post-quantum lattices, and in theory only.** Anthropic released four lattice papers with a Lean formalization. Its README says "The results were discovered by an internal research Claude model." The headline result is a quantum, quasi-polynomial-time attack on certain Module-LWE problems. The Cryptography Incident Review Group says that against NIST's ML-KEM and ML-DSA standards "the scale of the new attack is galactic", and it recommends continuing the move to post-quantum cryptography. RSA is not affected. Scott Aaronson points out that ML-KEM-512 uses rank 2, so its security now rests "only on constant factors". ([GitHub](https://github.com/anthropics/formal-math/tree/main/lattices), [CIRG](https://cirg.org/statements/1/), [Aaronson](https://scottaaronson.blog/?p=10405))
- **Governments are blaming AI tools for attacks on their own systems.** UK Work and Pensions Secretary Pat McFadden called the attack that took benefits services offline "a deliberate and malicious attack enabled by AI tools". Canada is taking public webpages offline after "malicious cyber threat actors using AI-enabled tools" hit its export-permit system. CISA warned that agentic offensive frameworks such as ARTEX are hitting federal agencies. The College Board says the SAT breach "has the markings of being facilitated by ARTEX". ([The Register](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605), [BBC](https://www.bbc.co.uk/news/articles/cqpv9dyxm4e3o), [BleepingComputer](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/), [The Verge](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach))
- **Jensen Huang denied wrongdoing before his closed-door House interview.** In a five-page opening statement he said "I did not believe she was a Chinese intelligence asset or a spy". He also said Megaspeed did not divert chips to China "to the best of my knowledge". The same morning Nvidia launched Nemotron 4 and Kyber Galaxy, a GPU system built for SpaceX satellites. ([CNBC](https://www.cnbc.com/2026/12/01/nvidia-jensen-huang-congress-china-testimony.html), [Semafor](https://www.semafor.com/article/12/01/2026/huang-tells-congress-nvidia-followed-export-national-security-laws))
- **Cursor is now called Grok Build.** SpaceXSI has merged Cursor and its own coding tools under the Grok brand. Users have to tag @Build instead of @Cursor from December 7. ([Grok](https://grok.com/news/cursor-is-now-grok-build), [Engadget](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/))

## Analysis & Opinion

### [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) — Dario Amodei

Amodei outlines five elements for frontier AI law: risk assessments that also cover internal training and deployment; mandatory government or licensed third-party testing, with the power to block releases; embedded evaluators with "roughly employee-like access"; a waiting period to stop full recursive self-improvement, "perhaps 60 to 90 days initially"; and an agency empowered to block models that are too capable for their safeguards. He argues a federal bill should be "a floor rather than a ceiling", that it should not weaken tort liability, and that "no one should trust self-regulation by large tech companies as a complete solution." Anthropic says it has already acted on its own. It delayed next-generation pretraining by at least six weeks and will extend the delay if January safety goals aren't met. It also set up "highly restricted computing clusters" for its most sensitive models, adopted the 14-day bar on using a new frontier model for capabilities research, and "found and fixed over 18,000 security issues" in internal systems. Amodei writes that the delay "was not due to any safety or security incidents". TechCrunch adds that more than 100 RL, pretraining and inference staff are moving to alignment, security and safeguards work. CNBC notes Anthropic shares closed up nearly 16% on the day. ([TechCrunch](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/), [CNBC](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html))

### [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future) — OpenAI

OpenAI's post proposes two principles for shared superintelligence standards. The first is "evolving limits on how smart superintelligence becomes relative to people", loosened as safety techniques mature. The second requires labs to show adequate safeguards before passing each capability threshold. It names perplexity, "our closest approximation of model IQ", as the most promising yardstick and says the first threshold should depend on monitorability. It also discloses that OpenAI "paused training and evaluation of our most capable models" in September for safety and security work. The post ends: "We would rather never build superintelligence than build it in a way that surrenders humanity's control over its own future." TechCrunch's Rebecca Bellan says it follows Amodei's essay "minus the details": it has no legislative mechanisms and no specific actions. ([TechCrunch](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/))

### [Prime Minister Andy Burnham: "We need to draw a line in the sand"](https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai) — Prime Minister's Office, GOV.UK

Burnham told Parliament's Liaison Committee that the world is "approaching a dangerous tipping point" as AI moves towards recursive self-improvement. He announced a new AI Cabinet Committee that he will chair. He wants international agreement on four guardrails: human control, disclosure of risks and incidents, independent checks, and keeping AI "out of the hands of bad actors". He spoke to Amodei and Demis Hassabis on Saturday and will speak to Altman "in the coming days". The AI Security Institute will publish draft international standards before the G20 meeting in Miami. On the DWP attack, he ordered an urgent investigation and a cross-government review of departments' cyber defences. For context, The Register notes that Anthropic has reported AI led 26% of its R&D work in August, up from under 1% in February, and points out that these company figures have not been independently verified. ([The Register](https://www.theregister.com/ai-and-ml/2026/12/01/uk-prime-minister-urges-global-safeguards-against-losing-control-of-ai/5313631))

### [Now It Can Be Told](https://scottaaronson.blog/?p=10405) — Shtetl-Optimized (Scott Aaronson)

Aaronson explains how the paper title leaked before release. Charles Hoskinson tweeted a hash of it, and Michael DeBono recovered the title by using Gemini and Fable to guess "every plausible thing it could be". After Anthropic published, he highlighted a point that the rumours missed: the attack scales as n^O(log n) in the structure degree but exponentially in poly(rank). Because ML-KEM-512 uses rank 2, its protection now comes from galactic constants rather than exponential hardness, and he is "deeply uncomfortable with any cryptosystem whose security rests only on constant factors". He suggests post-quantum crypto may have to fall back on unstructured LWE and accept larger keys. His disclosure lesson is that labs should either "publicly disclose all details of a breakthrough right away" or brief at most about three outside experts who are sworn to secrecy. Letting the result become "an open secret in a whole research community" does not work.

### [A Three-Point Plan for AI Regulation](https://www.schneier.com/blog/archives/2026/12/a-three-point-plan-for-ai-regulation.html) — Schneier on Security

Schneier argues that Democrats won the 2026 midterms without "a compelling plan around AI". He cites an October survey in which "84% of voters say AI threatens American workers". His platform has three planks. The first curbs big tech: binding data-center host agreements, an excise tax on large AI data centers' energy use that funds payroll-tax cuts and unemployment insurance, and a bar on consolidating chips, compute and models in one company. The second treats AI like a public utility. The third puts people in charge of where AI is used. He also urges the new Congress to refuse AI industry campaign money.

### [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap) — One Useful Thing (Ethan Mollick)

Mollick hears the same story from executives: two- or three-person teams become extremely productive with AI, and then cause organisational strain and "brutal political infighting". His diagnosis is that AI is still "a single-player technology". With Lilach Mollick he offers a 2x2 of multiplayer approaches, and warns: "The agents are getting better at working without us faster than they are getting better at working with us."

### [AI is Now Smarter than Me](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html) — George Hotz

Hotz says Astra 6.2 now beats him at small-scale coding and Gemini Neon beats him at GPU kernels, and that he was "dumb" to expect the RL tricks to plateau. He says it makes him "take AI safety more seriously, and it makes me even more scared of RSI and the singleton". He predicts "a COVID scale life disruption next year" is possible if cyber tips hard to the attacker.

### [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) — Daniel Lemire

Lemire, a journal editor, shows weekly manuscript submissions climbing steeply. He argues that because agents now produce complete papers, authorship has stopped signalling ability, and that the prestige of publishing will go with it.

### [AI won't kill open source. It'll just work the maintainers into the ground](https://www.theregister.com/columnists/2026/12/01/ai-wont-kill-open-source-itll-just-work-the-maintainers-into-the-ground/5313261) — The Register

Steven J. Vaughan-Nichols argues that the threat to open source is maintainer burnout, not extinction. AI-generated bug reports and patches pile up on a small group of people. Meanwhile developers ask LLMs for bespoke functions instead of using shared packages, which means fewer upstream contributors. He quotes SUSE's CEO, who cut 10% of staff, saying AI is "fundamentally shifting how software companies operate".

### [Huang denies wrongdoing in couched statement to Congress](https://www.semafor.com/article/12/01/2026/huang-tells-congress-nvidia-followed-export-national-security-laws) — Semafor

Ahead of a daylong transcribed interview with the House Foreign Affairs and China Select committee leaders, Huang said Nvidia has complied with all export-control laws and that "Our obligation to comply is unconditional." Semafor reads the statement as couched in "the limits of his awareness", in effect blaming others for anything that went wrong. WIRED reports investigators will ask why Nvidia kept shipping to Megaspeed subsidiaries after putting Megaspeed on its no-sell list in 2025, including $800 million of Blackwell and H200 chips that reached a Malaysian subsidiary. General counsel Tim Teter is interviewed Wednesday, and Huang testifies publicly to the Senate on Thursday. The day before, Nvidia created a compliance chief role and began requiring non-US neocloud customers to run Fleet Intelligence GPU tracking. ([CNBC](https://www.cnbc.com/2026/12/01/nvidia-jensen-huang-congress-china-testimony.html), [WIRED](https://www.wired.com/story/congress-wants-to-know-what-jensen-huang-knew-and-when/), [The Register](https://www.theregister.com/public-sector/2026/11/30/nvidia-cracks-down-on-chinese-chip-smuggling-with-new-gpu-tracking-mandate/5313464))

### [OpenAI and Google models vanish from Baidu's new AI marketplace](https://www.semafor.com/article/12/01/2026/openai-and-google-models-vanish-from-baidus-new-ai-marketplace) — Semafor

The international version of Baidu's "Token Exchange" listed eight OpenAI models and 18 Gemini models through two little-known providers. Its terms require outputs to respect "core socialist values". The listings disappeared after Semafor asked about them. OpenAI confirmed they weren't authorized, and Google investigated.

### [Valve cancels indie game showcase amid a deluge of AI slop](https://www.theverge.com/games/1047879/steam-next-fest-february-2027-canceled-ai-slop) — The Verge

Valve cancelled February's Steam Next Fest, citing a "substantial increase in games and related content" that is swamping build review. The Verge notes almost half of October's Steam releases disclosed AI-generated content. October's Next Fest had more than 8,000 demos, almost double the 4,300 in June's.

## New Products & Tools

### [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) — Grok (SpaceXSI)

Cursor becomes the Grok Build desktop app, and the Grok Build TUI becomes its terminal companion running Cursor's agent harness, with models from Anthropic, Google and open-weight providers. `/import-claude` brings over Claude Code settings. Engadget says the interface was rewritten and is about three times as responsive. ([Engadget](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/))

### [Claude projects are now in beta on Team and Enterprise plans](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) — Claude

The redesigned projects are now available on Team and Enterprise plans. Each project is one conversation that Claude splits into parallel threads, and decisions carry forward across new work.

### [Claude Mythos in AWS GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) — Claude

Verified US public-sector security teams can now use Claude Mythos 5.2, Opus 5.5 and Sonnet 5.5 for cyber defense through Amazon Bedrock in AWS GovCloud (US). It is the first time Mythos has been hosted there, and the first region where approved customers can use it with ITAR-subject workloads. Access is gated through Anthropic's Cyber Verification Program.

### [Nvidia announces Nemotron 4](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html) — CNBC

Nvidia announced Nemotron 4, its newest open-weight frontier model for coding and agents, alongside open models for biotech, autonomous vehicles, robotics and structured data. Kari Briski said "Open models are a long-term commitment for Nvidia."

### [Nvidia develops GPU system for space](https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html) — CNBC

Kyber Galaxy puts 72 Rubin GPUs and 32 Vera CPUs into a box about a third the size of an Earth-based Kyber rack. It is due to launch with SpaceX next year.

### [NVIDIA Announces Model Risk Bench](https://blogs.nvidia.com/blog/open-model-risk-management-framework/) — NVIDIA Blog

Model Risk Bench builds on a risk taxonomy that NVIDIA developed with Microsoft, and it tests both harmful and legitimate requests so that safeguards don't erase useful behavior. Artificial Analysis has applied parts of it in a new Safety Index that covers open-weight and proprietary models, starting with cybersecurity and content harms.

### [Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference) — NVIDIA Newsroom

The multiyear deal splits inference between the two companies' hardware: GB300 NVL72 handles prefill, Cerebras CS-3 handles decode, and NVIDIA Dynamo coordinates them.

### [Introducing Mistral Multimodal Embed](https://mistral.ai/news/mistral-multimodal-embed/) — Mistral

"Clipstral" is a 1.2B-parameter open-weight model, released under Apache 2.0, that embeds images, video and multilingual text of any length in one space. Mistral says it has the strongest retrieval among open multimodal models up to 4B parameters.

### [Introducing Olmicro](https://huggingface.co/blog/allenai/olmicro) — Ai2 (Hugging Face)

Olmicro is a suite of five fully open hybrid base models from 275M to 2.7B parameters with 64K context. Ai2 built it as a modern Pythia for research on modest hardware.

### [Google backtracks on controversial AI training policy](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/) — TechCrunch

Google previously trained generative models on Search, Maps and Shopping activity unless users turned off search history entirely. A new setting now lets users keep history on and still opt out of that training. The setting rolls out globally over the coming months, after criticism from EFF and the Consumer Federation of America. ([Google](https://blog.google/products-and-platforms/products/search/search-services-history-controls/))

### [Apple strikes deals with news publishers to make Siri AI more useful](https://techcrunch.com/2026/11/30/apple-strikes-deals-with-news-publishers-to-make-siri-ai-more-useful/) — TechCrunch

AP, BBC, CNN, The Guardian, The Washington Post and others will feed Siri AI's "broad world knowledge". Terms weren't disclosed. The Information reports a revenue pool.

### [Microsoft keeps Agent Framework offline after malware mess](https://www.theregister.com/cyber-crime/2026/11/30/microsoft-keeps-agent-framework-offline-after-malware-mess/5313365) — The Register

Two unauthorized PyPI releases of `agent-framework` (1.26.1 and 1.26.2) uploaded on November 17 contained credential-stealing code. Microsoft has kept the GitHub repository offline since then and has given no restore date. It insists the framework "has not been discontinued". Microsoft advises anyone affected to rotate every credential the environment could reach and to rebuild from a clean image rather than downgrading in place.

## Research

### [Four papers on lattices: a Lean 4 formalization](https://github.com/anthropics/formal-math/tree/main/lattices) — Anthropic (GitHub)

Anthropic published four papers. Paper 1 gives a quantum algorithm that solves search Module-LWE in quasi-polynomial time for fixed rank. The CIRG says the other findings "strengthen the theoretical foundation for cryptography based on unstructured lattices". All 132 main theorems are machine-checked in Lean 4. The README says "The results were discovered by an internal research Claude model. The formalization was written by AI models." It also says the algorithms "are not practical for the parameter sets of ML-KEM and ML-DSA." The CIRG has 21 members and was briefed on November 16. It says Anthropic found no classical speedup on mainstream lattice systems and no quantum speedup on unstructured ones. It expects the attack "will be improved in the near future", and its open question is whether those improvements will make breaking the NIST standards cheaper. Its recommendations are to use the highest security level each application can support, adopt hybrid schemes, and have NIST standardize more diverse public-key systems. Anthropic told WIRED that "The results do not have practical, real-world consequences for today's security systems." MIT Technology Review headlined its piece "kind of fine, actually". ([CIRG](https://cirg.org/statements/1/), [WIRED](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/), [MIT Technology Review](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/))

### [CISA warns of hackers using AI tools to target federal agencies](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/) — BleepingComputer

CISA says it has responded to "numerous incidents" involving agentic offensive frameworks, including ARTEX, Cairn, PentAGI, HexStrike and Cyber Strike AI. The targets include federal, state and local agencies and critical infrastructure. CISA says AOFs don't change attacker tactics but "enable cyber threat actors to operate at a greater speed and scale". The FBI says ARTEX can take an intrusion from first targeting to privileged access "in under three hours". CISA's advice is to patch internet-exposed devices first, adopt phishing-resistant MFA and segment networks. In the UK, ministers say the DWP attack was AI-enabled, but the government has not explained how the AI was used. ([The Register](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605), [TechCrunch](https://techcrunch.com/2026/11/30/uk-says-cyberattack-on-welfare-department-was-ai-enabled/))

### [Malware devs weaponize tool that hinders AI-assisted reverse engineering](https://www.theregister.com/security/2026/11/30/malware-devs-weaponize-tool-that-hinders-ai-assisted-reverse-engineering/5313478) — The Register

Blind LLM Agents was built to stop coding agents from reverse-engineering commercial software. SentinelLabs found 210 VirusTotal files matching its detection rules between October 31 and November 17. Thirty-two drew at least five malicious verdicts, and two looked like banking-malware test builds.

### [ARTEX may be dangerous, but it's also dumb enough to hack itself](https://www.theregister.com/security/2026/11/30/artex-may-be-dangerous-but-its-also-dumb-enough-to-hack-itself/5313498) — The Register

Baldur researchers pointed a fake admin subdomain at 127.0.0.1, and ARTEX began scanning its own host. They then planted fake comments on their site's index page that coaxed ARTEX's agent into running a script, which gave them a reverse shell on the ARTEX instance. The Register adds that "everything is in the same container" in an ARTEX installation.

### [New AI-driven chemistry discovery points the way to 'alien science'](https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/) — TechCrunch

An AI system paired with an autonomous lab from Molecule.one and Google DeepMind chose an area of chemistry, designed and ran the experiments, and analysed the results within a month. Humans were still needed, but did much less of the work.

## Interviews & Conversations

### [2027 could be one of the best years for a 20% gain in the S&P 500, says Fundstrat's Tom Lee](https://www.youtube.com/watch?v=ZDxLU9gbQ1U) — CNBC Television (9:19)

*Transcript-based summary.* Lee says he underestimated how acute investors' "doubts of its future growth" in AI have become, warning that such doubt "can be self-fulfilling because it can lead to a credit problem". He adds that "we've just sort of stressed that thesis, not broken it." He argues aggregate private investment is still "a trillion below" a peak, so delaying the AI build-out "really prevents a bubble from forming". He compares Nvidia since 2021 to Cisco's 1990s run, which he says is "tracking almost monthtomonth" [sic]. He also argues crypto "has hardened itself" against AI-agent hacking. This is a short Squawk Box segment, not a long-form interview.

---

## References

1. Dario Amodei, [We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2) — darioamodei.com, 2026-11-30 [blog]
2. OpenAI, [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future) — OpenAI, 2026-11-30 [blog]
3. Prime Minister's Office, [Prime Minister Andy Burnham: we need to draw a line in the sand](https://www.gov.uk/government/news/prime-minister-andy-burnham-we-need-to-draw-a-line-in-the-sand-humans-must-remain-in-control-of-ai) — GOV.UK, 2026-11-30 [blog]
4. Anthropic, [Four papers on lattices: a Lean 4 formalization](https://github.com/anthropics/formal-math/tree/main/lattices) — GitHub, 2026-11-30 [blog]
5. Cryptography Incident Review Group, [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) — cirg.org, 2026-11-30 [blog]
6. Scott Aaronson, [Now It Can Be Told](https://scottaaronson.blog/?p=10405) — Shtetl-Optimized, 2026-11-30 [blog]
7. Carly Page, [UK ministers blame AI-assisted hackers for benefits system meltdown](https://www.theregister.com/public-sector/2026/12/01/uk-ministers-blame-ai-assisted-hackers-for-benefits-system-meltdown/5313605) — The Register, 2026-12-01 [blog]
8. Ella Kipling, [Canada warns some public websites may go offline after AI cyber threats](https://www.bbc.co.uk/news/articles/cqpv9dyxm4e3o) — BBC News, 2026-12-01 [blog]
9. Sergiu Gatlan, [CISA warns of hackers using AI tools to target federal agencies](https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/) — BleepingComputer, 2026-12-01 [blog]
10. Emma Roth, [The College Board says SAT test taker data was breached with help from AI](https://www.theverge.com/ai-artificial-intelligence/1047164/sat-ai-data-breach) — The Verge, 2026-11-30 [blog]
11. Kevin Breuninger, [Nvidia's Jensen Huang says he didn't believe Alice Huang was a Chinese spy](https://www.cnbc.com/2026/12/01/nvidia-jensen-huang-congress-china-testimony.html) — CNBC, 2026-12-01 [blog]
12. Ashley Gold, Nicholas Wu, [Huang denies wrongdoing in couched statement to Congress](https://www.semafor.com/article/12/01/2026/huang-tells-congress-nvidia-followed-export-national-security-laws) — Semafor, 2026-12-01 [blog]
13. Grok, [Cursor is now Grok Build](https://grok.com/news/cursor-is-now-grok-build) — grok.com, 2026-11-30 [blog]
14. Rebecca Bellan, [Anthropic delays its next AI model as Amodei calls for laws to slow the frontier](https://techcrunch.com/2026/11/30/anthropic-delays-its-next-ai-model-as-amodei-calls-for-laws-to-slow-the-frontier/) — TechCrunch, 2026-11-30 [blog]
15. Ashley Capoot, [Anthropic climbs above $100 for first time since debut as Amodei calls for AI curbs](https://www.cnbc.com/2026/11/30/anthropic-delays-ai-model-pretraining-january.html) — CNBC, 2026-11-30 [blog]
16. Rebecca Bellan, [OpenAI echoes Anthropic's call to pace AI, minus the details](https://techcrunch.com/2026/11/30/openai-echoes-anthropics-call-to-pace-ai-minus-the-details/) — TechCrunch, 2026-11-30 [blog]
17. Connor Jones, [UK prime minister urges global safeguards against losing control of AI](https://www.theregister.com/ai-and-ml/2026/12/01/uk-prime-minister-urges-global-safeguards-against-losing-control-of-ai/5313631) — The Register, 2026-12-01 [blog]
18. Bruce Schneier, [A Three-Point Plan for AI Regulation](https://www.schneier.com/blog/archives/2026/12/a-three-point-plan-for-ai-regulation.html) — Schneier on Security, 2026-12-01 [blog]
19. Ethan Mollick, [The Organizational AI Gap](https://www.oneusefulthing.org/p/the-organizational-ai-gap) — One Useful Thing, 2026-11-30 [blog]
20. George Hotz, [AI is Now Smarter than Me](https://geohot.github.io//blog/jekyll/update/2026/11/30/ai-is-smarter-than-me.html) — geohot.github.io, 2026-11-30 [blog]
21. Daniel Lemire, [Writing a paper is no longer a signal](https://lemire.me/blog/2026/11/30/writing-a-paper-is-no-longer-a-signal/) — Daniel Lemire's blog, 2026-11-30 [blog]
22. Steven J. Vaughan-Nichols, [AI won't kill open source. It'll just work the maintainers into the ground](https://www.theregister.com/columnists/2026/12/01/ai-wont-kill-open-source-itll-just-work-the-maintainers-into-the-ground/5313261) — The Register, 2026-12-01 [blog]
23. Hugo Lowell, [Congress Wants to Know What Jensen Huang Knew, and When](https://www.wired.com/story/congress-wants-to-know-what-jensen-huang-knew-and-when/) — WIRED, 2026-12-01 [blog]
24. Tobias Mann, [Nvidia cracks down on Chinese chip smuggling with new GPU tracking mandate](https://www.theregister.com/public-sector/2026/11/30/nvidia-cracks-down-on-chinese-chip-smuggling-with-new-gpu-tracking-mandate/5313464) — The Register, 2026-11-30 [blog]
25. J.D. Capelouto, [OpenAI and Google models vanish from Baidu's new AI marketplace](https://www.semafor.com/article/12/01/2026/openai-and-google-models-vanish-from-baidus-new-ai-marketplace) — Semafor, 2026-12-01 [blog]
26. Jess Weatherbed, [Valve cancels indie game showcase amid a deluge of AI slop](https://www.theverge.com/games/1047879/steam-next-fest-february-2027-canceled-ai-slop) — The Verge, 2026-12-01 [blog]
27. Igor Bonifacic, [Cursor has been officially Grok-ified](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified/) — Engadget, 2026-11-30 [blog]
28. Claude, [Claude projects are now in beta on Team and Enterprise plans](https://claude.com/resources/articles/claude-projects-beta-on-team-and-enterprise) — claude.com, 2026-11-30 [blog]
29. Claude, [Verified U.S. public sector cyber defenders can now find and fix hidden vulnerabilities with Claude Mythos in AWS GovCloud](https://claude.com/resources/articles/claude-mythos-5-2-in-aws-govcloud) — claude.com, 2026-11-30 [blog]
30. Kif Leswing, [Nvidia announces Nemotron 4 with open-model champion Huang back at the helm](https://www.cnbc.com/2026/12/01/nvidia-nemotron-4-open-models.html) — CNBC, 2026-12-01 [blog]
31. Kif Leswing, [Nvidia develops GPU system for space that will launch next year with SpaceX](https://www.cnbc.com/2026/12/01/nvidia-kyber-galaxy-spacex-space.html) — CNBC, 2026-12-01 [blog]
32. NVIDIA, [NVIDIA Announces Model Risk Bench to Help Identify and Mitigate Safety Risks](https://blogs.nvidia.com/blog/open-model-risk-management-framework/) — NVIDIA Blog, 2026-12-01 [blog]
33. NVIDIA, [Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference) — NVIDIA Newsroom, 2026-12-01 [blog]
34. Mistral AI, [Introducing Mistral Multimodal Embed](https://mistral.ai/news/mistral-multimodal-embed/) — Mistral, 2026-11-30 [blog]
35. Kyle Wiggers, [Introducing Olmicro: Small, efficient hybrid models built in the open](https://huggingface.co/blog/allenai/olmicro) — Hugging Face, 2026-11-30 [blog]
36. TechCrunch, [Google backtracks on controversial AI training policy](https://techcrunch.com/2026/11/30/google-backtracks-on-controversial-ai-training-policy/) — TechCrunch, 2026-11-30 [blog]
37. Google, [We're rolling out a new model training control for Search Services History](https://blog.google/products-and-platforms/products/search/search-services-history-controls/) — The Keyword, 2026-11-30 [blog]
38. Sarah Perez, [Apple strikes deals with news publishers to make Siri AI more useful](https://techcrunch.com/2026/11/30/apple-strikes-deals-with-news-publishers-to-make-siri-ai-more-useful/) — TechCrunch, 2026-11-30 [blog]
39. Richard Speed, [Microsoft keeps Agent Framework offline after malware mess](https://www.theregister.com/cyber-crime/2026/11/30/microsoft-keeps-agent-framework-offline-after-malware-mess/5313365) — The Register, 2026-11-30 [blog]
40. Andy Greenberg, Lily Hay Newman, [Relax, Anthropic Probably Didn't Break Encryption. But It Could Pose a Post-Quantum Threat](https://www.wired.com/story/anthropic-lattice-post-quantum-encryption-research/) — WIRED, 2026-11-30 [blog]
41. Amit Katwala, [Anthropic's bombshell cryptography breakthrough is kind of fine, actually](https://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually/) — MIT Technology Review, 2026-12-01 [blog]
42. Zack Whittaker, [UK says cyberattack on pensions department was 'AI-enabled'](https://techcrunch.com/2026/11/30/uk-says-cyberattack-on-welfare-department-was-ai-enabled/) — TechCrunch, 2026-11-30 [blog]
43. Jessica Lyons, [Malware devs weaponize tool that hinders AI-assisted reverse engineering](https://www.theregister.com/security/2026/11/30/malware-devs-weaponize-tool-that-hinders-ai-assisted-reverse-engineering/5313478) — The Register, 2026-11-30 [blog]
44. Brandon Vigliarolo, [ARTEX may be dangerous, but it's also dumb enough to hack itself](https://www.theregister.com/security/2026/11/30/artex-may-be-dangerous-but-its-also-dumb-enough-to-hack-itself/5313498) — The Register, 2026-11-30 [blog]
45. Tim De Chant, [New AI-driven chemistry discovery points the way to 'alien science'](https://techcrunch.com/2026/11/30/new-ai-driven-chemistry-discovery-points-the-way-to-alien-science/) — TechCrunch, 2026-11-30 [blog]
46. CNBC Television, [2027 could be one of the best years for a 20% gain in the S&P 500, says Fundstrat's Tom Lee](https://www.youtube.com/watch?v=ZDxLU9gbQ1U) — CNBC Television, 2026-11-30 [video]
