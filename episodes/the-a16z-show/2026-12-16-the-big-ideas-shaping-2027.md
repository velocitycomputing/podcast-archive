---
record_id: "podcast:0686138b-3955-44ac-a3c8-b158a31acc4b"
episode_id: 0686138b-3955-44ac-a3c8-b158a31acc4b
title: The Big Ideas Shaping 2027
podcast_title: The a16z Show
url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/the-big-ideas-shaping-2027/0686138b-3955-44ac-a3c8-b158a31acc4b"
audio_url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/the-big-ideas-shaping-2027/0686138b-3955-44ac-a3c8-b158a31acc4b"
feed_guid: null
feed_url: "https://feeds.simplecast.com/JGE3yC0V"
published_at: null
published_local_date: null
played_date: 2026-12-16
played_at: "2026-12-16T12:00:00Z"
play_count: 1
duration_seconds: 1440
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 3
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 0b576e140158b5d3f81d457343875c210011168347eb2bda2fa8fbd3b4429424
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, "tags:", research/*.md, "system:<area>", "system:cognitive"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Eleven a16z investors lay out 2027 bets, with the through-line being AI leaving the screen and entering physical systems. On hardware, Christian (Ryle/Kyle) describes models that produce beautiful but unbuildable CAD — rubber bands attached to nonexistent mounts, overlapping geometries — and argues the durable advantage belongs to companies that own the full design→build→test→iterate loop: portfolio company Diode bridges digital-to-physical, while Etched runs a 24-hour testing line and factory in California, moving contract-manufacturing work out of Asia to control yield and shrink post-tape-out timelines by months. Jess Liao's "cost down everything" cites SpaceX/Starlink, where a dish that cost ~$3,000 targets $500, achieved by working backward from a target price and challenging every line of the bill of materials, plus simulation to replace physical test iterations. Christian flags buried prior art — NASA research from the 60s/70s filed and never executed — and a colleague named Ryan's site of archived NASA/FOIA PDFs, with AI proposed both to search that corpus and to mass-draft FOIA requests; he predicts CAD-to-CAM translation (CAD file to CNC machine instructions) is fully AI-doable by end of 2027, with master machinists' tacit knowledge captured via microphones and machine telemetry. On science, Lisha Lee argues for "modeling the scientist" — capturing traces and process data from expert scientists rather than scraping papers, since publications skew positive and lose tacit detail (e.g., a furnace previously used for calcium contaminating later experiments) — and expects massively parallelizable agents to scale science without new scaling laws. Seema Amble expects the coding loop of test/iterate/experiment/simulate to spread to marketing (simulated customers, LTV modeling, fast value-prop testing), finance, sales, and support; Fabrizio Serafini predicts application software shifts from one-to-many to systems that improve for each specific customer. Guy Wallat covers biocomputing — growing human brain tissue in a dish and treating it as a computer — with drug testing on neural effects as the first commercial use and distillation into conventional models as the second, bottlenecked by encoding training data (decoding is easier than encoding). Eva Steinman frames clinical robotics as "infinite health"/"infinite hands": vertical robots starting with MRI and ultrasound, where one technician supervises three rooms, and end-to-end procedures later; training data requires patient context, surgeon annotation, error-recovery behavior, and six-month patient outcomes, not just procedure video, and even automating suturing to save 15–20 minutes creates a domino effect on care volume and three-month waitlists. On security, Joel de La Garza notes security budgets are now effectively unlimited after 30 years of advocacy, making security a moat and hiring edge (he cites leaving Citigroup to help Aaron build Box on "a business on security that isn't a security business"); Owen Colby expects more companies post-training open-source models, turning lab problems into enterprise problems around agent identity, access management, testing, and evaluation, with responsibility shared but resting mostly on the organization deploying the agent; Stephanie Zing predicts continuous defensive agents that investigate, monitor, and retest, while warning that the "onion" model of stacking tools actually expands attack surface via integrations and shelfware, and that AI's collapse in pen-testing cost lets firms continuously measure their own exposures.

For you, the most immediately usable leads are low-cost and testable: mine archived NASA/FOIA and technical literature for already-tested designs your team has reinvented, and use AI to draft FOIA requests for what hasn't been released; if you build hardware, the differentiator is owning physical iteration (in-house test lines, simulation replacing test iterations, CAD-to-CAM automation) rather than better generative design, and cost-down work should start from a target price and attack the BOM line by line. In software, the shift Seema and Fabrizio describe implies product decisions now: instrument for test/iterate/simulate loops outside engineering (marketing, sales, support), and consider architectures that personalize per customer over time rather than shipping one static product. For research and health, the actionable insight is that process/trace data and negative results are the scarce training signal — labs and enterprises capturing failed experiments, tacit protocols, and closed-loop wet-lab verification (chemistry and life sciences as the next "verifiable reward" domains after math and coding) are better positioned than those scraping publications; biocomputing is explicitly early and not a consumer product in 2027, so treat claims about neural tissue computing as speculative and note the unresolved encoding problem plus unaddressed ethical/regulatory questions. On clinical robotics, the near-term value is capacity leverage (one sonographer/MRI tech covering multiple rooms) and shaving minutes off procedures to cut waitlists, but the hard constraint is annotated, outcome-linked training data — worth asking vendors how their data captures patient context, error recovery, and follow-up outcomes rather than video alone. For security, audit tool sprawl and shelfware integrations as attack surface, shift budget from counting layers to continuous self-testing and continuous pen testing, and pin down in contracts where model-provider responsibility ends and your organization's responsibility for agent identity, access, and evaluation begins. Follow-ups worth pursuing: which 2027 predictions are falsifiable and how you'd check them (CAD-to-CAM, Etched-style yield timelines, biocomputing commercialization); whether the "modeling the scientist" data even exists at scale or requires new lab instrumentation; and note that a16z discloses investments in several companies named here (Diode, Etched, SpaceX-adjacent themes), so treat the portfolio examples as conflicted evidence rather than neutral benchmarks — the episode itself states the content is informational and not investment advice.

## Transcript

Anything fully digitally definable, the models are going to be incredible at, but there's still a little bit of a gap in terms of like looks good on a screen to can exist in the physical real world.
One of our portfolio companies have built a full testing line that they're running 24 hours a day, figure out the bounds of manufacturability and really push the limit and build a boat there.
There's like a huge corpus of knowledge that exists in the world.
NASA, for example, actually researched in the 60s or 70s and filed it away, never really executed upon it.
My big idea here is like let's model the scientists and that's how we're going to scale the science.
Everything that's been applied to coding is going to move from just being a coding-shaped problem to like the other functions within a business.
We're going to have a new type of application company.
It's Infinite Health in its biggest form of like how can we democratize access so you don't have to wait three months and you also are able to be operated on as if it was the best surgeon trained by the best hospital.
You can grow human brain tissue in a dish and start to treat that as though it were a computer.
These problems that the AI labs have been facing are going to become problems that pretty much every company faces.
Security is like the only team where budgets are somewhat to some degree unlimited right now.
It's an opportunity that in our lives we've never had and so I hope people are leaning in.
Like it's great.
It's awesome.
It's terrifying, but it's awesome.
Every year we ask the firm about the big ideas that could shape the year ahead.
For 2027, one theme keeps coming up: AI is moving beyond generating answers and deeper into the physical world.
In this episode, 11 A16Z investors look at what happens when AI helps design and manufacture hardware, learns from scientists doing experiments, and powers robots that could expand access to medical care.
We also get into biocomputing, software that continuously adapts to its customers, and why security could become a competitive advantage as companies deploy more autonomous AI systems.
Welcome to the A16C podcast.
Every year, we ask the whole firm about big ideas that will shape the year ahead.
Today, we're sharing takeaways from 11 investors.
We're starting with the upcoming revolution in hardware manufacturing and how that will trickle down to the consumer.
Then, we'll hear about software that learns continuously, a new kind of computer made with living neurons, and super precise robots that could help more medical patients get cared.
Finally, we'll turn to security, where AI is changing what companies need to defend themselves.
Let's get into it.
I spoke with Christian Kyle, Shang DeZhu, and Jess Liao about making hardware easier to design and cheaper to produce.
Earlier this year, Christian tried asking a model to design a little desktop clock with a screen.
This experience informed his big idea.
There was a specific model that I asked to build me this like cool desktop, like with a little screen.
It's like a, it's basically like a clock that can interact with you.
And it was physically, it asked to attach rubber bands at places that didn't exist.
It like had overlapping geometries.
It was still like very, very sort of like CAD beginner.
Like, you can imagine it looking really good in a computer.
And, like, obviously, when Astra came out, like, it was, it looked really incredible.
Like, all the 3D designs that came out of it looked amazing.
But that doesn't necessarily mean that they're buildable.
So, there's still a little bit of a gap in terms of like looks good on a screen to can exist in the physical real world.
Christian calls his big idea superhuman hardware engineering.
He thinks we'll see big advances in companies that connect AI design to building, testing, and trying again in the physical world.
He pointed to one company in particular as an example.
What one of our portfolio companies, Diode, has done really well is actually bridge from digital to physical.
That's the hard part.
So, it's relatively simple to like define the board, to come up with a possible design, to take the components you need, and then like do the output that you want.
Like the models are going to be good at that.
Anything fully digitally definable, the models are going to be incredible at.
They sort of already are, but definitely in a year from now.
But that still doesn't mean you can build the board.
Like just the fact that it can work or it's like a platonic ideal of like a board that does like a network switch or something doesn't mean that it's actually manufacturable and doesn't mean that the specific fab that you're working with or the specific like assembler or whatever that you're working with is going to be able to build the thing and then it's going to ultimately work.
So that's what they do really well.
They bridge that from like, you know, they have that whole loop from design to build to test to iterate.
They have that all in their like owned by them so they can run that iteration loop really quickly.
That's what they do really well.
And that's how you really maintain an advantage in this world where the digital tools are just getting so good.
Shanga also spoke about this advantage.
One of our portfolio companies, Etched, they have built a full testing line that they're running 24 hours a day here in California.
They built a factory in California where they're going to sit their engineers right next to where they're doing what historically a contract manufacturer would do 100% of in Asia.
And by doing this, they're able to control yield.
They're able to test very rapidly and shrink the post-tape out portion of their process by months.
And they're able to ship their chips incredibly quickly, higher yields, figure out the bounds of manufacturability, and really push the limit and build vote there.
Jess's big idea is called cost down everything, which means making hardware much cheaper to produce.
She thinks one company is already great at this.
To me, SpaceX is the truly best example of executing amazing cost down.
So, Starlink is a great example of this, where making the dish to start cost them maybe like $3,000, but their goal was for it to be $500 and in the hand of almost every consumer.
So, what does a cost down mean?
A cost down is essentially you take a look at the bill of materials, the bomb.
You also take a look at the fully limited cost of building a piece of hardware, and then you truly go line by line and you question every single requirement, you question every single part, you start thinking about like what can we do away with, what parts can we change, what things can we make custom, and in some ways, you almost like go in reverse order of like what is the price you want to get to, and from there start like going through each line and reviewing it.
Jess thinks AI can help with simulation.
So, one is if you think about building a custom chip, like it used to be something that is, I mean, building custom silicon is not for the faint of heart, but the more that you can create models that are able to like really understand what the chip is going to look like in production, simulate all these different outcomes, the more you can short-circuit all the different pieces of building.
And so, that's like, so that's one huge part: what can you do that in simulation, you can take out whatever tests you were going to run or parts that were going to be expensive that you were going to have to throw away because it turns out they don't work, you can put in simulation.
So, that's like one huge piece.
Jess also pointed to experiments that have already been run but are buried in old documents.
That took us from NASA's archives to an idea for Christian's next project.
We see a lot of companies, for example, that are doing interesting innovations that actually, NASA, for example, actually researched in the 60s or 70s and filed it away, never really executed upon it, but like the papers are there.
So, there's like a huge corpus of knowledge that exists in the world that has been tested before.
And I mean, like, if you're an engineer, you can't really read like every single paper that has ever come into existent, every single test that has ever been run.
You know who can?
Your favorite AI partner.
One of our colleagues, Ryan, made this incredible website that basically just has like old archived PDFs from NASA, from like, you know, things that got FOIAed from the government, whatever.
And you can just look, like, everything has been tried before.
Do you think everything's been FOIA, or is there still alpha and like, you know, spamming, like, like doing like a spamming FOIA request?
Yeah, yeah, it's true.
I don't know that I can answer that for sure.
Everything's been FOIA, but you know who is really good at FOIAing and writing a lot of draft notes really quickly so you don't have to think about how to do the request perfectly?
AI.
Yep.
What hasn't been FOIA can be FOIA?
New break project.
Yeah.
Oh, hell yeah.
You have now given Christian an idea.
I also asked for one specific physical process that AI could improve in 2027.
Christian picked the step between the computer design and the instruction that tells a machine how to make it.
Debatably, this has already happened, but CAD to CAM.
Like you start with a CAD file that's like the physical definition of your bracket, and then you have to translate it into the machine instructions to actually drive the CNC machine.
That's 100% for sure by the end of 2027 going to be fully doable within AI.
I think it probably is already pretty close.
There are still a lot of stuff that's sort of like in the minds of master machinists.
Like they can like listen to the machine and they hear that it's whining a little bit so they know that this cut isn't doing well or whatever.
Like all that sort of stuff can be captured by microphones or whatever other like telemetry you can get out of a machine.
And therefore, it will be able to be contained within the machine, iterated on within the machine, and therefore basically solved by the machine by the year end.
That question of expertise came up again in our next conversation.
I sat down with Lisha Lee, Seema Amble, Fabrizio Serafini, and Guy Wallett.
Lica's prediction for 2027 is that AI will get substantially better at doing research by learning how expert scientists work.
She calls it modeling the scientist.
What I'm most excited about is carrying the lessons of why we've progressed in coding capabilities, which is how do we model scientific judgment.
And that I expect to advance significantly because we are capturing the data and the traces of expert scientists working.
And the thought experiment of having many, many magnitudes parallelizable, many, many magnitude more scientists, which we can paralyze because there are now AI agents, that should kind of give us easy belief that we should have much better science without needing better or better understanding of the scaling laws for modeling fundamental science.
So I guess my big idea here is like, let's model the scientists, and that's how we're going to scale the science.
What's in a scientist failed experiment that you wouldn't see in the final research paper?
Well, most of, I guess, publications are of positive results.
So that, for one, already biases towards just like not having enough data for negative stuff.
I guess in addition, there's just a lot of, you know, I guess pun intended to like tacit knowledge in like how a science is conducted where I would hear that, you know, sometimes you're just like not measuring all of the traces of, in the case of like periodic labs, they're explaining to me how in a furnace, you know, if you were burning some type of something that contained calcium beforehand, it would really affect the experiments afterwards.
And sometimes if you're just like not communicating this, it maybe isn't so obvious.
So, just all of these nuances are probably lost to whatever is reported in the papers.
And so, if you're just letting a model scrape public data sets or whatever is produced in a paper, you're going to lose all of that nuance.
And so, if you are a lot more thoughtful about collecting all of this to produce environments that have all this process data, then you should expect capabilities to mirror that of an expert, you know, great scientists more.
SEMA sees a related opportunity inside companies.
Her big idea is that teams with agents could test and measure way more solutions to a problem and use those results to decide what to try next.
Marketing is one example.
So, what I think will happen in the next year plus is this idea that everything that's been applied to coding, so this concept of like test, iterate, experiment, simulate is going to move from just being a coding-shaped problem to like the other functions within a business.
So, marketing has got the most obvious area in my mind.
Marketing is going to look a lot more like engineering.
You know, a lot of the concepts that have happened in growth are going to expand across marketing, where the way you model out a customer lifetime value, you bring in like the simulation of the customer, you're able to test value props and quickly change, I think, is an important part of that.
But I think it's like totally not just limited to marketing.
I think it's true for everything from finance to sales, customer support, et cetera.
Fabrizio's prediction is also a spin on this.
An AI application will keep adapting to the particular customer using it.
I think fundamentally, application software traditionally has been one too many.
That is to say, you make one platform and you sell it to all your customers and it's more or less the same platform.
I think what's going to happen is that we're going to have a new type of application company that is going to sell a system of intelligence that's going to get better for each customer, specifically for that customer needs across all customers.
So you don't anymore just build one product, but you build a system that is able to get work done across all your customers and kind of over time learn what works for each specific customer.
Guy took us into a different kind of learning altogether: biocomputing.
Think of biocomputing as an alternative to large language models.
Guy believes we could see early commercial uses in drug testing, with a much longer path toward a new kind of computing hardware.
We're looking for things that are a little bit weirder.
Maybe we'll see the very first versions of this in 2027, although I certainly do not expect to see neuronal tissue in a dish coming to you next year as a normal consumer.
The idea behind biocomputing has come up in a number of different contexts, but essentially is you can grow human brain tissue in a dish and start to treat that as though it were a computer.
And there are a couple of different applications for that.
But I think the first and most immediate will be one, drug testing, that we can start to predict more accurately how drugs will have an effect on the human brain by first testing them in human neuronal tissue outside of a living human being.
That raises a basic question.
How do you give living tissue an input and interpret what comes back?
Guy described why that's still difficult.
And then, second, will be to use these neuronal biocomputers as a method of distillation.
And so, essentially, how they work is that you can imagine them like an animal in that you can expose them to stimuli, but you can't directly pipe data through a biocomputer or through neuron tissue in a dish the same way you can for a large language model.
And so, part of the question or challenge there is: one, how do you do training effectively?
How do you encode data that you put into the biocomputer?
And then, how do you decode results coming out?
And decoding is certainly not a soft science, but it's a lot easier than encoding and exposing essentially the correct training data or environment to your biocomputer.
One possibility he described is taking what the living tissue learns and using it to develop a model that runs on conventional computers.
It seems like almost any task where there's a strong verifiable reward improves very quickly and very drastically.
And so, I think, you know, this has obviously happened in math, obviously, it happened in coding.
One of the opportunities is to see this happen in chemistry and life sciences.
And, you know, even today, we've seen a number of companies that are focused more on how do you take a prediction in silico and test that in the lab, be it in the wet lab or a chemistry model.
And the hope or the potential is that creates a much stronger verifiable reward loop and the models themselves improve.
Our next conversation is about robots delivering care.
Eva Steinman and Daisy Wolf's big idea is that automating parts of clinical work could help relieve the labor shortages we see in medical care.
I spoke with Eva about where exactly robots can help.
So any robotics for the most part that you're going to see live in hospital systems today is not fully autonomous.
So there's usually a human that's operating either actually on the, you know, by the patient, by the device, or like kind of behind the scenes.
But we're super excited about applications that are, we group them kind of as horizontal and vertical.
So vertical meaning robots that are going to be able to one day do a procedure end to end, but start with things like MRIs and ultrasounds, where if we take the best MRI or ultrasound technician and we're able to apply that person's skills and leverage them in robotic form, we can now have one ultrasound technician who's overseeing three different rooms with a robot that's actually operating and doing the ultrasound across each of the three rooms.
Training a robot for clinical work requires more than a recording of the procedure.
You can't just look at a video of a knee surgery and use that video to train a robot.
You need to understand who the patient was, what they were coming in with.
You need to have the surgeon annotate the data and annotate the actual video.
You need to understand if something went wrong, how did the surgeon adjust?
What did they do?
And then you need to see how the patient reacted.
Is the patient walking from their knee surgery six months later?
And so there is a ton of clinical rigor associated with creating useful training data for robotics.
Eva thinks automating even a small part of a procedure could matter.
If we could have a robot that is doing suturing at the end of a surgery and save 15, 20 minutes, even that small piece has an entire kind of domino effect in the industry in terms of the amount of care that we're going to be able to supply.
And so I think our thesis is really it's infinite health in its biggest form of like how can we you know invest in in founders who are building AI that brings the marginal cost down.
And part of that is infinite hands of how can we take that very, very tiny and extremely expensive and crucial and important supply of skilled surgeons and bring the best surgeon from the best academic medical center in the country to your rural hospital that couldn't even previously be able to deliver that surgery?
How can we like democratize access so you don't have to wait three months and you also are able to be operated on as if it was the best surgeon trained by the best hospital, no matter where you are in the world.
And that's the goal.
Our final conversation looks at the security of the AI systems companies are building and the businesses deploying them.
I spoke with Joel de LaGarsa, Owen Colby, and Stephanie Zing.
For 30 years, security people have been saying security is so important, you need to focus on security.
Well, congratulations.
Everyone is focused on security.
I mean, I feel like security is like the only team where budgets are somewhat to some degree unlimited right now.
It's like, what do you need?
Like, you get it.
And so it's a great opportunity to rethink everything.
Condolences, you won.
Joel's prediction is that every company will get good at security.
And so this is what it means: that security becomes a moat, that just going forward, delivering a service to your customers in a way that is safe and secure will probably become a core function of what your business does.
Owen takes that into the AI systems those businesses are building.
My prediction is that more companies, as they build their own AI systems, post-train their own open source models.
These problems that the AI labs have been facing are going to become problems that pretty much every company faces.
And as a result, we're going to be seeing more companies come out that help businesses with these safety challenges, but what I would rather brand as security challenges.
How do you actually control these AI agents from an identity perspective, from an access management perspective, from a testing perspective, from an evaluation perspective?
So there's this interesting nuance of where the model provider's responsibility is versus the end business or the end user.
How are you thinking about that?
How is the team more widely at ASIC Team Z thinking about that?
The responsibility lies with both, but largely with the individual or organization that's launching the agentic system.
So the models right now, they're taking a lot of actions to make sure their models are secure.
They are testing them.
They are using training to make sure they act in a more aligned and safe way.
But when you're launching your own product, it's your responsibility to make sure that it's actually safe and secure.
Stephanie's prediction is that AI will also change how companies defend themselves with agents that investigate and keep testing as conditions change.
And so as we think about, you know, every organization to some degree is at risk of being attacked by these offensive agents that are pointed towards it.
You know, having defensive agents that are, you know, instead of these like siloed tools and siloed functions, you know, constantly and continuously investigating, monitoring, retesting, changing protocols, changing rules to be able to protect themselves to the best of their capabilities.
But buying more software doesn't automatically give you better protection.
There's like a very popular oversimplified saying, which is like security tooling is like an onion, right?
You keep peeling back layers.
And a lot of that is because people are under the impression that more layers is more coverage.
I think the reality of that is that is, and there's like a natural extension to that too, which is having more tools and having more applications is an extension of your attack surface, which actually ironically also puts you a little bit more at risk.
It's not necessarily just security tooling, but you know, all applications in general.
And so, to some degree, all that shelfware that you used to have, like, they have integration, they have access, and all of that introduces potential attack paths into potentially sensitive data.
Joel's criticism was that the industry has spent too long rewarding the wrong things.
So, you end up with an industry after 20 years where the best products, the alpha predators of this market, are the ones that say the most stuff.
And then it's just going to ultimately turn out that what they're saying is nothing.
Stephanie thinks cheaper, more frequent testing could give companies a better way to judge their defenses.
Wanting to be able to continuously monitor and continuously test your, you know, your attack service and make sure that you're not leaving any potential exposures.
One of the really cool things that we get to see with AI is like the democratization of capabilities is not just on the offensive side, but you can use those capabilities for yourself on the defensive side.
And so being able to, you know, I feel like historically pen testing was a candidly like a less interesting market in terms of total market size.
But one of the things that AI has been able to do is because you're lowering the cost and the time and the effort and the resources, organizations these days can continuously pen test their environment and be able to gauge where they're leaving exposures.
And for them to know first is obviously like the best.
And so that's something that has been really interesting.
Organizations can constantly measure, constantly test their own vulnerabilities and be able to, and if they know, they can then remediate against that.
To Joel, doing that work well becomes part of why customers choose to work with your company over a competitor.
It also becomes an edge in hiring.
I literally quit working at Citigroup and went to work with Aaron and helped build Box because Aaron's whole thing was basically: hey, look, security is a differentiator, and we can build a business on security that isn't a security business.
And that was like, wow, that's pretty unique and pretty awesome.
And here we are, where like our whole industry is going to get reshuffled, and security is going to be such an important part of it.
And let's just like, it's an opportunity that in our lives, we've never had.
And so I hope people are leaning in.
Like, it's, it's great.
It's awesome.
It's terrifying, but it's awesome.
It's like having a newborn.
It's like any moment this thing is so fragile it could fall apart.
But also, I love it.
It's great.
Security, newborn.
Yeah.
Awake all night crying.
That is the modality.
Those are your words.
Totally.
Sleeping like a baby.
So we have a lot to watch for in 2027: whether more people can design and make hardware, whether AI products and research touch more of the real world, if robots can help deliver more care, and how these companies protect themselves from adversaries.
For a full list of big ideas, head to a16z.news.
See you in the new year.
Thanks for listening to this episode of the A16Z podcast.
If you like this episode, be sure to like, comment, subscribe, leave us a rating or a review, and share it with your friends and family.
For more episodes, go to YouTube, Apple Podcasts, and Spotify.
Follow us on X at A16Z and subscribe to our substack at a16z.substack.com.
Thanks again for listening and I'll see you in the next episode.
As a reminder, the content here is for informational purposes only, should not be taken as legal business, tax, or investment advice, or be used to evaluate any investment or security, and is not directed at any investors or potential investors in any A16Z fund.
Please note that A16Z and its affiliates may also maintain investments in the companies discussed in this podcast.
For more details, including a link to our investments, please see a16z.com forward slash disclosures.
