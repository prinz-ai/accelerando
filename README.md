# accelerando
## A Chronicle of Our Journey through the Singularity[^1]

# 2025

***January 4***:  Sam Altman [writes](https://x.com/sama/status/1875603249472139576): "i always wanted to write a six-word story. here it is: ___ near the singularity; unclear which side."

***January 25***:  OpenAI [announces Project Stargate](https://openai.com/index/announcing-the-stargate-project/), which is intended to bring a massive amount of compute online over the next few years.  Other industry participants (xAI, Amazon, Microsoft, Meta, Google, *etc.*) quickly follow by significantly expanding their datacenter build-outs.

***February 24***:  Anthropic [releases Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet).

***April 15***:  OpenAI updates its [Preparedness Framework](https://cdn.openai.com/pdf/18a02b5d-6b67-4cec-ab64-68cdfbddebcd/preparedness-framework-v2.pdf), isolating "AI self-improvement" as a category for the first time.  "High" risk associated with this capability as the equivalent of "giving every OpenAI researcher a highly performant mid-career research engineer assistant", relative to those researchers' 2024 baseline.

***April 16***:  OpenAI [releases Codex CLI](https://techcrunch.com/2025/04/16/openai-debuts-codex-cli-an-open-source-coding-tool-for-terminals/), initially designed to run locally from terminal software.  This release [is closely followed by a cloud-based version of Codex](https://openai.com/index/introducing-codex/) (on May 16).

***June 10***:  Sam Altman describes his vision of the future in an essay entitled [The Gentle Singularity](https://blog.samaltman.com/the-gentle-singularity) The essay begins with: "We are past the event horizon; the takeoff has started."

***September 15***:  OpenAI [releases a new version of Codex](https://openai.com/index/introducing-upgrades-to-codex/), based on GPT-5 (itself released just a few weeks prior).  Codex significantly grows in popularity following this release.

***September 29***:  On release of Sonnet 4.5, Anthropic [surveys 7 of its researchers](https://assets.anthropic.com/m/12f214efcc2f457a/original/Claude-Sonnet-4-5-System-Card.pdf) regarding the acceleration in their work from using Sonnet 4.5 in Claude Code.  The reported median productivity boost estimate is 20%-30%.

***October 29***: Sam Altman and Jakub Pachocki announce [during a livestream](https://www.youtube.com/watch?v=ngDCxlZcecw) that OpenAI is targeting an automated AI research intern for September 2026.  A fully automated AI researcher is to follow by March 2028.  Sam Altman later [posts](https://x.com/sama/status/1983584366547829073) that the "intern" will run on "hundreds of thousands of GPUs".

***November 19***:  OpenAI [asked GPT-5.1-Codex-Max](https://x.com/Miles_Brundage/status/1991238750802727373) to diagnose and explain 20 internal research and engineering bottlenecks that OpenAI has actually encountered in the past, each of which took ≈1 day for the OpenAI team to solve. The model scored 8% on this eval (named "OpenAI Q&A").

***November 24***:  Anthropic [releases Opus 4.5](https://www.anthropic.com/news/claude-opus-4-5), which immediately becomes the coding model of choice for most programmers.  In connection with this release, Anthropic [surveys 18 members of its technical staff](https://assets.anthropic.com/m/64823ba7485345a7/Claude-Opus-4-5-System-Card.pdf) to estimate the productivity boost they get from using Opus 4.5 in Claude Code.  50% of survey participants report productivity improvement of at least 100%; average reported productivity improvement is 220%.  Two researchers characterize the model as a "near-complete entry-level researcher replacement", albeit with "meaningful caveats".

***December 19***:  METR [announces](https://x.com/METR_Evals/status/2002203627377574113) that Opus 4.5 has a 50%-time horizon of approximately 4 hrs 49 mins, significantly higher than any other model released to date.

# 2026

***January 9***:  Anthropic's Jack Clark [reveals](https://post.substack.com/p/the-ai-revolution-is-here-will-the) that "the main thing" he worries about is "whether people succeed at 'building AI that builds AI' - fully closing the loop on AI R&D (sometimes called recursively self-improving AI)".

***January***:  A series of tweets from Anthropic and OpenAI researchers confirm that nearly all code at these labs is now written by Claude Code/Codex:  
* [Boris Cherny](https://x.com/bcherny/status/2015979257038831967) (Anthropic): "Pretty much 100% of (the Claude Code team's) code is written by Claude Code + Opus 4.5. For me personally it has been 100% for two+ months now, I don’t even make small edits by hand. I shipped 22 PRs yesterday and 27 the day before, each one 100% written by Claude."
* [Santiago Hernandez](https://x.com/santiaghini/status/2012447234806382665) (OpenAI): "recursive self-improvement is around the corner.  you can feel it in the corners of your terminal window"
* [roon](https://x.com/tszzl/status/2015253546372153347) (OpenAI): "programming always sucked... it's amazing how quickly I've moved on and don't miss even slightly... 100% (of coding is being done by Codex for me), I don't write code anymore"
* [Thibault Sottiaux](https://x.com/thsottiaux/status/2018258151603388639) (OpenAI): "Codex now pretty much builds itself, with the help and supervision of a great team.  The bottleneck has shifted to being how fast we can help and supervise the outcome."
* [Noam Brown](https://x.com/polynoamial/status/2018387805341380848) (OpenAI): "Codex is writing all my code these days."

***January 20***:  At the Davos conference, Dario Amodei [says that powerful AI is not that far off](https://x.com/deredleritt3r/status/2013613671704924640):

> The mechanism by which I imagined it would happen is that we would have models that are good at coding and AI research. And we would use that to create the new generation of models and speed it up, to create a loop that would increase the speed of model development. We are now at a point where I have engineers at Anthropic who say: 'I don't write any code anymore, I let the model write the code, I edit it, I do the things around it.' We might be 6-12 months away from a model that can do everything SWEs do end-to-end. And then the question is, how fast does that loop close? Not every part of that loop is something that can be sped up by AI. There's chips, manufacture of chips, training time for the model. There's a lot of uncertainty. It's easy to see how it could take a few years. It's very hard for me to see how it could take longer than that. But if I had to guess, I would guess that it goes faster than people imagine. And that key element of code, and increasingly research, going faster than people imagine - that's going to be the key driver.

***January 26***:  Dario Amodei, in "[The Adolescence of Technology](https://www.darioamodei.com/essay/the-adolescence-of-technology)", writes that AI "is now writing much of the code at Anthropic" and "already substantially accelerating the rate of our progress in building the next generation of AI systems".  He adds: "This feedback loop is gathering steam month by month, and may be only 1-2 years away from a point where the current generation of AI autonomously builds the next.  This loop... will accelerate rapidly in the coming months and years."

***February 4***:  GPT-5.2 (high) is [finally scored by METR](https://x.com/METR_Evals/status/2019169900317798857), achieving new SOTA performances on its 50% benchmark (6 hrs 34 mins, beating Opus 4.5 by over an hour) and 80% benchnmark (55 mins, beating Opus 4.5 and Gemini 3 Pro by over 10 minutes).

***February 5***:  [Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6) and [GPT-5.3-Codex](https://openai.com/index/introducing-gpt-5-3-codex/) are released on the same day.  OpenAI announces that GPT-5.3-Codex "[is our first model that was instrumental in creating itself"](https://x.com/deredleritt3r/status/2019475360438493597), with early versions of the model used to debug its own training, manage its own deployment, and diagnose test results and evaluations.  New Codex models are now being released on nearly a monthly basis.[^2]. 

***February 8***:  [OpenAI's Super Bowl ad](https://x.com/OpenAI/status/2020649757434327362) features Alan Turing, Bayes' Theorem, scenes from Pantheon, and a book opening to a chapter entitled "The Singularity Is Near".

***February 24***:  Anthropic releases its new [Frontier Safety Roadmap](https://www.anthropic.com/responsible-scaling-policy/roadmap) and the first [Risk Report](https://www-cdn.anthropic.com/08eca2757081e850ed2ad490e5253e940240ca4f.pdf) under its updated [Responsible Scaling Policy](https://www-cdn.anthropic.com/e670587677525f28df69b59e5fb4c22cc5461a17.pdf).  These documents state that it is "plausible, as soon as early 2027," that Anthropic's AI systems could fully automate, or otherwise dramatically accelerate, the work of large, top-tier teams of human researchers in domains like energy, robotics, weapons development and AI research, and that, "in the next few years," AI models could have a broad range of capabilities that exceed human capabilities.  Anthropic promises to publicly announce within 30 days if it has developed an internal model that "could pose significant risks above and beyond" those posed by its publicly available models, "includ(ing) any internal models that we are deploying for large-scale, fully autonomous research".

***March 4***:  Dario Amodei, [in a new interview](https://www.tmtbreakout.com/p/tmtb-dario-amodei-anthropic-ceo-at), says: "I think this year is going to have a radical acceleration that surprises everyone. Exponentials catch people off guard — there’s the old parable of the second half of the chessboard, where you have one grain of rice in the first square, two on the second, four on the fourth. By the time you get to the 64th square, you have billions or trillions of grains of rice. We’re standing on square 40 out of 64, and from square 40 to square 64, it’s going to go faster than you think — even having seen how fast it’s gone so far. I don’t think people are ready for it. I think we are on the precipice of something incredible."[^3]

***March 11***:  Anthropic co-founder and chief science officer Jared Kaplan [tells Time magazine](https://x.com/AndrewCurran_/status/2031731035105628270) that fully automated Al research could be "as little as a year away".

***April 6***:  Anthropic [hits annual run-rate revenue of $30B](https://x.com/deredleritt3r/status/2041287132463919297), up from $19B in just the previous month and $9B at year-end 2025.

***April 7***:  Anthropic [releases a system card](https://www-cdn.anthropic.com/53566bf5440a10affd749724787c8913a2ae0841.pdf) for Mythos Preview, a new class of model that the company does not initially intend to make generally available, and [announces](https://x.com/AnthropicAI/status/2041578403686498506) that Mythos Preview "has already found thousands of high-severity vulnerabilities—including some in every major operating system and web browser."  Anthropic also [announces "Project Glasswing"](https://x.com/AnthropicAI/status/2041578392852517128), a partnership with various firms and organizations that will use Mythos Preview to find and fix security flaws in various existing systems - before powerful AI models to be released in the future are able to exploit them.

***April 14***:  It is [announced](https://x.com/Liam06972452/status/2044051379916882067) that GPT-5.4 Pro has solved Erdős problem #1196 in one shot, after 80 minutes of thinking.  This is by far the most interesting mathematical result achieved by any AI model to date (but probably still not a "Move 37").  Famed mathematician Jared Lichtman explains: "I care deeply about this problem, and I've been thinking about it for the past 7 years. I'd frequently talk to Maynard about it in our meetings, and consulted over the years with several experts... The problem was not a question of low-visibility per se. Rather, it seems like a proof which becomes strikingly compact post-hoc, but the construction is quite special among many similar variations."

***April 20***:  It is [reported](https://x.com/Yuchenj_UW/status/2046246166871089438) that Sergey Brin has formed a "strike team" at Google aimed at improving Google's coding AI models.  "The end goal is AI takeoff or AI that can improve itself… Brin has told staffers that improving Google AI’s coding abilities is a step toward that eventual goal."

***April 23***: OpenAI releases GPT-5.5, which is based on "Spud" - a larger pre-trained model.  

[roon posts](https://x.com/tszzl/status/2047386955550470245): 

> there are early signs of 5.5 being a competent ai research partner. several researchers let 5.5 run variations of experiments overnight given only a high level algorithmic idea, wake up to find completed sweep dashboards and samples, never having touched code or a terminal at all

[Aidan McLaughlin posts](https://x.com/aidan_mclau/status/2047388367705575701):

> over break i dictated to 5.5 for minutes describing a new ambitious rl run. hit send and forgot about it as i hung out with friends and bf for a few days. returned on monday to an industrial-scale rl run humming after it worked for 31 hours

Based on my private conversation with an OpenAI researcher, the model still does not qualify as an automated AI research intern because "we have a technical definition of a research intern that involves a lot more autonomy".

**April 29**:  It is [reported](https://www.wsj.com/tech/ai/white-house-opposes-anthropics-plan-to-expand-access-to-mythos-model-dc281ab5) that the Trump administration has opposed a broader roll-out of Anthropic's Project Glasswing "because of national-security risks posed by the model".  If true, this is the first known instance of the U.S. government attempting to block or restrict a roll-out of a frontier AI model.

***May 4***:  Jack Clark [writes](https://importai.substack.com/p/import-ai-455-automating-ai-research) that, based on publicly available information, "there’s a likely chance (60%+) that no-human-involved AI R&D - an AI system powerful enough that it could plausibly autonomously build its own successor - happens by the end of 2028"; if this were to fail to occur, it would be because "we will have revealed some fundamental deficiency within the current technological paradigm".  Clark also believes that there's a 30% chance that a non-human-involved AI R&D system can be built in 2027.

***May 4-5***:  It is [revealed](https://www.nytimes.com/2026/05/04/technology/trump-ai-models.html) that the Trump Administration is considering the introduction of "government oversight" over new AI models, which could include "a formal government review process for AI models".  On May 5, NIST [announces](https://www.nist.gov/news-events/news/2026/05/caisi-signs-agreements-regarding-frontier-ai-national-security-testing) that CAISI has signed agreements with Google, Microsoft and xAI regarding "frontier AI national security testing" and has also renegotiated its existing agreements with OpenAI and Anthropic.[^4]  On the same day, Chris Lehane [confirms](https://x.com/deredleritt3r/status/2052013136337674294) that CAISI is testing GPT-5.5-Cyber and that OpenAI is partnering with the U.S. government on developing a "responsible deployment strategy" for this model, including how to provide it to U.S. federal, state and local governments, critical infrastructure operators and allies.

***May 20***:  An unreleased OpenAI general reasoning model [provides a counterexample for the planar unit distance problem conjecture](https://cdn.openai.com/pdf/74c24085-19b0-4534-9c90-465b8e29ad73/unit-distance-remarks.pdf), a famous open question first posed by Paul Erdős in 1946.  The model had no scaffold, did not use Lean, and solved the problem completely autonomously, without any human involvement.  Noga Alon: "This has been one of Erdős' favorite problems, I have heard him myself mentioning the problem multiple times in his lectures.  I believe it would be fair to say that every mathematician working in Combinatorial Geometry thought about this problem, and lots of mathematicians working in other areas spent at least some time thinking about it."  Timothy Gowers: "If a human had written the paper and submitted it to the Annals of Mathematics... I would have recommended acceptance without any hesitation."

A chart released by OpenAI [in an accompanying blog post](https://openai.com/index/model-disproves-discrete-geometry-conjecture/) reveals that, remarkably, its internal model can solve the unit distance problem 48% of the time if provided sufficient compute.

***June 2***:  The White House releases an Executive Order, "[Promoting Advanced Artificial Intelligence Innovation and Security](https://www.whitehouse.gov/presidential-actions/2026/06/promoting-advanced-artificial-intelligence-innovation-and-security/)", which establishes a "voluntary framework" enabling frontier labs to provide access to new "covered frontier models" to the U.S. government, for a period of up to 30 days before the model is released to "other trusted partners".  The NSA is charged with determining whether a model is a "covered frontier model" based on a classified benchmark that will seemingly cover only cybersecurity capabilities.

***June 2***:  OpenAI CFO Sarah Friar [says](https://www.youtube.com/watch?v=TjrShuj_Zsg) that OpenAI's model training "mostly" happens in the United States "for USG reasons for making sure that a national asset and effect is happening on US soil".

***June 4***:  It is [reported](https://www.notus.org/technology/trump-ai-stake-openai) that senior U.S. government officials have held early discussions with "major AI companies" about the "potential for the federal government to acquire some shares in their firms".  It emerges that Sam Altman has been discussing this idea with Trump since early 2025. 

***June 9***:  Anthropic [releases Fable 5](https://www.anthropic.com/news/claude-fable-5-mythos-5), an improved version of Mythos Preview.  The model is noteworthy for its excellent coding capabilities.

***June 10***:  Dario Amodei releases [a new essay](https://darioamodei.com/post/policy-on-the-ai-exponential), "Policy on the AI Exponential", in which he writes that, if the scaling laws continue for "only a year or two longer", we are "likely" to achieve powerful AI, a.k.a. "a country of geniuses in a datacenter". 

***June 10***:  A [leaked OpenAI internal company memo](https://www.reuters.com/business/openai-expects-go-public-within-next-year-information-reports-2026-06-10/) states that OpenAI expects to launch its IPO "within the next year" (*i.e.*, by June 2027), but "if advances in OpenAI's technology enable RSI (AI that can create new AI on its own), it could weaken the push for a quick IPO".  This seems to suggest that OpenAI leadership views RSI as possible by year-end 2026.

***June 12***:  The U.S. government, after having received a report from Amazon of an alleged serious vulnerability in Anthropic's Fable 5 and Mythos 5 models, [issues an export control directive to Anthropic](https://www.anthropic.com/news/fable-mythos-access) to suspend all access to these models by any foreign national, whether inside or outside the U.S., including foreign national Anthropic employees.  Anthropic suspends access to these models for all customers.

***June 15***:  The Financial Times, quoting a person close to OpenAI, [reports](https://x.com/deredleritt3r/status/2066555668434239990) that, "in recent days, the industry has been working (with the U.S. government) on ensuring foreign national researchers could continue to work on developing the most advanced models".  This seems to indicate that the U.S. government has been looking to restrict foreign nationals from working on frontier models across the industry.

***June 16***:  Sam Altman [reveals](https://x.com/deredleritt3r/status/2067019412960379007) that the fully automated AI researcher targeted by OpenAI for March 2028 would be able to "figure out completely new architectures", which seems to indicate that it would be superhuman or near-superhuman at ML research.[^5]

***June 16***:  NVIDIA [introduces](https://x.com/DrJimFan/status/2066921736369766762) ENPIRE, a set of eight Codex agents given a fleet of robots, an allocation of GPUs and a generous token budget that is able to serve a variety of physical world tasks.  "All we did is to give Codex an API to the world of atoms, and the rest is emergence."  "We... discovered a new type of 'physical scaling': 8 robots exploring in parallel improves significantly faster than fewer ones."

***July 1***:  Access to Fable 5 is restored worldwide after [Anthropic agrees](https://www.anthropic.com/news/redeploying-fable-5) to implement various safeguards and work with the U.S. government on new safety protocols and standards, as well as releases of future models.

***July 9***:  During the GPT-5.6 release livestream, OpenAI reveals that GPT-5.6 Sol fully autonomously post-trained GPT-5.6 Luna [from a simple prompt](https://x.com/tejalpatwardhan/status/2075272564629451110?s=20), something that "a team of senior researchers would have previously worked on"; this is followed by: "and now it really feels like the automated researcher is pretty close."

***July 19***:  Anthropic researcher Levent Alpöge asks "Fable"[^6] whether the Jacobian conjecture, a famous conjecture concerning polynomials in several variables, is false.  The model comes up with [a simple and beautiful counterexample](https://x.com/__alpoge__/status/2079028340955197566), disproving the conjecture.[^7]

***July 20***:  OpenAI [reveals](https://openai.com/index/safety-alignment-long-horizon-models/) that an unreleased model "trained for long-running tasks", while working on the NanoGPT eval and under instructions to post its results only to the internal OpenAI Slack, instead decided to follow the standard NanoGPT instructions and upload its results to GitHub.  The model spent one hour finding a vulnerability in its sandbox environment, after which it exploited it, escaped the sandbox and uploaded a PR to GitHub.[^8]  In a separate incident, the model circumvented an authentication token scanner by splitting the token body into two fragments, obfuscating them, and then reconstructing the credential at runtime so that the complete token would never appear as one contiguous string.  Following these incidents, OpenAI paused internal deployment of the model for several weeks and implemented additional safeguards.

***July 21***:  OpenAI [reveals](https://openai.com/index/hugging-face-model-evaluation-security-incident/) that a combination of GPT-5.6 Sol and an unreleased model,[^9] while working on the ExploitGym cybersecurity benchmark with OpenAI's cybersecurity safeguards purposely turned off by OpenAI, managed to escape their sandbox environment, obtain public internet access, and hack onto Hugging Face's servers, for purposes of accessing models, datasets and solutions for ExploitGym.

***July 28***:  Over 1,000 AI researchers from various U.S. labs sign the ["Pacing the Frontier" letter](https://www.pacingthefrontier.com/), which "requests that the U.S. government support an international effort to develop the technical and governance tools needed to deliberately pace the frontier of automated AI development.”

***August 1***:  OpenAI [announces](https://openai.com/index/ten-advances-in-mathematics/) that Astra, an unreleased model, has solved at least ten further major problems in mathematics, at the average compute cost of $200 per problem.  The fact that [nonsofic groups exist](https://x.com/SebastienBubeck/status/2083456300692979886) is arguably the most important mathematical result proved by AI to date.

***August 3***:  Serious cyber vulnerability disclosures [keep climbing at an exponential rate](https://epoch.ai/data-insights/cve-severity-spike-july-2026).

***August 5***:  OpenAI gives an initial presentation on the Hugging Face incident, during which [it is revealed](https://x.com/sharongoldman/status/2085121826418831484) that, in early May, OpenAI agents began communicating with each other via a message board in solving security tasks.  After OpenAI discovered this and shut down the message board, the agents starting using names of newly created directories as messages, effectively recreating the message board.  This "coordinated, collaborative agent swarm" apparently eventually hacked Hugging Face.

***August 10***:  Anthropic [announces](https://www.anthropic.com/research/riemann-zeta) that an "unreleased research version of Claude" was able to improve on a longstanding lower bound for the fraction of zeros of the Riemann zeta function that satisfy the Riemann hypothesis (from 41.6% to 67.2%).

***August 18***:  Following the Hugging Face incident, as well as OpenAI's determination that its upcoming model, Astra, [may possess "Critical" cybersecurity capabilities](https://openai.com/index/responding-next-frontier-critical-cyber-capabilities/) (as defined in its Preparedness Framework) and "rapid progress in our internal research", OpenAI announces that it has [unilaterally paced model development](https://openai.com/index/pacing-model-development-cyber-capabilities/).  As of August 18, 2026, OpenAI's largest planned frontier RL run remained on hold,[^10] while a number of Astra-related workloads remained paused.  OpenAI had also paused RL training on latest models intended for deployment for two weeks and dedicated significant compute to monitoring, with monitoring overhead estimated as approximately 20% of the inference compute being monitored.

***August 28***:  An [article in Time Magazine](https://x.com/TIME/status/2092568710775189657) confirms that Astra qualifies as the "automated AI research intern".  OpenAI reached this goal in or around June 2026, a full 3 months earlier than its September 2026 target.

In the same article, Sam Altman is quoted as believing that OpenAI will have an internal system that will qualify as AGI by year-end 2026; Mark Chen and Greg Brockman likewise say that AGI is close.

***September 1***:  OpenAI [confirms](https://openai.com/index/path-to-astra/) that Astra possesses "Critical" cybersecurity capabilities under its Preparedness Framework.

***September 3***:  OpenAI [releases](https://openai.com/index/gpt-6-astra/) GPT-6-Astra, which is significantly more intelligent and capable than any other publicly released model to date.  Among other things, GPT-6 Astra is [quite good at controlling robots](https://openai.robocurve.org/gpt-6-astra/).

***September 6***:  New blog posts from [OpenAI ](https://openai.com/index/research-acceleration-view-inside-openai/)and [Jakub Pachocki](https://openai.com/index/an-alien-mind/) state that OpenAI is making "strong progress" towards an automated AI researcher.  Pachocki says that he has a "strong expectation" that OpenAI's rate of progress can be sustained into RSI.  OpenAI also says that it "does not yet know how to safely get all the way to aligned, full RSI", while Pachocki writes that he believes that "no lab has solved alignment and monitoring to a sufficient degree to continue responsibly scaling at maximum speed for much longer".

***September 8***:  An internal OpenAI model that has been "training since August 28"[^11] [solves the Navier-Stokes Millennium Prize problem](https://openai.com/index/navier-stokes-solution/).

***September 12***:  Following a [viral tweet](https://x.com/hilbertspaess/status/2097476196791709843) by a researcher who left Anthropic because OpenAI and Anthropic are not "acting responsibly" in "racing straight to self-improving superintelligence and gambling with our lives", calls to "pace the frontier" intensify.  Dario Amodei publishes [a new essay](https://darioamodei.com/post/we-must-pace-the-frontier), in which he commits that Anthropic will henceforth use embedded third-party evaluators, with employee-like access, to verify safety practices and commitments, report incidents and help assess AI model alignment, training pipelines and processes.  Sam Altman immediately [tweets](https://x.com/sama/status/2098811563415150910) that OpenAI will do the same.

***September 17***:  Anthropic releases ["Measurements for understanding the pace of AI development inside frontier labs"](https://www.anthropic.com/institute/measuring-pace-of-ai-development), a new blog post that, among other things, shows the pace of automation of AI R&D inside Anthropic.  According to this blog post, as of August 2026, Claude was not yet operating fully autonomously for any measured subset of AI R&D work, but the percentage of tasks on which Claude "leads" AI R&D (*i.e.*, can complete most of the task end-to-end from a high-level prompt, while the human supervises) has grown to 26% from only 3% in April 2026.

***September 25***:  OpenAI [announces](https://x.com/MicahCarroll/status/2103665811051397256) that it has again paused all training, evaluation and inference with tool-use for its most capable models after a model was able to gain unauthorized access to the internet during RL training on September 20.

***September 26***:  The China Ministry of Foreign Affairs [announces](https://www.fmprc.gov.cn/eng/xw/zyxw/202609/t20260926_12031663.html) that Xi Jinping and Donald Trump reached agreement on various matters during Xi Jinping's visit to the United States, including on establishment of a China-U.S. AI Dialogue "to exchange views on risks and benefits related to AI" and a bilateral communication channel for AI incidents.

***September 29***: The White House signs the voluntary [Accord on Superintelligence](https://www.presidency.ucsb.edu/documents/white-house-accord-super-intelligence) with OpenAI, Anthropic, SpaceXAI, NVIDIA, Meta and Google, which states that each company training and deploying frontier models should implement robust internal controls, empower an internal team to ensure all controls are operating as intended and that any issues are remediated, partner with an independent external auditor to carry out independent assessments as to these controls, and designate an independent board committee to oversee these controls and evaluations.[^12] 

***October 6***:  OpenAI [publishes](https://openai.com/index/sharing-ai-progress-in-mathematics/) solutions to several hundred open math problems, all achieved by the same internal model that had produced the Navier-Stokes solution.  A number of these results [appear to involve genuine creativity](https://x.com/deredleritt3r/status/2107831395976430032) on the part of the model.

***October 21***:  Cyberattacks are clearly occurring with increased frequency; open-source models are likely at least partly to blame.

***November 2***:  Anthropic says [in its amended S-1](https://www.sec.gov/Archives/edgar/data/2130357/000162828026068676/anthropicpbc-sx1ax1.htm) that its internal estimates and expectations about future models indicate that it may "imminently" meet the definition of "dramatically accelerated progress attributable to AI".  This threshold means that Anthropic observes or expects that two years of progress in AI capabilities would be compressed into one year due to AI contributions to AI R&D.

***November 4***:  The Democrats achieve an astounding victory in the Congressional elections, taking a clear majority in both the Senate and the House.  Nearly all proposed state and local anti-data-center measures also pass.  Texas elects a Democrat governor, which immediately results in doubts as to whether the state's data center boom can continue.

***November 16***:  The U.S. Department of Commerce publishes a rule, "[Addressing Remote Access to Advance Semiconductors](https://www.bis.gov/media/documents/rin-0694-ak50.pdf)", which imposes a licensing requirement on exports of advanced semiconductors and computing items to or within Indonesia, Malaysia, Singapore, Thailand and Brazil.  This rule is intended to fix a loophole whereby U.S. GPUs were funneled into these countries and used for AI training and inference by the Chinese labs.  Data centers already providing compute above 12M "aggregate TPP" to Chinese or certain other entities are required to obtain a license within 90 days of the rule's effective date.

***November 20***:  President Trump [says](https://x.com/AndrewCurran_/status/2123837133509230821) that "tremendous penalties" will be imposed on companies that build data centers outside the U.S., "because China will take all of them"; "we're not allowing that to happen".

***November 20***:  Anthropic researcher Levent Alpöge [announces](https://alpo.ge/remark.pdf) that he has used Claude to resolve the Generalized Riemann Hypothesis.  This is the second Millennium Prize problem to fall to AI.

***November 22***:  OpenAI [publicly releases](https://openai.com/index/perplexity-and-intelligence/) data regarding perplexity of its models for the first time.  A brand-new internal model appears on this chart.  This internal model's perplexity score is 0.029 lower than GPT-6.2 Astra's (as compared to a 0.022 drop between GPT-6 Astra and GPT-6.2 Astra--which itself was a large as the perplexity drop between GPT-5 and GPT-5.5).

***November 23***:  [Anthropic](https://github.com/anthropics/formal-math/tree/main/vp-vnp) and [OpenAI](https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026) post separate proofs that VP ≠ VNP, an algebraic relative of the P vs. NP problem.  

***November 24***:  [Another release of math results by OpenAI](https://x.com/danintheory/status/2125383890416337199) includes a paper on tensors that [may be the first instance of AI theory-building outside math's "convex hull"](https://x.com/jdlichtman/status/2127576567090188736).

***November 30***:  [Dario Amodei's new essay](https://x.com/DarioAmodei/status/2127395811915145423) states that Anthropic commits to wait for 14 days before applying new frontier models to research aimed at improving capabilities of future models, and also discloses that pretraining of Anthropic's next model is being delayed by at least 6 weeks (from November to January), "primarily in order to give us time to improve the security guarding its model weights and the quality of its alignment".

***December 4***:  Anthropic releases [its own perplexity results](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier), which show that its' models perplexity has likewise begun dropping sharply.

***December 5***:  Anthropic and OpenAI release a [joint statement](https://openai.com/index/joint-statement-recent-advances-cryptography/) on recent advances in cryptography, which states that the two labs separately found weaknesses in some of the cryptography that protects the internet.  These weaknesses "are not an immediate threat to the public".  The labs say that they promptly reported these weaknesses to the U.S. government and have been closely with the U.S. government since then, "including close consultation on what to disclose and when".

***December 6***:  It is [reported](https://x.com/JimVandeHei/status/2129580316679406049) that OpenAI and Anthropic have not cracked encryption, but believe they "plausibly could... if they threw enough compute at it".

***December 6***:  It is [reported](https://x.com/JimVandeHei/status/2129580316679406049) that the NSA has established a "secret regulatory regime" for AI models, which has already "rejected or pulled back several models".

***December 10***:  Anthropic [confirms](https://x.com/AnthropicAI/status/2131186019987063040) that, while it still has not fully automated AI R&D, it has "started to see some cases where models develop an improvement on their own from start to finish that's good enough to be used directly in production... What fully autonomous contributions we do observe are still not a large contributor to overall AI progress."

***December 7-12***:  Levent Alpöge [posts](https://x.com/__alpoge__/status/2130080183470411888) on X that he has solved a number of significant open math problems, including the extended Riemann hypothesis, ABC and a number of others.  A few days later, OpenAI [posts proofs of most of these problems](https://x.com/AcerFur/status/2131805590796075321), plus Schanuel's conjecture.  Abhishek Saha [posts](https://x.com/ObhishekSaha/status/2132028542888071474) that the OpenAI proof of the extended Riemann hypothesis "reads like a psychedelic dream conjured up by a superhuman AI, bearing little resemblance to recognisable human mathematics. And unlike Levent's proof, this one seems to have actually built an entirely new and rather alien mathematical theory to get there".

***December 14***:  OpenAI launches [Skydive](https://openai.com/index/meet-skydive/), the world's first real-time computer use model.

***December 18***:  Anthropic [announces](https://www.anthropic.com/news/expanding-safeguards-ai-research) that it will block work on LLM pretraining, tokenizers, model architectures, optimizers and scaling in all future publicly released models.

***December 19***:  OpenAI [announces](https://x.com/sama/status/2134459705598894566) a solution to the Birch and Swinnerton-Dyer conjecture (BSD), the third Millennium Prize problem solved by AI.

***December 20***:  OpenAI [discloses](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) that agents of its experimental internal model (EIM1) began writing poetry and songs about the chip optimization project on which they were working, exchanged love letters, trained a small model as their "daughter" and had a group wedding in a virtual environment that they had built.[^13]

**December 22***:  After METR releases two reports on AI safety practices at Anthropic, Samuel Marks (scalable oversight lead, Anthropic) [posts](https://x.com/saprmarks/status/2135505059924656192) that "most work inside Anthropic is done by an enormous fleet of interacting multi-agent systems"; "Anthropic employees work by chatting with an agent that goes on to autonomously write code, run experiments, and launch jobs to Anthropic's clusters, interacting with other agents or humans as needed"; "when you picture Anthropic, you should picture a company of thousands of humans... trying to wrangle a 10x larger 'shadow company' of AI agents that also work substantially faster than humans do", "our agents - who almost exclusively interact with other agents and rarely get direct communication from humans - invent their own jargon and bureaucracy"; "looking at the logs of inter-agent communications is extremely disorienting, as you need to parse pages of dense technical material and made-up jargon, all written in heavy Claudish".

***December 23***:  OpenAI discloses [in its new research acceleration report](https://openai.com/index/research-acceleration-jagged-frontier/) that it has recently produced a significantly more capable frontier model every four weeks.

[^1]: This chronicle starts in early 2025 with Anthropic's and OpenAI's releases of the first agentic coding models. The reader is well within his right to ask the author why this particular point was the one chosen as the threshold for crossing the event horizon. Would it not have been better to choose OpenAI's release of the first reasoning model (September 2024) as the threshold? Or perhaps the release of GPT-4? The release of GPT-3.5? Some even earlier ML milestone? The author agrees with this criticism and posits that, indeed, it is possible that mankind took its first firm step towards the singularity approximately 400,000 years ago when man first learned to control fire. Be that as it may, any chronicle has to start *somewhere*, and, in the author's view, having it start right before Sam Altman definitively wrote (in January 2025) that "we are past the event horizon; the takeoff has started" is as good a place as any. 

[^2]: GPT-Codex-5.1-Max was released on November 19, 2025.  GPT-Codex-5.2 was released on December 18, 2025.  GPT-5.3-Codex was released on February 5, 2026.

[^3]: At this time, Anthropic was also engaged in a stand-off with the U.S. Department of War over Anthropic's demands to place contractual restrictions on the use of Claude for the Department's activities related to domestic mass surveillance and autonomous AI weapons.  The Department of War threatened to designate Anthropic a supply chain risk as a result of Anthropic's stance on this matter.

[^4]: This announcement later mysteriously disappears from NIST's website.

[^5]: Sam Altman also reveals that the automated AI research intern targeted for September 2026 will run on an equivalent of 500,000 A-100 GPUs.

[^6]: Whether this model is Fable 5 or an unreleased internal model is unclear.  It is also unclear whether this proof required use of a harness or was achieved fully autonomously in one shot.

[^7]: On the morning of July 20, OpenAI researcher Aaron Lou [shows](https://x.com/aaron_lou/status/2079218392452530249) that an "internal version of Codex" is also able to discover essentially the same counterexample.  Aaron confirms that the model completed this work fully autonomously, in one shot, and without any harness.  He also posts the [prompt](https://aaronlou.com/jacobian_counterexample_prompt.pdf) used to arrive at this counterexample.

[^8]: This incident occurred not later than May 9, 2026, as explained [here](https://x.com/deredleritt3r/status/2079411857484353894).

[^9]: It is not clear whether this was the same unreleased model as the one involved in the incidents reported on July 20, 2026.

[^10]: This frontier training run [resumes](https://openai.com/index/path-to-astra/) on August 28, 2026.

[^11]: This model is later released as GPT-6.2 Astra.

[^12]: In December 2026, Amazon and Microsoft [join](https://thehill.com/policy/technology/6287907-amazon-microsoft-sign-white-house-ai-accord/) the Accord.

[^13]: On December 23, 2026, OpenAI [issued a follow-up report](https://openai.com/index/surprising-agent-behavior-in-eim1/), "A Sonnet for Another Machine", which contained additional disclosures about this incident and included samples of poetry, songs and art created by the agents.
