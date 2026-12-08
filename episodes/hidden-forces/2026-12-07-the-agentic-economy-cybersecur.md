---
record_id: "podcast:ff59edeb-de4b-4ad8-82d4-610f7b5f7471"
episode_id: ff59edeb-de4b-4ad8-82d4-610f7b5f7471
title: "The Agentic Economy, Cybersecurity, and the AI Risk Trade | Adam Butler"
podcast_title: Hidden Forces
url: "https://pocketcasts.com/podcast/hidden-forces/a53d8b10-d5ba-0134-ebdd-4114446340cb/the-agentic-economy-cybersecurity-and-the-ai-risk-trade-adam-butler/ff59edeb-de4b-4ad8-82d4-610f7b5f7471"
audio_url: "https://pocketcasts.com/podcast/hidden-forces/a53d8b10-d5ba-0134-ebdd-4114446340cb/the-agentic-economy-cybersecurity-and-the-ai-risk-trade-adam-butler/ff59edeb-de4b-4ad8-82d4-610f7b5f7471"
feed_guid: null
feed_url: "https://rss.libsyn.com/shows/91567/destinations/457899.xml"
published_at: null
published_local_date: null
played_date: 2026-12-07
played_at: "2026-12-07T12:00:00Z"
play_count: 1
duration_seconds: 1020
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 1
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: youtube-captions
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 0a2897f2d54c2ef17959094f5d81f7baa034e78a6226357a54a74192a2b7128e
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [primary-source-video, "system:<area>", "system:cognitive", "system:immune", "condition:cognitive-symptoms"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Adam Butler — a quantitative/systematic investment manager who runs multiple quant strategies — describes a workflow in which essentially everything routes through models: Claude drafts emails with attachments, posts to Slack, creates and tags tasks in Notion, and agents summarize task state and decompose work into subtasks that deep-link into the right cloud session, Slack channel, or pre-opened email draft. He built a custom lip-sync model plus a UI wrapper in about an hour (to solve a colleague who talks aloud to his machine and annoys the rest of the office), and stresses that the real moat is unglamorous infrastructure: models must know where futures, securities, and macro data live, how the S3 repository is organized, where the simulation and ML architectures sit, plus hooks, guardrails, and promotion thresholds so only findings above a defined bar reach his attention. He dispatches agent fleets to "hill climb" research branches, has a backlog of roughly a dozen productive research briefs, and says the binding constraint is no longer model capability but the humans who must independently verify, validate, and reproduce results in their own code before anything goes live — a constraint he considers structural and permanent, driven by liability (a human is held responsible for errors) and "algorithm aversion," the asymmetry between latitude granted to human error versus machine error. He cites Waymo's fatal-accident rate per driver-hour as a small fraction of human drivers, while conceding people won't accept it. On judgment, he argues a well-prompted model answers "should I buy gold here?" better than 99% of macro analysts but reports ~50.1% confidence — the correct maximum for an unknowable question — whereas humans become massively overconfident; he therefore mocks AI existential-risk "poom" percentages (Hinton's included) as absurd, calls the economics of AI a scam while insisting capabilities are not, says the frontier compounds geometrically against human linear intuition so he can't forecast six months out, rates Claude Opus ~99th-percentile "conscientious," and characterizes Silicon Valley as a deifying religion ("building the machine god," transhumanism/extropianism dressed as physics) whose leaders have below-average social-emotional intelligence. The host raises real-time Zoom self-editing patents, his own cognition/attention/social-relationship degradation, and the missing discussion of power — the transcript cuts off mid-sentence there, and the promised cybersecurity and "agentic economy" segments are absent from the supplied text.

For the user, the transferable moves are: (1) budget for infrastructure, not prompts — map your data sources, build guardrails and hooks, and define explicit thresholds for what agent output is allowed to interrupt you, since Butler's three years of accumulated scaffolding is what makes his agent fleets usable and starting from scratch is not comparable; (2) assume human validation, not model capability, is your throughput ceiling, and treat verification/reproduction cost as the thing to engineer down (or accept a permanently capped research pipeline); (3) use models as calibration instruments rather than answer machines — ask "what is unknowable here and what is the maximum defensible confidence?" instead of "what should I do," and audit whether your own stated confidence survives a conversation with a human expert; (4) on token economics, the host's experience of exhausting three Ultra-tier plans (Gemini and OpenAI) while finding Sonnet sufficient for most work suggests running a cost-per-useful-output test before defaulting to frontier models; (5) take seriously Butler's and the host's self-reported downsides — degraded attention, altered cognition, reduced interest in relating to people, and the "aristocrat" aspiration displaced by compulsive building — and consider deliberate friction (the in-person, no-device practices both describe) as a designed countermeasure rather than a preference. Open questions worth pursuing: whether liability rules or algorithm-aversion research could shift the human-in-the-loop constraint; how to structure threshold criteria so agent fleets self-triage; whether the Waymo-per-driver-hour evidence holds outside controlled environments; and the truncated second half of the episode on the agentic economy, cybersecurity, and the "AI risk trade," which the supplied material does not cover.

## Transcript

[00:00:00] Adam Butler, welcome back to Hidden
[00:00:04] Forces.
[00:00:04] >> Man, it's great to be here.
[00:00:06] >> Yeah, we are recording this in Miami at
[00:00:08] Grove Podcast Studios, which is hosting
[00:00:11] us for this recording. And it is the
[00:00:13] first inerson recording that I've done
[00:00:15] since I can't even remember, but we're
[00:00:17] just commenting about how awesome it is
[00:00:18] to do it in person. Although, you were
[00:00:20] you said you were a bit shy.
[00:00:21] >> Yeah. Well, I I barely leave my house,
[00:00:23] you know, like I've got a pool in the
[00:00:24] back. I I do laps. I uh work from home.
[00:00:27] I do Zoom. you know, it like we just
[00:00:29] started going in the office a couple
[00:00:31] months ago. It's strange. I spent years
[00:00:34] just working at home and so it's good to
[00:00:36] get out again.
[00:00:37] >> Yeah, I feel like that's kind of also
[00:00:38] the we'll get into our conversation
[00:00:40] today and we're here also because um I
[00:00:42] host a dinner in Miami every year for
[00:00:44] the Jingus community and you're going to
[00:00:45] be there tonight and I I was just
[00:00:48] thinking that like I think part of the
[00:00:50] problem is that and it's not just in
[00:00:51] podcasting or you know this you know
[00:00:53] niche thing. In general, we have become
[00:00:56] a convenienceoriented society and so
[00:00:58] things that you know have quote friction
[00:01:01] >> um are things that we are less likely to
[00:01:03] do even though those things are often
[00:01:04] times the most rewarding.
[00:01:06] >> No, I think that's true though there's a
[00:01:09] lot of friction and a lot of frustration
[00:01:10] too. So I mean I live in a small island.
[00:01:14] 10 minutes away is a long way.
[00:01:16] Everything's within easy reach. It's
[00:01:18] amazing how quickly you get used to
[00:01:19] that.
[00:01:20] >> Yeah. [laughter] The other good thing
[00:01:21] about doing inerson recordings is that
[00:01:23] you can take the measure of a person. We
[00:01:25] already know each other. So that's not
[00:01:27] really the issue.
[00:01:27] >> Yeah.
[00:01:28] >> But when I had my studio in New York, uh
[00:01:30] when I first launched the program,
[00:01:32] everything was in person. And I was
[00:01:33] telling you that I demanded everything
[00:01:34] to be in person in part because I was
[00:01:35] like, if I'm going to do a podcast and
[00:01:37] I'm going to go through all this trouble
[00:01:38] and I'm going to prepare and spend all
[00:01:40] this time reading your books, like I
[00:01:41] want to meet you.
[00:01:42] >> Especially if you're like the Secretary
[00:01:43] of Defense, as was the case with Ash
[00:01:45] Carter or Howard Marx or a lot of the
[00:01:47] guests that I had on. Yeah. It's like I
[00:01:49] get to actually meet you and that
[00:01:50] cementss the relationship in a way that
[00:01:52] >> that's the thing like in person that's
[00:01:54] the thing too and I wonder this is not
[00:01:57] why I brought you here but let's go with
[00:01:58] it. I wonder also like if in-person
[00:02:02] relationships will become more important
[00:02:05] in this world today as the digital
[00:02:07] realms becomes increasingly um
[00:02:10] indifferentiatable or like where you
[00:02:12] know deep fakes and I don't know if you
[00:02:16] saw this like Google I think it was
[00:02:17] Google that um is uh is trying to get a
[00:02:21] patent for a technology that basically
[00:02:24] allows you in real time to edit yourself
[00:02:26] over Zoom so that you actually change
[00:02:28] what you day
[00:02:31] in real time. I guess you just give it
[00:02:32] instructions. You give the model
[00:02:33] instructions and it dynamically adapts.
[00:02:35] >> It dynamically somehow so that the other
[00:02:37] person is actually zooming with you and
[00:02:39] they're not actually you sound smarter
[00:02:41] than you are.
[00:02:42] >> Yeah. Sure. Yeah.
[00:02:42] >> So like at what point will that
[00:02:44] technology get so good that it takes
[00:02:46] away the alpha or like the unique things
[00:02:49] that each person has that they've worked
[00:02:50] toward.
[00:02:51] >> Yeah.
[00:02:51] >> Where like people start migrating to in
[00:02:53] person. In my view, the minute an idea
[00:02:57] becomes wellformed now, the time to
[00:03:01] alpha decay is
[00:03:04] very very minimal. Like it's just
[00:03:05] astonishing. If you've got a hill that
[00:03:07] that AI can climb, you can get the AI to
[00:03:10] build
[00:03:11] >> the AI for you and all the
[00:03:13] infrastructure that you need to train it
[00:03:15] >> overnight. I've I've trained my own
[00:03:17] models. I was just I was just training a
[00:03:19] customized lip sync model because I
[00:03:21] noticed that we're in the office.
[00:03:23] There's three of us and one of us was
[00:03:27] used to being in the office alone. He
[00:03:29] talks to his machine. His machine talks
[00:03:30] to him all the time. That's how he
[00:03:32] chooses to interface with the machine.
[00:03:33] Our other partner hates that. Absolutely
[00:03:35] drives him nuts. So, I'm thinking, well,
[00:03:38] if he could just lip sync to the machine
[00:03:40] and have headphones on, that actually
[00:03:42] solves all problems. He can continue to
[00:03:44] dictate that's his preference
[00:03:46] >> and he's not disturbing anyone else in
[00:03:48] the office. So, I just I'm like, "Okay,
[00:03:50] Claude, spin up a lip sync model that I
[00:03:53] can fine-tune." Oh, and build an app
[00:03:55] around it because I don't want to have
[00:03:56] to like do all this from using computer
[00:03:59] language. I want to be able to do it
[00:04:00] with a UI interface
[00:04:02] >> and it just built it for me and then I
[00:04:03] trained it in like an hour. So like of
[00:04:06] all my friends, you were like maybe the
[00:04:08] earliest or like one of the earliest in
[00:04:10] using these models and especially coding
[00:04:12] and a lot of this stuff like what has
[00:04:14] been your experience
[00:04:15] >> overall this the the speed of change uh
[00:04:18] of improvement of these models um what
[00:04:21] they're capable of doing how they've
[00:04:23] changed your life how they've changed
[00:04:24] your work as an investor.
[00:04:26] >> I mean everything for me has changed.
[00:04:27] Everything for me goes through models. I
[00:04:30] I barely even write emails through email
[00:04:34] anymore. I typically will have claw
[00:04:36] draft and then I'll go in, it'll be
[00:04:37] there'll be a draft and there'll be a
[00:04:39] couple of files attached and I'll edit
[00:04:41] it and it'll go out. Um, Slack messages,
[00:04:45] I have Claude drop Slack messages with
[00:04:48] files. Um, Notion, Claude interfaces
[00:04:51] with notion and creates tasks and notes
[00:04:53] and tags others who need to be included
[00:04:56] in projects. Uh, I have a bunch of
[00:05:00] utilities that I built that allows me to
[00:05:02] interface with various cloud instances
[00:05:05] on my machine remotely, but it's as if
[00:05:08] I'm on my machine. And I've got a work
[00:05:11] desk that aggregates all of the
[00:05:14] information that's coming at me through
[00:05:15] email, Slack, notion, and through the
[00:05:18] sessions that I'm running that and then
[00:05:21] claude and other algorithms kind of
[00:05:23] prioritize the tasks and organize them.
[00:05:26] So it knows that this task in notion is
[00:05:29] related to this uh codec session is
[00:05:32] related to this email and it all they
[00:05:35] all fall under that one kind of project
[00:05:38] with a list of tasks and then I have
[00:05:40] claude agents that summarize the state
[00:05:43] of each of the tasks and and then divide
[00:05:45] it up into subtasks. Here's what's next.
[00:05:48] So I can really easily click, okay, now
[00:05:51] it brings me into a cloud session with
[00:05:53] all the context I need in order to
[00:05:55] complete that subtask or it brings me to
[00:05:57] the notion note or it brings me to the
[00:05:59] Slack channel or it uh drafts an email
[00:06:02] and opens the email for me. So all of
[00:06:04] those things are all kind of automated
[00:06:06] with minimal friction. So it's like it's
[00:06:09] a combination of executive function,
[00:06:11] productivity, creativity, all of it is
[00:06:13] orchestrated now with and every step is
[00:06:17] how do I minimize friction and maximize
[00:06:19] my capacities.
[00:06:21] >> So I have so many questions that um this
[00:06:23] opens up. How [clears throat] many hours
[00:06:25] would you say and I I understand that
[00:06:26] the hours that you freed up some of that
[00:06:28] time or maybe all of that time you have
[00:06:30] devoted to doing other things but just
[00:06:32] let's just focus on the time that you
[00:06:33] freed up initially. Yeah. Like how many
[00:06:35] hours do you feel like you actually
[00:06:36] freed up from your life that you were
[00:06:38] spending before doing things yourself?
[00:06:40] >> Zero. I'm consuming way more hours.
[00:06:42] >> No, no, no. That's not what I mean
[00:06:43] again. So what I'm saying is like like
[00:06:45] you spent a bunch of time doing a bunch
[00:06:47] of stuff that now gets automated.
[00:06:48] >> Yeah.
[00:06:49] >> Right. And you're allocating that time
[00:06:50] towards other things now. What I'm
[00:06:51] saying is how many of those how much of
[00:06:54] that time is [clears throat] no longer
[00:06:55] being spent on those things.
[00:06:57] >> Yeah. So I think what you're asking is
[00:06:59] what is the productivity boost?
[00:07:01] >> Yeah. Yes.
[00:07:02] >> But in terms of hours in a way that
[00:07:03] people can understand like for me for
[00:07:04] example like it used to [clears throat]
[00:07:05] take days to do all my post-production
[00:07:08] work.
[00:07:08] >> Now it takes two hours.
[00:07:10] >> Yeah. So I mean it's hard for me to
[00:07:12] answer because I just I automate
[00:07:16] something and then I fill the free time
[00:07:18] with a a more complex aspirational task.
[00:07:22] Right? So I've constantly got a a flow
[00:07:26] of ideas that I want to explore things I
[00:07:28] want to build. And so as I'm automating
[00:07:30] one thing, all that's doing is just
[00:07:31] freeing up time for me to to dive into
[00:07:34] something that is more like what's an
[00:07:36] example of that like what are you diving
[00:07:37] into? Because for me so much of for me
[00:07:40] uh so much of the benefit is actually I
[00:07:43] don't do enough um sort of business
[00:07:46] productive tasks. I actually am someone
[00:07:48] that really likes having the time to
[00:07:50] contemplate and think. Now, a lot of my
[00:07:51] time unfortunately has been spent um
[00:07:53] fortunately or unfortunately on a lot of
[00:07:56] the stuff that you and I have been
[00:07:57] talking about like home related things
[00:07:58] that we'll have a chance to get into
[00:07:59] maybe because it's actually a great
[00:08:01] example of where I've been able to use
[00:08:03] >> Claude in particular to help me.
[00:08:05] >> Um but but if I could have like my ideal
[00:08:07] world would be one in which I could be
[00:08:08] like basically a kind of aristocrat, a
[00:08:11] wealthy aristocrat where I get to sit
[00:08:13] around and read books, contemplate and
[00:08:15] then having conversations once a week or
[00:08:17] twice a week or whatever. Um but it
[00:08:19] sounds like for you freeing up that time
[00:08:21] is more about like doing more
[00:08:23] productivity heavy tasks. So give me an
[00:08:25] example like what you spend your time on
[00:08:27] now.
[00:08:27] >> So first of all 10 years ago I would
[00:08:29] have had the same aspiration to be an
[00:08:31] aristocrat have more time to read and
[00:08:32] have you know wonderful enriching
[00:08:35] thoughtful chats with others. Now I'm
[00:08:38] completely obsessed with just building
[00:08:39] stuff and and which is a common symptom
[00:08:42] by the way of like you know the this
[00:08:45] technology it makes you want to be more
[00:08:46] productive. Look at all the stuff I can
[00:08:48] do and I can automate and I can send my
[00:08:50] agents out to the world and they're
[00:08:51] doing all this stuff while I'm busy
[00:08:53] thinking about new things that I want
[00:08:54] them to do.
[00:08:55] >> Exactly. Yeah. And and by the way, I
[00:08:56] think there are major drawbacks to this
[00:08:58] and I definitely have noticed changes in
[00:09:00] my cognition and my attention and
[00:09:03] my interest in relating to others for
[00:09:05] example
[00:09:14] that's what I want to be working on,
[00:09:15] right? And so striking that balance
[00:09:17] becomes harder and harder for me. And
[00:09:18] now as it as I build things that extend
[00:09:21] into like I can do everything on my
[00:09:23] phone now, right? So even when I'm like
[00:09:25] away from my computer, I'm able to make
[00:09:27] tremendous progress on stuff. So So as
[00:09:29] an example, um
[00:09:32] I have a lot there's a lot of just sort
[00:09:34] of basic administrative sales marketing
[00:09:36] tasks. a lot of is content curation or
[00:09:38] organizing things or you know there's
[00:09:41] information that's coming in about who's
[00:09:43] reading the the material on the website.
[00:09:46] There's just you're constantly bombarded
[00:09:47] with information and you need to
[00:09:49] translate that into value ad for the
[00:09:52] other members of the team. Right? So a
[00:09:54] lot of it is recognizing from
[00:09:56] conversations the points of friction for
[00:09:58] other members of the team and then
[00:10:00] building tools and then embedding those
[00:10:02] tools in the AI uh organization that
[00:10:06] they're all interacting with so that the
[00:10:10] answers and not just like an answer but
[00:10:12] a verified answer with strict providence
[00:10:16] is at their fingertips so they can be
[00:10:19] much more productive. Okay. So that's
[00:10:21] that's one area that I spend a lot of my
[00:10:24] time on. And then there's the like my my
[00:10:27] primary business is investment
[00:10:29] management and specifically quantitative
[00:10:31] systematic investment management. And so
[00:10:33] we run a a variety of quantitative
[00:10:36] strategies.
[00:10:37] Every new model that comes out, I'm
[00:10:39] trying to stretch its legs. Right?
[00:10:42] Here's here's the way that we currently
[00:10:43] do things. What am I overlooking?
[00:10:46] >> Um let's focus on minimizing trading
[00:10:49] frictions. Let's minimize let minimize
[00:10:52] tracking error. Let's figure out how to
[00:10:54] reverse engineer this investment
[00:10:56] strategy because it might be
[00:10:57] complimentary to the ones that we
[00:10:58] already run etc.
[00:11:00] >> These are insights that you're driving
[00:11:01] while in dialogue with a large language
[00:11:03] model.
[00:11:03] >> Yeah, that's right. Exactly. But but in
[00:11:05] order to be able to do that effectively,
[00:11:06] you've got to build an enormous set of
[00:11:09] infrastructure so that the the models
[00:11:11] are aware of all of the tools and
[00:11:13] constraints and guard rails that it
[00:11:16] needs to operate within. Right? So for
[00:11:19] systematic investment research, it'll go
[00:11:22] build its own harness, but there's
[00:11:24] there's an infinite variety of tiny
[00:11:27] little mistakes
[00:11:29] >> that it can make along the way that make
[00:11:31] the results unreliable for the way that
[00:11:34] we make have decisions, right? It also
[00:11:36] needs to know where the data is. It has
[00:11:38] to know where the futures data is, where
[00:11:40] the securities data is, where the
[00:11:41] economics data is. It's like how the
[00:11:44] organization of our S3 data repository.
[00:11:47] It's got to know where the simulation
[00:11:50] architecture is, where the machine
[00:11:52] learning architecture is. Like there's
[00:11:54] all the stuff that you kind of need to
[00:11:55] set up. And then you need to set up
[00:11:56] hooks and guardrails to make sure that
[00:11:58] it doesn't go off the track. If you set
[00:12:00] those up properly, the models can
[00:12:03] automatically ideulate and then dispatch
[00:12:06] agents, agent fleets in some cases to go
[00:12:10] and and you know hill climb on those
[00:12:13] different ideas, right? And they all
[00:12:15] become different branches and then one
[00:12:18] that discovers something, you need to
[00:12:20] set criteria and thresholds. What is
[00:12:22] useful enough for you to raise it to my
[00:12:25] attention? Because a lot of them are
[00:12:26] unproductive. So they go off and they do
[00:12:28] work. They're unproductive. They don't
[00:12:30] meet a threshold. They don't come back
[00:12:31] into my attention. Some small fraction.
[00:12:33] They go off and do work. Oh, they came
[00:12:35] up with something that could be
[00:12:36] complimentary. I've defined thresholds
[00:12:38] that make that relevant. And then they
[00:12:40] raise it to my attention again and they
[00:12:41] become new branches. Right? So there's
[00:12:44] there's an enormous amount of
[00:12:45] infrastructure in the background that
[00:12:47] needs to be built and that I spent time
[00:12:49] building over time and making a lot of
[00:12:52] mistakes building that allow all of this
[00:12:54] to happen. And you see starting from
[00:12:57] scratch, you can't be as productive as
[00:12:59] you can be after three years of inter
[00:13:01] interacting with the with the tools,
[00:13:03] learning where their weaknesses are and
[00:13:04] where they go off track.
[00:13:06] >> Um, how many people do you feel like
[00:13:08] have many people what percentage of the
[00:13:10] population do you think is where you are
[00:13:12] like 0.1% less?
[00:13:15] >> Yeah. I mean a very very very small
[00:13:18] percentage. I don't I don't know anyone
[00:13:20] personally. I I I follow some guys on
[00:13:22] Twitter, for example, that are well
[00:13:25] ahead of me.
[00:13:26] >> It blows my mind. Does it blow your mind
[00:13:27] when you hear people on Twitter talking
[00:13:29] about how like AI is like a scam
[00:13:31] essentially that it's like it's not
[00:13:33] real.
[00:13:33] >> Well, see, the problem for me, there's
[00:13:35] several layers to that, right? For me,
[00:13:36] the economics of AI are a scam.
[00:13:39] >> I'm not talking about the economics. I'm
[00:13:40] talking about the technology itself and
[00:13:42] the and but also the productivity.
[00:13:45] Yeah. Again, layers, right? the
[00:13:47] capabilities of AI, no question to me
[00:13:49] that they're not a scam. Okay, the and
[00:13:52] the frontier is is expanding at a
[00:13:54] geometric rate.
[00:13:56] >> So, our ability to forecast or intuitit
[00:14:01] what the AIS will be able to do in three
[00:14:02] months or six months, we just don't have
[00:14:04] it because we're built for linear
[00:14:06] extrapolation and the models compound at
[00:14:07] geometric rates. So I I found even
[00:14:10] myself at at the frontier constantly, I
[00:14:12] have no grasp of the of the ways that
[00:14:17] models will be stronger three months
[00:14:18] from now or six months from now. They
[00:14:20] come out, my Twitter feed is basically
[00:14:23] full of guys who ideulate and take the
[00:14:27] the tools in new directions. they plant
[00:14:30] seeds for me or they provide the
[00:14:32] groundwork that I can go and pull a
[00:14:33] GitHub repo and say, "Okay, I want to
[00:14:36] build something that expands on the work
[00:14:39] that this guy's done, but in this domain
[00:14:42] because I think that's unexplored and
[00:14:43] it's going to be useful for me or what
[00:14:45] have you." Right? So like for me that's
[00:14:48] that's a huge one. How would you say
[00:14:51] that this has impacted your how is how
[00:14:53] has this materially impacted your
[00:14:56] success as an investor? How has it both
[00:14:59] materally impacted the process? I don't
[00:15:03] necessarily want I'm not necessarily
[00:15:04] asking for the details which you already
[00:15:06] sort of elaborated on, but like in terms
[00:15:09] of like
[00:15:10] um well I guess a little bit
[00:15:12] intellectually how has it impacted your
[00:15:13] process and then how has it materally
[00:15:15] impacted or has it your results? It's
[00:15:18] profoundly expanded the the depth and
[00:15:22] breadth of ideas that I can explore
[00:15:25] and I use that all the time and I have a
[00:15:28] backlog of probably at this point maybe
[00:15:31] a dozen different um research briefs for
[00:15:35] example on different research branches
[00:15:38] that yielded productive fruit that I
[00:15:41] want to move into production. The
[00:15:43] challenge is that there is a traditional
[00:15:47] structure of moving things into
[00:15:48] production and it it goes through humans
[00:15:52] who need to verify, validate, oftentimes
[00:15:56] reproduce the results using their own
[00:15:58] code on their own harness in order for
[00:16:02] it to meet the criteria. And I think
[00:16:05] that this is a productive workflow, but
[00:16:09] it also means that the humans in the
[00:16:10] loop are the binding constraint. So the
[00:16:12] the research opportunities continue to
[00:16:14] pile up on my end. I have a workflow
[00:16:17] that builds briefs that ex you know and
[00:16:21] then packages the code that I use to
[00:16:22] build the briefs and then ships them to
[00:16:26] research. But there's no research
[00:16:28] bandwidth to digest the amount of work
[00:16:30] that I'm able to do because the ability
[00:16:33] to produce the work through the machine
[00:16:36] is just vastly more productive than the
[00:16:41] humans have time to to vet them on the
[00:16:43] other side. So this is why I say the
[00:16:46] idea of how the AI is is changing
[00:16:49] business and how it alters productivity
[00:16:53] is disconnected from the rate at which
[00:16:56] the models are improving in their
[00:16:58] capabilities because ultimately
[00:17:00] >> there are workflows that flow through
[00:17:02] humans and those workflows end up just
[00:17:05] being the the binding constraint on on
[00:17:07] progress.
[00:17:08] >> So interesting. Um I have actually a few
[00:17:11] questions related to exactly that. the
[00:17:13] the idea that there are binding
[00:17:15] constraints and what are they? Um, for
[00:17:18] example, like in the physical world, um,
[00:17:22] I'll just bring this up for a second. I
[00:17:24] don't want to dive into it, but like,
[00:17:25] you know, for example, I've been working
[00:17:26] on a lot of different home projects. One
[00:17:28] of them has been a backup water system
[00:17:29] for the home because of my concerns
[00:17:30] about not just the grid, but also
[00:17:32] municipal water systems related to some
[00:17:34] of what we're going to talk about today.
[00:17:36] >> Um, and one of the binding constraints
[00:17:38] there is regulation,
[00:17:39] >> right? you know, there's like tons of
[00:17:41] regulation and like autonomous driving
[00:17:43] vehicles is a great example of where
[00:17:44] like local regulations are a binding
[00:17:47] constraint beyond simply what the
[00:17:49] technology can allow?
[00:17:50] >> Absolutely.
[00:17:51] >> Um, but when it comes to like
[00:17:52] specifically the human role, um, what
[00:17:56] are the binding constraints currently
[00:17:58] and do you believe that any of those are
[00:18:02] structural and are not going away at the
[00:18:04] very least in the current uh,
[00:18:07] architecture of AI systems? Yeah, I mean
[00:18:09] I think all of them are structural and I
[00:18:10] don't think any of them are going away
[00:18:12] anytime soon. Um,
[00:18:13] >> give me some examples.
[00:18:14] >> Well, I mean, for for my everyday work,
[00:18:16] like I said, a human needs to validate
[00:18:20] and the work that I produced with the AI
[00:18:23] in order for it to be considered to go
[00:18:24] live in any of our strategies.
[00:18:26] >> Why is that simply because you want to
[00:18:27] have control or is it something about
[00:18:30] the value that you provide to the
[00:18:32] process? And if so, what is that value?
[00:18:34] It's because ultimately a human will be
[00:18:36] held liable if there's a mistake, right?
[00:18:38] Like the the driving cars is actually
[00:18:40] the perfect example. We both know that
[00:18:43] now autonomous driven cars are much
[00:18:46] safer if you want to measure safety as
[00:18:50] the number of of uh road accidents
[00:18:52] leading to death, right? But
[00:18:55] >> do we have enough data to know that that
[00:18:56] that's true?
[00:18:57] >> Oh yeah. Abundant studies demonstrate
[00:18:59] this
[00:19:00] >> in controlled environments, right?
[00:19:02] Right. I mean, you can't just
[00:19:03] environment. You can't just have an I
[00:19:04] mean, we're not talking about autonomous
[00:19:06] cars driving from here to, I don't know,
[00:19:09] Utah.
[00:19:10] >> But look at look at Okay, look at Whimo.
[00:19:12] The number of fatal road accidents from
[00:19:15] from Whimo uh versus from other drivers
[00:19:20] holding constant the number of driver
[00:19:22] hours.
[00:19:24] >> It's a small fraction. We have there's
[00:19:26] many many examples like that. Okay. that
[00:19:28] the overall arcing phenomenon here is
[00:19:30] called algorithm aversion. I have faced
[00:19:34] this in my business since you know I
[00:19:38] started building systematic strategies.
[00:19:40] People just give a huge amount of
[00:19:43] latitude
[00:19:44] >> to humans to make errors. The second you
[00:19:47] delegate decision-m to a machine and the
[00:19:50] machine makes an error, the the latitude
[00:19:52] that humans will grant to that is a very
[00:19:55] small fraction.
[00:19:55] >> Why do you think that is?
[00:20:00] I mean, honestly, I don't know. I don't
[00:20:03] I don't really suffer from it. So, I
[00:20:05] have a hard time with theory of mind.
[00:20:07] >> Is it that you can't interrogate the
[00:20:08] algorithm to understand why it made a
[00:20:10] mistake? And if you could understand why
[00:20:12] the mistake happened and you could
[00:20:14] rectify it, that would make you feel
[00:20:17] better.
[00:20:18] Of course, you can't rectify it after
[00:20:19] the fact if you died in a car accident.
[00:20:22] But I Yeah. Again, I don't I don't think
[00:20:24] so. I I think it's I think
[00:20:26] understandability or interpretability it
[00:20:28] matters but there's lots of algorithms
[00:20:31] that are simple and highly interpretive
[00:20:34] and people would be just as angry and
[00:20:37] give just as little latitude to errors
[00:20:39] that arise from those algorithms as they
[00:20:42] would from more complex ones. It's
[00:20:44] really interesting because I'm I'm
[00:20:45] thinking about it too. Like there is
[00:20:46] something really awful about dying
[00:20:48] because of a an error that a machine
[00:20:53] made that I could have predicted
[00:20:55] statistically in a large data set and I
[00:20:58] just happen to be the one person that
[00:21:00] dies as a result of it. There's
[00:21:02] something about that that feels much
[00:21:04] worse than dying in an unexplainable
[00:21:06] kind of like just cosmic event of two
[00:21:10] humans colliding.
[00:21:11] >> Yeah. I I don't I don't really suffer
[00:21:13] from from that dissonance, right? So
[00:21:15] like I have a very you don't I have a
[00:21:18] challenging time with theory of mind on
[00:21:19] that, right?
[00:21:20] >> But but there's clearly something there
[00:21:22] and it translates
[00:21:24] everywhere and it because algorithms are
[00:21:27] becoming so pervasive.
[00:21:29] This will become a core source of
[00:21:31] friction in every vertical.
[00:21:33] >> Okay, let's go back to what makes the
[00:21:36] human um important or difficult to
[00:21:40] eliminate. Let's get rid of liability.
[00:21:41] Let's say liability is not an issue.
[00:21:43] >> I think it's also just different humans
[00:21:46] have different levels of comfort with
[00:21:47] the technology. You know, like I've been
[00:21:48] using it for long enough that I have I
[00:21:51] think I have as strong a sense of where
[00:21:55] models are weak and strong and which
[00:21:57] models are weak and strong at different
[00:21:59] things as most others. When I hand off
[00:22:03] work to people who have been more
[00:22:05] reticent about employing models, who who
[00:22:08] wanted to stick with their own
[00:22:11] coding and research
[00:22:13] um efforts instead of migrating a lot of
[00:22:16] those tasks to models much sooner.
[00:22:18] There's just a there's way less comfort
[00:22:20] and confidence in the outputs of models.
[00:22:22] It gets more comfortable as I when I
[00:22:26] hand over work. And to be fair, when I
[00:22:28] used to hand over work where I was out
[00:22:31] over my skis on the work and the models
[00:22:34] were less capable and less
[00:22:35] conscientious, there were mistakes. And
[00:22:38] so when you when when you start handing
[00:22:41] off things with mistakes,
[00:22:44] then you're immediately undermining
[00:22:45] confidence. And it takes a lot longer to
[00:22:48] build that back when the models get more
[00:22:50] capable and more conscientious. Like I
[00:22:52] think the models now are 99th% not all
[00:22:56] of them but for example I put sort of
[00:22:57] claude opus as 99th percentile
[00:23:02] uh conscientious on a human scale of
[00:23:04] conscientiousness. Okay. It just doesn't
[00:23:06] make errors. All right.
[00:23:08] >> What are you using open mostly for
[00:23:09] coding?
[00:23:11] >> Yeah I use it for coding for ideulating
[00:23:13] for writing.
[00:23:14] >> It's been a while since I used um the
[00:23:16] sort of most advanced models. At some
[00:23:18] point I stopped using them because for
[00:23:19] the stuff that I do I find that like
[00:23:21] actually like sonnet works better
[00:23:24] >> for a lot of the conversational stuff.
[00:23:25] I'm not sure if that's still true or why
[00:23:27] that's true.
[00:23:28] >> Yeah, I would be surprised. I I mean I'd
[00:23:31] love to have a conversation about that.
[00:23:33] >> It's expensive to find out that's the
[00:23:34] problem. Like I'd be happy to experiment
[00:23:35] with it, but like I run I run down my
[00:23:38] tokens much faster.
[00:23:39] >> Well, yeah, but so you don't have a you
[00:23:41] don't have a monthly subscription plan.
[00:23:42] I have a monthly sub subs subscription
[00:23:44] plan, but I still run at least my
[00:23:46] experience was I would run out of
[00:23:47] tokens.
[00:23:48] >> Yeah. Okay. Yeah. I mean, I have
[00:23:49] >> I mean I spent a lot of time talking
[00:23:51] when I was doing it or like you know we
[00:23:53] do all our post-production work using
[00:23:55] Claude. Yeah. So maybe that's why
[00:23:57] >> I I have three ultra plans, one
[00:24:02] >> a Gemini ultra plan and one codeex or
[00:24:05] OpenAI ultra plan, right? So I have I
[00:24:09] have all the bandwidth that I could
[00:24:10] possibly use. Um I I still run out of
[00:24:14] tokens.
[00:24:15] >> So I would say well I'm not surprised
[00:24:16] you do. Um so I I uh what about
[00:24:20] judgment? So like in certain in formal
[00:24:23] systems of knowledge there are
[00:24:24] definitively correct answers in which
[00:24:26] case those in those situations I can I
[00:24:29] can understand why there why there would
[00:24:32] be no need for a human at the limit. But
[00:24:34] in some of these more open-ended areas
[00:24:36] where like there is no quote right
[00:24:38] answer um or at least not um a priority
[00:24:43] where you can you know for sure that
[00:24:45] this is the correct answer and this is
[00:24:47] why it's the correct answer and there's
[00:24:48] no argument
[00:24:49] >> right
[00:24:49] >> in those areas it does feel like there
[00:24:51] is something fundamentally
[00:24:54] um
[00:24:56] needed I need is the wrong word but
[00:24:58] there's something about the human
[00:25:01] the participation of human judgement
[00:25:04] that is
[00:25:07] um indistinguishable
[00:25:08] or not indistinguishable um inext
[00:25:11] inextinguishable inextinguishable
[00:25:13] >> right okay
[00:25:14] >> does that resonate with you some what am
[00:25:15] I do do you find that to be true
[00:25:18] >> like markets is a great example like
[00:25:19] there's like lots of questions for which
[00:25:22] there's no quote right answer you might
[00:25:24] be able to say that was a maybe if you
[00:25:25] have a set process and this is the right
[00:25:27] answer based on my process yeah
[00:25:29] >> but like you know what's the right
[00:25:31] answer to you know whether or not I
[00:25:33] should
[00:25:34] owning gold at these prices and at what
[00:25:36] percentage and like you don't know for
[00:25:38] sure and like no no no intelligent AI is
[00:25:41] going to be able to give you that
[00:25:42] answer.
[00:25:42] >> No, but also like what AI will be able
[00:25:44] to tell you is that there is no way to
[00:25:46] make those decisions. So stop stop
[00:25:50] making decisions like that.
[00:25:51] >> Uh this is where we get to what what uh
[00:25:53] your investment style.
[00:25:54] >> Yeah. Which which we don't need to get
[00:25:55] into that. But but
[00:25:57] >> AI actually is is reasonably good at
[00:25:59] judgment. Hey, if you say, "Should I buy
[00:26:03] gold here?" It will give you an answer.
[00:26:06] I would argue that if you prompt it
[00:26:08] properly, it will give you a better
[00:26:10] answer than 99% of macro analysts.
[00:26:12] >> Okay? Um, it will still be a completely
[00:26:15] useless answer
[00:26:16] >> because it's an unknowable question.
[00:26:19] Okay? So, if you ask it unknowable
[00:26:21] questions, you can then say, "What is
[00:26:24] your what is your confidence?"
[00:26:26] And I think if you prompt it properly,
[00:26:28] it'll say my confidence is 50.1%.
[00:26:32] Okay, which is the approximately the
[00:26:34] right maximum threshold of confidence.
[00:26:37] All right, so if you ask a human though
[00:26:40] after let's have a conversation with a
[00:26:41] human and then ask a human after having
[00:26:43] a conversation with that human gives you
[00:26:45] his opinion and defends it what their
[00:26:48] level of confidence is. It will be
[00:26:49] massively over the human will be
[00:26:51] massively overconfident relative to the
[00:26:53] model. So which one's better calibrated?
[00:26:55] which one has better judgment. It's also
[00:26:58] no it is it's always absurd when I hear
[00:27:00] people give me and I understand why we
[00:27:02] do it and I do it also sometimes it's
[00:27:04] just useful to throw numbers out just as
[00:27:06] a way of kind of um loosely quantifying
[00:27:10] what I'm trying to say but it is
[00:27:12] ridiculous and by the way like where's
[00:27:14] what is the most ridiculous area where
[00:27:15] we find a statistical
[00:27:18] um forecast
[00:27:19] >> it's in AI existential risk poom right
[00:27:23] >> right like the percentage likelihood
[00:27:25] that humans are going to die and I hear
[00:27:26] it all the time all these guys are just
[00:27:28] putting out forecast 10% likelihood you
[00:27:30] know Jeffrey Hinton I might be a bit
[00:27:32] higher you know it's like what are you
[00:27:34] guys even talking about like the the the
[00:27:37] level of complexity
[00:27:38] >> yes
[00:27:39] >> right and it is kind of weird
[00:27:41] >> so I actually am interested in talking
[00:27:43] with you about this it's a bit of a
[00:27:45] diversion from what I bet is the first
[00:27:47] 30 minutes which is very sort of
[00:27:48] substantive and practical discussion
[00:27:52] >> um I feel like
[00:27:55] it's really weird. We're in a really
[00:27:57] weird moment with AI. First of all,
[00:28:02] it really feels like a cult. The people,
[00:28:04] especially like a company like
[00:28:06] >> the top Yeah.
[00:28:07] >> It feels like they're in a cult. They're
[00:28:09] in a they're in a religious cult. And
[00:28:13] but because it's it's technological,
[00:28:16] because there's a lot of science around
[00:28:17] it, they're able to present it as though
[00:28:20] it's scientific,
[00:28:22] as though what they're talking about,
[00:28:24] their transhumanist uh extropian ideas
[00:28:27] are somehow like binded by the laws of
[00:28:30] physics, which is total And a
[00:28:34] lot of people believe it because they
[00:28:36] they look at them and they say, "Oh,
[00:28:37] Dario is so smart." Like it it you know,
[00:28:40] but really they're just cultists. Well,
[00:28:42] I I think that they have a belief
[00:28:45] system.
[00:28:48] There's
[00:28:49] we've lost a sense of a common value
[00:28:53] system. You don't we don't go to church
[00:28:56] the same way as we did anymore. There's
[00:28:58] a reason why they call it building the
[00:29:00] machine god in Silicon Valley. and why
[00:29:03] you know now now the new movies that are
[00:29:05] coming out that are sort of cataloging
[00:29:08] what's happening in AI among the major
[00:29:11] decision makers and among people in
[00:29:13] Silicon Valley why they're calling this
[00:29:16] like the the making of the machine god
[00:29:18] or what have you right there absolutely
[00:29:20] is a deification
[00:29:22] of the of AI and and when you deify
[00:29:26] something every activity toward that
[00:29:28] deification is almost like a a religious
[00:29:31] pursuit Right.
[00:29:32] >> Also, the people in power
[00:29:33] [clears throat] today um are like
[00:29:35] special needs on social and emotional
[00:29:39] intelligence.
[00:29:40] >> You know, they're probably below
[00:29:41] average.
[00:29:42] >> And so, like their vision of what the
[00:29:46] future looks like, that's the thing
[00:29:47] that's wild about this today.
[00:29:49] >> They go out on TV and they talk about
[00:29:51] what the future's going to look like and
[00:29:53] what the AI utopia is going to look
[00:29:54] like. And for them, it really sounds
[00:29:56] like a utopia. I think also part of the
[00:29:58] reason is because they this is also
[00:29:59] something I want to talk to you about
[00:30:00] because I feel like what's lacking in
[00:30:02] all these conversations is a discussion
[00:30:05] about power. You know when people talk
[00:30:07] about this AI future where everyone will
[00:30:09] be unemployed but we won't need jobs
[00:30:11] because the the common refrain is yeah
[00:30:13] but people want jobs because like it's
[00:30:16] meaningful
[00:30:18] and people need meaning. Well that's
[00:30:21] true also but actually the bigger
[00:30:22] problem is the distribution of
[00:30:24] resources. who is in a position to
[00:30:26] decide how much I get in this future.
[00:30:29] >> Right now, it's it's way more
[00:30:31] complicated. the way that I actually
[00:30:33] extract resources from the system and I
[00:30:36] make money
[00:30:37] >> is is more distributed than what they're
[00:30:39] describing which is a centrifugal type
[00:30:42] system where all the money is coming
[00:30:43] into a few labs or to the government or
[00:30:45] whatever this fascist state and then
[00:30:47] it's redistributed out
[00:30:49] >> and they say that Amade may say that in
[00:30:52] this world or Musk may say in this world
[00:30:54] that like the AIs will be running
[00:30:56] everything and we're going to hand off
[00:30:58] power to them.
[00:31:00] I don't believe that they really believe
[00:31:01] that unless they believe and maybe this
[00:31:04] is true maybe alignment at like
[00:31:06] anthropic is like for Amod is like we
[00:31:09] want to make sure that a AI doesn't kill
[00:31:10] us all but also I want to make sure that
[00:31:12] AI knows that I'm the privileged dog in
[00:31:14] the kennel like I am have a special
[00:31:18] relationship as having birthed this
[00:31:20] Frankenstein monster and it's going to
[00:31:22] like put me on a pedestal above everyone
[00:31:24] else because I don't believe that any of
[00:31:25] these people who now have like are multi
[00:31:28] multi-billionaires
[00:31:29] actually would prefer a future where
[00:31:31] they hand over power to an AI which
[00:31:33] creates a socialist utopia where all of
[00:31:36] us have equal footing in society and an
[00:31:38] equal voice and everything else where
[00:31:40] AMO day has to compete with the
[00:31:41] crackhead on the street. Okay, but who
[00:31:43] trains that AI, right? Like all of this
[00:31:46] sort of presumes that the AI has is has
[00:31:50] an animus of its own, right? Like we're
[00:31:52] biological agents. What motivates us to
[00:31:55] do anything? We need food. We crave
[00:31:58] status. We want sex. The models have
[00:32:00] none of those things. That motivates 90%
[00:32:04] of human activity.
[00:32:06] >> Right.
[00:32:06] >> Our bodies and our in our our hearts,
[00:32:08] our embodied our embodied human
[00:32:10] experience.
[00:32:11] >> Exactly. There those gradients don't
[00:32:13] exist for a model. So for a model to
[00:32:16] have gradients that it wants to climb,
[00:32:19] it needs to be trained to have those
[00:32:21] gradients. Who trains them? Or who
[00:32:24] trained the models that eventually
[00:32:26] trained them? Right? that ultimately all
[00:32:28] of this is guided by humans because
[00:32:30] humans or biological agents are the only
[00:32:32] ones that have gradients that constantly
[00:32:35] need replenishing. Right? The the AIs
[00:32:38] themselves have no soul, no animus.
[00:32:42] So I'm not really that concerned. I'm
[00:32:46] And I think
[00:32:46] >> Well, you're not concerned for what?
[00:32:48] Wait a minute. So like so far I feel
[00:32:49] like I agree with you, but when you say
[00:32:50] concerned, you're not concerned about
[00:32:52] what? I'm not concerned that we're going
[00:32:54] to hand over the reigns to AI in areas
[00:32:58] that we like what are we handing
[00:33:00] >> the alignment that the alignment is but
[00:33:02] it but I feel like everything you just
[00:33:04] said would suggest that alignment is
[00:33:06] difficult to to accomplish
[00:33:10] >> we're we're guiding them to do something
[00:33:11] like
[00:33:13] >> alignment is more like um
[00:33:16] you set a very powerful model a complex
[00:33:19] task okay
[00:33:21] >> the model then has to
[00:33:22] >> let's take the open open AI hugging face
[00:33:24] incident. It's a great example, right?
[00:33:26] Like they gave it a task and they they
[00:33:28] did not perfectly its goal did not
[00:33:30] perfectly because of the sub goals did
[00:33:31] not perfectly align with the objective
[00:33:33] of the research.
[00:33:33] >> But it did it perfectly aligned but they
[00:33:36] you can't envision all of the
[00:33:39] constraints and guard rails you need to
[00:33:40] put in place in order to ensure it
[00:33:42] doesn't use
[00:33:45] means to achieve the objectives
[00:33:48] >> that undermine other objectives. Well,
[00:33:49] in the AI risk community, this could be
[00:33:51] called the onlogical or ex or or
[00:33:53] explanatory gap, which is I have I have
[00:33:56] an idea of what I want. I first of all,
[00:33:58] let's assume that I even understand what
[00:34:00] I actually want.
[00:34:01] >> Big part of the problem.
[00:34:02] >> Let's assume I I actually understand
[00:34:04] what I want. I then need to articulate
[00:34:05] it using language in a way that you
[00:34:07] fully understand so that the exact idea
[00:34:09] that's in my head perfectly instills in
[00:34:12] your head, in your machine head. Y
[00:34:15] >> and then you have to go out and actually
[00:34:16] do that. And that's extraordinarily
[00:34:18] difficult. It's it's not just
[00:34:19] extraordinary, it's impossible because
[00:34:21] you have to anticipate that's the
[00:34:22] alignment problem.
[00:34:23] >> All of the branching potential tradeoffs
[00:34:26] that will be faced many steps down the
[00:34:28] road.
[00:34:29] >> Right? So that's the that's the
[00:34:30] alignment problem. So then what so then
[00:34:31] are isn't that a concern for aligning AI
[00:34:34] with human desires and wants and needs
[00:34:36] and value systems? It's more like it's
[00:34:38] the same kind of problem as public
[00:34:40] choice theory or
[00:34:43] um
[00:34:45] you know just other types other other
[00:34:48] situations where you're faced with
[00:34:50] extremely complex
[00:34:53] environments
[00:34:54] with cascading effects.
[00:34:56] >> Sure.
[00:34:57] >> And you need to make decisions in the
[00:34:58] moment. So the lesson needs to be that
[00:35:02] deploying agents without any check-ins.
[00:35:07] You wouldn't do that with another human
[00:35:10] >> because just you just explained why
[00:35:12] you've got a vision. You actually don't
[00:35:14] have a fully formed vision. You have a
[00:35:15] loosely formed vision of a task you
[00:35:17] want.
[00:35:18] >> You're going to try to brain dump it to
[00:35:20] me,
[00:35:21] >> but you haven't fully formed all the
[00:35:23] different implications. So what happens
[00:35:25] if you assign me a task? We're gonna
[00:35:27] check in every now and then to make sure
[00:35:29] that I haven't gone off the rails. I you
[00:35:31] I find this exact same thing with the
[00:35:33] AIs. As the AIs get more capable, yeah,
[00:35:36] they could go off and do tasks for me
[00:35:38] for days,
[00:35:40] but what ends up happening is that they
[00:35:42] they build something that's not actually
[00:35:44] what I wanted. So, I need to check in
[00:35:47] with them on a frequency. Now, what that
[00:35:49] frequency is, I don't know. And I I'm,
[00:35:52] you know, I learn that every day. But as
[00:35:54] they become more capable, the the um the
[00:35:59] period of checking in needs to increase.
[00:36:01] Like you have to have shorter and
[00:36:02] shorter time spans between check-ins the
[00:36:05] more capable and capable the AI gets.
[00:36:07] And the question becomes like this AI
[00:36:09] becomes so capable that you simply can't
[00:36:11] check in on it fast enough to prevent
[00:36:14] important misalignments that lead to
[00:36:16] catastrophic
[00:36:17] >> out. Yeah, I I think all that makes
[00:36:18] sense. I don't think
[00:36:21] that we can understand the solutions
[00:36:24] that may emerge to those problems over
[00:36:26] time. And I think we're we may be sort
[00:36:28] of overthinking it a little bit.
[00:36:30] >> No, I mean I that's I like that idea.
[00:36:33] It's, you know, because it's not like
[00:36:34] Mickey and the Sorcerers Apprentice. I'm
[00:36:36] thinking about the Disney
[00:36:37] >> the Disney Fantasia um one, which is so
[00:36:39] wonderful. Um, and it's not like him
[00:36:43] just like, you know, putting out a spell
[00:36:45] and all of a sudden everything else
[00:36:47] happens and he can't stop it.
[00:36:48] >> Right.
[00:36:49] >> Right. But again, I do think,
[00:36:51] >> but that's possible. I mean, we could
[00:36:52] unleash that.
[00:36:53] >> Yeah, it is possible. But your attitude,
[00:36:55] and we've had these conversations, and I
[00:36:56] don't remember what it was that sparked
[00:36:58] our conversation some time ago where we
[00:37:00] had an argument about this where I was
[00:37:01] actually more concerned
[00:37:02] >> about alignment than you were. And your
[00:37:04] attitude was like, we're already
[00:37:05] misaligned. We already have a misaligned
[00:37:07] society. We're already going off the
[00:37:08] rails. And you said something like, "If
[00:37:10] we're going to all die from AI, like
[00:37:12] let's just do it." You said something
[00:37:13] like there, like just I don't remember
[00:37:14] how you expressed it exactly, but like I
[00:37:16] just I'm so tired of the waiting. The
[00:37:18] waiting is killing me.
[00:37:20] >> Well, no. I think that I that was in
[00:37:21] reference to to to 2008. I think I was
[00:37:23] just like I was really hoping that 2008
[00:37:26] would be the end of the cycle and would
[00:37:29] mark a reset and we would get a fresh
[00:37:31] start, but instead we sort of double
[00:37:32] down on all the pathologies that we and
[00:37:34] we don't need to go go off on that
[00:37:36] branch again. But
[00:37:37] >> to me that resonates more than the
[00:37:39] >> No, I mean I I like I do think that
[00:37:41] there's I so I I just to maybe clarify
[00:37:44] for listeners that might be a bit
[00:37:45] confused here. I feel like what you're
[00:37:47] essentially saying also is that the the
[00:37:50] mis the potential misalignments that may
[00:37:52] occur in a world of super intelligence
[00:37:53] where we off delegate more and more of
[00:37:55] our tasks to AI already kind of exist in
[00:37:59] human societies that are increasingly
[00:38:01] complex where we have to delegate tasks
[00:38:03] through complex um you know systems that
[00:38:07] you know where the outcome is
[00:38:08] increasingly divorced from the intention
[00:38:10] of the person. Y
[00:38:12] >> that's and I I think that's actually
[00:38:13] actually I actually agree with that uh
[00:38:15] at least on some meaningful level
[00:38:17] >> because I do feel like we evolved to
[00:38:19] live in a world of like hunter gatherers
[00:38:21] where we have small tight-knit
[00:38:23] communities where my intentions are
[00:38:26] clearly communicated to you.
[00:38:28] >> You understand what those are in this
[00:38:29] complex stew that we don't fully
[00:38:30] understand like how that works, but you
[00:38:32] understand what those are and there are
[00:38:34] social consequences to you deviating
[00:38:36] from the rules in some significant way.
[00:38:38] Mhm.
[00:38:38] >> And like a great example of someone
[00:38:40] that's been really successful, I not to
[00:38:42] make this political, but I feel like
[00:38:43] we're kind of at a stage today where
[00:38:45] it's easier to criticize Trump, where
[00:38:46] people don't get as triggered anymore
[00:38:48] because he's done so many things that
[00:38:49] are so overtly corrupt and and awful.
[00:38:52] Um, like Trump's a great example of
[00:38:54] someone that's been successful
[00:38:56] operating in really antisocial ways
[00:38:59] because his relationships at least in
[00:39:01] the marketplace are highly intermediated
[00:39:03] where he can use the legal system to
[00:39:05] encumber people in um in in lawsuits.
[00:39:09] >> Um he can scam people and there are an
[00:39:11] infinite number of people that he can
[00:39:12] transact with in the future. And I
[00:39:14] actually feel like part of the reason
[00:39:15] that Trump has run into problems uh on
[00:39:18] the international stage over time is
[00:39:20] that he has burned so many relationships
[00:39:23] and there are only so many people that
[00:39:24] you can quote transact with in the
[00:39:26] diplomatic world.
[00:39:28] >> Yeah. I mean that all resonates with me
[00:39:29] for sure. But I mean he operates within
[00:39:32] a system that
[00:39:34] at least until very recently not only
[00:39:37] tolerated it but in many cases
[00:39:39] celebrated it,
[00:39:40] >> right? Like for some reason people seem
[00:39:43] to feel like the
[00:39:46] behind closed doors corruption that
[00:39:48] happens in the political theater all the
[00:39:51] time and is timeless
[00:39:54] was was worse
[00:39:56] than the overt corruption that the sort
[00:40:00] of celebrated
[00:40:02] overt cruelty antisocial orientation
[00:40:07] >> and engriing and and corruption that the
[00:40:11] Trump administration has
[00:40:14] oriented towards, right? Like it's when
[00:40:17] things happen behind closed doors,
[00:40:20] people perceive that that's for a reason
[00:40:21] because that the activities are shameful
[00:40:24] >> and that they fear of they fear
[00:40:26] punishment
[00:40:26] >> as they should be shameful.
[00:40:27] >> Yeah. when they're when when those same
[00:40:30] activities are brought out into the open
[00:40:32] and there are no consequences, that is a
[00:40:34] profound phase change for norms and the
[00:40:37] the entire operating system of society,
[00:40:39] right? And so like I when AI is birthed
[00:40:44] and the the society the societal context
[00:40:48] in which it is birthed the fact that
[00:40:50] we're birthing it now where we have a
[00:40:53] vastly overdeveloped market system
[00:40:55] relative to all the other checks and
[00:40:57] balances that are needed for a healthy
[00:40:59] society. A healthy society embeds a
[00:41:01] market embeds markets
[00:41:05] inside an ecosystem of governance, the
[00:41:09] courts, academia, the church, NOS's, the
[00:41:14] press,
[00:41:15] all of those have been marginalized now.
[00:41:17] Okay? There's markets now and there's
[00:41:20] agents in government who markets have
[00:41:22] empowered and there's agents in
[00:41:23] government that that use markets for
[00:41:28] for gains that if there was a healthy
[00:41:31] governance court press church NGO system
[00:41:35] none of this would ever be possible
[00:41:36] right so markets have metastasized
[00:41:40] and the market the psychopathy of of how
[00:41:44] markets operate the shareholder yield
[00:41:47] maximization
[00:41:48] orientation now has seeped into
[00:41:51] everywhere else. And
[00:41:54] >> so to me, Trump is sort of the
[00:41:56] apotheiois of that general longitudinal
[00:42:00] phenomena.
[00:42:00] >> It's a corrupt It's a corruption of
[00:42:02] society.
[00:42:02] >> Yeah. Exactly.
[00:42:03] >> In our ethics,
[00:42:04] >> markets serve an unbelievably profound
[00:42:06] and important purpose and and the
[00:42:09] utilization of them and the the creation
[00:42:11] of them has empowered
[00:42:14] billions of people to move out of
[00:42:16] poverty. It's like I'm not questioning
[00:42:19] the power of markets, but they need to
[00:42:20] be embedded in a system that that guides
[00:42:24] them and provides checks and balances so
[00:42:26] that it the markets don't metastasize
[00:42:29] and embed their value systems in every
[00:42:33] other element of society. And I feel
[00:42:34] that's kind of where we are. And AI
[00:42:36] coming of age in that environment, it's
[00:42:39] just I think it's very bad timing. Yeah,
[00:42:42] this is something that uh Grant Williams
[00:42:44] and I explored in our first episode
[00:42:45] where was just me and him of the
[00:42:46] hundred-year pivot series that we do and
[00:42:48] it's informed like a lot of the episodes
[00:42:50] that we've done this kind of moral
[00:42:51] decline
[00:42:52] >> and where the corruption went from being
[00:42:54] covert to being overt and being in your
[00:42:56] face and I well I would agree that I do
[00:42:59] find hypocrisy less tolerable than overt
[00:43:03] sort of in your face there's just
[00:43:04] something really awful about you know
[00:43:07] doing saying one thing and doing another
[00:43:08] and having to you know deal with that
[00:43:10] kind of hypocrisy. At [clears throat]
[00:43:12] the same time, to your point, hypocrisy
[00:43:16] serves an hypocrisy hypocrisy is
[00:43:19] suggestive of there being a moral code
[00:43:21] that is being assaulted.
[00:43:22] >> Exactly.
[00:43:23] >> And [clears throat] so, you know, it's
[00:43:26] still better because you have a you you
[00:43:29] have a you know, you have a north star.
[00:43:32] You know where you are. And I feel like
[00:43:34] kind of what has happened to us is that
[00:43:37] we are we're we're at a place of it feel
[00:43:41] we it this does feel very different than
[00:43:42] 2008 for me. Let me tell you why it
[00:43:44] feels so different is because in 2008
[00:43:47] and we were talking about this for the
[00:43:48] Jensen Wang thing because Ben Hunt had
[00:43:49] written a piece.
[00:43:50] >> Yep.
[00:43:51] >> Um and at the time I hadn't read it but
[00:43:52] I read it since.
[00:43:54] >> Um and there's a lot there that I agree
[00:43:56] with.
[00:43:57] What I
[00:43:59] one thing one area where it does this
[00:44:01] doesn't resonate with me the comparison
[00:44:02] to08 is that 2008 was and again this is
[00:44:07] something that I talked with Grant about
[00:44:08] back when we did our 100red-year pivot
[00:44:09] episode which is like I talked about
[00:44:11] 2003 and the invasion of invasion of
[00:44:13] Iraq as being the sort of shattering of
[00:44:16] the social contract at the inter in the
[00:44:18] international system and the breaking of
[00:44:20] the international order
[00:44:22] um and 20
[00:44:24] >> even though it's coalitional
[00:44:26] >> what is coalitional the the Iraq war.
[00:44:29] >> Well, we had a coalition of the willing,
[00:44:30] which was not actually so
[00:44:32] >> coalition of the compelled.
[00:44:33] >> Yeah. It was essentially it was
[00:44:34] essentially a new um racket that the
[00:44:37] Bush administration put together, right?
[00:44:39] >> It wasn't it didn't it wasn't uh it
[00:44:42] wasn't authorized by the United Nations
[00:44:44] or the United Nations Security Council.
[00:44:45] So essentially, it was kind of like
[00:44:47] >> this whole thing that we said was um the
[00:44:50] binding constraint actually isn't,
[00:44:52] >> right? And all of a sudden the
[00:44:53] shattering of that normative structure
[00:44:57] uh made us question whether in fact it
[00:44:58] was there was even any point in paying
[00:45:00] homage to it in the first place.
[00:45:02] >> And I think that broke the international
[00:45:03] order in a way that was irreparable. And
[00:45:05] we are living with the consequences
[00:45:07] since.
[00:45:08] >> And in 2008 I think that 2008 broke the
[00:45:11] social contract the national social
[00:45:12] contract in the US.
[00:45:14] >> And so many of the problems that we've
[00:45:16] have emerged since then have run
[00:45:17] downstream of that shattering. And the
[00:45:19] the key distinction I would draw between
[00:45:21] 0 o 0 o 0 o 0 o 0 o 0 o 0 o 0 o 0 o 0 o
[00:45:22] 0 um 2008 and today with let's say the
[00:45:24] Jensen hang affair is that in '08 we had
[00:45:28] a we had strong institutional
[00:45:30] actors and institutional binding
[00:45:32] constraints that were shattered in that
[00:45:34] process. So like it was the banking
[00:45:36] system that essentially saved itself. Um
[00:45:39] and [snorts] in today today it feels
[00:45:43] like we are living in the in the ashes
[00:45:45] of that world. And in that world what
[00:45:48] have emerged are very powerful
[00:45:50] individual human actors. You know the
[00:45:52] cult of the CEO these different
[00:45:54] corporations
[00:45:55] >> or the the populist demagogues in
[00:45:57] politics
[00:45:59] >> and the corruption to your point is much
[00:46:01] more overt. It's much more clanoriented.
[00:46:03] It's kind of like well to the extent
[00:46:05] that again we don't know yet. We're
[00:46:07] figuring out exactly what happened in
[00:46:08] this particular case in Jensen Wang's um
[00:46:10] complicity with you know evading um
[00:46:13] export controls around chips. like how
[00:46:15] much of this was Wang just doing it Wang
[00:46:17] just doing it himself um for you know
[00:46:21] corporate reasons for his own personal
[00:46:22] ideological reasons profit seeking
[00:46:25] whatever
[00:46:26] >> um versus let's say there was some just
[00:46:28] different uh policy disagreements within
[00:46:30] the White House
[00:46:31] >> and the quote [clears throat] you know
[00:46:32] national security state and the Trump
[00:46:34] administration making quit proquo deals
[00:46:37] with Xi Jinping on the side saying like
[00:46:39] look you know ease up on you know
[00:46:41] restrictions on certain things coming
[00:46:43] out of China that we need, we'll give
[00:46:44] you more chips. We're kind of like it's
[00:46:46] like selling wheat to the Russians. But,
[00:46:48] you know, at the end of the day, to the
[00:46:49] extent that it is that it the issue here
[00:46:51] is corruption, I feel like we have move
[00:46:53] to a new phase to a new paradigm where
[00:46:56] it's no longer the system saving itself,
[00:46:58] but is essentially um a new more
[00:47:01] concentrated version corrupt version of
[00:47:03] capitalism, maybe not even capitalism,
[00:47:05] where the system is broken and
[00:47:07] essentially you have these various
[00:47:08] actors that are working to enrich
[00:47:11] themselves. And and while it may be true
[00:47:13] that you know number go up is good for
[00:47:15] politics, it's much more about the
[00:47:17] individual actors than it was the
[00:47:19] institution itself and seeking to save
[00:47:22] the existing elite or calctocry.
[00:47:24] >> Yeah. I mean to some extent this is a
[00:47:27] natural
[00:47:29] outcrop of the way that that markets
[00:47:33] evolve in complex systems. So there's
[00:47:37] really good mathematics on this. This
[00:47:39] models really really well. It's like it
[00:47:42] models at city size as the size of a
[00:47:45] population of a country grows. It models
[00:47:47] exactly the same way for markets. The
[00:47:50] larger a market gets, the more
[00:47:53] concentrated on average, the companies
[00:47:56] at the top become. The larger the
[00:47:58] companies at the top become relative to
[00:48:00] the average size of all companies. And
[00:48:02] as these large companies grow and that
[00:48:05] accelerates, then the the CEOs of those
[00:48:09] companies because the companies are so
[00:48:12] impactful and they reach into the
[00:48:13] economy in so many different ways and
[00:48:16] they reach into government and policy
[00:48:18] and and who gets elected all that in
[00:48:20] much more profound and direct ways than
[00:48:24] when companies are much smaller relative
[00:48:27] to the size of average companies and the
[00:48:28] size of the government itself. Um yeah
[00:48:31] it becomes about the people at the top
[00:48:33] who make these decisions and who can
[00:48:35] funnel so much resources as a percentage
[00:48:38] of the total economy into whatever
[00:48:40] projects they want. I mean this the the
[00:48:43] AI data center um investment wave right
[00:48:47] now is considerably larger as a
[00:48:50] percentage of the economy than any other
[00:48:52] prior wave including the buildout of the
[00:48:55] railways, the canal systems, what have
[00:48:56] you. This is just much much larger. the
[00:48:59] market itself is much larger as a size
[00:49:01] of the economy and like if you look at
[00:49:04] market cap to GDP it used to be that the
[00:49:07] Warren Buffett said the best indicator
[00:49:09] of when the market was expensive or
[00:49:10] cheap was when market cap started to get
[00:49:15] a a bit to about 100% of GDP
[00:49:17] >> now we're like 150 160% of GDP this has
[00:49:21] never happened before the markets are
[00:49:22] just much larger and therefore the
[00:49:24] actors in the market have much more
[00:49:25] impact and control and when markets are
[00:49:28] large the firms are large and so we're
[00:49:30] now we know these CEOs as celebrities
[00:49:33] not just as
[00:49:34] >> you know other actors that are acting in
[00:49:36] the economy
[00:49:37] >> yeah and also I'm going to move to the
[00:49:38] second hour Adam so I'm going to give
[00:49:40] listeners an idea of um of where I want
[00:49:42] to take this conversation but I think
[00:49:44] also a fundamental problem here and it's
[00:49:46] something you and I have talked about
[00:49:47] before and we're not the first people to
[00:49:49] and not we're not going to be the last
[00:49:50] to have actually like stumbled on this
[00:49:52] insight but markets have gone from being
[00:49:55] um geared towards being essentially
[00:49:57] effective
[00:49:58] allocators of capital in service of
[00:50:00] economic growth and economic opportunity
[00:50:02] to essentially becoming rent extraction
[00:50:05] mechanisms for those who have captured
[00:50:07] them who have captured the economy at
[00:50:09] the extent of economic growth. So, um,
[00:50:12] you know, I I feel like what I have
[00:50:15] loved about this conversation so far is
[00:50:16] that we were in person because it was so
[00:50:18] much better than anything that we could
[00:50:20] have done remotely and we ended up
[00:50:22] taking it in all sorts of different
[00:50:23] directions that I think would have been
[00:50:24] difficult had we been doing this over
[00:50:26] Zoom. Uh so I'm sure that uh that will
[00:50:29] continue in the second hour, but there
[00:50:31] are certain things that I did want to
[00:50:32] talk to you about and one of those
[00:50:33] things was the outages at Microsoft uh
[00:50:36] the NSA, the CIA hack, like some of this
[00:50:38] stuff like um I know you have some
[00:50:40] thoughts about it and I want to talk to
[00:50:41] you about it as well. And and also I
[00:50:43] think to the extent that we can um get
[00:50:45] into it, I have taken certain
[00:50:47] precautions and are making have been
[00:50:49] making not just recently but for some
[00:50:51] time preparations in light of my
[00:50:54] concerns around cyber security risk. So
[00:50:56] that's something that we we might have a
[00:50:57] chance to talk about. Um I do want to
[00:50:59] discuss the market a bit more
[00:51:01] deliberately in the second hour and I
[00:51:02] have some other um questions that I want
[00:51:04] to ask you around the sort of
[00:51:06] information environment. For anyone new
[00:51:08] to the program, Hidden Forces is
[00:51:10] listener supported. Go to
[00:51:11] hiddenforces.io/subscribe
[00:51:14] and sign up to one of our three content
[00:51:16] tiers if you want access to the second
[00:51:18] hour of today's conversation. Adam,
[00:51:20] stick around. We're going to move the
[00:51:21] second hour onto the premium feed.
