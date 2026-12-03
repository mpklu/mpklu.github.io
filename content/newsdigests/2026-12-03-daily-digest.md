+++
date = '2026-12-03'
title = 'AI Daily Digest — 2026-12-03'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **The NSA told national-security system owners to move to post-quantum cryptography immediately, and the reason is AI, not quantum computers.** The agency said "Frontier SI companies have engaged with the U.S. government to responsibly disclose recent discoveries that impact the security of some cryptographic systems currently in use." Its joint statement with CISA and the Office of the National Cyber Director says the advances "do not present an immediate and widespread threat to that cryptography", but it does not name the affected algorithms. Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle signed a joint statement backing the guidance. Cryptographer Filippo Valsorda reads the advisory's inventory list as saying that "256-bit elliptic curves (P-256 and Curve25519/X25519/Ed25519) are likely broken or significantly weaker than we thought". Cloudflare pulled its fully post-quantum target forward from 2029 to 2027. Bitcoin fell 13% on Thursday morning. ([Anthropic](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography), [Filippo Valsorda](https://words.filippo.io/nsa-advisory), [Cloudflare](https://blog.cloudflare.com/project-quantum-leap), [CNBC](https://www.cnbc.com/2026/12/03/bitcoin-btc-crypto-quantum-security-risks.html))
- **Nvidia's general counsel contradicted Jensen Huang, according to the lawmakers who questioned him.** Tim Teter testified that Megaspeed executive Alice Huang asked the Nvidia CEO for a government-relations job while he was in China with President Trump. Rep. Gregory Meeks said Huang "didn't mention that" in his own testimony. CNBC reports that Nvidia A800 chips trained the AI on a Chinese satellite that Iran later used to target U.S. bases. Sens. Warren and Wyden are asking whether Nvidia changed its accounting to hide its Singapore sales. Huang testifies publicly to the Senate Banking Committee today. ([CNBC](https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html), [The Verge](https://www.theverge.com/policy/1049204/tim-teter-jensen-huang-congress-interview), [CNBC](https://www.cnbc.com/2026/12/03/nvidia-china-iran-satellite-attack.html))
- **Dwarkesh Patel wants AI labs barred from using a model to build its successor until the public has been using it for 90 days.** He argues that public use is the only real test of whether a model is aligned. In his analogy, keeping a model internal while it builds the next one is like deciding "your pitbull is too dangerous to bring along with you at the park, so you're leaving it home alone with your baby." A LessWrong analysis finds that Dario Amodei's proposed 60-day waiting period would delay superintelligence by only 126 days. Scale AI's new RSI Bench suggests today's models still give up too easily to drive self-improvement. ([Dwarkesh Patel](https://www.dwarkesh.com/p/no-internal-external-gap), [LessWrong](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days), [Wired](https://www.wired.com/story/dont-panic-ai-is-still-too-lazy-to-improve-itself-for-now/))
- **Off-the-shelf AI hacking agents are now running real campaigns.** Perplexity fended off an autonomous agent built on the open-source Cairn framework that fired about 48,000 requests in 13 minutes, hunting for Amazon Bedrock credentials. SOCRadar found a server where a criminal had used the Strix pentesting agent against payment platforms, holding 184,965 card numbers with matching CVVs. ([BleepingComputer](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/), [The Register](https://www.theregister.com/security/2026/12/02/thieves-steal-thousands-of-payment-cards-and-their-cvvs-in-agentic-attack-on-payment-platforms/5314012))
- **Bernie Sanders called AI a national emergency on the Senate floor, and Zoho stopped training software developers.** "I would rather be safe than sorry," Sanders said, citing Bengio and Hinton. Zoho founder Sridhar Vembu says its school is not taking new software-development students "because job prospects are poor." ([TechCrunch](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/), [The Register](https://www.theregister.com/software/2026/12/03/zoho-stops-training-developers-because-it-doesnt-think-theyll-get-jobs/5314169))

## Analysis & Opinion

### [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory) — Filippo Valsorda

Valsorda reads the NSA advisory line by line. He concludes that the advisory describes a classical attack, not a quantum one. In his view, no quantum algorithm could pose that threat "without also a big progress in CRQC development", and the advisory doesn't mention any such progress. The tell is the list of algorithms operators must inventory. It singles out every elliptic curve other than P-384 and P-521, plus EdDSA and pairing-based cryptography. By his reading, that implicates P-256 and the whole Curve25519 family. He says ML-KEM and ML-DSA look fine, and that the NSA now explicitly allows the X25519MLKEM768 hybrid key exchange, which it had previously advised against, so that people can migrate faster. His advice: post-quantum key exchange everywhere first, then post-quantum authentication, because "PQ auth also went from a later thing to a now thing."

### [Why the NSA wants you to hurry](https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry) — Ryan Hurst

Hurst is less sure than Valsorda that the inventory list signals a specific break. "I read the same list with less confidence," he writes. The NSA's earlier guidance already required P-384 and RSA-3072, so those would appear with or without a new attack. He points out that the agencies don't say which algorithms are affected, how much security margin was lost, or what an attack would cost. He notes that the UK's NCSC simply pointed organizations back to its existing deadline of January 1, 2031. His practical advice holds either way: put the migration in the next contract, and make sure you can swap algorithms again without an outage.

### [NSA Urging Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) — Bruce Schneier

Schneier says the advisory surprised him because the post-quantum algorithms are new and far less studied. "I think they are more vulnerable to AI cryptanalysis, not safer alternatives," he writes. He resolves the puzzle the same way Valsorda does: the inventory language "implies a break to elliptic curve systems."

### [Tech companies issue urgent call for advanced security over AI threat](https://www.bbc.co.uk/news/articles/cm9w9xrkqk5no) — BBC News

The BBC captures the split in how the warning was delivered. Cloudflare CEO Matthew Prince posted: "Yes, we were briefed on something. Yes, it's a big deal. No, we can't give you all the details yet." Ciaran Martin, the former head of the UK's National Cyber Security Centre, called that post "grotesquely irresponsible" and noted that NCSC guidance still gives organizations until 2031. Prince later added that "we have time before any potential techniques are released, but this is no longer a drill". Wired reports that SpaceX added its name to the joint statement after Musk said he had missed it between meetings. ([Wired](https://www.wired.com/story/openai-and-anthropic-among-those-to-sound-big-alarm-over-global-cyber-security/))

### [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) — Jason A. Donenfeld

WireGuard's author tells users that they can protect themselves today with the protocol's 256-bit pre-shared key. They can also run a post-quantum key exchange inside the tunnel and feed the result into the pre-shared key slot. He has begun work on a WireGuard v2 with new primitives, and is frank about the cost: "ECC was really in an ergonomic sweet spot, which we'll have to move on from." OpenSSH [published its own post-quantum guidance](https://www.openssh.org/pq.html) the same day.

### [Anthropic and OpenAI should release their secret internal models](https://www.dwarkesh.com/p/no-internal-external-gap) — Dwarkesh Patel

Patel proposes an amendment to Dario Amodei's pacing proposal: a model's waiting period should start only once the public can use it. His argument is that public deployment is the only working alignment test. Evaluations increasingly fail because models can tell when they are being tested, so a lab that won't release a model has no business letting it build its successor. He also wants the public to see how capable the internal agent swarms already are. And he argues that guaranteed external access lowers the stakes for whoever comes second, which cools the race. The essay accompanies his video, summarized under Interviews.

### [On Dario's Second Pacing the Frontier Essay](https://thezvi.substack.com/p/on-darios-second-pacing-the-frontier) — Zvi Mowshowitz

Zvi works through Amodei's Part 2 principle by principle: risk assessments, embedded evaluators with employee-like access, and a speed limit on full recursive self-improvement. He calls the essay's foundation an operational-excellence theory of alignment and rejects it. Anthropic's "race to the top" still means racing to superintelligence, and he thinks Anthropic's "top" is "still woefully inadequate".

### [A 60-day waiting period would delay ASI by only 126 days](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days) — Dewi Gould & J Bostock (LessWrong)

The authors ran the AI Futures Project's takeoff model. A 60-day wait before using a new model for internal R&D delays superintelligence by about four months, and Anthropic's current 14-day commitment buys about 37 days. The reason is that research continues on the best already-deployed model, which is only slightly behind. Halting all R&D after every model release would buy about three years. They ask Anthropic to publish its intended schedule for lengthening the wait, and its definition of internal R&D, in advance.

### [Don't Panic: AI Is Still Too Lazy to Improve Itself (For Now)](https://www.wired.com/story/dont-panic-ai-is-still-too-lazy-to-improve-itself-for-now/) — Wired

Scale AI's RSI Bench tests ten components of AI R&D. OpenAI's GPT-6.2 Astra improved on the baselines by 29.7% and Claude Fable 5.2 by 27.4%, while Grok 4.7 managed just 4.7%. Every model struggled with pretraining. Scale's Darvin Yi says what human researchers have and models lack is persistence: "Whether it's stubbornness, OCD, or just wanting to see a better result and not being satisfied, there's some kind of drive that keeps us going iteration after iteration."

### [Bernie Sanders declares AI a 'national emergency' and calls upon Congress to 'prevent a catastrophe for humanity'](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/) — TechCrunch

On the Senate floor, Sanders said Congress is letting a product "that leading experts warn could potentially wipe out all of humanity" be built "without even the most basic safeguards." He spent much of the speech quoting Bengio, Hinton and researchers who have left frontier labs. He noted that of 47 local ballot measures on AI data centers this year, only one favoring development passed. The Rundown notes that only the president can declare a national emergency, so the declaration is symbolic, and that Sanders plans to reintroduce his bills for an advanced-AI pause and a superintelligence ban next year. ([The Rundown](https://therundownai.beehiiv.com/p/bernie-sanders-declares-ai-a-national-emergency))

### [Zoho stops training developers because it doesn't think they'll get jobs](https://www.theregister.com/software/2026/12/03/zoho-stops-training-developers-because-it-doesnt-think-theyll-get-jobs/5314169) — The Register

The Indian SaaS company's free, stipend-paying Zoho Schools is closing its software-development track. Founder Sridhar Vembu wrote that it "is not taking new students to train in software development because job prospects are poor", and that it will train students in medical instruments, chip design and robotics instead. It is the starkest example yet of a large employer reorganizing its talent pipeline around expected AI coding capability.

### [Global economy to add 89 million net new jobs by 2032 — but worker skills gap looms](https://www.cnbc.com/2026/12/03/global-economy-jobs-skills-gap.html) — CNBC

The World Economic Forum projects that 217 million jobs will be created and 128 million displaced by 2032. AI is the biggest driver of both, but its net contribution is just 400,000 jobs. 64% of workers may need retraining, and 14% are expected to miss out on the training they need.

### [New Human Rights Complaint Targets OpenAI's Emissions](https://www.wired.com/story/new-human-rights-complaint-targets-openais-emissions/) — Wired

ClientEarth and the Dutch group Leitmotiv filed a complaint with the UN Human Rights Council's Special Procedures. It is the first public complaint of its kind against a tech company over the climate impact of AI. It argues that "OpenAI is failing to take adequate action to prevent or mitigate the human rights harms to which its activities and services contribute through climate change," and faults the company's lack of public emissions disclosures.

### [Nvidia's head lawyer just made Jensen Huang look even worse](https://www.theverge.com/policy/1049204/tim-teter-jensen-huang-congress-interview) — The Verge

After nine hours with Teter, House leaders said they got more answers than they had from Huang, and that the answers raised new questions. Meeks said Teter told them Nvidia "really had no real person in charge in regards to compliance," although Huang had testified that Teter was. House Intelligence Chair Rick Crawford invited Huang to a closed hearing on Dec. 9. Commerce Secretary Howard Lutnick now says he will testify publicly on Dec. 17: "I have nothing to hide." In written testimony filed ahead of today's hearing, Huang says he "did not believe Megaspeed was diverting chips to China." ([CNBC](https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html), [CNBC](https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html), [CNBC](https://www.cnbc.com/2026/12/03/jensen-huang-nvidia-congress-testimony.html))

### [Nvidia's chips helped train a Chinese satellite's AI. Then Iran used it to attack the U.S.](https://www.cnbc.com/2026/12/03/nvidia-china-iran-satellite-attack.html) — CNBC

Documents from the private intelligence firm Tesari, reviewed by CNBC, show that Nvidia A800 chips were used to train target-recognition AI on a satellite. China's Chang Guang Satellite Technology built the satellite and sold it to Iran's Revolutionary Guard, and it was later linked to attacks on U.S. bases in Saudi Arabia and Jordan. The A800 could be sold in China for commercial use during parts of 2022 and 2023, but not to military end users. Nvidia says it has not sold the chip since 2023 and that deliveries complied with export controls. Separately, Warren and Wyden asked why Nvidia stopped separately reporting its Singapore-billed sales after federal investigators began probing Megaspeed. "The timing of this change raises questions about whether it may have been motivated by Nvidia's desire to conceal the extent of the company's ties to Megaspeed from investors," they wrote. ([CNBC](https://www.cnbc.com/2026/12/02/warren-wyden-nvidia-accounting-china-chip-smuggling.html))

## New Products & Tools

### [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt) — OpenAI

Dots, OpenAI's always-on personal agents, are now available on ChatGPT Plus worldwide and in the EEA, the UK and Switzerland. OpenAI also expanded its [Salesforce partnership](https://openai.com/index/expanding-our-salesforce-partnership) so that sales teams can hand ongoing CRM work to dots.

### [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) — Google

Google's new real-time voice models cut initial response latency to 0.39 seconds, down from over a second in the previous generation. Developers can adjust thinking levels for each turn, and Live Translate covers more than 70 languages.

### [AWS is making Anthropic Claude available on-premises for the first time](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) — TechCrunch

Enterprises can now run Claude in their own data centers through AWS AI Factories, a fully managed AWS stack installed on-site. Anthropic also put [Claude Managed Agents for Amazon Bedrock](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock) into public preview.

### [OpenAI reverses Cursor cutoff after new deal with SpaceX](https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/) — TechCrunch

OpenAI's models will stay available in Grok Build (formerly Cursor), and OpenAI will widen access to its Astra models. The new agreement puts stronger protections around how the models and their outputs can be used.

### [Microsoft will now sell you Copilot without the 365 baggage](https://www.theregister.com/ai-and-ml/2026/12/02/microsoft-will-now-sell-you-copilot-without-the-365-baggage/5313973) — The Register

Microsoft 365 Copilot Business no longer requires a Microsoft 365 subscription. It costs $21 per user per month, or $18 under a promotion that runs through December 31, and it includes Google Workspace plugins.

### [Instagram cracks down on undisclosed realistic AI-generated content](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/) — TechCrunch

AI content that could be mistaken for a real photo must now carry a disclosure, and undisclosed content will have its reach limited. Clearly stylized work such as cartoons is exempt.

### [Canva shrinks some AI costs by 85 percent by renting GPUs by the hour instead of paying for tokens](https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144) — The Register

Canva reviews hundreds of thousands of library images a day against more than 30 criteria. It moved that work from a frontier API to a custom model based on Qwen3.5-4B running on hourly-rented GPUs.

### [Our Seed Round](https://www.discoveryloop.com/blog/our-seed-round) — Discovery Loop

Jeff Dean's new public-benefit company, co-founded in August with Sanjay, Oriol and Quoc, closed a $1.2 billion seed round. The round was led by Radical Ventures and Khosla Ventures, with Alphabet participating. The company is building AI to solve problems in machine learning, science and engineering.

### [Character.AI reaches a deal to sell what's left of its brand and business](https://www.engadget.com/2334587/characterai-reaches-a-deal-to-sell-whats-left-of-its-brand-and-business/) — Engadget

The bankrupt chatbot company is selling itself to Smirks and Pangs Acquisition LLC for just over $32 million in cash and other consideration. It pledges not to sell children's data to a third-party data broker.

### [Anthropic plans setting up an applied frontier AI lab in India by early 2027](https://www.fortuneindia.com/technology/anthropic-plans-setting-up-an-applied-frontier-ai-lab-in-india-by-early-2027-2/173728) — Fortune India (PTI)

A small team of local engineers will work directly with Indian government agencies, national institutions and non-profits. The lab builds on Anthropic's existing work with India's National e-Governance Division and CERT-In.

## Research

### [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs) — Anthropic

Anthropic built a benchmark of 21 historical logic bugs and compared ways of using LLMs to find them. Plain agentic code review in Claude Code beat setups built around fuzzing or symbolic execution. Even the fuzzer's rediscoveries came from the model spotting the bug and steering the fuzzer to it. The approach found previously unknown bugs in macOS, eBPF and the Rust compiler. It also found a time-of-check-to-time-of-use flaw in the firmware-update flow of Caliptra, an open-source silicon root of trust that had been audited before and is written entirely in Rust. The authors checked for memorization and found that Claude Opus 5 and later models recall most of the 10 bugs disclosed between 2016 and 2024, but at most one of the 11 later ones.

### [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence) — OpenAI

Between April 20 and November 22, weekly frontier-model requests per active business user rose 3.5x, while overall requests per user rose only 1.4x. Departments with larger GDPval gains adopted the frontier models faster.

### [Introducing MolmoWeb 2](https://huggingface.co/blog/allenai/molmoweb2) — Ai2

MolmoWeb 2 is a family of open visual web agents, trained with reinforcement learning, for long-horizon browsing tasks. Ai2 released the weights and training data for three sizes, from 4B to 27B.

### [Keyrings and TextOrca](https://mistral.ai/news/keyrings-textorca-watermark/) — Mistral

Keyrings is a distortion-free LLM watermark, and TextOrca is its detector. Mistral reports 91–95% detection at a 0.1% false-positive rate with near-native output diversity, backed by machine-checked proofs.

### [Boost Protein Expression and Predict Variant Effects with CodonFM 5B](https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/) — NVIDIA

NVIDIA released two 5-billion-parameter codon-level models for variant-effect prediction and codon optimization in therapeutic RNA design. They tokenize individual codons rather than amino acids.

### [Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf) — UT InfraAI

The authors present ext, an agent harness modeled on eBPF. Agents write policies for their own execution, and a verifier proves that each policy satisfies the specified rules before it loads.

## Interviews & Conversations

### [Mr. Amodei, tear down this wall](https://www.youtube.com/watch?v=f-D4266zN_U) — Dwarkesh Patel (24:41)

*Transcript-based summary.* In the video version of his essay, Patel argues that "Recursive self-improvement is by far the most dangerous thing that our species will ever do". The data center where a lab builds its successor model is, in his view, "by far the most dangerous place in the world to deploy these potentially untrustworthy and uncontrolled agent swarms." He predicts that labs will stop releasing their best models as recursive self-improvement speeds up: release costs rise, benefits fall, and each release that threatens another group of workers invites a government reaction. He cites the new situational-awareness letter's estimate that about a third of the world's cloud usage is now Anthropic's own internal use. His concrete ask is that Anthropic start its 14-day waiting period only after outside customers have access, and that OpenAI do the same. He closes: "The public deserves to see your internal models."

### [I Missed Nvidia! SORRY... Jensen Huang Makes Surprise Appearance at Nvidia's Biggest Event](https://www.youtube.com/watch?v=5UMPZSU5bZo) — CNBC-TV18 (6:27)

*Transcript-based summary.* Between his House testimony sessions, Huang walked onto a GTC DC security panel. His remarks were conciliatory toward Washington: Nvidia "built a company almost fully isolated in Silicon Valley," and "We need to spend more time here in DC." He spoke about national security, re-industrializing parts of the U.S. "left behind", and industrializing space, and he repeated "always safety and security first." Before he arrived, panelists argued that real-time AI safety monitoring needs small, fast models, because "you can't use a a frontier model to do safety with a frontier model." [NVIDIA's own write-up](https://blogs.nvidia.com/blog/jensen-huang-agent-safety-panel-gtc-dc/) has the earlier part of his remarks, which the clip misses. He said agents need a "force field" of minimum permissions and continuous monitoring, and should be red-teamed in digital twins before deployment. "A lot of safety comes from capability, and a lot of capability comes from safety," he said. CNBC has [more on the appearance](https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-gtc.html).

---

## References

1. [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) — Anthropic, 2026-12-02 [blog]
2. [What to Make of the NSA Advisory](https://words.filippo.io/nsa-advisory) — Filippo Valsorda, 2026-12-02 [blog]
3. [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap) — Cloudflare, 2026-12-03 [blog]
4. [Bitcoin plunges 13% as quantum security worries grow](https://www.cnbc.com/2026/12/03/bitcoin-btc-crypto-quantum-security-risks.html) — CNBC (Arjun Kharpal), 2026-12-03 [blog]
5. [Why the NSA wants you to hurry](https://unmitigatedrisk.com/2026/12/why-the-nsa-wants-you-to-hurry) — Ryan Hurst, 2026-12-02 [blog]
6. [NSA Urging Transition to Post-Quantum Cryptography](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html) — Bruce Schneier, 2026-12-03 [blog]
7. [Tech companies issue urgent call for advanced security over AI threat](https://www.bbc.co.uk/news/articles/cm9w9xrkqk5no) — BBC News (Gabriela Pomeroy, Laura Cress), 2026-12-03 [blog]
8. ['Do Not Ignore This': Tech Giants Sound Urgent Alarm on New Threats to Encryption](https://www.wired.com/story/openai-and-anthropic-among-those-to-sound-big-alarm-over-global-cyber-security/) — Wired (Isabella Ward), 2026-12-03 [blog]
9. [Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) — Jason A. Donenfeld, WireGuard mailing list, 2026-12-02 [blog]
10. [OpenSSH Post-Quantum Cryptography](https://www.openssh.org/pq.html) — OpenSSH, 2026-12-02 [blog]
11. [Nvidia lawyer Teter testified suspected Chinese spy asked CEO Jensen Huang for job: Meeks](https://www.cnbc.com/2026/12/02/nvidia-tim-teter-jensen-huang-china-congress.html) — CNBC (Kevin Breuninger), 2026-12-02 [blog]
12. [Nvidia's head lawyer just made Jensen Huang look even worse](https://www.theverge.com/policy/1049204/tim-teter-jensen-huang-congress-interview) — The Verge (Lauren Feiner), 2026-12-02 [blog]
13. [Nvidia's chips helped train a Chinese satellite's AI. Then Iran used it to attack the U.S.](https://www.cnbc.com/2026/12/03/nvidia-china-iran-satellite-attack.html) — CNBC (Eamon Javers, Paige Tortorelli), 2026-12-03 [blog]
14. [Warren, Wyden question whether Nvidia changed accounting practices to hide suspect chip sales](https://www.cnbc.com/2026/12/02/warren-wyden-nvidia-accounting-china-chip-smuggling.html) — CNBC (Luke Fountain), 2026-12-02 [blog]
15. [Lutnick says he's OK with public Senate hearing on Dec. 17: 'I have nothing to hide'](https://www.cnbc.com/2026/12/02/howard-lutnick-nvidia-china-senate-banking.html) — CNBC (Luke Fountain), 2026-12-02 [blog]
16. ['I did not believe Megaspeed was diverting chips to China,' Jensen Huang says ahead of public hearing](https://www.cnbc.com/2026/12/03/jensen-huang-nvidia-congress-testimony.html) — CNBC (Shikhar Gupta), 2026-12-03 [blog]
17. [Huang jokes about his ouster on stage from GTC DC: 'I missed Nvidia for like two weeks'](https://www.cnbc.com/2026/12/02/jensen-huang-nvidia-gtc.html) — CNBC (Kif Leswing), 2026-12-02 [blog]
18. [Anthropic and OpenAI should release their secret internal models](https://www.dwarkesh.com/p/no-internal-external-gap) — Dwarkesh Patel, 2026-12-02 [blog]
19. [On Dario's Second Pacing the Frontier Essay](https://thezvi.substack.com/p/on-darios-second-pacing-the-frontier) — Zvi Mowshowitz, 2026-12-02 [blog]
20. [A 60-day waiting period would delay ASI by only 126 days](https://www.lesswrong.com/posts/r5o4GpEXfdahWuTFm/a-60-day-waiting-period-would-delay-asi-by-only-126-days) — Dewi Gould, J Bostock (LessWrong), 2026-12-02 [blog]
21. [Don't Panic: AI Is Still Too Lazy to Improve Itself (For Now)](https://www.wired.com/story/dont-panic-ai-is-still-too-lazy-to-improve-itself-for-now/) — Wired (Will Knight), 2026-12-02 [blog]
22. [Autonomous AI attack targeted Perplexity to steal cloud credentials](https://www.bleepingcomputer.com/news/security/autonomous-ai-attack-targeted-perplexity-to-steal-cloud-credentials/) — BleepingComputer (Lawrence Abrams), 2026-12-02 [blog]
23. [Thieves steal thousands of payment cards and their CVVs in agentic attack on payment platforms](https://www.theregister.com/security/2026/12/02/thieves-steal-thousands-of-payment-cards-and-their-cvvs-in-agentic-attack-on-payment-platforms/5314012) — The Register (Connor Jones), 2026-12-02 [blog]
24. [Bernie Sanders declares AI a 'national emergency' and calls upon Congress to 'prevent a catastrophe for humanity'](https://techcrunch.com/2026/12/02/bernie-sanders-declares-ai-a-national-emergency-and-calls-upon-congress-to-prevent-a-catastrophe-for-humanity/) — TechCrunch (Amanda Silberling), 2026-12-02 [blog]
25. [Bernie Sanders declares AI a 'national emergency'](https://therundownai.beehiiv.com/p/bernie-sanders-declares-ai-a-national-emergency) — The Rundown AI, 2026-12-03 [blog]
26. [Zoho stops training developers because it doesn't think they'll get jobs](https://www.theregister.com/software/2026/12/03/zoho-stops-training-developers-because-it-doesnt-think-theyll-get-jobs/5314169) — The Register (Simon Sharwood), 2026-12-03 [blog]
27. [Global economy to add 89 million net new jobs by 2032 — but worker skills gap looms](https://www.cnbc.com/2026/12/03/global-economy-jobs-skills-gap.html) — CNBC (Jenny Lee), 2026-12-03 [blog]
28. [New Human Rights Complaint Targets OpenAI's Emissions](https://www.wired.com/story/new-human-rights-complaint-targets-openais-emissions/) — Wired (Molly Taft), 2026-12-02 [blog]
29. [Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt) — OpenAI, 2026-12-02 [blog]
30. [OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots](https://openai.com/index/expanding-our-salesforce-partnership) — OpenAI, 2026-12-02 [blog]
31. [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) — Google, 2026-12-02 [blog]
32. [AWS is making Anthropic Claude available on-premises for the first time](https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/) — TechCrunch (Julie Bort), 2026-12-02 [blog]
33. [Claude Managed Agents for Amazon Bedrock is now available in public preview](https://claude.com/resources/articles/claude-managed-agents-for-amazon-bedrock) — Anthropic (claude.com), 2026-12-02 [blog]
34. [OpenAI reverses Cursor cutoff after new deal with SpaceX](https://techcrunch.com/2026/12/02/openai-reverses-cursor-cutoff-after-new-deal-with-spacex/) — TechCrunch, 2026-12-02 [blog]
35. [Microsoft will now sell you Copilot without the 365 baggage](https://www.theregister.com/ai-and-ml/2026/12/02/microsoft-will-now-sell-you-copilot-without-the-365-baggage/5313973) — The Register (Richard Speed), 2026-12-02 [blog]
36. [Instagram cracks down on undisclosed realistic AI-generated content](https://techcrunch.com/2026/12/02/instagram-cracks-down-on-undisclosed-realistic-ai-generated-content/) — TechCrunch (Aisha Malik), 2026-12-02 [blog]
37. [Canva shrinks some AI costs by 85 percent by renting GPUs by the hour instead of paying for tokens](https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144) — The Register (Simon Sharwood), 2026-12-03 [blog]
38. [Our Seed Round](https://www.discoveryloop.com/blog/our-seed-round) — Discovery Loop (Jeff Dean), 2026-12-02 [blog]
39. [Character.AI reaches a deal to sell what's left of its brand and business](https://www.engadget.com/2334587/characterai-reaches-a-deal-to-sell-whats-left-of-its-brand-and-business/) — Engadget (Steve Dent), 2026-12-03 [blog]
40. [Anthropic plans setting up an applied frontier AI lab in India by early 2027](https://www.fortuneindia.com/technology/anthropic-plans-setting-up-an-applied-frontier-ai-lab-in-india-by-early-2027-2/173728) — Fortune India (PTI), 2026-12-03 [blog]
41. [Finding logic bugs without general-purpose bug oracles](https://www.anthropic.com/research/finding-logic-bugs) — Anthropic (Marius Fleischer, Alex Matrosov, Nicholas Carlini, Milad Nasr), 2026-12-02 [blog]
42. [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence) — OpenAI, 2026-12-02 [blog]
43. [Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning](https://huggingface.co/blog/allenai/molmoweb2) — Ai2 (Hugging Face blog), 2026-12-02 [blog]
44. [Keyrings and TextOrca: a diversity-preserving, distortion-free watermark and a stronger detector](https://mistral.ai/news/keyrings-textorca-watermark/) — Mistral, 2026-12-02 [blog]
45. [Boost Protein Expression and Predict Variant Effects with CodonFM 5B](https://developer.nvidia.com/blog/boost-protein-expression-and-predict-variant-effects-with-codonfm-5b/) — NVIDIA Developer, 2026-12-02 [blog]
46. [Agent Harnesses Need Their eBPF](https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf) — UT InfraAI, 2026-12-01 [blog]
47. [Jensen Huang Joins Agent Safety Panel at GTC Washington, D.C.](https://blogs.nvidia.com/blog/jensen-huang-agent-safety-panel-gtc-dc/) — NVIDIA (Brian Caulfield), 2026-12-02 [blog]
48. [Mr. Amodei, tear down this wall](https://www.youtube.com/watch?v=f-D4266zN_U) — Dwarkesh Patel, 2026-12-02 [video]
49. [I Missed Nvidia! SORRY... Jensen Huang Makes Surprise Appearance at Nvidia's Biggest Event](https://www.youtube.com/watch?v=5UMPZSU5bZo) — CNBC-TV18, 2026-12-02 [video]
