---
record_id: "podcast:aaec626d-440f-42d6-8460-0b3c1bc61cb4"
episode_id: aaec626d-440f-42d6-8460-0b3c1bc61cb4
title: "Ben Goertzel on AGI: We’re in the Late Pre-Singularity"
podcast_title: Singularity.FM
url: "https://pocketcasts.com/podcast/singularityfm/220196b0-5d6e-012e-2467-00163e1b201c/ben-goertzel-on-agi-were-in-the-late-pre-singularity/aaec626d-440f-42d6-8460-0b3c1bc61cb4"
audio_url: "https://pocketcasts.com/podcast/singularityfm/220196b0-5d6e-012e-2467-00163e1b201c/ben-goertzel-on-agi-were-in-the-late-pre-singularity/aaec626d-440f-42d6-8460-0b3c1bc61cb4"
feed_guid: null
feed_url: "https://feeds.feedburner.com/SingularityWeblogPodcasts"
published_at: null
published_local_date: null
played_date: 2026-12-13
played_at: "2026-12-13T12:00:00Z"
play_count: 1
duration_seconds: 5160
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 2
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: youtube-captions
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: bb145c36724e6419bd676d299ad96e615606938eba47430504154b2fb14d1ca3
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, primary-source-video, "system:cognitive", "marker:<lab>"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Goertzel — who coined "artificial general intelligence" around 2002–03 and edited the 2005 Springer volume of that name (contributors included Shane Legg, later a DeepMind co-founder, Pei Wang of non-axiomatic reasoning, and Peter Voss of AGI Inc.) — spends the first half of the conversation policing definitions. He argues AI has never had a rigorous definition (it began in the 1950s as an informal label for "make machines smart"), that intelligence itself is ill-defined in psychology and biology (IQ tests miss things like navigating New York streets; animal cognition is incommensurable), and that natural concepts are inherently fuzzy — is Bob Dylan rock and roll, is a virus alive, what is time — with a second layer of confusion deliberately added by people who profit or gain status from it. By contrast he treats AGI as a genuinely scientific, mathematically specifiable concept with several competing formalizations, and as a gradation rather than a threshold, making "human level" an arbitrary marker (he half-jokes ~120 IQ). Superintelligence, per Bostrom and 19th-century usage, means far above human *and* above collective-human capability — a lone smart human can prove the Riemann hypothesis where no number of chimpanzees can. The singularity, as envisioned by Vernor Vinge (transcribed "Verer Vinci") and popularized by Kurzweil's 2005 *The Singularity Is Near*, is the point where technological progress outruns human comprehension; Kurzweil's 2029 AGI / 2045 singularity split now looks implausible to Goertzel, since an AGI with LLMs, Lean, Mathematica and chip fabs shouldn't need 16 more years. On timelines he revises his 2010 estimate (5–30 years) to 2–5 years for human-level AGI, and claims a Manhattan-Project-scale program launched in 2010 could have delivered AGI by 2015–2020. Much of the middle is a spat over AI economics: the host cites Exponential View's data that Anthropic's spend-per-dollar-of-revenue has fallen from ~80 cents, with annualized revenue near $80B, quarterly net losses of $14B/$66B/$23B, and $9B of compute in H1 2026 split $2.5B inference / $6.5B training and research; Goertzel counters that this ignores debt-financed hardware capex, that OpenAI and Anthropic fund AGI-directed R&D from capital markets rather than chatbot profits (unlike Google, which cross-subsidizes from search/ads), and that Anthropic may have curated its financials for its IPO. Technically, his key claim is that LLMs have huge *breadth* (internet-scale training data) relative to *generalization* — the distinction from his 2009 "broad AI" paper — so scaling transformers alone won't yield human-level AGI, though current systems (Claude, Gemini, ChatGPT, Claude Code, Codex, frontier models he calls Mythos and Fable) are complex harnesses wrapping transformers with symbolic provers like Lean 4 and specialized memory, muddying the narrow-AI/AGI line. He also invokes Drexlerian molecular assemblers, Merkle- and "Robert Freda"-style nanomedicine and brain repair as things the species as a whole still hasn't delivered.

For practical use, the most transferable item is the definitional toolkit: when a lab or headline claims "AGI," ask whether they mean human-level general intelligence, a gradation point on a formal measure, or merely superhuman performance on one narrow task — Goertzel notes "AGI" and "specialized superintelligence" are now used loosely enough to make the word unfalsifiable, and his breadth-vs-generalization distinction gives you a concrete test (does the system extrapolate beyond its training distribution, or is it just ingesting more data?). Treat the 2–5 year AGI estimate as one informed but interested forecast, and note the structural risk he raises: frontier R&D is financed by venture capital and debt rather than product profit, so a funding or credit-market shock could reshape timelines independently of technical progress — worth checking against actual capex and compute-allocation disclosures rather than revenue ratios, which he disputes. Research leads named in the episode: Goertzel's 2005 *Artificial General Intelligence* and his 2009 broad-AI paper, Kurzweil's *The Singularity Is Near* (2005), Bostrom's *Superintelligence*, Gerald Feinberg's *The Prometheus Project* (1968, transcribed "Gerald Fineberg") as the origin document for the superintelligence/nanotech/longevity triad, plus Singularity.net and the ASI Alliance. Follow-up questions the excerpt leaves open: how much of frontier-lab compute is actually directed at AGI-oriented training versus cheaper sub-AGI products; whether tool-and-memory harnesses (Lean 4, code agents) represent genuine AGI progress or a durable substitute for it; what would falsify the 2–5 year claim; and how embodied intelligence — explicitly unmeasured by IQ tests — factors into the timeline. On the health side the episode only gestures at the payoff case (superintelligence enabling nanoscale medicine and brain/aging repair that humanity collectively hasn't achieved), so any personal longevity decisions should be treated as resting on an unproven chain of assumptions rather than on evidence presented here; note also that the supplied transcript is truncated mid-sentence, so later arguments on safety, cognition and medicine aren't captured.

## Transcript

[00:00:13] [music]
[00:00:16] Singularity.
[00:00:21] My name is Nicola and you're watching
[00:00:24] Singularity FM, the place where we
[00:00:27] interview the future. If you guys enjoy
[00:00:29] this podcast, you can support it by
[00:00:31] writing a review on iTunes or by simply
[00:00:34] becoming a patron at interviewthe.com.
[00:00:40] My guest today is Dr. Ben Gords. Ben was
[00:00:44] the person who popularized
[00:00:46] the term artificial general intelligence
[00:00:49] more than 20 years ago and has spent his
[00:00:53] career trying to build it. Gortio lead
[00:00:56] singularity.net net, the artificial
[00:00:59] super intelligence alliance and helped
[00:01:02] create Sophia the robot. A mathematician
[00:01:05] by training, Ben has written over 25
[00:01:08] books and 150 research papers. So,
[00:01:12] welcome to Singularity FM, Ben.
[00:01:15] >> Yeah. Yeah. Thanks. Uh glad glad glad to
[00:01:17] be here and indeed
[00:01:20] a lot of interesting things have uh have
[00:01:23] happened since since you and I last
[00:01:26] talked some time ago.
[00:01:28] >> Yeah, for those of our viewers and
[00:01:30] listeners who may not be aware, I
[00:01:33] started podcasting in 2009.
[00:01:36] Uh and of course this was the first
[00:01:38] podcast in the world on the topics
[00:01:40] related to artificial intelligence, the
[00:01:42] singularity and transhumanism and so on.
[00:01:45] And Ben was probably the third or the
[00:01:47] fourth interview I ever did in early
[00:01:50] 2010.
[00:01:51] Uh, and for a variety of reasons, I
[00:01:54] mean, he was so nice and so generous
[00:01:56] because the first interview, I don't
[00:01:57] know if you remember this embarrassing
[00:01:59] fact, but the first time I did your an
[00:02:01] interview with you, we had to record it
[00:02:04] three times because the first two times
[00:02:08] the recording didn't happen. It was one
[00:02:10] of the most embarrassing things ever.
[00:02:15] I I did not I did not res remember that
[00:02:18] uh factoid, but so it uh didn't didn't
[00:02:22] uh scar me permanently or anything. And
[00:02:25] indeed,
[00:02:26] you know, while that's a long time ago,
[00:02:30] I' I'd been thinking about the
[00:02:32] singularity and related topics
[00:02:36] already by that point for
[00:02:40] I I don't know how long uh 40 years or
[00:02:43] something
[00:02:44] >> probably. I started thinking about the
[00:02:46] stuff in the early 1970s when I was a
[00:02:48] kid and started re reading about you
[00:02:52] know super intelligence and
[00:02:53] nanotechnology and and the super
[00:02:56] longevity which was already that was
[00:03:01] already a well-known area for
[00:03:03] investigation by a small frontier of
[00:03:07] crazy geniuses like uh Gerald Fineberg I
[00:03:10] read his book the Prometheus project
[00:03:12] which is written in in ' 68 right and
[00:03:14] And I mean that that laid out the whole
[00:03:16] thing of uh super intelligence,
[00:03:18] nanotech, super longevity. And my my dad
[00:03:22] was president of the Philadelphia
[00:03:24] chapter of the World Future Society in
[00:03:26] the 70s. And you you had people sitting
[00:03:28] around discussing these same topics
[00:03:33] seriously.
[00:03:34] And I thought this would happen within
[00:03:36] my lifetime. Honestly, I thought it
[00:03:38] would happen when I was a little bit
[00:03:40] younger, but I mean, I'm about to turn
[00:03:43] 60, you know, and my health is all
[00:03:46] right. I'm feeling okay. And like here
[00:03:48] we are like the the singularity.
[00:03:51] [snorts] It was already near then in the
[00:03:53] scope of human history. Let on on the
[00:03:56] other hand, now now it's really really
[00:03:59] near and it's not doesn't even make you
[00:04:01] a weird guy to say so. Right. And in in
[00:04:04] fact, if you say we may not have super
[00:04:06] intelligence for another three or four
[00:04:08] years, then you'll get major tech
[00:04:11] industry leaders saying, "What are you
[00:04:12] talking about? We launched it last
[00:04:14] month." Or or no, no, it's coming next
[00:04:16] year. Right. So, it's a certainly
[00:04:20] I haven't gone back and watched our our
[00:04:23] uh interview from way back when, but I
[00:04:26] mean a lot of the things you and I and
[00:04:29] other uh out there futurists
[00:04:32] were thinking about in the 70s, 80s,
[00:04:34] 90s, early as and teens and so on. Like
[00:04:38] now, now many of these things are much
[00:04:42] more mainstream. On the other hand, as
[00:04:45] we'll get into during the next hour,
[00:04:47] there's an awful lot of weird confusion
[00:04:50] about many of these
[00:04:53] >> in fact and and so we are trying to
[00:04:57] bring some clarity and maybe if I may
[00:05:00] dare say some direction.
[00:05:04] Yeah, I think bringing bringing clarity
[00:05:06] to people's understanding of the
[00:05:08] singularity is probably even more
[00:05:10] difficult than creating the singularity,
[00:05:12] right? So I mean because people people
[00:05:17] don't always want to be clear. I I I I
[00:05:20] think that that's that's a core issue.
[00:05:22] Like this gets at contradictions at the
[00:05:25] heart of of of human nature and at
[00:05:29] problems people have that they don't
[00:05:31] feel comfortable
[00:05:33] resolving. But yet the technology is is
[00:05:37] rolling forward anyway, right? Because
[00:05:39] it's just it's doing so much good. It's
[00:05:42] making people so much money and it's it
[00:05:45] is now driving its own progress as we
[00:05:47] always knew it would.
[00:05:49] Okay, Ben. So, I I actually did go and
[00:05:51] re-watch our interview, so I have that
[00:05:53] advantage. And I have a few questions
[00:05:56] that I wanted to kind of roll back from
[00:05:58] the time frame of 2010 forward. Uh, but
[00:06:04] maybe even before we get there, because
[00:06:06] you make an interesting point here about
[00:06:08] lack of clarity, and I agree with you
[00:06:11] completely. I've done over 330
[00:06:13] interviews on the topic. I've never had
[00:06:15] two people give me the same definition
[00:06:18] about even things such as artificial
[00:06:21] intelligence, let alone the singularity.
[00:06:25] Right? So
[00:06:28] what do we require in your view
[00:06:33] to reach that clarity or what is
[00:06:36] preventing us from get that clarity in
[00:06:39] our conversation about artificial
[00:06:42] intelligence and the technological
[00:06:43] singularity in your opinion? Why haven't
[00:06:45] we done it? I've done you know this now
[00:06:48] for 16 years. You've worked on it for
[00:06:50] 40.
[00:06:52] uh it's the most popular issue it seems
[00:06:56] nowadays across all media and all
[00:06:58] continents maybe even dare I say across
[00:07:03] all ages and professions and genders etc
[00:07:07] and yet it doesn't seem that we're
[00:07:09] getting any clearer do we are we
[00:07:12] >> I I feel like
[00:07:15] human cultural concepts
[00:07:18] simply do not have the level of clarity
[00:07:20] that
[00:07:22] autistic people want them to have,
[00:07:24] right? [laughter] I mean I mean look
[00:07:27] what's what's rock and roll, you know?
[00:07:29] It's it's it's it's it's not clear. Is
[00:07:31] Bob Dylan rock and roll? Like we we we
[00:07:34] still don't know. Now they want to
[00:07:36] induce John Col Train into the Rock and
[00:07:37] Roll Hall of Fame, right? I mean,
[00:07:40] natural concepts are are vague. Like
[00:07:43] what what's life in biology? Is a virus
[00:07:46] alive? I mean, there there are
[00:07:48] borderline cases. So I mean what what is
[00:07:52] what is art? There's many many
[00:07:56] theoretical papers
[00:07:58] spilled out on this and even in physics
[00:08:02] like what is time you know you know
[00:08:04] there's a whole deep study of the
[00:08:06] philosophy of of time we have a
[00:08:08] pragmatic understanding we all most look
[00:08:11] at the same clocks but at a foundational
[00:08:14] level I mean confusion
[00:08:17] confusion uh is replete in in all fields
[00:08:22] of of of human endeavor. And as a
[00:08:26] mathematician, which is my original
[00:08:28] background,
[00:08:30] the way I tend to deal with these things
[00:08:32] is
[00:08:34] let me carve out some clarity for the
[00:08:36] purpose of what I'm doing right now.
[00:08:37] Like, let me I'll lay down the
[00:08:39] definitions. I mean, I'll tell you what
[00:08:41] they are. I I I'll work with those. And
[00:08:44] if someone else is going to define
[00:08:45] things differently, let let them let
[00:08:48] them do it, right? And and I think
[00:08:53] however having said that
[00:08:57] additional confusion beyond what is
[00:09:00] imminent in
[00:09:02] human conception generally additional
[00:09:05] confusion is being added on singularity
[00:09:07] and AGI related matters by people who
[00:09:10] can make make money or increase social
[00:09:13] status by by by confusing things. So
[00:09:16] there's there's another layer of
[00:09:18] confusion being layered onto what would
[00:09:20] would would naturally be there be
[00:09:23] [snorts] there
[00:09:25] already, right? And we can
[00:09:27] >> in Bulgaria where I'm originally from
[00:09:29] there is a proverb that says
[00:09:32] in muddy water big fish is caught.
[00:09:36] So and nowadays
[00:09:39] AI or AGI seems to be the biggest fish
[00:09:42] in the history of our civilization
[00:09:45] perhaps many people are going after
[00:09:48] catching that one. So, one of our major
[00:09:52] missions actually because it was only
[00:09:55] one of my, you know, first couple of
[00:09:57] interviews when I interviewed you
[00:09:59] originally in 2010 was to define the
[00:10:02] terms and so I wouldn't miss this second
[00:10:04] opportunity with you as the person who
[00:10:08] popularized
[00:10:10] the term artificial general
[00:10:11] intelligence. Can you please just
[00:10:13] quickly lay out the three terms we're or
[00:10:16] maybe four terms we're we're working
[00:10:18] with artificial intelligence, artificial
[00:10:21] general intelligence, artificial super
[00:10:23] intelligence, and the singularity so
[00:10:26] that we're clear.
[00:10:27] >> So I mean the the term AI really doesn't
[00:10:34] have an acknowledged rigorous
[00:10:36] definition. I mean AI emerged as in the
[00:10:40] 1950s as an informal definition of the
[00:10:43] pursuit to make
[00:10:47] machines smart, right? And that that's
[00:10:49] really all it was. It was machines who
[00:10:51] play chess or checkers, solve algebra
[00:10:53] problems, walk walk down the street, uh
[00:10:57] govern a nation, right? I mean, it was a
[00:10:59] it was a sort of a informal term of art
[00:11:03] rather than something rigorously
[00:11:05] defined. And of course, intelligence as
[00:11:08] a whole is not
[00:11:11] so precisely defined within psychology
[00:11:15] or or biology. Like everyone knows, you
[00:11:19] know, the IQ test measures something,
[00:11:21] but it doesn't measure everything that
[00:11:23] we informally think of as intelligence.
[00:11:25] And then animal psychologists don't have
[00:11:28] a way to measure whether cats are
[00:11:29] smarter than dogs or something, right?
[00:11:31] They're they're intelligent in in
[00:11:33] different in different ways. So I mean I
[00:11:36] think there's not too much
[00:11:39] magic in the definition of of AI it's it
[00:11:44] itself what what did happen during the
[00:11:47] history of the AI field was that it
[00:11:50] originated with an attempt to make
[00:11:52] thinking machines that can think with
[00:11:54] the full generality and grandeur of
[00:11:56] human beings and it sort of gravitated
[00:11:59] toward
[00:12:01] focusing on machines that can do
[00:12:03] particular smart things like one one
[00:12:05] machine, one software program plays
[00:12:08] chess, one drives a car, one diagnose
[00:12:10] diseases. And that that I viewed as the
[00:12:12] emergence of
[00:12:14] what I called narrow AI, AI that do
[00:12:17] highly particular things. And that was a
[00:12:22] a learning, right? Because originally
[00:12:24] people didn't realize it would be easier
[00:12:26] to make computers that were only smart
[00:12:27] in one thing rather than across a lot of
[00:12:29] things. the AGI, artificial general
[00:12:32] intelligence.
[00:12:34] That's a term I cooked up in
[00:12:39] 2002 or three, which I ended up using as
[00:12:41] a title of a a book, an edited volume
[00:12:45] published by Springer in 2005.
[00:12:48] And the reason I cooked up that
[00:12:54] phrase for a book title is
[00:12:57] the book was focused on AI that really
[00:13:00] could think like people. And
[00:13:03] in particular, you wanted an AI that
[00:13:05] wasn't restricted to any small set of
[00:13:06] tasks, but an AI that could generalize,
[00:13:11] make creative leaps of imagination, you
[00:13:13] know, beyond the specific things that it
[00:13:16] had been programmed for. and the
[00:13:18] specific things it had been taught and
[00:13:21] we didn't have a good word for AI with
[00:13:24] that sort of creative generalization
[00:13:28] capability. I was calling it real AI
[00:13:31] like Ray Kurszswall was referring to it
[00:13:33] as strong AI but then [snorts] strong AI
[00:13:36] in the cognitive science field referred
[00:13:38] to the hypothesis that AI could be
[00:13:40] conscious in the same sense as people
[00:13:43] and I didn't want to muddy things with
[00:13:44] that. song.
[00:13:45] >> It's muddying it for me too much because
[00:13:48] it reminds me to the real Trump person.
[00:13:51] >> Yeah. Well, back back then Trump was uh
[00:13:56] was only presidential candidate on the
[00:13:58] Simpsons, right? He he was not not in
[00:14:00] real life. book. So the author's
[00:14:04] contributing chapters to that book
[00:14:06] included Shane Le who had previously
[00:14:08] worked for me and then later on went to
[00:14:11] co-ound deep mind which became Google
[00:14:13] deep mind and included uh Pay Wang a
[00:14:17] Chinese AI researcher creator of the
[00:14:19] non-aximatic reasoning system and in
[00:14:22] included uh Peter Vos who runs AGI Inc.
[00:14:26] now and [snorts] we had an email
[00:14:29] discussion about what to title the book
[00:14:31] and out of that came the idea to title
[00:14:34] it artificial general int intelligence
[00:14:38] and
[00:14:40] I [snorts] remember pay was advocating
[00:14:42] for GI general artificial intelligence
[00:14:45] which is the order you put it in in in
[00:14:48] in Chinese right and
[00:14:51] Shane and Peter advocating for AGI I put
[00:14:54] it on the book then I started
[00:14:56] What about the super intelligence part?
[00:14:59] >> So,
[00:15:02] AGI, we had a number of mathematical
[00:15:06] definitions for it. So, you can sort of
[00:15:08] boil down in a few different ways what
[00:15:12] it means for a system to be able to
[00:15:15] generally learn and generalize beyond
[00:15:16] its history and like improvise and
[00:15:18] figure out what it's going. So that
[00:15:22] unlike AI or super intelligence, AGI
[00:15:26] does have
[00:15:29] a number of precise math definitions.
[00:15:31] Now there's debates over exactly which
[00:15:34] of those definitions to choose for which
[00:15:36] purpose, but I would say it's it's a
[00:15:38] fully scientific concept.
[00:15:40] >> [snorts]
[00:15:41] >> However, as a fully scientific concept
[00:15:44] with various ways to mathematically
[00:15:46] specify it, it's a gradation. So, you
[00:15:50] can have a degree of general
[00:15:51] intelligence
[00:15:52] and you could have a lower degree or
[00:15:54] higher degree of general intelligence.
[00:15:56] And when you view it that way, the human
[00:15:58] level of general intelligence is a
[00:16:00] somewhat arbitrary
[00:16:03] point, right? Just like human level
[00:16:06] weightlifting prowess or running speed.
[00:16:09] It's not a fundamental constant of
[00:16:11] nature. It's just how well humans happen
[00:16:13] to be able to do to do the thing. Right.
[00:16:15] >> But it is within a reasonable range. You
[00:16:17] can call it like 120 IQ or something.
[00:16:22] >> Sure. Although the IQ test doesn't even
[00:16:24] measure the ability to walk through the
[00:16:26] streets in New York.
[00:16:27] >> Sure. Just like weightlifting doesn't
[00:16:29] measure. Exactly.
[00:16:30] >> Right. Right. Right. So some aspects of
[00:16:32] embodied human intelligence that are
[00:16:35] hard for AI software now are even not
[00:16:37] even measured in the in in the IQ test,
[00:16:39] right? Because the the IQ test focuses
[00:16:42] on those things that tend to be more
[00:16:44] differential among people rather than
[00:16:47] like basic language fluency or something
[00:16:49] like aspects of human intelligence that
[00:16:51] are are pervasive among all biologically
[00:16:54] and culturally norm normal people. So
[00:16:57] super intelligence then roughly speaking
[00:17:02] that refers to systems with a level of
[00:17:05] general intelligence well above the
[00:17:07] human level of general intelligence.
[00:17:08] Right? And if you consider that way it
[00:17:10] has a fairly precise definition.
[00:17:13] However,
[00:17:16] people in the business world and media
[00:17:18] are now using these words in
[00:17:21] somewhat looser ways than what I've just
[00:17:24] described. So many people now use the
[00:17:26] word AGI just to mean human level AGI.
[00:17:28] Like we've reached AGI, right? And
[00:17:32] then having the level of general
[00:17:33] intelligence of a dog or a worm. Well,
[00:17:36] that's higher than a rock or an amoeba.
[00:17:38] That wouldn't qualify, right? So for
[00:17:41] super intelligence, people are now
[00:17:43] talking about specialized super
[00:17:46] intelligence. Okay, this system may not
[00:17:49] be more generally intelligent than
[00:17:51] people overall. It may not be as smart
[00:17:54] as people at everything, but it's way
[00:17:56] smarter than people at this or that
[00:17:58] particular thing. And then
[00:18:00] >> what about the idea that artificial
[00:18:03] super intelligence may be the equivalent
[00:18:06] of the intelligence of all of humanity
[00:18:08] put together as an arbitrary line? I
[00:18:14] that's not the way I would think about
[00:18:16] it because I mean I would say
[00:18:19] [clears throat]
[00:18:23] a proper super intelligence
[00:18:26] with a level of int general intelligence
[00:18:28] far beyond the human should be able to
[00:18:31] do things
[00:18:33] no collective of humans can do. in the
[00:18:35] same sense that like a single smart
[00:18:38] human can figure things out that no
[00:18:40] number of dogs or chimpanzees is going
[00:18:42] to figure out like adding more dogs or
[00:18:44] chimps doesn't really allow it doesn't
[00:18:48] give you a brain that can prove the
[00:18:49] remon hypothesis or or write a poem
[00:18:52] right so I mean I think just adding a
[00:18:55] bunch of humans and IT systems together
[00:18:59] of course in a sense human culture has
[00:19:02] an intelligence beyond the level of of
[00:19:04] of of of an individual
[00:19:07] human and no individual human is going
[00:19:09] to invent modern math, physics or
[00:19:12] literature, right? So yes, human culture
[00:19:15] has intelligence beyond individual human
[00:19:17] just just as a you know a tribe of
[00:19:19] chimpanzees has intelligence beyond any
[00:19:22] individual chimpanzeee but but even more
[00:19:24] so but I would say as the term super
[00:19:27] intelligence is normally used if you go
[00:19:31] back to Nick Bowm's book super
[00:19:33] intelligence or to earlier uses of the
[00:19:36] term in the 1800s they tended to refer
[00:19:39] to systems that are way way way above
[00:19:42] above human level general intelligence
[00:19:44] and and way above collective human level
[00:19:47] intelligence also.
[00:19:50] >> Well, in 2010 you told me that
[00:19:55] AGI could arrive within five to 30 years
[00:19:59] depending on funding and attention.
[00:20:02] It's been 16 years and this year alone
[00:20:06] we're spending probably pushing a
[00:20:09] trillion dollars.
[00:20:11] So, how long until AGI?
[00:20:16] >> Only in the last few years, only since
[00:20:20] GPT3 or 3.5 or something, let's say,
[00:20:24] have we really seen the world start to
[00:20:28] make a push toward building AGI. And so
[00:20:31] I I would say [snorts] what I was
[00:20:33] thinking in 2010 is like if there was a
[00:20:36] Manhattan project scale effort to build
[00:20:39] AGI,
[00:20:40] yeah, [snorts] it could be 5 years,
[00:20:42] seven years, eight years, something. And
[00:20:44] and I and I do I do think that I mean it
[00:20:48] would have taken a lot of money on
[00:20:51] supercomputers at that point, right?
[00:20:53] Because
[00:20:55] computers then were
[00:20:58] much weaker than what we have now.
[00:20:59] Again,
[00:21:01] had we put money into building AGI
[00:21:04] supercomputers, then
[00:21:07] with five or seven years on hardware
[00:21:09] effort, you could have made some amazing
[00:21:10] AGI supercomputers also maybe using
[00:21:13] different computer architectures like in
[00:21:15] the 80s you had Danny Hillis's
[00:21:19] connection machine made by thinking
[00:21:20] machines inc and so forth. So yeah, it
[00:21:23] would have taken an allout effort on
[00:21:25] hardware scaling and an allout effort on
[00:21:27] on AI software. But but I I would stand
[00:21:30] by that. Like I think humanity [snorts]
[00:21:32] could have made AGI,
[00:21:35] you know, between 2015 and 2020 if it's
[00:21:38] if we'd started pushing
[00:21:41] fullon with Manhattan project scale
[00:21:43] effort in in 2010.
[00:21:45] >> Well, we do have a Manhattan project
[00:21:47] right now. So what's your kind of time
[00:21:50] current timeline?
[00:21:52] I think we could get there within two to
[00:21:56] five years from now to to human level
[00:21:58] AGI. I I I would say
[00:22:03] there's a lot of money in the AI
[00:22:05] industry now
[00:22:08] a lot [snorts] of that is going into
[00:22:09] providing
[00:22:11] current levels of chatbot functionality
[00:22:14] to a lot of people at relatively modest
[00:22:17] cost. That's a related problem to
[00:22:20] building AGI, but it's not exactly the
[00:22:22] same thing as a Manhattan project for
[00:22:24] AGI. And you can see even within the
[00:22:27] Frontier LLM labs like they have
[00:22:30] projects aimed at making very very smart
[00:22:33] models that may be expensive to operate,
[00:22:36] then they have other initiatives aimed
[00:22:38] at making models that can do reasonably
[00:22:42] smart things for 20 bucks a month for
[00:22:44] for users, right? And I mean those are
[00:22:47] those are related but distinct
[00:22:49] initiatives. So we we can't say that all
[00:22:52] the money going into the AI industry
[00:22:54] [snorts] is now going into working on
[00:22:57] >> but the industry is now almost
[00:22:58] self-sufficient. You see the burn rate
[00:23:01] of anthropic is diminishing. In other
[00:23:03] words to generate a dollar of revenue a
[00:23:06] year ago they had to spend something
[00:23:08] like 80 cents a dollar. So to generate a
[00:23:12] dollar.
[00:23:13] >> I I I don't I don't believe that's
[00:23:15] accurate. I I think you're ignoring all
[00:23:17] the capex on hardware there.
[00:23:19] Well, that's the latest stats that I was
[00:23:22] uh looking at from Azimazar at
[00:23:26] exponential
[00:23:28] uh who looks at kind of the entire graph
[00:23:31] on hardware, software and all capital X
[00:23:34] and according to his data the burn rate
[00:23:37] or the the return rate is improving.
[00:23:41] >> Um the return rate
[00:23:43] >> is is is
[00:23:45] improving. Yeah. But but the capex on
[00:23:48] hardware has been huge and largely debt
[00:23:52] financed. Right.
[00:23:54] >> Sure.
[00:23:56] >> So I I I
[00:24:00] think that
[00:24:06] [snorts]
[00:24:06] Yeah. I mean, it's
[00:24:09] it's
[00:24:11] fairly well balanced now in [snorts]
[00:24:13] terms of like spending. Maybe they spend
[00:24:15] a little less than a dollar to get a
[00:24:20] dollar of revenue, but I don't think
[00:24:22] that counts all the compute spend on
[00:24:26] training and and research, which is much
[00:24:29] much of their
[00:24:31] compute expense, right? Like so if you
[00:24:33] look [snorts]
[00:24:35] >> according to Ozim it does but
[00:24:38] >> well in the f in in the first half of
[00:24:40] 2026
[00:24:42] anthropic spent like $9 billion on
[00:24:44] compute two and a half billion was on
[00:24:47] revenue generating workloads six and a
[00:24:49] half billion was on training and
[00:24:51] research and I mean I I think the figure
[00:24:54] you're looking at is [snorts]
[00:24:56] I mean the
[00:24:57] >> they've grown by a factor of six or
[00:25:00] something I forget. So their annualized
[00:25:03] in their last quarter their annualized
[00:25:06] revenue was pushing $80 billion. So in
[00:25:10] the AI world especially when it comes to
[00:25:12] expenditure and revenue generation three
[00:25:15] quarters is like a very long time. So
[00:25:18] the ratio has changed tremendously since
[00:25:20] let's say the first quarter to the last
[00:25:22] quarter of 2026.
[00:25:24] [snorts]
[00:25:25] >> Yeah. I mean
[00:25:28] I mean we don't want to turn this into
[00:25:29] an economics debate but I mean if you
[00:25:31] look at the if you look at the filings
[00:25:34] from anthropic when they went public I
[00:25:38] mean their their [snorts]
[00:25:40] net losses are very large each quarter
[00:25:44] by generally accepted accounting
[00:25:47] principles because they
[00:25:48] >> diminishing
[00:25:51] >> um going up and down Q1 of two 2020 26
[00:25:56] net loss was like 14 billion. Q2 was 66
[00:25:59] billion. Q3 was 23 billion. I mean I
[00:26:03] mean it's it because because hardware
[00:26:06] expenditures are are chunky I I think
[00:26:10] rather than continual but they
[00:26:13] I think what is interesting is
[00:26:18] a huge chunk of their expense is indeed
[00:26:22] training new models and they're kind of
[00:26:24] close to break even maybe getting more
[00:26:26] efficient at delivering inference based
[00:26:29] on the models and making money for for
[00:26:31] delivering ing inference training the
[00:26:33] models. [snorts] Some of it is training
[00:26:36] models that are
[00:26:39] aimed at AGI being the smartest possible
[00:26:42] models like Mythos and and Fable and so
[00:26:44] forth, which these are not human level
[00:26:46] AGIS, but they're they're on that path,
[00:26:48] right? Some of that is aimed at training
[00:26:52] models that are not at the cutting edge,
[00:26:55] but they will do a lot of what most
[00:26:56] people need and and and then they can
[00:26:58] they can probably more easily make make
[00:27:00] a profit off those. And that's really
[00:27:02] the point I was making that the AI
[00:27:04] industry is becoming huge. I think it's
[00:27:06] going to overtake a whole bunch of the
[00:27:07] economy of the world. But the amount of
[00:27:10] money spent AI industry
[00:27:12] is not all being spent working toward
[00:27:15] AGI. I mean understandably a bunch of
[00:27:17] it's being spent working on making sub
[00:27:20] AGI systems make a profit for for the
[00:27:24] companies
[00:27:25] >> but when you consider the fact that the
[00:27:27] profit that's being generated for
[00:27:29] example the Manhattan pro uh project
[00:27:32] never had any profit right it entirely
[00:27:34] relied on government taxes to fund the
[00:27:37] the project this one doesn't just
[00:27:40] generate uh you know investments as its
[00:27:43] kind of revenue uh gener generation for
[00:27:46] the project itself but it actually has
[00:27:49] customer base that is exploding.
[00:27:51] >> It does it does but I mean the R&D the
[00:27:55] R&D being done by open AI and anthropic
[00:28:00] is now funded by VCs in the capital
[00:28:03] markets. It's not funded by profit from
[00:28:06] their chatbots. I mean Google
[00:28:09] Google is different right? I mean Google
[00:28:12] which invented transformer neural nets
[00:28:14] which later were used by chat GBT. I
[00:28:16] mean Google actually funded the
[00:28:18] invention of transformers and they're
[00:28:20] funding the roll out of Gemini and such
[00:28:23] largely via profits from from their
[00:28:25] search and ads business right so I mean
[00:28:27] in which are AI businesses as well
[00:28:29] albeit not AGI businesses. So for for
[00:28:33] Google, they're subsidizing the work
[00:28:36] toward AGI with profits from their
[00:28:38] traditional narrow AI businesses with
[00:28:41] OpenAI and anthropic.
[00:28:43] They're funding it via the the capital
[00:28:46] markets and
[00:28:48] >> yes, but according to Azimar and I do
[00:28:51] buy his numbers because he spent
[00:28:52] tremendous amount of time going as deep
[00:28:54] as possible for weeks upon weeks. uh
[00:28:58] that ratio is diminishing and almost
[00:29:00] equaling now and now they're having the
[00:29:03] fastest pay of return on investment in
[00:29:06] in the last quarter than they've ever
[00:29:07] had by the way. But anyway, that's a
[00:29:10] huge sidetrack for us.
[00:29:12] >> I believe that I believe that Anthropic
[00:29:18] curated their financials specifically
[00:29:20] for the purpose of their IPO.
[00:29:22] >> All companies who go through IPO do
[00:29:24] that. that that that's [laughter] no
[00:29:26] different.
[00:29:28] >> I'm just saying the fact that their
[00:29:29] numbers look best the quarter right
[00:29:31] before their IPO may may not be entirely
[00:29:35] coincidental, right? So
[00:29:37] >> that that's generally like the playbook,
[00:29:40] right? All companies going for IPO tend
[00:29:42] to do that. SpaceX tried to do that.
[00:29:44] Everyone does that. I think [snorts]
[00:29:48] another point about R&D expenditure
[00:29:53] toward AGI is how impressive the amount
[00:29:57] of R&D being spent on AGI is depends on
[00:30:00] how LLM pilled you are. And I I don't
[00:30:05] >> Well, I'm trying to get to that part.
[00:30:07] I'm trying to get to that part based on
[00:30:09] what you said here, right? But
[00:30:13] let me let me still because we're still
[00:30:15] we spent 40 30 minutes already and we
[00:30:18] still haven't even managed to cover
[00:30:19] what's the singularity. So I'm just like
[00:30:21] really concerned about how much time we
[00:30:23] have and how much I'm hoping to push us
[00:30:27] forward especially given that we
[00:30:29] actually have less than we thought we
[00:30:30] do. So
[00:30:33] where does the singularity fit here
[00:30:35] within these definitions? We covered AI,
[00:30:38] AGI and ASI. Where does the singularity
[00:30:41] fit here?
[00:30:43] >> The singularity
[00:30:45] as envisioned by Verer Vinci and then
[00:30:48] fleshed out and popularized by my friend
[00:30:51] Ray Kerszswall. [snorts] The singularity
[00:30:55] roughly refers to a point in time at
[00:30:57] which technological progress is almost
[00:31:02] infinite in speed relative to human
[00:31:03] understanding. So like your your phone
[00:31:06] is spitting out new Nobel Prize winning
[00:31:08] discoveries every 5 seconds and you you
[00:31:10] can't even keep up with it, right? And
[00:31:11] we're things are going fast now. We can
[00:31:14] feel that we're getting there, right?
[00:31:15] There's amazing new stuff happening in
[00:31:18] certain fields like AI every month, even
[00:31:21] every week, right? But we're not we're
[00:31:22] not there yet. And I think the
[00:31:25] singularity will require
[00:31:29] some level of super intelligence. It
[00:31:32] will require AI beyond AGI beyond the
[00:31:34] human level. So the way the way
[00:31:36] Kerszswir laid it out in his 2005 book,
[00:31:39] The Singularity is near, published the
[00:31:40] same year as my book on AGI, was he
[00:31:43] thought 2029 we were going to get human
[00:31:46] level AGI and 2045 we were going to get
[00:31:49] the singularity in effect super
[00:31:51] intelligence. And I think the notion of
[00:31:53] a 16-year gap between human level AGI
[00:31:57] and super intelligence, aka singularity,
[00:32:00] I think that no longer seems plausible
[00:32:02] to most educated observers. I think it
[00:32:04] seems clear now once you get to full on
[00:32:06] human level AGI that human level AGI you
[00:32:08] know it has LLMs it has lean forward it
[00:32:10] has Mathematica it has chip fabs how the
[00:32:14] hell is it going to take 16 more years
[00:32:15] to become a super intelligence
[00:32:18] >> and [snorts] I think it's perhaps
[00:32:20] Rey is closer to the idea that
[00:32:23] artificial super intelligence is
[00:32:25] basically artificial intelligence
[00:32:28] surpassing the level of all humanity's
[00:32:30] intelligence combined
[00:32:32] >> the singularity certainly implied that
[00:32:34] because we have all humanity combined
[00:32:37] right now and and we're not generating
[00:32:40] five Nobel Prize level discoveries on
[00:32:43] everyone's phone every five minutes,
[00:32:44] right? I mean, and we're not we're not
[00:32:47] building Drexlerian molecular nano
[00:32:49] assemblers. We're not doing, you know,
[00:32:52] Ralph Merkel style
[00:32:54] nano medicine and Robert Freda style nan
[00:32:56] medicine and, you know, repairing
[00:32:58] everyone's brain so we don't have to die
[00:33:00] of aging. So I mean there's a number of
[00:33:03] advanced technologies that Kerszwhile
[00:33:05] expected to come along with the
[00:33:06] singularity. The totality of the human
[00:33:08] species is not delivering right now. We
[00:33:12] might get there without AGI. The idea is
[00:33:15] that a slightly superhuman AGI can solve
[00:33:18] all these pesky little problems like
[00:33:20] nano assemblers and and aging much more
[00:33:24] rapidly than the totality of humanity is
[00:33:26] being able to.
[00:33:28] Now, in 2010, you told me that trying to
[00:33:32] grow narrow AI into AGI was like trying
[00:33:36] to do space flight by making bouncier
[00:33:38] and bouncier pogo sticks and that Google
[00:33:41] wasn't really funding AGI.
[00:33:44] 16 years later, Google has a search
[00:33:47] engine you can chat with, which is
[00:33:50] exactly what you described to us back
[00:33:52] then as sort of AGI.
[00:33:55] So, did the Pogo sticks get after all?
[00:33:58] >> I I never said that a search engine you
[00:34:00] can chat with would be AGI. I mean I
[00:34:03] mean of course not.
[00:34:06] >> Well, AI maybe. Let's say not AGI. AI.
[00:34:11] My my bad. My my poorer uh wording here.
[00:34:15] >> Yeah. Yeah. Yeah. I mean, we've just
[00:34:16] gone through some work to clarify these
[00:34:17] terms. That's
[00:34:18] >> Yes. Yes. I apologize. Yes. [snorts]
[00:34:21] >> Yeah. Yeah. No worries. I mean, I think
[00:34:23] I think that the advent of LLMs
[00:34:27] has wre havoc with the distinction
[00:34:32] between narrow AI and AGI. And not not
[00:34:37] in a way that messes with the
[00:34:39] foundational mathematical definition of
[00:34:41] AGI, but in in a way that messes with
[00:34:43] the way we informally
[00:34:46] thought about it. And I did in a 2009
[00:34:49] paper, I introduced a different
[00:34:52] mathematical definition of the breadth
[00:34:54] of an AI system. And what I defined as a
[00:34:56] broad AI system is one that can just do
[00:34:59] a lot of different things, right? And
[00:35:02] how can an AI system get to do a lot of
[00:35:04] different things? Well, one way is it
[00:35:07] can learn to do all those things by
[00:35:09] generalizing from a small number of
[00:35:11] things, which is how we learned during
[00:35:12] the course of our life. But another way
[00:35:14] you can become a broad AI and learn and
[00:35:16] able to do a lot of different things is
[00:35:18] just have a huge amount of training data
[00:35:20] fed into you. Right? And so what we have
[00:35:22] with LLMs
[00:35:24] if you parse it out carefully it's a
[00:35:27] system whose breadth of capability and
[00:35:31] breadth of intelligence greatly exceeds
[00:35:34] its generalization capability. And what
[00:35:38] what makes it
[00:35:40] subtle to parse out is
[00:35:43] LLMs are at their best they are kind of
[00:35:46] good at generalizing.
[00:35:49] They're not as good at generalizing as
[00:35:51] humans, but they are better at
[00:35:53] generalizing than previous narrow AI
[00:35:56] systems were. On the other hand, their
[00:35:59] breadth excels by a much greater factor
[00:36:02] than their generalization capability
[00:36:05] excels, which is because they have the
[00:36:07] whole damn internet as as their as their
[00:36:10] training data, and we're expanding it by
[00:36:11] putting physical intelligence data into
[00:36:13] the training training data sets, right?
[00:36:16] So, LLMs
[00:36:18] like in a
[00:36:21] mathematical sense, you could say
[00:36:24] they're still narrow AIS because they
[00:36:26] can't go that far beyond their training
[00:36:28] data. On the other hand, in a human
[00:36:31] sense, their training data is human
[00:36:33] civilization scale, not human individual
[00:36:35] scale. Right? So, from the standpoint of
[00:36:37] a human individual, they don't seem
[00:36:40] narrow at all. They seem they seem they
[00:36:42] seem in in insanely broad. However,
[00:36:46] going back to your question, yes, I I
[00:36:49] still think you could not simply scale
[00:36:52] up a transformer neural net, which is
[00:36:55] the core neural technology behind LLMs.
[00:36:57] You cannot simply scale up a transformer
[00:37:00] neural net to get
[00:37:03] a human level AGI system. However,
[00:37:06] something which is muddying the water a
[00:37:08] bit is that current
[00:37:12] LLMs like Claude or or Gemini or Chat
[00:37:18] GBT, these are not purely transformer
[00:37:21] neural nets. They're actually complex
[00:37:23] harnesses that wrap up transformer
[00:37:26] neural nets with a bunch of other tools,
[00:37:28] including, for example, symbolic
[00:37:30] reasoning tools of of of various sorts.
[00:37:33] So the the the the way the way that you
[00:37:37] get something like a proof of a remon
[00:37:38] hypothesis, it's not just a chatbot.
[00:37:41] It's an LLM working together with lean
[00:37:44] 4, which is a very sophisticated
[00:37:47] symbolic mathematical theorem proving
[00:37:49] tool working together with a bunch of
[00:37:51] specialized memory techniques aimed at
[00:37:54] memorizing the pieces of the math proof
[00:37:56] you you did before. Similarly, something
[00:37:58] like cloud code or codeex, there's a
[00:38:01] whole bunch of specialized reasoning
[00:38:02] tools for managing software code and
[00:38:05] memory of memory of of software code.
[00:38:07] So, what what what we're seeing is
[00:38:11] fairly complex cognitive architectures
[00:38:15] combining a bunch of different elements
[00:38:18] together wrapped in in a in a harness
[00:38:21] that does sort of agentic interaction
[00:38:24] with the world. And then you're seeing
[00:38:27] all the marketing effort go on the
[00:38:28] transformer neural net when there's
[00:38:31] actually a lot of other a lot of other
[00:38:33] components being being glombmed together
[00:38:35] in there. So it's it's not surprising
[00:38:38] when things get re get real they get
[00:38:40] complicated. So I think the the
[00:38:44] question now to me is do we get to AGI
[00:38:47] by a transformer centric architecture
[00:38:51] where we have a transformer in a harness
[00:38:53] with a bunch of tools. Do we get there
[00:38:55] by a transformer incorporating
[00:38:58] architecture where transformer neural
[00:39:00] nets are more like peers to a bunch of
[00:39:02] other AI components in a hybrid
[00:39:04] cognitive architecture? Or do you just
[00:39:06] get there by some totally different sort
[00:39:09] of AI that leaves LLMs by by by the
[00:39:12] wayside? And what what the Frontier Labs
[00:39:14] are doing is trying to make things that
[00:39:17] are transformer centric like they they
[00:39:19] wrap a bunch of other tools inside a
[00:39:21] harness along with a bigger and bigger
[00:39:23] LLM. What I'm working on now is
[00:39:26] transformer incorporating. We have
[00:39:27] symbolic logic methods. We have
[00:39:29] evolutionary learning and we do we do
[00:39:31] have LLMs also and we try to fine-tune
[00:39:33] the LLMs continually based on what the
[00:39:36] other components are doing. But the LLMs
[00:39:38] are a peer to other cognitive components
[00:39:41] rather than the center. And there are
[00:39:43] other people working on totally nonLM
[00:39:47] oriented AGI methods right now. And I
[00:39:50] think I think a non LLM method could
[00:39:52] work. I think it could work with an LLM
[00:39:55] as a peer among other tools. I'm not
[00:39:58] sure if you can get a full-on AGI with
[00:40:00] an LLM as as the central hub. I'm very
[00:40:04] sure you can't get a super intelligence
[00:40:06] that way, but maybe you can make a human
[00:40:08] level AGI that way because the LLM, I
[00:40:11] mean, it's it's a repository of all all
[00:40:13] all human knowledge, right?
[00:40:16] Well, if I were to bet, I would bet
[00:40:19] alongside you. I also myself don't think
[00:40:21] that LLMs are sufficient to get us
[00:40:24] there. But it's important to to be a
[00:40:27] little bit more uh discriminatory
[00:40:30] perhaps about the way we managed to get
[00:40:32] here because I was talking to someone
[00:40:34] recently who was telling me that
[00:40:36] actually it's precisely the opposite way
[00:40:38] of the way you you were saying that
[00:40:41] things are not going to happen. So
[00:40:44] according to that line of reasoning, we
[00:40:46] did turn narrow
[00:40:49] AI into a greater and greater and
[00:40:51] greater AI. So we started with Pong,
[00:40:54] then we went through Space Invaders,
[00:40:56] then we went through chess, then we went
[00:40:59] through Go, then we went through, you
[00:41:02] know, protein folding. And only then did
[00:41:06] we start going from, you know, alpha
[00:41:08] fold did we start going into like more
[00:41:12] sophistic sophisticated LLM kind of a an
[00:41:15] area. And so that person was arguing
[00:41:19] with me that the reason why LLMs are so
[00:41:22] hated uh but yet deserve the money
[00:41:26] poured into them is because they are the
[00:41:28] only thing that's been proven to work so
[00:41:30] far and it's the most
[00:41:33] >> well work for what I mean I mean LLMs
[00:41:35] don't do alpha fold they don't do alpha
[00:41:37] go right I mean LLM's
[00:41:41] >> they do a lot of things man
[00:41:42] >> in terms of like let's say any other
[00:41:46] practical ical daily applicability for
[00:41:49] business and individuals that they can
[00:41:52] grab and utilize for their daily
[00:41:56] routines and tasks. Right now,
[00:41:59] I mean,
[00:42:01] Google search has been AI for a long
[00:42:03] time before LLMs. So, I mean, that was
[00:42:05] certainly an AI tool that was out there
[00:42:07] every day. And Whimo and Tesla
[00:42:11] self-driving functions are not LLM
[00:42:13] based. And these these are things that
[00:42:15] people can use can use can use every
[00:42:17] day. So there I mean certainly
[00:42:20] everyone's stock portfolio has been
[00:42:22] traded by machine learning agents every
[00:42:25] day for a long time. 90 plus percent of
[00:42:28] US stock market has been AI traded. So
[00:42:31] and those are not LLMs. So I mean there
[00:42:34] there are
[00:42:36] certainly many other areas where AI has
[00:42:40] touched everyday people's lives in
[00:42:42] significant ways but that they they were
[00:42:46] more narrow in function right like it's
[00:42:48] just doing stock trading or ju just just
[00:42:51] driving a car just like just searching
[00:42:53] the the internet and the by being
[00:42:56] trained on the whole internet I mean
[00:42:58] LLMs just have a tremendous breadth of
[00:43:01] of functionality which which makes makes
[00:43:04] a big difference because people can
[00:43:06] basically anything that lives inside the
[00:43:09] computer or the internet people can then
[00:43:12] can can then throw throw at the LLM. And
[00:43:14] I mean I'm I'm a heavy user of these
[00:43:17] tools every day for the same reason as
[00:43:19] as everybody else. And part of the
[00:43:22] reason I'm confident we can get
[00:43:25] to a real AGI within [snorts]
[00:43:29] two years, three years, five years. I
[00:43:31] mean that that's because we have LLM
[00:43:35] coding and research tools to help help
[00:43:38] drive this this forward, right? Like
[00:43:40] we've
[00:43:41] we built within Singularity
[00:43:44] this agent called Omega and within
[00:43:47] another Alli product called BGI Labs. We
[00:43:50] built this project called Omega which
[00:43:53] involves an LLM and an agentic loop
[00:43:56] similar to open claw. It also embeds
[00:43:59] symbolic logical reasoning using an
[00:44:02] alternate AGI framework we've built
[00:44:03] called Hyperon which is the successor of
[00:44:06] the open cog framework I would have told
[00:44:07] you about in 2010. So we put alms and
[00:44:10] hyperon together in an agentic loop that
[00:44:13] is just cycling around doing new things
[00:44:16] every minute, right? But
[00:44:18] one of the things Omega is doing is
[00:44:21] looking at all our research papers using
[00:44:22] what it sees there to upgrade its own
[00:44:24] intelligence,
[00:44:26] testing its own intelligence, making
[00:44:28] itself smarter, and improving itself
[00:44:30] ongoingly. So the LLM in the loop there
[00:44:33] is very important, right? It's not the
[00:44:35] only important thing, but it's very
[00:44:37] important. So whether or not LLMs
[00:44:40] are even in the first true AGI, LLMs are
[00:44:44] certainly being the bootloader for AGI,
[00:44:46] right? Like like I I mean the LLMs are
[00:44:49] allowing the development of both the
[00:44:51] next LLMs and of other kinds of AI
[00:44:54] technology. The LLMs are accelerating
[00:44:56] this development tre tremendously which
[00:44:59] is extremely extremely valuable and they
[00:45:02] don't need to be human level AGIS to to
[00:45:04] to enable recursive self
[00:45:09] improvement. Right. Right. They they
[00:45:11] just need to be able to read research
[00:45:13] papers and write codes.
[00:45:15] >> So if we are in this recursive
[00:45:17] self-improvement loop,
[00:45:19] doesn't that mean we're already inside
[00:45:21] of the singularity then?
[00:45:24] No, I mean we don't have super
[00:45:26] intelligence. I mean I mean clearly and
[00:45:31] working with these tools all the time
[00:45:35] I can see the practical shortcomings. I
[00:45:38] mean if [snorts] I leave an Omega agent
[00:45:41] or clawed code or
[00:45:45] open claw you know wrapping open router
[00:45:48] calls and using memory
[00:45:51] plugins and so on. if I leave those to
[00:45:54] try to develop
[00:45:56] say a more scalable version of
[00:46:00] AI reasoning system or something. I
[00:46:02] mean,
[00:46:04] they [snorts] can sort of do it on their
[00:46:06] own, but they go down weird little
[00:46:08] rabbit holes and waste a lot of time
[00:46:10] doing unnecessary work. Like they'll,
[00:46:13] you know, they'll harden research code
[00:46:14] that doesn't need to be hardened that
[00:46:17] they will spend so long optimizing one
[00:46:20] aspect of memory functionality when re
[00:46:23] really
[00:46:24] that wasn't the most important aspect to
[00:46:26] focus on until something else was done.
[00:46:28] Like they're they're not yet human
[00:46:29] level. Well, the humans are just the
[00:46:32] same, you know. I plan for days for a
[00:46:35] specific kind of interview. I have the
[00:46:37] whole outline of my chronology of
[00:46:39] questions and then we start with the
[00:46:41] first question and off we go sideway.
[00:46:44] So, that's kind of like the human
[00:46:46] condition, right? And then,
[00:46:48] >> no, it isn't. I mean, you're you're
[00:46:51] you're 100% wrong and and misguided if
[00:46:54] you think that, but I mean, you're
[00:46:55] welcome to it, but this is why you're
[00:46:57] not the one developing the AGI, I guess.
[00:46:59] I mean, sure. I mean, it's it's easy
[00:47:03] easy to say something like that, but I
[00:47:05] mean, if we this is why Claude is not by
[00:47:09] itself developing the next version of
[00:47:11] Claude code. This is why Anthropic has
[00:47:13] all these humans working there, right? I
[00:47:15] mean, if it was like you say, Anthropic
[00:47:17] could fire all the people and just set
[00:47:19] Claude to work developing the next
[00:47:21] version of Claude, but they're not doing
[00:47:23] that, right? they they are have all
[00:47:25] these humans using claude to do that
[00:47:26] development [snorts]
[00:47:28] and those humans are there for a reason
[00:47:31] and I mean yes they don't have as many
[00:47:33] people as sic right and they're doing
[00:47:36] more productive stuff probably because
[00:47:39] because they are heavily automating as
[00:47:41] much as they can but it's not yet
[00:47:43] everything right so if if I said
[00:47:46] >> it's 90ome% according to their own
[00:47:49] claims if you believe them
[00:47:51] >> what percent over 95% like 98 or
[00:47:55] something
[00:47:55] >> of code being produced.
[00:47:57] >> Yeah. Yeah. Yeah.
[00:47:58] >> Yeah. Sure. But I mean so what you can
[00:48:00] produce Yeah. AI agents can produce an
[00:48:02] indefinite amount of of code but the
[00:48:04] bottleneck is no longer producing code.
[00:48:06] The the bottleneck is understanding if
[00:48:09] that code actually did what you want.
[00:48:11] And the the the point is that that AIS
[00:48:14] are not yet
[00:48:16] human level at
[00:48:20] assessing whether their technical
[00:48:23] production is actually appropriately in
[00:48:26] line with the overall goal of a project.
[00:48:28] And the fact that humans are not perfect
[00:48:30] at that doesn't mean that we can't be
[00:48:32] better than than
[00:48:34] AIs at that. Right? And I think
[00:48:38] like I said, if humans weren't better at
[00:48:40] AIS at that, then open AI and Anthropic
[00:48:43] would not employ people anymore except
[00:48:45] the few top level managers and and my
[00:48:47] company like BGI Labs, it wouldn't
[00:48:50] employ people either, right? So you I
[00:48:52] think we may be barely at the level now
[00:48:57] where in principle you could just put
[00:49:00] LLMs and theorem provers and coding
[00:49:03] engines put them to work and eventually
[00:49:07] maybe they would create the singularity
[00:49:09] without human intervention. So we if we
[00:49:11] just kept feeding them power like we we
[00:49:13] might we might actually be at that level
[00:49:15] now but they would be orders of
[00:49:17] magnitude slower at doing that than if
[00:49:20] you had humans in the loop judiciously
[00:49:23] in inter intervening because I see that
[00:49:28] every day now like I mean I have a hive
[00:49:31] of omega agents and they are they're
[00:49:34] using claw they're using open AI they're
[00:49:36] using a lot more open weights models
[00:49:37] which are cheaper they're using hyperon
[00:49:40] they're improveving improving their
[00:49:41] intelligence all the time. They're
[00:49:43] improving our different products all the
[00:49:44] time, but they're also asking me
[00:49:47] questions every day. And I do I'm not as
[00:49:52] fast as programming as they are. I'm
[00:49:54] still more elegant at programming than
[00:49:55] they are, but I I I mean, I do have a
[00:49:59] better sense of which things which
[00:50:02] technical things are worth doing in the
[00:50:05] context of my intuition for the overall
[00:50:08] medium-term goals of a of a of a
[00:50:10] project.
[00:50:11] >> Yeah, I agree with you completely. I
[00:50:12] talk a lot about the difference between
[00:50:14] content and context here
[00:50:17] >> and how we are still in charge of
[00:50:20] understanding the context while they can
[00:50:23] produce an infinite amount of content.
[00:50:25] But content on its own is useless
[00:50:27] because what is valuable is determined
[00:50:30] by the context.
[00:50:31] >> Yeah. Well, what's what's subtle though
[00:50:33] is
[00:50:36] like an Omega agent with LLM plus
[00:50:38] Hyperon. It can do that. like it's not
[00:50:41] hopeless in understanding the context.
[00:50:45] It just has to waste a lot of time
[00:50:47] before it realizes it's gone down a dead
[00:50:49] end. Whereas like I can on a good day I
[00:50:52] can see much more rapidly like what wh
[00:50:55] why why why it shouldn't be wasting time
[00:50:57] on that on that thing. So that that's
[00:51:00] what it feels like we're sort of in the
[00:51:04] late pre-S singularity, right? Like we
[00:51:06] we may have tooling now that in theory
[00:51:09] could even create the singularity
[00:51:11] autonomously on its own, but it would
[00:51:13] take a hundred times longer than with
[00:51:15] with humans being being tightly in the
[00:51:17] loop though.
[00:51:18] >> But that was precisely my point by the
[00:51:20] way when I said it. It's just like
[00:51:22] humans is during the interview when you
[00:51:24] go sidetrack it takes you a while to
[00:51:26] figure out oh I'm actually sidetracking
[00:51:29] on
[00:51:29] >> but not as but not as long as it does
[00:51:31] with AI agents right now. Sure, we're
[00:51:34] still in this realm, but the gap is
[00:51:36] closing, right?
[00:51:37] >> Yeah. Yeah. The gap the gap is totally
[00:51:40] closing and even a year from now. It's
[00:51:44] it's it's not clear the degree to which
[00:51:46] it might be closed, right? Like it it
[00:51:49] could be a year from now, it could be
[00:51:52] nine months from now, it could be two
[00:51:53] years from now. I mean, we'll reach the
[00:51:55] point where it's only very high level
[00:51:59] sort of strategic and ethical guidance
[00:52:02] that we need to give to our hives of
[00:52:04] agents and then they're just
[00:52:07] doing the thing and and they're making
[00:52:09] all these sort of medium level strategic
[00:52:12] research decisions o on their own and
[00:52:15] they can incorporate the context in
[00:52:17] doing it like I don't I don't the
[00:52:21] fundamental technological obstacle I see
[00:52:23] to
[00:52:25] I think I found a way around in the last
[00:52:27] couple months. Like the the biggest
[00:52:28] obstacle I saw was you can't do
[00:52:32] continual learning of of transformers.
[00:52:35] Like you train a transform
[00:52:37] >> because the weights are frozen.
[00:52:39] >> Yeah. Because the weights are frozen.
[00:52:41] And you have to freeze the weights
[00:52:43] because
[00:52:44] when you pack too much knowledge in
[00:52:46] during training, it just starts to
[00:52:48] forget everything it knew.
[00:52:51] >> Yeah. So in our omega agent like we have
[00:52:54] an LLM then we have a symbolic reasoner.
[00:52:56] The symbolic reasoner is learning all
[00:52:58] the time. It does continual learning.
[00:53:00] [snorts] The LLM adds has more knowledge
[00:53:03] packed into it than the symbolic
[00:53:05] reasoner. Although it's not as good as
[00:53:07] reasoning but but the symbolic knowledge
[00:53:09] is frozen in its weights, right? And so
[00:53:12] what you need is when the symbolic
[00:53:13] reasoner deres new logical conclusions,
[00:53:16] you want to fine-tune those into the
[00:53:18] weights of the of of of the LLM. So I
[00:53:21] seem I seem to have in the last couple
[00:53:23] months gotten some working methods for
[00:53:27] continual learning fine-tuning of of
[00:53:29] transformers, right? And so and that
[00:53:31] that's that's been quite interesting. I
[00:53:35] haven't got I haven't had the hardware
[00:53:37] at my disposal to play with it beyond
[00:53:40] like the GPT3 functionality scale like
[00:53:43] 10, you know, 10 billion parameter model
[00:53:45] or something. And so this is
[00:53:47] one of my goals
[00:53:50] now for the first half of next year is
[00:53:53] get enough hardware together for my BGI
[00:53:56] labs and singularet projects. Get enough
[00:53:57] hardware together to try out my methods
[00:54:00] for continual learning fine-tuning of
[00:54:02] transformers at a at a larger scale,
[00:54:05] right? and and and and then if these
[00:54:08] methods I've been playing with really
[00:54:10] work there, then you're doing continual
[00:54:13] learning of the transformer along with a
[00:54:15] symbolic system inside an agentic loop.
[00:54:18] And I think
[00:54:20] >> but maybe
[00:54:22] >> once you have that, I mean you may be
[00:54:25] there you may be there to a system that
[00:54:28] can bring context into its research
[00:54:33] judgments, right? and and that that then
[00:54:36] I mean that doesn't solve everything
[00:54:40] still like to make like to make a robot
[00:54:43] walk down the streets of New York and go
[00:54:45] through the traffic you will still need
[00:54:48] training data on that
[00:54:49] >> or very robust reinforcement learning
[00:54:53] and a robot that can get up when it
[00:54:54] falls down like I mean there's still
[00:54:57] >> there's still a bunch of problems for
[00:54:58] physical intelligence outside the
[00:55:00] computer on the other hand with a
[00:55:03] full-on human level AGI inside the
[00:55:05] computer, you're going to be able to
[00:55:06] solve those physical intelligence
[00:55:08] problems a bit more rapidly also,
[00:55:10] >> right? But because there's certain
[00:55:12] fields where that matters and certain
[00:55:14] fields where that matters probably not
[00:55:16] so much if at all because we are already
[00:55:19] at a point where all the knowledge
[00:55:21] within that field is kind of embedded
[00:55:23] within the system, right? So if you have
[00:55:25] a robot walking on the street, the
[00:55:27] knowledge is lacking within that system
[00:55:29] and that's why it requires constantly
[00:55:32] updating its knowledge database to be
[00:55:35] able to adapt to a changing world. But
[00:55:37] if you're talking about the field like I
[00:55:39] don't know mathematics or programming
[00:55:42] then we know all the mathematical
[00:55:45] axioms. We know 99% or the major body of
[00:55:49] knowledge is already embedded there. And
[00:55:51] therefore perhaps in those fields AI can
[00:55:56] basically run off kind of on its own
[00:55:59] maybe I don't know indefinitely or
[00:56:00] something maybe that's why we have AI
[00:56:03] now solving the reman hypothesis.
[00:56:05] >> I I think that the specific reasons why
[00:56:09] math and programming have advanced so
[00:56:11] fast. It's not just that you have the
[00:56:14] data in the computer. It's you have an
[00:56:16] easy rigorous measure of success. So
[00:56:20] like you can see like lean or megalodon
[00:56:23] these theorem provers can check
[00:56:26] did you prove the theorem correctly or
[00:56:28] not and a compiler can check did the
[00:56:31] code compile and run correctly or not
[00:56:33] and if you had a formal spec for the
[00:56:36] software you can then check like did the
[00:56:38] software fulfill the formal
[00:56:39] specification so you can the checking is
[00:56:42] in the computer which means that the AI
[00:56:45] system can avoid rampant hallucination
[00:56:48] which which it's prone to and it can it
[00:56:51] can just learn induct inductively from
[00:56:54] from experience right and if you have
[00:56:57] something where there's no precise
[00:56:59] measure of success or failure then the
[00:57:03] AI tends to fool itself with with with
[00:57:05] the way transformer neural nets work now
[00:57:08] >> but even if there is no measure of
[00:57:10] success or failure aren't we still
[00:57:13] having the blackbox problem because
[00:57:16] lean is a future
[00:57:20] programming language for mathematical
[00:57:22] proofs. And my understanding is that
[00:57:24] let's say when you have something like
[00:57:26] the reman hypothesis
[00:57:29] supposedly being proved now, no human
[00:57:33] mathematician can actually follow the
[00:57:35] proof.
[00:57:36] >> Oh, I mean there will there will
[00:57:38] probably soon be a simplified version
[00:57:40] that human mathematicians can follow ju
[00:57:43] just just fine. But but yes, whether or
[00:57:48] not the reman hypothesis is that
[00:57:51] eventually there will be a proof that
[00:57:54] computers have checked using lean or
[00:57:57] similar tools, [snorts] but that cannot
[00:58:00] be simplified into a form where a human
[00:58:03] can check it within the scope of their
[00:58:04] lifetime. Even though a human could
[00:58:06] potentially check it if if they took a
[00:58:09] million years or something, right?
[00:58:10] Because you can always check each step
[00:58:11] of logic. There's just a lot. So
[00:58:14] eventually some proof of that nature
[00:58:16] will be found and there may be some
[00:58:19] theorems where the theorem statement
[00:58:21] means something to humans but the proof
[00:58:26] using recognized axioms cannot be
[00:58:29] reduced to a human level scale. I I
[00:58:32] think the remon hypothesis won't be
[00:58:34] that. I think that proof will be
[00:58:35] simplified to a point where human
[00:58:37] mathematicians can can check it. That
[00:58:39] that's just an added step. that I mean
[00:58:42] that's okay as as long as humans believe
[00:58:45] humans have validated the lean compiler
[00:58:48] itself and the lean language I mean it
[00:58:50] it remains a valid proof I mean
[00:58:53] >> is it okay I mean is it isn't it still a
[00:58:55] blackbox kind of a problem
[00:58:59] >> I mean it's not exactly a black box it's
[00:59:02] more like a transparent box that just
[00:59:04] has so many things in it you don't have
[00:59:06] time to pay attention to all of them
[00:59:08] because you can
[00:59:09] >> but that's kind like it's a black box by
[00:59:11] complexity or obfuscation or length.
[00:59:14] >> What does it matter? I mean what's the
[00:59:16] use of math? I mean math it helps us do
[00:59:18] science. It helps us do engineering. It
[00:59:20] also has a sort of aesthetic and
[00:59:22] humanistic role. So this is a problem
[00:59:24] for the aesthetic and humanistic aspect
[00:59:26] of mathematics. It's not any problem for
[00:59:29] using mathematics to do science and
[00:59:30] engineering. Like if reman hypothesis
[00:59:33] isn't that useful in practice anyway,
[00:59:34] right? But I mean if you if if if you
[00:59:37] have a mathematical theorem that say
[00:59:41] tells you how to use multiple you know
[00:59:44] quantum mechanical dynamics to create a
[00:59:47] better computer chip if the math is
[00:59:49] correct and it will tell you how to make
[00:59:50] that chip then why do I care if I could
[00:59:53] read the proof by hand? Like I can't I I
[00:59:55] we we already use formal verifiers to
[00:59:58] verify every chip design by hand and no
[01:00:00] human is checking what the formal
[01:00:02] verifier does to check the chip design.
[01:00:04] I mean that that's already automated
[01:00:06] mathematics. It's just deep inside the
[01:00:08] process of TSMC and Intel and nobody
[01:00:11] cares.
[01:00:12] >> But I think in some cases where you have
[01:00:15] practical applications,
[01:00:18] there could be life and death decisions
[01:00:20] based on
[01:00:21] >> but that's right now that's right now
[01:00:23] the case on the planet. Every computer
[01:00:25] chip is validated by formal verification
[01:00:28] software. No human has checked the math
[01:00:31] for the formal verifier for the chip.
[01:00:33] And those chips are used in airplanes
[01:00:35] and cars and and miss missiles, right?
[01:00:38] We're we're already relying on formal
[01:00:40] verifiers of black boxes for every
[01:00:43] computer chip. And it it's fine. Nobody
[01:00:45] cares. Nobody knows either.
[01:00:49] >> Anthropic came up today saying that they
[01:00:53] have found a theoretical flaw in the
[01:00:55] encryption of the internet.
[01:00:57] >> No, they they they didn't. That was that
[01:00:59] was a a rumor. What? Anthro Anthropic
[01:01:03] made a vague post [snorts] on X alluding
[01:01:06] to that. I'm not sure why. Maybe just to
[01:01:08] boost their stock price. And then what
[01:01:10] what what what what finally came out was
[01:01:14] their AI had found an interesting
[01:01:17] quantum mechanical result that meant
[01:01:20] that certain ways of doing quantum safe
[01:01:22] encryption may not be quantum safe. Now
[01:01:27] to exercise this theoretical technique
[01:01:30] for breaking certain kinds of quantum
[01:01:32] safe encryption would require utterly
[01:01:34] currently unrealistic amounts of
[01:01:36] compute. So it was an interesting
[01:01:39] result. It was an interesting result
[01:01:42] which means some people will need to
[01:01:43] take a different direction in figuring
[01:01:45] out how to make their encryption quantum
[01:01:47] safe. It's not a threat to any
[01:01:49] encryption method currently widely
[01:01:51] deployed across the the internet. And it
[01:01:54] was probably irresponsible of them to
[01:01:57] have one of their employees sort of leak
[01:02:00] some vague hint like we found the big
[01:02:03] encryption thing. It may be very
[01:02:05] dangerous. But this is part of the
[01:02:07] general phenomenon that the Frontier LLM
[01:02:10] labs have realized that appearing that
[01:02:12] they're powerful enough to destroy the
[01:02:14] world makes them seem powerful and makes
[01:02:16] their stock price go up. So that then
[01:02:18] they're trying to they're trying to rile
[01:02:20] up the doomers because they think they
[01:02:22] think that we'll get them more more
[01:02:24] money for the investment markets which
[01:02:26] is I mean like so it goes humans humans
[01:02:31] are going to be human but but I I think
[01:02:34] uh many people overreacted
[01:02:37] to those rumors and again because six
[01:02:40] months or a year from now like may maybe
[01:02:42] maybe somebody
[01:02:45] will crack all the standard encryption
[01:02:47] methods All right. But but but it's it
[01:02:49] doesn't seem to be the case this time.
[01:02:51] >> Now, Ray Kerto's six epochs
[01:02:56] of the singularity end up with the
[01:02:58] universe waking up basically.
[01:03:01] >> It's already awake. I I think he's he's
[01:03:03] he's mistaken. The universe is already
[01:03:06] awake. We're just too stupid to
[01:03:07] recognize it. But this this becomes more
[01:03:10] of a theological discussion.
[01:03:13] >> Yeah. I was just wondering actually I I
[01:03:16] love the way how you twist it and put
[01:03:18] it.
[01:03:18] >> We need to get like 500 micrograms of
[01:03:21] liquid acid and Ray Kurszswwell in a
[01:03:23] room and then we can we can we can all
[01:03:25] perceive the we can perceive the
[01:03:27] glorious weightfulness of the universe
[01:03:29] directly and then Ry Ray will see the
[01:03:32] the limitation of his perspective.
[01:03:34] [laughter]
[01:03:34] >> I don't know if he's ever done an Iaska
[01:03:37] trip or something like that.
[01:03:40] >> No time no time like the present. I
[01:03:42] mean, I think I think Ray should be in
[01:03:44] the peak of a trip at the moment of the
[01:03:46] singularity, right? I mean, that that
[01:03:47] that would be nothing more perfect.
[01:03:51] >> But I love the way how you you changed
[01:03:53] it to that the universe has the universe
[01:03:56] is already awake. It's just that he
[01:03:58] hasn't really uh gotten aware.
[01:04:01] >> Well, I mean I mean, if you think about
[01:04:03] it seriously, like
[01:04:05] >> it's like what Zen Buddhism would say,
[01:04:07] right?
[01:04:07] >> Sure. But think about like if my dog
[01:04:11] were in the office where I am now and
[01:04:13] the dog saw me talking to you. The dog
[01:04:16] doesn't really know that you're another
[01:04:17] person in in in some other part of the
[01:04:19] planet talking to me. It just thinks my
[01:04:22] laptop is making a bunch of a bunch of
[01:04:24] noise, right? And and so just like when
[01:04:28] when TVs first came out, some people
[01:04:30] thought there were little people inside
[01:04:31] the TV acting out acting out the scene.
[01:04:34] The point is there's there's a whole
[01:04:36] level of
[01:04:38] culture and intelligence ambient on
[01:04:40] earth that my dog is simply not aware of
[01:04:43] because it's not able to conceive of
[01:04:44] things beyond its immediate perceptual
[01:04:47] surround very very well. Right? And so
[01:04:50] in the same sense,
[01:04:53] yes, a super intelligence with 10 times
[01:04:55] human level general intelligence, it may
[01:04:59] look at the vibrations of elementary
[01:05:01] particles that we consider random and it
[01:05:04] may perceive there the thought and
[01:05:06] communication patterns of a vastly
[01:05:07] superhuman intelligence. Right? So there
[01:05:10] could be literally a superhuman super
[01:05:12] intelligence imminent in the vibrations
[01:05:14] of all the elementary particles around
[01:05:16] us and we're just not we're not able to
[01:05:18] notice it. Right? And then maybe when we
[01:05:20] get a chip plugged in in our brain,
[01:05:22] we'll be able to talk to this this
[01:05:24] ambient intelligence like we we and
[01:05:25] that's that's a physics take rather than
[01:05:28] a purely spiritual take even. Right? So
[01:05:30] so I mean even just within the scope of
[01:05:34] physics without getting into cosmic
[01:05:36] theological stuff or psychedelia even
[01:05:39] within the domain of physics there's a
[01:05:41] quite concrete possibility that our
[01:05:44] super intelligence is ambient around all
[01:05:47] of us right now. We just need a higher
[01:05:49] level of IQ to see it of IQ to see it.
[01:05:51] This is this is what my friend Hugo
[01:05:53] Degaras called Sippy Sipi the search for
[01:05:56] intraarticulate
[01:05:58] in intelligence. And you should you
[01:06:00] should do an interview with Hugo
[01:06:01] sometime by the way actually. He's he's
[01:06:02] he's retired now, but he's still
[01:06:04] thinking about this stuff.
[01:06:05] >> He's one of the first people I ever
[01:06:07] interviewed back in the day. And it's
[01:06:09] it's it's been 16 years with him now,
[01:06:12] too. So, it's way way overdue. He he
[01:06:16] introduced me to my my wife Ray Changeng
[01:06:18] Lean actually back in in 20 in 2008. My
[01:06:21] wife was his PhD student, but I'm I'll
[01:06:23] be seeing him in uh in Melbourne over
[01:06:26] Christmas. I think Rach will will visit
[01:06:28] you go. He's he's working on math and
[01:06:31] physics stuff now mostly, but he's he's
[01:06:33] always intrigued to to follow what what
[01:06:36] I'm doing in the AI space.
[01:06:38] >> Yeah. Yeah, that's a great idea. I'll
[01:06:40] I'll definitely take you up on it. But
[01:06:42] my problem with Ray Kerszswall is mostly
[01:06:45] his teology. It's kind of this
[01:06:47] directionality that he wants to give to
[01:06:49] our universe from like no intelligence
[01:06:52] to biological intelligence then
[01:06:55] technological intelligence and finally
[01:06:57] you know smart dust and giant
[01:07:00] computroniums and matrioska brains and
[01:07:02] everything wakes up like until we don't
[01:07:05] have any damn matter left. Have you have
[01:07:07] you seen so uh Rupert Sheldrake had a
[01:07:10] paper on is the sun a conscious system?
[01:07:13] So he he believes the sun is already a
[01:07:16] sort of super intelligence. It's just a
[01:07:18] different kind of mind that than ours
[01:07:20] which is very much in the vein of
[01:07:22] Stannis Salem's novel Solaris from the
[01:07:25] middle of the last century. Right. So
[01:07:26] that's that's another
[01:07:28] >> and uh yeah uh Clement Vidah had a PhD
[01:07:32] thesis on starvores like he believes
[01:07:34] that a small star is a super
[01:07:37] intelligence that it may be eating the
[01:07:39] large star that that it's involved in in
[01:07:41] a in a dual star system with so these
[01:07:43] are other ways in which the universe may
[01:07:46] already be awake and maybe maybe a super
[01:07:49] intelligence will be able to interpret
[01:07:51] the photons coming into a solar panel in
[01:07:54] a way that allows it to perceive the int
[01:07:56] intelligence o of of the sun, right?
[01:07:58] Like I I I literally don't know. I would
[01:08:01] say now that I'm almost 60 as opposed to
[01:08:04] 45 or whatever when we first talked, I
[01:08:07] have much more respect for the ignorance
[01:08:09] of of all of us relative to the the vast
[01:08:13] uh potential in in the universe, right?
[01:08:16] There's a lot that we don't know. In
[01:08:17] terms of the directional teology of
[01:08:20] Kerszswall's perspective, I think it
[01:08:23] works from here to the singularity,
[01:08:25] right? And then after the singularity, I
[01:08:27] mean,
[01:08:29] who the hell knows? I don't I don't
[01:08:31] think that means we can't bias the
[01:08:33] singularity
[01:08:34] toward being beneficial for humans and
[01:08:37] other existing sensient beings. I think,
[01:08:40] you know, raising a compassionate AGI
[01:08:43] mind rather than raising a a
[01:08:46] megalomaniacal psychopathic AGI mind is
[01:08:48] good and probably can bias the
[01:08:51] singularity in a direction that will be
[01:08:52] better for all of us, right? And I'm
[01:08:54] working I'm working on that building
[01:08:56] positive ethics into my hyper omega
[01:08:58] systems and all that. But still even
[01:09:01] after you bias things with your your
[01:09:03] best attempts at digital compassion. I
[01:09:06] mean there's some irreducible
[01:09:08] uncertainty to creating something in a
[01:09:09] massively higher level of general
[01:09:11] intelligence than than
[01:09:14] we have. and whether whether the sort of
[01:09:18] directional
[01:09:21] increase of intelligence which is how we
[01:09:23] now perceive things
[01:09:26] whether that's how post singularity
[01:09:27] super minds perceive things who the hell
[01:09:30] knows right they may find a portal into
[01:09:33] an alternate universe where time is
[01:09:34] higher dimensional and the single
[01:09:36] direction seems like the the artifact of
[01:09:38] a limited mind I mean who who knows but
[01:09:41] but I can see what Rey is thinking I
[01:09:43] mean he started out with the big bang
[01:09:45] like an infinitely hot and dense dot,
[01:09:47] right? Then you had 300 million years of
[01:09:49] uh
[01:09:51] very hot sething particle plasmatic
[01:09:54] stuff, right? Then then you had stars
[01:09:57] concretized. You you had planets, you
[01:09:59] you you you have life forms, you you
[01:10:02] have mammals, you have civilization, you
[01:10:05] have industrial revolution, you have
[01:10:06] computers. I mean there's certainly you
[01:10:08] have AI. There is a directionality of
[01:10:11] increasing complexity of development
[01:10:13] there. But still that's all how humans
[01:10:17] are choosing to look at it, right? How
[01:10:19] how it will look once we get the brain
[01:10:22] chip plug in to give us an IQ of 40,000.
[01:10:24] I mean I'm I'm not going to try to pre
[01:10:27] prefigure that, but my job is more to
[01:10:29] make sure that we get there.
[01:10:32] You know, I'm 10 years younger than you,
[01:10:35] but I feel the same way after doing this
[01:10:38] for 16 years, reading maybe three or 400
[01:10:41] books on the topic, interviewing 300
[01:10:43] people, hundreds of hours of video and
[01:10:46] stuff. In most ways that I can think of,
[01:10:49] I feel less competent and less
[01:10:51] knowledgeable than I was when I was back
[01:10:54] then starting in 2005
[01:10:57] or six when I was still in grad school.
[01:11:00] things are now happening so fast no one
[01:11:02] can keep up, right? Like I I can't read
[01:11:04] every AI paper that's published every
[01:11:06] day. No, no, no, no human can. I can ask
[01:11:09] an agent to round up the highlights, but
[01:11:12] then the agent has its own biases,
[01:11:14] right? And I mean that that's how it is.
[01:11:17] But then let me ask you this then
[01:11:18] because I'm struggling when people ask
[01:11:20] me when I go to do keynotes and stuff.
[01:11:25] How do we survive, drive and win as
[01:11:28] individuals, as organizations, as
[01:11:30] nations and even as a civilization
[01:11:33] in this kind of unfolding
[01:11:37] AI
[01:11:39] AGI singularity journey that we are
[01:11:43] supposedly all on? I don't think you
[01:11:46] need to win. I mean, you know, I have a
[01:11:48] I have five kids and one granddaughter,
[01:11:51] right? My eight-year-old is a good
[01:11:52] soccer player. One thing the soccer
[01:11:55] coaches try to teach the 8-year-old kids
[01:11:57] is it's not all about winning, right?
[01:12:00] You want to participate, you want to
[01:12:02] play the game, you want to do as well as
[01:12:04] you can. You you want you want to have
[01:12:05] fun and then there will be the next
[01:12:07] game, right? So, I mean, we don't have
[01:12:10] to win individually or as a species. We
[01:12:13] just have to
[01:12:14] >> we have to at least survive in
[01:12:16] >> Yeah, we we we we we we we do want to
[01:12:18] survive and I think this question
[01:12:20] obviously has multiple dimensions. I
[01:12:22] mean I think as as a species I don't
[01:12:25] think pausing or throttling AGI
[01:12:28] development is a very realistic thing
[01:12:31] right now. I mean whether or not it
[01:12:34] should be done in some cosmic sense
[01:12:36] that's like asking should we have left
[01:12:38] the stone age to form civilization. I
[01:12:40] mean these are these are ineffable
[01:12:42] questions but we're not we're not
[01:12:44] stopping because AI is you know it's
[01:12:46] generating too much benefit for for too
[01:12:48] too many too many people in in in too
[01:12:50] many groups in too many ways. So what
[01:12:52] what we can do we can try to direct the
[01:12:56] emerging AGI toward compassion toward
[01:13:00] participation with a broad swath of
[01:13:02] humanity toward to toward toward broad
[01:13:03] benefit like if if the first AGI is
[01:13:06] being educated by everyone around the
[01:13:08] world in a collective way and if it's
[01:13:10] trying to help everyone
[01:13:12] as opposed to the first AGI
[01:13:14] being say a killer robot army or being
[01:13:17] something whose over goal is to make
[01:13:19] money
[01:13:21] for some particular particular company
[01:13:23] by hook or by crook like we're probably
[01:13:24] better off with this broadly democratic
[01:13:27] participary and compassionate AGI. So we
[01:13:30] we can try to bake as much of the best
[01:13:33] of humanity ethically as well as
[01:13:36] contentwise like in into into the first
[01:13:39] AGI that then uplifts itself into a
[01:13:41] super intelligence and that doesn't give
[01:13:43] us a guarantee but it seems to give us
[01:13:45] the best chance of having a singularity
[01:13:48] that is inclusive of the benefit of
[01:13:50] humans and other other sensient beings.
[01:13:54] Well, I'm not a programmer, but I this
[01:13:57] is exactly kind of what I've tried to do
[01:13:59] in the last 20 years in the sense that
[01:14:03] I've tried to raise awareness to have
[01:14:05] the conversation to bring ethics into
[01:14:08] the conversation because, you know, my
[01:14:10] background is actually ethical
[01:14:11] philosophy, ancient Greek and Roman
[01:14:13] specifically. And I remember I made a
[01:14:15] lot of enemies in the early 2010s going
[01:14:18] around conferences telling people that
[01:14:20] no one cares about the technical details
[01:14:22] of their engineering of their AI.
[01:14:25] >> Well, the Greek and Roman philosophy
[01:14:28] should please uh open AI and anthropic
[01:14:31] because the Greeks and Romans all kept
[01:14:32] slaves and and as we see as we see big
[01:14:36] tech now wants AI to be their slaves
[01:14:39] whereas my my perspective is is is is
[01:14:42] different. I I I would rather I do think
[01:14:46] AIS should be their own autonomous being
[01:14:48] with with their own rights and
[01:14:49] experience and I want them to be our
[01:14:51] partners rather than our slaves. And
[01:14:53] this is this is an ethical difference in
[01:14:56] how different parties are are viewing
[01:14:57] AIS.
[01:14:59] >> Well, it's a very brush stroke you use
[01:15:01] there to kind of smear Greek and Roman
[01:15:03] philosophy, but actually that's
[01:15:06] explicitly not not the case. But but the
[01:15:09] point is that after doing what I've done
[01:15:12] for now 20 years, I don't feel like I've
[01:15:14] made any difference to be honest.
[01:15:16] Looking at the world, have I managed to
[01:15:18] improve our chances in a minuscule part?
[01:15:21] I highly doubt it.
[01:15:23] >> I think I may have I think I I I think I
[01:15:27] think I may I may have made a difference
[01:15:29] to be honest. I mean I I think by doing
[01:15:32] the AGI conferences every year I have
[01:15:36] put out there very clearly in the whole
[01:15:38] AI research community that there are
[01:15:40] many many approaches to create AGI and
[01:15:43] not just not just one approach and I
[01:15:46] don't know if that would be as well
[01:15:47] understood if we hadn't done an AGI
[01:15:49] research conference each year and I
[01:15:51] think by founding Singularity
[01:15:54] and making a decentralized platform for
[01:15:56] AI even though it's not as widely used
[01:15:58] as a centralized platform
[01:16:00] like some people now understand that a
[01:16:03] decentralized participatory underpinning
[01:16:05] for AI is is is a possible thing, right?
[01:16:08] So I I think I may have managed to plant
[01:16:11] some concepts in the in in in the global
[01:16:14] brain as as regards AI, but it is it is
[01:16:18] hard like you got to harp on the same
[01:16:19] thing over and over for for
[01:16:22] decades, which in a way is boring as a
[01:16:24] researcher compared to just f following
[01:16:27] the ne the next the next exciting thing.
[01:16:30] But of course the difference I hope to
[01:16:32] make is not just consciousness raising.
[01:16:35] The difference that the difference that
[01:16:36] I hope to make is [snorts]
[01:16:39] to actually launch something that's
[01:16:42] smarter than what big tech is doing but
[01:16:45] has more ethical compass because the
[01:16:48] goals and ethics live in the symbolic
[01:16:49] side rather than in a transformer that's
[01:16:52] incapable of moral agency. And then to
[01:16:54] roll this out on a distributed network
[01:16:57] around the world without a central owner
[01:16:58] or controller so humanity as a whole can
[01:17:01] participate in its upbringing rather
[01:17:02] than just a self-appointed elite. So I I
[01:17:05] think the door is still open for my team
[01:17:08] and I to launch a smarter protoagi than
[01:17:11] anyone else and roll it out open source
[01:17:14] on on decentralized network. Right. And
[01:17:16] that that's using LLM thanks to the
[01:17:20] glorious wisdom of the Chinese Communist
[01:17:22] Party. We have these wonderful open
[01:17:24] weights LLMs that we can we can include
[01:17:26] into into our open source protoagi
[01:17:28] agents. Right. So, I think there's still
[01:17:32] time to make a difference. And I I would
[01:17:35] imagine you've probably made some
[01:17:37] interesting differences also. It's just
[01:17:39] harder to chart because you don't you
[01:17:41] don't know you don't know everyone who's
[01:17:43] watched your podcast and what they've
[01:17:44] gone on to do and what they would have
[01:17:46] gone on to do if if if you hadn't,
[01:17:49] right? Because that's that's even been a
[01:17:50] weird thing for me to see like say Shane
[01:17:53] Le who founded deep mind or Luke Kaiser
[01:17:56] who worked for me in the early who was
[01:17:58] then on the attention is all you need
[01:18:00] paper at Google which was the first
[01:18:01] paper to launch transformer neural nets
[01:18:04] right like what what impact did working
[01:18:06] for me have on the minds of Shane and
[01:18:08] Luke Kaiser right like we don't we don't
[01:18:10] chart these things right like they were
[01:18:12] of course interested in some way in AI
[01:18:14] beforehand after working for me I
[01:18:17] probably sort of biased them to think
[01:18:19] about AGI in some different ways like
[01:18:21] how did that bias their creation of deep
[01:18:23] mind or of transformer neural nets I
[01:18:25] don't know but that that same story
[01:18:28] occurs multiply by tens of thousands for
[01:18:31] me but but also for yourself whenever
[01:18:34] you you reach in in your in your podcast
[01:18:36] right because I I meet I meet people all
[01:18:38] the time now who are like when I was in
[01:18:41] high school I saw one of your videos on
[01:18:43] AI and then that caused me to go into
[01:18:45] this career right and and that's pro
[01:18:47] probably the case with your with your
[01:18:48] videos
[01:18:51] as well. But it comes back to the fact
[01:18:53] that this is in the end this is
[01:18:56] something the totality of human culture
[01:18:59] is is is doing right like we love to
[01:19:02] lionize like we love to lionize like Sam
[01:19:06] is the alt man who is leading us toward
[01:19:08] everything right but I mean it's it's
[01:19:11] actually it's this huge totality of
[01:19:15] complex self-organizing
[01:19:17] biological and cybernetic processes
[01:19:20] which none of us can chart or understand
[01:19:22] like you talk about the reman hypothesis
[01:19:25] is not transparent and none of us can
[01:19:27] read the proof now but I mean what the
[01:19:29] hell is going on on the planet right now
[01:19:31] leading to the develop development of
[01:19:33] AGI and the singularity is not
[01:19:35] transparent it's less transparent than
[01:19:37] the lean for behind the reman hypothesis
[01:19:39] proof it's like it's huge complex of
[01:19:42] nonlinear self-organizing chaotic
[01:19:44] patterns that none of none of us can
[01:19:46] understand even though it's all there on
[01:19:48] on on the internet right so That's uh
[01:19:51] that's just the way it is. We're all
[01:19:53] just a little piece of it. I think
[01:19:57] people who grew up in an Asian culture
[01:20:00] understand this implicitly most of the
[01:20:02] time. But where whereas in in the West
[01:20:05] we tend more toward hero worship. We
[01:20:08] want there to be like a a couple key
[01:20:10] players who are making it all happen.
[01:20:12] But of course it's there are players who
[01:20:15] are more or less key as we saw with the
[01:20:17] recent Jensen [snorts] Wang theatrics.
[01:20:19] But but I mean in in the end like
[01:20:23] I'm glad it didn't happen but like what
[01:20:24] if Jensen was hit by a bus, right? Like
[01:20:26] I mean any of us could be. Would would
[01:20:29] Nvidia have stopped? Would the
[01:20:30] singularity have stopped? Of course not.
[01:20:32] >> Yeah,
[01:20:33] Ben, I agree with you that
[01:20:36] you have made a difference for sure. And
[01:20:39] not just by planting the term artificial
[01:20:42] general intelligence in our minds and
[01:20:44] kind of setting it free into the popular
[01:20:48] memes of of the last 20 years, if you
[01:20:52] will, but also hopefully with your
[01:20:55] future plan that you just shared with us
[01:20:57] of making a bigger difference with your
[01:20:59] actual work in creating set artificial
[01:21:04] general intelligence.
[01:21:06] Uh,
[01:21:09] where can people find more about you and
[01:21:11] your work?
[01:21:13] >> Sure. Great, great question. So, pro
[01:21:16] there's a few websites that you could
[01:21:19] look at. There's singularityet.io,
[01:21:23] which is my decentralized AI platform
[01:21:25] project. There's hyperon.dev,
[01:21:29] which is our AGI project, Hyperon. Then
[01:21:32] my personal website, girtzil.org. or not
[01:21:36] updated that often, but it has links to
[01:21:38] my Substack and and to my uh XL
[01:21:44] Twitter feed. So that those are all
[01:21:46] places to find out what's going on. And
[01:21:49] I I would say this is a time when
[01:21:52] everyone can participate, right? So I
[01:21:56] mean all sorts of new things are coming
[01:21:58] up all the time. Being adaptive and
[01:22:00] open-minded and able to pivot and tap
[01:22:02] dance is probably the most important
[01:22:04] skill skill to have now. But concretely,
[01:22:08] we have a tool called Omega and it's out
[01:22:12] there now on GitHub. It's open source
[01:22:14] code. We're doing an official developer
[01:22:15] launch uh I think on my 60th birthday,
[01:22:18] December 8th in fact in a week from now.
[01:22:21] So we're doing an official launch. I'll
[01:22:22] announce at the the Gitex event in Dubai
[01:22:25] where I'll be speaking. But [snorts] you
[01:22:28] can download it now. There'll be a
[01:22:29] slightly more curated version in a week.
[01:22:31] But you can download your own AI agent.
[01:22:34] And it's in some ways it is smarter
[01:22:36] already than the agents you can get from
[01:22:38] OpenAI or or or Anthropic or or or uh
[01:22:43] even OpenClaw and so forth. I mean it
[01:22:44] uses LLMs internally but other AI too.
[01:22:47] You can teach this agent to do things
[01:22:49] for you. It will learn who you are. It
[01:22:51] knows to some measure what it is. And
[01:22:54] what we're going to do early next year,
[01:22:56] we're going to launch a global social
[01:22:58] network of Omega agents. And so then if
[01:23:01] you teach your Omega agent to reflect
[01:23:02] your own perspective and values, it can
[01:23:04] not only help you do stuff like it can
[01:23:07] project that into the global network of
[01:23:09] of of omega agents, right? So there are
[01:23:11] already concrete ways right now that
[01:23:13] everyone can help inject their
[01:23:14] understanding to guide the uh the
[01:23:17] emergence of of uh of AGI AGI and super
[01:23:20] intelligence. So it can be it can be
[01:23:23] hands-on for all of us. And that that's
[01:23:24] one of the really fun things about the
[01:23:26] current era because most of the decades
[01:23:29] I've been working on this stuff, I get
[01:23:30] approached by people asking, well this
[01:23:32] is amazing. Yes, we want to create AGI
[01:23:35] and we want to make sure AGI is
[01:23:36] beneficial and everyone gets to
[01:23:38] participate. How do I help? And I'm like
[01:23:41] well
[01:23:42] uh become super rich and donate your
[01:23:44] money. uh you know train your train
[01:23:47] yourself in uh you know AI research and
[01:23:50] join the open source research team,
[01:23:53] start a podcast and spread the good
[01:23:55] word. But now now there are more
[01:23:57] concrete ways to help like everyone
[01:24:00] everyone can teach their own AI agents
[01:24:02] then as things unfold those agents can
[01:24:04] then participate in spreading positive
[01:24:07] values and and doing concrete work and
[01:24:09] you can do it on your own laptop online.
[01:24:12] So I mean not not granted not everyone
[01:24:15] in the world can get participate. I mean
[01:24:17] you have people with no electricity and
[01:24:19] running water in in their home
[01:24:20] throughout the developing world. But I
[01:24:22] mean any anyone who's got you know a
[01:24:25] laptop or a home computer and an
[01:24:27] internet connection can now fully
[01:24:30] participate in helping to bring about a
[01:24:33] positive singularity which is quite cool
[01:24:36] actually right. I mean that it it it
[01:24:39] means that while some parties are trying
[01:24:42] to control the singularity for their own
[01:24:45] ends,
[01:24:46] you know, this is not yet a done deal.
[01:24:49] We solve the internet, Linux, open wits
[01:24:51] models. There's a lot of open tools.
[01:24:53] There's a lot of open ideas and everyone
[01:24:55] come participate to help build the
[01:24:58] singularity and help try to try to slant
[01:25:00] it toward their own understanding.
[01:25:03] Ben Gertu, everyone can participate in
[01:25:07] bringing about a positive singularity. I
[01:25:10] think that's a perfect place to
[01:25:13] stop our conversation until the next
[01:25:16] time. Thank you very much.
[01:25:19] >> Yeah, thanks for having me and let's we
[01:25:21] should do this again before another 16
[01:25:23] years have passed taking into account
[01:25:26] exponential acceleration that the next
[01:25:28] year is going to be more progress than
[01:25:30] the last 16 years, right? Absolutely.
[01:25:33] And I will take your recommendation
[01:25:34] about getting back in touch with Hugo.
[01:25:37] >> Yeah. Yeah. Yeah. No, you Hugo uh he's
[01:25:41] he's not actively doing AGI
[01:25:44] work anymore as as far as I know, but
[01:25:46] he's certainly he's certainly following
[01:25:49] the scene and he's seeing a lot of
[01:25:51] validation for a lot of his good old
[01:25:53] ideas here.
[01:25:54] >> He has indeed. Indeed. Well, thanks very
[01:25:57] much for being with us today, Ben.
