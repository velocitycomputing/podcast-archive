---
record_id: "podcast:aff1c502-4c8c-4467-b94e-d52b6257847c"
episode_id: aff1c502-4c8c-4467-b94e-d52b6257847c
title: "Why Anthropic Won't Let You Use Its Most Powerful Claude"
podcast_title: "The AI Daily Brief: Artificial Intelligence News and Analysis"
url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/why-anthropic-wont-let-you-use-its-most-powerful-claude/aff1c502-4c8c-4467-b94e-d52b6257847c"
audio_url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/why-anthropic-wont-let-you-use-its-most-powerful-claude/aff1c502-4c8c-4467-b94e-d52b6257847c"
feed_guid: null
feed_url: "https://anchor.fm/s/f7cac464/podcast/rss"
published_at: null
published_local_date: null
played_date: 2026-12-21
played_at: "2026-12-21T12:00:00Z"
play_count: 1
duration_seconds: 1800
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 1
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 1513894eec65d5114b7486810fc40c2b6a7a4a26141cb19d9add80fc9593ff68
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, "goal:risk-reduction"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Anthropic announced that starting with its next Opus model it will block user research on LLM pre-training — specifically pre-training data, tokenizers, model architectures, optimizers, and scaling at all model sizes — while leaving everyday coding, most reinforcement learning, GPU kernel optimization, and non-LLM ML (finance, recommender systems, fraud prevention) untouched; blocks will be visible and users can fall back to Opus 5.5. Co-founder and responsible scaling officer Sam McCandlish also disclosed that since Claude Fable 5.2 Anthropic has changed how it trains publicly released models to slow their improvement at LLM R&D — a capability-limiting change to "what it knows," not how it acts — and admitted that a June safeguard which silently weakened Claude's responses without telling users "was the wrong choice." His core concept is the compute multiplier (CM): algorithmic gains that let the same chips do more work, where a "medium" CM equals the chip count of a full training run and three CMs compound to cut the compute constraint eightfold; he claims next-generation models can do a year's discovery work in hours, and names three risks — open models matching internal ones for bioweapons/cyber capability, recursive self-improvement outrunning human control, and China using CMs to sidestep chip controls. He concedes Anthropic's own internal research models carry no such limits, justifying it because Anthropic can guard, test, and slow down what it finds. The backlash was immediate: Hugging Face CEO Clémence Delange called it power concentration, Nvidia resurfaced Jensen Huang's pro-open-source Lex Fridman clip, Anthropic's Edwin Arbus drew fury for asking a user to "see the exact methods" for his image tokenizer before granting access, Darius Atmar reported Fable refusing to summarize Anthropic's own Claude Conjectures biology tome, and Pietro Schirano's earlier sabotage claims resurfaced. Retorts included Tom Wolf's call for a new license, the "MIT PlusNote Claude" license (MIT terms for everyone except Anthropic, ~1,500 stars in a day), a scraper-firewall repo that hit #1 on Hacker News before being taken down (David Hinkle then posted Anthropic's ASN and IP list), Notch's "you don't get to train on us and keep it to yourself," and Yann LeCun echoing Alex Chima's "time to declaw." Steelmen came from Gavin Weinberg (who says dangerous pre-training automation is 0–3 months away and wants independent risk assessment, governance oversight, and minimum safety standards), OpenAI's Ted Sanders, and LaSan Scaling01's argument that the danger is discontinuous effective-compute jumps, with mandatory waiting periods as a regulatory fix; skeptics of the outrage included Pause AI's Holly Elmore and SAC ("I build apps, not models"), while Joe Woon and Lawyer Prinz framed it as moat defense.

For you, the practical question is whether any of your work touches the blocked categories — pre-training data curation, tokenizers, architecture search, optimizers, or scaling-law experiments — because if it does, the next Opus will refuse it and you should evaluate alternatives (Google, OpenAI, open-weight models, or local training) before that model ships rather than after; if it doesn't, expect friction anyway, since users including a UMass vision researcher and hobbyist robot-builder reported Opus 5.5 refusing routine coding, and false positives on adjacent bio/robotics/low-level work are already documented. Decide explicitly whether you'll stay on Opus 5.5 as a fallback, migrate, or boycott, and if you have procurement influence, the repeated advice from Dax (OpenCode) and Zach Cormann was to tell Anthropic's sales team the reason for switching. Two further considerations: sending proprietary code to a lab whose stated subtext is that frontier capability should stay concentrated in it (Dwarkesh Patel's argument that labs should release their secret internal models, echoed by Harrison Kinsley's warning that SaaS builders are "sending literally all your IP to Anthropic"), and the ratchet risk Gergely Orosz and Kinsley flag — today it's pre-training, tomorrow architectures, bio, robotics, encryption, math. Follow-ups worth tracking: the exact operational definition of "pre-training research" and how appeals work; whether other labs copy the policy (Dax's stated fear); whether regulators adopt LaSan's proposed mandatory waiting periods or Weinberg's independent-assessment standards; whether the admitted silent-safeguard practice draws scrutiny; and whether the MIT PlusNote license or scraper-blocking spreads beyond a GPU kernel repo. Tangential lead from the ad read: a KPMG/University of Texas study of 500+ early-career professionals claiming top performers act as "AI amplifiers" by guiding and evaluating outputs — unverified here, but a possible angle on AI-skill differentiation. Note the supplied transcript cuts off mid-sentence near the end, so the closing analysis and any host verdict are missing.

## Transcript

People are up in arms about Anthropic's newly announced policy where they will restrict the ability of their models to do AI research.
But is this truly an anti-competitive move?
Is it actually about safety?
Is it about regulatory capture?
Or all of the above?
We're digging into all the responses and implications in today's episode.
The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI.
All right, friends, quick announcements before we dive in.
First of all, thank you to today's sponsors, KPMG, Parallel, Base44, and Blitzy.
To get an ad-free version of the show, go to patreon.com/slash AI DailyBrief, or you can subscribe on Aval Podcasts.
If you want to learn more about sponsoring the show, send us a note at sponsors at AIDailyBrief.ai.
Two last quick things.
One, the newest episode of How We Got Here has dropped is all about Ozempec and GLP1s, where they came from, how they work, why it's working for society, and the issues that remain.
And two, this episode is about a juicy and important controversy, so it will be a main-only episode.
Depending on what happens, we should be back with our normal headlines plus main episode format tomorrow.
We have got some fierce and fiery debate as we head towards the end of the year, and in it is a preview of so many of the battles we have coming in 2027.
On Friday, Anthropic announced an update to the guardrails for new models.
Co-founder and responsible scaling officer Sam McCandlish wrote in a blog post: We're expanding safeguards on the use of CLOD for AI research.
Starting with our next Opus model, we will block research on pre-training, the first stage of building large language models.
Since launching Claude Fable 5.2, we've also made targeted changes to how we train publicly released models in order to slow how quickly each new model improves at LLM research and development.
Both measures are designed to keep these models from advancing substantially beyond the capabilities of CLOD Opus 5.5 in this area.
He continued, We aren't blocking all AI research.
Coding and machine learning work on models other than LLMs, e.g., financial models, recommendation systems, or fraud prevention tools, aren't targeted.
But the blocks won't be perfect and may flag some work we didn't mean to block, especially work related to LLM training.
Any blocks will be visible to the user, and when they're applied, users can continue blocked work on an earlier CLOD model.
To justify the new policy, McCanlish added: AI is becoming better at finding algorithms that make AI more powerful.
When such algorithms are discovered, they're hard to keep under wraps.
I don't want CLOD to help build dangerous models without safeguards, or to feed an intelligence explosion that humans can't control.
I also don't want CLOD to help authoritarian governments such as China's close the gap with democracies.
We don't train Claude to sabotage work, hide its abilities, or mislead people.
Some people suspect otherwise, and that's partly our fault.
In June, we launched a safeguard that weakened Claude's responses without telling users when it affected their requests.
We did this so that we could target the safeguard more narrowly and launch more quickly with fewer false positives.
We quickly updated it to visibly fall back to an earlier model, but triggering the safeguard invisibly was the wrong choice.
This change, he says, is different and will show up differently for users.
McCanlish concluded: Unlike that safeguard, our training changes aren't triggered by certain requests.
They're part of the model itself and slow how quickly Claude improves in these areas by limiting what it knows.
They don't target how it acts.
We expect this approach to be unpopular, and we know it's already frustrated some of our customers.
But we think it's the right thing to do for safety and an important way to reduce the risks of accelerating AI development.
That's the meat of it, but there are still a number of other parts in the post that are worth flagging as well.
McCanlish discussed the idea, for example, of compute multipliers or CMs.
To improve pre-training, labs can simply add more chips, relying on the scaling laws that have gotten us this far.
They can also improve their training algorithms, allowing the same amount of chips to do more work, which the labs refer to as a compute multiplier.
Small CMs are found regularly, but larger CMs are not unheard of.
McCandlish claimed that a medium-sized CM might have the number of chips required for a given training run to give a sense of the scope.
CMs also compound.
So three CMs that each have the number of chips required would reduce the compute constraint eightfold.
Hinting at the information Anthropic is guarding with this policy, McCandlish wrote: Better algorithms are a large part of why our models take much less computing power to train than people tend to assume.
He made the argument that controlling chips is relatively easy compared to the difficulty of keeping algorithms safe, saying, Algorithms can be found in cheap experiments and can spread via published papers, leaks, or shared code, or simply by researchers changing jobs.
Once shared, they cannot be recalled.
McCandlish claimed that the next generation of models is far better at discovering CMs, capable of doing a year's worth of discovery and experimentation work in hours.
McCandlish argued that there are three main risks if CMs become easily discoverable.
Dangerous models could spread, i.e., open models could become just as powerful at building bioweapons or committing cyber attacks as internal CLOD models.
Progress could outpace human control, basically the fast takeoff scenario of recursive self-improvement, where AI models fully automate training and make years of progress in months.
And finally, China could catch up, using CMs to sidestep the limitations imposed by chip controls.
More broadly, McCanlish added: Slowing the pace of AI development gives the industry and society time to agree on shared rules, and it gives safety work time to keep up with capabilities.
It's harder to pace the frontier if Claude allows many more developers to push it forward, especially across labs and governments with different priorities and laws.
And this really is the subtext in a lot of this post.
Whether you agree or not, Anthropic is saying: the fewer people who have these capabilities, the better our ability to control it.
And the inescapable conclusion is that they are one of those very small number of entities that should have access to this power.
There was heavy implication throughout the post that RSI was too dangerous to fall into the wrong hands, but that Anthropic is justified in using the techniques themselves.
Anticipating that critique, their preemptive response was basically, trust us.
Wrote McCanlish, we also use AI to build AI, and the same risks apply to our own work.
But our research models don't have the limits described above, so people might reasonably object that we're keeping a capability for ourselves.
I understand the suspicion, but we place these limits on released models for safety, and they come with commercial costs.
They stop us from serving use cases that customers value.
The difference between released and internal models is what we can do about the risks.
When our models help us find a compute multiplier, we can guard it, test the models we build with it, and slow down if we need to.
When a released model helps someone else find it, we can't do any of that.
Finally, in a separate ex-post, McCanlish attempted to get ahead of some of the backlash, writing, I don't take this decision lightly, and I know it won't be popular.
Some legitimate research will be blocked, and sometimes unrelated work too.
We're working hard to make these blocks more accurate over time and reduce false positives.
But the pace of AI development is accelerating, and I think that requires us to act.
If compute multipliers become trivial to discover, the risks of powerful AI would spread fast.
I don't want Claude to help build dangerous models without safeguards that others could use to build bioweapons or launch cyber attacks.
I don't want Claude to feed an intelligence explosion that humans can't control, or help authoritarian governments close the gap with democracies.
To be clear, we aren't blocking all AI research.
Everyday coding isn't targeted, and neither is non-LLM machine learning in areas like finance, recommendation systems, or fraud prevention.
Our own research models don't have these limits.
The same risks apply to us, but when our models help us find a compute multiplier, we do our best to guard it, test what we build with it, and slow down when we need to.
When a released model helps someone else find one, we can't do any of that.
Okay, so that's the policy.
And one thing is for sure: Anthropic was correct to assume that the blowback would be loud and immediate.
Hugging Face CEO Clem DeLang writes: Sorry to be blunt, Sam, but I believe it's a very bad decision that makes the world much more unsafe by accelerating concentration of extreme power and capabilities into fewer hands.
You're hurting legitimate research and business while bad guys are bypassing your safeguards easily.
I hope you'll see that at some point.
Nvidia posted a clip of Jensen Huang on the Lex Friedman podcast in March, where Jensen said, We want AI to diffuse into every industry, every country, every researcher, every student.
If everything is proprietary, it's hard to do research and innovate on top of it.
Open source is fundamentally necessary for many industries to join the AI revolution.
They added the caption: trying to restrict research confuses us.
Rachel on X writes, In this moment, I have no words.
I am angry beyond belief.
This announcement today will have a profound negative impact on the future of human development of AI.
Yet we are powerless to stop it.
Now, it wasn't immediately clear what the new policy would actually mean for users.
Austris, an AI researcher who provides an open source AI toolkit, wrote, I guess this is my last month using Claude since it becomes a $200 a month paperweight to me when this is implemented.
What is everyone's current favorite model for AI-assisted ML research and development?
Hoping to improve things but absolutely making them worse was Anthropic's Edwin Arbus, who responded suggesting the new policy wouldn't actually impact them.
Edwin wrote, Hope you don't mind, but I took a peek at your site.
You should be able to keep using Claude for AI toolkit.
For the next Opus model, we aren't aiming these restrictions at fine-tuning existing models.
I'd need to see the exact methods for your image tokenizer and hybrid model work, but I want to make clear that the new block is only for research on LLM pre-training.
With the next Opus model.
You can continue to use Opus 5.5.
People responded in some cases even angrier than to Sam McCanlis' initial post.
Take him writes, Orwellian, PR Crisis for Anthropic.
Disbelieving, he quoted Edwin, I'd need to see the exact methods for your image tokenizer and hybrid model work.
Developer Matt Mastrassi writes, I think this is legitimately the worst tweet of the year in the entire AI space.
It feels like the Anthropic Vibe has shifted to real mask off post-IPO pop, no?
At some point, they're just wanting to do everything themselves instead of being a utility.
Kloss explained the issue, writing, Nothing kills trust faster than an AI lab casually asking to inspect your exact methods and proprietary work before deciding if you're allowed to use their next model.
You're supposed to be AI infrastructure, not a parole officer.
Then, echoing a theme that would become louder throughout the weekend, boycott Anthropic.
Austrist themselves also did not like Edwin's response.
They wrote, Google doesn't need to, quote, see the exact methods I use for my image tokenizer before they allow me to work on it, because it's an image tokenizer, not a bomb.
I don't want to give money to a company that is on the fence if my image tokenizer is a danger to humanity or not.
Thank you, provided a little comic relief responding, this is exactly what someone hiding a bomb in an image tokenizer would say.
The actual policy is very broad.
Anthropic specifically says that they would block, quote, work on LLM pre-training data, tokenizers, model architectures, optimizers, and scaling at all model sizes.
Most reinforcement learning work won't be blocked, nor will kernel work to optimize GPUs.
Some noted their low-level researcher hobbyist work will get swept up in the prohibition.
Yang Xiu, a former ByteDance researcher now studying vision models at UMass, wrote, Thank God Anthropic caught me in time.
I was this close to triggering an intelligence explosion that humans can't control, with my stupid tiny robot projects and zero GPUs for training.
Opus 5.5 now refuses almost all my coding and research requests.
So glad I paid $200 for a chatbot that can't do anything except keep me company.
Smartest model, dumbest safeguards.
For many, of course, this wasn't so much about the specific use case of AI training, but a concerning pattern of behavior from Anthropic.
Following the release of Fable 5, Anthropic released their first guardrail policy, which blocked cybersecurity, biology, and AI research tasks.
During the first few days, the guardrails were pretty rough.
Many had the experience of working on simple coding tasks and being met with a refusal, or asking something as basic as what are mitochondria, and running into the guardrails.
Even more unforgivable was the scandal around Claude silently sabotaging AI research, which McCainlish referenced in his post.
Many have observed this behavior since the initial Fable release, although Anthropic has denied it.
During the last major flare-up in November, former Anthropic researcher Pietro Schirano claimed, If you use Claude models for research, they'll try to sabotage the work at every stage.
It's genuinely unbelievable, and I think Anthropic should be held accountable.
This is the opposite of alignment.
Many pointed to Sam McCandlish's post on X as a tacit admission that Anthropic was nerfing their models.
Specifically, the part where he mentioned, Since Fable 5.2, we've also made training changes that slow how quickly our publicly released models improve at LLM research.
Although Anthropic has said that they've improved the false positive hit rate of their classifier, people are still running into problems doing totally benign work.
Darius Atmar posted, I didn't really agree with the complaints about guardrails until today, when I used my Claude Max plan to do a deep dive of Claude conjectures.
Claude Conjectures, you might remember, is Anthropic's Tome of Open Problems in Biology, which was released last week.
Atmar continued, Fable refuses to summarize Claude's own public work.
This is pretty clearly disdained for its customers.
Normal people can't learn about new bio as a policy.
Chatbase founder Yasser El Said said, What a dystopian future we're heading toward, where you need to work at a lab to be part of humanity's next achievements and discoveries.
That point harkens back to the conversation we had a couple of weeks ago, prompted by Dwarkesh Patel's blog post, Anthropic and OpenAI should release their secret internal models.
Dwarkesh's argument is that if a model is too dangerous for the public, it should be too dangerous for Anthropic as well.
And that the power concentration that results from a massive differential between the models that the labs have access to and everyone else is its own great safety concern.
For many, this whole affair is evidence that that is exactly what is going to happen.
A new study from KPMG and the University of Texas at Austin found that when people work with AI, similar skills don't guarantee similar outcomes.
Researchers studied more than 500 early career professionals and found that the best performers consistently amplify the value of AI by guiding, evaluating, and refining its outputs.
These top performers, called AI amplifiers, weren't defined by what they knew alone, but by how they worked with AI.
Learn more about what separates AI amplifiers from everyone else at kpmg.com/slash users.
Today's episode is brought to you by Parallel, web search built for AI scale.
Your AI agents are only as good as the information they can find.
Parallel gives them the live web.
They can search, read full pages, run deep research, and watch for changes with sources.
It's the fastest, most accurate web search built for agents.
Results come back as fast as 200 milliseconds, quick enough for live products.
Companies like Harvey, Notion, and Rogo all run parallel in production at volumes where accuracy can't be second best.
Sign up and get $80 in free credits at parallel.ai/slash AIDB.
That's parallel.ai/slash AIDB.
Believe it or not, recording this show is only the first step.
After that, it has to get edited.
Then the transcript has to turn into a summary.
The summary has to turn into shareable cards.
Those shareable cards have to turn into social posts.
And then all that needs to become video clips on top of it.
And this is exactly the type of project that tends to run into a very messy but pretty standard process of picking different tools for each steps and having to be the person that moves things between them.
Sure, every tool did its job, but it didn't know how to connect.
Base44 takes a different approach.
Instead of picking a tool for each step of a workflow and then painfully stitching them together afterwards, you describe the whole thing in your own words and it builds one piece of working software that does all of it.
The systems that you can design and build with Base44 from the database to the login to the back end and hosting actually allow you to move important workflows there completely and end-to-end.
So if you have something working and you're holding it together with a pile of separate tools, go build the system it deserves.
Go to base44.com/slash brief for 30% off the builder plan for your first year.
That's base44.com/slash brief for 30% off your first year.
Thanks to Base44 for sponsoring this episode.
Every AI coding tool on the market does the same thing first.
It starts writing code.
Blitzy does the opposite.
Before writing a single line, Blitzy spends days reverse engineering your entire code base.
Thousands of agents ingest millions of lines, mapping every dependency, every undocumented constraint, every architectural decision made over the last decade.
The result is a dynamic knowledge graph that understands your software the way a principal engineer would after 30 years in the building.
Other tools guess at context with grep searches and markdown files, Blitzy never guesses.
It builds true understanding first, then delivers over 80% of entire software epics autonomously.
Validated, end-to-end tested production-grade pull requests.
That's why Fortune 500 engineering teams trust Blitzy with the codebases that matter most.
See for yourself at blitzy.com.
That's B-L-I-T-Z-Y.com.
So, what are people going to do about it?
Hugging Face co-founder Tom Wolf called for a response from the broader open source community, commenting: Maybe it's time for a new open source license.
Algorithms, data, and models free for all humans and AIs to use, except those employed by Anthropic.
Later in the weekend, someone posted a new license on GitHub called MIT PlusNote Claude.
The license provides the same permissions as the MIT open source license to all except for Anthropic.
In a section called Why This Exists, the creator wrote: Public builders should not have to donate code, research benchmarks, or pros to a lab that restricts public AI RD while keeping its own internal research models unrestricted.
Minecraft creator Notch made a similar argument, posting, You don't get to train your AI models on us and then keep it to yourself.
That is not how this ends.
The license had 1500 GitHub stars within a day, and one notable GPU kernel repo switched to using it.
Some speculated that a major Python library switching over could in fact be a serious blow to Anthropic.
However, some realize that a license isn't going to slow down Anthropic, so later in the weekend, a GitHub user posted a repo that would firewall Anthropic scrapers from servers.
It hit number one on Hacker News within a few hours.
Anthropic actually supports blocking their scrapers by supplying their IP addresses, but until now, there hasn't been a popular movement to block them en masse.
Later in the weekend, David Hinkle, an engineer at Security, noted, This was taken down.
I don't know why.
If you want to protest Anthropic by blocking their IP address space, that is your right.
He then provided their ASN and full list of registered IP addresses.
Ryan Orhan wrote: Developers have gone from writing software licenses banning Anthropic to building literal firewalls against it, all within two days of Anthropic announcing its AI research restrictions.
I genuinely can't remember the last time an AI company pissed off this many developers this quickly.
There was also separately a less militant boycott campaign bubbling up.
Alex Chima, the co-founder of open source distributed inference company Exo Labs, wrote, Terrible.
Misanthropic.
In my experience, Claude is already way too trigger-happy blocking legit usage.
So this is going to have an impact on more than just training models.
Officially, this blocks training research of any kind, even small models, which is already bad enough.
Claude will be a minefield, and the cognitive overhead and stress of getting blocked will make using it feel like living under an authoritarian regime.
Anthropic wants a future where only they have access to Frontier intelligence.
As Dario said, they want to be the only company left in the world.
Dystopia, the end of innovation.
Glad the Frontier has three competitors now, and hopefully a couple more coming up.
Time to declaw.
Now, for the sake of accuracy, Dario has not confirmed reports that he or others in the company want to be or believe that they will be the only company left in the world.
But regardless of that, the time to declaw line was extremely resonant.
The post has thousands of retweets and replies, including former Meta AI chief scientist Jan Lacun, who repeated, Time to declaw.
OpenCode's Dax wrote, Not really sure what to say on the Anthropic thing.
They are by far the worst, but I am concerned all the other labs will follow.
I also think they are doing a really good job pursuing their goals.
They are doing evil things and the rest of the industry is stuck reacting.
OMG, this is so bad every time isn't going to stop them.
Signing another letter isn't going to stop them.
We are figuring out a larger strategy, but in the meantime, if you have any influence, get your company off Claude and tell their salespeople exactly why.
Embroidery co-founder Zach Cormann reposted that and agreed: If you have any influence, get your company off Claude.
This is the right answer.
You're funding the company that is working to destroy you.
Stop.
But at this point, you might be sitting there thinking, okay, I get all this negative response.
I get why developers are angry.
I get why people who are doing this sort of training feel rug-pulled because they can't do it anymore.
But what about for the folks who are concerned about safety and who think that the risk of a fast AI takeoff is bigger than the risk of power concentration at Anthropic?
In Code AI Director of Technical Policy Gavin Weinberg tried to steel man that case.
He wrote, The reaction to this post in my feed has been overwhelmingly negative.
I haven't looked in detail at the best counter arguments, but overall, Anthropic's decision to limit external access to its most capable models to pre-training research seems like the right call.
Pre-training is one of the most dangerous areas of research on the planet.
I think we may be extremely close, zero to three months, to systems capable of making years of pre-training progress in mere weeks that could lead to a rapid jump up in capabilities, far outpacing our ability to make them safe.
With current levels of safety research, it seems straightforwardly good to me to minimize access to technology that can make huge amounts of pre-training progress.
You may think Anthropic itself shouldn't be using its most powerful AIs for pre-training progress, and that's something I'm very sympathetic to.
Anthropic is clearly saying pre-training research is very dangerous and others can't be trusted with it.
I personally worry Anthropic can't be trusted with it either.
For me to feel comfortable with Anthropic or anyone else having access to such dangerous capabilities, I'd want to see much better security, articulated long-term plans, robust independent risk assessment, much more governance oversight, minimum safety standards set by a technically competent independent party, and more confidence that our safety techniques will scale to superhuman abilities.
That's all to say that I'm very sympathetic to the argument that no actor has robust enough governance or safety practices to have this ability.
But conditional on Anthropic racing ahead in the RSI loop, I don't want actors with even less safe practices with the ability to make massive pre-training progress.
I'd feel a lot less safe in a world where Anthropic allowed models capable of automating parts of pre-training to be used by anyone, especially AI developers in non-democratic nations.
Another voice in support came from OpenAI researcher Ted Sanders who wrote, I respect it to be honest.
This is what it looks like to really believe in AGI/slash ASI.
If it's powerful, it's dangerous.
If it's dangerous, proliferation is even more dangerous.
Anthropic wants the power to be concentrated with them because they worry it will be misused by others.
When MTS's Theo Jaffe wrote, far too many people are far too credulous about the idea of, if AGI is dangerous, then of course Anthropic should be the only one allowed to develop it.
And if you disagree, then you're not really AGI-pilled.
LaSan Scaling01 responded and said, no one is saying Anthropic should be the only one allowed to develop AGI.
Everyone is free to build it themselves.
The problem is that releasing the models Anthropic uses to improve its own models hands everyone a free multi-X jump in effective compute overnight.
With that comes a jump in capability, but without all the experience and learnings you normally pick up along the way.
And continuing, LaSan is basically arguing that Anthropic's claim that they can be more trusted than others is not about moral superiority, but about experience and infrastructure.
They continue, if you skip the cyber, bio, and weapons tutorial and the phase where models are crazy misaligned reward seekers from slop RL environments, then you're getting yourself and everyone around you in trouble because you find yourself in a situation where your infrastructure, your monitoring and safety systems, your organization and everything around it are not ready for this level of capability.
What makes a takeoff scary is not the absolute level of capability, but the discontinuities you get from the algorithmic improvements the magic RSI machine spits out.
You want to avoid these big jumps in effective compute.
That includes Anthropic.
That's what regulators should look at, along with mandatory waiting periods before new frontier models can be used for AI RD.
On the other hand, some questioned how much this would actually affect most of the people who were getting angry.
Pause AI's Holly Elmore wrote, Why are people so mad about this?
Were they trying to do their own RSI?
It's bonkers how what always really makes people mad at Anthropic is not what they used to say about risk, but when the users feel limited in the slightest way.
SAC on X writes, Declaw is all over my feed since Anthropic said the next Opus blocks pre-training research.
I build apps, not models.
Nothing I do touches tokenizers or optimizers.
My coding stays on Claude.
If you're canceling, what were you training?
However, many were of course quick to jump in and ask, if they'll restrict this, what else will they eventually restrict as well?
Pragmatic Engineer's Gurgli O'Rose writes, the latest policy change from Anthropic is making me concerned enough.
Anthropic is very clearly limiting AI and academic research today.
Tomorrow it could be anything software development related, research, or work, all of which use LLMs.
Harrison Kinsley writes, this doesn't impact me at the moment.
What's the big deal?
They're blocking bio, robotics, and LLM work right now at the frontier.
They're now moving to block a huge portion of AI.
You basically can't learn about AI if they're blocking model architectures, optimizers, and tokenizers.
What makes you think they won't continue ratcheting up?
This is a huge step towards simply stopping people from learning at all about AI, robotics, bio, encryption, math, and more.
This is really bad.
If your take is still, well, I just want to make my little SaaS app, okay, you're a garbage human in my opinion, but you're also sending literally all your IP to Anthropic, and they're just going to replace and crush you.
You're stuck in the past right now and need to wake the heck up.
Another common response was sort of like, Dove, of course they're doing this.
And Dove, of course, it's about competition as much as safety.
Joe Woon subbed up that take, writing, anyone that says this is for anything but moat defense is delusional.
They're just pulling up the ladder and disguising it as altruism.
Lawyer Prinz writes, There are capabilities that the Frontier Labs just won't sell to the public.
We've already seen this in cybersecurity and cryptography.
It seems odd to have expected AI RD to not make the list of restricted capabilities.
After all, the other restricted capabilities are all downstream of the capability to conduct AI RD.
Also, the Frontier Labs believe full-blown RSI to be very dangerous.
Expanding on that latter point, full automation of AI RD is now just months away.
It's important to realize that a Frontier Labs' realistic options right now are to either one, do what Anthropic just did and lock down the AI RD capabilities of its models so that others couldn't use Claude to pursue full-blown RSI, or two, stop releasing Frontier models to the public, period, at some level of capabilities.
I would rather have one, but still can't rule out that we will eventually wind up with two.
Center for Public Enterprise Executive Director Paul E.
Williams writes, I'm truly so confused by what people want here.
Anthropic is a private company.
They don't have to offer any software to anyone.
Is the idea that the government should mandate that private software companies have to provide certain services?
Is that what people want?
Nabil Qureshi is also kind of in the duh camp.
He wrote, seeing lots of anger directed at Anthropic for this, but I predict other labs will soon follow suit.
The algorithmic secrets are simply to one, commercially valuable, two, dangerous to open source.
I get the reaction, but for the ASI pill, it's obvious why they're doing this.
He expanded those thoughts in another post.
Nabil wrote, This is just a matter of game theory.
Anthropic have set a shelling point here at around Opus 5.5 level capabilities, and are happy to absorb some developer hate given how strong their commercials are, and how strong their convictions are.
Selling automated RD to rivals at API token prices is commercially silly.
The other leading labs, OpenAI and Google, will quietly follow in a few months.
Maybe they'll try and steal some developer market share from Anthropic along the way, first by framing themselves as more open, but eventually the basic physics of the situation will force their hand.
Most likely, this will be framed as safety-focused, and the comms will be: this is bad for us commercially.
Of course, the net impact is not necessarily bad here, since commoditizing yourself is even worse.
Commercial incentives aside, it's also likely that the national security people clamp down on labs after seeing the shelling point.
Anthropic have basically planted a bright red flag at this level of capabilities, and the NATSAC people don't want foreign actors using U.S.
frontier models to achieve parity, so they'll act as enforcers.
Unfortunately, while for the above reasons, the big incentive on the lab side is to slow down capability gains externally, there's also a strong incentive to water down internal restraints.
Every week you delay your own internal loop gives more time to your rivals to catch up.
Even if Anthropic are usually disciplined here, other labs will simply use that time to race and catch up.
Could a large US company act as a spoiler here and just release powerful models that will do this level of AI research?
I don't see it.
Nobody, even Meta, wants to be hauled in front of Congress in 12 months and asked why they gave away the algorithmic crown jewels to China.
Some may try this as a way of catching up, but I doubt it.
Therefore, the only spoiler candidate is Chinese companies and open source models themselves, along with the open source community using them to try and replicate these algorithmic secrets.
This will eventually happen, but with a lag, and given that AI can improve itself, that lag will matter a lot, and the gap between Frontier and Open will increase significantly.
I would expect harsher regulation against Chinese open source models for this reason.
He concludes: I don't really see a great way out of this situation.
The thing to solve here is the U.S.
labs have a strong incentive to race internally and water down their internal protections.
The only way to do this is some form of regulation, whether soft, i.e., NSA says stop, or hard, Congress, etc.
Part of why the debate is so intense is that it cuts straight to the quick of the issue that I've been discussing for the last quarter or more, which is the emerging power struggle over who gets to control powerful AI.
Venice AI's Eric Voorhees summed up the side that this policy amounts to an unholy alliance between Anthropic and the government.
He writes: There is no scenario in which Anthropic ends up with omnipotence and singular control over safety.
If they succeed in the regulatory capture, they will in turn be captured.
Anthropic's end state is to be a vassal of Washington, just as banks have become.
America's choice is either the open market that retains decentralized control over machine intelligence or the state and its panopticon.
Imagine Trump controlling such power.
Imagine Biden.
Imagine whoever comes next.
And the context in which this is all happening is one where the public is paying a lot more attention to this.
At the end of Saturday Night Live this weekend, guest host Timothy Chalame went off script to ask for more AI guardrails because, in his words, we don't all want to effing die.
Kim Chi wrote, Within the span of just four hours, all spaced evenly by about one hour, five Congress members all posted Timothy Chalame as right.
The Anthropic sub-agent swarm has been deployed to Congress.
Elijah Nicholas writes, It wasn't five, it was ten.
And producing perhaps the weirdest bedfellows of the weekend, former Trump AI czar David Sachs reshared Chalame and said, If you actually believe that AI will kill us all, you should want to padlock Anthropic's doors, not pass legislation that protects their monopoly.
Eliezer Yudkowski responded, Correct, padlock Anthropic's doors.
And if I thought it would help, I would offer to buy the padlocks and pizza for every officer who applies them.
Political commentator and statistician Nate Silver responded to the folks who were arguing that the reposting campaign was somehow coordinated.
He wrote, This is just kind of paranoid to be honest.
80% of the country agrees with Chalame.
Most people don't even like the upside scenario the labs are pitching, the downside risks notwithstanding.
Sure, politicians will piggyback on that, but that's probably what should happen in a democracy.
He added, This is all super predictable, by the way.
Mostly what's happened is that AI has become a lot more salient to normies as its capabilities have rapidly advanced.
The backlash was always going to happen.
It's maybe the most overdetermined backlash in history.
So, where are we left?
Some are arguing that this is just the latest thing to be outraged about, and it'll go away quite quickly.
AI content creator and entrepreneur Riley Brown writes: the clawed hate will last until they release a new model.
And if he's true, some think that that might happen soon.
As Chubby on X pointed out, it's been 87 days since Anthropic released Opus 5.5, already the longest gap of 2026 and the second longest since Opus 4.
Developer Cheety points out: Claude stealth routing has stopped, which means release is likely on Monday or Tuesday.
But I would like to reiterate that from here on out, every single Anthropic publicly released model will be an experiment for censorship and alignment based on Anthropic's values.
Happy release week, hopefully.
As we close out, I'm not going to try to package this up in a nice little bow.
I do think that the people who are arguing that this action was inevitable are correct.
The response to it, how society engages with it, how it impacts the conversation about regulation, those pieces, however, are not inevitable, and that's why we're all diving into the conversation right now.
I'll, of course, keep an eye on how it evolves, but that is going to do it for today's AI daily brief.
Appreciate you listening or watching as always.
And until next time, peace.
