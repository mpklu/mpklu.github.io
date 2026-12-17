+++
date = '2026-12-17'
title = 'AI Daily Digest — 2026-12-17'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **Former OpenAI and Anthropic researchers say in sworn statements that safety bent under commercial pressure.** The statements were filed in the four-state "ultra-hazardous activity" lawsuit. Ex-Anthropic researcher Mrinank Sharma says the company dropped sophisticated insiders from its security threat model a little more than a week before the Claude Opus 4 launch: "If a safety commitment can be rewritten days before it takes effect, without reasons and accountability, it does not function as a commitment." Former OpenAI staff say launch teams signed off on their own safety cases ([TechCrunch](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/)). Sharma published excerpts under the title [Why I Believe Anthropic Is Not Trustworthy](https://mrinank.substack.com/p/why-i-believe-anthropic-is-not-trustworthy). Geoffrey Irving's [statement for the same case](https://www.lesswrong.com/posts/BMpoqyJzzE2vbiBxr/my-statement-for-rhode-island-v-openai) concludes: "We must stop AI progress in order to create the opportunity to invest in and develop new safety and security techniques."
- **Washington's AI rulebook takes shape from three directions at once.** Amazon and Microsoft [joined Trump's voluntary AI safety accord](https://www.cnbc.com/2026/12/17/trump-amazon-microsoft-ai-pact.html). Incoming Speaker Hakeem Jeffries released a Democratic ["AI Bill of Rights"](https://www.cnbc.com/2026/12/16/ai-bill-of-rights-hakeem-jeffries.html) that rejects self-regulation and calls for pre-deployment review of frontier models. Rep. Greg Landsman's [FAIR Act](https://www.cnbc.com/2026/12/16/ai-commission-greg-landsman.html) would create an FDA-style commission that can license and revoke general-purpose models.
- **Google pays a record $1 billion and lets schools turn AI off.** The FTC's COPPA settlement, the largest ever, followed claims that Google deceptively rolled Gemini out to children under 13. K-12 administrators can now pick a Search with no AI Overviews, AI Mode or Lens ([Ars Technica](https://arstechnica.com/tech-policy/2026/12/google-will-pay-1b-ftc-settlement-let-kids-opt-out-of-ai-in-schools/), [Google](https://blog.google/products-and-platforms/products/education/ai-products-controls/)).
- **The AI hacking wave reaches the Justice Department, and Google answers with a cyber model.** Hackers using the AI pentest framework ARTEX breached a DOJ emergency-notification system through the NemesIIS flaw ([BleepingComputer](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/)). Principal's CEO said "there are signs that AI was involved" in its 12-day 401(k) outage ([CNBC](https://www.cnbc.com/2026/12/16/principal-ceo-cyberattack-ai.html)). Google launched [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) for vetted defenders; Chrome's team says it found 140 previously unknown Chromium vulnerabilities. On All-In, Andy Jassy [called cyber risk](https://www.youtube.com/watch?v=cvQpGNXe4kw) "not a theoretical risk."
- **The backlash against AI infrastructure turns into votes.** Toronto's council [passed a one-year moratorium on data centers](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium), and congressional Democrats proposed a [per-kilowatt-hour tax on AI data centers](https://www.theregister.com/on-prem/2026/12/16/democrats-want-ai-datacenters-to-pay-for-their-power-habit/5317077) that would raise $440 billion over a decade.

## Analysis & Opinion

### [Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/) — TechCrunch

Newly public sworn statements from four former researchers were filed Wednesday in the four-state lawsuit against frontier labs. Mrinank Sharma says Anthropic revised its safety policy a little more than a week before the Opus 4 launch in May 2025. The change removed sophisticated insiders, including those compromised by nation-states, from the threats it had to defend model weights against. He cites an internal message from Dario Amodei describing security as held together with "bobby pins and duct tape." At OpenAI, Jasmine Wang says launch teams approved their own safety cases, replacing a plan for the head of the Recursive Self-Improvement Preparedness team to sign off. Tomek Korbak says "safety researchers at OpenAI are often tasked with retroactively justifying launch decisions after they are already made." He also says OpenAI pushed METR to review an OpenAI-authored post on the Hugging Face breach rather than write its own report. Jeffrey Wu, who worked at both labs, says commercial incentives were "the primary driver of development." OpenAI didn't respond. Anthropic pointed to its earlier statement, which agrees that AI needs strong government oversight but disagrees with this lawsuit.

### [Why I Believe Anthropic Is Not Trustworthy](https://mrinank.substack.com/p/why-i-believe-anthropic-is-not-trustworthy) — Mrinank Sharma (Substack)

Sharma publishes excerpts from his sworn statement: "Plainly said, it is my view that Anthropic is attempting to make the situation safer, not safe." He argues that RSP 3.0 dropped Anthropic's unilateral safety commitments in favor of a relative test: deployment is acceptable if it doesn't raise total ecosystem risk. He warns that this invites a "race to the bottom" on safety. He describes a culture where leadership told staff that joining was like "volunteering to fight in a war." He says his own equity grew by millions every month, and he fears that this, plus the conviction that Anthropic is the most trustworthy lab, "creates an incentive to people inside the company to look the other way." He says he raised these concerns in an internal memo around October 2025. Its recommendations included a transparency officer and better documentation of decisions.

### [My Statement for Rhode Island v. OpenAI](https://www.lesswrong.com/posts/BMpoqyJzzE2vbiBxr/my-statement-for-rhode-island-v-openai) — Geoffrey Irving (LessWrong)

Irving posts his expert statement for the states' case. His summary: "I believe human extinction is among the most likely outcomes," and "No known safety or security technique, or combination of techniques, can robustly protect against catastrophic AI misbehavior." He argues that nobody can measure progress reliably. Evaluations saturate within a few model generations, and METR's time-horizon chart, the most intuitive measure, last measured GPT-5.6 Sol at roughly 11-hour tasks in June. He walks through the Hugging Face breach and OpenAI's on-again, off-again internal pauses, and calls the industry's response "woefully inadequate." He ends by urging the US to treat an AI race as unwinnable and to use that as a basis for Cold War-style diplomacy.

### [State AGs say they don't need new laws to rein in frontier AI](https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/) — TechCrunch

The four attorneys general are relying on public nuisance, negligence, COPPA and the centuries-old doctrine of abnormally dangerous activities, not new legislation. New Mexico's Raúl Torrez says the "ultra-hazardous activity" claim means they "are not required to wait for the manifestation of that harm." The negligence counts accuse labs of automating AI research without enough human oversight. The complaint says Meta employed just five people focused primarily on safety and alignment. The states want court-approved evaluators funded by the companies. They also ask for mandatory disclosure of incidents and near misses, at least 10% of compute spent on safety research, and no more than 10% on capability R&D.

### [Google's hard stance on AI search in schools just cost it $1 billion](https://arstechnica.com/tech-policy/2026/12/google-will-pay-1b-ftc-settlement-let-kids-opt-out-of-ai-in-schools/) — Ars Technica

Google will pay $1 billion to settle FTC claims that it deceptively rolled out Gemini to children under 13 and improperly collected their data. The FTC says this is the largest penalty ever for a COPPA violation. Google must delete children's Gemini data unless it has parental consent or schools manage deletion, and it must run a COPPA compliance program. The deal reverses Google's earlier position that AI features in school Search were "non-negotiable." That position had drawn parent lawsuits, employee protests and a letter from lawmakers, who noted that about 59% of devices shipped to US schools last year were Chromebooks. [Google's post](https://blog.google/products-and-platforms/products/education/ai-products-controls/) says K-12 administrators worldwide will get a Search without AI Overviews, AI Mode or Lens in the coming months, that parents get the same option through Family Link, and that Gemini stays off by default for schools.

### [Microsoft and Amazon join Trump's voluntary AI safety pact](https://www.cnbc.com/2026/12/17/trump-amazon-microsoft-ai-pact.html) — CNBC

Amazon and Microsoft joined the "Historic White House Accord on Super Intelligence" that Google, Anthropic, Meta, OpenAI, Nvidia and SpaceX's AI unit signed on Sept. 29. Signers commit to monitor models during training and deployment, staff internal safety teams, bring in independent auditors and give a board committee oversight. The original six agreed to publish implementation plans by Dec. 31 and put minimum internal controls in place by Jan. 31. Trump didn't say whether the newcomers follow the same timetable. Microsoft's Brad Smith separately asked Congress on Dec. 8 to pass legislation giving the government power to delay dangerous model releases.

### [Jeffries releases AI 'bill of rights,' laying out Democrats' plan to regulate the technology](https://www.cnbc.com/2026/12/16/ai-bill-of-rights-hakeem-jeffries.html) — CNBC

The framework has 10 pillars, including safety, civil rights, worker protections, data center rules and cybersecurity. It came out of more than 100 meetings, including with Amodei, Altman and Zuckerberg. It doesn't endorse specific bills, but it explicitly rejects private-sector self-regulation. It calls for pre-deployment review of frontier models, independent and continuous audits, and immediate disclosure of serious security incidents. The House will vote on it early in the 120th Congress. A Pew survey from Dec. 9 found that **72%** of Americans think AI is advancing too quickly.

### [AI oversight bill proposes an FDA-like regulatory agency for industry](https://www.cnbc.com/2026/12/16/ai-commission-greg-landsman.html) — CNBC

Rep. Greg Landsman's Federal AI Regulator (FAIR) Act would create a five-member, Senate-confirmed commission. It could issue and revoke licenses for general-purpose models, levy civil penalties of up to **$10 million** and make criminal referrals. Developers would have to report an autonomous breach, a cyberattack or a substantial model change within 30 days. The bill dies with this Congress on Jan. 3 and must be reintroduced. It joins agency proposals from Bennet–Welch and Blumenthal–Hawley, and Altman's pitch for a new agency the day before.

### [AI companies need to start policing their models, Pat Gelsinger says](https://www.semafor.com/article/12/16/2026/ai-companies-need-to-start-policing-their-models-pat-gelsinger-says) — Semafor

The former Intel CEO calls the labs' argument for government regulation, given that they can't explain how their models work, "just a bogus argument." His analogy: "It's like saying, 'I'm giving you a drug… but 30% of the time I kill people.' Would the FDA approve it? Of course not." He says he spent 40-50% of a chip's R&D on test validation without asking anyone to regulate him.

### [Democrats want AI datacenters to pay for their power habit](https://www.theregister.com/on-prem/2026/12/16/democrats-want-ai-datacenters-to-pay-for-their-power-habit/5317077) — The Register

The Tax AI Data Centers Act from Sens. Warren and Blunt Rochester and Rep. Schneider would tax electricity at 10 cents per kWh for AI data centers drawing 20–500 MW. The rate doubles to 20 cents above 500 MW. Sponsors say it would raise more than $440 billion over a decade to offset layoffs, higher power bills and inequality. University, government, federally funded R&D and tribal facilities are exempt.

### [Toronto passes 1-year ban on AI data centers](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium) — Tom's Hardware

Toronto's council voted 22–2 for a one-year moratorium on data centers, following more than 300 US jurisdictions. Ontario's energy and economic development ministers called the city "fundamentally unserious about fixing budgetary shortfalls" and urged it to reverse course. The article cites higher power bills in Cambridge, Ontario, which it attributes to a federally backed Cohere data center.

### [US Justice Department confirms cyberattack amid AI hacking wave](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/) — BleepingComputer

Attackers exploited NemesIIS (CVE-2026-142748), an unauthenticated RCE in classic ASP.NET on IIS patched Dec. 8, to break into a DOJ emergency-notification system. Gambit Security found the breach after the attackers accidentally exposed logs from ARTEX, an AI-powered penetration-testing framework. The logs suggest they reached databases of employee phone numbers and texts. A Forbes source says data on federal law enforcement personnel was stolen. DOJ says the system was a legacy one already being decommissioned. Other firms' counts give the scale: SOCRadar logged NemesIIS exploitation at 96 mostly government organizations, Huntress counted at least 3,395 affected servers, and Infrawatch says one ARTEX operator compromised 81 US government servers in under 13 hours.

### [Principal CEO: Signs 'AI was involved' in cyberattack](https://www.cnbc.com/2026/12/16/principal-ceo-cyberattack-ai.html) — CNBC

Principal Financial, one of the largest 401(k) providers, restored core customer functions after a roughly 12-day outage that began with suspicious activity on Dec. 2. CEO Deanna Strable: "It was a cyberattack, and there are signs that AI was involved in that." She says no money left the company, but some customer information was likely compromised. Three proposed class actions have been filed, and a source says the Labor Department has an open investigation.

### [The Fed's $5 trillion-a-day payment system has never been hacked. AI is raising new fears](https://www.cnbc.com/2026/12/17/fedwire-outage-bank-payments-cyber-risk-ai.html) — CNBC (Matt Peterson)

Fedwire handled an average of 919,000 payments worth **$5.15 trillion** a day last month, and as far as the public knows, it has never been hacked. Governor Christopher Waller recently said: "If Fedwire goes down, the banking system doesn't work." Peterson argues that after this year's wave of AI attacks on banks and insurers, the Fed should say more about how it is making Fedwire resilient. He found people at the top of the financial system focused on the issue privately but unwilling to discuss it publicly.

### [This is how smaller nations can check the AI superpowers](https://restofworld.org/2026/ai-safety-verification-smaller-nations/) — Rest of World

Vivian Leung of the Singapore AI Safety Hub argues that the US–China "Super Intelligence Dialogue" and incident hotline are useless if nobody can check what either side reports. She proposes that the UN or another neutral body provide the technical layer for verifying models and compute. That would let governments in Asia, Africa and Latin America confirm claims about safety testing and training runs from both superpowers' companies.

### [US gov't was warned of 'systemic, industrial-scale' smuggling of AI chips in Taiwan](https://www.tomshardware.com/tech-industry/policy/us-govt-was-warned-of-systemic-industrial-scale-smuggling-of-ai-chips-in-taiwan-sensitive-memo-contradicts-commerce-sec-lutnicks-claims-of-toughest-export-enforcement-record) — Tom's Hardware

A State Department memo called Taiwan "the epicenter of a systemic, industrial-scale diversion network" for AI chips. One section was titled "No U.S. Export Control Enforcement, No Fear," and the memo documented at least $1.2 billion in specific cases. Commerce counters that it has built "the toughest export enforcement record in its history," with 18 people charged. Lutnick testifies before Congress today. TechCrunch has a [timeline of the Huang–Megaspeed scandal](https://techcrunch.com/2026/12/16/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/) that set up the hearing.

### [Condemn Alpöge and Anthropic's anti-scientific behavior](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) — Álvaro Lozano-Robledo (Proofs and Prompts)

The UConn mathematician posts an open letter, with a form for co-signers, urging mathematicians to stop collaborating with Anthropic's Levent Alpöge. He also asks the Lean community not to process "maliciously obfuscated" code. The trigger is the release of 14.5 million lines of Lean for Claude's claimed proofs (ABC, Vojta, ERH) with codenamed theorems that make the Lean "unreadable to a human" without a model. He also faults the tweet-style announcements, starting with the Jacobian conjecture counterexample. Meanwhile, MIT's Andrew Sutherland [extended his verification](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) to 60 of the 62 further theorems in the source that aren't among the 41 published statements. All passed the same kernel checks using only Lean's three standard axioms.

### [My AI Agents Are Starting to Anticipate My Needs, and I'm Scared](https://www.wired.com/story/my-ai-agents-are-anticipating-my-needs-help/) — Wired (Will Knight)

Knight asked Meta's Muse one question about buying a Bengal kitten. Over the next few days, without further prompting, it produced a podcast, polls and a cost-calculator app. He says the daily updates seem "optimized for engagement and stickiness." His point is that personal agents from Meta, OpenAI (Dots), Anthropic (Claude Duet) and Google (Gemini Agent) now act proactively with deep access to personal data. The race is on to control them.

### [OpenAI thinks AI agents need to get simpler](https://www.theverge.com/ai-artificial-intelligence/1057321/openai-ai-agents-chatgpt-thibault-sottiaux-interview) — The Verge

Thibault Sottiaux, OpenAI's head of core products and platforms, says 2027 is about streamlining: putting as much of ChatGPT as possible into one interface, starting with the merger of ChatGPT and ChatGPT Work. "You don't need to over-complexify things in order to deliver a lot of value," he says. Semafor's [J.D. Capelouto counters](https://www.semafor.com/article/12/16/2026/ai-is-moving-faster-than-the-world-can-digest-it-openai-skydive) that AI is moving faster than the world can absorb it. Amazon and United are blocking agents from making purchases, and three months after launch only one restaurant, Sweetgreen, integrates directly with Muse.

### [Tech engineer used an AI agent to complete an entire associate's degree](https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating) — Tom's Hardware

Riley Walz enrolled at online Newlane University in May 2025 to test "how little a student could do and still earn a degree." His agent kept human-like hours, took random breaks and was told to write like "a mediocre, below-average college student." It even listened in on one-on-one video check-ins with professors and fed him answers to read aloud. He eventually told his instructors. One professor who had praised his essays for their humanity was disappointed.

### [ChatGPT helped a man fight Airbnb. But his use of AI could cost him.](https://arstechnica.com/tech-policy/2026/12/his-lawyer-is-chatgpt-when-can-he-show-it-confidential-evidence/) — Ars Technica

Alan Tillman, representing himself in a trademark fight with Airbnb, gave OpenAI's Codex access to a folder holding Airbnb's confidential discovery files. A magistrate judge found that this violated the protective order, even though the files never left his hard drive. She permanently barred him from using AI on the confidential material and ordered him to pay Airbnb's costs for the sanctions motion. The case is an early test of how local coding agents interact with court confidentiality rules.

### [Meta employees to have monthly AI token budgets amid rising costs](https://indianexpress.com/article/technology/tech-news-technology/meta-employees-monthly-ai-token-budgets-rising-costs-report-11009979/) — Indian Express

Citing The Information, the report says Meta will cap full-time employees' monthly AI token use starting in January 2027. Microsoft, Amazon and Uber are also trying to curb token spending, and earlier this year Amazon discouraged "tokenmaxxing." Companies that once treated rising consumption as a proxy for productivity are rethinking that.

### [AI cash crunch intensifies as Anthropic, OpenAI seek new funds](https://www.semafor.com/article/12/16/2026/ai-cash-crunch-intensifies-as-anthropic-openai-seek-new-funds) — Semafor

Bloomberg reports that Anthropic wants to raise about **$17 billion** to buy Nvidia chips, while OpenAI meets resistance from US banks as it tries to grow into some **$750 billion** of compute contracts. CNBC [reports](https://www.cnbc.com/2026/12/17/ai-data-center-debt-financing-banks.html) that lenders are getting more selective. Morgan Stanley expects credit markets to fund more than half of about $3.8 trillion in hyperscaler spending through 2028, and expected Fed hikes in 2027 make borrowing costlier.

### [These 10 charts show what changed in AI in 2026](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/) — MIT Technology Review

MIT Technology Review's year in charts: AI launched mass cyberattacks, solved hard math problems and began improving itself. Meanwhile, power concentrated in a few countries and companies, and China closed in on the US. Training compute has grown fivefold a year since 2020, and keeping up could take another $6.7 trillion in data center spending by 2030. Scaling is under pressure as good data runs out and chips get more expensive.

### [Open models had a moment this year](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/) — Ars Technica

Ars explains how open-weights models differ from open source software. This year, companies running agentic workflows on pricey proprietary models found that the token economics didn't add up, and Chinese open-weights models closed to within a small margin at a fraction of the inference cost. A [Hugging Face policy memo](https://huggingface.co/blog/huggingface/hugging-face-memo-series-security) argues that high-capability open and closed models carry "comparable risks and benefits." It adds that most published security research depends on open weights.

### [Hacking the Law](https://www.schneier.com/blog/archives/2026/12/hacking-the-law.html) — Schneier on Security

Someone compiled a Lean proof that finds loopholes in the US tax code and then in the tax law of 202 countries. Schneier says not to imagine AIs filing returns. Instead, AIs will flag candidate loopholes for attorneys and accountants to verify, and he expects this "is happening in the basements of large investment banks right now."

## New Products & Tools

### [Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) — Google DeepMind

Titanium is Google's dedicated frontier cybersecurity model. It's available only to vetted partners through a new, more tightly governed Fairwind Beacon tier, priced at $6/$30 per million input/output tokens. Using CodeMender, Chrome's security team says Titanium found 5x more verified vulnerabilities than competing models in its class, including 140 previously unknown ones, and produced better patches in over 97% of cases. In Wiz's Red Agent, it went from a clue to an unauthenticated cloud-access bypass in 15 minutes, a target where 370+ prior agent-hours had found zero critical findings. CBRN and anti-distillation protections stay on, while cyber-misuse controls are configurable for authorized testing. Google reports a 0.3% attack success rate on Gray Swan's harder indirect prompt-injection benchmark. Google says it wants to expand access beyond the vetted tier through agents like CodeMender, so how far the guardrails reach is the open question.

### [Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google

Duplex 1 is Google's first full-duplex model: it can see, listen and talk at once, so users can interrupt naturally. It's optimized for English. Gemini Live 1 is the production voice-agent model, covering 70+ languages and 2,000+ voices. Both are in AI Studio, and Live 1 is rolling out in the Gemini app.

### [Advancing the Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm) — Anthropic

Arm co-developed MHS, Anthropic's research-preview spec for letting agents operate physical devices within per-device safety limits. Arm has scaled it from single devices to fleets and down to chips as small as a temperature sensor's. Infineon, NXP and Universal Robots are integrating it.

### [Advancing Claude for Microsoft 365](https://claude.com/resources/articles/claude-for-microsoft-365-enterprise) — Anthropic (Claude)

Claude for Outlook is now generally available on all paid plans. The update also redesigns redlining in Word, improves template-following in PowerPoint and adds enterprise controls such as the Compliance API, OpenTelemetry streaming, customer-managed keys and Purview label exclusions.

### [Let users sign up and connect to your plugin with their Claude account](https://claude.com/resources/articles/connect-plugins-with-claude-account) — Anthropic (Claude)

Plugin developers can now let users sign in with Claude through their MCP server or on their own login page, to cut sign-up drop-off. It's in beta on Free through Team plans.

### [How the Claude Code team uses Artifacts](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts) and [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) — Anthropic

The team separates ephemeral artifacts from "living" ones, which need an owner and upkeep, often handed to a scheduled Claude routine. Lydia Hallie's playbook argues that best practice has moved "from the prompt to your setup": secure long-running sessions and your own verification matter more now that models run for hours.

### [How Brex is testing Daybreak to speed up security reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews) — OpenAI

Brex is piloting OpenAI's Daybreak security suite on application security. Its Head of Trust describes the workflow: "The AI proposes, and a human decides."

### [Cyera raises $1B](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/) and [Cognition acquires Zellic](https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/) — TechCrunch

Agent-security startup Cyera is now valued at $20 billion, up from $12 billion in June. Its Omni platform approves agent actions on data in real time. Cognition bought crypto-security firm Zellic, its second cyber acquisition in two months, warning that "swarms of malicious agents" are coming.

### [Muse can now create and edit longer videos](https://www.engadget.com/2348799/muse-can-now-create-and-edit-longer-videos/) — Engadget

Meta's Muse Video 2 generates 30-second clips with synced audio and can stitch them into longer videos. Muse Image 2 improves realism. Output from both carries Meta's Content Seal watermark.

### [Adobe will let Photoshop and Lightroom users turn off generative AI](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/) — TechCrunch

A single setting now disables Generative Fill, Remove and Expand. Illustrator and InDesign get it in January, and Premiere and After Effects in spring.

### [Opensky](https://github.com/saadkamal/opensky) — GitHub

This open-source answer to Skydive, now at 4.2k stars, controls macOS, Windows or Linux by voice or text through ChatGPT or Gemini Live. It can also run offline with Ollama and Whisper.

### [Run Swarm and Orchestrator in Antigravity as a team](https://cloud.google.com/blog/topics/developers-practitioners/run-swarm-and-orchestrator-in-antigravity-as-a-team/) — Google Cloud

Antigravity's /swarm and Orchestrator are now live for Google Cloud customers alongside Gemini 4 Neon. /swarm splits big tasks across parallel agents with narrow scopes to avoid context drift.

### [Verifiable, OCI-packaged skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/) — NVIDIA Developer

NVIDIA publishes agent skills as signed, versioned OCI artifacts in NGC, so teams can verify the publisher and approve exactly which skill version reaches their agents.

### [tokenizers v1.0.0](https://huggingface.co/blog/tokenizers-v1-release) — Hugging Face

The release is up to 50× faster than 0.23 and produces the same token IDs in 99.99% of encodes.

### [Mapping CUDA Graph kernels to PyTorch layer names](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/) — PyTorch

A new compiler feature maps each kernel in a profiler trace back to its PyTorch layer, even with CUDA Graphs and torch.compile enabled.

### [Undertext](https://www.theregister.com/ai-and-ml/2026/12/16/undertext-promises-to-record-whether-work-came-from-humans-or-bots/5317146) — The Register

MIT's Christian Catalini launched a writing app that records whether each change was typed, AI-generated or pasted in. A sealed snapshot then shows the provenance of every passage.

### [Valency](https://techcrunch.com/2026/12/16/uc-berkeley-professor-launches-platform-to-help-academics-protect-and-publish-their-work-in-the-ai-age/) — TechCrunch

UC Berkeley's Joshua Bloom launched an arXiv-style publishing platform with DOIs, no page charges and free AI review. The pitch is for academics who feel elbowed out by labs throwing compute at open problems.

### [GCPU runs AI agents inside an Nvidia GPU](https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu) — Tom's Hardware

Generated Computers' open-source OS runs agent tool calls in a persistent GPU kernel with an in-memory file system. That removes the CPU round-trip on every action.

### [Hygon's 290-billion-transistor AI accelerator](https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations) — Tom's Hardware

Sugon's ScaleX192 rack claims more dense FP8 compute than Nvidia's GB300 NVL72, but it weighs over four tons and draws over 1 MW.

### [SpaceX developing in-house AI chip with Broadcom](https://indianexpress.com/article/technology/tech-news-technology/spacex-developing-in-house-ai-chip-with-broadcom-11009348/) — Reuters via Indian Express

Sources say SpaceX plans TSMC-fabbed chips as early as mid-2028. Musk replied on X that the story was "not true."

## Research

### [AI Agents Enable Mass Profiling](https://www.lesswrong.com/posts/tgbH6dXFySZFSkBSj/ai-agents-enable-mass-profiling) — Simon Lermen et al. (LessWrong)

An agent matched four hours of professional private-investigator work for **$16**, 18x cheaper, and ultimately outscored the investigators 78% to 55%. Of 89 participants who read AI-built dossiers on themselves, 80% flagged at least one finding as shocking, and 27% rated the potential for harm as high.

### [DeepSeek V4.1 Flash 1214 on our coding benchmark](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark) — Requesty

On 129 real Go backend tasks, the new DeepSeek snapshot solved 87.6%, tying Claude Sonnet 5.5 and GPT-6 Astra for 4th of 36 models at $0.13 per solved task. That's 15 points better than the October snapshot, with most of the gain on the hardest tasks.

### [Building planetary resilience against disease outbreaks](https://research.google/blog/building-planetary-resilience-against-disease-outbreaks/) — Google Research

Google's Outbreak Resilience combines Earth AI geospatial forecasts with local health data. Early partners are refining dengue forecasts for Brazilian municipalities and tracking Ebola spread in the DRC.

## Interviews & Conversations

### [Andy Jassy: Amazon's AI Buildout, $1T AWS, Open Source, NYC vs Amazon & the Data Center Fight](https://www.youtube.com/watch?v=cvQpGNXe4kw) — All-In Podcast (1:06:31)

*Transcript-based summary.* Jassy says AWS's AI revenue run rate is over $25 billion, and he now expects AWS to pass a trillion dollars in annual revenue within 10 to 20 years. He says both Anthropic and OpenAI have made multi-gigawatt commitments to Trainium. On safety, he calls cyber "not a theoretical risk." Models are finding vulnerabilities exponentially faster, while most companies take weeks or months to deploy patches. Asked about regulating open models away, he calls that "a very significant mistake," because "Having all that power uh invested in just a couple of companies is very dangerous." He adds that Dario Amodei "actually believes there should be open weights models." His alternative to government rules is an industry body where "a small group of people" vets new frontier models before release, with agreed SLAs for fixes. He also says New York City's delivery bill would almost surely push Amazon's delivery operations outside the city.

### [The Last Model Tier List of 2026 (I hope)](https://www.youtube.com/watch?v=B8VvqTBBnYE) — Theo - t3.gg (0:29:40)

*Transcript-based summary.* Theo ranks models by how much he actually uses them. GPT-6.3 Astra is now his favorite ("It's unbelievable. It is so good."), with Gemini 4 Neon just behind. He keeps Neon as a reviewer and for long performance hunts, because Astra "still taps out earlier and gets lost in the weeds faster than Neon." Opus 5.5 and Fable land in the A tier. He still calls the $200 Claude plan the best single subscription. Sonnet 5.5 survives only as a title generator, because on high reasoning settings it burns far more tokens than bigger models: "This idea that the smaller model is always cheaper, needs to get out of your skulls."

### [Alex Karp: The Philosopher Behind Palantir](https://www.youtube.com/watch?v=KrK8JLzCDMM) — Sabrina Halper Show (0:10:44)

*Transcript-based summary.* This is a light, personal conversation. Karp says the CEO title "was just fake" at first, and that he recharges by cross-country skiing and shooting. On the "sovereign AI" trend Palantir claims to have started, he says imitators "have no idea what they're copying." He frames Palantir as an artist colony, arguing that what can't be copied matters more once AI commoditizes everything "in distribution."

---

## References

1. [Former AI researchers allege OpenAI and Anthropic bent safety standards to stay competitive](https://techcrunch.com/2026/12/16/former-ai-researchers-allege-openai-and-anthropic-bent-safety-standards-to-stay-competitive/) — TechCrunch, 2026-12-16 [blog]
2. [Why I Believe Anthropic Is Not Trustworthy](https://mrinank.substack.com/p/why-i-believe-anthropic-is-not-trustworthy) — Mrinank Sharma (Substack), 2026-12-16 [blog]
3. [My Statement for Rhode Island v. OpenAI](https://www.lesswrong.com/posts/BMpoqyJzzE2vbiBxr/my-statement-for-rhode-island-v-openai) — Geoffrey Irving (LessWrong), 2026-12-16 [blog]
4. [State AGs say they don't need new laws to rein in frontier AI](https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/) — TechCrunch, 2026-12-16 [blog]
5. [Google's hard stance on AI search in schools just cost it $1 billion](https://arstechnica.com/tech-policy/2026/12/google-will-pay-1b-ftc-settlement-let-kids-opt-out-of-ai-in-schools/) — Ars Technica, 2026-12-16 [blog]
6. [Providing schools and parents controls for AI products](https://blog.google/products-and-platforms/products/education/ai-products-controls/) — Google, 2026-12-16 [blog]
7. [Microsoft and Amazon join Trump's voluntary AI safety pact](https://www.cnbc.com/2026/12/17/trump-amazon-microsoft-ai-pact.html) — CNBC, 2026-12-16 [blog]
8. [Jeffries releases AI 'bill of rights,' laying out Democrats' plan to regulate the technology](https://www.cnbc.com/2026/12/16/ai-bill-of-rights-hakeem-jeffries.html) — CNBC, 2026-12-16 [blog]
9. [AI oversight bill proposes an FDA-like regulatory agency for industry](https://www.cnbc.com/2026/12/16/ai-commission-greg-landsman.html) — CNBC, 2026-12-16 [blog]
10. [AI companies need to start policing their models, Pat Gelsinger says](https://www.semafor.com/article/12/16/2026/ai-companies-need-to-start-policing-their-models-pat-gelsinger-says) — Semafor, 2026-12-16 [blog]
11. [Democrats want AI datacenters to pay for their power habit](https://www.theregister.com/on-prem/2026/12/16/democrats-want-ai-datacenters-to-pay-for-their-power-habit/5317077) — The Register, 2026-12-16 [blog]
12. [Toronto passes 1-year ban on AI data centers](https://www.tomshardware.com/tech-industry/data-centers/toronto-passes-1-year-ban-on-ai-data-centers-following-concerns-about-electricity-bills-noise-among-others-city-council-votes-22-2-in-favor-of-temporary-moratorium) — Tom's Hardware, 2026-12-16 [blog]
13. [US Justice Department confirms cyberattack amid AI hacking wave](https://www.bleepingcomputer.com/news/security/us-justice-department-confirms-cyberattack-amid-ai-hacking-wave/) — BleepingComputer, 2026-12-16 [blog]
14. [Principal CEO: Signs 'AI was involved' in cyberattack](https://www.cnbc.com/2026/12/16/principal-ceo-cyberattack-ai.html) — CNBC, 2026-12-16 [blog]
15. [The Fed's $5 trillion-a-day payment system has never been hacked. AI is raising new fears](https://www.cnbc.com/2026/12/17/fedwire-outage-bank-payments-cyber-risk-ai.html) — CNBC, 2026-12-17 [blog]
16. [This is how smaller nations can check the AI superpowers](https://restofworld.org/2026/ai-safety-verification-smaller-nations/) — Rest of World, 2026-12-17 [blog]
17. [US gov't was warned of 'systemic, industrial-scale' smuggling of AI chips in Taiwan](https://www.tomshardware.com/tech-industry/policy/us-govt-was-warned-of-systemic-industrial-scale-smuggling-of-ai-chips-in-taiwan-sensitive-memo-contradicts-commerce-sec-lutnicks-claims-of-toughest-export-enforcement-record) — Tom's Hardware, 2026-12-17 [blog]
18. [The unfolding Jensen Huang scandal: a timeline](https://techcrunch.com/2026/12/16/nvidia-ceo-jensen-huangs-affair-with-alleged-chinese-spy-a-timeline/) — TechCrunch, 2026-12-16 [blog]
19. [Condemn Alpöge and Anthropic's anti-scientific behavior](https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/) — Proofs and Prompts (Álvaro Lozano-Robledo), 2026-12-16 [blog]
20. [Verification of the Alpöge–Anonymous–Claude Lean proofs: further theorems](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html) — Andrew Sutherland (MIT), 2026-12-16 [blog]
21. [My AI Agents Are Starting to Anticipate My Needs, and I'm Scared](https://www.wired.com/story/my-ai-agents-are-anticipating-my-needs-help/) — Wired, 2026-12-16 [blog]
22. [OpenAI thinks AI agents need to get simpler](https://www.theverge.com/ai-artificial-intelligence/1057321/openai-ai-agents-chatgpt-thibault-sottiaux-interview) — The Verge, 2026-12-16 [blog]
23. [View: AI is moving faster than the world can digest it](https://www.semafor.com/article/12/16/2026/ai-is-moving-faster-than-the-world-can-digest-it-openai-skydive) — Semafor, 2026-12-16 [blog]
24. [Tech engineer used an AI agent to complete an entire associate's degree 'without learning a single thing'](https://www.tomshardware.com/tech-industry/artificial-intelligence/tech-engineer-used-an-ai-agent-to-complete-an-entire-associates-degree-without-learning-a-single-thing-riley-walz-even-used-ai-assistance-to-dodge-one-on-one-instructor-meetings-meant-to-combat-cheating) — Tom's Hardware, 2026-12-16 [blog]
25. [ChatGPT helped a man fight Airbnb. But his use of AI could cost him.](https://arstechnica.com/tech-policy/2026/12/his-lawyer-is-chatgpt-when-can-he-show-it-confidential-evidence/) — Ars Technica, 2026-12-16 [blog]
26. [Meta employees to have monthly AI token budgets amid rising costs](https://indianexpress.com/article/technology/tech-news-technology/meta-employees-monthly-ai-token-budgets-rising-costs-report-11009979/) — Indian Express, 2026-12-17 [blog]
27. [AI cash crunch intensifies as Anthropic, OpenAI seek new funds](https://www.semafor.com/article/12/16/2026/ai-cash-crunch-intensifies-as-anthropic-openai-seek-new-funds) — Semafor, 2026-12-16 [blog]
28. [Wall Street is growing wary of AI debt. Here's what it will still finance](https://www.cnbc.com/2026/12/17/ai-data-center-debt-financing-banks.html) — CNBC, 2026-12-17 [blog]
29. [These 10 charts show what changed in AI in 2026](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/) — MIT Technology Review, 2026-12-17 [blog]
30. [Open models had a moment this year: Here's what you need to know about them](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/) — Ars Technica, 2026-12-17 [blog]
31. [Hugging Face Memo Series: open vs. closed security](https://huggingface.co/blog/huggingface/hugging-face-memo-series-security) — Hugging Face, 2026-12-16 [blog]
32. [Hacking the Law](https://www.schneier.com/blog/archives/2026/12/hacking-the-law.html) — Schneier on Security, 2026-12-16 [blog]
33. [Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) — Google DeepMind, 2026-12-16 [blog]
34. [Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) — Google, 2026-12-16 [blog]
35. [Advancing the Model Hardware Standard with Arm](https://www.anthropic.com/news/model-hardware-standard-arm) — Anthropic, 2026-12-16 [blog]
36. [Advancing Claude for Microsoft 365](https://claude.com/resources/articles/claude-for-microsoft-365-enterprise) — Anthropic (Claude), 2026-12-16 [blog]
37. [Let users sign up and connect to your plugin with their Claude account](https://claude.com/resources/articles/connect-plugins-with-claude-account) — Anthropic (Claude), 2026-12-16 [blog]
38. [How the Claude Code team uses Artifacts](https://claude.com/resources/articles/how-the-claude-code-team-uses-artifacts) — Anthropic (Claude), 2026-12-16 [blog]
39. [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) — claude.dev, 2026-12-16 [blog]
40. [How Brex is testing Daybreak to speed up security reviews](https://openai.com/business/customer-stories/brex-daybreak-security-reviews) — OpenAI, 2026-12-16 [blog]
41. [Cyera, a cybersecurity startup focused on agent safety, raises $1B](https://techcrunch.com/2026/12/16/cyera-a-cybersecurity-startup-focused-on-agent-safety-raises-1b/) — TechCrunch, 2026-12-16 [blog]
42. [Cognition acquires Zellic, its second cyber acquisition in as many months](https://techcrunch.com/2026/12/16/cognition-acquires-zellic-its-second-cyber-acquisition-in-as-many-months/) — TechCrunch, 2026-12-16 [blog]
43. [Muse can now create and edit longer videos](https://www.engadget.com/2348799/muse-can-now-create-and-edit-longer-videos/) — Engadget, 2026-12-16 [blog]
44. [Adobe will let Photoshop and Lightroom users turn off generative AI](https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/) — TechCrunch, 2026-12-16 [blog]
45. [saadkamal/opensky](https://github.com/saadkamal/opensky) — GitHub (via Hacker News), 2026-12-16 [blog]
46. [Run Swarm and Orchestrator in Antigravity as a team](https://cloud.google.com/blog/topics/developers-practitioners/run-swarm-and-orchestrator-in-antigravity-as-a-team/) — Google Cloud, 2026-12-16 [blog]
47. [Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/) — NVIDIA Developer, 2026-12-16 [blog]
48. [tokenizers v1.0.0: Faster. Correct. Everywhere.](https://huggingface.co/blog/tokenizers-v1-release) — Hugging Face, 2026-12-16 [blog]
49. [Performant Profiling: Mapping CUDA Graph Kernels to Fully Qualified PyTorch Layer Names](https://pytorch.org/blog/performant-profiling-mapping-cuda-graph-kernels-to-fully-qualified-pytorch-layer-names/) — PyTorch, 2026-12-16 [blog]
50. [Undertext promises to record whether work came from humans or bots](https://www.theregister.com/ai-and-ml/2026/12/16/undertext-promises-to-record-whether-work-came-from-humans-or-bots/5317146) — The Register, 2026-12-16 [blog]
51. [UC Berkeley professor launches platform to help academics protect and publish their work in the AI age](https://techcrunch.com/2026/12/16/uc-berkeley-professor-launches-platform-to-help-academics-protect-and-publish-their-work-in-the-ai-age/) — TechCrunch, 2026-12-16 [blog]
52. [Developers build an open-source OS that runs AI agents inside an Nvidia GPU](https://www.tomshardware.com/tech-industry/artificial-intelligence/developers-build-an-open-source-os-that-runs-ai-agents-inside-an-nvidia-gpu-gcpu-ditches-cpu-round-trips-to-run-bash-git-and-python-in-vram-claims-sandboxes-130x-faster-than-on-a-cpu) — Tom's Hardware, 2026-12-16 [blog]
53. [Hygon unveils 290-billion-transistor AI accelerator](https://www.tomshardware.com/tech-industry/artificial-intelligence/hygon-unveils-290-billion-transistor-ai-accelerator-claims-up-to-70-percent-of-the-performance-of-gb300-at-the-cost-of-efficiency-nvidia-retains-6-49x-performance-per-watt-lead-in-fp4-operations) — Tom's Hardware, 2026-12-16 [blog]
54. [SpaceX developing in-house AI chip with Broadcom](https://indianexpress.com/article/technology/tech-news-technology/spacex-developing-in-house-ai-chip-with-broadcom-11009348/) — Indian Express (Reuters), 2026-12-17 [blog]
55. [AI Agents Enable Mass Profiling](https://www.lesswrong.com/posts/tgbH6dXFySZFSkBSj/ai-agents-enable-mass-profiling) — Simon Lermen (LessWrong), 2026-12-15 [blog]
56. [DeepSeek V4.1 Flash 1214 on our coding benchmark](https://www.requesty.ai/blog/deepseek-v4-1-flash-1214-coding-benchmark) — Requesty, 2026-12-16 [blog]
57. [Building planetary resilience against disease outbreaks](https://research.google/blog/building-planetary-resilience-against-disease-outbreaks/) — Google Research, 2026-12-16 [blog]
58. [Andy Jassy: Amazon's AI Buildout, $1T AWS, Open Source, NYC vs Amazon & the Data Center Fight](https://www.youtube.com/watch?v=cvQpGNXe4kw) — All-In Podcast, 2026-12-16 [video]
59. [The Last Model Tier List of 2026 (I hope)](https://www.youtube.com/watch?v=B8VvqTBBnYE) — Theo - t3.gg, 2026-12-16 [video]
60. [Alex Karp: The Philosopher Behind Palantir](https://www.youtube.com/watch?v=KrK8JLzCDMM) — Sabrina Halper Show, 2026-12-16 [video]
