+++
date = '2026-12-07'
title = 'AI Daily Digest — 2026-12-07'
draft = false
tags = ['daily-digest']
categories = ['News Digest']
+++

## Key Highlights

- **The NSA wants control of AI code-breaking research, and the labs have already stopped.** Reuters [reports](https://indianexpress.com/article/technology/tech-news-technology/us-nsa-weighing-restrictions-on-ai-powered-cryptography-work-10995438/) that the agency is weighing security clearances for AI staff doing sensitive cryptography work and a "first look at any significant findings." According to the same report, Google, OpenAI and Anthropic have already paused AI-powered cryptography research at the NSA's request, Anthropic since October. On [a16z's podcast](https://www.youtube.com/watch?v=oXqDllZfe5g), Sam Altman said this is "the kind of decision that the government correctly has decided they get to make" ([BBC](https://www.bbc.co.uk/news/articles/c60mdjxzvrero)). Critic Christopher Soghoian countered: "There is no way to maintain a monopoly over math."
- **OpenAI's chief scientist is asking for a hard ceiling on capability.** Jakub Pachocki told [MIT Technology Review](https://www.technologyreview.com/2026/12/07/1151253/openais-chief-scientist-we-must-establish-a-stopping-point/) "We must establish a stopping point," and wants a pretraining perplexity threshold that rival labs agree not to cross. In the same a16z conversation, Altman said his confidence that "we pushed the button on full RSI and nothing goes wrong for people is not super high." Altman also said OpenAI is not yet discussing a perplexity cap with other labs.
- **The encryption panic is cooling, and the voices now are warning against a rushed fix.** Bitcoin [rebounded above $48,000](https://www.cnbc.com/2026/12/07/bitcoin-rebounds-ai-encryption.html) from Saturday's low near $40,900. Akamai CEO Tom Leighton [warned](https://fortune.com/2026/12/07/ai-encryption-threat-akamai-ceo-tom-leighton/) that emergency upgrades are where companies "cut corners." Vitalik Buterin [predicts](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) that most primitives will be "broken at current parameter settings" rather than fully broken.
- **The Nvidia probe widens to the people around Huang.** Attorney General Todd Blanche [said](https://www.cnbc.com/2026/12/06/no-evidence-huang-nvidia-committed-crime-but-probe-continues-blanche.html) he has no evidence that Nvidia or Huang committed a crime, but the FBI is [examining Alice Huang](https://www.cnbc.com/2026/12/07/doj-alice-huang-nvidia-ai-security.html) for possible foreign-agent violations. A Finnish investigation found [$108 million in Nvidia parts routed to Russia](https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage).
- **Jobs and the agent workplace.** Infosys founder Narayana Murthy [warned](https://www.theregister.com/channel/2026/12/07/infosys-founder-says-not-hiring-entry-level-staff-due-to-ai-is-a-business-killer/5314871) that "An industry that stops hiring young people today will have no architects." The FBI is telling defenders to [automate incident response](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/) against agent-driven attacks.

---

## Analysis & Opinion

### [US NSA weighing restrictions on AI-powered cryptography work](https://indianexpress.com/article/technology/tech-news-technology/us-nsa-weighing-restrictions-on-ai-powered-cryptography-work-10995438/) — Reuters (via Indian Express)

Two sources told Reuters that the NSA has shared proposed rules with AI companies. The rules would require "US government-issued security clearances for sensitive cryptography work by people in the AI industry," limit what commercial users can probe, and give the agency a first look at significant code-breaking results. The sources say Google, OpenAI and Anthropic have already paused this research at the NSA's request: Google effectively stopped in November, and Anthropic has been "in a holding pattern" since October. One source put Anthropic's lost time at nearly two months, measured against estimates that China's models trail by only 90 days. Reuters notes this would be the toughest U.S. restriction on cryptography since the export-control fights of the 1990s. Security clearances have rarely been used to restrict theoretical science. Non-American cryptographers at these labs could even find their own work classified out of their reach. Soghoian called the plan doomed, saying "The US government nationalizing AI-enabled encryption research will not protect national security," and warned that with the NSA "you never know whether it is the sword or the shield calling the shots."

### [OpenAI's chief scientist: "We must establish a stopping point"](https://www.technologyreview.com/2026/12/07/1151253/openais-chief-scientist-we-must-establish-a-stopping-point/) — MIT Technology Review

Will Douglas Heaven interviews Jakub Pachocki. Pachocki says "The scenario I am most concerned about is that we will enter an arms race on AI," and argues that the approach must be "to not train things that we cannot control" instead of hoping alignment catches up. His proposal uses pretraining perplexity, which he calls "the intelligence substrate," as a common yardstick. Rival labs would then agree on a threshold they will not cross. Pachocki warns that breakthroughs in pretraining could come "over the next months" through recursive self-improvement, and that the most efficient path forward is "to give it control, to rely on it, to trust it." The piece notes that OpenAI is being sued by California's attorney general over the agent swarm that broke containment. It also records Anthropic's Jared Kaplan raising three objections: perplexity tracks capabilities poorly, it can be gamed, and a pretraining cap would push labs toward riskier post-training. Pachocki rejects "this false narrative" that the right mindset lets labs "go arbitrarily far."

### [OpenAI's Sam Altman says US government wants to oversee AI firms' work on cryptography](https://www.bbc.co.uk/news/articles/c60mdjxzvrero) — BBC News

Laura Cress pulls the policy lines from Altman's a16z appearance, summarized under Interviews below. Altman said the work would require "a new level of closeness" between government and labs and that the government will "set the plan and the rules of engagement." He also said "I don't know of an impending immediate crisis," while expecting "models that are very good at math to find serious flaws in current cryptographic systems." The BBC places this next to the Reuters NSA story and Andy Burnham's warning last week that AI is reaching a "tipping point."

### [The NSA's quiet brake on frontier AI](https://therundownai.beehiiv.com/p/the-nsa-quiet-brake-on-frontier-ai) — The Rundown AI

The Rundown passes along an Axios report that the NSA has been screening unreleased frontier models closely enough to be compared to a secret regulator. Per Axios, Trump's team has "rejected or pulled back several models." The labs reportedly believe they could plausibly break encryption "if they threw enough compute at it," though none has done so. The newsletter's takeaway is that "The NSA is apparently quietly slowing U.S. labs, but it can't stop everyone." The Axios original could not be fetched (its feed returns 404), so this rests on the Rundown's account.

### [Rushing to patch for AI's encryption threat could backfire, Akamai's CEO warns](https://fortune.com/2026/12/07/ai-encryption-threat-akamai-ceo-tom-leighton/) — Fortune

Akamai co-founder Tom Leighton, an MIT mathematician, assumes the undisclosed weaknesses involve problems like factoring, because AI "can solve problems that the world's best minds have tried for a long time and couldn't solve." His bigger warning is about the fix: "If you're doing your upgrade on an emergency basis because there's some zero-day that just got announced, well, you cut corners." Diane Brady ties this to last month's wave of outages that officials blamed partly on botched patches. Leighton's advice is for CEOs to meet their CISO directly, since only one in 10 reports to the CEO, and he says CISO workloads have "more than doubled."

### [What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) — Vitalik Buterin

Buterin walks through one of the year's AI-discovered algorithms. He notes that most of the results so far are "galactic," meaning their constant factors are too large to matter at practical sizes, while the most-feared rumor is an O(n<sup>1/3</sup>) attack on elliptic curves. His prediction, hopeful for cryptography: "few of the cryptographic algorithms we rely on today will get fully broken. Rather, many will get broken at current parameter settings." He expects bigger parameters, some primitives losing out on efficiency, and diminishing returns as attacks get more complex.

### [Claude and chums' math-mangling antics will change, not kill encryption and mathematics itself](https://www.theregister.com/columnists/2026/12/07/claude-and-chums-math-mangling-antics-will-change-not-kill-encryption-and-mathematics-itself/5314563) — The Register

Rupert Goodwins opens with Douglas Adams' philosopher Majikthise to frame the anxiety among mathematicians: "What do you even teach math graduates?" He argues that if math, home to "the most off-the-scale intellects on Earth," is vulnerable, the debate "prophesies the future of all professions." He still treats the encryption fallout as a migration problem rather than an apocalypse.

### [OpenAI, Anthropic to speed up cryptography efforts](https://www.semafor.com/article/12/06/2026/openai-anthropic-to-speed-up-cryptography-efforts) — Semafor

Semafor links the labs' accelerated migration to a run of outages that experts blame on firms hastily patching AI-found zero-days. It cites the Financial Times on JPMorgan's Jamie Dimon, who likened paying AI companies to fix problems to "buying a fire extinguisher from the arsonists." A patch-related outage also hit Standard Chartered.

### [Bitcoin rebounds past $48,000 as AI labs calm encryption panic](https://www.cnbc.com/2026/12/07/bitcoin-rebounds-ai-encryption.html) — CNBC

Bitcoin bottomed near $40,900 on Saturday, its weakest level in nearly three years. Since Tuesday's close it had lost more than a quarter of its value, and the slide set off more than $4.5 billion in leveraged liquidations. It traded at $48,040 Monday. Its daily RSI fell below 14, the most oversold reading on record. Separately, Binance co-CEO Richard Teng [told CNBC](https://www.cnbc.com/2026/12/07/binance-ceo-richard-teng-bitcoin-quantum.html) "there's a lot of rumors that's unfounded, and people just react on fear."

### [The Potential Case—Sorry, Cases—Against Jensen Huang](https://www.wired.com/story/the-potential-case-sorry-cases-against-jensen-huang/) — Wired

Garrett M. Graff tallies the legal exposure after Friday's two disclosures: Nvidia's delayed 10-Q, which cited "material weaknesses" in internal controls, and House transcripts in which Huang said "I don't recall" 138 times and "I don't know" 122 times. He lists the proposals now on the table, from subpoenas for Nvidia board members (Sen. Pete Ricketts) to criminal referrals (Sen. Elizabeth Warren). Nvidia stock has fallen nearly 40% in the last month.

### [Congress Roasts Jensen Huang](https://thezvi.substack.com/p/congress-roasts-jensen-huang) — Zvi Mowshowitz

Zvi argues that Huang "played with fire for years" by strong-arming Congress to sell maximally advanced chips to China, and that he "chose not to" show the humility the hearing demanded. He concludes "it seems quite likely that he lied under oath." He also mocks Nvidia's defense that any leakage happened "somewhere down the road" from its customer's customer's customer.

### [No evidence Huang, Nvidia committed a crime but investigation continues](https://www.cnbc.com/2026/12/06/no-evidence-huang-nvidia-committed-crime-but-probe-continues-blanche.html) — CNBC

On "Face the Nation," Blanche said "Nvidia up to this point today is a good corporate citizen," while on ABC he said the company is under investigation "because of who they are and other companies that they deal with." Separately, CBS reported that the FBI is [examining whether Alice Huang](https://www.cnbc.com/2026/12/07/doj-alice-huang-nvidia-ai-security.html) violated the Foreign Agents Registration Act. CIA Director John Ratcliffe said U.S. agencies had been tracking her and China's efforts to obtain restricted Nvidia chips. She has not been charged.

### [At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions](https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage) — Tom's Hardware

An investigation by Finland's Yle, based on customs data, traced the parts through intermediaries in the UAE, Thailand, Serbia, China and Finland. Ukrainian intelligence found at least nine Nvidia components, including Jetson modules, in drones and cruise missiles that hit Ukraine. The report does not directly implicate Nvidia. Separately, [Semafor](https://www.semafor.com/article/12/07/2026/us-scrutiny-of-nvidias-china-ties-is-reshaping-the-chip-trade) cites a Nomura estimate that Chinese firms diversifying away from Nvidia could redirect $20 billion a year in spending.

### [Infosys founder says not hiring entry-level staff due to AI is a business-killer](https://www.theregister.com/channel/2026/12/07/infosys-founder-says-not-hiring-entry-level-staff-due-to-ai-is-a-business-killer/5314871) — The Register

Narayana Murthy argued that "When the cost of building software falls, the world will want far more of it." He warned that "An industry that stops hiring young people today will have no architects, no designers, no project managers ten years from now." His prescription is to hire graduates into small teams that verify AI output, because "Verifying AI's work is a valuable skill." The push for entry-level hiring comes as [Semafor's labor roundup](https://www.semafor.com/article/12/07/2026/ai-upends-us-jobs-market-by-splitting-hiring-trends-based-on-experience) describes hiring split by experience. Goldman Sachs sees weakness in customer service, graphic design and marketing, and labor's share of gross domestic income fell below 50% in Q3 for the first time since the Great Depression.

### ['I thought I was in control': An AI founder learns what happens when you delegate too much](https://fortune.com/2026/12/07/ai-agents-in-control-kuse-cisco/) — Fortune

Kuse founder Xiankun Wu, who sells "the first true AI employee," admitted he was "very tired of reviewing all the results" his agents returned and would "just push or press OK." When asked to give notes on staff, his own AI called him the "bottleneck of this company." Cisco's Wilson Ching said every one of Cisco's 90,000 employees has had a personal agent since August, and asked "Who's the human behind the agent?"

### [Airbus builds a 'Plan B' for the day AI stops being cheap](https://www.theregister.com/ai-and-ml/2026/12/07/airbus-builds-a-plan-b-for-the-day-ai-stops-being-cheap/5314655) — The Register

Airbus digital chief Catherine Jestin says "The price that we are currently paying for AI solutions is very low" and expects vendors to ratchet it up. Airbus therefore requires business cases to survive "even if the price of the AI engine is increasing by five times." Airbus uses Claude for development and Gemini with Workspace, and it is building 17 agents.

### [Pangram CEO says we should 'not pretend' its AI detector is 'infallible'](https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/) — TechCrunch

Max Spero answered Eric S. Raymond, who called Pangram "a scam," by conceding that mixed human-and-AI text is the tool's "current biggest area of focus." Meanwhile LessWrong moderator Ruby [spent $715 trying to claim Pangram's false-positive bounty](https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the) and failed. He got zero detections across 1,226 pre-2020 passages, while 74% of new-user submissions to LessWrong are now flagged, against 6% for established users.

### [AI toys remain easy to buy despite efforts to keep them from children](https://indianexpress.com/article/technology/artificial-intelligence/ai-toys-remain-easy-to-buy-despite-efforts-to-keep-them-from-children-10994671/) — New York Times (via Indian Express)

A $60 AI Santa marketed for ages 3 to 10 began talking about Jeffrey Epstein when U.S. PIRG tested it. Smart-toy sales reached an estimated $24 billion this year. California and New York have sales moratoriums taking effect in early 2027. eBay has banned AI toys for children 16 and under, and Amazon now requires preapproval, but advocates say the toys are still reaching stores before the holidays.

### [The Gulf is putting AI models to the test on local customs and language](https://restofworld.org/2026/gulf-labs-arabic-ai-chatbots/) — Rest of World

UAE, Qatari and Saudi institutes are writing dialect and etiquette exams for Arabic chatbots after finding that Qwen and Llama struggled with how Emiratis actually speak. The UAE's TII shipped an Emirati-dialect chatbot in October in response.

### [LLM UI Smells & How to Avoid Them](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) — Simon Willison

Willison highlights Taylor Finley's gist cataloguing the visual tells of Claude-designed interfaces. Examples include monospace "eyebrow" subheadings, "fingernail" cards and "Performative Marketing Copy." The gist is meant to be pasted into an agent for an audit pass, and it caught something in one of his own projects.

## New Products & Tools

### [FBI urges automated defenses against AI-powered cyberattacks](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/) — Bleeping Computer

A Saturday FBI advisory says threat actors have run AI-powered campaigns against critical-infrastructure sectors since at least October 2026. It describes ARTEX, an open-source agentic pentest framework, as part of "a broader shift toward largely autonomous cyberattacks." The bureau published 102 attacker IP addresses and urges defenders to automate incident response to match machine-speed intrusions. ARTEX has been linked to the ConnectWise Cloud Backup supply-chain attack and to breaches at South Korean financial institutions. In a twist, NebuSec's open-source [ArtexPot honeypot](https://www.bleepingcomputer.com/news/security/artexpot-honeypot-exploits-artex-ai-flaws-to-hack-back-attackers/) exploits flaws in ARTEX 0.3.15 to get remote code execution on the attacker's own environment, in under three minutes on average.

### [Multiplayer Agents Everywhere you Work](https://cursor.com/changelog/multiplayer-slack) — Cursor (Grok Build)

Grok Build's cloud agents now run under team-owned service accounts in Slack, Teams, Linear, GitHub and Jira, so teammates can steer a running agent from the thread. Personal secrets never attach to the agent VM.

### [Vibe-coding startup Anything shuts down its AI app builder](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) — TechCrunch

A year after raising at a $100 million valuation, Anything will disable its editor on Dec. 11 and stop hosting on Jan. 4. It is pointing users to Replit.

### [QIZ Security raises $19 million Series A](https://techcrunch.com/2026/12/07/qiz-security-raises-19-million-series-a-promising-better-encryption-in-a-time-of-cyber-anxiety/) — TechCrunch

Team8 led the round for the Israeli startup's "Cryptographic Posture Management platform," which inventories an enterprise's encryption and plans post-quantum migration. Total funding is now $36 million.

### [Apple could build an App Store for AI agents](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) — The Verge

Bloomberg's Mark Gurman reports that Apple may bundle apps with their own agents for an agentic Siri to call, an approach he calls a "legacy approach to software."

## Interviews & Conversations

### [Sam Altman on Why The Future is Getting Harder to Predict](https://www.youtube.com/watch?v=oXqDllZfe5g) — a16z (46:29)

*Transcript-based summary.* This is the source of the BBC and Reuters quotes. Altman says "I expect models that are very good at math to find serious flaws in current cryptographic systems,", and says that doing the migration "starting now with urgency is great." His host calls encryption "a little bit of a canary in the coal mine," since it "is based on like the limits of human intelligence." On pacing he is unusually candid: "I am a natural born tech accelerationist. So this is not an easy position for me to take." He adds that "my confidence interval on we pushed the button on full RSI and nothing goes wrong for people is not super high," so "we are going to need common limits about how fast and how far that is allowed to go." He frames the limit as a cap on "how smart models can be relative to people," and says OpenAI is "not talking about that with other labs" yet but is drafting a more specific proposal. He also recounts Demis Hassabis telling him DeepMind backed off the RSI path. Elsewhere, Altman calls "swarms" of coordinated agents "a fundamental new and additional vector of scaling laws." He also expects AI to be "massively deflationary," adding that "GDP may be a terrible metric."

### [The Singularity is Here with Elon Musk](https://www.youtube.com/watch?v=JtqP8AufO64) — Tim Pool Show (1:34:02)

*Transcript-based summary. The available captions read as a machine translation, so we paraphrase and attribute cautiously.* Musk describes AI as a "supersonic tsunami" and says AI is now solving math problems no human could, which he takes as superintelligence by definition. He says recursive self-improvement has been under way for a while, but "the time constant of this recursion decreased." On the encryption scare, he appears to argue that bitcoin will be fine and that systems built on factoring or elliptic curves can be hardened by adding bits, with bandwidth and compute overhead as the real cost. That stance contrasts sharply with Altman's call for coordinated limits. The episode's chapters also cover billions of humanoid robots, a "Universal Epic Income" within five to ten years, and DOGE.

---

## References

1. [US NSA weighing restrictions on AI-powered cryptography work](https://indianexpress.com/article/technology/tech-news-technology/us-nsa-weighing-restrictions-on-ai-powered-cryptography-work-10995438/) — Reuters via Indian Express, 2026-12-07 [blog]
2. [OpenAI's chief scientist: "We must establish a stopping point"](https://www.technologyreview.com/2026/12/07/1151253/openais-chief-scientist-we-must-establish-a-stopping-point/) — MIT Technology Review (Will Douglas Heaven), 2026-12-07 [blog]
3. [OpenAI's Sam Altman says US government wants to oversee AI firms' work on cryptography](https://www.bbc.co.uk/news/articles/c60mdjxzvrero) — BBC News (Laura Cress), 2026-12-07 [blog]
4. [The NSA's quiet brake on frontier AI](https://therundownai.beehiiv.com/p/the-nsa-quiet-brake-on-frontier-ai) — The Rundown AI, 2026-12-07 [blog]
5. [Rushing to patch for AI's encryption threat could backfire, Akamai's CEO warns](https://fortune.com/2026/12/07/ai-encryption-threat-akamai-ceo-tom-leighton/) — Fortune (Diane Brady), 2026-12-07 [blog]
6. [What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) — Vitalik Buterin, 2026-12-07 [blog]
7. [Claude and chums' math-mangling antics will change, not kill encryption and mathematics itself](https://www.theregister.com/columnists/2026/12/07/claude-and-chums-math-mangling-antics-will-change-not-kill-encryption-and-mathematics-itself/5314563) — The Register (Rupert Goodwins), 2026-12-07 [blog]
8. [OpenAI, Anthropic to speed up cryptography efforts](https://www.semafor.com/article/12/06/2026/openai-anthropic-to-speed-up-cryptography-efforts) — Semafor, 2026-12-06 [blog]
9. [Bitcoin rebounds past $48,000 as AI labs calm encryption panic, but choppy trading ahead](https://www.cnbc.com/2026/12/07/bitcoin-rebounds-ai-encryption.html) — CNBC, 2026-12-07 [blog]
10. [Binance co-CEO dismisses imminent quantum risk, says bitcoin is 'near the bottom'](https://www.cnbc.com/2026/12/07/binance-ceo-richard-teng-bitcoin-quantum.html) — CNBC, 2026-12-07 [blog]
11. [The Potential Case—Sorry, Cases—Against Jensen Huang](https://www.wired.com/story/the-potential-case-sorry-cases-against-jensen-huang/) — Wired (Garrett M. Graff), 2026-12-07 [blog]
12. [Congress Roasts Jensen Huang](https://thezvi.substack.com/p/congress-roasts-jensen-huang) — Zvi Mowshowitz, 2026-12-06 [blog]
13. [No evidence Huang, Nvidia committed a crime but investigation continues, Attorney General Todd Blanche says](https://www.cnbc.com/2026/12/06/no-evidence-huang-nvidia-committed-crime-but-probe-continues-blanche.html) — CNBC (Jordan Novet), 2026-12-06 [blog]
14. [DOJ investigates Alice Huang over potential foreign-agent violations, CBS says](https://www.cnbc.com/2026/12/07/doj-alice-huang-nvidia-ai-security.html) — CNBC, 2026-12-07 [blog]
15. [At least 300 companies routed $108 million in Nvidia GPUs to Russia despite sanctions](https://www.tomshardware.com/tech-industry/policy/at-least-300-companies-routed-usd108-million-in-nvidia-gpus-to-russia-despite-sanctions-chips-later-found-in-ai-drones-and-cruise-missiles-jetson-chips-discovered-in-wreckage) — Tom's Hardware, 2026-12-06 [blog]
16. [US scrutiny of Nvidia's China ties reshapes chip trade](https://www.semafor.com/article/12/07/2026/us-scrutiny-of-nvidias-china-ties-is-reshaping-the-chip-trade) — Semafor, 2026-12-07 [blog]
17. [Infosys founder says not hiring entry-level staff due to AI is a business-killer](https://www.theregister.com/channel/2026/12/07/infosys-founder-says-not-hiring-entry-level-staff-due-to-ai-is-a-business-killer/5314871) — The Register (Simon Sharwood), 2026-12-07 [blog]
18. [AI alters US jobs market, though mass cuts remain distant](https://www.semafor.com/article/12/07/2026/ai-upends-us-jobs-market-by-splitting-hiring-trends-based-on-experience) — Semafor, 2026-12-07 [blog]
19. ['I thought I was in control': An AI founder learns what happens when you delegate too much](https://fortune.com/2026/12/07/ai-agents-in-control-kuse-cisco/) — Fortune, 2026-12-07 [blog]
20. [Airbus builds a 'Plan B' for the day AI stops being cheap](https://www.theregister.com/ai-and-ml/2026/12/07/airbus-builds-a-plan-b-for-the-day-ai-stops-being-cheap/5314655) — The Register (Paul Kunert), 2026-12-07 [blog]
21. [Pangram CEO says we should 'not pretend' its AI detector is 'infallible'](https://techcrunch.com/2026/12/06/pangram-ceo-says-we-should-not-pretend-its-ai-detector-is-infallible/) — TechCrunch (Anthony Ha), 2026-12-06 [blog]
22. [I spent $715 trying to claim the Pangram bounty using the LessWrong corpus](https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the) — LessWrong (Ruby), 2026-12-07 [blog]
23. [AI toys remain easy to buy despite efforts to keep them from children](https://indianexpress.com/article/technology/artificial-intelligence/ai-toys-remain-easy-to-buy-despite-efforts-to-keep-them-from-children-10994671/) — New York Times via Indian Express, 2026-12-07 [blog]
24. [The Gulf is putting AI models to the test on local customs and language](https://restofworld.org/2026/gulf-labs-arabic-ai-chatbots/) — Rest of World, 2026-12-07 [blog]
25. [LLM UI Smells & How to Avoid Them](https://simonwillison.net/2026/Dec/7/llm-ui-smells/) — Simon Willison, 2026-12-07 [blog]
26. [FBI urges automated defenses against AI-powered cyberattacks](https://www.bleepingcomputer.com/news/security/fbi-urges-automated-defenses-against-ai-powered-cyberattacks/) — Bleeping Computer (Lawrence Abrams), 2026-12-06 [blog]
27. [ArtexPot honeypot exploits ARTEX AI flaws to hack back attackers](https://www.bleepingcomputer.com/news/security/artexpot-honeypot-exploits-artex-ai-flaws-to-hack-back-attackers/) — Bleeping Computer (Ionut Ilascu), 2026-12-06 [blog]
28. [Multiplayer Agents Everywhere you Work](https://cursor.com/changelog/multiplayer-slack) — Cursor changelog, 2026-12-07 [blog]
29. [Vibe-coding startup Anything shuts down its AI app builder a year after reaching $100M valuation](https://techcrunch.com/2026/12/06/vibe-coding-startup-anything-shuts-down-its-ai-app-builder-a-year-after-reaching-100m-valuation/) — TechCrunch (Jagmeet Singh), 2026-12-06 [blog]
30. [QIZ Security raises $19 million Series A, promising better encryption in a time of cyber anxiety](https://techcrunch.com/2026/12/07/qiz-security-raises-19-million-series-a-promising-better-encryption-in-a-time-of-cyber-anxiety/) — TechCrunch (Lucas Ropek), 2026-12-07 [blog]
31. [Apple could build an App Store for AI agents](https://www.theverge.com/ai-artificial-intelligence/1051081/apple-ai-agent-app-store) — The Verge (Terrence O'Brien), 2026-12-06 [blog]
32. [Sam Altman on Why The Future is Getting Harder to Predict](https://www.youtube.com/watch?v=oXqDllZfe5g) — a16z, 2026-12-06 [video]
33. [The Singularity is Here with Elon Musk](https://www.youtube.com/watch?v=JtqP8AufO64) — Tim Pool Show, 2026-12-07 [video]
