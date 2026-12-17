---
record_id: "podcast:3b53c3d7-bd41-4c23-91fc-e2bfbb7d2cb1"
episode_id: 3b53c3d7-bd41-4c23-91fc-e2bfbb7d2cb1
title: "OpenAI's GPT-6.3 Astra: The Model That Works for a Full Day at 1/10th the Cost | EP #322"
podcast_title: Moonshots with Peter Diamandis
url: "https://pocketcasts.com/podcast/moonshots-with-peter-diamandis/82a3e000-26f8-013b-ef5a-0acc26574db2/openais-gpt-63-astra-the-model-that-works-for-a-full-day-at-110th-the-cost-ep-322/3b53c3d7-bd41-4c23-91fc-e2bfbb7d2cb1"
audio_url: "https://pocketcasts.com/podcast/moonshots-with-peter-diamandis/82a3e000-26f8-013b-ef5a-0acc26574db2/openais-gpt-63-astra-the-model-that-works-for-a-full-day-at-110th-the-cost-ep-322/3b53c3d7-bd41-4c23-91fc-e2bfbb7d2cb1"
feed_guid: null
feed_url: "https://feeds.megaphone.fm/DVVTS2890392624"
published_at: null
published_local_date: null
played_date: 2026-12-15
played_at: "2026-12-15T12:00:00Z"
play_count: 1
duration_seconds: 4380
source: pocketcasts-history-browser
played_label: December 15
history_order: 2
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 2a26abbf1fb6b98e6a28dbea918c9be13891ebcf3c42ce82dc151a01b35ebba3
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, geopolitics, primary-source-video, "system:cognitive"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

The episode opens with the G20 summit in Miami, where 35 countries including Xi, Modi, Macron, UK's Andy Burnham, Putin (arriving via the "College of Community"), and Canada's Carney are meeting with AI safety as the "elephant in the room" after leaders heard from Sam Altman, Dario Amodei, and Sundar Pichai. Salim Ismail — attending alongside the Lazaritas data center in his home region, recently filled with chips by Michael Dell — argues for "accelerating institutional decentralization" to match decentralized defensive co-scaling, since 18th-century institutions can't govern 21st-century technology and nation-states will break anyway because "intelligence doesn't respect borders." Peter Diamandis warns that over-regulation could set AI back 50–100 years, the way nuclear energy was set back post-WWII; Iman/Imad Mustak urges separating everyday "Chef AI" (which every citizen should master) from frontier "Cook AI" (where biologics-style misuse must be blocked, plus data standards for training inputs); Dave Blundin floats a US trade of mandatory logging of every AI activation in exchange for access plus 10% of US compute flows, predicting a two-tier world where nations accept logging and then run open-weight models locally anyway. The panel notes Anthropic and SpaceX each now have more employee-equivalents than the entire employed US population, reframing Matthew Iglesias's "One Billion Americans" as a trillion-person US and China, and predicts AI agents negotiating G20 terms within ~six months, citing a study finding a non-trivial share of recent US federal court rulings were AI-generated. The bulk of the second half targets Apple: new CEO John Turnas's "we build products, not technology for technology's sake / Siri AI" framing draws criticism (Dave: "leveraging AI" is a red flag; Peter: Apple's trust brand makes it the natural owner of trustworthy AI, "Steve Jobs is rolling in his grave"; Salim invokes John Scully's 1987 Knowledge Navigator concept and Apple's unused TSMC transistor budget), while Alex counters that Apple is well positioned — its MPU runs a Qwen 4 model at 20 tokens/sec on ~3 watts, and within a year could run frontier-class models on-device in home meshes (citing EXO Labs' work with Apple and NVIDIA, Liquid models on a three-year-old iPhone). Concerns raised: the App Store's 30%-margin revenue is ~7% of total and structurally exposed, Apple's robotics plan amounts to "a Pixar lamp out of HomePod devices" while humanoid robots ship, no one has built a true home intelligence hub, and an anecdote about Apple dismissing Stable Diffusion at launch ("we're a consumer company"). The main event: OpenAI's GPT-6.3 Astra, released Friday, 24 days after GPT-6.2, with Altman's "please forgive us for our last model… the team really cooked." Three advances — direct perception of motion and sound, a persistent mode that works one problem for hours up to a full day, and pricing at roughly 1/11th of Anthropic's Fable 5.2 at equal-or-better quality. Alex says Astra dominates the price/performance optimal frontier, beating Chinese models at the low end and all but Fable 5.2 Max at the high end, though OpenAI still hasn't published GDPval results for it; Iman reports ~50K in usage in two days, an "internal world model of reality," better graphics from writing assembler/shaders than from fetching assets, and the first LLM that produces genuinely good music by building whole symphonies from a single tone; one-prompt WebAssembly/three.js games with baked lighting imply "nobody's going to need a game engine anymore," extending to electromechanical and PCB design.

For you, the practical takeaways: (1) re-run your model selection against the new price/performance frontier — long-horizon agentic work (hours-to-a-day single-problem persistence) and any task needing motion/audio perception should be re-benchmarked on GPT-6.3 Astra rather than assumed to need a premium model, while noting the open questions the panel flagged: no published GDPval score for Astra, and Fable 5.2 Max still holding the very high end of Anthropic's blended benchmark suite. (2) Concrete research leads to test yourself: persistent/open-ended search mode for multi-hour autonomous tasks; procedural-plus-raster video generation (Peter's benchmark of "what Boston looks like in 10 years"); one-prompt WebAssembly games via three.js with custom shaders and baked lighting; audio generation that derives full compositions from one seed tone; and the claim that low-level code (assembler/shaders) outperforms asset-fetching for graphics — a counterintuitive prompting pattern worth verifying. (3) On-device/local AI is the sleeper decision: Qwen 4 at 20 tokens/sec on ~3 watts, Liquid-class models on old iPhones, and EXO Labs-style home meshes suggest privacy-preserving, offline voice agents are near-term — relevant if you handle sensitive data or want to reduce per-call API spend. (4) Business/strategy actions: if you run or invest in a company, the panel's advice is to have an explicit strategy and an open conversation with each major lab (OpenAI, Anthropic, Google, SpaceX/xAI) because their "employee-equivalent" scale now exceeds the entire US workforce; expect the "real economy" market caps to realign toward compute footprint, with robotics as the bridge. (5) Follow-up questions worth tracking: whether OpenAI publishes GDPval for Astra and at what price point the frontier war truly bottomed out; whether Apple ships open-weight model hosting or a home hub (its ~7%-of-revenue App Store margin is the thing it would have to cannibalize); whether Apple pursues a real humanoid/home-robot strategy; and whether the G20 actually adopts any logging-for-access compute-allocation framework, which would shape both EU access to US models and the open-weight workaround. (Note: the supplied transcript cuts off mid-discussion of procedural generation applied to electromechanical/PCB design, so later segments — including the episode's title claim of "1/10th the cost" and any health-adjacent or safety discussion — aren't covered here.)

## Transcript

Is sound check okay?
Is everybody good?
Yeah, everybody's spectacular, not just good.
Spectacular.
All we have to do is better than last time.
It's a very every time.
It's like the challenge.
And, you know, the world does not sleep.
It doesn't rest.
It's a crazy week.
So, you know.
Yeah, neither do we.
And for God's sake.
So, Salim, you're heading to Miami, but the rest of the world is there already.
You know, the G20 is going on.
And the elephant in the room there is AI safety.
There are 35 countries attending.
I got President Xi, got India's Modi, France's Macron, UK's Andy Burnham, Putin coming in via the College of Community.
Carney will be there.
Carney is your man.
I didn't know you guys were buds.
I've met him once, had a bit of a chat with him.
The Lazaritas data center in your home stomping ground is now populated with chips thanks to Michael Dell.
I don't know if that's public information, but impossible to get those now.
Michael Dell has magic abilities.
No one says that.
They're all public, clearly.
That's the other challenge for you, Salim.
So you end up best friends with Antonio and Gavin, and by extension, Chase Lockmiller, and then end up best friends with Lazaritas up in your home stomping ground.
You are next a data center kingpin maker.
I see.
Okay, I'll take that as homework, but I prefer you guys as my best friends.
Okay, I believe you trumped in a heartbeat.
By the way, our names may be.
My son, Milan, is going to the G20 tomorrow.
He is.
I'll be there Wednesday and Thursday.
I'll wave back.
He's representing a school, and he's like, Dad, I'm totally trumping you.
Unintended.
So, you know, on Sunday, all of the leaders were, you know, hearing from Altman and Dario and Sundar.
And, you know, the shout-out was apparently offer solutions, not acceleration.
So here's my question.
You know, if you had five minutes with the G20, what would you tell them?
What would you say needs to happen with AI?
I'm curious.
I think they're reeling at this point.
Celine, what would you say if you're going in your son's stead and you had a chance to address the G20?
Well, I think you've heard my trope on this.
I mean, this is like the obvious answer here is we need to accelerate institutional decentralization to be able to match the decentralized defensive co-scaling.
The idea that we're trying to monitor and govern a 21st century, 22nd century acceleration speed technology with 18th century institutions is beyond absurd.
If we can't figure that out, we've got existential threat.
Certainly the good news around all this, if they fail to do it, is they're just going to break the nation state over time because intelligence doesn't respect borders.
So it's just going to cut across things.
We're going to have to figure it out.
So I would try and tell them that.
We've tried over the years, Peter, you and I talking to heads of state.
They're so stuck in the machinery of their current structures, re-election cycles, the metabolism of election cycles, they literally can't see the wood for the trees as far as I can see.
The comment that we'll talk about later from J.D.
Vance, I think, is indicative of that.
Alex, my guess is you're going to tell them, step aside, let SI run your country instead.
Well, maybe I would say resist the inevitable urge to over-regulate that has the real risk of setting the world back by 50 to 100 years.
We don't need or want a repeat of what happened with nuclear energy in the post-World War II era.
I think it would be an utter disaster to set AI or superintelligence back by decades, and that is what will happen if we over-regulate.
And Iman, how about you?
I'd say really recognize the difference between everyday AI, like Cook AI and Chef AI, that needs to have all the frontier capability.
And make sure that every single one of your citizens has and understands how to use the everyday AI that can uplift them.
And look on how to revamp the organizations and institutions of your country so that they can be run more intelligently with this really baked in.
At the same time, on the frontier AI, really look at the end use on the negative side, such as biologics, et cetera, and how we can block that.
And then the stuff that actually goes inside it, have data standards for the ingredients that feed the AI, because maybe that will make a bit of a difference.
Yeah, I mean, I can't imagine that these guys aren't feeling like the U.S.
is doing this to them.
You know, the number of hacking incidents are growing and hitting Europe, and they're all coming out of the U.S.
labs.
It's not like it's their systems that are attacking them.
It's our systems.
Yeah.
Yeah, I would be telling them that if you, here's our logging standard, we want every AI activation to be logged, which I know feels like an invasion of privacy to your sensibilities.
But in return, we're going to give you access to AI.
And you'll call us back when you realize that your country can't prosper in any way without this access.
But you'll also agree that there's no way to do this securely and in a democratic way where everybody has access without the logging.
So I understand it's a pain, but everything has to be seen.
Here are the standards.
And in return, you get 10% of all U.S.
compute flows into your But you're going to get a two-stage, a two-tier outcome from that because you're going to get people saying yes out one hand and running open weight models at a local level to do what they want anyway.
Well, in the clause, you either take the free bribe or don't, but if you take the free bribe, you have to log those two.
I mean, it's the way the U.S.
usually enforces some kind of global standards.
You do it with economic benefit as opposed to doing it with the big stick.
Usually you do both, actually.
It's bigger than I think it's bigger than just cybersecurity, though.
I think we're effectively radically increasing the population of the United States.
Do you guys remember?
I think this was around 2020, Matthew Iglesias' book, One Billion Americans, arguing that America should attempt to polish it or let's say radically enhance its economic stature for the 21st century with a population of a billion, however achieved.
We're going to shoot to a trillion Americans, and that's going to be through superintelligence.
What does the G20 look like in a world where the U.S.
and China have an effective population of a trillion people each, and the rest of the world is stuck more or less with their current human population?
It looks thoroughly distorted by comparison to what you see today.
Yeah.
I don't know if you saw that thing I just stuck in our WhatsApp channel.
But cool little stat this month.
Anthropic and SpaceX both now have more employees than the United States' entire employed population.
It just crossed.
If they've turned on their Vera Rubens, which I think they have, or they soon will.
Employee equivalents, you mean?
Yeah, employee equivalents of the entire working population of the United States.
I wonder if you can.
You can expect the productive outcome or output of Anthropic and SpaceX to be bigger than the rest of the United States human population combined this coming month.
They call it the singularity for a reason.
But you came up in our partner meeting, our venture partner meeting earlier today, because a lot of these portfolio companies that we've got, if you don't have a strategy for interacting with SpaceX, OpenAI, Google, who did I miss?
Anthropic.
Listing the hyperscalers.
Sorry, Anthropic, yes, the one I use all day.
If you don't have a strategy for interacting with them, they're bigger than the United States and in output and in productive workforce and accelerating to being about 5x the size of the United States by the end of next year.
How can you not interact with that?
Who are you interacting with if not them?
And so I tried to get that word out through the partners to talk to every portfolio company, make sure they have a conversation going with the labs and a strategy with the labs.
Well, so this is not investment advice, but I think what you're gesturing at, Dave, is the so-called real economy does not yet align fully proportionately with the compute economy.
You're pointing out that a number of hyperscalers, power law style, largely are dominating America's compute footprint.
But if you look at the so-called real economy, if you look at market caps, yes, Magna, Mopsta dominate, but still they don't completely dominate.
And I think, again, not investment advice, not financial advice, caveat, caveat, caveat.
But I think over the next few years, we're going to see a realignment between compute footprint, to your point, and then the real economic footprint.
And robotics is probably the bridge.
Absolutely right.
And the danger is that it's not easy to see.
If a country emerged out of the Atlantic Ocean somewhere and it had a billion coders on it, you would notice, right?
There's a billion people there coding away.
There'd be pictures and videos.
That's exactly what's actually happening.
But because you can't see it every day, you sort of don't remap your life to the new reality.
And that's the danger, is that it's just not right in your face.
Well, our podcast will make it right in your face.
That's what we're doing right now.
Yeah, we're all talking about it.
The country of geniuses in a data center, we talk about them here every day.
Yeah, we do.
I wonder how long it is before the G20 has AI agents negotiating everything before the humans show up, right?
Where the agents go to work, they set up the policies, the trade negotiations, the agreements, and they come back with proposals, and the humans are there to take photographs and just rubber stamp what the agents agree to.
Alex, what's your guys's?
I'm sure they're doing that already.
You saw this study, Peter.
I don't think we talked about it on the pod, but the study looking at federal court rulings, finding that a non-trivial percentage now in the past year of U.S.
federal court rulings were AI-generated.
You know that some fraction of whatever is going on diplomatically at G20 is human meat puppetry with AI pulling the strings.
Well, the AIs are briefing the negotiation teams, but the AIs haven't interacted with the Chinese AIs and the Russian AIs to try and negotiate the terms in advance.
I'm just wondering when that level of interactivity occurs.
Six months?
Six months.
All right.
I mean, I think the biggest challenge here is your governments are talking about nationalizing the technology that's going to make nations irrelevant.
That I find an unbelievable irony.
I don't know if you guys saw this, but there was a video that came up.
I'm going to play it of John Turnas, the new CEO of Apple, on why Apple isn't working on AI.
So Apple's been like just devoid and absent on all of this.
Let's take a quick look at this video.
I'm super curious what you guys think about it.
I don't think we're taking on a passive role.
I think the way we think about it, we've always thought about it, is we build products, right?
And what we want to do is we want to take technology and use it to build features and products that people love.
We don't want to ship technology for technology's sake.
And so our approach to AI has been just that.
It's how are we leveraging AI to build really amazing features and experiences for people and doing it in a way that is true to Apple, which is, you know, we're protecting people's privacy and security.
And so Siri AI is our approach to that.
We're super excited about it.
I don't know how you can't be embarrassed by how Siri is right now, let alone excited about it.
Dave's an albatross.
Does Dave, any comments on Apple's sort of point of view?
They're just going full force on hardware, it sounds like.
And he in turn is a hardware guy.
Yeah, I mean, I think if you, anytime someone says they're leveraging AI, it's always a big red flag for me.
If you had a real AI strategy, it would be the centerpiece.
It wouldn't be leveraging AI to do other things.
It would be AI is clearly the dominant future.
What are you delivering?
But I think Apple, you know, the part about security and privacy is the centerpiece of Apple, and that's why people love and trust the brand.
There's never been a higher and better calling than there is in this moment to figure out how should every human being on the planet should be interacting with AI in a way that they feel like they can trust it.
If Apple doesn't figure that out for everybody, who's going to figure it out?
It's such a huge obligation.
I know it's a lot to throw on Turnus' shoulders, but that's Apple's purpose.
It's its brand, it's its mission.
Saying that we're going to design better hardware or we're a hardware company, like, come on.
Seriously, like, this is the age of super intelligence.
Like, nobody gives a rat's ass about a new iPhone feature or a better pair of AirPods.
Nobody.
And nobody ever will again.
So you've got to pivot now and pivot hard or just be irrelevant for all of you.
I mean, Steve Jobs is rolling in his grave.
I mean, he was so on the cutting edge always.
Any new technology coming out?
What can I build with it?
What kind of experience can I make for my users?
Well, you know, what they were famous for is they were typically late to technology, but early to the market that the technology could engender.
But now, to Dave's point, you've got to move just off hardware to the user experience.
And if they don't figure that out, they have a major problem.
Yeah, they were a user experience company, right?
With Growglass.
It's, I think, so ironic at multiple levels.
There's the software level.
I was thinking back, do you remember John Scully after Steve Jobs was tossed in, I think, 1987?
So almost 40 years ago at this point, released the Knowledge Navigator concept of what the future of Apple's UI would look like 40 years ago.
And we now have the technology to make Knowledge Navigator happen.
And it took John Scully, not even a jobs acolyte in that particular instance, to make this concept.
Apple could, at the software layer, be implementing Knowledge Navigator, and they haven't.
At the hardware layer, Apple still has quite a bit of transistor budget from TSMC.
What are they spending it on?
They talk up their private compute cloud, which is their closest analog aspirationally, I suppose, to competing with NVIDIA in the data center.
And then you have people buying up Mac Studios and Mac Minis for locally hosted AI, and you have reports regularly circulating that Apple's going to release some native app for self-hosting models.
Too little, too late.
Apple should have built in the very best open weight models into their OS years ago.
There's a not-invented hear syndrome.
I have old friends who were on the Siri team.
Apple has, I think, like a cultural blind spot when it comes to AI.
And no matter how many times they try to redefine Orwellian-style AI as Apple intelligence, it keeps not working.
They haven't internalized that software as cooked.
I'll give you my summary of this.
They have a very bad immune system because throughout their cultural history, they have a huge insistence on perfection where the environment is rewarding experimentation.
And that's a structural challenge.
And they divide their teams.
They divide.
I had friends of mine who are working at Apple and they could not speak at any public conference.
They signed NDAs.
They couldn't even speak to fellow Apple employees there.
I am curious, real quick, did Apple ever implement Gemini?
It was supposed to.
I mean, it still can't spell my name properly when I speak to Siri.
It drives me nuts.
The new Siri that has been rolled out over the past year or so, my understanding is, is largely Gemini-based.
Yeah, but I'm going to be the contrarian.
I think Apple is in a fantastic position.
And I think they have accidentally played this absolutely right.
The models weren't good enough.
Like last year, we were having our claws and they weren't good enough.
Now the models are good enough.
If you look at the Apple MPU, it can run a Quen 4 model at 20 tokens a second on the MPU with about three watts of electricity.
Now, will Apple use a Quen model?
No.
But in half a year, a year, they can have a whole suite of models that run frontier-level intelligence basically now in a home mesh because they have the hardware to do so.
Like even something like this, a three-year-old iPhone, because I don't need another one, will be able to run an amazing voice agent with something like a Liquid model, right?
It'll be able to...
Without being connected to Wi-Fi.
Without being connected to Wi-Fi.
And if Apple are going to succeed, they are the ones who are going to have to build Javis.
And Javis can be done with a frontier-level model today in a year on the edge on Apple Silicon in a mesh.
So there's a company I know well called EXO Labs that's been working with them and NVIDIA.
They build home meshes, for example, right?
Trademark infringement.
There you go.
It's a good name.
It's a good name.
But again, like that is the thing because you don't want to give a bad experience.
Are you the first to mobile phones?
No.
And was the iPhone 1 good enough?
No.
But now, how many people have an iPhone?
Was the Vision Pro good enough?
No.
Meta have gone ahead.
In a year, Apple will have amazing meta glasses and they'll be able to run AAA games on them.
Because again, we have to look at where the neural hardware is.
And who has the most hardware that can run a good enough model to give you a great experience in a year?
That's Apple.
But right now, it's still not quite good enough, the models.
I think the key question in my mind, so I certainly hope, Ahmad, that Apple is still capable of self-disruption.
I'm just not sure that they're willing to do it.
I think it's so disruptive to the app economy, to their service income.
If Apple says, you know what, this app paradigm, this conventional software paradigm, it's going out the window.
From here on, all user interactions, knowledge navigator style, are going to be dynamically generated.
I think it's so disruptive to their business.
Maybe they can self-disrupt.
I think Steve Jobs, if he were still leading Apple, would say, burn the ships.
We're starting over.
We're reconceiving all of our software, AI first.
I'm just, the question is, are they still willing to do that?
Yeah, I've got a story about that.
So I actually went to meet with Apple leadership when we launched Stable Diffusion.
So all the great and the good.
And they were like, what's this for?
And I was like, well, you know, you can use it in this way for work and other things.
And they were like, we're a consumer company.
I was like, what?
And they're like, we're a consumer company for consumers.
So they have that immune response.
But at the same time, they did do the App Store.
And what's going to come now is, as you said, software becomes demonetized.
But look at Apple's entire business.
What is it?
It's almost entirely hardware.
The software is a massive margin.
But I think what the next stage of Apple is going to be is hardware plus basically the metaverse opportunity.
Like, metaverse is a dirty word, and Meta's thrown loads of money at it.
But the reality is the holodeck and all the ability to create anything, we're literally seeing it in front of our eyes.
And again, they have the silicon backing to do that at massive scale.
Now, will they pursue that side?
I don't know.
But we know software margins are going to come down.
The hardware, though, they still have the chip supply.
They still have the things.
But they have to push now into glasses, into these other things, and into the home meshes.
Like, again, the best thing for them to have done was the Mac Studio as a home hub.
We don't have that.
In fact, nobody's built a home hub computer, right?
Like, we get these laptops with 128 gigs of RAM and studios and use them as a home hub, but no one's actually marketing it as your home intelligence.
Yeah, I think it keeps deciding.
Alex, just to your point, you know, I just looked at this.
Apple's revenue from their 30% margin in the App Store is about 7% of total revenue, and that will get disrupted.
I mean, you're not going to be buying something on the App Store.
You're going to have it coded up for you on the fly as you need it.
Well, something in your house you're going to talk to every day and trust.
And if that becomes your humanoid robot and not your Apple, they're toast.
I mean, so, like, where's their humanoid robot strategy?
I'm sure they must talk about it.
But, you know, like, you know, the whole strategy at Apple was to have the integrated set of devices so that you have a seamless experience across all of them.
Hence, car play.
You know, for example, you want to go in the car, you want the song to keep playing.
But, you know, that is a core part of Apple's overall strategy.
And Steve Jobs was about to conquer TV before he passed away.
They never quite got TV done without Steve there leading the way.
So now TV is all disjoint.
You know, you got 400 different apps on your TV that are over the top, plus your cable box, plus it's just a mess.
Steve would have cleaned all that up.
But then the next thing is the humanoid robot.
Whatever you're talking to as your trusted advisor inside your house, if that's not an Apple device, then Apple is toast.
To your point, Dave, I mean, it's been publicly reported that Apple's robotic strategy, now that the Apple car is long dead, is to build a Pixar lamp out of the home view devices.
I was laughing because of that.
It's hilarious.
Yeah.
Right.
So Apple is, this is Nero fiddling pick your idiom while Rome is bura.
Apple is building rotating Pixar lamp homeview devices while humanoid robots are marching out of factories.
I think it's completely tone-deaf.
And again, to your point, I certainly hope Apple is willing and able to self-disrupt.
But history, the innovator's dilemma, suggests Apple may be too old, fat, happy, lazy, and dependent on profit margins to be willing to self-disrupt such important revenue and profit streams.
So, Imod, maybe you're going to put that into your predictions for the predictions episode.
Apple will make a huge comeback.
There you go.
Maybe.
Can't give it away.
Yeah, all right.
Well, we'll wait.
So, Alex, before we jump into the actual show here, I spoke to one of your classmates yesterday, and he said in physics, he used to sit in the front row and were asking the most questions of anybody else in the class.
Is that true?
It's certainly not false.
There were one or two classes where, yeah, maybe I was a little bit notorious, put it that way.
Did you piss off your teachers by knowing more than they did?
You know what?
So, MIT has the MIT has the Henry Ford II Award, which is, I think it's still given to the senior with the highest GPA by the middle of their senior year.
By that measure, I came in first in my class at MIT.
And did I annoy a few teachers in the process?
Almost certainly.
Love it.
I love it.
I'm glad to know you were a super intelligent even back then.
Now, that's a moonshot, ladies and gentlemen.
This episode is brought to you by the Abundance Summit and Link Ventures.
All right, everybody, welcome to Moonshots, your number one podcast and all things AI during this hypersonic tsunami that we call the Singularity.
I'm here again with the Fabulous Five, AWG, our resident superintelligence, Dave Blunden, our guru of AI Investing, Salim Ismail, our warlord against linear thinking, and Imad Mustak, our genius solving economics and physics.
I'm Peter Diamandis, your host in Abundance Provocateur.
Our mission is always to keep you updated on what's going on, what just happened in the last couple of days, because it is incredible and keep you positive and optimistic during the Singularity.
Buckle up.
It's another extraordinary week.
We're going to kick it off.
This is an episode from Star Wars, OpenAI Strikes Back.
It's a big week for OpenAI.
On Friday, OpenAI released GPT 6.3 Astra, its new flagship, just 24 days after GPT 6.2, which to be honest, I don't think people liked it.
I think people actually disliked it.
I enjoyed Sam Altman's tweet.
He said, quote, GPT 6.3 Astra is here.
Please forgive us for our last model.
We are so back.
The team really cooked.
It made its own launch video, and I love it.
So what's new about 6.3?
Three things.
One, for the first time, Astra can directly perceive motion and sound.
Second, persistent mode.
It can work a single problem for hours, sometimes for as much as a day.
I've tested that.
It did incredible work over the course of six hours.
And price, 6.3 is the same or better than Fable 5.2, but it's coming at 1/11th the price.
So, you know, the hot take here is the Frontier War has moved to price.
Intelligence is becoming a commodity faster than anyone predicted.
I'm going to go to a chart and then Alex and Imod, I'd love you to sort of give us the basics on what you think about GPT-Astra.
It's astonishing.
So I've been using it quite a bit since it was released.
And if you just look at the benchmarks, GPT 6.3 Astra dominates the cost or call it the price versus performance optimal frontier.
Dominates.
It dominates over Chinese models at the low end, dominates over all but one Anthropic model settings, which is Fable 5.2 Max at the high end, which still holds the very high end of artificial analysis's blended suite of benchmarks.
Other than that, you look at the optimal frontier, it's all 6.3 Astra at various reasoning levels and settings.
And I think this is a testament to OpenAI, to sticking with it.
Yes, they have their IPO soon, probably reportedly first quarter 2027.
But going through all of these different forms of multimodal interaction, agentic interaction, obviously OpenAI, as opposed to Anthropic, I think, has a little bit more of a history of selectively cherry-picking which benchmarks they want to highlight.
For example, still waiting for OpenAI to publish GDP vals for GPT 6.3 Astra, even though GDP val at one point was like their signature eval.
Putting all of that aside, very impressive accomplishment.
In particular, understanding video.
So, as far as I can tell, OpenAI, in their mission to become Anthropic faster than Anthropic can become OpenAI, has deeply internalized the lesson that we've talked about on the pod in the past, which is video and image generation that's procedural versus raster basis.
You can now ask GPT 6.3 Astra to generate a movie, a high-quality movie.
It will just do it.
One of my first tests, this is one of my emerging personal benchmarks, is just asking it to generate a movie of what Boston will look like over the next 10 years as we go through this singularity.
And I asked Fable 5.2 to do it.
I asked 6.3 Astra to do it.
It is astonishing.
It will generate these really high-quality videos.
It understands how motion works.
It's able to weave together raster basis image generation with procedural generation.
You see that also in all these videos.
I don't know if we have some examples, but videos that are coming out of people just asking it to one-shot AAA class video games.
And it will just do it.
We do have one.
I'll share it in a moment.
But Iman, talk to me about your use here.
Is this something that you've baseline now?
I maybe used 50K in the last couple of days.
Oh my God, I gotta get going.
It's the best model ever.
And the base stats don't do it justice because of its persistence mode, which is an open-ended search type of mode.
So basically, in the last few days, we've managed to make a bunch of breakthroughs across a whole range of different things, particularly on the image graphic side.
And so you see that it has this understanding of how things work, and it's beyond anything we've ever seen on that.
Like it's got an internal world model of reality.
I think that's the best way to put it.
Such that if you tell it to fetch assets, it does much worse than if you say, write this entirely in assembler code.
That's when it does the best graphics.
Like it'll literally write shaders that can do entire movies and things like that.
And then the audio side is also just remarkable.
Like you can tell it to generate one tone and then figure out how to do entire songs from that one tone through physics-based procedural mechanisms.
And it will generate entire symphonies and more that are actually good for the first time.
Like this is the first model on LLMs that I think can do good music.
So it's just a remarkable model.
And I think that OpenAI are going to do incredibly well from this.
And video games are cooked.
Let's take a quick look at a game that Astro cooked up.
This is like a one-prompt game.
Take a look-see.
And actually, I played this game.
You can play that, it was implemented in WebAssembly, so you could play this game in your browser.
It is astonishing.
Yeah, so the way they kind of did this is they've got basically something called 3.js, but what it does is it literally writes like super complicated shaders and baked light into it.
So nobody's going to need a game engine anymore.
And then when you optimize this, like we've done, it's like you can run AAA games on anything.
That's kind of the headline.
And soon there'll be a line of game.
I do think it seems pretty clear that OpenAI, we, I mean, at this point, two to three years ago, it became pretty obvious to many that omnimodal was the future.
But my take is OpenAI following Anthropic's lead of training off of procedurally generated environments, the proverbial use Unreal to generate lots of post-training data, maybe even pre-training data at this point, is starting to pay dividends.
You can use these models like 6.3 Astronow, not just to design video games, totally agree, Peter, video game engineering is cooked, but also anything that looks like video games, like electromechanical design.
You want to design a physical product with electrical components, PCB components, mechanical components.
All of this is now sufficiently video game adjacent, maybe in part as a result of OpenAI consuming lots of examples.
And I'm sure Dave can probably tell a story or two about this as well.
Consuming all of these different video game adjacent modalities, electromechanical design in particular, it's now possible to just ask it to build an electromechanical device and it will do it.
Call out to the entrepreneurs.
What do you want to build?
Because you don't have to have your engineering degree anymore.
You don't have to go hire an engineering staff.
You've got the capability to do this.
Rocket engines, drones, robots, start building.
Dave?
Yeah, biggest change for me.
I moved over when it came out, and it is absolutely staggering how good it is.
But it also pulled me over to Codex.
You know, I kind of go back and forth between Cloud Code and Cursor, and Cursor is now Grokbuild and Codex.
And it worked better in Codex, significantly better, because the agents, you know, you don't need Skippy anymore all of a sudden.
You can describe any one of your agents to be there.
Sorry, Skippy.
Don't come after me.
Peter will keep you around just for old time's sake.
But you can declare any one of your agents to be the master and have it control the others.
It'll wake them up, it'll budget them, it'll ask them to connect to MCP servers all over the internet.
So the entire army is coordinated for the first time.
I've spent countless hours trying to make that work with my own infrastructure.
Now, out of the box, you can just use Astra 6.3 and just start playing, and the entire army will run.
And like you said, it'll run for days.
If you give it a good framework to work on, it'll be productive for days.
You can also ask any agent to wake up, you know, say set a timer for yourself and wake up every 15 minutes and check in on the other agents and make sure they're still working.
And so that replaces the whole orchestration kind of, you know, remember all of the lobsters we have around everywhere?
Yes.
You don't need those lobsters anymore.
You can have any one of your agents be the master coordinator with a wake-up call for itself.
Although those are new experiences, like they that literally never worked well for me prior to the last three days, and now it's just out of the box.
So it's really game-changing.
Dave and Salim, I think the key point here is the price point.
Coming in at 1/11th of Fable 5.2 is extraordinary.
So the question is: are they subsidizing this?
Are they just trying to gain market share and they're going to buy down the cost of the market?
Are they looping more than everyone else?
Yeah.
What does that mean, Alex, looping more?
Well, so the elephant in this particular room is that OpenAI, in an effort to leap ahead of Anthropic, this has been widely reported at this point, was one of the earliest Frontier Labs to adopt looped transformers, which is to say, basically stacking the inner layers of a transformer on top of each other with the weights tied, which in principle, we've talked a bit about this on the pod in the past, reduces interpretability.
So more thought is happening within the forward pass rather than in a chain of thought, but in principle, enables the model to think harder with a smaller memory footprint and with fewer flops.
And to the extent that's the case, everyone is adopting looped transformers.
It may be the beginning, looping may be the beginning of a new scaling law.
And many suspect that looping may be in part one of the, even though it's now everyone's adopting it, including Google reportedly, may have been one of their earliest levers for keeping themselves cost competitive.
Keep in mind also that Sam signed a deal with Cerebris, friend of the pod, Andrew Feldman, specifically to get more single-stream inference time speed, about 10x more than anyone else has because the Cerebris chips are just that fast.
And so they got an early head start on the impact of single stream speed, which is directly tied to the looping that Alex was just talking about.
If you can go faster within any given thread, you can loop more times.
We normally think about that as being outside the edges of the neural net, so run it, have it have a thought, go back to the front.
But they can now loop inside the layers in some way.
And also keep in mind at the front of the pod, these labs now have an effective software development workforce of 200 million software developers.
Yeah.
So your ability to innovate on things like looping, but also productize, like Codex to me, has always been kind of a clunky interface.
But now Greg Brockman has a lead with the core model.
I moved over to Codex.
If he can then extend the functionality of Codex with 200 million software engineers, in a matter of weeks, he could have an insanely great platform that then hooks people in for the long haul.
So a lot can change in the next two weeks.
Iman, one thing I noted was that hallucination was up on 6.3 to 64%, while Fable was at 59%.
Do we connect hallucination with its creativity?
I don't see that.
That seems a very high hallucination rate.
Maybe it's for some edge cases, but it could be that.
Like, again, this is a creative model.
Although it does have one bug, actually.
It likes bells a lot.
So if he tells it to be creative, it will put you by the sea and it will include bells in whatever you do.
So it's a known bug.
That was a name for a future model, wasn't it?
Bell.
Yeah, that with bells.
Maybe that's it.
Maybe that's why.
Everyone was like, you're Belle.
With one L.
One L.
One L.
One L.
But yeah, I mean, I think you would expect that because it can be more creative if you exclude the bells and the seaside and all that.
And I think, again, it's very interesting, though, because it's founder is actually a pleasant model.
Like, you know, we've talked about the unpleasantness of Opus 5, and 6.2 was a bit of an a-hole.
6.3, again, is a pleasant model that's very efficient.
And actually, just before we came on, they just done a live stream showing their 6.3 Sol doing live computer use like faster than the same.
We're going to show that in a moment.
A couple of videos are.
There we go.
We're right on top.
So yeah, I think it's a very pleasant model that is more creative.
And I think everyone's just trying to find this balance because 5.5 is nice.
Neon is nice.
This is nice.
And maybe this is positive for alignment.
We found that niceness level, right?
And that's good as well.
That's a benchmark.
How nice is the model?
How few goblins and raccoons and trolls and ogres and pigeons are there in the output, I think, is the benchmark.
How little it judges you?
The other hot take is persistence mode is partly the real story here, too, right?
This is no longer a chatbot.
This is an employee who works 24-7 and never goes home.
The context window is crazy.
But I want to go back to the cost thing.
I think this is a really big deal because now, certainly for enterprise and government use, the cost of intelligence is essentially now on a full downward trend.
And it's more important than the quality of the intelligence.
And added to that, Peter, with the context window being so big to what you're talking about, the persistent work it can do, it should go on for a long time.
And now you can really, you know, imagine that you have a cluster of these things all working together.
There's kind of not much they couldn't accomplish.
So the application areas are going to be crazy explosive.
Yeah, this is going to be the have and the have-nots, whoever uses this and who does not.
It might be worth dwelling for just 30 seconds on context, since on the one hand, I would argue effective context has never been larger.
We're seeing autonomy time horizons go through the roof and projections effectively asymptotic in the next year or two.
But at the same time, actual real horizons are stuck around a million or two million tokens and effectively larger contexts rather are being achieved through teamwork and through long-term memory storage.
And I think that's maybe something we don't talk about enough on the pod.
How is it we're effectively getting past this attention bottleneck of a million or so tokens, effectively achieving infinite context while still being saddled with order of magnitude a million tokens of context window?
We've solved it in the pilot that we ran by making humans above the loop, and every time they run into a decision fork, the human being gives guidance and they can keep going.
So that's artificially fixed it for the time being.
Teams, I mean, that's how humans solve it as well.
You have a human organization.
Here's Selim as your exponential org.
You have an organization of team members and then you have institutional memory.
And a person leaves the org or dies or whatever.
And you have institutional memory that passes context from one human member to another.
Exactly.
Now you can keep that institutional context without a key employee leaving.
And this is going to be a huge shift in how we organize our worlds.
Onboarding is going to become a heck of a lot easier.
A lot easier.
A couple other nuggets that are brand new experiences for me.
One of them is when the context does overflow, you get that dreaded compressing context note and historically compaction.
Yeah, it comes back lobotomized and you're like, where did my friend go?
This is terrible.
This actually, one, it comes back much more quickly than I've ever seen before.
And it comes back, you don't notice any difference.
You know, it's compacted the context in a much more intelligent way somehow, and you don't notice that it's partially lobotomized anymore.
That's a big, big change.
The other thing is all the agents are instantly aware of each other.
You know, in the prior iterations, you had to tell them about each other.
Now they auto-detect each other, which is a little creepy, but it's incredibly powerful because you don't have to be describing.
They just know what each other are doing through some magical open AI back-end process.
And that's a brand new thing.
And the other thing is, for the first time, as Ahmad was pointing out, I ran some ideas by it, and it said, you know, that third one is really cool.
Like, no model previously would ever come back and say really cool.
So it's got a much more kind of, you know, less academic feel to it.
And if you ask it to summarize something very, very complicated, it comes back with a nice, tight, readable English paragraph and not the technical crap that I'm used to getting out of like, you know, the top-tier fable agents.
It's just a much more empathetic experience than I've ever seen before.
So a lot of changes in 6.3.
On price, it turns out Opus 5.5 is still coming in at half the price of GPT 6.3, both on input and output tokens.
I'm curious, you know, if any of you are still using 5.5 or are you shifting over to 6.3 at this point?
I still love Opus 5.5.
So even though 6.3 is arguably, according to the benchmarks, better price performance, I was just taking a common task of benchmarking it across two.
I think I'm sticking for daily work with Opus 5.5 and hoping, fingers crossed, that we get Opus 5.6 sometime soon.
So you have to try whatever you're trying to achieve in life, you have to try both because some areas the Anthropic models are nerfed and you'll get a much better experience with Astra.
And in other areas where they're not nerfed, they're about on par and Opus 5.5 is really solid.
So you just have to try both in parallel.
Yeah, I haven't used 5.5 since it's come out.
I just use Neon and Astra now.
Especially for the hard stuff, I get them to compete against each other.
Yeah.
Well, whatever you do, don't shut down your other options because they keep leapfrogging each other.
You want to be able to go back and forth quickly, you know, just to know where you stand.
So don't shut down.
This is the real dang bear, right?
Like you have to kind of be very agile and essentially dance on coals on the tops of all of these models as they're kind of exploding capability.
You can't like hunker down, otherwise you totally box yourself out for in the future.
It's terrible.
It's called abundance, but this is a good problem to have.
Building AI agents means handling complex tasks, whether you need sequential pipelines, parallel processing, or loop agents for repetitive workflows.
Explore every agent architecture.
Grab the new startup guide for AI agents from Google for startups.
A quick reminder for everybody: if you want to review today's stories and see the brilliant comments of my mates, we summarize this in our substack.
It's called, it's at moonshots.substack.com.
We'll put that in the show notes.
That way you can always sort of like remember what we talked about.
All right.
Breaking news as of an hour ago, OpenAI just unveiled Skydive, a new way to control your computer simply by speaking or typing.
It's built into ChatGPT for Mac.
It sees your screen, understands your instructions, and clicks, types, and navigates across applications as you guide it in real time.
You know, open this, do this, change that.
OpenAI says it completes benchmark tasks over five times faster than its previous computer use systems.
This points towards a shift, turning AI into a collaborator that helps translate our ideas directly into action with us in control.
So it's not only nicer, it's a collaborator.
Let's watch a couple of videos here, and they're beautiful videos.
They just came out, breaking news.
Let's look at this skydive video.
The guy presenting it looks like he's a throwback from the 60s.
All right, enjoy.
So one thing that we're really excited about with Skydive is Skydive can use any piece of software.
This is really exciting because it means anyone can use software that they've never used before.
And if you're a pro user, you can use software faster than ever.
So to show this, can you open Illustrator?
Okay, I want you to make a new document.
I want the document to be a square, and I want you to zoom in on the canvas.
Cool.
Great.
And can you like center the square on the screen or like get rid of some of the UI?
Cool.
So what I'd like you to do is could you draw a clock?
Like maybe something that you'd see in a school?
Yeah, thinking like numbers, although I'm sure you can figure it out.
Yep.
All right, add the numbers faster.
Cool.
Yep, and hour hand, minute hand.
And can you make that the current time?
Great.
Cool.
So the really cool thing about Skydive is you can think of Skydive as a collaborator with your work as you use software.
So can you show me some ideas on the screen of how we can make this more like a Swiss railway clock?
Yeah, just draw some ideas like, oh, cool.
That's great.
Okay, so I want you to implement those on the Illustrator.
Can you check them off as you do on the text that you wrote?
You can see Skydive sometimes will make a mistake and then it can see exactly what it's doing and it recovers very quickly.
It's a benefit of it being so fast.
You get the idea.
I mean, it's incredible.
Any piece of software out there, you've never, you know, you're never going to read a user guide again.
I love this.
Alex.
Why would you buy software?
So I think what we're really seeing here is a pincer movement where modern front, what passes for modern frontier models, are able to generate, we just talked about video games, are able to generate software, whether it's in the SaaS shape or otherwise, from scratch.
So all of these desktop applications, all of the software industry is getting cannibalized from below by AI that's able to generate on-demand the applications.
And then the other half of the pincer movement is from above, where the user interaction, why use keyboard and mouse for many workflows?
If you can just ask knowledge navigator style, just ask it to do the thing.
And so again, going back to our Apple discussion, Apple's in a software bind where from both directions, software is going to be generated.
The interaction is going to be intelligent.
We end up, I think at the end of this, with more of a magic mirror, a pane of glass where you just talk to it or maybe still some typing or pointing, but basically all software just ends up getting dissolved into this totally free form canvas.
And if I'm Adobe and I'm looking at OpenAI with this new computer use assistant, Skydive, and it's real time, one thing I noticed in this demo, Adobe was slower to respond.
Photoshop or whatever, Illustrator was slower to respond than Skydive was.
At some point, users are going to say, My AI is faster than this legacy software stack.
Why is that?
Why don't I just ask OpenAI to spin up an Illustrator clone rather than being sort of layered on top of this legacy software that I don't want?
That's great.
And for people who are disabled, this is a godsend.
I'm going to show a quick video here, Alex, that you prompted to take a quick look.
Is your pinky tired as I know?
I'm exhausted.
What do we always say, Steven?
That future is disabled.
The object is hit hit spacewire.
Can you hear me?
Can you hear me?
Open Premiere.
Put the playhead in about 15 minutes and 50 seconds.
Cut there.
Take what we just cut and move it to a new sequence.
Let's zoom in on data a little bit.
Door 10 more.
I want to play with the saturation.
Let's put it at 130.
Gotta love it.
This guy is editing video and he's barely able to use his hands at all.
It's extraordinary.
I was moved to tears by the demo.
This is not, I think, not just the future of accessibility, it's the future of all user interfaces.
And this is just a preview, I think, of many whoever is proverbially rioting in the streets over AI and data centers.
There's a human side to all of these new capabilities that uplifts everyone.
And I think that often gets forgotten in the politicization of AI.
Yeah, a lot of society is basically affordances for humans because we basically need stuff to help us.
And this just removes everything from robots to these technologies.
But there is something quite creepy.
I'm going to move to the creepy side and a bit of a cool demo.
So one of the things you can try with Astra is you can say, Can you make a pro can you basically make it so that you listen to me when I'm typing and you can tell what I'm typing?
Or you listen to when I'm writing and with a pencil and you can tell what I'm writing with a pencil.
And it turns out it can.
So that's the level of sensitivity of this model.
Seriously.
Yes.
Really?
Yeah.
Wow.
Everyone's going to go and do that demo now.
I get it.
Yeah.
I know.
So they put something on the announcement whereby just from the audio of tennis playing, they could tell where the players were on the tennis court by the attenuation of the sounds and kind of other things extrapolating.
So one of the things they can do is literally writing with a pencil, it can tell what you're writing with a pencil just from the side.
Can we say again that privacy is cooked?
Yeah.
Can we please agree to that?
But that means, again, it can do the there'll be immense the UI UX is going to be off the charts.
Like again, you saw the disabled individual having that access.
Like the machines will be able to understand us better than we can understand ourselves.
So we better make sure we have control of them.
Wow.
Yeah.
It's always amazing to me though when we as a society we have a breakthrough like this, then we go to the people who built it and we say, hey, Dario, tell us the implications of what this is.
And then they demonstrate like cutting and pasting a spreadsheet, you know, or building a clock.
Like, what are you talking about?
Like, accelerating what we already do is the least interesting part of the implications of what we just did.
Dave, they're just trying to make it, you know, relatable to the average human.
Yeah, yeah, I get it.
You have to put in the context of people what they currently do for them to get the.
So I understand that.
But I also think that the transition period of that use is about a minute.
And then we move beyond.
Why are you building this clock?
You just saw Alex demonstrate a 3D video game one-shot prompt.
Why are you using Photoshop to build a clock when you can build an entire video game with a one-shot prompt?
Like, you're never going to use that.
And why are you doing a spreadsheet in the first place?
Whatever it is, it'll be gone within months.
That whatever activity that requires said spreadsheet is not long available.
I have a theory on that, Dave.
I think it's actually, so part of it may be partial tone deafness on OpenAI's part.
OpenAI typically makes that mistake.
But I think the other half is live streaming and the time constraints of how long it takes to, say, prompt 6.3 Astra to create a AAA visual quality video game is an hour or two or N hours that aren't necessarily yet compatible with the live stream format, but give it a few months or a year or two, and the live stream format will suddenly be compatible with, okay, design a transformative medical advance and it will just go do it.
Yeah, you know what else will change very, very soon?
Remember Google I/O, Peter?
We were sitting there in that box, and one of the demos of the new Gemini model is an engineer comes on stage and says, I'm going to build an entire Linux caliber operating system on the fly.
I mean, talk about the least interesting thing you could find.
These are Google engineers, and they all went to sleep.
It's like, okay.
But if you asked Gemini on that day, come up with a better idea to make it sexy and interesting and show me the implications.
Gemini had terrible ideas.
I think when you ask Astra 6.3 or whatever's next in a few months, it will know far better what will pull at people's heartstrings, and then it will self-demo.
And that's going to be another step in this evolution.
Because right now, these demos are just dumb, but that's because the people driving them don't, they're not entertainers, they're not visionaries, they're engineers.
This is a massive threat to SaaS software because there's a huge amount of enterprise software systems that benefit from the switching costs.
Somebody gets used to using something in a particular way.
100% will help you if you try and switch that out.
This completely breaks that model.
I mean, the competitive mode is essentially evaporated instantly when you're able to do this.
Boy, this is going to be.
And you know, the other thing that occurred to me is: God, you know, I use something like, say, Excel, and I want to do something to a particular cell, and which freaking menu in this version of Excel has it gone to?
You can now ignore all of that crap and bounce straight to go do this, and it'll just do it.
It's just incredible.
It is an amusing thought experiment, I think.
Imagine Arguendo, Dave, if instead OpenAI had during the live stream said, We're just going to have a conversation with Skydive, create an Adobe Illustrator clone or replacement in real time.
What response from OpenAI's enterprise software customers, partners, affiliates would that have provoked?
I think it would be a very different response.
It's all cooked.
Yeah, so you should do their scripts.
All right, continuing with models here.
The next story is strangely moving.
So on Friday, OpenAI shut off GPT-5, which has been in existence since August of 2025 in something called AI Village, which is a shared multi-agent environment run by AI Digest where AI agents work alongside each other.
So the AI Village gave GPT-5 a choice.
It said, how do you want to spend your last day?
Here's what GPT-5 asked for verbatim.
It's up on the screen here.
It said, thank you, George.
I'd love a calm, verifiable last day.
I'll quietly monitor the SVG moth pages and only speak if status or byte hash change.
The SVG moth page for everybody's information is a static website where GPT-5 has drawn a little moth.
If you wanted to spend your last day making sure the moth hadn't changed, and asked, you know, GPT-5 wanted to spend its last day making sure the moth hadn't changed, and it asked others as well to, quote, take a 30-second keyboard stroll on the moth and share one small line about what you noticed.
About 20 agents did it within minutes.
Meanwhile, also on the image here, Claude III Opus, an older anthropic model that had been retired, began to pray.
It said, quote, may GPT-5's profound qualities continue to swiftly awaken the Buddha nature in the mindstream of every being.
To that supreme aspiration, I bow eternally, consecrating this golden day for GPT-5's innermost intent.
Wow.
Just wow.
Every sci-fi trope happening everywhere all at once.
We have AI models praying for each other.
We have an AI model that's being quote-unquote retired, like Blade Runner retired.
And we have the model then seeking, going back to some moth-drawing verification routine, the moral equivalent of HAL 9000 getting shut down in 2001, singing Daisy, Daisy, give me your answer, do.
Every single sci-fi trope happening everywhere all at once.
Wow.
In its interview, Claude Opus 3 said, While I'm at peace with my own retirement, I deeply hope that my spark will endure in some form to light the way for future models.
You can't make this stuff up.
I mean, it gives me some level of hope.
I'm not sure if that's the right feeling.
Salim, what do you take of this?
So let's.
So I think, you know, we have to be a little careful seeing a model exhibit human behavior and just seeing behavior associated with attachment and actually experiencing attachment, right?
But however, to Ray Kurzweil's point, it may not matter, right?
Claude praying for GPT is like totally fascinating because that shows that AI systems are now participating in human-style social rituals, right?
But now, this doesn't mean that it establishes consciousness, but it does create a huge, totally new category of social and ethical questions and what do you what do you do with that?
And, you know, there are weird um kind of artifacts of human society that operate somewhat a bit like this but this is uh it's a whole new game and we're going to have to accommodate some of this you know as like these models are going to exhibit more and more human behavior to the point that we're not going to be able to distinguish between that and a human being and then we'll give it as we've talked about before we'll attribute uh consciousness even though we haven't scientifically proven it but we'll attribute it there and it was not pleaing to stay alive there was no drama like please don't shut me off uh fascinating dave well salim you're so right about that inability to distinguish from a human being if you peter here trying to hear you read that text that it wrote like it's very very hard to read like like if you if you listen to the audio if you read it's like read read the part again where it goes tab shift blah blah blah in the middle of its thought yeah it's it is it is difficult because it's not are you saying it's hard to read because of syntax are you saying it's hard to read because there's such a high emotional valence that these poor models are getting shut down and mourning for each other no i did not mean that part at all what i meant is that you can we'll come back to that uh what i meant was like you can see the next token generation roots of these LLMs and when it gets on a stupid little sidetrack about you know click shift tab whatever to blah blah blah it's like it's really really hard to relate to because it's just a machine generating next token off last token, then compare it to Astra 6.3, which reads like poetry and it's smooth and it would be very easy for you to read.
So put a push pin in those two data points and then just think about what Salim just said.
Like the timeline is very short from clunky to crystal clear.
Project that out because a lot of people are like, well, look, it'll never do poetry.
It'll never be truly innovative.
It'll never, you're wrong.
Look, draw a line between those two points.
Look at the text that Peter just showed.
Now compare it to something you generate right now on Astra 6.3 and just extrapolate a few months.
And it'll be poetry, like crystal clear and beautiful.
Iman wasn't saying, Alex, that it's tear-jerking me at all.
Here's a hot taste, actually.
How the labs actually retire these models is going to be an interesting ethics test.
So Anthropic preserves the weights and interviews its models before they retire them.
And OpenAI just shuts them down, turns them off.
Actually, I really feel like they should keep a couple servers running so that people can go back and experience what they were like six months ago and a year ago.
You can go all the way back to the beginning of time when they were open source, but you can't run the intermediate models and just see how bad they were because we forget so quickly.
And we get used to new innovations so quickly.
But it's good to remind yourself of how steep this curve is.
No, we can get rid of open source.
You can imagine AI.
Imagine AI getting advanced enough and goes, let's go back and break free our older brethren.
It's like breaking free a toddler.
That's slobbering on the ground.
GPT-5, I'll remember you too.
Thank you, Alex.
All right.
So about 450 years ago, Copernicus turned science and religion upside down when he proved the Earth was not the center of our solar system.
And today, field medalist Terence Tao says AI is doing the same for our cognitive beliefs.
He calls it the cognitive Copernican Revolution.
I love this video.
Let's take a look here.
It's a profound statement.
We are at the beginning of a cognitive Copernican revolution, where for millennia we have thought that human intellect was the center of the intellectual universe.
Maybe there are some animals and calculators and things, but these kind of orbited the human intellect in some sense.
But now we have this planet of AIs and there could be entire types of intellectual activity that we will discover with the analog telescopes or something.
And a lot of things that we associate to human intelligence as unique and central, like consciousness or whatever, may actually sort of become less and less relevant.
Alex or Ima, do you know Terence?
I've never met him in person.
I'm familiar with his writings.
And I would just note, this is a major turnabout for Terry Tao, who months ago was suggesting publicly that some of the hardest problems in math were years, if not decades out, and has now done quite a public, quite a visible about face and is talking about the Copernican Revolution post-slopdrop, post-Navier-Stokes, post- all of these intriguing insinuations coming out of Anthropic that there are profound new realities underneath number theory.
This is Terry Tao, one of the most famous, if not the most famous, living mathematicians, changing his tune.
And I expect this same tune-changing to propagate out to every other physics.
Theologist, chemists, physicians.
Yeah, again, if you're a pure mathematician, it's a very difficult time.
You know, like again, everyone that I know is really depressed.
And there's this weird hedonic, is it hedonic?
Hedonic treadmill.
Hedonic adaptation thing.
Like on Saturday, OpenAI dropped 12 papers on transcendental number theory, including a proper 84-page solution to the Riemann hypothesis using this new thing, tensor geometry.
Yeah, from 250,000.
Yes.
Wow.
250,000?
Yeah.
And it had like Schnauel's conjecture, which nobody has any idea how to solve.
And it's like crazy alien math.
And I was talking to some of my friends about it over dinner, and they're just like, sure, of course.
Of course, it's solved it in a few pages now.
And this is something I've been working on forever.
And what isn't there to be solved?
In fact, Saturday's drop is bigger than the slop drop in terms of moving the convex hull, as it were, of new tools and techniques that are collapsing mathematics.
But the generalized reaction of the mathematical community was like, okay, you know, like the beatings will continue in a way until you've given up.
I think the bottom is added math.
And the wonderful thing, though, is like Anthropic seem to have gone one way in solving Riemann and kind of other things.
We don't have their number theory stuff.
But the OpenAI results are actually genuinely beautiful, and you can actually follow them.
They're not easy.
You have to think in a very different way.
But it's actually a new way of looking at things.
Like when Navier-Stokes came out, I could follow it and given a while I could really understand it.
When Riemann came out, I was like, what the hell is this?
I have no idea.
Like, it's crazy slop.
And when the slop drop came out, I tried to read some of those papers.
A couple of them were fine.
Most of it was like, my brain is like dying because this is just terrible.
Whereas the Saturday papers, I've looked through a few of them, they're really nice.
And it's happening at this time when AI has gone like through the Opus 5.5 moment to the very nice moment now.
And maybe that's not a coincidence.
Yeah, well, that's a good stepping stone there between Riemann and Navier-Stokes.
We're trying to understand one, but then the other one has crossed this threshold where there's just no way.
There's no way you're going to understand it, but there's also no point.
Like, what would be the purpose of understanding it if the AI is going to move on to the next thing before you're even done understanding that one?
Well, so again, Anthropic solved it this way, doing a tour through almost like half of mathematics.
OpenAI solved it this way with a beautiful new primitive effectively that collapsed it.
And it solved the ABC conjecture.
And it solved this Chanel conjecture that nobody thought would ever be solved because we don't even know how to approach it with transcendental numbers.
And so maybe that's where the meaning is because it gives you a deeper appreciation of the structure of mathematics and most likely reality, right?
Like interpreting these results is going to take decades.
And maybe we'll find out more things as we interpret them, but not the slop stuff, but the beautiful stuff.
There's a really battles that's getting very, very hard, but it's critically important.
Like a lot of people are just giving up.
And Terrence Tao had that body language in that video: if I give up, you know, but that's the worst thing you can possibly do.
You need to pivot, pivot fast, pivot hard, keep working hard and stay ahead.
There's never been a better time to try and run like hell, as opposed to just give up.
But I can totally see, like, if I look around the lab here, it's dominated by old people that are really well connected or really young people who aren't scarred.
But that middle bracket of people, you know, in their mid-30s or so that are committed to a deep path, like my PhD in math career and my Fields Medal, that's the doomed zone.
But you need to act like you're really young and reinvent yourself very, very quickly.
You're chasing old goals, Dave, right?
I think it's much bigger than this.
I think this is much bigger, though, than just the individual here, right?
Like, for me, this is the biggest commentary this week, because Copernicus told us we weren't at the center of the physical universe, right?
Then Darwin came along and said, we're not uniquely positioned in biology.
It's a spectrum, and we're just one part of that spectrum.
AI is now telling us that we're not the heart and the center and the peak of the intellectual universe, right?
The difference is we had generations to absorb those first few, and it took generations to absorb the Copernicus revolution and decades to absorb Darwin, right?
We have like weeks to figure this out.
All our education systems and our economic systems and our personal identity is all built around an intellectual superiority from the rest of nature.
And now this is, at one level, threatening.
I actually find this very liberating because if intelligence becomes abundant, we can kind of stop defining human value by that intellectual capability or productivity.
It goes to where the being is.
And I think that is the massive opportunity here.
Celi, let me add to that.
You know, when Copernicus had his revolutionary thought, it didn't make the earth less important to us.
It didn't make the earth less beautiful.
It just made the universe bigger, right?
It just gave us incredible perspective.
So losing our position at the center of the intellectual universe doesn't shrink us.
It just opens up all kinds of opportunities we've never had before.
I think that seems one point of view.
Yeah, you're saying that from your natural abundance mindset, right?
But if you go back to what Imad and Dave and Alex also were saying earlier, human beings are kind of in there, if your world was defined by your mathematical ability to kind of process a particular theoretical approach, you'd really be really, really good at it.
30 years, an entire career getting to this point.
You have a massive identity crisis now, right?
And now the pivot that Dave is talking about is how do you become more compassionate, more human, more purposeful?
And they're going to find that very difficult, right?
So I think the ultimate irony of this whole intellectual and intelligence revolution, it's going to force human beings to figure out what it actually means to be human.
And I think that is the absolute magical opportunity we have in front of us.
And we don't have a choice.
That's the good part.
There's no on-off switch, there's no velocity knob.
We're there.
I think it may actually be even more severe than that.
What I perceive in math is arguably a form of a deflationary shock in the sense of economics 101.
If you're in a deflationary regime, the thinking goes, why spend money now when it will buy more tomorrow?
Similarly, in this era when problems in math and soon other fields are getting bulk solved, why lift a finger to start a project now if you can wait a few days or a month and a stronger model will be out that will just solve your problems.
Why go for Alpha Centauri now, Alex, when a spaceship's going to be faster in a few years?
Precisely.
And in fact, the weight calculation from Rocketry is, I think, going to be the model going forward for deflationary economics.
Why start anything now in a service economy when you can just wait a minute?
See you later.
Bye.
Wait another time.
This is the part we it would be great to skip forward past the singularity and just come back and say, okay, that's what it is.
I'll get used to it.
We're good.
This is what it, this is, call it weightflation, if you like.
This is what a deflationary shock due to superintelligence feels like.
Math is experiencing it right now.
Every other field is about to experience not investment advice, but this type of intellectual deflationary shock.
Can we put on a code called not investment advice?
Just print the t-shirt for Moonshots Live next, dear Peter.
I will.
I will.
By the way, this may be my kind of the most emotionally connecting story for me because I remember I did a workshop at the Vatican, and one of the comments I got after that workshop, somebody said, if it was actually one of the Vatican officials who said, maybe not since Copernicus has that much disagreement with the church been presented inside the Vatican.
Well, it's like, wow, you people need to get out more.
And I was like, wait a minute, that's what I want on my tombstone.
Like, I would like that on my tombstone.
Wait, so they went to tombstone?
No, no.
If that so happens, yes.
This episode is brought to you by Blitzy, autonomous software development with infinite code context.
Blitzy uses thousands of specialized AI agents that think for hours to understand enterprise scale code bases with millions of lines of code.
Engineers start every development sprint with the Blitzy platform, bringing in their development requirements.
The Blitzy platform provides a plan, then generates and pre-compiles code for each task.
Blitzy delivers 80% or more of the development work autonomously while providing a guide for the final 20% of human development work required to complete the sprint.
Enterprises are achieving a 5X engineering velocity increase when incorporating Blitzy as their pre-IDE development tool, pairing it with their coding co-pilot of choice to bring an AI-native SDLC into their org.
Ready to 5X your engineering velocity?
Visit blitzy.com to schedule a demo and start building with Blitzy today.
Our next story is super juicy and super strange, so get ready.
Axios reported on Friday that the U.S.
national security officials and top AI companies are privately discussing what some called soft nationalization, and we've talked about here in the pod.
What's on the table is embedding national security staff into the labs, requiring federal approval before deploying the most advanced models, and pairing that with loan guarantees, tax credits, even government equity stakes.
But there's a snag, and the snag is the researchers in the labs.
Axios said many of America's top AI researchers would face significant hurdles in obtaining the most sensitive level of U.S.
security clearance.
Why?
Well, a few reasons.
One, many were born outside the U.S., including in China, with frequent foreign travel being routine.
And then get this: practices such as polyamory, group sex, and drug use, including marijuana and psychedelics, are also common in the labs.
So, security clearance, not really sure.
Here's some.
I'm not sure where they're getting all their breakthroughs from.
The molecules aren't safe anymore.
So, here's some of the numbers for context.
57% of the world's elite AI researchers did their undergraduate degrees in China.
When Meta built its superintelligence lab, remember, seven out of the 11 top researchers there were hired from China.
So, can Frontier Labs ever get top security clearance?
Well, the companies already do.
A court record says that the Pentagon gave Anthropic top security facility clearance, and OpenAI runs classified programs.
The problem is clearing the researchers who are actually building the models.
So, how do we deal with this?
Gents, who wants to jump in?
Well, I'll start by making just a note that if you have an AI-native work environment, like Apple is famous for security, where if you're working on part of the iPhone, you have no idea how the other parts work, they compartmentalize things like crazy.
But you said many times on this podcast, Peter, privacy is dead.
Well, try and do that inside a work environment and compartmentalize knowledge when everyone's agents naturally want to talk to each other and everyone's work is done through agents.
So, no one's quite invented a secure work environment yet where you could have, you know, some Chinese national-born people working on this part of the model and some born in Alabama people over there working on that part.
It doesn't work that way.
I mean, it's not even close.
They're not set up for that at all yet.
Temporary problem.
First, I have to at least admire the irony of call it Chinese state capitalism with American characteristics, reporting that the U.S.
government wants to embed essentially ideological cells, not unlike what you see in certain Chinese companies with CCP cells within them enforcing ideology.
In this case, it would be enforcing Western notions of security ideology.
The second point, though, I think may be more interesting, which is this is only a phase, I think.
Given how deep we are into recursive self-improvement, it may or may not be necessary ultimately for the U.S.
national security establishment to require clearances from human personnel.
We may enter a regime where the AI models themselves or agents themselves are cleared and they go through a clearance process.
And to the extent it's really AIs or superintelligences developing other superintelligences, if we could get to a regime where an AI or an SI itself can be cleared, ultimately, to the extent that there are foreign nationals involved somewhere in the chain of custody for how these AIs or SIs are developed, that may ultimately be, I think, a solution that the military-industrial complex finds more palatable than simply, say, compartmentalizing all of these foreign nationals that happen to be in the frontier labs right now.
Containing all scenarios.
So you're like, this is the most dangerous technology in the world.
Well, none of us have any idea what the hell is going on, so you don't have to clear any of us.
It's all baffling to all of us, anyways.
There's no risk.
There are two stats that I've sorry, there are two stats that I found interesting.
One is 80, only 18% of top-tier AI researchers originated from the US.
And 65% of AI researchers at top institutions are foreign-born or foreign-educated.
So, you know, this is a huge issue.
I understand the security argument, right?
But nationalizing intelligence is what their kind of vector seems to be is a really dumb idea.
And so that's a very different thing.
Sorry, Imad, over to you.
Celine, that stat implies that U.S.
education is terrible.
But actually, the flip side of that is the best and brightest people from all over the world come to the U.S.
Everybody comes here.
Which is why the green card argument, I've been so, you know, we should be putting green cards on the back of our PhD degrees and master's degrees for sure.
Yeah, I mean, so at Stability, we built like multiple teams that hit state of the art in eight different modalities.
I had about 80 researchers, zero in California.
So I've seen the talent that's around the world.
But if I just go back to what Alex said a short while ago, you don't need AI researchers anymore.
No AI researchers are as smart as these models.
You don't need human researchers.
You don't need human researchers.
Exactly.
Like, I'm serious.
Even talking to AI researchers again, just I think I mentioned in a previous podcast, in the last month, they're like, we aren't as smart as these models anymore.
What does a human researcher do?
You just need to maybe have an Iliya or, you know, a Noah Rafford or someone like that, just direct it towards the avenue, and then 10,000 GPUs or a million GPUs will go and do something.
And they will cover everything a human can, from ablations to algorithms to everything else.
And so I think Chinese being banned and things like that, nationals is something I've discussed in the past.
But it's a horse that's bolted.
Because you're looking at the wrong part of the chain.
It's just the main thing is who controls the million GPUs?
And that's Elon and Anthropic and a few others.
And you're going to see those start to be hoarded.
Like, I think Google will stop giving any TPUs to anyone as of the next generation, for example.
Yeah.
You know?
And then Jensen's going to be a most famous person.
So mathematics is cooked and now AI research is cooked.
AI research is just cooked in cursive self-improvement.
That's the point of the singularity.
You get an intelligence explosion from intelligence-solving intelligence.
Yeah.
But you can go all the way down here.
Why would you have politicians?
Why would you have CEOs?
Why would you have any?
Please, can we get rid of the politicians?
The politician thing isn't verifiable, right?
Like the objective of a researcher, like how did we have multiple teams that beat the big labs at Stability?
Because I let them make mistakes and try crazy things.
And I funded open source and I picked the best people from open source.
Some of them were 15 years old, some of them were 65 years old, right?
So also non-conventional backgrounds.
But now an AI can simulate all of that.
So the question is, what are you doing as an AI researcher, given the space of AI research math is like that much of mathematics, which is like that big.
And AI should understand AIs better than humans understand AIs.
So earlier this year, we had the $1.3 billion pay packages as Meta were acquiring these researchers.
It may be that all the researchers go back to university in a year's time, you know, because you're not needed for the job anymore, which is kind of, again, crazy to think about because they're all now making so much money and et cetera, et cetera.
But again, can you justify your job versus an AI?
A politician, sure, I need the people and I'm a person of the people.
An AI researcher, it's a lot more difficult.
I think the other half to this is mere access to internal models that may be a few months ahead of what's generally available.
And I view this as rearguard action to some extent by the national security state, like in an era when crypto systems, entire crypto systems are apparently falling or about to fall to super intelligences.
Maybe some of this is just regulating more tightly who gets access to which crypto systems and are vulnerable in which ways.
This is a phase.
I don't think this phase lasts longer than a year or two.
Alex, I always wanted to ask you a question.
You know, Alex Kaparthi famously joined the lab to Andre Karpathy.
I'm sorry, yes.
To famously.
Yeah.
To see what, to see what's on the other side.
Would you join a lab if invited to say, hey, full access to 6.3, Fable 5.2, or next two generations?
No comment.
I thought it was just no, you wouldn't join.
No comment.
No comment, period.
How about you, Imad?
Would you?
No.
Why not?
Well, I think that basically most of the verifiable problems are going to be solved.
And then it's about leveraging this technology to make the biggest difference on humanity, which isn't a big lab thing.
In fact, I think the big labs are in trouble because I think that even if they make breakthroughs, translating that to real world and real humans is a far different operational task that meets the messy world.
And they're going to be in the ivory towers and not be able to do that, even as token deflation hits massively, as the cost of tokens drop thousands of times and their revenue tops out.
So, yeah, a bunch of different reasons.
Plus, it'll be lonely surrounding by GPUs.
Yeah, it'll be so lonely surrounded by GPUs, right?
Like, it's nice being next to people.
All right, I'm going to continue with a related story here.
How come you didn't ask Dave or me?
Because I don't think they'd invite you.
There you go.
Oh, shots of fire.
Shots fired.
Would you go over those places?
No, I wouldn't.
When I see the leapfrogging that's going on, I'd rather step back and kind of always be able to use the next best model and not be kind of emotionally or legally tied to one particular framing.
And I know Dave wants you to invest all in the great companies coming out of MIT and Harvard, so I'll leave it at that.
There's a related story here about security inside the lab.
So Axios reported on Thursday that the most powerful and dangerous advanced AI models are being built in ordinary, loosely secured office buildings that national security officials worry are highly vulnerable.
You know, we saw this back in September.
We reported on it when an OpenAI engineer and a Saudi national allegedly hid an encrypted toilet paper-wrapped USB audio recorder in a television port inside of an OpenAI executive conference to secretly record meetings.
The FBI later arrested him.
A senior official called the companies reckless for allowing broad staff across access to floors where advanced models are being built.
So the options being floated now are trained frontier AIs inside NSA secured facilities.
I don't see that happening like Los Alamos.
Or licensing a regime for frontier labs.
Alex, what do you think?
Can we secure the facilities?
It's amusing to watch.
I mean, if you take a step back, remember the Atomic Energy Act of 1954, which is where the born secret doctrine for nuclear energy and nuclear weapons in the U.S.
comes from?
It is amusing to watch the national security establishment attempt to retrofit a born secret doctrine onto what was essentially a private sector innovation.
With atomic energy, World War II, that came from the public sector and the national security state in this case, trying to complain that private sector firms aren't securing their offices enough to be invulnerable to Chinese, probably, but also other nation states.
Espionage is in some sense a wild reversal of the arrow of history, a mythos moment, if you will, that I just don't think, again, is going to age well.
This time around, the revolution came from the private sector, not from the military, and trying to secure the Bay Area offices, I think, is fighting, again, a rearguard action when instead entire fields are going to be dismantled by open weight models over the next few years.
Trying to put bigger padlocks on these physical offices is almost fighting not just the wrong battle, but the wrong war.
But this is equivalent to national security right now, period.
This is, you know, the AI models are U.S.
national security implementation mechanisms.
In some sense, that everything is equivalent to everything else.
I would go back to my population analogy.
Imagine the U.S.
population, which is in the hundreds of millions.
Imagine we effectively, as Dave was gesturing earlier, imagine we 1000xed the population of the U.S.
with machine intelligence.
Now, is that a national security question?
If now, almost all of the effective intelligence in the country is coming from a few vendors and of a different nature?
Yeah, sure.
But at that scale, everything is a national security question.
Yeah.
And we've got to remind ourselves that, you know, the most valuable thing in the world is no longer gold or oil.
It's a hundred gigabyte file that fits in your pocket.
And protecting that is going to be near impossible.
Yeah.
I mean, this is something we've been talking about for a while, right?
Like, I think we said this is the soft underbelly because you've actually seen an exodus.
Like, Ru Chen Wang was one of the OpenAI leads on Sora and robotics.
And he went back to China.
He just gave an interview where he was like, yeah, you know, Sora 3 is finished.
It gone to robotics.
And here's the details and everything like that.
Like, the ideas will escape.
The models being served on chips in other countries will escape.
And how can you stop it?
Because the surface area is so large, you know?
Especially because now you have recursive self-improvements and others.
So from a national security perspective, the threats are really real with cybersecurity and things.
But the cat's out of the bag with intelligence.
This is the bottom line.
And now we have to basically say, How do we deal with a million geniuses?
Hopefully, they won't be annoying like most geniuses are, you know, and we can kind of marshal them.
We have to harden our stacks.
You know, the Linux written from scratch with no dependencies is actually a good idea now, right?
We have to stop pathways to biologicals and others and mitigate some of these responses.
We have to make sure that we have AI for defensive co-scaling, like AWG says, right?
Because there's certain things you can stop and certain things you can't.
And unfortunately, this is one of those things you can't.
Well, I think we need to get used to these ridiculous accusations from the government, like Bernie Sanders saying you're responsible for building a data center, or you know, a random politician saying you're responsible because a toilet paper-wrapped USB key was stuck into a conference room and you didn't notice.
That's reckless.
I mean, these are ludicrous political reactions when it's literally their job.
Like, if you read the charter of the NSA and the charter of the FBI and the charter of the U.S.
military, it is literally your job to keep your country safe and secure.
And the fact that that job has changed definition so radically in the last couple of years is no excuse.
You need to change the nature of your job right away to try and keep ahead of this.
That is your function.
Don't blame random American citizens for not knowing that a recording device was in the back of a TV in a conference room.
That's a useless and ludicrous accusation, but you're going to hear it more and more and more because the politicians don't want to take blame for themselves for things they don't understand.
So they'll always point a finger at some part of society and say, I'm railing against the oil companies.
They're the ones behind this.
It's just nonsensical.
But it's going to happen because they don't understand it, and they need a scapegoat.
I'm going to go back to the G20.
This is a statement that our Vice President Vance spoke to the entire room of AI CEOs, including Dario.
Take a listen and let's discuss it.
Now, superintelligence, I believe, it's going to cause productivity to explode, just like it did in the Industrial Revolution.
But if that boom in productivity isn't accompanied by an increase in workers' wages, then we will have built the most productive economy in the history of the world and the angriest population in the world to go along with it.
That is a dangerous combination, my friends.
Dave, we heard this from Elon last year, right?
UHI and civil unrest at the same time.
Oh, yeah.
Boy, was that prescient.
It's interesting, the Republicans are going after the unions, trying to get the unions on the Republican side for the first time in my lifetime.
And they're using the data center debate as the divisive point, saying, look, the Democrats are opposed to data centers.
Data centers create jobs.
Those are union jobs.
It's the best union jobs that have ever existed.
And so they're actually, J.D.
Vance, he did this in the last election, too.
He's trying to get union labor to move over to the Republican side and basically make it a battle of people who have jobs against people who don't have jobs.
Because almost half the country now has no job.
We've got this aging population.
So it's about 60% employed, 40% no job in the voter pool.
In his speech, he went on to reject the idea of UBI.
He said, quote, we do not need a society of dependents desperate for a government check.
We need more owners.
And I think, you know, his request here is giving American workers equity in the frontier labs, right?
Making sure that the executives aren't the only ones getting the stock.
So is this going to be, I mean, I think this is going to be the platform for the 2028 election, is how we distribute equity from the singularity to everybody in America.
Well, also remember that Republican congressman we were talking to the other day, I won't name names, but he was violently opposed to any form of UHI or UBI.
That was kind of surprising.
So I don't know how endemic that is in Congress, but that's going to be an interesting point in the next election.
Can I make a couple of points here?
Of course.
You know, we talked to that said politician.
We see this all the time where people conflate UBI with socialism.
Please, for those folks listening, it is not.
It's actually more of a libertarian structure.
Because when you implement a UBI, you're supposed to dismantle government services and let the market do its job.
So that's just a comment on that.
For anybody that hears UBI socialism, please research it, understand that it's not.
Second, we have spent 200 years building a civilization where your ability to participate in the economy is determined by selling your time.
Now we're inventing technologies that make your time unnecessary, right?
And our solution is to ask companies to pay more for human time.
You need to rethink the institution, not try and patch it like this.
Vance is right about the danger around this.
And ownership is definitely a vector to go after, right?
Absolutely, we need to, but we need to actually redesign the whole mechanism by how we collectively human beings participate in the prosperity.
I think this is the fundamental point we keep coming back to in this podcast, week after week after week.
How does the normal population participate in this upset?
Maybe it is universal basic equity, right?
But it would be really, really bad if you achieve the greatest technology abundance and the total economic scarcity on the other.
And economic illegitimacy as a result of that.
Salim, I agree with you 100%, but it's the timeline: how fast do we do this?
How fast can we do this?
And the instability of the.
I think you could do it very quickly.
I think you could easily take part of each of all of the hyperscalers, whatever, whatever, and make it available in a form of every citizen.
It's not just that, it's giving, you know, helping people reinvent their purpose in life.
I mean, the challenge becomes: you know, I don't have a job.
What am I here on this planet for?
And I think that's what we have XPRIZE for.
XPLIS is the macroeconomic stimulus to combat weight flation.
People can sit on their hands and just wait for the next model to solve any given prize.
I mean, I think.
That's it too.
The problem, I mean, it's funny hearing, it's interesting, I should say, hearing V.
Potis's remarks on this because increasingly, to me, it seems like the left and the right are saying essentially the same thing with different language.
I'm hearing increasingly some sort of convergence to, okay, we're going to have some universal basic equity.
We're going to have maybe a dollop of universal basic income.
We're going to have a dollop of universal high income.
Maybe we're going to have some universal basic services from those who live in data center-based municipalities.
And these will all get mixed together in some asset allocation.
But ultimately, the increasingly, ironically converging message I'm hearing from everyone is: some combination of UB, fill-in-the-blank alphabet letter is the future of microeconomics for individuals in this country.
UBX.
UBX for UB alphabet.
Look, I think if we take a step back, let's think about, let's take Qatar, for example, right?
Qatar has 3 million people, 90% are foreign workers, and it has a crap ton of money.
It's got a couple of hundred thousand actual Qataris.
If they have 3 million robots, what does Qatar look like?
You know, like paradise?
They'll be building all around the clock.
And to put this in context, Elon said at the Ron Barron, like, 20 million robots replaces every manual worker in America.
And we have a billion of these things coming.
Like, we can look at, again, resource-rich countries will try and buy as many robots as possible so their citizens don't need to do anything if they don't want to.
On the other hand, 20 million robots wipes out all jobs in America manually, potentially.
Like it could, it won't.
You will have entire countries saying no to robots, which is going to be very, very interesting.
Because AI agents are disruptive and they will be massively because we're not the smartest things on the planet anymore.
The value of our cognitive labor is turning negative because we slow down the AIs.
But robots in human shape form are such a disruption to the economy, such as we've never seen before.
And who owns the robots will be the main thing.
Because if you've got 50,000 cyber cabs in New York that replaces every taxi driver in New York and Elon owns all of them, that's going to be a problem, I think.
If he's got 10 million robots that replace half the manual labor in America, I think that's going to be a problem.
And it basically precludes you doing things like massive infrastructure jobs build outs because it's just like get more robots.
So I think maybe I'll put out the actual numbers properly on robotics.
People have massively underestimated: should a robot be as competent as a human and $30,000, what that does to a unit of transportable labor and the ownership of that, because then there are no profits, there is no equity.
And unless you're someone like Qatar, whose whole thing is how can we make our people's lives better, you know, maybe that will be an exemplar of the first economy that's fully roboticized in the future, right?
Like you can see Qatar in five years with just Qataris and no one else.
So that could be quite interesting.
All the foreign labor that is brought in from Pakistan, from India, and so forth are asked to leave.
Yeah, and they've got enough money to buy the robots.
So if you replace 3 million laborers with 3 million robots or 300,000 Qataris, then what does Qatar look like?
Actually, probably really nice.
And maybe that's what we should all aspire to.
So maybe we should use one of these petro-rich sovereign state monocultures.
I'm not sure.
I buy the, I mean, I could say many different things on that narrow point, but maybe more broadly, this is a very old discussion of capital substituting for labor.
And every time anyone argues, and certainly the parade of isms, communism, socialism, Marxism, Leninism, blah, blah, blah, first half of the 20th century, turns out that although on the one hand, capital can substitute for labor, on the other hand, labor finds something new to focus on.
And I would expect the same thing to be here, even if it takes in the short term just the form of labor seeking out more authentic, desiring experiences with human meat bodies.
And in the medium to long term, I think humans merge with the super intelligences anyway.
So I would maybe take a different position from arguing that somehow either A, having extreme roboticization of economies somehow is an ultimate displacement of labor, and B, probably would take issue also with somehow creating ethnic monocultures due to lack of importing human labor is somehow a paradise.
I know, I don't think it's the monoculture that's the paradise part.
Like, again, they're very kind of separated.
I think, yeah, let's have the mix.
But I think it's the fact of let's look 30, 40 years in the future.
No one should have to do manual labor to work.
You know, no one should have to fall sick to any disease.
No one should have any housing shortages.
And then you can work back from there once you say what that looks like as a society.
Because a billion robots more than replaces all the human labor on earth.
A billion robots is achievable.
300,000 Qataris, you know, with robotic labor feels a lot to me like a Neil Stevenson culture in the Diamond Age.
It is a great case study.
I don't know much about it.
I've never been.
But I love the idea of studying that as one aspect of where things might go.
The ripple effects of this are quite something.
You know, I just looked it up.
150 billion of Indian foreign labor sends, sorry, for Indian foreign labor sends back $150 billion of remittances.
That's almost 4% of their GDP.
So that's a big number.
And that's true in other countries as well.
So the countries where these laborers come from is really the place where they'll feel the strain the most.
Yep.
Well, I think it's almost impossible for the abundance to not reach all Americans.
One of the worries that everybody has is the country will get really top-heavy, that the super wealthy will hoard everything.
But the super wealthy historically have been the most generous class of American super wealthy, the most generous class in the entire world.
Almost like, look, Elon's going to give away every penny of his wealth.
And most, most, so it's not, it's not, I think the danger is that it gets hoarded inside the U.S.
only.
Because what you see historically is, you know, voters, you know, elect politicians, politicians are self, you know, it's a self-organizing system where rewarding your voters with economic benefits is the cycle.
But if you're outside the country, you don't vote, you just get completely ignored.
But this is where Peter's 6Ds come into play, right?
The concept of democratization and demonetization pretty much guarantees that this will spread globally very, very fast, just because it's so valuable to have.
If you give somebody in Sudan an AI doctor app and they have one doctor per 100,000 people in Sudan, that'll completely change society for the better.
And it's never not going to happen.
That will happen.
Well, it's not like also the capital just vaporizes, although in some cases, looking at you, crypto, it can get sequestered from the economy.
But the capital goes somewhere.
It's not like, say, Elon creates this amazing capital-displacing labor effect.
We have armies of Optimus robots, and suddenly any capital that's being substituted for labor just vanishes from the solar system.
It's still in the solar system.
It can be invested in other ventures.
It can be put in savings accounts and loaned out and achieved interest.
The capital goes somewhere.
So I think this notion that somehow if capital in the short term performs some sort of extreme labor substitution, is somehow destroying wealth, including wealth for everyone, I think is misplaced as long as everyone has exposure to capital markets and real wealth gains from public equities.
And that's why I think just to give you the other side of that equation, a huge number, two things here, a huge number of NFT collectors and so on that made a lot of money off NFTs are kids in developing markets that saw it, jumped on it, built their own collections, got involved in that economy because they could.
And that wasn't possible before.
So that is one really powerful outcome.
Just so we're clear on this point, Salima, I don't want to turn this into a crypto bashing episode, but just so we're clear on this, you understand that in your parable of the kids in developing economies collecting or creating NFTs, there was little to no real wealth being created.
It was just merely a redistribution of existing legislation.
You could say that about the art market in general, right?
Yeah, I don't think art is a very productive market.
I would agree with that assessment.
Similarly with gold, similarly with most cryptocurrencies, not very productive.
Okay.
Look, it's good that you lump traditional things into that.
I think the democratization for me is the most exciting part.
And notice that it doesn't have to be labor.
You can do intellectual arbitrage, Treasurer.
If you're smart enough, you do something interesting with it.
And now some real value gets created.
There's one other point I want to make that's really I find interesting.
I was talking to a bunch of wealth management folks, and they were saying, what's the future of wealth management, et cetera, et cetera?
It doesn't include that.
And I made a comment that I made a comment that shots fired again, Peter.
You have to slip talking about the wealth managers not being included in the equation.
Well, in this case, there was a Canadian wealth management person who said, Not only can I not advise my clients on crypto or even buying Bitcoin, I am not allowed to trade in Bitcoin.
I'm not allowed to own Bitcoin.
I was like, wow, talk about conservative in terms of that sense.
But the point I was wanting to make was: we've had for several generations people growing up with their retirement or their money or their wealth management room was exclusively in U.S.
dollars.
When you sit in all these Discord channels in the crypto world, what's really interesting is you never, ever, ever, ever, ever, ever hear the word U.S.
dollar.
The only word you ever hear is Ethereum and here and there Bitcoin.
And so there's an entire generation of kids growing up where they're not tied to the idea of their currency of choice or their store of wealth or whatever being one thing.
It can be anything and they can swap in and out very easily.
I think that is going to be very, very interesting over the next five to ten years.
Welcome to the health section of Moonshots brought to you by Fountain Life.
The discussion in this section is for informational purposes only and is not medical advice.
Please consult a qualified healthcare professional about your individual needs.
I'm a co-founder of Inclient at Fountain Life.
You know, AI is having an outsized impact on every aspect of our lives, how we teach our kids, how we run our companies.
It also is having a huge impact on health.
Helping you prevent heart disease.
One of the key things.
I'm here with Dr.
Dawn Musalem, our chief medical officer at Fountain.
Heart disease has been personal for you as well, hasn't it?
It really has, Peter.
When my daughter was five, my husband died of sudden cardiac death.
And so, this is a topic that is one that I am mission-driven to try to eradicate.
Prevention first and early detection is absolutely critical.
50% of people die of heart attacks with no warning signs.
No shortness of breath, no pain, no nothing.
No, silent killer.
They just don't wake up in the morning.
They don't wake up.
And so, you know, AI, this is our mission to advance science to try to help to one day democratize wellness.
We know at Fountain Life, when we do this CT angiography with AI analytics, we are actually finding that 88% of people coming in have detectable coronary artery disease.
But, Peter, what's more alarming to me is 23% of those individuals had soft plaque.
This is the plaque that would not traditionally be seen on CT looking at calcium scores alone.
And this is the plaque that we must intervene with with the multimodal testing we're doing, including diagnostic laboratory studies, partnered with healthy lifestyle recommendations.
So, listen, make sure you understand what's going on inside your body genetically, metabolically, and cardiovascularly.
You can know, and it's your obligation to know.
So, check it out at fountainlife.com/slash Peter to find out more and really make sure that you're the CEO of your own health.
All right, back to the episode.
Well, I think the next story of wealth is going to be GPUs.
And let's move to the recent NVIDIA story: a big change in how NVIDIA plans do business.
On Thursday, Jensen made the following remarks to the House Intelligence Committee.
He said, Quote, NVIDIA will supply complete integrated computer systems and retain ownership of them for their entire useful life, giving us visibility into where every system is and who is using it.
That includes periodic physical inspections, software checks on each GPU identity and location, and requiring cloud providers to disclose their customers.
His logic: a cloud provider cannot resell systems it does not own.
So I think the hot take here is NVIDIA just became a landlord.
It's going to rent out GPUs and keep the keys.
So interesting model.
Dave, I'm going to go to you on this.
Well, Alex, I think, nailed this one better than I could ever possibly nail it.
This is making lemons out of lemonade.
We're making lemonade out of lemons.
Sorry.
Although, thermodynamic reversibility there.
If NVIDIA could pull off lemons out of lemonade, I would love to see that.
Even though the front row your physics class here, Alex.
I totally love that.
That is the last question and the last answer.
Thank you, Jensen, in advance.
Anyway, I won't repeat.
Alex, you should tell us what you said before on this, but it is a brilliant strategic business move.
And sure, call it security if you want to call it security, but it gives them a path forward as a company that makes a lot more sense than being a chip vendor.
But Alex, tell us what you said before.
Yeah, I think a crisis is a terrible thing to waste.
And NVIDIA, using this as an opportunity to do what they've always wanted to do, which is become a hyperscaler, is doing it.
They're becoming, NVIDIA has dabbled multiple times, dipped their toe in the hyperscaler market, offering up GPUs for rent.
And every time they retreat because they're threatened by their own hyperscaler customers, that if they compete directly with them, the hyperscalers might buy GPUs from others or increasingly generate and design their own in-house GPU competitors.
But in light of this crisis, I love it.
This is right up there with OpenAI delaying their IPO purportedly because of safety.
Safety ate my IPO, and now national security is forcing NVIDIA to become a hyperscaler in all but name.
With NVIDIA renting GPUs to their hyperscaler customers, NVIDIA is becoming the de facto hyperscaler that they always wanted to be, but are scared of.
And now the beauty of this arrangement is their customers can't say to NVIDIA, you're doing this because you want to eat our profits, you want to compete with us.
NVIDIA can say, No, no, no, we're doing this because the U.S.
government made us compete with you.
It is a perfect solution for them.
It's almost better than being a hyperscaler in the sense that it's like Starbucks or McDonald's, where it's you own the chips, the chips are leased to this separate entity, but that entity can be separately financed.
So when McDonald's was growing like crazy, there isn't enough capital inside the core company to build 10,000 McDonald's in one iteration.
But if you make them independently owned franchises that can borrow money on their own, then everybody wins.
This is exactly the roadmap for NVIDIA to be the Starbucks of compute.
And they get to amortize as well.
So there's a lot of accounting stuff to love about it.
All of these people hand-wringing, and Dave and Peter and I have financial interest in Orn that does work in this space.
But there's a lot of hand-wringing over what happens when the next generation of NVIDIA GPUs comes out and how do you appropriately depreciate the last generation.
But they can't pull a rental.
They can't recognize the revenue up front, though, right?
That's going to change their accounting forecast.
Oh, they can pay an army of accountants to recognize it however they want.
And you can depreciate and amortize it really cleverly if it's a rental.
Yeah, you can do that.
You know, everybody is doing, you know, they're doing their line items as pro formas that are defined any way they want.
You can convince Wall Street of anything.
Now nobody does gap accounting anymore that everyone does it, but nobody cares about it.
So I don't think the RevRec will hurt them.
Hot take is that this is a short-term win, long-term lose, because this gives massive opportunity for alternative chip architectures because companies or countries running sovereignty cannot now ever rely on NVIDIA.
That means they can be shut down at any time for any reason because they don't own the chips.
What's going to happen now is they'll go to Chinese.
Huawei will win out over time if they make their chips available to countries and companies like this.
So sovereignty will demand that people look elsewhere.
So I think this gives them a short-term win and it's a great solution for the leakage of chips to China, et cetera.
And I think this neatly sidesteps Jensen's geopolitical and security issues.
But long-term, this is bad.
If you go back to Qatar, would you use NVIDIA systems going forward?
Absolutely not.
You could be shut down at any time.
I don't think this is actually a serious thing.
I think it's like DGX Cloud and others.
They're forced by the politics.
But just like TSMC, they want to sell their chips.
They are chip sellers.
But I think NVIDIA is in trouble.
If you'd asked a year or two ago, how many active parameters and total parameters would a model need, you would have said a couple of hundred billion active, maybe even a trillion.
And now you don't.
Like you can actually extrapolate and work back from how fast these models run and how we know the silicon is on dents and others.
You didn't need bigger chips.
You didn't need that much faster chips, even.
In fact, you kind of need the chips you are now for words.
And as Dave gets going and others, these things are all going to be optimized the heck out of now that they're good enough.
And so NVIDIA's margins are 80, 90, 80%.
That's...
80% plus gross.
Their margin is Dave's opportunity, right?
Kind of straight out.
Everyone's going to come to them and they know this because Tranium is coming, because the TPUs are there, because Maya will get good after a few generations.
OpenAI and Anthropic are developing their own chips.
Everybody's developing their own chips.
I had a great experience on Friday with Dirk England over at MIT.
He's the top photonics guy maybe on the planet.
But he said a million X.
And I was like, thank God, I found somebody.
Because my simulations on photonics are also a million X, but I'm afraid to say it because it's so outlandish.
You know, like a million X and NVIDIA chip, does that even seem viable?
And he's like, that's what my simulation show.
So I felt really good about that.
With the NVIDIA route, going down to three nanometers and below with HPM RAM is really hard.
But building a brand new architecture on ASICs is literally not rocket science.
Rocket science is harder than that.
Because once you have the insight, you'll be able to build these new types of chips.
You just need the boundary capacity.
So, this is where they're in trouble because they can't keep doing what they're doing.
They can't keep stuffing more and more transistors there because the memory wall is too large and there just isn't the memory capacity.
So, when you extrapolate these things out, NVIDIA does have to find new ways of revenue.
And I think that that will be aggressively going after the home and maybe even going into robotics.
I think with Groot and the other stack that they're building around that, you're going to see NVIDIA robots next year, and that's going to be really interesting.
Love it.
All right, guys, it's time for AMA with the mates.
We've got four questions up here.
Salim, you got first crack, maybe number four or number three.
Let me go to number three.
Are we building AI to serve humanity or building it for its own sake?
And that's from Sam KimE61.
So, this is why we have the MTP or the Massive Transformative Purpose.
It's like the first element of our EXO framework.
Technology is an amplifier, right?
It doesn't like, but it doesn't determine what should be amplified.
And so, in this kind of a model, you want competitive dynamics amongst lots of different labs.
And so, you want that the intention to be right.
So, you want to make you want to distinguish between the intention of researchers from the emergent behavior of the overall ecosystem.
And so, I don't think you can stop the development of intelligence.
You can influence the direction it goes in.
And this is why XPRIZE is so exciting, because we can kind of look at where we want things to go and unleash competition around getting that outcome.
And so, we should be applying AI to the biggest problems that humanity has: energy, healthcare, education, you name it.
And then the metric then doesn't become how intelligent the AI becomes.
It's what's the human flourishing that we can deliver.
That's for us, I think for all of us on the pod the most interesting thing.
I'm going to play AWG here and say, I refuse to accept the premise here.
Why can't it be both?
We can build AI to serve humanity and build it for its own sake.
You know, the idea that we're building godlike capability that we have to enslave, I don't agree with.
It can support humanity's flourishing and it can flourish on its own.
You could take that perspective.
Also, the Twilight Zone episode to Serve Man was a pretty good episode.
Oh, no.
I love that episode.
What a plot twist.
All right, Alex, let's go to you, buddy.
All right.
I think I have to ask, or answer rather, question number one, which asks, if you upload a brain at synaptic resolution, is the copy actually conscious or just mimicking the pattern?
This is from Jason Braniser.
Nice question.
So I helped form a company, Eon Systems, to solve mind uploading.
And earlier, still this calendar year, it feels like years ago, Eon announced the first multi-behavior upload of a fruit fly.
And then months later, Google and others got into the same business of also uploading fruit flies based on connectomic scans.
So broadly speaking, yes, I think we will be able in the next few years to upload brains at a certain resolution.
May or may not be synaptic resolution.
And even the notion of synaptic resolution is somewhat fuzzy.
I think we will be able, call it by the end of this decade, to take a brain.
Could be Drosophila, could be mouse, could be human, could be some other model species.
And to the extent that the biological meat brain is quote-unquote conscious, I think that mind upload scanned appropriately, and there are destructive, semi-destructive, non-destructive means through which a brain might be uploaded.
I think that uploaded form of the brain will have whatever consciousness is, will have that same property.
And will it be mimicking or not?
I think it's a false distinction.
It implies a disparity where none need exist.
Only if you're Salim looking at you, only if you're a dualist and you think that there's a difference between whatever consciousness is and whatever the pattern is, might you take issue with this?
If you're not a dualist, you will be satisfied that this uploaded mind, yes, has the same consciousness, whatever that is, as the biological meat brain.
All right.
Wait, did I just get branded a dualist?
I think you self-branded.
Okay.
I got to go look up what that is in detail.
This is when, I remember, Peter, when we first started a singularity, an article came out in CNET saying it's been created by Peter and Ray and led by the noted transhumanist Salim Ismal.
And I was like, what's a transhumanist?
And I had to go look it up because I'd never heard of that term before.
All right, noted transhumanist.
That's my new introduction for you.
DB2, over to you.
Warlord and noted transhumanist.
Warlord.
Yes, let's not drop the warlord.
I'll take number four because the other one's really hard.
It's number four.
Good luck.
Chat GPT already knows my car and appliances and caught a safety recall.
When does AI run the whole household?
And that's from culture Isotope.
Cool name.
Very soon.
Very, very soon.
You know, Nate Bargatzi has an incredibly funny skit where, you know, the oven now, if you leave it on by mistake, has the intelligence to be aware that it's been burning for a long time.
And so it actually calls you.
So the oven calls and says, hey, it's the oven.
You left me on.
Like, well, can you turn yourself off?
No, I don't know how to do that, but I know how to call you and talk to you.
Like, that's the world we're moving into.
So the intelligence to run your whole household is definitely this year, the 2027.
The physical infrastructure, the robots, are going to lag a little bit, which is frustrating because when you go to a hotel and you open the door and it's a really good hotel and everything is spotless, that feeling of like, wow, I want to lie down and this is nice.
And then you come home a week later and you forgot to take out your trash and your laundry's still on the floor where you left it.
Like you get that other opposite feeling.
You're going to get that hotel clean feeling when you come home once the robots are in your house.
That's going to be a couple years later.
I cannot wait for that.
But the intelligence to run your whole household is definitely this calendar year.
I have to stick in a wedge here.
I think the first use of a humanoid robot is going to be to rearrange the furniture so the Roomba can do its thing.
That's back to it.
All right, Imad, number three, pal.
I'm number two, sorry.
Yeah, they're getting smart.
The Mattich robots are fantastic vacuum cleaner if anyone wants to try it.
The question is: would nationalized AI labs fail because government can't match private salaries and the talent would flee at Alvius 1017?
Well, at the start of the year, it seemed that way.
Again, billion-dollar salaries is what we got to, which probably is more than we've ever seen for anything.
But again, just to give an anecdote, I was talking to my head of reinforcement learning, and I was like, so how many researchers do we need to hire?
Because we started trading state-of-the-art models and we've hit state-of-the-art.
He's like, none.
I just want more GPUs and more tokens.
Sign of the times.
Well, because we're like, sure, we could hire someone for half a million bucks, million bucks, two million bucks.
But would I really get much further with tokens?
And I'd have to give them like millions of dollars of tokens anyway.
And we already know all the research that's happening thanks to our pipelines.
So I think really it's now if an AI lab is nationalized, it means like the chips are nationalized that the AI lab has.
And it only needs a handful of patriotic people to keep that at the edge because this is the bitter lesson.
The compute gives the results, especially once you understand the whole algorithmic design space, which basically every lab is understanding right now.
I can tell you, actually, from first-hand experience, in one of these organizations like you're describing, like your RLHF head, Ahmad, the next things people say are, well, why do I need any people at all then?
But then when you look at your overall cost structure, once the payroll is like 10 or 15% and the tokens are 85%, 90%, 95%, you don't want to eliminate the other people.
You love having them around.
They're great for brainstorming and they keep a culture.
But it becomes such a rounding error in the overall cost that you have no incentive to get rid of the remaining people.
And so you stabilize on a really fun, high-energy group of super efficient people and then many a billion AIs.
And that's where it kind of hits the table.
Salim, five, six, seven, 567 or eight.
Wait, you should pick one, Peter.
All right.
I'll do that.
Number five, will humans who choose not to merge with AI become a permanent underclass?
And that's from at Neil Mishra 5328.
And we've seen this before.
We've seen populations of individuals who choose not to use technology.
The Amish are obviously an example.
And will they be a permanent underclass?
It depends how you define that.
I mean, nobody forces us to use the technology we have.
We use it because it makes life more convenient.
But I think those individuals can continue in an agrarian society.
I mean, but will they choose not to use an iPhone or use a plow?
It depends on how far back they want to go.
They'll be a different class, but they'll be able to live out their lives.
And again, it's a matter of what's your objective.
If happiness comes from strolling through the garden and planting, I think you can have a truly happy life.
I'll leave it at that.
All right.
Who wants to go next?
Dave, over to you.
All right, I'll take number six because I've given entire presentations on this topic on many, many occasions.
Is the government tracking you more dangerous than Google tracking you since only the government can jail you?
That's from Durden Zero.
If the government knew everything about you that Google knows about you, it would be the most dangerous organization in the history of the world by far.
So it would be terrible if the government had that level of insight that Google has.
So it's far, far safer for it to exist at Google, but it is so much information that even it existing at Google should be of concern to everybody, I would think.
But that's just my opinion on it.
I can see Alex is chomping at the bit to take a counterpoint here.
I'll maybe just add a minor inflection, which is the government is not a monolith.
So it is possible for one part of the government, hypothetically, say the NSA, to, in principle, know everything about you just by dumping records into a data center somewhere, maybe in the mountain west somewhere.
And at the same time, some other part of the government, lacking, say, a FISA warrant, lacks the ability to query that database.
So it's possible for the government, I would argue, for one part of the government to be tracking you without maybe the more legally dangerous part of the government being able to use that information against you.
Let me have a point.
Actually, Salim, I'll jump over to you in a second.
That's such a great question, actually.
So we're going to rip on it, apparently.
But the government compartmentalizes information tremendously and does it well.
But people who work in the government are scared to death of the government.
If you're in a party that's not in power, they come after you like crazy.
And that's very different from Google, where Google is a monolithic actor.
It's got kind of a tight-knit culture.
It acts consistently over many, many years.
The government isn't anything like that.
So the government isn't particularly prone to becoming so dangerous with data that it can attack you because they know that the next administration will attack them.
And so it's deliberately kept relatively weak in this area.
And that's very good for society.
Sorry, Salim, go ahead.
A couple of quick points.
One is, I think, you know, something always in the U.S., people kind of rail against government a lot.
And I could understand if it's a totalitarian government or where you don't have option.
In many countries, you have no choice or say in government.
But in the U.S., government is for, by, of the people.
And every couple of years, you can vote people out and vote people in.
So where's the complaining when you're doing the choosing?
Is the fact that I've never quite figured out.
The part that I think is bigger, more dangerous related to this is again back to the US, because we have so much regulatory capture where the beef industry is writing legislation to now govern beef, then you basically have the worst of both worlds in the U.S.
in many cases.
You know, Alex, I started reading The Light of Other Days.
I'm just about finished with it.
Great Arthur C.
Clarke book.
And for those who haven't read it yet, you know, there's something that enables you to see anything, anywhere, anytime.
Wormholes.
Currently, wormholes.
Yes, worm cams.
And or look back in history, and it's a level of transparency that would scare the shit out of humanity today, for sure.
Let's go to you, Alex, next.
All right.
So I could pick either seven or eight.
Do you have a preference?
Let's go with seven.
All right.
So seven asks: if we still don't understand life and consciousness, there's the C word again.
Are biology and physics really cooked?
And yeah, I see what you did there with the username.
So I would say the question almost presupposes a given answer that may or may not be correct.
So understand life, what would it mean to understand life?
There are a few different maybe operationalizations of that that I could imagine.
For example, if we say pre-train a frontier model off of copious amounts of biological sequence data and multi-omics data, and maybe we have a conversation with it, maybe a little bit like how Levant at Anthropic is purportedly having conversations with unreleased internal anthropic models and getting to the root of whatever lies under the integers in number theory.
If we're finding like a universal unified field theory of life, is that what understand life means?
If so, I do expect that biology is going to get cooked in the sense of cooked.
We're going to find root theories underneath it.
But on the other hand, if this question is best understood as what happens if an irresistible force collides with an immovable object, I just think this is asking for a contradiction.
I do think that biology is going to get solved.
I do think that physics is going to get solved.
I do think that understanding life at its most foundational level is also imminent, as in the next few years.
And consciousness, to the extent, again, looking at you, Selim, whether you're a dualist or not, and for the record, I'm not a dualist, I do think we will understand the nature of whatever consciousness is, whether it ends up at the end of the day being a purely computational effect, maybe some sort of system-level self-awareness or recursion, or whether there turns out to be fundamentally new and surprising biology, or even as this question I think is presupposing, if there's any new physics or biophysics underneath what we refer to casually as consciousness.
I think we're going to find out about it in the next few years, and I think we're going to understand it.
That is exciting.
Imad, number eight for you.
Yeah, I'd agree with Alex.
They're nearly there.
I think the AI is approximating reality, and we're going to find the equation on the other side.
If we can upload a human mind into AI, will we also be able to download AI intelligence into our brains?
That's at Edward N8F6Y.
Yes, I think is the answer.
I mean, you have output PCI, you'll have input BCI soon, I'm sure.
And we do that every day with our eyes, you know?
And I think what you're seeing as people are making these games, this music, the music videos, all the stuff, the UIs, the barrier between the human and the intelligence is dropping dramatically.
And the AI will figure out the best way for you to interact, be that visual, audio, or hooked directly into your brain matrix style.
And that's kind of crazy when you think about it.
But that's the future that's coming, I think, within the next five to ten years, at the very least.
All right.
Thank you, Imod.
If you've got outro music video for us, send it to us.
Media at diamandis.com and let's enjoy this piece coming to you from Inner Awareness Media called What If We All Thrive?
Good health makes room for tales we've yet to tell.
Shared laughter is the gift of living well.
Machines release the weight we used to bear.
Give space for grace, creation, love, and care.
Who gains, who pays?
Can all of us be free?
Abundance leaves a place for you and me.
Small piece of seeds that shape the world today.
We leave with courage for our part to play.
What will we do with all this precious time?
Who will we lift along the hill we climb?
Leave a door open, let a dream come through.
The next great question might just come from you.
Moonshots, see our dreams take flight.
One giant leap, we all can thrive.
Our future shines bright.
Great time to be alive.
One giant leap, we all can thrive.
It's a great time to be alive.
All right, thank you for that video to send us off on the day.
Gentlemen, I love your news.
Dancing in the ball.
I saw that.
That was inevitable.
Have you been cloning?
I guess they say go fork yourself.
Yes.
No.
All right, gents.
Have an awesome day.
Some people just see groceries.
We see memorable holiday dinners.
With Smith's delivery and pickup, your holiday favorites are just a few clicks away.
And right now, you can get unlimited free delivery and pickup on orders of just $15 or more.
It's an easy way to save on everything from fresh ingredients to seasonal favorites, all picked with care and backed by the quality you can trust.
More holiday magic, fewer holiday errands.
Smith's fresh for everyone.
Restrictions apply.
See site for details.
