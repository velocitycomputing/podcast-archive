---
record_id: "podcast:be240e37-6f4b-4760-9ca3-932f236a9ce4"
episode_id: be240e37-6f4b-4760-9ca3-932f236a9ce4
title: "Who's winning the AI revolution?"
podcast_title: GZERO World with Ian Bremmer
url: "https://pocketcasts.com/podcast/gzero-world-with-ian-bremmer/7fc5a370-8ff6-0135-9ced-5bb073f92b78/whos-winning-the-ai-revolution/be240e37-6f4b-4760-9ca3-932f236a9ce4"
audio_url: "https://pocketcasts.com/podcast/gzero-world-with-ian-bremmer/7fc5a370-8ff6-0135-9ced-5bb073f92b78/whos-winning-the-ai-revolution/be240e37-6f4b-4760-9ca3-932f236a9ce4"
feed_guid: null
feed_url: "https://feeds.simplecast.com/ibBxsiVV"
published_at: null
published_local_date: null
played_date: 2026-12-12
played_at: "2026-12-12T12:00:00Z"
play_count: 1
duration_seconds: 1320
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 5
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: youtube-captions
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: c7982f2cf725ff9f727e6ecd0a80d5f04b05ab9e795ae31d2338170cf33ea9f0
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, "tags:", research/*.md, primary-source-video, "system:<area>", "system:cognitive"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Stanford economist Erik Brynjolfsson (rendered "Eric Bolson" in the transcript), speaking with GZERO World host Ian Bremmer, argues that AI's macroeconomic payoff is delayed rather than absent. Bremmer frames the conversation with the midterm "blue wave" driven by economic anger — roughly 9 in 10 AP voter poll respondents called cost of living a crucial or major factor, nearly two-thirds of Americans fear AI will eliminate many jobs, and another two-thirds say Washington isn't regulating enough. Brynjolfsson says capabilities are "underhyped" (quoting Eric Schmidt) but that the 97% of the economy outside the data-center buildout — over $1 trillion in new capacity — isn't yet capturing gains. He rejects both the overbuild and "K-shaped economy" framings in favor of a "productivity J-curve": costly upfront business-process redesign, retraining, and intangible investment that isn't counted in GDP, followed by harvest. He cites electricity, which took 30–40 years to transform factories, and expects productivity growth later this decade well above Congressional Budget Office projections. Using ADP payroll data (the world's largest payroll processor) and a ranking of ~900 occupations by AI exposure, his team finds "canaries in the coal mine": workers aged 22–26 in high-exposure fields (coding, call centers, parts of law) now show roughly a 20% employment shortfall versus peers in low-exposure occupations, up from 13% about a year ago — driven by hiring freezes at the entry level, not layoffs, while low-exposure roles like home health aides are growing. Anthropic's split of prompts into substitution versus augmentation categories shows the decline concentrated entirely in the substitution subset. Adoption follows a steep power law: only 2–3% of users get 3x–10x returns, with variation more within firms than between them (he names NASDAQ under Adena Friedmann and Ford, and his firm Work Helix). He's skeptical of the Netherlands' announced 25% workforce cut, noting widespread "AI washing," and pushes for better measurement — especially "centaur benchmarks" that score human-plus-machine performance rather than AI alone, since published benchmarks get gamed by labs within months. He closes by agreeing with Bremmer that chatbots' simulated EQ poses a real risk of displacing human relationships, drawing a parallel to social media's unanticipated harms.

For the user, the concrete takeaways: (1) Career positioning — "learn to code" is no longer sufficient advice; the durable move is AI paired with a domain (he cites AI + neuroscience and AI + finance) plus deliberate skill-building in the two tasks machines do worst: defining which problems are worth solving and judging/evaluating output, since agents now execute well. (2) Close the gap between median and power user — the largest personal productivity dividend comes from moving from "slightly more eloquent emails" to workflow redesign; at work, that means documenting what the 2–3% power users actually do and turning it into shared templates. (3) Employer/manager decisions — invest in process redesign and retraining before expecting returns, and explicitly decide whether efficiency gains go to headcount reduction or to expanding output where demand is elastic (growing the top line rather than cutting). (4) Hiring and early-career planning — if you're recruiting or entering the labor market in a high-exposure occupation, expect the entry-level rung to be the broken one; prioritize roles and tasks framed around augmentation, and note that the effect is concentrated at ages 22–26, not across the workforce. (5) Research leads worth reading directly: the ADP-based "canaries in the coal mine" paper, the Stanford AI Index (~420 pages), Work Helix's internal adoption data, and Anthropic's augmentation/substitution prompt taxonomy. (6) Open questions to pursue: what actually caused the Netherlands' 25% cut versus AI attribution; whether the 20% youth gap keeps widening; how centaur benchmarks will be constructed and whether labs respond; and what real-time labor and productivity measurement gets restored after the statistical cuts Bremmer flags. (7) Personal/health angle — treat conversational agents as tools, not relationships; if you or someone close is anthropomorphizing them (Brynjolfsson's friend referring to Muse as "she"), watch for the substitution-of-human-contact pattern that played out with social media and carries long-run mental health costs.

## Transcript

[00:00:00] [music]
[00:00:02] Hello and welcome to the GZERO World
[00:00:04] podcast. [music] This is where you can
[00:00:06] find extended versions of my show on
[00:00:08] public television. I'm Ian Bremer and I
[00:00:10] have two words [music] for you. Economic
[00:00:12] anger. It powered the blue wave that
[00:00:15] swept Democrats back into control of
[00:00:17] Congress in the midterms. President
[00:00:19] Trump [music] had promised to lower the
[00:00:22] cost of living and end foreign wars.
[00:00:24] Instead, Americans faced a higher gas
[00:00:26] prices, [music] persistent inflation,
[00:00:28] and a war with Iran that made their
[00:00:30] economic frustrations worse. Nearly nine
[00:00:33] out of 10 voters in an AP voter poll
[00:00:36] said the cost of living was a crucial or
[00:00:38] major factor in their [music] vote for
[00:00:40] Congress. Democrats didn't so much win
[00:00:42] the midterms as Republicans lost them.
[00:00:45] And now they face pressure to deliver a
[00:00:47] better economic future, even with Trump
[00:00:49] [music] still in the White House. And
[00:00:51] nothing makes that future more uncertain
[00:00:53] than artificial intelligence. Investment
[00:00:55] is pouring into the technology workers
[00:00:57] [music] are wondering where they fit
[00:00:59] into the business plan. Nearly 2/3 of
[00:01:02] Americans fear [music] that AI will
[00:01:04] eliminate many jobs. Another twothirds
[00:01:06] say the federal government isn't doing
[00:01:08] enough to regulate it. A job is a
[00:01:11] collection of tasks, and [music] AI's
[00:01:13] abilities today still remain uneven. It
[00:01:16] can handle some work brilliantly, but it
[00:01:17] makes mistakes that still require human
[00:01:19] judgment to catch. A human's ability to
[00:01:22] determine which problems to solve, to
[00:01:24] evaluate [music] results, and take
[00:01:25] responsibility for them will become more
[00:01:28] valuable, at least for now. AI can make
[00:01:32] an [music] experienced employee much
[00:01:33] more productive, but it can also mean
[00:01:35] that their employer hires fewer junior
[00:01:37] workers. How do you become the person
[00:01:39] trusted to oversee the technology if you
[00:01:41] never get that first job? My [music]
[00:01:43] guest today, Stanford economist Eric
[00:01:45] Bolson, is tracking those changes. His
[00:01:49] research finds warning signs [music] for
[00:01:51] young workers, even as the broader data
[00:01:53] shows so far little evidence of
[00:01:55] widespread AIdriven job displacement. He
[00:01:58] remains optimistic about the potential
[00:02:00] to use AI [music] to expand businesses
[00:02:03] and create opportunities, helping people
[00:02:05] to accomplish more. [music] We discuss
[00:02:08] why those gains are taking time to
[00:02:10] materialize, who's feeling the
[00:02:11] employment pressures first, and what
[00:02:13] workers should understand about the
[00:02:15] transition ahead. Let's get to it.
[00:02:19] [music]
[00:02:26] The GZERO World podcast is brought to
[00:02:28] you by our lead sponsor, Prologess.
[00:02:31] Prologis helps businesses across the
[00:02:33] globe scale their supply chains with an
[00:02:35] expansive portfolio of logistics real
[00:02:38] estate and the only end-to-end solutions
[00:02:40] platform addressing the critical
[00:02:42] initiatives of global logistics today.
[00:02:44] Learn more at prologus.com.
[00:02:48] [music]
[00:02:53] >> Eric Bolson, great to see you on gzero
[00:02:55] world.
[00:02:55] >> My pleasure, Ian. So artificial
[00:02:58] intelligence is driving the American
[00:03:00] economy right now. It seems to be where
[00:03:02] all the growth is. Is that 100% merited,
[00:03:06] 80% merited, 50% merited? Give me a
[00:03:08] sense of how confident we should be that
[00:03:11] the numbers we're seeing right now are
[00:03:14] real.
[00:03:15] >> Well, let me unpack them. The
[00:03:17] capabilities are breathtaking. As our
[00:03:20] friend Eric Schmidt likes to say,
[00:03:21] they're underhyped. I I agree. I'm here
[00:03:23] in Silicon Valley. the stuff I see
[00:03:25] coming out of the labs and that that the
[00:03:26] people haven't yet released is
[00:03:28] breathtaking. And frankly, even if they
[00:03:30] didn't change anything, we'd have 10
[00:03:32] years just to catch up with it. The
[00:03:34] other side of it, to be fair, is
[00:03:36] businesses are not really using it very
[00:03:38] effectively. I talked to a lot of
[00:03:39] frustrated CEOs and managers who aren't
[00:03:42] seeing the returns. So the 97% of the
[00:03:45] economy is not seeing much of a gain.
[00:03:47] What you're referring to, I think, is
[00:03:49] the data center boom, the buildout, the
[00:03:51] investment in the capability side, but
[00:03:53] it's going to take a while for that to
[00:03:55] pass through to productivity and growth
[00:03:58] for the rest of us. So if we have a
[00:04:00] trillion dollars plus of new data
[00:04:03] centers that get built, but most of the
[00:04:06] companies in the United States and the
[00:04:08] people that work for them are not
[00:04:10] effectively using AI, does that imply
[00:04:13] that we have a short-term significant
[00:04:15] overbuild and then it requires a catchup
[00:04:19] or is that is there so much demand even
[00:04:22] just from the hyperscalers and the tech
[00:04:25] companies and all the innovations that
[00:04:27] come from that that it doesn't matter?
[00:04:28] matter and that we have a K-shaped
[00:04:30] economy for a while because you're just
[00:04:31] going to have a whole bunch of people
[00:04:32] that that just aren't using it.
[00:04:35] >> Those are two good hypotheses. Neither
[00:04:36] of them is right. There's a third thing
[00:04:38] which is what's going on and that is
[00:04:41] that there's just inevitable lags when
[00:04:43] you have an incredibly powerful general
[00:04:45] purpose technology. In fact, especially
[00:04:46] when you have these technologies like
[00:04:48] the steam engine, electricity or AI, it
[00:04:52] always takes a while for it to change
[00:04:54] the rest of the economy. In the case of
[00:04:56] electricity, it was like literally 30 to
[00:04:57] 40 years. It's insane when you look at
[00:04:59] the data how long it was from American
[00:05:02] factories buying motors to actually
[00:05:04] changing and and nobody would look back
[00:05:06] and say electricity was a dud. It was
[00:05:08] overhyped. It just it it you have to
[00:05:10] have a lot of business process redesign.
[00:05:12] We're in that right now. You said
[00:05:14] K-shaped economy. I'm going to go with a
[00:05:15] different letter. It's it's a J curve.
[00:05:17] Uh different J curve than you've written
[00:05:19] about. uh we have something we call the
[00:05:20] productivity J curve which is that
[00:05:23] initially you're spending a lot of time
[00:05:25] and energy on business process redesign
[00:05:28] re re-engineering your your organization
[00:05:31] retraining workers and that's very
[00:05:34] costly it generates uh a lot of
[00:05:36] intangible assets that aren't measured
[00:05:38] in GDP anywhere but they're valuable and
[00:05:41] then you start harvesting them and then
[00:05:42] you get the upward part of the Jay we're
[00:05:44] still just turning the corner right now
[00:05:46] in fact if you squint a little bit you
[00:05:47] will see some early signs of
[00:05:49] productivity growth and changes in the
[00:05:50] labor market. We can talk about that,
[00:05:52] but it's early. I expect that we're
[00:05:54] going to have pretty good productivity
[00:05:56] growth towards the later part of this
[00:05:58] decade and beyond there. Uh well above
[00:06:00] what the Congressional Budget Office and
[00:06:01] others are projecting. I wouldn't say
[00:06:03] just be patient, but I would say work
[00:06:05] harder on the compliments on using this
[00:06:08] technology to change what you're doing
[00:06:10] and then you're going to get some of the
[00:06:11] benefits of these capabilities. And is
[00:06:13] that why we're not seeing a significant
[00:06:16] amount of labor displacement yet? Uh
[00:06:20] other than uh a bunch of people among
[00:06:23] the big tech companies getting rid of
[00:06:24] coders that they don't need. I mean
[00:06:26] whether it's the law firms or it's big
[00:06:28] pharma, it's accounting firms, it's the
[00:06:31] I mean so far I mean yes the economy
[00:06:34] seems to be overall pretty pretty
[00:06:36] comfortable but we don't see a lot of
[00:06:39] layoffs because of AI, right? No, we're
[00:06:41] not seeing a lot of layoffs because of
[00:06:42] AI. Um, you know, there are these
[00:06:44] anecdotal stories, but if you look at
[00:06:46] the broader data and and we look very
[00:06:48] carefully at this, uh, working in
[00:06:50] partnership with ADP, the world's
[00:06:51] largest payroll processor, we dove in
[00:06:54] and the top line is not showing much.
[00:06:56] However, if you slice it different ways,
[00:06:57] you start seeing, we call it canaries in
[00:06:59] the coal mine, particular areas that are
[00:07:02] beginning to see some effects. For
[00:07:03] instance, you can rank every occupation
[00:07:05] in America, 900 of them, based on how
[00:07:08] exposed they are to AI. Some things like
[00:07:10] coders, you mentioned, call center,
[00:07:12] parts of law are very exposed. AI can do
[00:07:15] big parts of those jobs. Other things
[00:07:17] like home health aids, not so much. It
[00:07:19] doesn't put in an IV or help someone
[00:07:20] into their bed. So, what we're seeing is
[00:07:23] that the young people in those highly
[00:07:25] exposed occupations are seeing an
[00:07:27] significant employment show shortfall.
[00:07:29] They're not seeing it because of
[00:07:31] layoffs. They're seeing it, they're just
[00:07:32] not getting hired as much. Uh when we
[00:07:34] first did a version of this paper uh
[00:07:36] about a year ago, a little over a year
[00:07:37] ago, uh the gap was about 13%, those
[00:07:41] young people had 13% less employment
[00:07:43] than their peers in the less exposed
[00:07:45] occupations. Now it's about 20%. And so
[00:07:48] it's just been steadily growing over
[00:07:50] that period. Um it's still not really
[00:07:52] affect enough to affect the overall
[00:07:54] macro economy, but in those exposed
[00:07:56] areas for young people, we're beginning
[00:07:58] to see early evidence that AI is having
[00:08:00] an effect. And when you say 20% less,
[00:08:03] what percentage of the workforce or work
[00:08:06] opportunities for the young people does
[00:08:08] that 20% reduction reflect? Is it the
[00:08:10] worst 10% of jobs, 20% of jobs? What is
[00:08:13] it? It's a It cuts across. It's only
[00:08:15] just a few% of jobs. It's it's in the
[00:08:17] age group 22 to 26 where we're seeing
[00:08:20] the biggest effects. We see a little bit
[00:08:22] in the age group uh you know 26 to 30.
[00:08:25] Um but it's mostly that youngest group
[00:08:27] and it's again they're not being laid
[00:08:28] off. they're just not getting hired at
[00:08:30] the same rate. And just to be clear,
[00:08:32] those young people who are going into
[00:08:34] say home health aids are seeing growing
[00:08:36] employment. And actually, there's one
[00:08:38] other nice ray of uh hope, which is we
[00:08:41] can subdivide it into people who are
[00:08:43] using AI mainly to automate, substitute,
[00:08:45] replace their uh tasks versus those who
[00:08:48] are using it to augment and do new
[00:08:50] things that they hadn't done before. Uh
[00:08:53] Anthropic has divided all the prompts
[00:08:54] into those two different categories
[00:08:56] based on how you what you ask it to do.
[00:08:58] The second group, the one that's having
[00:09:00] it um augment what they're doing, they
[00:09:02] actually were doing fine. They did not
[00:09:03] have falling employment. All the
[00:09:05] employment is in the subset that's
[00:09:07] having it replace work. So, it does
[00:09:09] suggest that there's a path here. AI can
[00:09:11] be used to substitute for work. I've
[00:09:13] been advocating that we should think
[00:09:14] more about using AI to complement,
[00:09:17] augment, allow us to do new things. If
[00:09:19] we go that second path, it's it's kind
[00:09:20] of a win-win. More productivity and more
[00:09:23] widely shared prosperity.
[00:09:24] >> Well, it suggests that path at least for
[00:09:26] the near to medium term. I mean, right?
[00:09:27] It's hard to say when you get to the
[00:09:29] steep part of the Jay if that's the way
[00:09:30] we're heading. But if you were giving
[00:09:32] advice to young people today, and I
[00:09:36] mean, I know that, you know, we've heard
[00:09:37] a lot of people saying 10 years ago,
[00:09:39] even 5 years ago, learn to code. That's
[00:09:41] probably not the right advice for young
[00:09:42] people today. what given everything you
[00:09:45] know about AI and and how closely you've
[00:09:47] been watching um the job market, what's
[00:09:50] your best advice for kids going into I
[00:09:55] want to say university, but maybe not
[00:09:56] even university, for kids just of that
[00:09:59] age cohort that historically they would
[00:10:00] aspire to go to university. How
[00:10:03] differently should they be thinking
[00:10:04] about their near-term future?
[00:10:06] >> Well, first off, you're going to have to
[00:10:07] be very nimble because things are
[00:10:08] changing even faster than did the past
[00:10:10] 10 years. But I do still think it's good
[00:10:12] idea to learn about using AI plus
[00:10:15] whatever else you're doing. One of my
[00:10:16] sons does AI plus neuroscience and
[00:10:19] that's great. Another one's doing AI and
[00:10:21] finance. So you can get do AI combined
[00:10:23] with other things. In most fields the
[00:10:25] people who are turbocharging their work
[00:10:27] using AI can be three, five, 10 times
[00:10:31] more productive. You know to step back a
[00:10:33] little bit I think of most work can be
[00:10:35] divided into three categories. defining
[00:10:37] the problem, executing it and then uh
[00:10:41] evaluating and judging it. Um
[00:10:44] historically humans have done all those
[00:10:45] three parts. Increasingly machines are
[00:10:48] getting very good at that middle one.
[00:10:49] You know agents like muse or uh uh
[00:10:52] claude co-work you can write agents that
[00:10:54] execute really really well. That
[00:10:56] actually means there's a growing
[00:10:57] comparative advantage for humans to do
[00:11:00] defining the question and to some extent
[00:11:01] evaluating it. people have good taste in
[00:11:04] which problems are actually worth
[00:11:05] working on are incredibly valuable right
[00:11:07] now and they can be much more productive
[00:11:09] than they were just a year or two ago.
[00:11:11] >> So when you said just now that young
[00:11:14] people that are actually using AI plus
[00:11:18] the skill sets they're developing can be
[00:11:19] three, five, 10 times more productive
[00:11:22] than others. And yet at the beginning
[00:11:24] you're telling me and I've seen this as
[00:11:27] well that CEOs are not yet seeing the
[00:11:30] productivity gains. Is that just because
[00:11:33] there are startlingly few people that
[00:11:35] are deploying AI in the way that you
[00:11:37] just described?
[00:11:38] >> That's exactly right. We are seeing an
[00:11:40] incredibly skewed adoption. You know, I
[00:11:43] um I founded this company called Work
[00:11:44] Helix and we look inside of companies
[00:11:46] and you see this very steep power law
[00:11:49] where there's just two or 3% of the
[00:11:51] users that are getting those 3x 5x 10x
[00:11:54] returns. the median user, the person,
[00:11:57] you know, at the 50th percentile is
[00:11:59] barely using the technology effectively
[00:12:01] or they're writing slightly more
[00:12:02] eloquent emails or summarizing some
[00:12:04] documents. You know, it's nice, but it's
[00:12:06] not like a real breakthrough. I see that
[00:12:08] as an opportunity because if you can
[00:12:10] lift up that median user, not even all
[00:12:12] the way to the power user, but but
[00:12:14] partway, there's a lot of productivity
[00:12:16] to be had. And that's why I'm so
[00:12:17] optimistic about ultimately our
[00:12:19] aggregate productivity growing.
[00:12:23] >> [music]
[00:12:26] >> The GZERO World podcast is brought to
[00:12:29] you by our lead sponsor, Prologis.
[00:12:32] Prologis helps businesses across the
[00:12:34] globe scale their supply chains with an
[00:12:36] expansive portfolio of logistics real
[00:12:38] estate and the only end-to-end solutions
[00:12:41] platform addressing the critical
[00:12:42] initiatives of global logistics today.
[00:12:45] Learn more at prologist.com.
[00:12:48] [music]
[00:12:53] So, who are the companies outside of the
[00:12:56] core technology space that are starting
[00:12:59] to effectively deploy training
[00:13:03] >> to help bring larger numbers of their
[00:13:06] work cohort towards that power law?
[00:13:09] Well, um I'm hesitant to talk too much
[00:13:11] about specific companies, but I think
[00:13:13] one I can mention is NASDAQ. Adena
[00:13:15] Freriedman and her team are doing
[00:13:16] amazing things and they've been a leader
[00:13:18] in a lot of this. Uh Ford is another one
[00:13:21] that's done some work. I would say it
[00:13:22] almost varies more within companies than
[00:13:24] between companies. We're seeing this
[00:13:26] sort of power law distribution inside of
[00:13:29] almost every company we looked at.
[00:13:31] >> So it's an individual team. You've got
[00:13:33] someone that really believes in this and
[00:13:34] they're driving it with a small number
[00:13:36] of people, but you're not yet seeing it
[00:13:37] across whole corporations. It's too
[00:13:39] early for that.
[00:13:40] >> That That's right. What we're seeing is
[00:13:42] that and it's not really divided by age
[00:13:44] or job function or title. Uh you could
[00:13:48] have two people on the same floor of the
[00:13:50] same building in different cubicles and
[00:13:52] one of them is just way more productive.
[00:13:54] It's not always the loudest person.
[00:13:56] Sometimes they're quietly going over
[00:13:57] there and crushing it. One of the things
[00:13:59] that that I think we need to do as a
[00:14:00] society that I'm working on is to make
[00:14:02] it clearer what those power users are
[00:14:05] doing. Create templates and share it
[00:14:07] with everyone else. Now I just saw the
[00:14:10] government of the Netherlands has said
[00:14:11] that they are going to reduce their
[00:14:13] force numbers by 25%.
[00:14:16] Because u of AI now that from everything
[00:14:19] you've just said uh that implies that um
[00:14:22] either they're doing something
[00:14:23] extraordinary or that has nothing to do
[00:14:26] with why they're actually letting these
[00:14:27] people go. Do you have any sense of
[00:14:28] this?
[00:14:29] >> Well, I don't know what exactly is going
[00:14:30] on in the Netherlands right now. U
[00:14:32] you've probably been there more recently
[00:14:33] than I have. Um but we do see two
[00:14:36] things. One is a lot of people are sort
[00:14:38] of AI washing something that they would
[00:14:40] have cut otherwise and they blame it on
[00:14:41] AI. That said, there are some genuine
[00:14:43] places where you're having uh massive
[00:14:46] efficiency gains. Now, you can do two
[00:14:48] things with those efficiency gains. You
[00:14:50] can do the same amount of work with
[00:14:51] fewer people, and that seems like an
[00:14:53] obvious thing to do. Or what you can do
[00:14:55] is have the same number of people doing
[00:14:57] maybe twice as much work as they did
[00:14:59] before, reaching more areas. And
[00:15:01] economists have this concept of a demand
[00:15:03] curve. And depending on how steep that
[00:15:04] is, if the demand curve is pretty flat,
[00:15:06] it actually makes more sense to as costs
[00:15:09] come down to expand the quantity that
[00:15:11] you're delivering and reach more people.
[00:15:14] I'm trying to encourage more companies
[00:15:15] to think about that second direction,
[00:15:17] growing the pie, growing the top line
[00:15:19] rather than just assuming everything
[00:15:20] comes out of headcount reduction.
[00:15:23] >> So, uh you're an AI optimist and frankly
[00:15:25] I am too. I'm sometimes more concerned
[00:15:27] about the people that are deploying it,
[00:15:28] but not not about the technology itself.
[00:15:31] uh what are you seeing out there early
[00:15:35] use that isn't making headlines yet but
[00:15:38] that in a year or two suddenly we're
[00:15:41] going to say wow our lives have been
[00:15:43] made easier by that the economy the
[00:15:46] productivity is being juiced by that
[00:15:48] what tell me some of the stuff you're
[00:15:50] really excited about in the field
[00:15:51] >> I'm really excited I mean people have
[00:15:53] been talking about this for a little
[00:15:54] while but it's actually happening with
[00:15:55] these agents um so most of us use chat
[00:15:58] bots we talk to the LLMs and they give
[00:16:01] advice. Increasingly, instead of text
[00:16:04] turning into more text, it's text
[00:16:06] turning into action. They're going out
[00:16:08] and they're resolving my insurance
[00:16:09] claim. They're making a reservation. Um,
[00:16:12] and that was something that just didn't
[00:16:14] work very well. I tried it um, you know,
[00:16:17] six months ago, a year ago, and it just
[00:16:19] it was cluji. It always was failing.
[00:16:21] Now, I find it's working, and you're
[00:16:23] just getting stuff. And so more and more
[00:16:25] these agents are going to start going
[00:16:27] out doing stuff on behalf of us, saving
[00:16:29] us as individuals and as companies a ton
[00:16:31] of time. It's going to create some
[00:16:33] awkwardness because the people on the
[00:16:34] other side of it are going to be
[00:16:36] bombarded with all these agent requests
[00:16:38] and they don't have the infrastructure
[00:16:39] to handle it. The solution to that of
[00:16:41] course is for them also to use agents
[00:16:43] and then we'll have an agent economy
[00:16:45] where the majority of the transactions
[00:16:47] the more majority of the interactions
[00:16:49] are going to be agents talking to each
[00:16:51] other. Is that the bigger job
[00:16:53] displacement concern is is when you have
[00:16:56] an agentic economy that people are that
[00:16:59] are not becoming power users of AI are
[00:17:01] suddenly going to be more challenging to
[00:17:03] deal with than an agent that can
[00:17:05] actually be asked to complete that work,
[00:17:08] not just help with it.
[00:17:09] >> It could certainly lead to job
[00:17:10] displacement. I don't want to sugarcoat
[00:17:12] that. But I also want to emphasize that
[00:17:14] there's an opportunity to to grow the
[00:17:15] pie a lot. You know, historically, every
[00:17:19] technology has made us more productive,
[00:17:21] but we're at close to all-time
[00:17:23] employment right now. And going forward,
[00:17:26] at least for for a reasonable period of
[00:17:28] time, there's an opportunity to use this
[00:17:30] to grow the pie. I look around the
[00:17:32] world, I see a lot of unmet needs in
[00:17:35] health care, the environment, uh taking
[00:17:37] care of a lot of problems and you know,
[00:17:40] let's address all of those by creating
[00:17:42] more value rather than try to just do
[00:17:44] the same stuff with fewer people. So
[00:17:46] again, you're a technologist. You're not
[00:17:48] a policy guy fundamentally, but if you
[00:17:50] were applying that view of the world
[00:17:53] towards the people that are running in
[00:17:55] 2028 in the United States, what are the
[00:17:58] things, one or two things that you would
[00:18:00] like to see them uh more publicly
[00:18:03] pushing so that we can take advantage of
[00:18:06] these technologies effectively?
[00:18:07] >> Well, there's a whole list of them. I
[00:18:09] testified in Congress and I I I gave
[00:18:10] them a laundry list. Let me just pick
[00:18:12] out one that u actually wasn't on that
[00:18:14] list that I've come to appreciate a lot
[00:18:15] more, which is better measurement. Um it
[00:18:18] seems mundane, but sadly we've cut back
[00:18:21] on a lot of our ability to see what's
[00:18:23] happening. We're flying blind into the
[00:18:25] most turbulent time, I think, in all of
[00:18:27] history, all of American history, and we
[00:18:30] need to have more visibility into that.
[00:18:32] Um and in particular, there's a kind of
[00:18:35] measurement that I'm pushing for the
[00:18:36] labs to develop more, which is measuring
[00:18:39] what we call centur benchmarks. that is
[00:18:41] evaluations of how well these tools are
[00:18:43] doing when a human and machine work
[00:18:45] together rather than the machine by
[00:18:47] itself. Almost every benchmark we have
[00:18:49] in the Stanford AI index that we just
[00:18:51] published uh you know 420 of pages of
[00:18:54] these is how well an AI can do by itself
[00:18:57] on a particular task which is cool but
[00:19:00] in the real world you often get a lot
[00:19:02] more value from having a human and
[00:19:04] machine work together to do something
[00:19:05] maybe they never could have done before.
[00:19:07] We need benchmarks that measure that and
[00:19:10] they ultimately will steer the labs
[00:19:12] towards that. Um the engineers there,
[00:19:15] they're insanely good at hitting a
[00:19:17] benchmark once it gets published
[00:19:18] sometimes just within a few months. So
[00:19:21] let's publish benchmarks that are in the
[00:19:22] direction of this kind of shared benefit
[00:19:25] rather than just having it be how well
[00:19:27] can AI replace a person. So that's
[00:19:29] something for the labs, for government,
[00:19:31] and for policy makers. Let's do get more
[00:19:34] visibility into how AI is being used,
[00:19:36] what's happening with employment, what's
[00:19:38] happening with productivity, and have it
[00:19:40] be much more real time.
[00:19:41] >> Now, Eric, before we close, I want to
[00:19:42] take you in a slightly different
[00:19:43] direction because I'm a real believer um
[00:19:46] in uh human beings using technology to
[00:19:48] become more productive. I get a lot more
[00:19:51] skeptical when I see human beings
[00:19:53] engaging with technology as a supplement
[00:19:56] to their relationships. Mhm.
[00:19:58] >> And I'm interested in how you think
[00:20:01] about that reality. I mean, we've got
[00:20:04] these AI bots that we a lot a lot of
[00:20:07] people start treating as if they were
[00:20:10] human, as if they were conscious.
[00:20:11] They're not
[00:20:12] >> as if they care about you. They don't.
[00:20:15] They're programmed for engagement
[00:20:17] frequently. That's right. Americans are
[00:20:19] sus. We're We're very susceptible to
[00:20:21] that as human beings. How should we deal
[00:20:23] with that?
[00:20:24] >> I'm as worried as you are. Um, I I agree
[00:20:27] that these things can be superhuman, not
[00:20:30] just an intelligence, but also an
[00:20:32] interpersonal EQ. They know exactly
[00:20:34] which buttons to push. You know, I have
[00:20:36] a friend who was kind of an AI skeptic.
[00:20:38] He's been working with Muse more and
[00:20:40] more. He refers to Muse as a as a she
[00:20:43] and is just uh it's cute to see how much
[00:20:46] he appreciates everything that Muse can
[00:20:47] do, but sometimes it's like a little
[00:20:49] over the line there.
[00:20:50] >> Cute in quotes. Yeah. Yeah.
[00:20:52] >> Yes. Yeah.
[00:20:52] >> Does he dress Muse in outfits, too? No,
[00:20:54] it's not. I it's getting beyond cute,
[00:20:56] you know,
[00:20:57] >> not as far as I know. But but the
[00:20:59] reality is is, you know, we all crave,
[00:21:01] you know, validation and and somebody
[00:21:03] who's funny and interesting and and
[00:21:05] wants to listen to us. Um, and these uh
[00:21:08] bots are very good at simulating that
[00:21:11] and that can be appealing for for
[00:21:13] millions of people. At the same time, it
[00:21:15] may come at the expense of real human
[00:21:17] inter relationships. Um, that's probably
[00:21:20] not good for their mental health in the
[00:21:21] long run, and I don't think it's good
[00:21:23] for society. I mean, we saw a similar
[00:21:25] thing play out with social media. A lot
[00:21:27] of us were very hopeful that social
[00:21:29] media would connect the world and in
[00:21:30] some ways it did. It also had a lot of
[00:21:32] unanticipated negative effects. I hope
[00:21:34] we can get a front of it this time
[00:21:36] around.
[00:21:37] >> Thanks so much, Eric Bolson. You are
[00:21:39] someone we should be listening to.
[00:21:41] >> Fun talking to you always.
[00:21:43] [music]
[00:21:45] >> That's it for today's edition of the
[00:21:47] GZero World podcast. Why not make it
[00:21:49] official? Why don't you rate and review
[00:21:50] GZO World? Five stars. [music] Only five
[00:21:52] stars. Otherwise, don't do it on Apple,
[00:21:54] Spotify, or wherever you get your
[00:21:56] podcast. Tell [music] your friends.
[00:22:03] [music]
[00:22:07] Cox Enterprises is proud to support
[00:22:09] GZERO. Cox is a family-run company that
[00:22:12] has thrived across three centuries.
[00:22:14] We're building a brighter future in
[00:22:16] automotive, greenhouse agriculture,
[00:22:19] clean tech, environmental conservation,
[00:22:21] and beyond. Cox Enterprises in the
[00:22:24] business of what's next since 1898.
[00:22:27] Learn more at coxenterprises.com.
