---
record_id: "podcast:4f144de8-29ce-423d-b847-586f22e597f7"
episode_id: 4f144de8-29ce-423d-b847-586f22e597f7
title: Apparently Anthropic Just Solved Math
podcast_title: "The AI Daily Brief: Artificial Intelligence News and Analysis"
url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/apparently-anthropic-just-solved-math/4f144de8-29ce-423d-b847-586f22e597f7"
audio_url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/apparently-anthropic-just-solved-math/4f144de8-29ce-423d-b847-586f22e597f7"
feed_guid: null
feed_url: "https://anchor.fm/s/f7cac464/podcast/rss"
published_at: null
published_local_date: null
played_date: 2026-12-08
played_at: "2026-12-08T12:00:00Z"
play_count: 1
duration_seconds: 1560
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 3
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 2453d2f64a6a0669102c1ed3b809b8d34d26a6e27d8be2424ab296f3eedcf7bb
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, "system:cognitive", "marker:<lab>"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Levent Alpoge, an Anthropic mathematician, tweeted on Monday night, December 7, that he and an anonymous colleague had "heavily, heavily using Claude" obtained eight results in number theory: the ABC conjecture over number fields (uniform, optimal to forced order), effective Roth (subspace), effective Mordell (Shafevich), Vojta (Bombieri–Lang), effective Zilber–Pink for all mixed Shimura varieties, a plausible candidate notion of "absolute [anabelian] geometry," a new proof of the extended Riemann hypothesis (Artin, Dedekind), plus corollaries. He framed the breakthrough as finding "the right definition" — a previously suspected-but-missing mathematical primitive — after which "everything was ready," saying it "feels like finally being able to meet the integers for the first time" and that this, more than the general Riemann hypothesis proof he released in late November, is "the one of the two that lasts." The released Lean files are heavily redacted, containing problem statements rather than full proofs. Context given: Alpoge previously worked with professor Tristan Buckmaster on Navier–Stokes (scooped by OpenAI in September) and beat OpenAI's partial Riemann proof in late November; partial progress on some of these problems has historically produced five Fields medals. Reactions quoted include Signal's "one man plus Claude can basically solve all of math," an Opus 4.5 thinking trace calling it "like someone casually mentioning they've solved all of physics," Claude Fabel's cancer/Alzheimer's/diabetes analogy, Menlo Ventures' Didi Das (~10 major open problems), Zach Miller ("one missing definition that made half of modern number theory collapse like dominoes"), Rushab Karnawat, cryptographer Michael Bentley on 10-year forecasts resembling 100-year ones, Feldar founder Alem on the possible end of "I do proofs as a profession," Jan Kulveit's "cyborg period" of human+AI leverage, and skepticism about lab access asymmetry from MTS's Theo Jaffe, Andrew Ruiz (why isn't Terence Tao doing this?), and Mainframe's Vincent VanDerMuhlen ("labs compete away entire industries with compute"). The episode's headlines covered: the collapsed SpaceX–Tesla merger (valuation/20% premium, Tesla up ~19% to a $429 peak then down 10%, per Chad Anderson and Ross Gerber; $74B in Arizona/Texas data centers and the $119B Terrafab fab now harder to finance); White House AI-policy fragmentation after Susie Wiles' departure (Leo Schwartz reporting, Astra 6.2 delayed ~a week, Bessent–Lutnick messaging misstep, Sean Cairncross's exit leaving a cyber-office void with Kirsten Davies unconfirmed and Jay Clayton filling in part-time); the bipartisan American Affordability and Jobs Act (permitting streamlining, data centers billed for their own infrastructure costs); Rep. Jamie Raskin's NDA probe of SpaceX and QTS data centers; the "Interoperable Context" standards initiative from NVIDIA, Microsoft, OpenAI and Notion (MCP, agents.md, agent skills, plugins, connectors; Ivan Zhao, Charles Lamanna); and Meta's Muse agent launching in the EU with conversations firewalled from ad systems.

For practical purposes, treat the math claims as unverified: the released Lean artifacts contain only statements, so the follow-up questions worth tracking are whether independent mathematicians can reconstruct and verify the proofs, whether the "right definition" is genuinely novel or a repackaging of existing machinery, and whether anyone outside Anthropic with public models could reproduce the work — the Jaffe/Ruiz/VanDerMuhlen debate is the real story for anyone outside a frontier lab. The most consequential downstream implication is cryptographic: if a new primitive allows cryptographic schemes to be *formally proven* secure or insecure rather than assumed, expect a period in which widely used schemes turn out to be more vulnerable than believed, followed by far stronger guarantees — relevant if you handle encryption-dependent data, choose post-quantum migration timelines, or set compliance standards. On the personal-strategy side, Kulveit's "cyborg period" argument is the actionable claim: the highest-leverage position right now is being top-decile at a domain *plus* AI collaboration, not competing head-to-head with models, so investing time in AI-assisted workflow skill (and in domains where you can pair expertise with agents) beats waiting. Operationally, three items are worth acting on: the Interoperable Context commitment means standardizing on MCP/agents.md-style interfaces now to reduce vendor lock-in and make agent context portable; EU users can now use Meta's Muse (minus calling and bank-account linking) alongside OpenAI's and Google's agent features, with data firewalled from ads — worth checking your own privacy posture; and the energy/permitting bill plus data-center billing rules will shape compute costs and buildout timelines, while Raskin's NDA probe and the vacant White House cyber office (which controls the early-access whitelist for new models) are signals of regulatory and access risk to monitor.

## Transcript

In an all too casual tweet last night, a mathematician inside Anthropic claimed that basically, with the help of Claude and one other employee, he had pretty much solved all of math.
Or let's not be hyperbolic, all of number theory.
Today we're looking into what he claimed, how people are responding, and what it means for so much power to be in the hands of a single company.
The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI.
All right, friends, quick announcements before we dive in.
First of all, thank you to today's sponsors, KPMG, Robots and Pencils, Publishing Sapient, and Blitzy.
To get an ad-free version of the show, go to patreon.com/slash AI DailyBrief, or you can subscribe on Apple Podcasts.
And to learn more about sponsoring the show, send us a note at sponsors at AIDailyBrief.ai.
For those of you who haven't heard it yet, this week's new How We Got Here episode is live.
It's about how and why oil is still so significant in this world.
And lastly, another thing that is live is our year-end listener survey.
This should only take you two or three minutes and will give me a chance to do some comparative analysis on how the way that you as the listeners are using AI has changed over the course of the year.
Thanks to all of you who have already completed it, and thanks to those of you who have also contributed case studies to a potential case studies of Christmas episode coming up later this month.
You can find all of that stuff as always at aidalybrief.ai.
We kick off today with this SpaceX Tesla merger being called off after the companies failed to come to terms.
In a pair of regulatory filings on Monday, the company said that they had dissolved the special board committee set up to negotiate the merger.
The filings said that the committees have been unable to reach agreement on the terms, including, among other things, with respect to valuation.
There were several different reads on what caused the deal to fall apart.
Chad Anderson, the CEO of Space Capital, a fund that was an early investor in SpaceX, said, We are potentially going into a very different regulatory environment.
There's a change coming when essentially a new government gets sworn in at the beginning of the year.
I think it was a steep hill to climb in the first place.
And there have definitely been some rumblings that the merger was going to run into regulatory issues.
Not least of all, Tesla's business in China conflicting with SpaceX's status as a military contractor.
But the comment also seems to hint at an anticipated regulatory crackdown coming from a Democrat-controlled Congress.
Whatever truth there may be to that, it seems more likely that the major sticking point was simply valuation.
Over recent weeks, reports have suggested that Tesla shareholders would need a 20% premium to vote through the merger, and the problem was that the market had already begun baking that into the price.
Tesla's stock climbed around 19% across the past two weeks, since the first report of merger talks, reaching a peak of $429.
Presumably, Tesla board members were pushing for a 20% premium on top of the already inflated share price.
As a majority shareholder of SpaceX, Elon Musk could have pushed the deal through, but at these prices, it would have meant sacrificing his controlling stake in the combined entity.
Speaking with the information on Monday, fund manager and Tesla shareholder Ross Gerber suggested there's potential for deal talks to restart once prices normalize.
Of Elon's plan, Gerber said, He's calling off the merger for now.
I think it's just to push the price of Tesla back down.
And then he's going to try to surprise the market at some point in the future, so the price he has to pay for Tesla is much more reasonable.
Gerber noted that Tesla is in for a rough few quarters of earnings as car sales are dwindling and the company is investing in new projects that aren't expected to boost short-term revenue.
But the biggest problem in Gerber's view is Elon's social media sensibilities.
He said, you can't do these things and have everyone know about it because people bid up the price.
He forces the price down to 300, bids 420, and everyone's happy again.
But markets are markets.
You tell people you want this done by Christmas, we all know 420 is the number, so it went to 425.
His whole life, he just tweets too much, you know?
He needs to shut his mouth during a huge merger so that this doesn't happen.
Meanwhile, Tesla stock has already collapsed, falling 10% on Monday.
Still, there isn't really a good way to sneak this one through, even if Elon does decide to shut his mouth.
The merger will still require a shareholder vote, which will be publicized, so it might require a few quarters of truly dismal earnings to get the price low enough to make it all happen.
When it comes to the implications of the canceled deal, this does have the potential to push back SpaceX's AI ambitions.
SpaceX has announced $74 billion in spending for two new data centers in Arizona and Texas.
The Tesla merger would have made financing much easier, as the combined entity would have had much stronger revenue and a much higher valuation.
Terrafab, the combined project to build the world's largest chip manufacturing facility, is an even bigger question mark.
That project is expected to cost $119 billion in total, with around $55 billion for the initial phase.
Tesla and SpaceX engineers are already working side by side on the project, but in third-quarter earnings, Musk noted the two companies still have to figure out, quote, who pays for what at Terrafab.
Most do believe that merger talks will restart, just probably not in the short term.
Over in Policyland, the White House is looking for a new AI policy lead after the departure of Chief of Staff Susie Wiles.
The information's Leo Schwartz published a deeply sourced look at White House AI policy squabbles since Wiles' departure following the midterms.
On the one hand, Wiles never particularly felt like a good choice of AI policy lead during the Mythos era, given her more or less complete lack of technical understanding.
However, this reporting highlights that the ability to corral the big personalities of the administration might have actually been the key skill for the job.
Sources attributed the delayed release of Astra 6.2 to infighting within the administration.
They said the release was pushed back by around a week due to ongoing negotiations about guardrails and questions about cyber capabilities.
However, writes Schwartz, the slowdown was also said to be caused in part by, quote, political jockeying within the administration following Wiles' departure.
Another example was Treasury Secretary Scott Besson's appearance on the Sunday shows last month, just as the NVIDIA scandal was hitting its apex.
Besson contradicted the president's view and directed questions about export controls to the Commerce Department.
Many interpreted this as Bessant throwing Commerce Secretary Howard Lutnick under the bus.
Besant later walked back his comments and sources said this was viewed as a quote embarrassing messaging misstep that was also attributed to Wiles' departure.
In essence, it seems that Wiles wasn't so much in charge of AI policy, but rather messaging discipline around that policy.
Another element of Schwartz's story was the shock departure of White House Cyber Chief Sean Cairncross, who had been a key ally of Wiles.
Reporting was mixed at the time, with some sources saying that Cairncross stepped aside, and others saying he was fired for lacking the technical skills to do the job.
Defenders of Cairncross said he was a facilitator within the White House, with an ability to get officials with radically different policy views on the same page.
One senior White House official said there was a critical void in the cyber office, Cairncross's replacement, Kirsten Davies, is awaiting Senate confirmation, and National Intelligence Director Jay Clayton is only able to serve as a part-time fill-in.
The void is, of course, particularly concerning because of the escalating reports around cyber attacks and cryptography breaks, and the cyber office is also in charge of a whitelist of firms to be granted early access to new AI models, which we haven't really heard much about since the Mythos rollout.
There is plenty more in the article, but the basic takeaway is that White House AI policy seems to have devolved into factional war.
Officials differed on how incoming Chief of Staff Stephen Miller views AI policy.
One said cyber policy was a top priority, and better coordination and resourcing is now in place compared to the Wiles era.
Another questioned that view, noting that Miller has delegated responsibility for various policy initiatives to different White House offices, removing the Chief of Staff as a centralized authority.
One senior official said, It's a scary moment when you ask yourself, who's in charge?
And the answer is, we're not sure, or no one.
Staying on policy for a moment, last week saw some rare cooperation in Washington as lawmakers passed the bipartisan American Affordability and Jobs Act.
The bill had an unusually broad coalition, with support from the oil and gas industry, the clean energy lobby, labor unions, and the tech sector.
This is because the bill had a little bit of something for everyone.
It primarily streamlines permitting for new energy infrastructure, making it less expensive to build pipelines for the oil and gas industry, as well as transmission lines for wind and solar farms.
Labor unions got protections, the clean energy lobby got a prohibition on the administration canceling projects, and utilities got much-needed billing reform.
Louisiana Senator Mary Landrew, who co-chairs the Clean Energy Caucus, called it an all-of-the-above approach, adding, This is one of the clearest signals that the public's message has been heard.
Do something about my energy bills.
They are too high.
Go fix it.
For data centers, the bill will help energy infrastructure get built, which has increasingly become the major bottleneck for the build-out.
In exchange, utilities have been instructed to bill data center developers for the additional infrastructure they require, rather than passing it on to all customers.
All of big tech was already on board with paying this cost, so it shouldn't be that controversial, but the bill now gives utilities an actual mechanism to carry out the policy.
It was a rare moment of bipartisan and effectiveness in Washington.
However, we're also starting to get a preview of the Democrats' plans once they take control of Congress in January.
SpaceX and Blackstone-owned data center developer QTS have received letters from Representative Jamie Raskin, who will chair the House Judiciary Committee next year.
The letters announce a probe into their use of non-disclosure agreements to strike secret deals with state and local officials.
Raskin wants a list of every data center developed by these companies, as well as every confidentiality agreement they've signed with politicians.
Raskin wrote in the letters: Local democracy obviously requires that the public be properly informed, that policy debate be genuine and based on publicly available facts, and that community members have a real chance to participate and shape the decisions that will directly affect their lives.
Moving over to the actual tech side of things, NVIDIA, Microsoft, OpenAI, and Notion have joined forces on a new initiative to make agents more interoperable.
Called Interoperable Context, the goal of the initiative is to ensure AI products are built with interoperability in mind.
The companies wrote: Moving forward, we, the companies building agents and context systems, commit to expanding support for standards that enable interoperable context.
Where standards already exist, we will adopt and extend them.
Where they don't, we will develop them together as AI evolves.
We invite our partners across the industry to join us as we invest in the new standards required to make emerging forms of context interoperable.
The companies are referring to all of the files and protocols that make agents work under the hood: MCP, agents.md, agent skills, plugins, connectors.
The thinking is that all companies should build on a common set of standards to make agentic setups completely interoperable.
This would allow teams to easily switch between agents or to support different agents accessing a common context stack.
Notion CEO Ivan Zhao said: We care about what the agent reads and writes.
So far, there's not a good way to make sure they are truly interoperable.
Ivan said last month, Notion crossed the threshold where agents are now generating more data than humans, so keeping track of that data is now a core problem for the business.
Charles Lamana from Microsoft also noted that workplace data generated by an agent is, quote, not as obvious always to customers.
So a common standard for storing and accessing that data is quickly becoming necessary.
I am here for anything that reduces lock-in, so all of this sounds good to me.
Lastly, today, good news for those of you who are in the EU: Meta's Muse agent is now available in Europe.
The EU AI law continues to create problems for AI products, with regulatory delays being the average condition.
Personal agents also ran into issues with privacy, AI security, and consumer protection laws.
Last week, OpenAI was able to satisfy regulators and launch dots in the EU.
Google was also able to roll out Gemini's task mode across the continent.
And now, Muse is available as well, save for a few features like making calls and connecting bank accounts.
Meta also confirmed that conversations and data would be firewalled from their advertising systems in compliance with EU law.
A few months may have passed, but Europe is now joining the personal agent era, so go have some fun with it.
For now, though, that is going to do it for today's headlines.
Next up, the main episode.
Hello, everyone.
One big change around AI is we've shifted our thinking from how we rank our pages to how do we become the source that AI trusts enough to answer with.
At KPMG, they're seeing this firsthand.
AI-generated results now surface answers directly, often without a single click.
That's why they are increasingly focused on generative engine optimization, or GEO, structuring content so AI systems can retrieve it, understand it, and cite it as trusted authority.
This is not just an SEO evolution, but a visibility mandate.
And indeed, the GEO mandate from KPMG is simple.
If AI is shaping decisions, your expertise needs to show up inside the answer.
Read all about it at kpmg.com/slash US slash GEO.
Again, that is kpmg.com/slash us slash GEO.
At this point, it's no longer a question of whether companies are actively using AI.
Using it well, on the other hand, is a whole different story.
Robots and Pencils, though, is a company that I can point to that is actually built for this time.
They're an applied AI engineering firm working directly with clients on problems that matter to the business, not experiments that live in a slide deck.
Every engagement starts by working backwards from the outcome a client actually needs.
If you're trying to tell real AI engineering apart from noise in this space, that's the difference maker.
Head to robotsandpencils.com.
AI has had quite the sales pitch.
What it can do, could do, will do, but for a lot of enterprises, the results just haven't caught up.
And at some point, you're going to want the receipts.
That's why I'm talking today about Puglisis Sapient.
They know you don't get results by sprinkling AI over everything and hoping.
They help figure out where it makes sense, then bring people and products together to rethink how work gets done.
They offer AI built around your enterprise, fully integrated and built to scale.
And those receipts, it comes in the form of results that you can measure.
Five times faster to market, 40% lower IT operating costs, less imagine the possibilities, and more, here's the impact.
Publicis Sapient, AI that's built to deliver.
Blitzy deeply understands your code base before it writes code.
Here's the first place that pays off: security in the age of AI.
Vulnerabilities don't live in isolation, they live buried inside millions of lines of interconnected code where patching one thing quietly breaks three others.
That's why surface-level scans fail.
Blitzy starts from its knowledge graph of your entire application, identifies and surfaces CVEs across the full estate, proactively recommends patches, and can execute the PR.
Each fix is grounded in how your systems connect and validate so nothing new breaks.
And the knowledge graph dynamically updates, keeping you ahead of an ever-accelerating threat landscape.
One Blitzy customer resolved 21 active CVEs across six core microservices in four days.
Zero compile errors, every validation scan clean, months of planned work fixed in less than a week.
Security remediation grounded in real architectural context at the speed of compute.
Harden your code base at blitzy.com.
That's B-L-I-T-Z-Y.com.
It's been a fairly frequent occurrence lately, even more frequent than usual, that at 8 p.m.
or so, we have a full plan for the next day's podcast, and then at some point over the course of the rest of the evening or in the morning, that plan has to be completely thrown out the window.
That was exactly what happened on Monday night, December 7th, when a mathematician from Anthropic popped on X to casually explain that working with X, he had more or less solved all of math.
The researcher in question is of course Levin Alpoge.
He has been at the center of the AI mathematics story over the past six months.
He worked with math professor Tristan Buckmaster on the Navier-Stokes problem, which OpenAI scooped in September, but then in late November he got one back, releasing what is believed currently to be a general proof for the Riemann hypothesis after OpenAI released a partial proof earlier in the month.
Absent the use of AI, Alpoge's work would have won at least one Millennium Prize and more or less made him a shoe-in for the Fields Medal.
What was reasonably thought to be decades of mathematical discovery has been crammed into the past three months.
Last night, in a wildly overcasual tweet, Alpogue disclosed what might be the biggest breakthrough to date.
As Signal framed it, so one man plus Claude can basically solve all of math?
Alpogue wrote, A couple days after the general Riemann hypothesis, an anonymous for now colleague and I obtained the following heavily, heavily using Claude.
1.
ABC, over number fields, uniform, optimal to forced order.
2.
Effective Roth, parentheses subspace.
3.
Effective Mordell, parentheses Shaferovish.
4.
Voita, parentheses Benberi Lang.
5.
Effective Zilber Pink for all mixed Shimura varieties.
6.
A plausible candidate notion of absolute shtuki.
7.
A new proof of ERH, Artin, Dedekind.
8.
Lots of corollaries further afield.
Now, for almost everyone, certainly myself included, that sounds like utter gibberish, like those times when I accidentally start typing one key over from where I thought I was.
But it was the next part that really grabbed people's attention, with Alpoge continuing, The key thing searched for and eventually found was the right definition, at which point everything was ready.
In number theory, we all felt some such thing must be behind the scenes somewhere.
But I think it's reasonable to say it's quite sci-fi to actually have in hand.
Personally, it feels like finally being able to meet the integers for the first time.
Certainly, I think next year people will have fun revisiting all definitions and flying through the theory building.
He added, The first hard-fought proof of general Riemann hypothesis, I expect to teach us lots, but I think this one will be the one of the two that lasts.
And certainly when I give talks, I'm hoping to use this one.
Alpogue's actual release was heavily redacted.
Each lean file only contained the statement of the problem, not the full proof.
But if Alpogue has what he says he has, there's the potential that this is the biggest mathematical breakthrough in a year that has been crammed full of startling discoveries.
Now, again, for anyone who doesn't have a PhD in mathematics, this is all pretty impenetrable.
So here are a few of the simpler explainers flying around social media.
I'm Just New at AI gave the historical context, posting.
In plain English, he's claiming the ABC conjecture, the most famous open problem about how adding and multiplying whole numbers fit together, open since 1985 and a 2012 proof is still disputed.
Effective Mordell.
In 1983, Falting's proved some equations have only finitely many fraction solutions with no way to find them.
This would find them.
Void is conjecture, the master statement that implies several of the others.
A second, different proof of the extended Riemann hypothesis, the one he thinks, quote, will be the one of the two that lasts.
How?
They went looking for one right definition, and once they found it, quote, everything was ready.
Alice's playing posted a reaction from Opus 4.5, who wrote, A mathematician is claiming AI-assisted proofs of essentially all the major open problems in number theory.
After Alice responded, oh, that's pretty cool, Opus's thinking trace read, The user seems to be taking this pretty casually.
I should probably note that pretty cool is quite the understatement if true.
This would be like someone casually mentioning they've solved all of physics.
Rashab Karnawat wrote a long post providing a few more details about each of the domains of math that Levitt has apparently dealt with and summed it up: Guys, this is the craziest mathematical development in the history of humanity.
Claude Fabel puts the magnitude of this into perspective.
Imagine someone finding a single cause behind cancer, Alzheimer's, and diabetes, and curing all three with one idea.
And honestly, in a way that was almost uncomfortable, this was the sort of superlative that's flying around everywhere.
Menlo Ventures Didi Das writes: Levin just claimed solutions to around 10 huge unsolved math problems in number theory with Claude.
To get a sense of the scale of importance, partial progress on some of these problems has led to five Fields medals.
Zach Miller made that same analogy.
If this holds up, Levin just claimed the math equivalent of curing cancer-solving fusion and cracking quantum gravity in the same weekend.
The insane part is they did not grind out eight separate proofs.
They found one missing definition that made half of modern number theory collapse like dominoes at once.
Now, if you are a regular listener, you'll probably know that this sort of unrestricted praise and claims of massive discovery are the types of things that are naturally going to raise my skeptical hackles.
But that mostly doesn't have anything to do with Levin, and is instead about the fact that people on the internet like to make massive claims.
For now, let's take Levin's claims as true.
If the discoveries are real, it represents a seismic change in mathematics.
Historically, number theory wasn't a practical form of mathematics.
Indeed, it's been largely understood as a field with no real application.
However, the rise of cryptography in the 20th century gave number theory a critical place in society.
Proofs in number theory define which problems are easy to solve with computers and which are difficult or impossible to solve, allowing cryptographers to create digital encryption that is easy to encrypt but difficult to decrypt.
What Alpoge is proposing is not just a set of better algorithms for code breaking.
He seems to have discovered something new and fundamental about the way numbers in mathematics work.
Alpoge referred to this as the right definition, which could mean it's some previously unknown function, analogous to discovering differentiation in calculus.
The new mathematical primitive could theoretically hold the key to proving cryptography in a deterministic way, rather than relying on hypotheses that we believe to be correct.
One thing that's been fairly poorly understood over the past few weeks during the cryptography scare is that breaking these systems is not strictly a matter of AI getting better at math.
What's happened is that AI has discovered previously unknown vulnerabilities that already existed in commonly used cryptographic schemes.
Currently, most of those schemes require brute force guessing, but occasionally a better algorithm comes along that renders a scheme easy or trivial to break.
To use an imperfect analogy, it's less like finding a new way to break into a safe and more like finding a master code that breaks all safes of a particular model.
If this discovery leads to the ability to formally prove cryptographic schemes, we could know for sure which schemes are vulnerable and which are impossible to break.
In the short term, that would imply a lot of commonly used cryptographic screams are going to be more vulnerable than we previously believed, but on the flip side, and once we got through that problem, it would basically solve cryptography.
For some mathematicians, solving the Riemann hypothesis felt like a precursor to this discovery.
In an interview from last week, Fields metalist Jacob Simmerman said, A month ago, I had this feeling that not only have I changed careers, but I no longer have a career to go back to.
This release that OpenAI had, it was Fields Metal Level Problem after Fields Level Metal Problem.
I was like, okay, it's over.
I can't compete with the machines.
Riemann felt beyond.
Like, oh, they're better than us now, into, oh, if they can do this, anything is possible.
Presenting an analogy, he continued, If you saw a wizard teleport that telephone over here, you wouldn't be scared of the teleporting telephone.
The teleporting telephone itself is not the big deal.
The big deal is your entire ontology and your sense of reality is breaking down.
It's not quite that powerful.
They didn't break any laws of physics or mathematics, but it does feel like if they can do this, they can probably do cryptography, they can probably come up with nanotechnology, maybe they can do things that feel like magic to me.
Zimmerman concluded: I've been saying for years now, the world is going to get to a point where it feels unrecognizable.
And Riemann felt like the herald of that.
Responders at the clip, developer and cryptographer Michael Bentley posted: Asking people to predict what the world will look like in 10 years is becoming more like asking them to predict what it will look like in 100.
Even experts and visionaries aren't good at this.
Unprecedented stuff is going to keep happening at an unprecedented rate.
A lot of the rest of the discussion was people trying to think through the broader implications.
One of them was about the relationship between individuals and AI.
Feldar founder Alem wrote, Okay, serious mode for a minute.
In my opinion, at this rate, this could be the end of I do proofs as a profession, but at the same time, this also will be a golden age for insert field of study where we make more progress in a decade than we did in a century.
Incredible times as AI cracks everything open, and a lot of new territory will be available to do work.
We're on a cliff overlooking an ocean of complexity and discovery.
We have only scratched the surface, and I assume it's going to be 100x more wild in the next couple of years.
Jan Culviet talked about Levent as a model for who is likely to disrupt fields.
They write, Frame confusion, Levant plus Claude is a unique mathematical cyborg.
The Levant part is Pareto best at some combination of math and collaboration with AI.
It does not mean he would be the best in human-only math.
Also, human mathematicians mostly haven't invested in the relevant skill set.
By the way, something similar is likely to happen in other domains as well, where there will be a possibly brief cyborg period when human plus AI teams dominate, and decades to centuries of human equivalent progress happen in months.
The cyborg period is a time of maximum human leverage.
I think one of the greatest strategic mistakes on the part of AI safety is implicitly aiming to shorten this period by automating the relevant domains.
But I think another equally, if not more important, area of speculation is about if and how this demonstrates the problem that we've increasingly started talking about about the gap between the models that the labs have access to and the models that everyone else has access to.
MTS's Theo Jaffe writes, Is Levant Alpoge a singular, once-in-a-generation mathematician?
Or would others be able to do what he's done if they had the same access to Omni-Claude?
Andrew Ruiz put it differently.
It's fascinating how, with this, Alpoge becomes the most consequential mathematician of the last hundred years.
It's been more astonishing when you consider other mathematicians like Terence Tao don't seem to be making the same amount of progress.
Are the internal models that much more capable?
Perhaps Terence Tao should start working at Anthropic.
Mainframe co-founder Vincent Vandermuhlen got it a bit more pointedly.
Alpoge is clearly a genius, but I don't love that lab employees can dominate entire fields with exclusive internal models.
Only a handful of people are now in the position to make the remaining big mathematical discoveries, while everyone else is sidelined because they don't have access to frontier intelligence.
It's a preview of the exact future we should avoid, one in which labs compete away entire industries with compute and power consolidates.
Now, one response to that was basically Crimea River.
John Urkuhart reposted it and said, Rich people discovering inequality.
But I actually think it's quite a serious conversation.
An account called JFK Files wrote, It's not even so much that access to some secret model that is 10x smarter.
It's infinite tokens.
He can burn a million bucks running a thousand agents for a week.
None of us poor can do that.
Josu San Martin writes, This was the play all along.
Anthropic and OpenAI stumbled upon a temporary business model selling tokens and subscriptions, but that was never the end goal.
This is, of course, referring to what we've been talking about a lot here recently: the idea that at some point, if the tokens get competed and commoditized to a point where they can't justify infrastructure costs, will the labs simply start competing on the best use of those tokens instead?
Selling, in other words, not the inputs of intelligence, but the outputs of intelligence.
Morton Lund thinks this is the implication, but it's going to happen not just at a company level, but at a national level.
He writes: Similar to oil nations, some have access that other countries do not.
Some countries like Norway nationalize it, while others like Venezuela and Russia take it for the oligarchy.
AI will be no different, and some countries will simply be left behind.
Roy Carrillo writes: This is why we need open models.
We are witnessing the concentration of power in the hands of sanctimonious, undeserving elites.
Anthropic people have already signaled they don't intend on releasing the internal models making these discoveries.
Only open models can save us from the dystopia we're heading towards.
I don't think one needs to agree with his characterization of folks at the labs as sanctimonious, undeserving elites to still be concerned with this type of concentration of power.
And this is, of course, exactly why I devoted a whole episode last week to Dwar Kesh Patel's argument about why Anthropic and OpenAI should release their secret internal models.
We are coming up on a very consequential period for AI regulation, and as always happens, I think the problems that many people were thinking about are not exactly the problems that we're actually going to have to deal with.
Who knows?
All of this could have the noise turned down on it quite soon, but it feels like a bit of a big moment.
For now, that is going to do it for today's AI Daily Brief.
Appreciate you listening or watching, as always, and until next time, peace.
