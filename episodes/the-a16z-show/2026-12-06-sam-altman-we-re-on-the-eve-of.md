---
record_id: "podcast:17cf567c-b1ef-4bed-8b90-c63c22670a95"
episode_id: 17cf567c-b1ef-4bed-8b90-c63c22670a95
title: "Sam Altman: “We’re on the Eve of the Singularity”"
podcast_title: The a16z Show
url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/sam-altman-were-on-the-eve-of-the-singularity/17cf567c-b1ef-4bed-8b90-c63c22670a95"
audio_url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/sam-altman-were-on-the-eve-of-the-singularity/17cf567c-b1ef-4bed-8b90-c63c22670a95"
feed_guid: null
feed_url: "https://feeds.simplecast.com/JGE3yC0V"
published_at: null
published_local_date: null
played_date: 2026-12-06
played_at: "2026-12-06T12:00:00Z"
play_count: 1
duration_seconds: 2760
source: pocketcasts-history-browser
played_label: December 6
history_order: 5
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 4954ced31eb787bc926a19dcc397095cd72e51380e2c5e32a67bec2f97c78f2d
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, primary-source-video, "system:cognitive", "goal:risk-reduction"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Sam Altman sat down with Marc Andreessen and Ben Horowitz on the a16z Show to argue that we are "on the eve of the singularity" and that human intuitions about model capability are simply wrong. The concrete anchor is cryptography: OpenAI joined seven other companies in a public call for a faster migration to post-quantum encryption, because Altman expects math-improved models to find serious flaws in systems that were never proven secure — they only survived because nobody cracked them. He frames encryption as the special case where government "correctly has decided they get to make" the calls on sequencing, verification, and who sees attack research, and calls it a "canary in the coal mine" for time compression generally. His central worry is the mismatch between machine time and people time: history is no longer a guide, and in 2000 you could predict 2020 accurately, whereas now he can't confidently forecast 2029 — "that's when we get data center capacity again." He describes upcoming models using large compute plus a data loop to invent things previously impossible (new chips, kernels, video games, possibly space elevators or nanobots), cites 250,000-page proofs and 10+ million lines of Lean formal verification produced in hours as evidence of a different kind of intelligence unconstrained by human elegance, and expects biology and medicine next, slowed by physical data loops. He also floats a deliberately uncomfortable position for a "natural-born tech accelerationist": a societal cap on how much smarter than people models may get, plus common limits on recursive self-improvement, because his confidence interval that "we push the button on full RSI and nothing goes wrong" isn't high. He endorses two principles — people stay in control of the future, and power doesn't concentrate in one model, company, or person — with open source and multiple frontier labs as part of the answer, and says OpenAI has published perplexity metrics and a perplexity-cap-gated-on-safety proposal it is now discussing with other labs. He's skeptical of Drake's proposal to release models publicly before RSI training, and notes Demis Hassabis told him DeepMind invented RSI and then backed off. Horowitz counters that the risk isn't sci-fi sentience but "some person take the super intelligent thing and have it do something really stupid"; Altman agrees the discourse is "too sci-fi and not enough boring." They close on the Renaissance-vs-Industrial-Revolution analogy, AI as massively deflationary (GDP may fall while quality of life soars), and the mundane things future people won't believe — catching the flu, hour-and-a-half commutes, unfulfilling toil.

For practical use, the most time-sensitive item is the encryption migration: if you run or depend on systems holding data with long confidentiality lifetimes, treat post-quantum cryptography as a planning problem now rather than a post-breach cleanup, and watch for government-set sequencing rules, since Altman explicitly expects the state to control where and how attacks are researched and how new algorithms get verified. As a tracking signal, OpenAI's perplexity metrics and any perplexity-cap proposal are worth monitoring as the closest thing to an agreed, measurable capability yardstick — and the open follow-up questions are whether such a cap would be verifiable, who enforces it across jurisdictions, and whether labs outside the US would sign. On the research side, the leads are Lean-style formal verification at machine scale (10M+ lines in hours), applied-math reuse of machine-produced theorems, and AI-driven scientific startups attacking problems previously deemed out of reach — with the caveat that Altman and Horowitz both admit expert predictions for how much biology will accelerate diverge wildly because of the physical data loop. On health, the strong claim is that infections like colds and flu become things future generations find unimaginable, and that people in 20–30 years will look back at current medicine the way we look at JP Morgan's first wife being prescribed dark beer until she died; that's a forecast, not a timeline, so it shouldn't displace present-care decisions. Career-wise, the actionable read is that AI is unusually easy to adopt (Altman cites kids and 85-year-olds producing real work in voice mode, and non-programmers shipping apps), so the near-term edge goes to people who learn to use it, while the durable human premium sits in care, companionship, taste, judgment, and provenance — he explicitly doubts demand for AI influencers or AI doubles of creators. Worth pressing on next: what the swarms, robotics, and power-capacity discussion concludes, since the transcript cuts off there.

## Transcript

We are on the eve of the singularity.
Our intuitions about what is possible or not possible for these models to do is just kind of wrong.
How do we stop the big labs from cracking encryption until they give us some nice new protocols?
This is the kind of decision that the government correctly has decided they get to make.
I feel like in 2000 you could have predicted 2020 very accurately.
And now I don't feel like I can make a super confident prediction about 2029.
That's when we get data center capacity again.
We still are not being that creative in the scale of our ambition with what we can do with these models.
And until we see that happen, it's hard to know how power loss shaped it's going to be or not.
All these new technologies have an upside and a downside.
What is the process of adoption so that we don't blow ourselves to bits?
This principle that people always need to be in control of the future and we don't want an accidental or intentional handover to AI, I think is going to imply something about what happens when AI starts moving faster than society can adapt.
In this episode, Ben Horowitz and I sit down with OpenAI's Sam Altman at a moment when AI models are making scientific and mathematical breakthroughs faster than almost anyone expected.
Sam explains why he thinks we're on the eve of the singularity, why the mismatch between machine time and people time worries him, and why even as a self-described accelerationist, he now believes there may need to be limits on how quickly AI advances.
We also get into cryptography, recursive self-improvement, swarms of thousands of agents, robotics, and why Sam thinks what comes next may feel more like a renaissance than an industrial revolution.
Sam, welcome back to the podcast.
Thank you.
So, OpenAI just joined seven other companies in calling for a faster shift to post-quantum encryption.
Why now?
And what do you want people to take away from that statement?
Other than like panic and jump out the window, not that's what I was going to do, not panic and jump out the window.
Clearly, the models have been getting better at math very rapidly, and I expect that to continue.
And I expect lots of models around the world to get very good at math, and I expect models that are very good at math to find serious flaws in current cryptographic systems.
I don't know of an impending immediate crisis, I don't know of something where it's like the whole world needs to jump out the window or whatever, but I do think that this is going to be a hard move, and doing it starting now with urgency is great.
I also think people with very advanced AI mathematics models should be using those models with the working with the government to develop new forms of encryption that we think will be more robust for even longer.
That would be great.
And kind of what does it take to get all the big labs to do that?
Because this has kind of been an open question about okay, now we're talking about the singularity is here, and we're kind of moving into this world that we're not familiar with.
But how do we get there in an orderly way?
Like, how do we stop the big labs from cracking encryption until they give us some nice new protocols and algorithms to use?
Yeah, encryption is a little bit of a special case just because the government has such a strong interest here.
They do a lot of stuff.
So, we can maybe talk about encryption first and then the more general thing.
On encryption, I think the government is going to have strong opinions about where the work is done, how it's done.
And even when you're developing new algorithms, like part of the way you make those resistant is you still need to figure out like where attacks are, and those attacks can probably be applied to older algorithms in many ways, but it will require a new level of closeness in partnership between the government and the companies because the order that this happens and how this is rolled out and how the algorithms get verified and who sees what when.
I think this is the kind of decision that the government correctly has decided they get to make.
Yeah.
So cryptography is such a huge national security issue that I believe they're going to drive this one and they will sort of set the plan and the rules of engagement.
But this points to something much broader, which is how are we supposed to live through the singularity?
Yes.
Yes.
Not like literally, how do we stop disaster?
I mean, even if things go well, like how do we, what is our day-to-day life going to be like?
What is our experience going to be now that AI can do discovery at this incredible rate?
Even the current models are obviously capable of net new discovery.
The upcoming generation of models, I think one of their defining things, characteristics is going to be that you can use these models with a ton of compute and a data loop of some sort to invent things that were just impossible to invent or discover before.
And this can be, you know, small things.
This can be making amazing new video games or medium things like designing a new chip or writing new kernels.
And then this can be very big things like maybe space elevators or nanobots or some other sci-fi sounding thing is all of a sudden possible.
And maybe the order will probably be very unpredictable, but the trend seems certain at this point.
Yeah, and the speed is the thing that's very new: in that, when we were relying on human intelligence, we could at least expect a pace.
And all these new technologies have an upside and a downside.
But how do you think about, okay, we're going to compress a thousand years of invention into a year or whatever that's going to be?
How do we, what is the process of adoption so that we don't blow ourselves to bits?
Before answering the question, you've touched on something that has really hit me recently, which is the strangest experiential part so far of living through the singularity is how weird time has gotten.
Yes.
Better word.
Like, I feel that much more than I feel any other single change to life from this so far.
Yeah, because history is no longer a guide.
Right.
Nothing that happened before actually is indicative of what's going to happen now.
It's the speed.
Time is so different.
In terms of how we do it, first of all, we started sharing the perplexity of our models so people have a sense for just how quickly these models are getting smarter.
And I think that is helpful, but it's mostly helpful in terms of trying to predict what, well, it's good to know how smart the models are getting.
As the models get much smarter than people, it's hard to have a strong intuition about what they'll be capable of doing and how quickly is it a thousand years or a hundred years or something else.
And the reason we've started talking about we may, I think we will, want a limit for society about how smart models can be relative to people is so that we can still understand what's happening and make good predictions about the future.
Things that are much, things that we can't fully understand may also be harder for us to control.
I don't think this has to be a forever limit because I think people will get smarter, either in the obvious ways of the machines can explain things better to us and we're incredible at understanding things, or we'll make great biological discoveries or neural interfaces or whatever.
So I think it's not a fixed cap forever, but this delta does seem important.
And in a world where space probes are launching and who knows what other crazy things are happening, this principle that people always need to be in control of the future and we don't want an accidental or intentional handover to AI, I think is going to imply something about a sort of common limit for AI as we get smarter.
Do you see open source as a check against this potential concentration of power?
Anything about the role of open source?
Yeah, so kind of the two principles I would say really matter are people staying control of the future firmly and that power does not get too concentrated in a single model or company or person.
In some sense, like both of these are about not letting power get too imbalanced, either between people in AI or people in one company.
So I think you want the spirit of pluralism and the magic of society operating with like a roughly understandable power balance and all the good things that have come from that to continue.
I think that looks like multiple frontier companies.
I think that open source is a part of that.
But I think kind of like more than anything, it's going to say something about who gets access to compute and models and how we agree that we're not just going to have a single entity, an AI or a company making all the decisions.
Yeah.
I'm curious what you think about Drake Ash just released a proposal yesterday asking for the labs to release their models to the public before they're training on them for RSI.
And more broadly, I'm just curious what you're hoping for from a policy perspective that could help achieve the goals that you just laid out.
I'm not sure about this method.
I certainly agree with the goal.
The reason that we publish our perplexity numbers was to try to get people to wake up to what's happening here.
And I think more than that, it's the kind of, it's going to feel like the scientific advancements week by week, month by month, where people will really feel that.
And then, in terms of the RSI dangers, having people use the models and kind of test them and see what they're capable of would help.
I am a natural-born tech accelerationist.
So, this is not an easy position for me to take.
Saying we don't want it to go as fast as possible or we want some cap and we don't want to go beyond it.
That is a regretful conclusion for me.
But I much more care about like people continuing to thrive and be in control of the future.
And I don't know what you guys think, but my confidence interval on we push the button on full RSI and nothing goes wrong for people is not super high.
And so I think we are going to need common limits about how fast and how far that is allowed to go.
That seems more important to me than just saying like everybody gets to use the models before we use them for automated research, but I'm open-minded here to a better idea.
Yeah, no, it's interesting.
I've been thinking about this a lot lately because we are also natural accelerationists, but this time thing is different.
So if you think back, every technology starting with fire had an upside and a downside.
But because we had time on our side, we could mitigate the downside and make the best use of it every time.
And now we don't.
And so that's it, is a new world.
And would you like things to move more slowly than they are, or are about to move at least?
Well, I mean, I am a little worried about how fast they're moving.
And particularly because, well, even with, I think the kind of encryption thing is a little bit of a canary in the coal mine on it in that it's going so far.
Like, given time, it's fine.
Like, let's get to better encryption algorithms.
Let's be able to deal with quantum.
Let's be able, let's get right.
Currently, encryption is based on like the limits of human intelligence.
So, like, we didn't prove these work.
We just haven't figured out how to crack them.
Like, that's kind of the state of the art.
And so, getting to something that's actually mathematically strong would be like much better or provably strong.
But if we, you know, first wreck the current system and don't have time to put the new system in place, that seems bad.
And I just wonder if there are many such cases.
Yeah.
I think that issue of time compression and the machines get to work at machine time and people still have to work at people time.
Yeah.
And the mismatch there feels tricky across a lot of dimensions.
A handful of times in the last couple of decades, a small handful, I've come to ask you for advice about some difficult strategic or management thing.
If I can do it one more, if you were me, how would you make the decision?
And what would you want to see before saying, okay, we can pursue RSI now?
So I think that's a good question.
I had this conversation with Demis, who, you know, he was saying we kind of, you know, invented that idea and then we backed off of it because there was so much good stuff you could get without going down that path.
That, like, why go down that path now?
Which a little bit surprised me because, you know, he's obviously been a huge, he's been the accelerationist in some ways of the whole field.
But it kind of definitely made me think, and his thing is, you know, which you've said as well, is like, first we'll solve intelligence and then like we can solve everything else using intelligence.
And that's a great, I think that's a great way to think about it.
Kind of pushing intelligence way, way further before we've solved the current set of things with the current intelligence does increasingly seems a little worrisome to me.
I would just say so.
But the challenge is like you can't just stop.
Right.
It would have to be you and Anthropic and all the labs all around the world, I would guess.
And so how do you think about like that's that's the tricky bit.
So I guess a couple weeks ago, we put out this proposal.
Well, we started, we shared our perplexity metrics.
We talked about why that's good.
Earlier this week, we put out something saying that a perplexity cap gated, you know, relative to safety concerns, then also these questions about the sort of human AI differential, we think makes sense.
We are now talking about that with other labs.
We're also working on formulating a more specific proposal.
I kind of think this is something, you know, there have been many floated proposals, and this won't be the only thing that works.
I mean, you'll also, there are a lot of other accidents that can happen with human-level intelligence.
They're very bad, and you'll need people to be responsible in other ways.
But on this one, of like the like the whole thing we're doing here, I am reasonably optimistic that we can get to agreement.
I think a lot of people feel the thing you're saying here.
Yeah, I think that would be good.
And I also think like one of the things that's been difficult in the conversation is a lot of the panic predictions have been kind of off the track of what's happening.
So, like the like the common person is most worried about sentience and like the AI having a will, but the AI doesn't have to have a will of its own to have like some person take the super intelligent thing and have it do something really fucking stupid.
Yes, I think the public discourse has mostly been too sci-fi and not enough boring.
Yeah, and the boring stuff is actually much more real damage.
Yeah, yeah, and very, very serious right now.
Well, that would, I mean, like, I think if I think we could get that one thing done, people should feel a lot.
I would feel a lot better.
Yeah.
No, I think so.
Because, and then, you know, to roadmap it, and it's also like the order of events.
It's like, okay, what are we researching?
Are we researching like cryptography is such a beautiful example in a way?
I mean, in a way, it's an edge case, but in a way, like, if we all agreed we're going to build something more secure and then we're going to research cracking stuff, that would be way better.
And I think there's probably many such cases like that.
I think there are, but like to make something really secure, you also need to know what breaks and what to avoid.
So they like run together.
Yes.
Yes, you do have to try and crack all the stuff to know if it's secure.
Although, I mean, not all of it, like if you have like, you're like, hey, we know that, you know, we don't want to depend on this whole class of ideas.
So we're only going to go look for things that are completely new.
And we don't have to worry about cracking those because we're not going to do them anyway.
Yeah, like a little, it's not, it's not a perfect overlap.
Yeah, but it's kind of like, are you going like, can you, super intelligent model, can you build a protocol that you can prove is not crackable with computers or quantum computers?
And maybe it can't, but like it, it would be really nice if we could get some results around that first.
Yeah.
One of the things that we are feeling playing with the latest internal models is that our intuitions about what is possible or not possible for these models to do is just kind of wrong.
So I would have said a year ago, like, no, no computer is going to prove to you that a thing cannot be cracked with any kind of computation.
Yeah.
And now I'm just like, on all these things, I'm sort of agnostic.
Yeah, yeah, yeah.
Because who would have thought?
I mean, like, as far as humans were concerned, cryptography is pretty strong.
If we take math as the example of maybe where we had the most progress this year, already, people have been like, well, of course, the models were going to do this.
But find like one expert in AI or math, either one, that thought the models were going to do this by the end of this year.
Nope.
Yeah.
Well, I mean, talking to math professors, they definitely didn't think this was that they couldn't make breakthroughs, they had no creativity.
Yeah, yep, yeah.
Well, and it's kind of a because it's a different kind of intelligence, like no human was going to write a 250,000-page proof.
Yes, like that was never, ever, ever, ever going to happen.
There are a lot of these categories, you know, like watching these like 10 plus million lines of lean formal verifications that the machines can just spit out in a few hours or whatever.
Right.
It's like, there is just a different, a different thing here.
Yeah.
Yeah.
Well, elegance.
I mean, the big striking thing to me for me is like any human solution on math had to be elegant.
And for machines, that's not a thing.
Our math guys, you know, we have a couple of math professors here are so excited about the applied math part of it.
Because, okay, oh, then now these things are proved.
What can we do with them?
Is open up bigger than, you know, we haven't had theoretical math breakthroughs that were important in a very, very, you know, and really in decades in a way.
So like all the sun, the field is wide open again.
Yeah.
So I think that's, that's been super positive.
Our entire online society potentially at risk that that's not as fun.
So, if this was the year of math breakthroughs, do you think next year, you know, biology, medicine, science, what could that look like in a world?
Yeah, I would expect big progress there.
Like, how much slower will it be when we have to have a physical data loop?
I don't have a strong intuition on.
I think I've heard experts in these fields give wildly different predictions for how much more progress AI can make than people with limited amounts of data.
So, we'll see.
I think a promising thing is as I watch the, it's amazing what's happening to AI and startups in general, but particularly what's happening for startups that are trying to do difficult things that require scientific progress that just were like they never would have taken it on and now they can.
They seem pretty optimistic about applying these same techniques to like most of science.
Yeah.
No, I mean, that's that's going to be so amazing.
Like, who knows what's possible?
Maybe time travel.
I, someone at Open AI recently said, I think we're going to find out that most things that are not prevented by the laws of physics are possible.
Yeah.
And also, the laws of physics might be much more expensive than we thought.
So, there might be a lot, lot of stuff possible.
Yeah.
Wow.
I mean, it's extremely exciting.
I've been reading a lot about the Industrial Revolution because it's kind of the best analogy in terms of what's going to happen with humans.
And it's, and, you know, they had the same political issues that we have, like almost identical.
But one of the things that's really interesting is the way they lived then, kind of pre-Industrial Revolution, was much, much rougher than I think we give it credit for.
Like, first of all, you know, we know, oh, yeah, the average lifespan was whatever, 35 years old.
But what does that mean?
It means that everybody, no matter how rich or successful you are, like half your family is going to die.
And then, um, you know, I was reading about JP Morgan's first wife, and she gets very, very sick, and they prescribe her dark beer and then she dies.
And it's like, wow, that's like hard living.
Like, we're so much better off now.
And I feel like people are going to look back at us and go, you know, provided we all survive.
You guys died of cancer.
That's ridiculous.
That's insane.
First of all, I would read some, I would suggest to read something about the Renaissance as well.
I think this is going to feel more like the Renaissance than the Industrial Revolution.
Sorry, more about that.
At least if things go well.
Well, I think the Industrial Revolution was more a reorganizing of society than a technological breakthroughs.
There was a lot of science.
I mean, it was a reorganizing society, a lot of scientific progress, a lot of sort of new knowledge, a people that were bringing together old ideas and new ones in new ways, explosions of creativity and new directions in many fields all at once.
Yeah.
It and kind of like what people felt capable of and what we understood by the end of that and how much the world changed, but in a direction where it was very much like I think a lot of people who lived through Industrial Revolution found it, you know, interesting and strange and terrifying and were very happy to have the material abundance and quality of life improvements you talked about.
Yeah.
But maybe their day-to-day and like working in the factory in the kind of crazy shift, doing like the mindless thing felt less human, not more.
But we're going to have some of that shifting here too.
I mean, so I really agree with you that we've gotten so specialized.
The Industrial Revolution massively specialized us.
And now with AI, everybody can do everything.
So everybody's a Renaissance person, which is amazing.
But like people who are like, say, my age, reorienting to that new thing, I think it's going to be a little bit like coming off the farm and working at Ford.
Not that farm work was easy, like seven days a week, 12 hours a day.
I was going to make a comment about that.
I don't think working on the farm was easy.
I don't think working in the, I don't think working in the factory was easy.
I don't think modern life is easy.
I don't think life is meant to be easy.
I don't think like people are most, I don't think most people are super happy if life is easy.
Yeah.
Yeah, that's true.
But I would, but I do think people want it to get better and to have like more option space and to be able to, you know, contribute at a higher and higher level.
And yes, I think retraining people is always hard.
I also think one thing that is different about this technology than other things is I have one of the great joys for me of watching people use AI for the first time is everybody can do it.
Like everybody, you know, you put like a kid that has never used AI before or like an 85-year-old who's never used AI before in front of ChatGPT and turn voice mode on.
They start doing like pretty amazing things.
So I think a lot of people really do do amazing things quickly, and that this is going to feel it's going to, it's going to feel easier for people to learn how to use and get value out of and create value with than any earlier technology.
Yes, already, already it is.
Yeah, no, it's, it's been amazing how many people have been able to create things with code.
I mean, just, you know, that kind of thing is, it has been shocking to me.
Like people who I know who would never, ever, ever, you know, in the old world been able to build applications and do things like that are doing it and like very excited about it.
I, yeah, I mean, my, my, my kind of rough picture is that AI is massively deflationary.
So society is going to get way richer.
Yeah.
Um, GDP may go down.
GDP may be a terrible metric, but the, the like effective quality of life of people is going to go up a lot.
Um, people will look back even in 20 or 30 years, to say nothing of two or 300 years from now, and they will not believe how bad we have it.
It'll be, it'll seem to them much worse than being prescribed dark beer.
Yeah.
They'll be like, wow, you had like, this, we cannot believe you lived this way.
Like, that is so horrible.
And I hope that's true.
Some more about like, what do you think your children will be will find hardest to believe that we accept it as normal in 2026?
I mean, it'll be from little things.
Like, you actually got colds and the flu.
Like, sometimes you just like, because you went locked yourself in the house?
Yeah.
And like, you know, you would go to a party and then you would just feel horrible for five days.
Like that was a, and, you know, it did a bunch of damage to your body.
That was like, that will feel unimaginable.
I think that stuff will just be over.
There will be none of that.
Um, to like, you know, you've spent a lot of your life doing stuff that you didn't find fulfilling, and you had to just do it, and you had to like do these things you didn't want to do.
And, you know, it was not like the good kind of struggle, it was just like dumb, and it was toil.
And you were like, you know, probably people that sit, you know, commuting an hour and a half each way every day.
Like, that's probably not the good kind of struggle.
And that will seem crazy to people that we did stuff like that.
And then there'd be a whole category of other things, which is that, like, you know, I really do believe people want to create and contribute.
But I also think when we talk about the value of work, it is easy to talk, forget how much most people don't love their jobs.
Yep.
And probably the majority.
Although people, I would say you have to counterbalance that and the thing you said earlier, which is even if you don't like your job, you like having a job better than not having a job.
I agree with that for sure.
But everybody has a job that they really like.
Yeah.
I really believe in that.
Even if you hate your job, you probably are somehow.
Yes.
Yeah.
I mean, this is.
But it would be better for everybody to like their job and really feel like they're kind of expanding their potential and contributing to society.
Oh, yeah, that would be amazing.
And by the way, you know, just getting mapped into something that they're good at and can make a contribution and would be a huge boom.
And it's even more about if AI can eventually do more things better than humans can, particularly around white-collar work, like, what do you think people will spend more time specializing in or being unique in and in ways that give them meaning?
I believe in not being too prescriptive here and that the kind of crazy creative spirit and dynamism is just going to blow our minds.
The general thing I would say is: if the only thing is, like, I am very confident that people really care about other people and value other people.
And so there are many cases where you really want a person and not a machine to do something for you.
There are many cases you value the person's taste and judgment that went into something.
There are many cases where you value the uniqueness or specialness or whatever that goes into that.
Like, I don't think the world wants to watch AI influencers, for example.
And, you know, I don't think like YouTubers are going to lose their job to AI versions of themselves.
Or basketball playing robots.
Exactly.
No interest, none.
But if the only jobs for people are sort of the things where we care about it being a person for care and companionship or entertainment or whatever, that would be sad to me.
I really hope, and this is like a, you know, it's somewhat of a question, but I really hope there are kind of the utility values still to create by people in some form.
Yeah.
And I think, I mean, it's so hard to imagine.
Like, if you think about, okay, I'm a farmer in 1880 and I've never traveled 20 miles from my house in my whole life.
How am I going to imagine like being a nightclub owner?
You know, like, it's just so ridiculously another world.
The second thing, besides the time compression and heavily related, that is weirdest to me about living through this period is the ability to see past a time horizon in the future has come in so much.
You know, like you can't see three years out.
Yeah.
He writes.
You know, it felt like for sex to be a futurist.
It felt like in 2000, you could have predicted 2020 very accurately.
It felt like in 2020, you could still predict 2025 pretty accurately.
And now I don't feel like I can make a super confident prediction about 2029.
Yeah.
Yeah.
That's when we get data center capacity again.
Interesting.
I think that's going to get better.
I think data center capacity is not.
I think the world has built a lot and gotten, I think that's going to ease.
I hope so.
Even still, post-midterms, it's still, it'll be figured out whether it's here or whether it's somewhere else.
I think so.
I mean, I've been wrong about many things in my life, but I think so.
Yeah.
Was there a moment where you became sort of super aware of our sire or sort of, you know, a transition where you'd be like, oh, you know, more sympathetic to the basing discussion, or was it just kind of incremental?
And, you know, we started our company almost 11 years ago.
And back then, this is what we were talking about.
So kind of had a long time to think about this.
It is still very strange to like feel it and have it be in front of you rather than the theoretical thing.
Yeah.
Yeah.
We're here.
It's upon us.
Yeah.
So quite, quite an amazing thing.
Talk about swarms.
And of course, it was one of the main reasons for a lot of the math breakthroughs.
What do you find so interesting about what we figured out regarding swarms?
What do you think goes next?
Do you think we'll see predictable scaling laws as it relates to it?
This idea of large teams of agents working on the same problem and kind of coordinating in a fairly decentralized way is, I think it is a fundamental new and additional vector of scaling laws.
And there's a bunch of interesting properties.
It has like a bunch of good alignment properties, maybe also.
But fundamentally, we can now put way more compute at a valuable problem and do it productively.
In fact, a chart that I've been wanting to make is in each year since 2020, what was the most amount of compute we could productively spend in dollars on any given problem?
And it has gone up unbelievably fast.
And we can solve way harder problems, but we can also now just put so much compute into one problem.
So it was amazing to see this for math.
You know, you could have a fleet of 10,000 agents coordinated, working together, and they can do something that you can't really imagine 10,000 people doing and coordinating without a leader, no ego in the way, full, like dispassionate willingness to abandon one idea for a more promising one or pick up another, no pride of authorship, just trying to solve the problem.
Yeah.
It seems like there's a very strong power law in terms of, you know, a small percentage of super users.
We have some other company who are getting so much value on it and spending so much.
And it seems like, well, billion, you know, Chp users, et cetera, it still isn't diffused through the enterprise, through the economy.
You know, I think Stripe is spending like 1%.
I think the average corporation is spending like 0.1%.
And the lab spending double-digit, you know, increasing on tokens.
Do you expect the power law to remain in that a lot of the business model is going to be driven by these sort of super-empowered builders?
Do you expect it to become more diffused?
I mean, I expect it kind of to increase a lot for everybody.
So, companies that aren't using it much are going to use it much more.
The companies that are using it for like the frontier of scientific discovery are going to use crazy more amounts.
I kind of think that we still are not being that creative in the scale of our ambition with what we can do with these models.
And until we see that happen, it's hard to know how power law-shaped it's going to be or not.
But one of the things I am most excited about is this like thousand years of science or 100 years of science in a year.
And that is going to require a huge amount of compute, I think.
So, in that sense, probably it stays power law-ish.
Going back to your discussion about how it's so hard to predict, the variance of predictions is so wide in the sense that Wall Street is pricing things as if it's like a collapse.
Yeah, it's over, just you know, decoding is diminished, you know, returns, and et cetera.
In San Francisco, we're talking about the eve of RSI and sort of, and then some people are saying, Hey, you know, the labs are going to be commodities and they can't finance these runs forever.
It's going to be equilibrium.
And others are saying, Hey, the labs are going to be the last companies left and everything else.
And so, the variance of these predictions is just so extreme.
I mean, there's, I think there's like some element of truth in everything you just said that I can point to.
I think the SF crowd is right that we are on the eve of the singularity.
And that there's a whole bunch of things one can say about that.
But one of the obvious ones is, you know, it's hard to continue to price things in the traditional way.
Like maybe, maybe existing chips are more valuable, or maybe they're less valuable because the super intelligence invents a better kind of compute substrate.
But I think like the thing I have the hardest time with is people who have both a very strong prediction that superintelligence arrives next year and can tell me exactly what's going to happen with the economy.
That feels like difficult.
These startups that are kind of the mega users of AI, you know, three founders and like a gigantic fleet of agents, I think there's something very interesting to study about the future shape of the economy by studying them.
And it's even a year ago, even the most AI-pilled startups weren't quite there.
And now some of them really are.
So I think this is like a, I think we could learn something more about what the shape of like companies looks might look like from them.
But all of, I think there's elements of truth in all of this.
Yeah, no, it is going to be.
And there's also kind of the short term and the slightly longer term.
There is no long term anymore, as far as I can tell, which is, you know, in the Industrial Revolution had these huge panic depressions because basically the same thing, the supply of debt ran out and then all the railroads went bankrupt and all that kind of thing happened.
But that didn't change the long term at all.
I have a question for you about short versus long term.
As an investor, I always said I want to hold stock for the longest period of time.
I love the illiquidity premium.
I think that works on my side.
I think that's great.
And now, if I were still investing, I would be like, I feel very uncomfortable about having my capital locked up for 10 years because I can't make these long-term predictions anymore.
So, how do you think about that?
Yeah, so yes, I think that's a good characterization of it.
So, the challenge is fields that are fields today that are extremely interesting and generate a ton of customers in cash do feel like they can disappear rather quickly.
I would say what's happened so far, though, is the entrepreneurs seem to recognize if they're one of those and kind of pull off.
The MA is way, way up, and they can pull off a merger and merge themselves into an entity that can get them, you know, kind of across the board.
And that's been the dynamic.
I mean, you know, there's and even, you know, when it's going away, like with the SaaS apocalypse, like there's a little bit longer runway than is perceived.
So I think in generally, like the investing returns and the exits and everything has been better over the last couple of years.
Who knows if that persists, but it's definitely different.
Like you're on to the right thing.
Like it used to be like, don't fucking tell you, if you have something good, do not sell it.
Yeah, no, no, no, no.
Like, the world's not going to change that fast where you're going to get obsoleted if you's your winning the market.
Like, you're going to, you're going to be there.
Now, well, it's kind of like, you know, do you know how many like robot models we saw?
And then all of a sudden, Astro, oh, Astro's better at robotics than all those guys.
That was a real surprise.
That was like, whoa.
Yeah.
Yeah.
Yeah.
I mean, that kind of gave us real pause.
Now, we hadn't done many of those.
We did world labs, which ended up, you know, selling to AMD.
But that was shocking.
Let's talk about that.
Do you think that, you know, or do you have an idea of what the ChatGPT moment for robotics could be?
Do you think we're getting closer to it?
What can you say about robotics?
Look, the Astro Robotics capability was a surprise.
The next model will be another surprise.
People have seen robots do crazy things like videos of, you know, these amazing boss handy make videos.
So one of the things that made the ChatGPT moment work was that people could actually interact with it and they trusted it was real and not some sort of like faked or very carefully tightly scripted demo.
I think the robotics demo that feels ChatGPT-like will be that somehow you can give a test to a robot and watch it happen.
It may not have to happen in person.
Maybe you can do it like over a live stream, but I think it's going to have to feel impressive and interactive and real because we've been kind of desensitized to robots dancing or whatever.
Yeah.
Yeah.
In terms of managing the psychology of it all, given the unpredictability of it, given the, you know, the, the, the panic that people are going to try to instill, and it seems like it's only going to be increasing.
We both worked with the same coach, Joe Hudson.
How do you think about it for yourself or for your company?
You know, Ben, of course, wrote the book on it, Hard Thing About Hard Things, but just sort of the managing the psychology around managing uncertainty, not panicking.
One thing is we try to sort of stay as reasonably pragmatic centrists.
Like, I think if you are on any of the extremes here, it's easy to go crazy or do some damage.
And also, if you oscillate too wildly, I think that's hard as well.
One of the people I'm closest to said at one point, like, hey, you know, you're, this is going well.
I've observed a lot of people working on AI companies.
The thing you need to succeed is you just need to not go crazy.
And most people that work on AI seem to go crazy.
Yeah.
So just don't do that one thing.
And I kind of laugh at the time.
But now, having like watched more AI companies and more of the industry, I think it's actually more important advice than it seems.
It's not like so easy to do because it is incredibly keep people from going crazy.
I think even the way that we talk about what we're doing and why and how we plan to adjust at different levels of capability, rather than just say, like, you know, this is gonna be the scariest thing in the world.
And so we have to either do X or do Y or some extreme thing.
I think even that's been helpful.
And then there's the macro version of that question, which is AI sentiment and something we talked about, all of us offline together.
U.S.
is uniquely low on AI sentiment relative to China and other countries.
If you have thoughts, why that might be, and more importantly, what can we do to help there?
I saw this chart.
I haven't verified that it's true at all, but it was basically on one axis, it was like how the wealth of a country, and on the other, it was where it was on the sort of like individualist versus collectivist axis.
And the richer you are and the more individualistic you are, the less you like AI as you like rank all the different countries.
And that struck me as interesting and believable.
Is it a perfect thing?
Because I sometimes think the US is a weird anomaly.
It was not a perfect correlation.
And again, it could have been like one of these random things where people just put many such cases right now.
But I think that people in the U.S.
feel like they have a lot to lose to AI.
Many people feel like they have to, relative to people in maybe poorer countries where they have much more to gain.
Right.
If you don't have freedom and you don't have wealth, then AI probably sounds very good.
Yeah.
Even if you're like, hey, I can't afford access to any medical care whatsoever.
Yeah.
I'll take it.
Like, that sounds good.
I think there's like a lot of.
By the way, that's most countries.
You know, one of the things we work a lot with Mexico, and they spend 2.5% of GDP on healthcare, and their GDP is a quarter of ours.
And so they're like 1/40th the spend that we do.
So, they have universal healthcare, which we would consider no healthcare, right?
Uh, and right, you know, they're they're working on an AI doctor now, yeah.
Um, and that's like a miracle, it's it totally is a miracle.
I, yeah, another version of this for the U.S.
is I think the fundamental sales pitch from the AI industry has been something like: we will give you material wealth in exchange for your freedom and agency and ability to author the future.
American people are already pretty rich on the whole, but they really love their freedom and their ability to self-determine the future.
And so, when the implication from the AI companies is anything like you can be a happy pet, that sounds horrible to me.
I think that sounds horrible to most Americans.
I think this is unbelievably unmessaging.
Well, in a bad direction, I think.
I was gonna say, not just messaging, it is a bad direction to push things in.
So, I think the more that we can show people a world where people will be able to use all the AI they need to go actually contribute and create value and like live in a positive sum society, but one where people are able to still push it in big directions with their own work.
I hope, I like to think that that would make people feel better about it.
Yeah, I think it's a good place to wrap.
Thank you.
Thank you.
Thanks for listening to this episode of the A16TZ podcast.
If you liked this episode, be sure to like, comment, subscribe, leave us a rating or a review, and share it with your friends and family.
For more episodes, go to YouTube, Apple Podcasts, and Spotify.
Follow us on X at A16Z, and subscribe to our substack at a16z.substack.com.
Thanks again for listening, and I'll see you in the next episode.
As a reminder, the content here is for informational purposes only.
should not be taken as legal business, tax, or investment advice, or be used to evaluate any investment or security, and is not directed at any investors or potential investors in any A16Z fund.
Please note that A16Z and its affiliates may also maintain investments in the companies discussed in this podcast.
For more details, including a link to our investments, please see a16z.com forward slash disclosures.
