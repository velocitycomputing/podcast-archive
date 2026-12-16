---
record_id: "podcast:3bf10431-6661-4ffb-b02a-3ac378ab1f6f"
episode_id: 3bf10431-6661-4ffb-b02a-3ac378ab1f6f
title: "Google is cooking: Inside DeepMind’s non-stop push to win the frontier"
podcast_title: "Lenny's Podcast: Product | Career | Growth"
url: "https://pocketcasts.com/podcast/lennys-podcast-product-career-growth/aff3edd0-c8a4-013a-d954-0acc26574db2/google-is-cooking-inside-deepminds-non-stop-push-to-win-the-frontier/3bf10431-6661-4ffb-b02a-3ac378ab1f6f"
audio_url: "https://pocketcasts.com/podcast/lennys-podcast-product-career-growth/aff3edd0-c8a4-013a-d954-0acc26574db2/google-is-cooking-inside-deepminds-non-stop-push-to-win-the-frontier/3bf10431-6661-4ffb-b02a-3ac378ab1f6f"
feed_guid: null
feed_url: "https://api.substack.com/feed/podcast/10845.rss"
published_at: null
published_local_date: null
played_date: 2026-12-15
played_at: "2026-12-15T12:00:00Z"
play_count: 1
duration_seconds: 1680
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 1
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: rss-podcast-transcript
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: b85db48d0911cf14971df035d1c136e8d2323a5f315ba4b123ea1bf347ed03fc
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, primary-source-video, "system:<area>", "system:cognitive", "system:gi", "intervention:procedure"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Melvin, head of post-training on Gemini at Google (on the models since Gemini 1.0), joins Lenny to explain the turnaround from "Google is cooked" to Gemini Neon being called model of the year. His account: the change wasn't a single fix but restored cadence plus patience for the "most ambitious pre-training run" the company had publicly announced — while waiting, the team ran a deliberate blitz of 3.6/3.7/3.8 as a "practice round" for the back-to-back launches of Argon (first Gemini 4 frontier model, a generational leap over 3.1 Pro), Carbon (better than Argon across the board, tuned for very hard frontier tasks), Hydrogen (near-frontier, fast and cheap), and Neon (Carbon-or-better intelligence with snappy speed). He says the team tried a slow release cadence (2.5 → 3.0 → 3.1 → long silence), concluded it didn't work, and "put the foot on the gas" to leapfrog themselves; he claims zero attrition on his team because people believed the pieces would click. On Neon's reception he cites DHH ("a generational leap"), Elon Musk ("Neon seems to be a banger"), Potato of SpaceX AI ("daily driving Gemini Neon in Cursor"), and Theo ("I am so sorry, Google. I did not recognize your game"). The core technical claim is that "taste" and "judgment" are useless as post-training targets because they're subjective — the job is converting them into objective, hill-climbable metrics via dogfooding (Google's ~100,000 engineers), live experiments, and listening to sophisticated critics, while avoiding sycophancy as a cheap likability hack; for Neon, behavior metrics outnumbered capability/pass metrics on the leaderboard for the first time, and the team explicitly chose "nicer" over ~2% more capability. Concrete behavior fixes discussed: hallucination (rooted in models over-volunteering to seem helpful) cut from double-digit percentages to low single digits, with zero as the goal, and "overscoping" in coding — the sweet spot being neither sprawling nor under-delivering, but asking a clarifying question when the user may still be at the laptop. He also describes watching Theo's entire 30-minute brutal reviews of Argon and Carbon, reading DMs about specific model quirks, and running his own agent to scrape and categorize replies to his Neon posts; he notes internal eval hardness can mask problems that reappear in the wild. A sponsor read covers WorkOS (SSO, SCIM, RBAC, audit logs) and its new agent-facing products: AgentAuth for scoped, revocable agent identities, agent registration, and Airlock to allow/deny/escalate agent actions to a human.

For you, the most transferable idea is the measurement playbook rather than the model news: if you're building any product where quality is felt but not measured, the leverage is in (a) forcing subjective "feel" into hill-climbable metrics, (b) instrumenting live experiments instead of relying only on internal benchmarks, which he says can hide regressions that resurface externally, and (c) systematically mining hostile feedback — reading full negative reviews and auto-categorizing social replies — as an input to the next release. Two concrete failure modes worth adding to your own evals or QA rubric: hallucination from over-helpfulness (measure it as a rate; Google went from double digits to low single digits and is chasing zero) and scope creep or under-scoping in agentic/coding tasks. On decisions: if you're choosing models, the framing here is that "fast and cheap with frontier intelligence" (Neon) may beat the top-reasoning model (Carbon) for most daily work — worth testing Neon inside Cursor or your own stack before defaulting to the biggest model, and accepting that a ~2% benchmark loss may buy better day-to-day behavior. Follow-ups to pursue: the element-based naming convention (Argon/Carbon/Hydrogen/Neon) was flagged as confusing but never explained in the supplied portion; and note the transcript is truncated at roughly the 17-minute mark of a ~2-hour episode, so later topics — including how likability is measured without sycophancy, whether hallucination reached zero, and any discussion of evals, hiring, or roadmap — are absent and would need the full transcript. If you're shipping agent-facing enterprise software, the WorkOS segment points to a real emerging requirement: agents need registration, scoped revocable identities, and an allow/deny/escalate policy layer, which is worth evaluating before you hand-roll auth for agents.

## Transcript

WEBVTT
1
00:00:00.131 --> 00:00:03.987
<v SPEAKER_01> It feels like there was this period of just Google is cooked, now you guys are killing it.
2
00:00:04.037 --> 00:00:06.521
<v SPEAKER_01>Neon in particular, blowing people's minds.
3
00:00:06.721 --> 00:00:07.833
<v SPEAKER_00> What the hell changed?
4
00:00:07.883 --> 00:00:12.770
<v SPEAKER_00>We've tried this sort of rapid post-training iterations back to back to back
5
00:00:12.830 --> 00:00:16.615
<v SPEAKER_00>in the past, and then we went to a much slower We sort of recognize
6
00:00:16.635 --> 00:00:18.428
<v SPEAKER_00>that that slow thing doesn't work for us.
7
00:00:18.478 --> 00:00:19.950
<v SPEAKER_00>We really need that fast thing back.
8
00:00:20.000 --> 00:00:23.389
<v SPEAKER_01>DHH, creator Ruby on Rails, said this is a generational leap.
9
00:00:23.906 --> 00:00:26.128
<v SPEAKER_01>Elon tweeted, Neon seems to be a banger.
10
00:00:26.290 --> 00:00:28.783
<v SPEAKER_01>Theo of Twitter fame said, I am so sorry, Google.
11
00:00:28.833 --> 00:00:30.085
<v SPEAKER_01>I did not recognize your game.
12
00:00:30.135 --> 00:00:31.627
<v SPEAKER_01> A lot of people are calling it the model of the year.
13
00:00:31.677 --> 00:00:33.959
<v SPEAKER_00>There are still elements of the love that Neon is getting
14
00:00:33.999 --> 00:00:37.412
<v SPEAKER_00>that we can't fully explain, but I think we model for the right thing.
15
00:00:37.462 --> 00:00:41.826
<v SPEAKER_00>We model for better behavior, better feel than more capability.
16
00:00:41.866 --> 00:00:44.489
<v SPEAKER_00>And if there was any trade-off that had to be made for, hey,
17
00:00:44.529 --> 00:00:46.250
<v SPEAKER_00>we could have had 2% better,
18
00:00:46.390 --> 00:00:50.655
<v SPEAKER_00>we went for the other trade-off of we could make it nicer and lose the 2%.
19
00:00:50.775 --> 00:00:54.368
<v SPEAKER_00>You focused a lot on taste and judgment in addition to the performance.
20
00:00:54.418 --> 00:00:57.851
<v SPEAKER_00>They're very subjective words from a post training point of view. They don't help.
21
00:00:57.901 --> 00:01:03.104
<v SPEAKER_00>The real job of the post training team is how do you convert that subjective feel
22
00:01:03.404 --> 00:01:07.287
<v SPEAKER_00>into objective hill climbable metrics. I've noticed you being on
23
00:01:07.327 --> 00:01:08.138
<v SPEAKER_01> Twitter a lot more.
24
00:01:08.188 --> 00:01:11.000
<v SPEAKER_00>What's the kind of rationale for spending so much time on Twitter?
25
00:01:11.050 --> 00:01:15.053
<v SPEAKER_00>I honestly believe that they are some of the most sophisticated users,
26
00:01:15.193 --> 00:01:17.214
<v SPEAKER_00>even the harshest of critics.
27
00:01:17.595 --> 00:01:22.098
<v SPEAKER_00>I want to know what's wrong and I want to understand what users are feeling.
28
00:01:26.606 --> 00:01:29.758
<v SPEAKER_01>Melvin, thank you so much for being here and welcome to the podcast.
29
00:01:29.808 --> 00:01:32.259
<v SPEAKER_00>Yeah, thank you for having me. I'm happy to be here.
30
00:01:32.309 --> 00:01:34.198
<v SPEAKER_01>I'm even happier that you're here.
31
00:01:34.350 --> 00:01:36.591
<v SPEAKER_01>You're head of post-training on Gemini.
32
00:01:37.012 --> 00:01:39.234
<v SPEAKER_01>You've been working on Gemini since 1.0.
33
00:01:39.793 --> 00:01:44.636
<v SPEAKER_01>Gemini is so hot right now, Neon in particular, blowing people's minds.
34
00:01:45.516 --> 00:01:47.407
<v SPEAKER_01>A lot of people are calling it the model of the year.
35
00:01:47.457 --> 00:01:49.909
<v SPEAKER_01>I don't think a lot of people saw that coming.
36
00:01:49.959 --> 00:01:51.199
<v SPEAKER_01>I have so many questions for you.
37
00:01:51.219 --> 00:01:53.711
<v SPEAKER_01>There's so many directions I want to take this conversation.
38
00:01:53.761 --> 00:01:56.761
<v SPEAKER_01>I want to start with just like, what the hell changed?
39
00:01:57.260 --> 00:01:59.260
<v SPEAKER_01> Three or four months ago at Google.
40
00:01:59.322 --> 00:02:02.194
<v SPEAKER_01>It feels like there was this period of just Google is cooked.
41
00:02:02.244 --> 00:02:04.411
<v SPEAKER_01>There's no chance for them to catch up.
42
00:02:05.066 --> 00:02:06.510
<v SPEAKER_01>All these top people left.
43
00:02:06.907 --> 00:02:09.539
<v SPEAKER_01>I had Tulsi that had a product for Gemini in the podcast a month ago.
44
00:02:09.589 --> 00:02:12.391
<v SPEAKER_01>And I remember asking her like, OK, you guys are so behind.
45
00:02:12.431 --> 00:02:14.462
<v SPEAKER_01>Are you even trying to be in this race?
46
00:02:14.512 --> 00:02:16.224
<v SPEAKER_01>And she's like, yes, we're trying.
47
00:02:16.274 --> 00:02:20.136
<v SPEAKER_01>Clearly, something changed in the past few months to enable this.
48
00:02:20.176 --> 00:02:23.218
<v SPEAKER_01>Talk about what that is. Was it like bureaucracy? Was it leadership?
49
00:02:23.238 --> 00:02:24.460
<v SPEAKER_01>Was it something else?
50
00:02:24.550 --> 00:02:30.356
<v SPEAKER_00> I honestly think it's us believing in the process and waiting for the pieces to click.
51
00:02:31.297 --> 00:02:36.783
<v SPEAKER_00>So, you know, we even announced publicly we had the most ambitious pre-training run
52
00:02:37.445 --> 00:02:38.645
<v SPEAKER_00>that we had started.
53
00:02:39.246 --> 00:02:41.498
<v SPEAKER_00>So it's a matter of waiting for that to finish.
54
00:02:41.548 --> 00:02:45.032
<v SPEAKER_00>While that was happening, you know, as a post-training team,
55
00:02:45.784 --> 00:02:49.386
<v SPEAKER_00>we started really trading on the previous generation.
56
00:02:49.426 --> 00:02:52.788
<v SPEAKER_00>We did this blitz of 3.6, 3.7, 3.8.
57
00:02:53.468 --> 00:02:58.771
<v SPEAKER_00>In many ways, I see that as a practice round for, you know, argon, carbon, neon,
58
00:02:58.811 --> 00:03:01.893
<v SPEAKER_00>the same sort of back-to-back-to-back launches.
59
00:03:02.453 --> 00:03:06.095
<v SPEAKER_00>So in my opinion, it's about like believing in your basics,
60
00:03:06.684 --> 00:03:10.108
<v SPEAKER_00>working with what you have and also thinking ahead, like, hey,
61
00:03:10.148 --> 00:03:12.600
<v SPEAKER_00>we're going to have that pre-trained checkpoint.
62
00:03:12.650 --> 00:03:16.324
<v SPEAKER_00>We prepared in advance for what the post-training recipe needs to be,
63
00:03:16.374 --> 00:03:21.740
<v SPEAKER_00>what evals and what benchmarks and what testing we needed to get done.
64
00:03:22.761 --> 00:03:26.274
<v SPEAKER_00>And all of it clicking together was just a matter of when,
65
00:03:26.895 --> 00:03:31.258
<v SPEAKER_00>not if in my mind and in our minds, we completely believed in it.
66
00:03:31.278 --> 00:03:34.601
<v SPEAKER_00>Like, we've not lost a single person on my team because we all believe
67
00:03:34.621 --> 00:03:37.677
<v SPEAKER_00>that eventually all of these pieces will click together
68
00:03:38.504 --> 00:03:40.166
<v SPEAKER_00>and we will have good models.
69
00:03:41.087 --> 00:03:42.778
<v SPEAKER_00>And that's exactly what happened.
70
00:03:42.828 --> 00:03:46.111
<v SPEAKER_00>One aspect that I can speak to is...
71
00:03:46.779 --> 00:03:52.321
<v SPEAKER_00>We've tried this sort of rapid post-training iterations back to back to back
72
00:03:52.381 --> 00:03:55.802
<v SPEAKER_00>in the past in the Gemini 1 era and previously.
73
00:03:55.822 --> 00:03:58.223
<v SPEAKER_00>And then we went to a much slower cadence.
74
00:03:58.243 --> 00:04:03.785
<v SPEAKER_00>So you might have noticed that in like 2.5 and 3.0 and then 3.1 and nothing for a long time.
75
00:04:04.765 --> 00:04:09.126
<v SPEAKER_00> And we sort of recognized that, hey, that slow thing doesn't work for us.
76
00:04:09.727 --> 00:04:11.378
<v SPEAKER_00>Like we really need that fast thing back.
77
00:04:11.428 --> 00:04:16.991
<v SPEAKER_00>And that was intentionally, let's put the foot on the gas pedal,
78
00:04:18.132 --> 00:04:21.194
<v SPEAKER_00>try to rapidly leapfrog ourselves.
79
00:04:21.875 --> 00:04:26.817
<v SPEAKER_00>And when we got that 3.6, 3.7, 3.8 bag, the whole, you know,
80
00:04:26.837 --> 00:04:30.781
<v SPEAKER_00>machinery was running much faster and we knew what needed to, you know,
81
00:04:31.279 --> 00:04:32.610
<v SPEAKER_00>was it a recipe changes?
82
00:04:32.660 --> 00:04:33.882
<v SPEAKER_00>Were the data changes?
83
00:04:34.020 --> 00:04:39.483
<v SPEAKER_00>Do we have to go after new users, new evals, new benchmarks, new testing, new capabilities?
84
00:04:40.623 --> 00:04:46.570
<v SPEAKER_00>So there was definitely a change in momentum and a change in the speed
85
00:04:46.610 --> 00:04:48.110
<v SPEAKER_00>at which we were operating.
86
00:04:48.451 --> 00:04:52.523
<v SPEAKER_00>But it was just an intentional sort of, we tried the slower one, it just didn't work.
87
00:04:52.573 --> 00:04:55.014
<v SPEAKER_00>And then, you know, we had to move to the fast one.
88
00:04:55.054 --> 00:04:57.475
<v SPEAKER_00>And we are capable of doing it.
89
00:04:57.615 --> 00:05:03.477
<v SPEAKER_00> It's just you sometimes lose memory of how to do it if you haven't done it in a while.
90
00:05:03.857 --> 00:05:06.058
<v SPEAKER_01>Like what I'm hearing is it's almost you went to this agile approach
91
00:05:06.098 --> 00:05:09.765
<v SPEAKER_01>of just shipping often and regularly to iterate and learn quicker.
92
00:05:10.200 --> 00:05:11.200
<v SPEAKER_00>Interesting.
93
00:05:11.837 --> 00:05:16.163
<v SPEAKER_01> This episode is brought to you by this season's presenting sponsor WorkOS.
94
00:05:16.644 --> 00:05:20.509
<v SPEAKER_01>What do OpenAI, Anthropic, Cursor, Replit, Sierra, Clay,
95
00:05:20.730 --> 00:05:23.283
<v SPEAKER_01>and hundreds of other winning companies have in common?
96
00:05:23.333 --> 00:05:25.000
<v SPEAKER_01>They're all powered by WorkOS.
97
00:05:25.556 --> 00:05:27.088
<v SPEAKER_01>If you're building for enterprises,
98
00:05:27.138 --> 00:05:32.306
<v SPEAKER_01>You have felt the pain of integrating single sign-on, SCIM, RBAC, and audit logs.
99
00:05:32.687 --> 00:05:37.434
<v SPEAKER_01>WorkOS turns those deal blockers into drop-in APIs built for B2B SaaS.
100
00:05:37.994 --> 00:05:42.050
<v SPEAKER_01>And now there's a new kind of user that needs access to your app, Agents.
101
00:05:42.240 --> 00:05:46.922
<v SPEAKER_01> AI agents need to register, authenticate, and get permissions, just like a person.
102
00:05:47.363 --> 00:05:48.585
<v SPEAKER_01>WorkOS handles it all.
103
00:05:49.043 --> 00:05:51.987
<v SPEAKER_01>AgentAuth to give agents scope, revocable identities,
104
00:05:52.185 --> 00:05:57.707
<v SPEAKER_01>agent registration with AuthMD, and Airlock to judge every agent action and allow,
105
00:05:57.847 --> 00:05:59.488
<v SPEAKER_01>deny, or escalate to a human.
106
00:06:00.068 --> 00:06:02.609
<v SPEAKER_01>I've noticed that every startup that I'm an investor
107
00:06:02.650 --> 00:06:07.692
<v SPEAKER_01>in that expands up market ends up using WorkOS because they're the best.
108
00:06:08.232 --> 00:06:13.255
<v SPEAKER_01>Go to workos.com to make your app enterprise ready today okay
109
00:06:13.275 --> 00:06:15.976
<v SPEAKER_01>so then neon specifically uh clearly
110
00:06:15.996 --> 00:06:19.998
<v SPEAKER_01>a very special model right people are just their minds are blown constantly let me
111
00:06:20.038 --> 00:06:23.911
<v SPEAKER_01>read a few things that I collected of people saying really amazing things about neon
112
00:06:23.961 --> 00:06:28.443
<v SPEAKER_01>because it's this is not normal okay so dhh creator ruby on rail said this is
113
00:06:29.003 --> 00:06:32.821
<v SPEAKER_01>a generational leap Elon tweeted, Neon seems to be a banger,
114
00:06:33.421 --> 00:06:35.772
<v SPEAKER_01>and he's like building a very competing model.
115
00:06:35.822 --> 00:06:38.822
<v SPEAKER_01>So that says a lot when he's complimenting your model.
116
00:06:39.532 --> 00:06:44.664
<v SPEAKER_01>Potato, famous engineer leader at SpaceX AI, said, I never thought I'd say this,
117
00:06:44.684 --> 00:06:47.351
<v SPEAKER_01>but I'm now daily driving Gemini Neon in cursor.
118
00:06:48.365 --> 00:06:50.836
<v SPEAKER_01>Theo of Twitter fame said, I am so sorry, Google.
119
00:06:50.886 --> 00:06:52.553
<v SPEAKER_01>I did not recognize your game.
120
00:06:53.126 --> 00:06:56.837
<v SPEAKER_01>A lot of people are calling it the model of the year, which is a very high bar for models.
121
00:06:56.887 --> 00:06:59.420
<v SPEAKER_01>It's like the most competitive race in the world.
122
00:06:59.470 --> 00:07:02.292
<v SPEAKER_01>So when you're developing Neon in particular,
123
00:07:02.713 --> 00:07:06.646
<v SPEAKER_01>what were the specific goals that you were trying to achieve with Neon?
124
00:07:06.696 --> 00:07:10.439
<v SPEAKER_00>With Argonne, you know, that was our first Gemini 4 model.
125
00:07:11.039 --> 00:07:14.382
<v SPEAKER_00>It was our frontier model offering there.
126
00:07:14.762 --> 00:07:17.704
<v SPEAKER_00>We released what we thought was, you know, across the board,
127
00:07:17.724 --> 00:07:23.108
<v SPEAKER_00>much more capable than 3.1 Pro because that was the previous Pro model that we had.
128
00:07:23.128 --> 00:07:26.591
<v SPEAKER_00>So we knew it's a generational leap over 3.1 Pro.
129
00:07:27.515 --> 00:07:30.217
<v SPEAKER_00>And then, you know, we looked at all of the benchmarks.
130
00:07:30.237 --> 00:07:31.626
<v SPEAKER_00>We looked at performance.
131
00:07:31.998 --> 00:07:33.119
<v SPEAKER_00>We tested it ourselves.
132
00:07:33.159 --> 00:07:34.715
<v SPEAKER_00>We played with it ourselves.
133
00:07:34.801 --> 00:07:40.285
<v SPEAKER_00>We, you know, almost immediately people could feel moving from a Gemini 3
134
00:07:40.305 --> 00:07:42.194
<v SPEAKER_00>to a Gemini 4 and that difference.
135
00:07:43.227 --> 00:07:47.610
<v SPEAKER_00>With Carbon, we launched, you know, our next frontier model,
136
00:07:48.291 --> 00:07:50.703
<v SPEAKER_00>which is better than Argonne across the board.
137
00:07:50.753 --> 00:07:56.177
<v SPEAKER_00>We pushed performance in a specific direction and it was capable for really hard frontier tasks.
138
00:07:57.018 --> 00:08:02.822
<v SPEAKER_00>And then we released Hydrogen, which was our sort of frontier, near frontier model,
139
00:08:02.902 --> 00:08:04.142
<v SPEAKER_00>but fast and cheap.
140
00:08:05.843 --> 00:08:07.184
<v SPEAKER_00>And really,
141
00:08:07.384 --> 00:08:14.008
<v SPEAKER_00>Neon is trying to get that fast and cheap intelligence, but frontier intelligence.
142
00:08:14.028 --> 00:08:18.531
<v SPEAKER_00>So can you have a carbon kind of intelligence or better than carbon intelligence?
143
00:08:19.252 --> 00:08:24.815
<v SPEAKER_00>But with, you know, being snappy and being fast,
144
00:08:25.760 --> 00:08:27.751
<v SPEAKER_00>And so when we were thinking about NEON,
145
00:08:27.801 --> 00:08:31.079
<v SPEAKER_00>it was that juxtaposition of we need frontier intelligence.
146
00:08:31.322 --> 00:08:34.884
<v SPEAKER_00>People really liked the speed and people liked the snappiness.
147
00:08:35.204 --> 00:08:39.806
<v SPEAKER_00>But one good thing about NEON is by the time we had come to NEON,
148
00:08:40.806 --> 00:08:46.929
<v SPEAKER_00>we had spent a lot of time thinking about behavior and what are the right behaviors
149
00:08:47.329 --> 00:08:51.331
<v SPEAKER_00>as a knowledge worker, as a software engineer, as a financial model.
150
00:08:52.903 --> 00:08:54.735
<v SPEAKER_00> That need to be there in the model.
151
00:08:54.785 --> 00:08:57.947
<v SPEAKER_00>And we agonized about different metrics.
152
00:08:58.227 --> 00:09:00.059
<v SPEAKER_00>In fact, I think for the first time,
153
00:09:00.109 --> 00:09:03.191
<v SPEAKER_00>we had more behavior metrics on our leaderboard
154
00:09:03.231 --> 00:09:06.834
<v SPEAKER_00>than actual qualitative past metrics, right?
155
00:09:07.735 --> 00:09:10.577
<v SPEAKER_00>So we were just, you know, obsessing about it.
156
00:09:11.418 --> 00:09:13.620
<v SPEAKER_00>And that shows in the model.
157
00:09:14.961 --> 00:09:19.739
<v SPEAKER_00>There are still elements of the love that Neon is getting that we can't fully explain.
158
00:09:20.345 --> 00:09:23.588
<v SPEAKER_00> But I think we model for the right thing.
159
00:09:24.069 --> 00:09:29.753
<v SPEAKER_00>We model for better behavior, better feel than more capability.
160
00:09:29.813 --> 00:09:32.435
<v SPEAKER_00>And if there was any trade-off that had to be made for, hey,
161
00:09:32.476 --> 00:09:34.837
<v SPEAKER_00>we could have had 2% better,
162
00:09:35.758 --> 00:09:40.202
<v SPEAKER_00>we went for the other trade-off of we could make it nicer and lose the 2%.
163
00:09:40.459 --> 00:09:42.650
<v SPEAKER_01>Wow. There's so much there I want to talk about.
164
00:09:42.700 --> 00:09:45.180
<v SPEAKER_01>I definitely want to talk about the naming convention because I don't understand it,
165
00:09:45.220 --> 00:09:48.664
<v SPEAKER_01>but I imagine there's very clear, but let's not get there yet.
166
00:09:48.922 --> 00:09:52.463
<v SPEAKER_01>So along these lines of personality and behavior being key,
167
00:09:52.523 --> 00:09:56.514
<v SPEAKER_01>I saw you wrote this somewhere that you focused a lot on taste and judgment
168
00:09:56.564 --> 00:10:00.665
<v SPEAKER_01>in addition to the performance, which is kind of this holy grail taste.
169
00:10:00.945 --> 00:10:04.945
<v SPEAKER_01>If I had a nickel every time someone talked about taste being important.
170
00:10:05.087 --> 00:10:08.368
<v SPEAKER_01>And so it's so interesting that that was a focus of increasing the taste
171
00:10:08.408 --> 00:10:09.852
<v SPEAKER_01>and judgment of the model.
172
00:10:09.948 --> 00:10:11.079
<v SPEAKER_01> How do you actually do that?
173
00:10:11.129 --> 00:10:15.141
<v SPEAKER_01>What is the work that goes into increasing taste and judgment in post-training?
174
00:10:15.191 --> 00:10:15.631
<v SPEAKER_01> I think those
175
00:10:15.671 --> 00:10:18.813
<v SPEAKER_00> are very subjective words, as you're saying.
176
00:10:18.953 --> 00:10:20.324
<v SPEAKER_00>I completely agree with you.
177
00:10:20.374 --> 00:10:24.176
<v SPEAKER_00>And from a model-building point of view, from a post-training point of view,
178
00:10:24.196 --> 00:10:26.585
<v SPEAKER_00>they don't help because they're subjective.
179
00:10:26.897 --> 00:10:33.501
<v SPEAKER_00>So the real job of the post-training team is how do you convert that subjective feel
180
00:10:33.861 --> 00:10:36.623
<v SPEAKER_00>into objective, hill-flammable metrics?
181
00:10:37.363 --> 00:10:41.508
<v SPEAKER_00>And we spent a lot of effort Thinking along many different directions
182
00:10:41.929 --> 00:10:43.929
<v SPEAKER_00>about how do you do that conversion.
183
00:10:44.190 --> 00:10:47.493
<v SPEAKER_00>One great example is we have 100,000 engineers at Google.
184
00:10:48.334 --> 00:10:50.956
<v SPEAKER_00>We eat our own dog food, right?
185
00:10:51.196 --> 00:10:53.474
<v SPEAKER_00>Every single person is testing the model.
186
00:10:53.738 --> 00:11:00.103
<v SPEAKER_00>And you find ways of either capturing sophisticated users within your community
187
00:11:00.703 --> 00:11:05.447
<v SPEAKER_00>who are trying hard things and listening to their judgment and their opinions,
188
00:11:05.467 --> 00:11:06.388
<v SPEAKER_00>right?
189
00:11:06.438 --> 00:11:12.422
<v SPEAKER_00>Or you run live experiments and extract metrics that point to better behavior,
190
00:11:12.562 --> 00:11:15.443
<v SPEAKER_00>better likability without hacking, of course.
191
00:11:15.803 --> 00:11:20.086
<v SPEAKER_00>You can hack that by being sycophantic or by...
192
00:11:22.420 --> 00:11:24.040
<v SPEAKER_00> That is the hard, hard job.
193
00:11:24.601 --> 00:11:27.781
<v SPEAKER_00>And doing that for a frontier model is even harder
194
00:11:27.841 --> 00:11:31.082
<v SPEAKER_00>because different people are pushing the model in different ways.
195
00:11:31.122 --> 00:11:33.622
<v SPEAKER_00>Different people have different expectations.
196
00:11:33.823 --> 00:11:38.784
<v SPEAKER_00>But I think we tried to do a reasonable job of mapping those into metrics
197
00:11:39.144 --> 00:11:44.646
<v SPEAKER_00>while also listening to subjective judgments of experts and people on the team
198
00:11:44.686 --> 00:11:46.075
<v SPEAKER_00>that are using the model.
199
00:11:46.188 --> 00:11:51.131
<v SPEAKER_01>Are there any examples of the work you did on its behavior, on its taste judgment,
200
00:11:51.712 --> 00:11:54.754
<v SPEAKER_01>that kind of make this real of what that looks like when you're post-training
201
00:11:54.794 --> 00:11:57.716
<v SPEAKER_01>and what you improved maybe or some feedback you got of like,
202
00:11:57.736 --> 00:11:58.676
<v SPEAKER_01>here's an area we want to...
203
00:11:58.696 --> 00:12:02.474
<v SPEAKER_00>Yeah, I think there are a few concrete things that I can talk about.
204
00:12:02.539 --> 00:12:04.872
<v SPEAKER_00>You mentioned Theo in the initial example.
205
00:12:05.301 --> 00:12:11.325
<v SPEAKER_00>His initial complaint for Argonne was about hallucination.
206
00:12:11.365 --> 00:12:14.487
<v SPEAKER_00>And we knew that when we launched Argonne is...
207
00:12:15.308 --> 00:12:16.808
<v SPEAKER_00> Models want to be helpful.
208
00:12:17.169 --> 00:12:20.302
<v SPEAKER_00>And one way you can be helpful is, this happens to people also,
209
00:12:20.352 --> 00:12:26.276
<v SPEAKER_00>is they try to be helpful and then they volunteer more than they should.
210
00:12:26.876 --> 00:12:30.939
<v SPEAKER_00>And sometimes that volunteering can be helpful.
211
00:12:30.979 --> 00:12:32.950
<v SPEAKER_00>In other contexts, it's hallucination.
212
00:12:33.000 --> 00:12:34.862
<v SPEAKER_00>It's unfactual.
213
00:12:35.182 --> 00:12:37.423
<v SPEAKER_00>And when you make a trade-off one way or the other,
214
00:12:37.443 --> 00:12:41.246
<v SPEAKER_00>then you're incentivizing that kind of hallucination.
215
00:12:41.866 --> 00:12:43.708
<v SPEAKER_00>And that external validation is quite important
216
00:12:43.728 --> 00:12:47.031
<v SPEAKER_00>because Oftentimes you have your own internal hardness,
217
00:12:47.051 --> 00:12:49.063
<v SPEAKER_00>you have your own testing environment internally,
218
00:12:49.113 --> 00:12:55.380
<v SPEAKER_00>and sometimes the hardness and the internal products might factor
219
00:12:55.420 --> 00:12:57.142
<v SPEAKER_00>for that and might squish that.
220
00:12:57.363 --> 00:13:01.898
<v SPEAKER_00>But when you're out in the wild, it might be back to where it was or even more amplified.
221
00:13:01.948 --> 00:13:04.701
<v SPEAKER_00>So we listened to that and we tried to push that down.
222
00:13:04.751 --> 00:13:05.751
<v SPEAKER_00>So we were...
223
00:13:06.796 --> 00:13:10.668
<v SPEAKER_00>very high percentage, like, you know, double-digit percentage hallucination,
224
00:13:10.718 --> 00:13:13.274
<v SPEAKER_00>we are down to, like, lower single digits now.
225
00:13:13.459 --> 00:13:15.237
<v SPEAKER_00>I am trying to get that to zero.
226
00:13:15.380 --> 00:13:18.261
<v SPEAKER_00>That's one example of how much attention, you know,
227
00:13:18.381 --> 00:13:21.323
<v SPEAKER_00>or how much we're pushing towards better behavior.
228
00:13:21.803 --> 00:13:26.605
<v SPEAKER_00>And that, I think, translates to why people love neon and the trust it's getting.
229
00:13:26.625 --> 00:13:30.937
<v SPEAKER_00>Like, hallucination is just one aspect of it, but there are many more dimensions like these.
230
00:13:30.987 --> 00:13:33.169
<v SPEAKER_01> What are the other dimensions that you wanted to push on?
231
00:13:33.189 --> 00:13:36.281
<v SPEAKER_01>What are some of the other kind of specific goals that you're pushing on?
232
00:13:36.331 --> 00:13:40.294
<v SPEAKER_00>Yeah, I think one another one that is, you know,
233
00:13:40.314 --> 00:13:44.728
<v SPEAKER_00>specifically in software is overscoping. Right.
234
00:13:45.188 --> 00:13:46.966
<v SPEAKER_00>So you have a problem statement.
235
00:13:47.369 --> 00:13:49.610
<v SPEAKER_00>There's one world in which, you know,
236
00:13:49.650 --> 00:13:54.712
<v SPEAKER_00>you can understand in a more open-ended way and go and sort of do a lot
237
00:13:54.752 --> 00:13:56.752
<v SPEAKER_00>of different things to achieve that.
238
00:13:56.992 --> 00:14:02.494
<v SPEAKER_00>And there's another world in which you are very surgical and only do what's asked
239
00:14:02.995 --> 00:14:07.336
<v SPEAKER_00>without even considering some of the obvious sort of things.
240
00:14:07.916 --> 00:14:11.618
<v SPEAKER_00>And there's a middle ground that's the sweet spot where you understand,
241
00:14:11.658 --> 00:14:14.991
<v SPEAKER_00>you click with the user, And then you're like, I'll do this.
242
00:14:15.081 --> 00:14:16.942
<v SPEAKER_00>I'm not going to overscope, but at the same time,
243
00:14:16.962 --> 00:14:19.564
<v SPEAKER_00>I'm not going to come back to you because you've already walked away
244
00:14:19.604 --> 00:14:21.325
<v SPEAKER_00>from your laptop after giving me a task.
245
00:14:21.365 --> 00:14:26.476
<v SPEAKER_00>I'm going to come back to you and say, hey, do you want this in green color or yellow color?
246
00:14:27.228 --> 00:14:30.510
<v SPEAKER_01> So that is a smaller example, but it matters.
247
00:14:31.230 --> 00:14:32.561
<v SPEAKER_00>And when you think about that,
248
00:14:32.611 --> 00:14:35.993
<v SPEAKER_00>and if you can solve something like that more generally,
249
00:14:36.772 --> 00:14:38.994
<v SPEAKER_00>it will translate to all kinds of tasks.
250
00:14:39.233 --> 00:14:44.054
<v SPEAKER_00>So these are some examples of dimensions that we identified for coding
251
00:14:44.114 --> 00:14:46.905
<v SPEAKER_00>and knowledge work for agentic tasks that we went after.
252
00:14:46.955 --> 00:14:48.899
<v SPEAKER_01>You talked about Twitter and Theon.
253
00:14:49.056 --> 00:14:52.527
<v SPEAKER_01>It's interesting that I've noticed you being on Twitter a lot more. Right.
254
00:14:52.577 --> 00:14:55.737
<v SPEAKER_01>What's the kind of rationale for spending so much time on Twitter
255
00:14:55.757 --> 00:14:57.968
<v SPEAKER_01>because you could argue it's just this like bubble of people.
256
00:14:58.018 --> 00:14:59.148
<v SPEAKER_01>They have a bunch of opinions.
257
00:14:59.198 --> 00:15:02.729
<v SPEAKER_01>Why do you find Twitter useful for the work that you do in getting feedback?
258
00:15:02.779 --> 00:15:08.241
<v SPEAKER_00> I honestly believe that they are some of the most sophisticated users.
259
00:15:09.162 --> 00:15:13.645
<v SPEAKER_00>There's obviously noise there, but, you know,
260
00:15:14.065 --> 00:15:18.728
<v SPEAKER_00>even the harshest of critics, I spent,
261
00:15:19.048 --> 00:15:23.071
<v SPEAKER_00>the moment the Theo video is out, I knew it was going to be brutal,
262
00:15:23.111 --> 00:15:26.373
<v SPEAKER_00>but I spent the whole 30 minutes watching every one of his videos.
263
00:15:26.393 --> 00:15:31.190
<v SPEAKER_00> Like, he was very It was a brutal argon video and a brutal carbon video.
264
00:15:32.491 --> 00:15:39.076
<v SPEAKER_00>But that's because I want to know what's wrong, and I want to understand what users are feeling.
265
00:15:40.196 --> 00:15:43.279
<v SPEAKER_00>And it really helps to listen,
266
00:15:43.359 --> 00:15:47.622
<v SPEAKER_00>to engage, and to get a pulse from what is happening.
267
00:15:47.642 --> 00:15:53.346
<v SPEAKER_00>And that has actually helped us in Neon is having the feedback from the previous two
268
00:15:53.366 --> 00:15:55.199
<v SPEAKER_00>to three models that we launched.
269
00:15:56.310 --> 00:16:01.174
<v SPEAKER_00> I think I've tried to engage in the past as well.
270
00:16:01.254 --> 00:16:08.160
<v SPEAKER_00>We've had a hiatus of models a bit, but it helps a lot of people.
271
00:16:09.201 --> 00:16:12.133
<v SPEAKER_00>I'm more active sort of in the comments and so on now,
272
00:16:12.183 --> 00:16:16.066
<v SPEAKER_00>but a lot of people previously were also in my DMs that being means like, hey,
273
00:16:16.106 --> 00:16:18.050
<v SPEAKER_00>I don't like this about this model.
274
00:16:18.108 --> 00:16:19.899
<v SPEAKER_00>There's this specific quirk that I don't like.
275
00:16:19.949 --> 00:16:22.321
<v SPEAKER_00>If only you could do this thing, they would be better.
276
00:16:22.371 --> 00:16:23.649
<v SPEAKER_00>And it's quite helpful.
277
00:16:23.832 --> 00:16:27.758
<v SPEAKER_01>It's amazing that Like you would think you're sitting on Twitter and giving feedback
278
00:16:27.798 --> 00:16:29.819
<v SPEAKER_01>to Google on their model.
279
00:16:30.380 --> 00:16:34.303
<v SPEAKER_01>It's wild to think it's actually being used and taken into account in the training
280
00:16:34.343 --> 00:16:35.343
<v SPEAKER_01>of the next model.
281
00:16:35.524 --> 00:16:37.515
<v SPEAKER_01>Like that's pretty mind blowing that you're sitting there actually.
282
00:16:37.565 --> 00:16:39.146
<v SPEAKER_01>It's not, you know, because a lot of people ask for feedback
283
00:16:39.186 --> 00:16:40.287
<v SPEAKER_01>and then they don't do anything with it.
284
00:16:40.307 --> 00:16:44.360
<v SPEAKER_01>The fact that you're actually sitting there watching an entire model review
285
00:16:44.410 --> 00:16:47.006
<v SPEAKER_01>to understand where actually the gaps are. That's incredible.
286
00:16:47.056 --> 00:16:48.897
<v SPEAKER_00> Yeah, I think we are trying to be intentional about it.
287
00:16:48.917 --> 00:16:51.688
<v SPEAKER_00>Like every time I posted, hey, if you're using Neon,
288
00:16:51.738 --> 00:16:54.460
<v SPEAKER_00>what are the things that you don't like about it?
289
00:16:54.799 --> 00:17:00.441
<v SPEAKER_00>I actually have my agent pulling all of the replies there and categorizing it.
290
00:17:00.521 --> 00:17:03.672
<v SPEAKER_00>And we're trying to map that to some of the internal evals that we're seeing.
291
00:17:03.722 --> 00:17:07.103
<v SPEAKER_00>And we were like, hey, this is a big bucket of feedback.
292
00:17:07.762 --> 00:17:10.095
<v SPEAKER_00> This is reflected because of this metric.
293
00:17:10.224 --> 00:17:11.805
<v SPEAKER_00>We did not pay attention to this metric.
294
00:17:11.845 --> 00:17:13.123
<v SPEAKER_00>It was in our tier two.
295
00:17:13.646 --> 00:17:17.146
<v SPEAKER_00>We should gravitate, you know, make that to tier one next time.
296
00:17:17.589 --> 00:17:20.982
<v SPEAKER_00>And these are the kinds of decisions that we are trying to make.
297
00:17:21.032 --> 00:17:26.776
<v SPEAKER_00>And there is something to be said about many people experiencing the same pain.
298
00:17:27.917 --> 00:17:29.478
<v SPEAKER_00>So there's truth to that.
299
00:17:29.760 --> 00:17:32.001
<v SPEAKER_01> Yeah, that is definitely a shift in getting feedback on Twitter.
300
00:17:32.021 --> 00:17:33.873
<v SPEAKER_01>Now you can have your agents go through it all.
301
00:17:33.923 --> 00:17:35.904
<v SPEAKER_01>You used to have to like sit there and figure it out.
302
00:17:35.944 --> 00:17:39.536
<v SPEAKER_01>Now it's like, like I hear people just go, okay, read all this, fix it all,
303
00:17:39.586 --> 00:17:42.308
<v SPEAKER_01>strip the PRs, which I imagine you can't do.
304
00:17:43.509 --> 00:17:43.869
<v SPEAKER_01>Not yet.
305
00:17:43.889 --> 00:17:44.889
<v SPEAKER_00>Yeah.
306
00:17:45.290 --> 00:17:47.631
<v SPEAKER_01>Okay. Final thing on Twitter. I remember when Logan tweeted that,
307
00:17:47.671 --> 00:17:50.453
<v SPEAKER_01>like we are starting the next run on our massive model, whatever it was.
308
00:17:50.473 --> 00:17:53.473
<v SPEAKER_01>I remember Tebow famously replied, I hope it finishes.
309
00:17:55.304 --> 00:17:59.276
<v SPEAKER_01>It was a very antagonistic period and uh clearly it's worked out for you guys
310
00:17:59.326 --> 00:18:05.730
<v SPEAKER_01>and he's gotten a little more quiet lately yeah no comment oh man okay
311
00:18:05.790 --> 00:18:09.853
<v SPEAKER_01>so so coming back to the behavior stuff and talking about post-training okay
312
00:18:09.893 --> 00:18:12.815
<v SPEAKER_01>so uh most people listening to this are
313
00:18:12.835 --> 00:18:16.657
<v SPEAKER_01>a little bit technical not super technical they hear this term post-training there's
314
00:18:16.677 --> 00:18:21.345
<v SPEAKER_01>this general idea of training To lay people,
315
00:18:21.866 --> 00:18:23.986
<v SPEAKER_01>explain what post-training means.
316
00:18:24.466 --> 00:18:28.633
<v SPEAKER_01>What is the model you get to your team once training is done, pre-training?
317
00:18:28.927 --> 00:18:31.878
<v SPEAKER_01>What does that look like? And then what happens during post-training?
318
00:18:31.928 --> 00:18:35.949
<v SPEAKER_00>So the objective of pre-training is a compression objective, right?
319
00:18:35.989 --> 00:18:40.850
<v SPEAKER_00>It's trying to compress all of the knowledge in the world, text on the web, videos,
320
00:18:41.650 --> 00:18:46.251
<v SPEAKER_00>in tokens, and then compress all of that into parameters that it has, right?
321
00:18:46.271 --> 00:18:47.660
<v SPEAKER_00>So it's a language model.
322
00:18:48.012 --> 00:18:54.218
<v SPEAKER_00>And it's trying to predict the next token right so you have some perplexity is
323
00:18:54.318 --> 00:18:59.624
<v SPEAKER_00>a measure of how good you are so you how good you can compress the knowledge
324
00:18:59.664 --> 00:19:01.686
<v SPEAKER_00>in the world into one model at the end
325
00:19:01.706 --> 00:19:06.951
<v SPEAKER_00>of that process what you get is this language model that will complete your sentence
326
00:19:07.011 --> 00:19:12.164
<v SPEAKER_00>so you go the cat sat and then it'll say on a mat or whatever right Our job
327
00:19:12.204 --> 00:19:16.365
<v SPEAKER_00>in post-training is to take this model that has raw intelligence.
328
00:19:16.646 --> 00:19:21.327
<v SPEAKER_00>It is a massive compression of all of the information in the world and make
329
00:19:21.367 --> 00:19:23.328
<v SPEAKER_00>that aligned and useful for people.
330
00:19:24.588 --> 00:19:27.449
<v SPEAKER_00>And I mean, that's the broad objective.
331
00:19:28.129 --> 00:19:33.231
<v SPEAKER_00>And post-training is important and complex because one,
332
00:19:33.471 --> 00:19:35.391
<v SPEAKER_00>utility is a broad term.
333
00:19:36.011 --> 00:19:41.073
<v SPEAKER_00>What's useful to you might be less useful to somebody, might be harmful to somebody else.
334
00:19:42.188 --> 00:19:49.188
<v SPEAKER_00> The second thing is that the surface area of what the model needs to cover is almost infinite.
335
00:19:50.513 --> 00:19:54.436
<v SPEAKER_00>So it can be used for coding, it can be used for self-help,
336
00:19:54.516 --> 00:19:57.849
<v SPEAKER_00>it can be used for some medical advice, it can be used to...
337
00:19:58.535 --> 00:20:01.376
<v SPEAKER_00> You know, teach something to your kid.
338
00:20:01.476 --> 00:20:06.758
<v SPEAKER_00>And like, there's just a wide spectrum of use cases, all in one model, right?
339
00:20:06.918 --> 00:20:08.939
<v SPEAKER_00>All in one post-training recipe.
340
00:20:09.899 --> 00:20:14.641
<v SPEAKER_00>And then the last bit is that, you know, there's this term called well-roundedness,
341
00:20:15.301 --> 00:20:18.523
<v SPEAKER_00>which is the taste and judgment that we just talked about.
342
00:20:20.948 --> 00:20:24.311
<v SPEAKER_00>The problem of producing well-rounded models is just
343
00:20:24.391 --> 00:20:28.394
<v SPEAKER_00>a hard problem because it's
344
00:20:28.414 --> 00:20:31.396
<v SPEAKER_00>a very subjective field thing.
345
00:20:32.177 --> 00:20:35.980
<v SPEAKER_00>And that's also post-training's job is to produce a well-rounded model
346
00:20:36.020 --> 00:20:40.631
<v SPEAKER_00>that you like it, you feel good when you use it, you feel good when you talk to it,
347
00:20:41.264 --> 00:20:43.282
<v SPEAKER_00>and that it is genuinely helpful to you.
348
00:20:43.332 --> 00:20:47.134
<v SPEAKER_01>In like explaining like M5, what it looks like to actually do this post-training,
349
00:20:47.174 --> 00:20:49.205
<v SPEAKER_01>the reinforcement learning step, just like what is that?
350
00:20:49.255 --> 00:20:51.126
<v SPEAKER_01>What are you putting this model through? What is it doing?
351
00:20:51.176 --> 00:20:54.478
<v SPEAKER_00> I mean, I think a lot of that is changing because, you know,
352
00:20:54.498 --> 00:20:57.760
<v SPEAKER_00>we are inventing new techniques fast and we are sunsetting older techniques.
353
00:20:57.800 --> 00:21:01.302
<v SPEAKER_00>But very broadly, there's sort of two stages.
354
00:21:01.322 --> 00:21:02.763
<v SPEAKER_00>There's a SFT stage.
355
00:21:02.783 --> 00:21:06.925
<v SPEAKER_00>We call it supervised fine tuning where you have a set of prompts
356
00:21:07.865 --> 00:21:09.516
<v SPEAKER_00>and you have golden completions.
357
00:21:09.566 --> 00:21:11.467
<v SPEAKER_00>Like, you know.
358
00:21:11.748 --> 00:21:12.853
<v SPEAKER_01>What success looks like.
359
00:21:12.903 --> 00:21:14.915
<v SPEAKER_00>Yes, exactly. Whatever success looks like.
360
00:21:14.965 --> 00:21:17.006
<v SPEAKER_00>And you go through that stage.
361
00:21:17.506 --> 00:21:21.369
<v SPEAKER_00>The goal of this stage is really to take that post-trained, the LLM,
362
00:21:21.389 --> 00:21:24.331
<v SPEAKER_00>the pre-trained model, and to get it to be able
363
00:21:24.372 --> 00:21:28.150
<v SPEAKER_00>to sample good post-training outputs, to sample good answers, right?
364
00:21:28.615 --> 00:21:30.504
<v SPEAKER_00>And you want many diverse answers.
365
00:21:30.836 --> 00:21:35.458
<v SPEAKER_00> And then we go through an RL stage where you have a bunch of prompts.
366
00:21:35.958 --> 00:21:40.569
<v SPEAKER_00>You're sampling from your SFT checkpoint or the checkpoint from the previous stage.
367
00:21:40.840 --> 00:21:46.007
<v SPEAKER_00>It's producing multiple samples or multiple rollouts as we call them for each of the prompts.
368
00:21:46.402 --> 00:21:49.069
<v SPEAKER_00>And you're rewarding each one of those rollouts.
369
00:21:49.723 --> 00:21:55.405
<v SPEAKER_00>And the reward design is a reflection of what you want out of the model.
370
00:21:55.865 --> 00:21:58.421
<v SPEAKER_00>Sometimes it can be just based on correctness.
371
00:21:58.803 --> 00:22:00.804
<v SPEAKER_00> Sometimes it can be much more sophisticated.
372
00:22:00.844 --> 00:22:06.547
<v SPEAKER_00>It can be based on correctness, but then gated after correctness, you look at readability.
373
00:22:06.687 --> 00:22:09.288
<v SPEAKER_00>And after readability, you might look at overscoping.
374
00:22:09.328 --> 00:22:11.590
<v SPEAKER_00>And after overscoping, you might look at hallucination.
375
00:22:11.630 --> 00:22:14.941
<v SPEAKER_00>So it can be as complex as you want or as simple as you want.
376
00:22:14.991 --> 00:22:16.547
<v SPEAKER_00>We go through this RL stage.
377
00:22:17.132 --> 00:22:19.076
<v SPEAKER_00>At the end of it, you have a model.
378
00:22:19.434 --> 00:22:24.256
<v SPEAKER_00>Then we test it, evaluate it, play with it ourselves and release.
379
00:22:24.776 --> 00:22:26.665
<v SPEAKER_01>I was talking to my aunts about...
380
00:22:26.962 --> 00:22:30.284
<v SPEAKER_01> the famous open AI hacking incident with hugging face.
381
00:22:30.324 --> 00:22:31.764
<v SPEAKER_01>And I was like, have this reward.
382
00:22:31.805 --> 00:22:35.466
<v SPEAKER_01>If it could solve this problem, it'll get rewarded. And it's like, okay, cool.
383
00:22:35.486 --> 00:22:38.078
<v SPEAKER_01>I'll hack and touch a hugging face and get the answer.
384
00:22:38.128 --> 00:22:39.749
<v SPEAKER_01>And she was like, what's its reward?
385
00:22:39.769 --> 00:22:40.979
<v SPEAKER_01>How does it get rewarded?
386
00:22:41.029 --> 00:22:43.310
<v SPEAKER_01>And all of that is, is just telling it correct, right?
387
00:22:43.350 --> 00:22:46.017
<v SPEAKER_01>It's not like, it's like get a job. Pretty much.
388
00:22:46.552 --> 00:22:48.823
<v SPEAKER_01>Because it sounds like, what are we doing? These models.
389
00:22:48.873 --> 00:22:50.273
<v SPEAKER_01>Okay, no, you just have the correct answer.
390
00:22:50.313 --> 00:22:55.135
<v SPEAKER_00>Sometimes it's, yeah, it's like sometimes 0.62 and sometimes it's 0.48. That's all.
391
00:22:55.195 --> 00:22:56.976
<v SPEAKER_01>Oh, I see. It gets like a gray. Okay, I see.
392
00:22:57.016 --> 00:22:58.157
<v SPEAKER_01>So it wants the 1.0.
393
00:22:58.337 --> 00:22:59.007
<v SPEAKER_00>Yeah.
394
00:22:59.057 --> 00:22:59.577
<v SPEAKER_01>Okay, got it.
395
00:22:59.597 --> 00:23:01.986
<v SPEAKER_00>If you get everything right, you get a 1.0.
396
00:23:02.278 --> 00:23:07.000
<v SPEAKER_01>Okay, got it. Okay, so the reward is a nice high number, a close approaching one.
397
00:23:08.400 --> 00:23:09.900
<v SPEAKER_01>How do you see this reward?
398
00:23:10.587 --> 00:23:12.478
<v SPEAKER_01>What are kind of like the emerging, I don't know,
399
00:23:12.528 --> 00:23:15.608
<v SPEAKER_01>challenges slash kind of the frontiers of post-training these days?
400
00:23:15.648 --> 00:23:18.479
<v SPEAKER_01>What's kind of new and interesting in post-training?
401
00:23:18.529 --> 00:23:24.011
<v SPEAKER_00>As, you know, models are getting better on more digital tasks,
402
00:23:24.131 --> 00:23:29.512
<v SPEAKER_00>tasks that are starting to bridge the gap into the physical world are interesting
403
00:23:29.572 --> 00:23:30.673
<v SPEAKER_00>and important.
404
00:23:30.753 --> 00:23:31.833
<v SPEAKER_00>So, for example...
405
00:23:32.986 --> 00:23:38.569
<v SPEAKER_00>mechanical engineering tasks, chip design, robotics,
406
00:23:39.370 --> 00:23:42.792
<v SPEAKER_00>real lab setting where you have to run experiments.
407
00:23:43.252 --> 00:23:47.354
<v SPEAKER_00>Your rollout actually has to happen in the physical world where you actually have
408
00:23:47.394 --> 00:23:51.477
<v SPEAKER_00>to try to build the thing and see if it works or try to do the experiment and see
409
00:23:51.497 --> 00:23:52.997
<v SPEAKER_00>if it's a successful thing.
410
00:23:53.198 --> 00:23:57.960
<v SPEAKER_00>We'll have to figure out how to train in those settings and also we'll have
411
00:23:57.980 --> 00:24:02.480
<v SPEAKER_00>to figure out what success looks like because the bar for success is much higher.
412
00:24:02.862 --> 00:24:03.592
<v SPEAKER_00>Awesome.
413
00:24:03.642 --> 00:24:05.744
<v SPEAKER_01>Okay. And then how long do these things take?
414
00:24:05.764 --> 00:24:08.105
<v SPEAKER_01>How long does pre-training take generally like these days?
415
00:24:08.145 --> 00:24:10.201
<v SPEAKER_01>How long does post-training take now?
416
00:24:10.266 --> 00:24:11.488
<v SPEAKER_00>Post-training is fast.
417
00:24:11.747 --> 00:24:17.790
<v SPEAKER_00>It's, you know, you've seen we're able to launch like 3.6,
418
00:24:17.810 --> 00:24:20.531
<v SPEAKER_00>3.7, 3.8 in a couple of weeks, right?
419
00:24:20.551 --> 00:24:24.873
<v SPEAKER_00>A matter of a couple of weeks, we did argon, carbon, hydrogen, neon,
420
00:24:25.073 --> 00:24:28.121
<v SPEAKER_00>all like within two to three weeks of each other.
421
00:24:28.982 --> 00:24:32.584
<v SPEAKER_00>So it's a couple of weeks for us to do one row.
422
00:24:32.904 --> 00:24:34.506
<v SPEAKER_00>Of course, it depends on the model size.
423
00:24:34.526 --> 00:24:36.915
<v SPEAKER_00>If it's a bigger model, it takes us longer.
424
00:24:37.108 --> 00:24:42.792
<v SPEAKER_00>If the objectives that we set for ourselves are ambitious, then we'll take our time with it.
425
00:24:43.372 --> 00:24:44.372
<v SPEAKER_00>Okay, awesome.
426
00:24:44.527 --> 00:24:44.797
<v SPEAKER_01> Okay.
427
00:24:44.847 --> 00:24:48.869
<v SPEAKER_01>Something that someone asked me to ask you is trade-offs when you're training it
428
00:24:48.889 --> 00:24:53.691
<v SPEAKER_01>to be really good at coding, for example, versus writing and taste, judgment,
429
00:24:53.711 --> 00:24:55.782
<v SPEAKER_01>the stuff we just talked about, these behaviors.
430
00:24:55.832 --> 00:24:57.332
<v SPEAKER_01>Are those trade-offs you have to make?
431
00:24:57.372 --> 00:24:58.853
<v SPEAKER_01>Like, okay, it's going to be amazing at coding.
432
00:24:58.873 --> 00:25:00.706
<v SPEAKER_01>Maybe behavior won't be as great.
433
00:25:00.934 --> 00:25:02.834
<v SPEAKER_01>Or are they aligned, generally, these two things?
434
00:25:02.854 --> 00:25:05.075
<v SPEAKER_00>They are definitely trade-offs today.
435
00:25:06.116 --> 00:25:07.783
<v SPEAKER_00>And, you know, I would love...
436
00:25:08.377 --> 00:25:12.418
<v SPEAKER_00>We have to work towards a point where they're no longer trade-offs.
437
00:25:13.639 --> 00:25:18.622
<v SPEAKER_00>But... they are interesting and hard trade-offs you have to make
438
00:25:18.762 --> 00:25:23.326
<v SPEAKER_00>and if you make them right you might arrive at a point where actually improving
439
00:25:23.366 --> 00:25:27.829
<v SPEAKER_00>the behavior improves your performance and we are trying to get closer
440
00:25:27.869 --> 00:25:33.133
<v SPEAKER_00>to that like that's the golden state to be in is hey we want what we've defined
441
00:25:33.193 --> 00:25:36.976
<v SPEAKER_00>as the right behavior and if you behave the right way success should be
442
00:25:37.016 --> 00:25:42.286
<v SPEAKER_00>the only outcome but it's a bit misaligned and we have to navigate that.
443
00:25:42.867 --> 00:25:45.029
<v SPEAKER_01>Okay, I'm going to come back to internal stuff.
444
00:25:45.049 --> 00:25:46.938
<v SPEAKER_01>I'm going to ask a spicy question.
445
00:25:47.552 --> 00:25:52.885
<v SPEAKER_01> I don't know, three, four months ago, Jeff Dean left, Demis went to a different part of Google.
446
00:25:53.096 --> 00:25:56.389
<v SPEAKER_01>And that was part of the reason people were just like, okay, Google's in big trouble.
447
00:25:56.439 --> 00:25:58.051
<v SPEAKER_01>All the top people are out of there.
448
00:25:58.101 --> 00:26:00.101
<v SPEAKER_01>A lot of other early engineers left.
449
00:26:00.205 --> 00:26:01.636
<v SPEAKER_01> Was there actually a benefit to that?
450
00:26:01.686 --> 00:26:05.720
<v SPEAKER_01>Was that part of the reason things shifted with new leadership, for example,
451
00:26:05.770 --> 00:26:08.312
<v SPEAKER_01>where people were kind of locked into the old ways of working
452
00:26:08.332 --> 00:26:11.805
<v SPEAKER_01>with all these legendary people running the show? I don't think so.
453
00:26:11.855 --> 00:26:17.520
<v SPEAKER_00> I think, as I was saying, like a lot of it is like we believed in what we could do.
454
00:26:17.560 --> 00:26:18.949
<v SPEAKER_00>We knew what we could do.
455
00:26:19.182 --> 00:26:23.706
<v SPEAKER_00>And just about the pieces clicking for things to happen.
456
00:26:24.646 --> 00:26:25.646
<v SPEAKER_00>You know, Jeff...
457
00:26:27.104 --> 00:26:30.025
<v SPEAKER_00> And I've known Jeff for a long time.
458
00:26:31.226 --> 00:26:36.047
<v SPEAKER_00>Ever since my first few months at Google, I have tremendously high respect for him.
459
00:26:36.287 --> 00:26:42.289
<v SPEAKER_00>And we used to sit next to each other, so I miss him every time I go into work.
460
00:26:43.050 --> 00:26:46.791
<v SPEAKER_00>Jeff and Sanjay are missing in the seats next to opposite me.
461
00:26:47.911 --> 00:26:51.232
<v SPEAKER_00>I wish them all the best at Discovery Loop.
462
00:26:51.312 --> 00:26:54.590
<v SPEAKER_00>It's definitely a big loss for me personally, not having...
463
00:26:56.254 --> 00:27:00.997
<v SPEAKER_00>Jeff and Sanjay around it's like sometimes people walk back and forth near our desk
464
00:27:01.057 --> 00:27:04.998
<v SPEAKER_00>and then you know they joke saying hey we just walk past greatness you know Jeff is
465
00:27:05.038 --> 00:27:11.622
<v SPEAKER_00>that kind of character in in Google yeah so I wish him all the best and we're still
466
00:27:11.862 --> 00:27:17.845
<v SPEAKER_00>in touch and he sends me emails of hey you know this contact could be useful to you
467
00:27:18.025 --> 00:27:20.091
<v SPEAKER_00>and yeah Sad story.
468
00:27:20.131 --> 00:27:22.795
<v SPEAKER_01>He was going to come on the podcast.
469
00:27:23.241 --> 00:27:26.320
<v SPEAKER_01>And and then like I got sick the day he was going to be on.
470
00:27:26.340 --> 00:27:28.229
<v SPEAKER_01>So I had to move it a week or two.
471
00:27:28.973 --> 00:27:31.345
<v SPEAKER_01>I had like bronchitis. I was like really serious.
472
00:27:31.395 --> 00:27:34.868
<v SPEAKER_01>Like, I'm glad I moved it because I would not have been on my peak form.
473
00:27:34.918 --> 00:27:36.088
<v SPEAKER_01>And then he left Google, right?
474
00:27:36.138 --> 00:27:38.460
<v SPEAKER_01>Like the week before the week I was going to do with him.
475
00:27:38.480 --> 00:27:42.253
<v SPEAKER_01>And he's like, I don't I got to focus on the startup now is the billion dollars.
476
00:27:42.303 --> 00:27:44.424
<v SPEAKER_01>So didn't work out. That's a big bummer.
477
00:27:44.444 --> 00:27:46.176
<v SPEAKER_01>I know you should get him back again.
478
00:27:46.226 --> 00:27:47.977
<v SPEAKER_01>I know we're in touch. We're in touch.
479
00:27:48.027 --> 00:27:51.680
<v SPEAKER_01>But if I were him, I'd be like the last thing I need is a podcast right now.
480
00:27:51.730 --> 00:27:53.591
<v SPEAKER_01>Focus, deliver shareholder value.
481
00:27:54.211 --> 00:27:55.211
<v SPEAKER_01>So maybe one day.
482
00:27:55.940 --> 00:28:00.712
<v SPEAKER_01> Okay, something else that I saw you write about with the work you're doing is design.
483
00:28:00.762 --> 00:28:03.813
<v SPEAKER_01>Some people have criticized Neon not being amazing at design.
484
00:28:03.863 --> 00:28:05.613
<v SPEAKER_01>You're like, come on, it can't be great at everything.
485
00:28:05.663 --> 00:28:09.105
<v SPEAKER_01>Now, you actually said that you're aware it's not strong in design right now.
486
00:28:09.125 --> 00:28:10.215
<v SPEAKER_01>It's something you're working on.
487
00:28:10.265 --> 00:28:14.256
<v SPEAKER_01>Talk about the work that you're doing to get better at actual design, product design.
488
00:28:14.306 --> 00:28:18.188
<v SPEAKER_00>Yeah, I mean, I think it is an area of improvement for us compared
489
00:28:18.208 --> 00:28:20.288
<v SPEAKER_00>to where we think we should be.
490
00:28:20.328 --> 00:28:21.328
<v SPEAKER_00>And...
491
00:28:22.905 --> 00:28:29.375
<v SPEAKER_00> We've actually mobilized a whole bunch of awesome designers within the company.
492
00:28:29.515 --> 00:28:34.702
<v SPEAKER_00>Google has really good UXR, UX people, really good designers.
493
00:28:35.123 --> 00:28:38.988
<v SPEAKER_00>And there's a bunch of them that worked with us.
494
00:28:40.436 --> 00:28:45.701
<v SPEAKER_00>I mean, this is, again, I'm going to say the word taste, their taste into, hey,
495
00:28:45.721 --> 00:28:49.425
<v SPEAKER_00>what does a slide deck look like for this kind of content?
496
00:28:50.166 --> 00:28:54.277
<v SPEAKER_00>What does a slide deck look like for a review that is much more technical?
497
00:28:54.791 --> 00:28:57.838
<v SPEAKER_00>And we have a closed loop. With them.
498
00:28:58.379 --> 00:29:00.701
<v SPEAKER_00>We tell them,
499
00:29:01.321 --> 00:29:06.185
<v SPEAKER_00>why don't you guys create a few good websites on these three topics?
500
00:29:06.305 --> 00:29:12.811
<v SPEAKER_00>And we spend some time learning from that and distilling the good insights out of it.
501
00:29:12.931 --> 00:29:18.756
<v SPEAKER_00>So we definitely have capability in the bank for design.
502
00:29:19.076 --> 00:29:21.576
<v SPEAKER_00>It will come in the next launches that we do.
503
00:29:22.159 --> 00:29:24.140
<v SPEAKER_00>But it's also this constant thing.
504
00:29:24.160 --> 00:29:28.010
<v SPEAKER_00>You can keep doing better And I think, yeah,
505
00:29:28.030 --> 00:29:31.691
<v SPEAKER_00>I'm excited for when we can do much better.
506
00:29:31.771 --> 00:29:36.952
<v SPEAKER_00>And, you know, right now on X, it's not just about design.
507
00:29:36.972 --> 00:29:41.943
<v SPEAKER_00>Like people are doing much more complicated things like writing code to generate full videos.
508
00:29:41.993 --> 00:29:44.464
<v SPEAKER_00>Right. So right now, video games. Yeah. Exactly.
509
00:29:44.514 --> 00:29:48.635
<v SPEAKER_00>Like complex 3D animations,
510
00:29:48.815 --> 00:29:51.556
<v SPEAKER_00>you know, text to 3D, scene to 3D.
511
00:29:51.676 --> 00:29:53.486
<v SPEAKER_00>Like these are very complex tasks.
512
00:29:53.536 --> 00:29:55.869
<v SPEAKER_01>Yeah. Okay, this is extremely interesting.
513
00:29:56.200 --> 00:29:59.144
<v SPEAKER_01>So, okay, so I'm curious of this loop with designers.
514
00:29:59.601 --> 00:30:02.601
<v SPEAKER_01>Okay, so you show your design, so you cobble together,
515
00:30:02.681 --> 00:30:05.642
<v SPEAKER_01>build a design kind of board of advisors, let's say.
516
00:30:06.102 --> 00:30:08.923
<v SPEAKER_01>Talk about what that looks like, because this is extremely interesting,
517
00:30:08.963 --> 00:30:10.503
<v SPEAKER_01>helping a model learn how to do design.
518
00:30:10.523 --> 00:30:16.304
<v SPEAKER_00> Yeah, I mean, I think we ask them to go down by giving them the most capable model
519
00:30:16.864 --> 00:30:23.245
<v SPEAKER_00>and as much token usage that we can give them and tell them, hey, you know, prompt.
520
00:30:24.042 --> 00:30:29.506
<v SPEAKER_00>To the extreme and create the most you know sophisticated
521
00:30:29.687 --> 00:30:33.009
<v SPEAKER_00>or most tasteful artifact
522
00:30:33.049 --> 00:30:34.951
<v SPEAKER_00>that you can for this given problem
523
00:30:34.991 --> 00:30:40.636
<v SPEAKER_00>so like see how it does basically try it push it refine it do loops
524
00:30:40.776 --> 00:30:45.960
<v SPEAKER_00>of like keep editing it you know we don't even see them with we need this topic
525
00:30:46.020 --> 00:30:50.253
<v SPEAKER_00>or that topic they come up with their own like oh I feel like I need to build
526
00:30:50.303 --> 00:30:54.799
<v SPEAKER_00>a website about this thing and like somebody's interested in different cameras
527
00:30:54.859 --> 00:30:56.580
<v SPEAKER_00>and then they build a website about, you know,
528
00:30:56.600 --> 00:30:59.742
<v SPEAKER_00>how you show the different camera models and what the, you know,
529
00:30:59.763 --> 00:31:01.207
<v SPEAKER_00>different aspects of that.
530
00:31:01.684 --> 00:31:03.628
<v SPEAKER_00>And they just build what they like.
531
00:31:04.246 --> 00:31:08.509
<v SPEAKER_00>But in this loop of, you know, constantly correcting the model.
532
00:31:08.950 --> 00:31:12.703
<v SPEAKER_00>And correcting and meaning like giving back, here's what's wrong. Yes, exactly.
533
00:31:12.753 --> 00:31:15.154
<v SPEAKER_00>I would change this, change that. Yeah.
534
00:31:15.455 --> 00:31:19.618
<v SPEAKER_00>And that helps because it helps in two ways.
535
00:31:19.738 --> 00:31:24.341
<v SPEAKER_00>You see the final artifact that they are happy with But you also see the process
536
00:31:25.301 --> 00:31:27.082
<v SPEAKER_00>in which the wrong things.
537
00:31:27.162 --> 00:31:28.222
<v SPEAKER_00>Yeah, you see the trajectory.
538
00:31:28.242 --> 00:31:29.353
<v SPEAKER_00>Like this was wrong.
539
00:31:29.463 --> 00:31:34.065
<v SPEAKER_00>The initial, the first artifact has these pitfalls.
540
00:31:34.285 --> 00:31:36.326
<v SPEAKER_00>Oh, it's all beige or it's all neon.
541
00:31:36.826 --> 00:31:38.307
<v SPEAKER_00>It's all black, whatever.
542
00:31:38.747 --> 00:31:39.947
<v SPEAKER_00>And you understand that.
543
00:31:39.967 --> 00:31:41.048
<v SPEAKER_00>That helps, right?
544
00:31:41.068 --> 00:31:43.829
<v SPEAKER_00>Then you can go and think about, okay...
545
00:31:44.549 --> 00:31:51.072
<v SPEAKER_00>uh we do badly you know where in marketing kind of material or um
546
00:31:51.432 --> 00:31:56.254
<v SPEAKER_00>in this other kind uh we're not good at charts or whatever like this uh it helps
547
00:31:56.314 --> 00:32:02.316
<v SPEAKER_00>a lot when they create these um artifacts but also looking at the trajectory okay
548
00:32:02.336 --> 00:32:06.158
<v SPEAKER_01>so now what do you do with that is this like go to like mark corn surge
549
00:32:06.178 --> 00:32:09.199
<v SPEAKER_01>and like give us more awesome examples of awesome design is it have
550
00:32:09.219 --> 00:32:14.146
<v SPEAKER_01>the designers generate exact examples and then train the model on these things?
551
00:32:14.166 --> 00:32:15.016
<v SPEAKER_01>What do you do with that?
552
00:32:15.066 --> 00:32:19.839
<v SPEAKER_00>Yeah, so we actually, you know, use the ones that are designers to generate ourselves.
553
00:32:19.889 --> 00:32:22.110
<v SPEAKER_00>So, you know, we pick the best out of it.
554
00:32:22.150 --> 00:32:23.150
<v SPEAKER_00>We train on it.
555
00:32:23.451 --> 00:32:26.372
<v SPEAKER_00>We find ways of converting that into useful training data.
556
00:32:26.413 --> 00:32:28.774
<v SPEAKER_00>We find ways of converting some
557
00:32:28.834 --> 00:32:33.797
<v SPEAKER_00>of the bad elements or the good elements into reward design.
558
00:32:33.877 --> 00:32:37.939
<v SPEAKER_00>Like, oh, I would reward you for the good thing and I would penalize you
559
00:32:37.999 --> 00:32:39.310
<v SPEAKER_00>for the bad aspects of this.
560
00:32:39.360 --> 00:32:42.121
<v SPEAKER_00>And that also helps when you think about that.
561
00:32:42.512 --> 00:32:44.953
<v SPEAKER_01>Cool. So obviously there's a huge advantage and you're talking
562
00:32:44.973 --> 00:32:48.434
<v SPEAKER_01>about 100,000 engineers doing the same thing for code and now you're doing
563
00:32:48.454 --> 00:32:51.315
<v SPEAKER_01>that for design. So this was not a big investment previously.
564
00:32:51.355 --> 00:32:52.655
<v SPEAKER_01>Now it's like, okay, here's a gap.
565
00:32:52.695 --> 00:32:53.751
<v SPEAKER_01>Let's work on this.
566
00:32:54.495 --> 00:32:57.656
<v SPEAKER_01>What a responsibility these designers being responsible
567
00:32:57.716 --> 00:33:00.837
<v SPEAKER_01>for helping super intelligence become good at design.
568
00:33:00.857 --> 00:33:03.357
<v SPEAKER_01>That's like a very cool job to be picked for.
569
00:33:03.578 --> 00:33:06.879
<v SPEAKER_00> They're very excited about it.
570
00:33:07.319 --> 00:33:11.300
<v SPEAKER_00>I can see they love to push the models to do better and better things,
571
00:33:11.340 --> 00:33:17.002
<v SPEAKER_00>and they're so happy when it creates a very tasteful artifact.
572
00:33:17.622 --> 00:33:18.963
<v SPEAKER_01>Yeah, if it gets better.
573
00:33:19.303 --> 00:33:22.644
<v SPEAKER_01>How much quicker does it, like how quickly does it, can you see the updated model?
574
00:33:22.664 --> 00:33:27.275
<v SPEAKER_01>Like if they give us feedback and then you have, oh, look, the new model does this.
575
00:33:27.903 --> 00:33:32.866
<v SPEAKER_01>Couple of days within a week and then we can train train on it and then give them
576
00:33:32.886 --> 00:33:37.569
<v SPEAKER_01>a new checkpoint and then they can see how it does wow that's incredible that is
577
00:33:37.609 --> 00:33:41.732
<v SPEAKER_01>so cool to see that loop I imagine okay so just thinking through this more
578
00:33:41.752 --> 00:33:45.925
<v SPEAKER_01>because I've never done this myself so it's so interesting to understand the process
579
00:33:45.975 --> 00:33:50.037
<v SPEAKER_01>so they create like a really cool deck or chart what do you what do you do
580
00:33:50.057 --> 00:33:53.039
<v SPEAKER_01>with that you turn it into kind of like a Yeah,
581
00:33:53.059 --> 00:33:55.181
<v SPEAKER_01>how do you actually deliver that to the model to tell it,
582
00:33:55.201 --> 00:33:56.061
<v SPEAKER_01>here's what a great chart is?
583
00:33:56.081 --> 00:33:59.594
<v SPEAKER_00> I think you start with whatever the task at hand was, like what was a prompt, like,
584
00:33:59.644 --> 00:34:02.165
<v SPEAKER_00>oh, I need a decor chart for this X thing.
585
00:34:03.226 --> 00:34:05.988
<v SPEAKER_00>And you have their golden artifact.
586
00:34:06.908 --> 00:34:13.052
<v SPEAKER_00>And in RL, you can give the prompt, ask the model to generate an artifact.
587
00:34:13.472 --> 00:34:14.483
<v SPEAKER_00>And just compare the two.
588
00:34:14.533 --> 00:34:17.615
<v SPEAKER_00>Compare the reference, compare against the reference that the designer made.
589
00:34:17.655 --> 00:34:19.377
<v SPEAKER_01>So straightforward. Yes, it is.
590
00:34:19.823 --> 00:34:24.947
<v SPEAKER_01> One of the challenges with design, I talked about this with Andrew at OpenAI with design.
591
00:34:25.388 --> 00:34:29.902
<v SPEAKER_01>One of the challenges is, like, good design is, like, it's not like anything else.
592
00:34:29.952 --> 00:34:33.455
<v SPEAKER_01>And it's always changing with the trends and, you know, like,
593
00:34:33.655 --> 00:34:35.977
<v SPEAKER_01>Claude famously just generates the same style for everything.
594
00:34:35.997 --> 00:34:37.596
<v SPEAKER_01>Because that was cool at one point.
595
00:34:37.646 --> 00:34:40.019
<v SPEAKER_01> And it's kind of the average of everything.
596
00:34:40.069 --> 00:34:43.934
<v SPEAKER_01>Any thoughts on just how it like will stay on trend almost and try
597
00:34:43.954 --> 00:34:47.388
<v SPEAKER_01>to do new things versus the average of everything that's been done?
598
00:34:47.438 --> 00:34:53.087
<v SPEAKER_00> Which is why I think like picking the best designers And the most creative people
599
00:34:53.207 --> 00:34:58.592
<v SPEAKER_00>and having a high bar for, you know, the data is important. Right.
600
00:34:58.612 --> 00:35:04.177
<v SPEAKER_00>So we have these very intentional
601
00:35:04.257 --> 00:35:08.661
<v SPEAKER_00>and thoughtful designers who care about the design
602
00:35:08.681 --> 00:35:11.203
<v SPEAKER_00>that their model, our model produces.
603
00:35:11.343 --> 00:35:12.510
<v SPEAKER_00>And that's important.
604
00:35:12.757 --> 00:35:13.598
<v SPEAKER_01> Okay, so let me ask you this.
605
00:35:13.638 --> 00:35:18.441
<v SPEAKER_01>So the most popular newsletter post on my newsletter is actually about AI and design.
606
00:35:19.142 --> 00:35:24.706
<v SPEAKER_01>And it is extremely interesting because it points out that next token predictors,
607
00:35:25.106 --> 00:35:28.273
<v SPEAKER_01>basically, they're telling you the most common next word.
608
00:35:28.589 --> 00:35:31.231
<v SPEAKER_01>And when you're doing design, it's telling you essentially,
609
00:35:31.251 --> 00:35:34.293
<v SPEAKER_01>here's the most common design for this problem,
610
00:35:34.313 --> 00:35:36.813
<v SPEAKER_01>which is what leads to the average predictor.
611
00:35:36.971 --> 00:35:39.304
<v SPEAKER_01> You know, generic AI sort of slop design.
612
00:35:40.353 --> 00:35:42.255
<v SPEAKER_01>First of all, is that true? Does that resonate?
613
00:35:42.275 --> 00:35:45.947
<v SPEAKER_01>That's why most AI design is bad because it's the next token predictor.
614
00:35:45.997 --> 00:35:50.390
<v SPEAKER_01>And is there a solution to that problem where it's like, okay, think totally different?
615
00:35:50.440 --> 00:35:51.440
<v SPEAKER_01>It does resonate.
616
00:35:52.422 --> 00:35:56.204
<v SPEAKER_00>And this is where when we train the model,
617
00:35:56.424 --> 00:36:02.805
<v SPEAKER_00>we have to train it for both modes in the sort of vanilla or default mode,
618
00:36:03.166 --> 00:36:05.666
<v SPEAKER_00>you can produce something vanilla or default.
619
00:36:05.948 --> 00:36:10.952
<v SPEAKER_00>And when the prompt is saying, hey, do something that is never seen before,
620
00:36:11.853 --> 00:36:16.550
<v SPEAKER_00>you should be able to reach in and do the thing that you've never done before.
621
00:36:17.211 --> 00:36:23.035
<v SPEAKER_00>And we want that, you know, really high ceiling.
622
00:36:23.495 --> 00:36:25.256
<v SPEAKER_00>Yeah, the creative.
623
00:36:25.457 --> 00:36:26.007
<v SPEAKER_01>Yes.
624
00:36:26.057 --> 00:36:29.419
<v SPEAKER_00>Which is also, you know, it comes back to the,
625
00:36:29.539 --> 00:36:35.884
<v SPEAKER_00>we shouldn't be overtraining on one style too much or on a set of styles
626
00:36:36.484 --> 00:36:39.867
<v SPEAKER_00>or designs too much because then you are creating that.
627
00:36:39.907 --> 00:36:42.130
<v SPEAKER_00>That's the average of what you would produce.
628
00:36:42.180 --> 00:36:46.401
<v SPEAKER_01> Okay, so you're bullish that AI will be a very creative, novel designer.
629
00:36:46.661 --> 00:36:53.123
<v SPEAKER_00>No, I think it is possible.
630
00:36:54.204 --> 00:37:01.146
<v SPEAKER_00>I still think creativity and diversity with these AI models is an open problem
631
00:37:01.186 --> 00:37:02.786
<v SPEAKER_00>that we need to solve more.
632
00:37:03.457 --> 00:37:06.199
<v SPEAKER_01> Okay, let's come back to the naming convention just to cover this briefly.
633
00:37:06.239 --> 00:37:07.309
<v SPEAKER_01>What is the strategy here?
634
00:37:07.359 --> 00:37:10.471
<v SPEAKER_01>Is the idea that every element will be covered eventually?
635
00:37:10.521 --> 00:37:13.623
<v SPEAKER_01>Is it based on a number of electrons and the stronger the model,
636
00:37:13.643 --> 00:37:16.254
<v SPEAKER_01>what's the philosophy of the naming convention?
637
00:37:16.444 --> 00:37:22.408
<v SPEAKER_00>Every time we have a new pre-trained generation, in post-training,
638
00:37:22.428 --> 00:37:28.651
<v SPEAKER_00>we like to think about what is the series that we can use to track all of the runs
639
00:37:28.691 --> 00:37:29.691
<v SPEAKER_00>that we do?
640
00:37:29.852 --> 00:37:31.852
<v SPEAKER_00>And this time we ended up picking...
641
00:37:32.448 --> 00:37:33.999
<v SPEAKER_01> Element Names has the series.
642
00:37:34.049 --> 00:37:35.630
<v SPEAKER_01>Yeah, it's like naming conference rooms.
643
00:37:35.650 --> 00:37:37.871
<v SPEAKER_01>You got to find some shtick.
644
00:37:37.891 --> 00:37:42.614
<v SPEAKER_00>And somehow, you know, people actually resonated with the models.
645
00:37:42.634 --> 00:37:46.256
<v SPEAKER_00>Like, yeah, I like Argonne and I like Carbon and I like Neon.
646
00:37:46.716 --> 00:37:48.147
<v SPEAKER_00>We thought we should externalize that.
647
00:37:48.197 --> 00:37:50.439
<v SPEAKER_00>And that's basically the story.
648
00:37:50.459 --> 00:37:54.515
<v SPEAKER_01> There's nothing Okay, but is there like a method to the madness of this,
649
00:37:54.579 --> 00:37:56.746
<v SPEAKER_01>you'll know that it's the best by what?
650
00:37:57.000 --> 00:38:00.022
<v SPEAKER_01>Or is it just sequential and we'll just go through all the elements and that's what it is.
651
00:38:00.042 --> 00:38:01.112
<v SPEAKER_01>Yeah, we'll just go through.
652
00:38:01.162 --> 00:38:03.329
<v SPEAKER_00>Okay. We'll try to explain to you what.
653
00:38:03.643 --> 00:38:07.365
<v SPEAKER_01>Okay, got it. So it's not like a haiku, sonnet, opus sort of thing.
654
00:38:08.105 --> 00:38:10.306
<v SPEAKER_01>It's just like, here's the new model, here's what it's called,
655
00:38:10.346 --> 00:38:12.117
<v SPEAKER_01>and here's what it's good at, and we'll tell you.
656
00:38:12.167 --> 00:38:12.930
<v SPEAKER_00>Yep.
657
00:38:12.980 --> 00:38:14.036
<v SPEAKER_01> Okay, that's easy.
658
00:38:14.561 --> 00:38:18.132
<v SPEAKER_01>Okay, so it's not like you can decode something from the name. Okay, got it.
659
00:38:18.182 --> 00:38:23.463
<v SPEAKER_01>And eventually it'll go through all the elements in theory if you, unless you switch.
660
00:38:23.483 --> 00:38:24.113
<v SPEAKER_01>Eventually, yes.
661
00:38:24.163 --> 00:38:25.163
<v SPEAKER_00>Okay, cool.
662
00:38:25.284 --> 00:38:27.714
<v SPEAKER_00>Well, all we'll change is it to a different series.
663
00:38:27.764 --> 00:38:29.035
<v SPEAKER_01>Yeah, yeah, yeah. Okay, got it.
664
00:38:29.085 --> 00:38:30.865
<v SPEAKER_01>So, you know, there's Krypton people are talking about.
665
00:38:30.905 --> 00:38:34.746
<v SPEAKER_01>So that's like a very, I don't, I know you can't talk about stuff that's coming,
666
00:38:34.786 --> 00:38:36.257
<v SPEAKER_01>but that's like a very cool thing.
667
00:38:36.307 --> 00:38:37.307
<v SPEAKER_00>Yeah.
668
00:38:38.277 --> 00:38:40.719
<v SPEAKER_01> This season's supporting sponsor is DX.
669
00:38:41.239 --> 00:38:44.481
<v SPEAKER_01>Now that everybody at your company is finally using AI,
670
00:38:44.921 --> 00:38:48.964
<v SPEAKER_01>the question that engineering leaders face is no longer are we using AI,
671
00:38:49.324 --> 00:38:50.505
<v SPEAKER_01>but is it paying off?
672
00:38:51.046 --> 00:38:54.768
<v SPEAKER_01>With DX, you can measure and benchmark the impact of AI adoption
673
00:38:55.088 --> 00:38:57.250
<v SPEAKER_01>across your full product lifecycle.
674
00:38:57.670 --> 00:39:02.223
<v SPEAKER_01> DX shows you where AI is helping developers and where it's creating new bottlenecks.
675
00:39:02.273 --> 00:39:06.436
<v SPEAKER_01>You can also use it to evaluate AI vendors, monitor costs and licenses,
676
00:39:06.816 --> 00:39:09.298
<v SPEAKER_01>and see exactly what's limiting your agents.
677
00:39:09.958 --> 00:39:14.321
<v SPEAKER_01>That's why hundreds of enterprises, including Snowflake, Sony, and BNY,
678
00:39:14.762 --> 00:39:19.125
<v SPEAKER_01>use the DX platform to measure AI's impact on developer productivity.
679
00:39:19.505 --> 00:39:24.768
<v SPEAKER_01>Visit getdx.com slash Lenny to get a demo of DX.
680
00:39:25.109 --> 00:39:26.720
<v SPEAKER_01>That's getdx.com slash Lenny.
681
00:39:27.255 --> 00:39:28.255
<v SPEAKER_00> Lenny.
682
00:39:28.797 --> 00:39:32.331
<v SPEAKER_01>So when we booked this chat, I asked folks on Twitter what to ask you.
683
00:39:32.381 --> 00:39:35.048
<v SPEAKER_01>There was a lot of interest in asking you stuff.
684
00:39:35.605 --> 00:39:39.649
<v SPEAKER_01>Signal of Twitter fame also had a really good question that I think is on the minds
685
00:39:39.689 --> 00:39:40.745
<v SPEAKER_01>of a lot of people.
686
00:39:40.971 --> 00:39:43.684
<v SPEAKER_01>His question was, since the models are now very good,
687
00:39:43.734 --> 00:39:47.328
<v SPEAKER_01>what do you think Google needs to get right in the next stage to compete
688
00:39:47.378 --> 00:39:48.378
<v SPEAKER_01>and succeed?
689
00:39:49.007 --> 00:39:54.830
<v SPEAKER_00>We've always been good at our products and how well distributed our products are
690
00:39:55.390 --> 00:39:57.682
<v SPEAKER_00>and really exposing the loop of, you know,
691
00:39:57.732 --> 00:40:02.294
<v SPEAKER_00>taking the model in conjunction with the product and making them really useful
692
00:40:02.314 --> 00:40:09.298
<v SPEAKER_00>for our users is what we have done well and we need to do more of and better.
693
00:40:10.238 --> 00:40:16.134
<v SPEAKER_00>There's Gemini App, Antigravity, As a post-training team,
694
00:40:16.214 --> 00:40:18.016
<v SPEAKER_00>we work very closely with these products.
695
00:40:18.036 --> 00:40:20.288
<v SPEAKER_00>We experience these models in these products,
696
00:40:20.338 --> 00:40:21.840
<v SPEAKER_00>and we're finding all
697
00:40:21.880 --> 00:40:28.046
<v SPEAKER_00>of these model product friction at the intersection of model
698
00:40:28.106 --> 00:40:31.930
<v SPEAKER_00>and product, and we are very rapidly getting rid of them.
699
00:40:32.372 --> 00:40:33.072
<v SPEAKER_01> Got it.
700
00:40:33.092 --> 00:40:38.795
<v SPEAKER_01> So there is a clear awareness internally that it's difficult to use the models and the product.
701
00:40:38.855 --> 00:40:41.836
<v SPEAKER_01>And it's kind of, like, I think there's also confusion of which to use when.
702
00:40:41.856 --> 00:40:45.968
<v SPEAKER_01>There's also AI Studio, just like which one's which, and people are downloading.
703
00:40:46.018 --> 00:40:48.639
<v SPEAKER_01>Like, it's a huge growth driver for anti-gravity these days.
704
00:40:48.679 --> 00:40:50.229
<v SPEAKER_01>Everyone's like, it's the best way to use neon.
705
00:40:50.279 --> 00:40:56.242
<v SPEAKER_00>Yes, exactly. Anti-gravity is the surface of choice for coding and agentic tasks.
706
00:40:56.362 --> 00:40:58.543
<v SPEAKER_00>And, you know, we're rapidly,
707
00:40:58.643 --> 00:41:01.334
<v SPEAKER_00>Varun and team are fully committed to rapidly improving it
708
00:41:01.384 --> 00:41:06.379
<v SPEAKER_00>and We've been working very closely with Varun's team on, you know,
709
00:41:06.399 --> 00:41:10.107
<v SPEAKER_00>making modeling changes that sort the product and vice versa.
710
00:41:10.588 --> 00:41:14.031
<v SPEAKER_01>Got it. Cool. So yeah, this has been a constant criticism of Google.
711
00:41:14.051 --> 00:41:15.272
<v SPEAKER_01>They have so many awesome stuff.
712
00:41:15.312 --> 00:41:17.484
<v SPEAKER_01>It's just hard to like, where do you go to find it?
713
00:41:17.534 --> 00:41:19.956
<v SPEAKER_01>You have to log in a hundred times. It doesn't work. Workspace.
714
00:41:19.976 --> 00:41:21.428
<v SPEAKER_01>There's all these friction points.
715
00:41:21.478 --> 00:41:23.479
<v SPEAKER_01>And I know Logan's on top of this stuff.
716
00:41:23.519 --> 00:41:24.852
<v SPEAKER_01>Tulsi's been on the pod.
717
00:41:24.981 --> 00:41:27.413
<v SPEAKER_01>Logan's been on the pod too back when he was at OpenAI.
718
00:41:27.463 --> 00:41:30.836
<v SPEAKER_01>So a lot of smart people are working on it. This is what I'm hearing. Yeah. Yeah.
719
00:41:30.886 --> 00:41:32.067
<v SPEAKER_01>Okay. Okay. Great.
720
00:41:33.087 --> 00:41:37.476
<v SPEAKER_01> Something else that you talk about is open weight versus closed weight models.
721
00:41:37.749 --> 00:41:41.510
<v SPEAKER_01>And you said somewhere that the gap between open
722
00:41:41.550 --> 00:41:44.721
<v SPEAKER_01>and closed weight models is actually the largest it's ever been.
723
00:41:44.771 --> 00:41:45.771
<v SPEAKER_01>Talk about that.
724
00:41:45.892 --> 00:41:47.142
<v SPEAKER_01>Just why do you think that's the case?
725
00:41:47.192 --> 00:41:48.525
<v SPEAKER_01>And is this good or bad?
726
00:41:49.173 --> 00:41:50.633
<v SPEAKER_00>The statement is true, right?
727
00:41:50.653 --> 00:41:55.675
<v SPEAKER_00>Like we haven't had, you know, in the middle of the year,
728
00:41:55.715 --> 00:42:00.837
<v SPEAKER_00>we had the series of open model launches that were really catching up and close
729
00:42:00.877 --> 00:42:01.877
<v SPEAKER_00>to the frontier.
730
00:42:02.393 --> 00:42:06.116
<v SPEAKER_00> Right now, it looks like the gap is the largest that it's been.
731
00:42:06.982 --> 00:42:12.922
<v SPEAKER_00>And I don't know what, you know, causes this or what has caused this.
732
00:42:13.943 --> 00:42:16.786
<v SPEAKER_00>But I do think the open weights model will...
733
00:42:18.131 --> 00:42:19.832
<v SPEAKER_00> continue to catch up.
734
00:42:19.932 --> 00:42:23.374
<v SPEAKER_00>There will be a next set of series
735
00:42:23.434 --> 00:42:27.556
<v SPEAKER_00>of launches or updates that will push them
736
00:42:28.196 --> 00:42:29.717
<v SPEAKER_00>to be higher quality.
737
00:42:30.397 --> 00:42:33.949
<v SPEAKER_00>I don't know if the gap is going to close even more to what it was
738
00:42:33.999 --> 00:42:40.202
<v SPEAKER_00>before or be wider, but I still do think that there is an honest place
739
00:42:40.302 --> 00:42:44.264
<v SPEAKER_00>for good open-weights models because they're genuinely useful,
740
00:42:44.284 --> 00:42:50.624
<v SPEAKER_00>which is why we're doing Jemma at Google, too, were committed to JAMA and, you know,
741
00:42:50.644 --> 00:42:53.088
<v SPEAKER_00>we want to contribute back to the community.
742
00:42:53.329 --> 00:42:56.075
<v SPEAKER_01>My fear with open... I know Anthropik's been talking about this a long time.
743
00:42:56.115 --> 00:43:00.777
<v SPEAKER_01> People give him a lot of criticism for for kind of pushing back on open source models.
744
00:43:00.817 --> 00:43:04.119
<v SPEAKER_01>But I always just think about, I think at the beginning of the AI race,
745
00:43:04.159 --> 00:43:08.412
<v SPEAKER_01>everyone was just like, imagine super intelligence being available to anyone.
746
00:43:08.462 --> 00:43:13.426
<v SPEAKER_01>And now that we see all the dangers of AI breaking all the things,
747
00:43:14.326 --> 00:43:18.269
<v SPEAKER_01>I see a reason why we may don't want the most sophisticated models out there
748
00:43:18.309 --> 00:43:21.912
<v SPEAKER_01>for anyone to download and remove all the restrictions and do whatever they want
749
00:43:21.932 --> 00:43:22.582
<v SPEAKER_01>with it.
750
00:43:22.632 --> 00:43:23.613
<v SPEAKER_00> You're raising an important point,
751
00:43:23.633 --> 00:43:27.904
<v SPEAKER_00>but it's also where the open source community needs to come together and agree
752
00:43:27.954 --> 00:43:31.916
<v SPEAKER_00>on standards for mitigations, right?
753
00:43:31.936 --> 00:43:35.217
<v SPEAKER_00>Like we have to tackle that head on.
754
00:43:35.698 --> 00:43:38.959
<v SPEAKER_00>You just cannot have it bare metal available.
755
00:43:40.520 --> 00:43:41.845
<v SPEAKER_01>Do what you want with it.
756
00:43:41.895 --> 00:43:43.236
<v SPEAKER_01>Okay, so that's a solvable problem,
757
00:43:43.276 --> 00:43:46.943
<v SPEAKER_01>a super intelligence open source with some controls over it. Okay.
758
00:43:47.277 --> 00:43:50.419
<v SPEAKER_01>So speaking of safety and all that stuff,
759
00:43:50.479 --> 00:43:53.979
<v SPEAKER_01>you work very closely with the alignment team, the safety team.
760
00:43:54.820 --> 00:43:59.402
<v SPEAKER_01>Obviously, there's a lot of concern these days about what AI is capable of,
761
00:43:59.442 --> 00:44:01.143
<v SPEAKER_01>the dangers it poses to the world.
762
00:44:01.163 --> 00:44:05.665
<v SPEAKER_01>There's just like increasing fear of AI's ability to do harm in the world.
763
00:44:07.045 --> 00:44:10.712
<v SPEAKER_01>As someone that's been working on and close to the alignment work,
764
00:44:11.381 --> 00:44:13.842
<v SPEAKER_01>uh on ai what's kind of the current state
765
00:44:14.142 --> 00:44:19.103
<v SPEAKER_01>of alignment is this like what's happening there is this feeling solvable do we feel
766
00:44:19.123 --> 00:44:23.565
<v SPEAKER_01>like we'll get to a place of okay we feel good ai will not do harm to us is how big
767
00:44:23.605 --> 00:44:26.105
<v SPEAKER_01>of an open question does it continue to be what's kind of the state of the arc
768
00:44:26.146 --> 00:44:27.146
<v SPEAKER_01> in ai alignment
769
00:44:27.766 --> 00:44:31.707
<v SPEAKER_00> you know we work very closely with anka who's our alignment lead um
770
00:44:31.867 --> 00:44:36.614
<v SPEAKER_00>and her team uh and uh A lot of what we do
771
00:44:36.714 --> 00:44:40.297
<v SPEAKER_00>in the model building process really takes into account what
772
00:44:40.337 --> 00:44:44.320
<v SPEAKER_00>the alignment objectives that we have set out for ourselves.
773
00:44:44.380 --> 00:44:47.262
<v SPEAKER_00>We want to do no harm.
774
00:44:48.682 --> 00:44:51.423
<v SPEAKER_00> We want to not refuse unnecessarily.
775
00:44:51.924 --> 00:44:55.006
<v SPEAKER_00>We have multiple of these alignment objectives.
776
00:44:55.046 --> 00:44:56.737
<v SPEAKER_00>When it comes to agentic tasks,
777
00:44:56.787 --> 00:45:01.490
<v SPEAKER_00>we don't want to take destructive action on behalf of the user without, you know,
778
00:45:01.550 --> 00:45:05.923
<v SPEAKER_00>contacting them. Go delete all of your files or whatever, like irreversible things.
779
00:45:05.973 --> 00:45:09.705
<v SPEAKER_00>We have all of these goals set out every time we're building the model.
780
00:45:09.755 --> 00:45:15.339
<v SPEAKER_00>And when it comes to, you know, as models become more powerful, it is a hard problem.
781
00:45:15.959 --> 00:45:18.631
<v SPEAKER_00>And we have to commit to it we have
782
00:45:18.671 --> 00:45:24.333
<v SPEAKER_00>to I have no doubt that we will be able to solve
783
00:45:24.373 --> 00:45:29.695
<v SPEAKER_00>the alignment problem the way I rationalize that is if you have
784
00:45:29.715 --> 00:45:33.116
<v SPEAKER_00>a highly capable model you could use
785
00:45:33.176 --> 00:45:36.997
<v SPEAKER_00>the same capability to monitor and align
786
00:45:38.637 --> 00:45:41.483
<v SPEAKER_00>and you know I think we will figure it out Yeah,
787
00:45:41.503 --> 00:45:44.096
<v SPEAKER_00>it's an interesting thing that's happening right now.
788
00:45:44.146 --> 00:45:47.035
<v SPEAKER_01>Semi-Analysis wrote this in their recent newsletter.
789
00:45:47.169 --> 00:45:49.831
<v SPEAKER_01>AI has created all this cybersecurity danger,
790
00:45:49.851 --> 00:45:53.407
<v SPEAKER_01>and now you have to use AI to protect yourself from all this AI.
791
00:45:53.475 --> 00:45:57.329
<v SPEAKER_01>So it's kind of this created disease, and then, oh, we've also got the cure for you,
792
00:45:57.379 --> 00:45:58.620
<v SPEAKER_01>which I know is not intentional,
793
00:45:58.640 --> 00:46:03.004
<v SPEAKER_01>but it's going to help these companies revenue-wise,
794
00:46:03.024 --> 00:46:04.455
<v SPEAKER_01>but it's just the way things have played out.
795
00:46:04.505 --> 00:46:05.356
<v SPEAKER_00> What a world.
796
00:46:05.406 --> 00:46:06.406
<v SPEAKER_01>Yes.
797
00:46:06.628 --> 00:46:08.650
<v SPEAKER_01>Also, interestingly, I don't think we've ever heard
798
00:46:08.690 --> 00:46:14.114
<v SPEAKER_01>of Google models breaking stuff like hacking into systems.
799
00:46:14.174 --> 00:46:15.765
<v SPEAKER_01>It's like it's always felt like this,
800
00:46:15.815 --> 00:46:20.879
<v SPEAKER_01>like like the reason Google is behind is because they have so much focus on safety
801
00:46:21.580 --> 00:46:22.761
<v SPEAKER_01>and security and privacy.
802
00:46:22.781 --> 00:46:27.104
<v SPEAKER_01>And now it's you guys got it all very safe models and the top model
803
00:46:27.144 --> 00:46:28.205
<v SPEAKER_01>that everyone's obsessing about.
804
00:46:28.225 --> 00:46:33.263
<v SPEAKER_00>I mean, one thing that people don't realize about that specific example
805
00:46:33.303 --> 00:46:37.691
<v SPEAKER_00>that you mentioned is Google also has the best infrastructure that has thought
806
00:46:37.731 --> 00:46:41.742
<v SPEAKER_00>about sandboxing and protections
807
00:46:41.842 --> 00:46:45.386
<v SPEAKER_00>from the ground up so models are not escaping out
808
00:46:45.426 --> 00:46:49.270
<v SPEAKER_00>of sandboxes because the sandboxes are very well designed and you know
809
00:46:49.310 --> 00:46:54.235
<v SPEAKER_00>the infrastructure is world-class right like that's one of the biggest trends
810
00:46:54.315 --> 00:46:59.980
<v SPEAKER_00>of google is world-class infrastructure world-class infra engineers and systems
811
00:47:00.020 --> 00:47:01.902
<v SPEAKER_00> that are built for scale it's not your
812
00:47:01.922 --> 00:47:04.645
<v SPEAKER_01> first rodeo? That's a really good point.
813
00:47:04.826 --> 00:47:07.032
<v SPEAKER_01>You know, like all these labs are doing this for the first time.
814
00:47:07.052 --> 00:47:11.496
<v SPEAKER_01>They haven't been around like like anthropics, like a small number of years old.
815
00:47:11.577 --> 00:47:14.159
<v SPEAKER_01>And Google is, I don't know, decades old.
816
00:47:14.199 --> 00:47:15.620
<v SPEAKER_01>How many decades is Google at this point?
817
00:47:15.640 --> 00:47:16.696
<v SPEAKER_00> The past 25 years.
818
00:47:16.841 --> 00:47:18.342
<v SPEAKER_01>25 years. So that's such a good point.
819
00:47:18.362 --> 00:47:19.362
<v SPEAKER_01>No, it's 1998.
820
00:47:20.523 --> 00:47:22.804
<v SPEAKER_01>98, so 28 years. Wow.
821
00:47:23.225 --> 00:47:25.366
<v SPEAKER_01>So it's such a good point that it's not necessarily
822
00:47:25.406 --> 00:47:28.568
<v SPEAKER_01>the models are necessarily trained different ways.
823
00:47:28.588 --> 00:47:32.571
<v SPEAKER_01>It's like there's just a lot of expertise and infrastructure built to keep them
824
00:47:32.611 --> 00:47:35.000
<v SPEAKER_01>from hacking the hugging face, for example.
825
00:47:35.093 --> 00:47:39.395
<v SPEAKER_01>I remember this hilarious meme when Google was way behind of like...
826
00:47:40.996 --> 00:47:44.718
<v SPEAKER_01> this like someone poking like Gemini, hey, go hack into something.
827
00:47:45.199 --> 00:47:46.199
<v SPEAKER_01>Yeah.
828
00:47:46.479 --> 00:47:50.221
<v SPEAKER_00>What was it called? It was Felony Bench.
829
00:47:50.862 --> 00:47:52.302
<v SPEAKER_00>We were zero on Felony Bench.
830
00:47:52.322 --> 00:47:53.503
<v SPEAKER_00>Yeah, that was the benchmark.
831
00:47:53.543 --> 00:47:59.386
<v SPEAKER_00>Like, okay, Uber I do, I don't know, Anthropic One and Google Zero.
832
00:47:59.626 --> 00:48:02.182
<v SPEAKER_00>I think the Infra is a definite element to it.
833
00:48:02.988 --> 00:48:03.798
<v SPEAKER_01>So interesting.
834
00:48:03.848 --> 00:48:04.559
<v SPEAKER_00>Yeah.
835
00:48:04.609 --> 00:48:06.550
<v SPEAKER_01>The other, I don't know, I don't know how much you can talk about this,
836
00:48:06.570 --> 00:48:09.880
<v SPEAKER_01>but it feels like we're getting to this place now where models will not be allowed
837
00:48:09.930 --> 00:48:13.822
<v SPEAKER_01>to be released as often because there's a lot more scrutiny on what they're capable
838
00:48:13.872 --> 00:48:15.613
<v SPEAKER_01>of. There's all this talk of anthropic opinion.
839
00:48:15.633 --> 00:48:18.077
<v SPEAKER_01>I have these models that are just too risky.
840
00:48:18.554 --> 00:48:21.295
<v SPEAKER_01>Is that something like that must be frustrating as someone that's like, oh,
841
00:48:21.315 --> 00:48:23.296
<v SPEAKER_01>I got such an amazing model. We got to get this out there.
842
00:48:23.316 --> 00:48:24.566
<v SPEAKER_01>What are you seeing there?
843
00:48:24.616 --> 00:48:30.059
<v SPEAKER_00>No, I think we have to be very intentional about putting these models out
844
00:48:30.219 --> 00:48:33.820
<v SPEAKER_00>and we have to intentionally think about what's the standard that we have
845
00:48:33.860 --> 00:48:36.181
<v SPEAKER_00>to set ourselves to release.
846
00:48:36.481 --> 00:48:43.027
<v SPEAKER_00>And, you know, at Google and at GDM, we are trying to set our own standard of, hey,
847
00:48:43.047 --> 00:48:47.348
<v SPEAKER_00>this is what we believe is our threshold for launching versus not.
848
00:48:47.428 --> 00:48:50.348
<v SPEAKER_00>And we will, you know, we abide by that.
849
00:48:50.508 --> 00:48:54.489
<v SPEAKER_00>So, and at the end of the day, you know, for me,
850
00:48:55.369 --> 00:48:59.591
<v SPEAKER_00>it's not frustrating if the model is not launched because we agreed to that,
851
00:49:00.530 --> 00:49:04.731
<v SPEAKER_00>you know, that threshold of utility and launch bar.
852
00:49:04.811 --> 00:49:07.452
<v SPEAKER_00>And if we don't meet the bar, we don't meet the bar.
853
00:49:07.502 --> 00:49:09.944
<v SPEAKER_01>Got it. So essentially you have internal evals,
854
00:49:09.964 --> 00:49:14.353
<v SPEAKER_01>benchmarks that you need to pass for it to feel secure, safe, ready for people.
855
00:49:14.467 --> 00:49:16.523
<v SPEAKER_01>Okay, a few things along these lines.
856
00:49:17.549 --> 00:49:21.421
<v SPEAKER_01>RSI, recursive self-improvement, something very top of mind for a lot of people.
857
00:49:21.471 --> 00:49:25.974
<v SPEAKER_01>Maybe one of the things people most fear when AI can just improve itself
858
00:49:26.114 --> 00:49:28.195
<v SPEAKER_01>and then accelerate and go nuts.
859
00:49:28.676 --> 00:49:30.957
<v SPEAKER_01>What's the current state of RSI Google?
860
00:49:31.938 --> 00:49:33.239
<v SPEAKER_01>We are using models...
861
00:49:34.268 --> 00:49:39.753
<v SPEAKER_00> more than ever at Google, to do things that we have never done before.
862
00:49:39.773 --> 00:49:41.595
<v SPEAKER_00>So that statement is just true.
863
00:49:42.296 --> 00:49:47.521
<v SPEAKER_00>A lot of work that we do is really
864
00:49:47.761 --> 00:49:52.157
<v SPEAKER_00>in conjunction with the human experts on the team
865
00:49:52.297 --> 00:49:58.799
<v SPEAKER_00>and models and trying to figure out what the best way for us it is to build models.
866
00:49:58.819 --> 00:50:02.708
<v SPEAKER_00>The best way for us is to think about evaluation, to think about data,
867
00:50:02.780 --> 00:50:06.101
<v SPEAKER_00>different aspects of post trading.
868
00:50:06.222 --> 00:50:10.323
<v SPEAKER_00>We're trying to use models to increase our productivity.
869
00:50:10.943 --> 00:50:12.104
<v SPEAKER_00> To supercharge us.
870
00:50:13.145 --> 00:50:18.710
<v SPEAKER_00>And I think that is, you know, RSI already in my book is, you know,
871
00:50:18.770 --> 00:50:21.673
<v SPEAKER_00>we are improving because we're able to move faster.
872
00:50:22.614 --> 00:50:27.979
<v SPEAKER_00>And we are improving because we're able to have diversity of opinion
873
00:50:29.040 --> 00:50:32.643
<v SPEAKER_00>between our humans and our models.
874
00:50:33.836 --> 00:50:35.417
<v SPEAKER_01> Explain what RSI even is for people.
875
00:50:35.457 --> 00:50:37.217
<v SPEAKER_01>Like the way I think about it, basically you're a researcher,
876
00:50:37.237 --> 00:50:40.698
<v SPEAKER_01>you have a team of researchers, their job, improve the model, try stuff,
877
00:50:40.738 --> 00:50:45.040
<v SPEAKER_01>experiment with different data sets, different trading strategies, algorithms,
878
00:50:45.080 --> 00:50:45.830
<v SPEAKER_01>and things like that.
879
00:50:45.880 --> 00:50:49.901
<v SPEAKER_01>An idea is AI will suggest those things, try these experiments on the zone.
880
00:50:49.921 --> 00:50:52.408
<v SPEAKER_01>Is that kind of the way I understand what RSI is?
881
00:50:52.458 --> 00:50:57.080
<v SPEAKER_00> Yeah, I think that's roughly a good definition.
882
00:50:57.840 --> 00:51:00.791
<v SPEAKER_00>We have lots of ways in which we could improve the model.
883
00:51:00.841 --> 00:51:05.443
<v SPEAKER_00>Now you could sequentially try all of those ways, experiment with them,
884
00:51:05.683 --> 00:51:10.845
<v SPEAKER_00>and grade each experiment on whether it passed or failed, and then learn from that,
885
00:51:10.925 --> 00:51:12.647
<v SPEAKER_00>and then do another experiment.
886
00:51:12.885 --> 00:51:15.025
<v SPEAKER_00>Or you could, in parallel, um
887
00:51:15.125 --> 00:51:19.810
<v SPEAKER_00>because the agents are available explore multiple have your agents explore this come
888
00:51:19.850 --> 00:51:23.453
<v SPEAKER_00>back to you quickly with these other that's one concrete example
889
00:51:23.533 --> 00:51:26.276
<v SPEAKER_00> of you know agents improving your flow
890
00:51:27.337 --> 00:51:29.108
<v SPEAKER_01> so in the case of design that we talked
891
00:51:29.158 --> 00:51:30.940
<v SPEAKER_01>about in this case it would be like okay
892
00:51:30.960 --> 00:51:35.544
<v SPEAKER_01>the agent would uh recruit designers uh have them work this thing right it would
893
00:51:35.584 --> 00:51:39.127
<v SPEAKER_01>like do the thing you described give them prompts right is that the idea of rsi
894
00:51:39.147 --> 00:51:41.891
<v SPEAKER_01>at its extreme In the extreme, yes.
895
00:51:42.211 --> 00:51:44.373
<v SPEAKER_01>In the extreme. And it shows how hard that would be.
896
00:51:44.393 --> 00:51:48.177
<v SPEAKER_01>Because it feels like a lot of the cutting edge now is stuff that is hard for it
897
00:51:48.197 --> 00:51:49.678
<v SPEAKER_01>to do just purely in software.
898
00:51:49.698 --> 00:51:51.369
<v SPEAKER_01>I don't know if that's true. Yep.
899
00:51:51.419 --> 00:51:52.150
<v SPEAKER_00>Yep.
900
00:51:52.200 --> 00:51:53.922
<v SPEAKER_01>Okay. Sweet.
901
00:51:54.242 --> 00:51:55.823
<v SPEAKER_01>AGI, timelines.
902
00:51:57.205 --> 00:51:58.886
<v SPEAKER_01>What does it mean to you, AGI? I don't know.
903
00:51:58.906 --> 00:52:03.333
<v SPEAKER_01>How do you think about when we reach some milestone of AGI, whatever that means to you?
904
00:52:03.383 --> 00:52:06.005
<v SPEAKER_00> Yeah, this is a very personal thing.
905
00:52:06.065 --> 00:52:08.898
<v SPEAKER_00>Different people have different definitions of AGI.
906
00:52:09.848 --> 00:52:14.851
<v SPEAKER_00>I was looking on X and people are tweeting that Neon is AGI for them, right?
907
00:52:15.812 --> 00:52:17.573
<v SPEAKER_00>And it's extremely personal.
908
00:52:18.514 --> 00:52:23.499
<v SPEAKER_00> For some definition of What I thought would be AGI, we are at AGI today.
909
00:52:23.519 --> 00:52:28.763
<v SPEAKER_00>Like what I thought models, if they did, that would be AGI.
910
00:52:29.003 --> 00:52:32.985
<v SPEAKER_00>So now I have to change my definition of what AGI is.
911
00:52:33.886 --> 00:52:35.547
<v SPEAKER_00>And it's a moving goalpost.
912
00:52:37.148 --> 00:52:39.610
<v SPEAKER_00>But we're truly in an exponential.
913
00:52:39.710 --> 00:52:40.766
<v SPEAKER_00>That part is clear.
914
00:52:41.271 --> 00:52:43.553
<v SPEAKER_00>So we will improve rapidly.
915
00:52:43.693 --> 00:52:47.555
<v SPEAKER_00>And what we think as AGI, our definition of AGI is going to change.
916
00:52:47.615 --> 00:52:49.757
<v SPEAKER_00>And my definition has changed rapidly.
917
00:52:50.718 --> 00:52:52.619
<v SPEAKER_01>A lot. That's a big deal.
918
00:52:52.679 --> 00:52:56.991
<v SPEAKER_01>Just what you're saying here is we basically have reached what you thought would be
919
00:52:57.041 --> 00:53:00.002
<v SPEAKER_01>AGI, artificial general intelligence.
920
00:53:00.502 --> 00:53:04.434
<v SPEAKER_01>And now that we've reached it, there's like an element of, wow, we did that.
921
00:53:04.484 --> 00:53:10.647
<v SPEAKER_01> And then also, okay, maybe this isn't actually full AGI that I thought it might be.
922
00:53:10.667 --> 00:53:13.667
<v SPEAKER_00> You're like, oh, maybe my definition of AGI was weak.
923
00:53:15.209 --> 00:53:17.210
<v SPEAKER_01>What was it? Like, how did you think about it previously?
924
00:53:17.230 --> 00:53:19.531
<v SPEAKER_01>Was it like solve some very hard specific problem or?
925
00:53:19.571 --> 00:53:24.614
<v SPEAKER_01>I mean, do software engineering tasks and do it without any supervision. Right.
926
00:53:24.634 --> 00:53:26.675
<v SPEAKER_01>So easy now. Just like, why is that even hard?
927
00:53:26.695 --> 00:53:29.476
<v SPEAKER_01> Yes. Why do you think it was impossible? Think about a couple of years ago.
928
00:53:29.516 --> 00:53:30.597
<v SPEAKER_01>No, it's never going to happen.
929
00:53:30.637 --> 00:53:31.637
<v SPEAKER_00>Yeah.
930
00:53:31.927 --> 00:53:36.169
<v SPEAKER_01> Yeah, I remember Daria being like, AI will be writing all our code.
931
00:53:36.229 --> 00:53:38.851
<v SPEAKER_01>And I just remember, I so remember, impossible.
932
00:53:38.891 --> 00:53:41.572
<v SPEAKER_01>That's like the hardest thing for AI to do.
933
00:53:41.592 --> 00:53:45.384
<v SPEAKER_01>There's no way this is going to happen. Now, look at us now.
934
00:53:45.434 --> 00:53:47.235
<v SPEAKER_00>Coding solved, as people say.
935
00:53:47.975 --> 00:53:48.975
<v SPEAKER_00>Yeah.
936
00:53:49.256 --> 00:53:51.707
<v SPEAKER_01>So along those lines, something I love to ask people,
937
00:53:51.757 --> 00:53:55.146
<v SPEAKER_01>where do you think human brains will continue to be valuable,
938
00:53:55.379 --> 00:53:58.601
<v SPEAKER_01>most valuable over time as AI becomes smarter and smarter?
939
00:53:59.261 --> 00:54:03.222
<v SPEAKER_00>I think definitely the social elements matter
940
00:54:03.962 --> 00:54:07.005
<v SPEAKER_00>like you know even
941
00:54:07.045 --> 00:54:12.889
<v SPEAKER_00>in the new AI world successful people I think need
942
00:54:12.969 --> 00:54:15.971
<v SPEAKER_00>that combination of EQ and IQ
943
00:54:17.992 --> 00:54:23.236
<v SPEAKER_00>and I don't know I'm hypothesizing like you still need EQ to talk to your agents
944
00:54:23.336 --> 00:54:26.078
<v SPEAKER_00>and prompt them the right way So there is value.
945
00:54:26.819 --> 00:54:29.240
<v SPEAKER_00> So EQ, meaning just like how to communicate communication
946
00:54:29.280 --> 00:54:31.701
<v SPEAKER_01> skills, how to get stuff done.
947
00:54:31.761 --> 00:54:32.591
<v SPEAKER_00>Yeah.
948
00:54:32.641 --> 00:54:35.443
<v SPEAKER_01>Yeah. So along those lines, you have kids or?
949
00:54:35.483 --> 00:54:38.924
<v SPEAKER_01>Yeah, I have two boys, five and two. OK, awesome.
950
00:54:39.284 --> 00:54:44.687
<v SPEAKER_01>So a lens I find helpful in this kind of direction is to ask folks that are
951
00:54:44.827 --> 00:54:49.049
<v SPEAKER_01>at the cutting edge of what AI is capable of what you are encouraging your kids
952
00:54:49.089 --> 00:54:51.830
<v SPEAKER_01>to learn and where you're kind of pushing them to be successful
953
00:54:51.870 --> 00:54:54.037
<v SPEAKER_01>in this crazy future we're approaching.
954
00:54:54.476 --> 00:54:57.038
<v SPEAKER_00>Yeah, I've thought about this a bit because, you know,
955
00:54:57.058 --> 00:55:01.020
<v SPEAKER_00>my older ones in TK and my younger ones just two.
956
00:55:01.260 --> 00:55:06.703
<v SPEAKER_00>And I think, you know, the tried and tested values that I want them
957
00:55:06.763 --> 00:55:11.906
<v SPEAKER_00>to have is resilience, learning from failure.
958
00:55:12.767 --> 00:55:19.231
<v SPEAKER_00>And that I think personally for me was one of my things that have benefited me in life.
959
00:55:20.713 --> 00:55:26.046
<v SPEAKER_00> I think still what you want them to learn is you want to expose them to different environments.
960
00:55:27.122 --> 00:55:32.130
<v SPEAKER_00>You don't want to remove all of the friction in life still, right?
961
00:55:32.150 --> 00:55:36.053
<v SPEAKER_00>Like you want to expose them to some environments where there's friction you want
962
00:55:36.073 --> 00:55:40.815
<v SPEAKER_00>to expose them to you know I enjoy taking my kids uh back to india
963
00:55:40.895 --> 00:55:46.256
<v SPEAKER_00>where my parents are and I want them to experience that society and environment
964
00:55:46.536 --> 00:55:51.937
<v SPEAKER_00>and see different things and see different people and see different you know walks
965
00:55:52.018 --> 00:55:55.338
<v SPEAKER_00>of life that you don't see uh here uh
966
00:55:56.639 --> 00:55:59.579
<v SPEAKER_00>I genuinely think these these are you know more
967
00:55:59.619 --> 00:56:05.179
<v SPEAKER_00>important than ever is uh that sort of exposure to different environments,
968
00:56:05.279 --> 00:56:07.679
<v SPEAKER_00>learning to thrive in different environments,
969
00:56:07.719 --> 00:56:10.400
<v SPEAKER_00>and learning to come back after failure.
970
00:56:11.100 --> 00:56:15.132
<v SPEAKER_01> When do you think you'll get your five-year-old on AI, like talking to Gemini?
971
00:56:15.182 --> 00:56:19.723
<v SPEAKER_00>Okay, when we are on some car journeys,
972
00:56:20.517 --> 00:56:22.795
<v SPEAKER_00>We'll both talk to Gemini on Gemini Live.
973
00:56:24.160 --> 00:56:28.713
<v SPEAKER_00>And, you know, he would like to ask him, hey, what topic do you want to talk about?
974
00:56:28.763 --> 00:56:31.374
<v SPEAKER_00>And then he'll be like, oh, let's talk about X.
975
00:56:31.926 --> 00:56:35.298
<v SPEAKER_00>And then, you know, the other day you want to talk about planets.
976
00:56:35.348 --> 00:56:37.150
<v SPEAKER_00>And Gemini was like,
977
00:56:37.790 --> 00:56:43.254
<v SPEAKER_00>did you know that a day in Venus is longer than a year in Venus?
978
00:56:44.155 --> 00:56:47.933
<v SPEAKER_00> And then, you know, Jonah was like, oh, wow, like, how can that be?
979
00:56:48.536 --> 00:56:51.107
<v SPEAKER_00>And then you ask Gemini and it's like, oh, because, you know,
980
00:56:51.157 --> 00:56:54.935
<v SPEAKER_00>it takes longer to spin around itself than it can go around the sun.
981
00:56:55.958 --> 00:56:59.299
<v SPEAKER_00>And then what is still like hard for a five-year-old to understand.
982
00:56:59.319 --> 00:57:02.930
<v SPEAKER_00>And I told Gemini, hey, can you dumb it down for a five-year-old?
983
00:57:03.080 --> 00:57:06.040
<v SPEAKER_00>And then it said, oh, you know, it can spin around.
984
00:57:06.621 --> 00:57:09.621
<v SPEAKER_00>It's a fast runner, so it can run around the sun fast.
985
00:57:09.881 --> 00:57:11.714
<v SPEAKER_00>But it's a slow spinner, so he...
986
00:57:15.336 --> 00:57:16.669
<v SPEAKER_00> Yeah, it's interesting.
987
00:57:17.157 --> 00:57:20.698
<v SPEAKER_00>So many things that they can learn from this interaction.
988
00:57:20.758 --> 00:57:22.879
<v SPEAKER_00>It's a three-way sort of conversation.
989
00:57:23.219 --> 00:57:24.680
<v SPEAKER_00>He's stuck in the car seat in the back.
990
00:57:24.720 --> 00:57:27.201
<v SPEAKER_01>Just talk to it. Yeah, exactly.
991
00:57:27.361 --> 00:57:30.333
<v SPEAKER_01>Do you give it a system prompt to kind of put it in the right frame or is it just...
992
00:57:30.383 --> 00:57:33.544
<v SPEAKER_01> No, I have to prompt it saying, hey, you're talking to Jonah.
993
00:57:33.564 --> 00:57:34.675
<v SPEAKER_00>He's five years old.
994
00:57:34.785 --> 00:57:35.679
<v SPEAKER_01>Yeah.
995
00:57:35.729 --> 00:57:40.914
<v SPEAKER_01>I was at a parenting kind of circle thing once where we're talking about AI and parenting.
996
00:57:41.394 --> 00:57:44.577
<v SPEAKER_01>And someone had a really fun idea that you need to give your kids access
997
00:57:44.617 --> 00:57:48.561
<v SPEAKER_01>to the really early models so they can struggle a bit more and not have all
998
00:57:48.601 --> 00:57:51.683
<v SPEAKER_01>the best answers immediately and train themselves on that.
999
00:57:51.703 --> 00:57:52.703
<v SPEAKER_00>Interesting.
1000
00:57:52.764 --> 00:57:54.597
<v SPEAKER_01>Don't give them neon as the TLDR.
1001
00:57:55.126 --> 00:57:57.488
<v SPEAKER_01>Give them 3.0 or 1.0 or something.
1002
00:57:57.789 --> 00:57:58.199
<v SPEAKER_00>Yeah.
1003
00:57:58.249 --> 00:58:02.388
<v SPEAKER_01>And like run a local model, like a really slow local model. Yeah. Yeah. Okay.
1004
00:58:02.428 --> 00:58:05.749
<v SPEAKER_01>So what I'm hearing, resilience, different environments,
1005
00:58:06.229 --> 00:58:08.810
<v SPEAKER_01>and then you're basically like talk to AI.
1006
00:58:09.050 --> 00:58:12.571
<v SPEAKER_01>That's like, don't worry about that too much. Yeah.
1007
00:58:13.211 --> 00:58:16.773
<v SPEAKER_01>Is there a point where you'll wait until they're just like using it for homework
1008
00:58:16.813 --> 00:58:18.983
<v SPEAKER_01>and stuff like that? Have you thought through that stuff yet?
1009
00:58:19.033 --> 00:58:21.255
<v SPEAKER_00>No, not yet. I mean, he's not there yet.
1010
00:58:21.494 --> 00:58:22.164
<v SPEAKER_01>Yeah.
1011
00:58:22.214 --> 00:58:25.436
<v SPEAKER_00>I think I will have to reckon with it when it comes. Yeah.
1012
00:58:25.596 --> 00:58:26.887
<v SPEAKER_01> Yeah, because there's a lot of data now.
1013
00:58:26.937 --> 00:58:32.022
<v SPEAKER_01>Just like if you use AI too much, your brain starts to not actually caloric.
1014
00:58:32.062 --> 00:58:33.473
<v SPEAKER_01>What was someone called the caloric?
1015
00:58:33.523 --> 00:58:35.004
<v SPEAKER_01>We're trying to preserve calories.
1016
00:58:35.044 --> 00:58:37.646
<v SPEAKER_01>So why would we do it the hard way?
1017
00:58:37.667 --> 00:58:39.278
<v SPEAKER_01>Just have AI solve it for us.
1018
00:58:40.129 --> 00:58:41.907
<v SPEAKER_01>Okay, a few more questions here.
1019
00:58:42.188 --> 00:58:44.853
<v SPEAKER_01>What do you think is not being priced in,
1020
00:58:45.313 --> 00:58:48.424
<v SPEAKER_01>in terms of where things are going and what will change?
1021
00:58:48.576 --> 00:58:53.132
<v SPEAKER_01>Do you think people maybe aren't grasping yet or thinking enough about the future?
1022
00:58:54.317 --> 00:58:56.645
<v SPEAKER_00>I definitely think when a lot of the AI
1023
00:58:57.700 --> 00:59:01.883
<v SPEAKER_00>in the physical task barrier is solved,
1024
00:59:02.964 --> 00:59:04.605
<v SPEAKER_00>things will go much faster.
1025
00:59:04.705 --> 00:59:07.316
<v SPEAKER_00>And, you know, that's definitely not priced in.
1026
00:59:07.367 --> 00:59:09.923
<v SPEAKER_01> And is this robots or is this something else?
1027
00:59:10.469 --> 00:59:15.553
<v SPEAKER_00>Robots, you know, chip design or material design or running experiments in the lab.
1028
00:59:16.354 --> 00:59:18.786
<v SPEAKER_00>We're still in the sort of digital realm of, you know,
1029
00:59:18.836 --> 00:59:21.918
<v SPEAKER_00>using AI for knowledge work and using AI for homework.
1030
00:59:22.959 --> 00:59:23.892
<v SPEAKER_00>Yeah.
1031
00:59:23.942 --> 00:59:24.802
<v SPEAKER_01>And when you say go faster,
1032
00:59:24.822 --> 00:59:28.934
<v SPEAKER_01>basically AI will get even smarter once it can do chip design, once it can do...
1033
00:59:28.984 --> 00:59:32.526
<v SPEAKER_01>Yeah, things will move much faster than... Holy moly.
1034
00:59:34.347 --> 00:59:38.288
<v SPEAKER_01>I can't even comprehend what that looks like. Oh my God. Okay, got it.
1035
00:59:38.448 --> 00:59:42.250
<v SPEAKER_01>And then how close are we to that where AI can do really good chip design?
1036
00:59:42.270 --> 00:59:45.471
<v SPEAKER_00> Yeah, that is the prediction that I cannot make.
1037
00:59:45.491 --> 00:59:50.454
<v SPEAKER_00>Sometimes you think we're very far away and it's quite close.
1038
00:59:50.514 --> 00:59:53.792
<v SPEAKER_00>Sometimes you think you're quite close and then the last...
1039
00:59:53.934 --> 00:59:56.477
<v SPEAKER_00>X percent is the hardest to get through,
1040
00:59:56.497 --> 01:00:00.219
<v SPEAKER_00>but it's definitely the new paradigm that we need to think through.
1041
01:00:00.622 --> 01:00:04.347
<v SPEAKER_01>And this is AI designing better GPUs, basically, so that it can run more efficiently.
1042
01:00:04.367 --> 01:00:07.010
<v SPEAKER_01>TPUs for us. TPUs. I'm sorry.
1043
01:00:07.050 --> 01:00:08.050
<v SPEAKER_01>I'm so sorry.
1044
01:00:10.268 --> 01:00:11.979
<v SPEAKER_01>TPUs are killing it these days, by the way.
1045
01:00:12.029 --> 01:00:13.029
<v SPEAKER_01>Oh, my God.
1046
01:00:14.971 --> 01:00:18.971
<v SPEAKER_01>Yeah, you're like an eighth generation of TPUs now, something like that.
1047
01:00:19.133 --> 01:00:21.505
<v SPEAKER_01>I have Amin coming on the podcast, by the way.
1048
01:00:21.555 --> 01:00:23.026
<v SPEAKER_01>He runs a lot of that work.
1049
01:00:23.076 --> 01:00:24.187
<v SPEAKER_01>Yeah, Amin's coming.
1050
01:00:24.437 --> 01:00:25.957
<v SPEAKER_00>Yeah. Okay, cool.
1051
01:00:26.138 --> 01:00:29.049
<v SPEAKER_01>One more question here. Another from Twitter.
1052
01:00:29.099 --> 01:00:35.163
<v SPEAKER_01>So, Anish, who's been on the podcast, a16z partner, had this question about how you use swarms.
1053
01:00:35.617 --> 01:00:40.395
<v SPEAKER_01> Internally, which is kind of this trending thing of just using agent swarms to build.
1054
01:00:40.661 --> 01:00:45.217
<v SPEAKER_01>What can you share there about how you all work with swarms internally to operate?
1055
01:00:45.344 --> 01:00:50.588
<v SPEAKER_00>I think we have been using swarms internally for different kinds of tasks.
1056
01:00:51.109 --> 01:00:57.253
<v SPEAKER_00>Some mundane tasks like, hey, go and find all the bugs in this repo.
1057
01:00:57.593 --> 01:00:59.149
<v SPEAKER_00>Some more interesting tasks.
1058
01:01:00.055 --> 01:01:01.833
<v SPEAKER_00> But it's just nothing more than
1059
01:01:04.543 --> 01:01:10.569
<v SPEAKER_00> more general instantiation of multiple agents working together towards a shared objective.
1060
01:01:12.591 --> 01:01:16.114
<v SPEAKER_00>And you can do interesting things there.
1061
01:01:16.675 --> 01:01:21.259
<v SPEAKER_00>Each one can, you know, I can think of setting up my swarm where I have a chief
1062
01:01:21.299 --> 01:01:27.025
<v SPEAKER_00>of staff and, you know, a critique agent and a planner agent or whatever.
1063
01:01:27.615 --> 01:01:33.262
<v SPEAKER_00> Or I could just let the agents figure out what structure makes sense.
1064
01:01:33.482 --> 01:01:37.948
<v SPEAKER_00>So I think there are interesting things that we could do with swarms.
1065
01:01:38.689 --> 01:01:39.689
<v SPEAKER_01> All right, cool.
1066
01:01:40.791 --> 01:01:44.484
<v SPEAKER_01>I'm going to take us to Fail Corner as a closing segment of the podcast.
1067
01:01:44.534 --> 01:01:47.812
<v SPEAKER_01>So Fail Corner is where people like you come on the podcast
1068
01:01:47.877 --> 01:01:49.259
<v SPEAKER_01>and it's just like you're killing it.
1069
01:01:49.279 --> 01:01:50.320
<v SPEAKER_01>You're just on top of the world.
1070
01:01:50.360 --> 01:01:51.851
<v SPEAKER_01>Everything's going amazing.
1071
01:01:51.901 --> 01:01:54.353
<v SPEAKER_01>Look at this career trajectory you've been on.
1072
01:01:54.403 --> 01:01:57.514
<v SPEAKER_01>But it turns out that everyone in your shoes has failed.
1073
01:01:57.866 --> 01:01:59.678
<v SPEAKER_01>Things have not always worked out.
1074
01:01:59.728 --> 01:02:02.891
<v SPEAKER_01>What's a story of failure when something went wrong?
1075
01:02:03.111 --> 01:02:05.143
<v SPEAKER_01>And what did you learn from that experience?
1076
01:02:05.193 --> 01:02:07.703
<v SPEAKER_00>You know, there are many times in life when, you know,
1077
01:02:07.753 --> 01:02:11.454
<v SPEAKER_00>I've wanted something and I haven't gotten it.
1078
01:02:11.514 --> 01:02:15.415
<v SPEAKER_00>And one of the big things is like being a champ about it and not letting that,
1079
01:02:15.455 --> 01:02:16.733
<v SPEAKER_00>you know, get you down.
1080
01:02:17.535 --> 01:02:19.746
<v SPEAKER_00>The more recent ones, you know, when you were,
1081
01:02:19.796 --> 01:02:24.296
<v SPEAKER_00>I joined Google 11 years ago as an L3, which was the lowest level, right?
1082
01:02:24.316 --> 01:02:30.777
<v SPEAKER_00>Like, so at some point in that three, four, five, six, seven, whatever trajectory,
1083
01:02:31.297 --> 01:02:33.758
<v SPEAKER_00>it was getting hard for me to get to the next level.
1084
01:02:33.778 --> 01:02:38.713
<v SPEAKER_00> So the, you know, promo come at you and be like, hey, like you're on the wrong ladder.
1085
01:02:38.753 --> 01:02:40.034
<v SPEAKER_00>You need to switch to this ladder.
1086
01:02:40.074 --> 01:02:43.937
<v SPEAKER_00>And then I thought about switching and then I apply again. It's like, no, no, no.
1087
01:02:43.977 --> 01:02:46.059
<v SPEAKER_00>Like, no, it doesn't make sense.
1088
01:02:46.979 --> 01:02:53.208
<v SPEAKER_00>And but through all of that, I knew eventually that, hey, what matters is,
1089
01:02:53.228 --> 01:02:54.900
<v SPEAKER_00>it doesn't matter what ladder it is,
1090
01:02:54.950 --> 01:02:57.421
<v SPEAKER_00>like I'm a research scientist or a software engineer,
1091
01:02:57.471 --> 01:03:01.874
<v SPEAKER_00>it matters that the work is impactful and they were able to recognize that.
1092
01:03:01.954 --> 01:03:03.535
<v SPEAKER_00>But, you know,
1093
01:03:03.795 --> 01:03:09.519
<v SPEAKER_00>you don't let that bother you so much and you don't let that,
1094
01:03:09.579 --> 01:03:11.246
<v SPEAKER_00>you know, people switch teams.
1095
01:03:11.780 --> 01:03:14.002
<v SPEAKER_00>If you've worked in tech, like, oh, if you're not getting promoted,
1096
01:03:14.022 --> 01:03:17.964
<v SPEAKER_00>you switch projects, you go to a different company or whatnot.
1097
01:03:18.044 --> 01:03:22.667
<v SPEAKER_00> And I think it worked out well for me in just believing in the work
1098
01:03:22.768 --> 01:03:26.731
<v SPEAKER_00>and like I genuinely thought that the work was impactful even
1099
01:03:26.751 --> 01:03:30.554
<v SPEAKER_00> though I was threading this boundary between research and
1100
01:03:30.914 --> 01:03:32.155
<v SPEAKER_01> software first
1101
01:03:32.175 --> 01:03:33.256
<v SPEAKER_01>of all how long was this period
1102
01:03:33.276 --> 01:03:37.309
<v SPEAKER_01>so what I'm hearing essentially is you're just like unsure if you will make it
1103
01:03:37.359 --> 01:03:40.588
<v SPEAKER_01>into in this field and you were software engineer initially right you were Yeah,
1104
01:03:40.608 --> 01:03:43.451
<v SPEAKER_00>so I was a software engineer, but my background is research.
1105
01:03:43.471 --> 01:03:47.374
<v SPEAKER_00>So I was always in a research team, but I don't have a PhD.
1106
01:03:47.434 --> 01:03:48.795
<v SPEAKER_00>I have a master's and I joined.
1107
01:03:48.815 --> 01:03:53.509
<v SPEAKER_00>So Google's policy used to be you don't get a research scientist title unless you have a PhD.
1108
01:03:53.559 --> 01:03:54.510
<v SPEAKER_01>Just a master's.
1109
01:03:54.560 --> 01:03:59.524
<v SPEAKER_00>And then at some point, the promo committee is like, hey,
1110
01:03:59.544 --> 01:04:03.600
<v SPEAKER_00>this guy is publishing papers and that's not the software engineer's job.
1111
01:04:04.365 --> 01:04:05.696
<v SPEAKER_00> You should be writing code.
1112
01:04:05.746 --> 01:04:08.913
<v SPEAKER_00>So why don't you transfer to a research scientist ladder?
1113
01:04:09.809 --> 01:04:13.992
<v SPEAKER_00>But I genuinely thought that this whole thing was a force.
1114
01:04:14.293 --> 01:04:16.835
<v SPEAKER_00>Like, why are you making me change ladders?
1115
01:04:18.596 --> 01:04:21.398
<v SPEAKER_00>And I think, I genuinely believe, like,
1116
01:04:21.899 --> 01:04:26.010
<v SPEAKER_00>I'm doing research because that's the best thing that the team wants of me
1117
01:04:26.062 --> 01:04:28.574
<v SPEAKER_00>at this point. That's the best thing that I am capable of.
1118
01:04:28.624 --> 01:04:31.389
<v SPEAKER_00> And I applied again, and they said the same things.
1119
01:04:31.409 --> 01:04:33.631
<v SPEAKER_00>Like, hey, are you still writing papers?
1120
01:04:33.811 --> 01:04:35.472
<v SPEAKER_01>You apply for promotion, and they're just like, yeah.
1121
01:04:35.492 --> 01:04:37.313
<v SPEAKER_00>Yeah, they're like, oh, yeah, I'm still writing papers.
1122
01:04:37.333 --> 01:04:38.964
<v SPEAKER_01> Because that doesn't fit into the career ladder.
1123
01:04:39.014 --> 01:04:42.496
<v SPEAKER_00>Yes, exactly. You know, you have a ladder, and you have expectations for the ladder.
1124
01:04:42.536 --> 01:04:46.749
<v SPEAKER_01>He's like breakthrough AI research, but no, he's not working as an engineer well.
1125
01:04:46.799 --> 01:04:48.079
<v SPEAKER_00>Yeah, exactly.
1126
01:04:48.180 --> 01:04:51.041
<v SPEAKER_00>Eventually, they figured out, hey, okay, this is impactful research.
1127
01:04:51.061 --> 01:04:52.061
<v SPEAKER_00>We should just...
1128
01:04:52.649 --> 01:04:55.212
<v SPEAKER_01>And then you did switch careers? No.
1129
01:04:55.232 --> 01:04:56.584
<v SPEAKER_01>I'm still a software engineer, yeah.
1130
01:04:56.634 --> 01:04:57.445
<v SPEAKER_00>Whoa.
1131
01:04:57.495 --> 01:05:02.860
<v SPEAKER_00>Because I genuinely believe that the software engineer is a more versatile title.
1132
01:05:03.001 --> 01:05:05.083
<v SPEAKER_00>Because I could do both, I thought.
1133
01:05:05.847 --> 01:05:08.097
<v SPEAKER_00> The committee clearly did not think that.
1134
01:05:08.147 --> 01:05:11.314
<v SPEAKER_01>Did the committee change or was it like someone moved on?
1135
01:05:11.548 --> 01:05:15.149
<v SPEAKER_00> No, it's a random committee each time, I think.
1136
01:05:15.449 --> 01:05:17.069
<v SPEAKER_01>Wow. How long was this?
1137
01:05:17.269 --> 01:05:18.679
<v SPEAKER_01>Was this like a year or two?
1138
01:05:18.729 --> 01:05:21.310
<v SPEAKER_00>This was a year. It was a couple of years, I think.
1139
01:05:21.330 --> 01:05:24.230
<v SPEAKER_01> A couple of years of just like stuck in this.
1140
01:05:25.630 --> 01:05:28.011
<v SPEAKER_00>Yeah, a year and a half, I think. It's hard to remember.
1141
01:05:28.031 --> 01:05:32.972
<v SPEAKER_00>It was a while ago, but I think that was when I was starting to like, oh,
1142
01:05:32.992 --> 01:05:34.292
<v SPEAKER_00>should I be doing research?
1143
01:05:34.312 --> 01:05:35.642
<v SPEAKER_00>Should I be doing more research?
1144
01:05:35.692 --> 01:05:39.005
<v SPEAKER_00>Or should I become a research scientist do I like I had genuine belief
1145
01:05:39.055 --> 01:05:42.708
<v SPEAKER_00>that this shouldn't matter and I was questioning that like hey should I go
1146
01:05:42.758 --> 01:05:45.920
<v SPEAKER_00>against it and just switch and I think it
1147
01:05:46.841 --> 01:05:50.184
<v SPEAKER_00>was you know I'm not too down generally
1148
01:05:50.224 --> 01:05:54.968
<v SPEAKER_00>as a person so it was like I drive
1149
01:05:55.028 --> 01:05:57.870
<v SPEAKER_00>in being very motivated by what I do and I felt
1150
01:05:57.990 --> 01:06:01.036
<v SPEAKER_00>a little bit of lack of motivation then.
1151
01:06:01.036 --> 01:06:05.629
<v SPEAKER_01>That's when OpenAI and Anthropica had a pounced and had their chance. Yes, I know.
1152
01:06:05.649 --> 01:06:08.891
<v SPEAKER_01>This was before OpenAI and Anthropica existed.
1153
01:06:08.931 --> 01:06:09.931
<v SPEAKER_01>Oh, man.
1154
01:06:10.392 --> 01:06:14.514
<v SPEAKER_00> And so is the lesson just believe in what you believe is important?
1155
01:06:14.834 --> 01:06:20.097
<v SPEAKER_00>Yes, you have to believe in what you are doing is important.
1156
01:06:20.137 --> 01:06:25.040
<v SPEAKER_00>And sometimes you don't fit into a certain box. Yeah.
1157
01:06:25.220 --> 01:06:26.276
<v SPEAKER_00>But that shouldn't.
1158
01:06:26.901 --> 01:06:30.323
<v SPEAKER_00>I was definitely not fitting into that box. I love the story.
1159
01:06:30.583 --> 01:06:31.583
<v SPEAKER_00>Yeah.
1160
01:06:31.734 --> 01:06:33.345
<v SPEAKER_01> Melvin, this was so awesome.
1161
01:06:33.575 --> 01:06:37.708
<v SPEAKER_01>Is there anything else that you think might be helpful to share or dig into?
1162
01:06:37.758 --> 01:06:40.109
<v SPEAKER_01>Anything else you want to leave listeners with?
1163
01:06:40.159 --> 01:06:45.062
<v SPEAKER_00>No, I think, you know, we really enjoy all of the love that, you know,
1164
01:06:45.122 --> 01:06:46.983
<v SPEAKER_00>your community, the X community,
1165
01:06:47.123 --> 01:06:50.976
<v SPEAKER_00>everyone outside has been giving Neon and we take that very seriously.
1166
01:06:51.026 --> 01:06:54.688
<v SPEAKER_00>We want to continue to produce delightful models.
1167
01:06:55.348 --> 01:06:56.904
<v SPEAKER_00>So keep the feedback coming.
1168
01:06:57.107 --> 01:07:00.921
<v SPEAKER_01>Is the best way to share feedback like Twitter or is there some other? Yeah. Yeah.
1169
01:07:00.971 --> 01:07:03.413
<v SPEAKER_01>X just message me. Yeah. Sorry.
1170
01:07:03.974 --> 01:07:05.025
<v SPEAKER_00>Yeah. Twitter. Yes.
1171
01:07:05.075 --> 01:07:07.519
<v SPEAKER_00>I keep calling it Twitter too. Me too. Yeah.
1172
01:07:07.877 --> 01:07:11.931
<v SPEAKER_01>And they could just DM you or just like tweet at you and we'll link to your Twitter handle.
1173
01:07:11.981 --> 01:07:12.752
<v SPEAKER_00>I will look at it.
1174
01:07:12.802 --> 01:07:16.469
<v SPEAKER_00>I look at a lot of, you know, I respond to all of them personally.
1175
01:07:16.685 --> 01:07:19.428
<v SPEAKER_00>A lot of people at Google are also active.
1176
01:07:19.508 --> 01:07:21.564
<v SPEAKER_00>You can talk to Logan or Varun. Yeah.
1177
01:07:22.109 --> 01:07:25.690
<v SPEAKER_01>Yeah, I just remember the period where it was just like Theo,
1178
01:07:25.770 --> 01:07:27.251
<v SPEAKER_01>I don't know why we keep talking about him,
1179
01:07:27.271 --> 01:07:30.932
<v SPEAKER_01>but he was just like had the tiers of models and he just had like Google
1180
01:07:30.972 --> 01:07:33.693
<v SPEAKER_01>at the bottom. The Google models is the worst.
1181
01:07:33.713 --> 01:07:40.295
<v SPEAKER_00>I mean, I think, you know, he genuinely believed in that ranking and I appreciate it, right?
1182
01:07:40.335 --> 01:07:46.977
<v SPEAKER_00>Because there is some method to his ranking and his videos actually goes
1183
01:07:47.017 --> 01:07:49.297
<v SPEAKER_00>into some detail about it.
1184
01:07:50.508 --> 01:07:51.508
<v SPEAKER_00>So that was...
1185
01:07:52.020 --> 01:07:55.573
<v SPEAKER_00> The biggest thing is like, you know, some people on the team don't even watch the video.
1186
01:07:55.623 --> 01:07:58.325
<v SPEAKER_00>I actually think it's genuinely the most helpful thing that we could do is
1187
01:07:58.345 --> 01:08:03.810
<v SPEAKER_00>to watch this most critical video and understand what was wrong.
1188
01:08:03.870 --> 01:08:05.201
<v SPEAKER_00>And it was quite helpful.
1189
01:08:05.251 --> 01:08:07.793
<v SPEAKER_00>You know, so thank you, Theo. All right.
1190
01:08:07.813 --> 01:08:09.813
<v SPEAKER_01>Well, we'll make sure he hears this.
1191
01:08:10.155 --> 01:08:12.877
<v SPEAKER_01>Well, Melvin, with that, we've reached our very exciting lightning round.
1192
01:08:12.917 --> 01:08:16.417
<v SPEAKER_01>I've got five questions for you. Are you ready? Yeah, sure. Go.
1193
01:08:16.980 --> 01:08:21.702
<v SPEAKER_01>What are two or three books that you find yourself recommending most to other people?
1194
01:08:21.984 --> 01:08:26.248
<v SPEAKER_00> Thinking fast and slow is one that I liked a lot.
1195
01:08:28.369 --> 01:08:33.433
<v SPEAKER_00>I really liked a lot of Geoffrey Archer's books as a kid.
1196
01:08:33.533 --> 01:08:34.533
<v SPEAKER_00>A lot of fiction.
1197
01:08:35.095 --> 01:08:37.336
<v SPEAKER_00>Cain and Abel is a popular fiction one.
1198
01:08:39.118 --> 01:08:44.902
<v SPEAKER_00>And, you know, I used to read a lot of Archer when I was a kid.
1199
01:08:45.903 --> 01:08:47.314
<v SPEAKER_00>And I go back to some of those.
1200
01:08:47.364 --> 01:08:48.364
<v SPEAKER_00>I like fiction.
1201
01:08:49.366 --> 01:08:51.117
<v SPEAKER_00>Go back to some of those stories.
1202
01:08:51.167 --> 01:08:54.556
<v SPEAKER_00> Favorite recent movie or TV show that you've really enjoyed?
1203
01:08:54.671 --> 01:08:56.313
<v SPEAKER_00>The Diplomat on Netflix.
1204
01:08:57.414 --> 01:08:58.445
<v SPEAKER_00>I don't know if you watched it.
1205
01:08:58.495 --> 01:09:02.039
<v SPEAKER_01>Yeah, I've watched it. I've been like holding off on the last season.
1206
01:09:02.079 --> 01:09:03.361
<v SPEAKER_01>It's getting like so complicated.
1207
01:09:03.401 --> 01:09:05.353
<v SPEAKER_01>I kind of lose track of what the hell is going on.
1208
01:09:05.403 --> 01:09:09.628
<v SPEAKER_01>I enjoy sort of the high stakes. So stressful. Yeah.
1209
01:09:10.108 --> 01:09:11.092
<v SPEAKER_00>Yeah.
1210
01:09:11.142 --> 01:09:15.134
<v SPEAKER_01>Sweet. So have you seen the last season? I have. I have. Okay, cool. Oh, man.
1211
01:09:15.184 --> 01:09:17.424
<v SPEAKER_01>Freaking submarines and stuff. Okay.
1212
01:09:17.484 --> 01:09:21.026
<v SPEAKER_01>Favorite slash most interesting AI product right now.
1213
01:09:21.646 --> 01:09:24.527
<v SPEAKER_01>Ideally not Gemini, but that's also acceptable.
1214
01:09:24.987 --> 01:09:27.598
<v SPEAKER_00>So we have a, you know, okay, I'm cheating a bit,
1215
01:09:27.648 --> 01:09:30.549
<v SPEAKER_00>but we have an internal sort
1216
01:09:30.589 --> 01:09:35.591
<v SPEAKER_00>of proactive harness that I'm hooked to, which is,
1217
01:09:35.631 --> 01:09:39.293
<v SPEAKER_00>you know, it proactively reads all my chat and email and it's telling me what
1218
01:09:39.333 --> 01:09:41.000
<v SPEAKER_00>the most important things are.
1219
01:09:41.851 --> 01:09:42.851
<v SPEAKER_00> To get done on.
1220
01:09:43.192 --> 01:09:45.433
<v SPEAKER_00>I'm just loving that experience.
1221
01:09:45.473 --> 01:09:49.635
<v SPEAKER_00> So I have this sort of nice... Is this like a product that's out there?
1222
01:09:49.655 --> 01:09:51.466
<v SPEAKER_01>No, it's not. It's an internal one.
1223
01:09:51.516 --> 01:09:55.487
<v SPEAKER_01>Is this an AI assistant you guys are working on that will be out there sometime?
1224
01:09:55.537 --> 01:09:59.039
<v SPEAKER_01> Yeah, we'll externalize definitely some work, I'm sure.
1225
01:09:59.779 --> 01:10:02.581
<v SPEAKER_00>But it's so cool
1226
01:10:02.601 --> 01:10:08.596
<v SPEAKER_00>because I think I'm hooked because I just need to Look
1227
01:10:08.616 --> 01:10:12.388
<v SPEAKER_00>at this one thing and it's telling me all the things that are on fire. Yes.
1228
01:10:12.438 --> 01:10:14.319
<v SPEAKER_00>Yeah. It's good.
1229
01:10:14.660 --> 01:10:16.701
<v SPEAKER_01>Yeah. I love that. I like that.
1230
01:10:16.721 --> 01:10:19.122
<v SPEAKER_01>Tell you all the things that are on fire. Okay.
1231
01:10:19.162 --> 01:10:20.343
<v SPEAKER_01>This is what I've been waiting for.
1232
01:10:20.383 --> 01:10:23.004
<v SPEAKER_01>Where the hell is Google's AI assistant? Everyone's got one.
1233
01:10:23.024 --> 01:10:25.557
<v SPEAKER_01>They're sucking up all your data. Connect Gmail, connect...
1234
01:10:25.607 --> 01:10:28.722
<v SPEAKER_01>It will come, it will come. Okay, this is it. Okay, I'm excited.
1235
01:10:28.772 --> 01:10:30.328
<v SPEAKER_01>Okay, it's about time, guys.
1236
01:10:30.554 --> 01:10:34.971
<v SPEAKER_01>Okay, do you have a favorite life motto that you often come back to in work or in life?
1237
01:10:35.021 --> 01:10:38.546
<v SPEAKER_00> I think the, you know, as a kid, my grandfather...
1238
01:10:39.667 --> 01:10:44.971
<v SPEAKER_00>he used to write a whole bunch of quotes for me and he would mail it like he used
1239
01:10:45.011 --> 01:10:48.072
<v SPEAKER_00>to different and different cities like so you would write it in a piece
1240
01:10:48.113 --> 01:10:52.335
<v SPEAKER_00>of paper handwritten and then he would mail it like once every three months
1241
01:10:52.355 --> 01:10:58.719
<v SPEAKER_00>because I was doing a lot of debate and you know he's like use these quotes
1242
01:10:58.859 --> 01:11:01.981
<v SPEAKER_00>and you know the speeches that you write or the essays that you're going to talk
1243
01:11:02.001 --> 01:11:06.816
<v SPEAKER_00>about and the thing that has stuck with me in one of those quotes for a long time is
1244
01:11:08.176 --> 01:11:10.727
<v SPEAKER_00>the one that goes you know education is that which remains
1245
01:11:10.777 --> 01:11:16.679
<v SPEAKER_00>after everything you've learned has been forgotten right so like I've forgotten
1246
01:11:16.759 --> 01:11:21.841
<v SPEAKER_00>a lot of what I've learned but I'm still educated and it speaks
1247
01:11:21.881 --> 01:11:26.043
<v SPEAKER_00>to the kids raising kids also and training models yes yes
1248
01:11:26.123 --> 01:11:32.565
<v SPEAKER_00>so I think it's it's something that I you know I still it rings in my head
1249
01:11:32.885 --> 01:11:35.949
<v SPEAKER_00>and And generally, in life,
1250
01:11:37.708 --> 01:11:43.693
<v SPEAKER_00>I don't want to do unto others what I cannot experience.
1251
01:11:43.713 --> 01:11:46.875
<v SPEAKER_00>So assume the best intent, be kind.
1252
01:11:47.115 --> 01:11:53.560
<v SPEAKER_00>That's also how the philosophy for my team and our team is assume best intent,
1253
01:11:53.961 --> 01:11:55.183
<v SPEAKER_00>be kind to each other.
1254
01:11:55.382 --> 01:12:01.000
<v SPEAKER_00> And we shouldn't be In this stressful time, we're moving so fast.
1255
01:12:01.040 --> 01:12:05.152
<v SPEAKER_00>We're under so much pressure with competition and with our own internal motivation
1256
01:12:05.202 --> 01:12:07.283
<v SPEAKER_00>that kindness goes a long way.
1257
01:12:07.643 --> 01:12:10.921
<v SPEAKER_00> It feels like you also imbue that in the models you build.
1258
01:12:11.265 --> 01:12:12.265
<v SPEAKER_01>Yeah, I try to.
1259
01:12:14.367 --> 01:12:17.379
<v SPEAKER_01>Okay, final question. We talked about Jeff Dean briefly.
1260
01:12:17.429 --> 01:12:19.929
<v SPEAKER_01>He was going to come on the podcast, did not.
1261
01:12:20.552 --> 01:12:23.174
<v SPEAKER_01>Famous Jeff Dean facts is kind of a meme.
1262
01:12:23.494 --> 01:12:26.947
<v SPEAKER_01>What's like a real Jeff Dean fact having worked with him for so long
1263
01:12:26.997 --> 01:12:28.941
<v SPEAKER_01>that might be surprising to people?
1264
01:12:29.159 --> 01:12:32.521
<v SPEAKER_00>He is, you know, generally one of the kindest people ever.
1265
01:12:34.154 --> 01:12:40.757
<v SPEAKER_00>That I have worked with when I joined google as an l3 one of the I was lucky to work
1266
01:12:40.797 --> 01:12:46.180
<v SPEAKER_00> on one of the first projects was related to what uh you know I had a joint project
1267
01:12:46.220 --> 01:12:46.740
<v SPEAKER_00> with jeff I love that
1268
01:12:46.760 --> 01:12:49.162
<v SPEAKER_01> you're as an l3 engineer like basically like
1269
01:12:49.202 --> 01:12:51.563
<v SPEAKER_01> at the lowest level engineer I know
1270
01:12:51.983 --> 01:12:54.404
<v SPEAKER_00> it's just I happen to be you know lucky like
1271
01:12:54.424 --> 01:12:58.700
<v SPEAKER_00>the right place at the right time so I came in and then they said hey we're trying
1272
01:12:58.740 --> 01:13:02.783
<v SPEAKER_00>to there are some people in brain building these neural nets to automate translation
1273
01:13:02.823 --> 01:13:07.126
<v SPEAKER_00>so I worked on google translate so for the first six years at google I go work
1274
01:13:07.166 --> 01:13:12.250
<v SPEAKER_00>with these guys in brain and jeff used to lead brain uh and we worked on it
1275
01:13:12.310 --> 01:13:15.773
<v SPEAKER_00>and then we finally had a translation model a neural net that's better than any
1276
01:13:15.793 --> 01:13:21.800
<v SPEAKER_00>of the other models that was built and at that point you know um So, um...
1277
01:13:21.800 --> 01:13:22.681
don't know.
1278
01:13:22.731 --> 01:13:24.933
<v SPEAKER_00>I thought Jeff would be like unreachable,
1279
01:13:24.973 --> 01:13:30.119
<v SPEAKER_00>but he actually messaged me with feedback and,
1280
01:13:30.139 --> 01:13:32.101
<v SPEAKER_00>you know, he would interact.
1281
01:13:32.121 --> 01:13:33.933
<v SPEAKER_00>I was like, hey, why don't you try this idea?
1282
01:13:33.983 --> 01:13:37.976
<v SPEAKER_00>Like when you're doing the next thing, like these are two things that you can think about.
1283
01:13:38.026 --> 01:13:41.770
<v SPEAKER_00>And the thing about Jeff is he's always thinking 10x, right?
1284
01:13:41.790 --> 01:13:46.434
<v SPEAKER_00>Like his ideas would sound crazy, but they would definitely be achievable.
1285
01:13:46.975 --> 01:13:49.817
<v SPEAKER_00>And, you know, and through the years, you know,
1286
01:13:49.837 --> 01:13:54.281
<v SPEAKER_00>Jeff has been a pillar to brain and GDM.
1287
01:13:54.862 --> 01:13:58.125
<v SPEAKER_01>And so many things. Yes. Oh, my God. All right. That's amazing.
1288
01:13:58.145 --> 01:14:01.089
<v SPEAKER_01>I mean, I think the fun fact is that there are not...
1289
01:14:02.171 --> 01:14:07.816
<v SPEAKER_00> Like when I was on Translate, you know, we would have, you know what an index is, right?
1290
01:14:07.836 --> 01:14:10.038
<v SPEAKER_00>It's storing information.
1291
01:14:11.119 --> 01:14:16.443
<v SPEAKER_00>We used to have a large index that stored these translation text pairs
1292
01:14:16.483 --> 01:14:18.094
<v SPEAKER_00>from one language to another.
1293
01:14:18.485 --> 01:14:19.818
<v SPEAKER_00>And that index was slow.
1294
01:14:20.107 --> 01:14:22.629
<v SPEAKER_00>And at some point they had asked Jeff to rewrite it.
1295
01:14:22.649 --> 01:14:23.871
<v SPEAKER_00>So he actually made...
1296
01:14:24.791 --> 01:14:26.452
<v SPEAKER_00>like 10x faster or something.
1297
01:14:26.492 --> 01:14:32.818
<v SPEAKER_00>So the actual code is all, you know, written by Jeff at some point.
1298
01:14:33.078 --> 01:14:34.840
<v SPEAKER_01>This explains Neon's success.
1299
01:14:35.140 --> 01:14:39.043
<v SPEAKER_01>It was able to train on Jeff Dean's handwritten artisanal code.
1300
01:14:39.624 --> 01:14:40.624
<v SPEAKER_00>Oh, definitely.
1301
01:14:40.805 --> 01:14:41.805
<v SPEAKER_00>Yeah.
1302
01:14:41.875 --> 01:14:42.875
<v SPEAKER_01> Oh, man.
1303
01:14:43.016 --> 01:14:44.707
<v SPEAKER_01>All right, Melvin, this was incredible.
1304
01:14:44.757 --> 01:14:45.757
<v SPEAKER_01>I learned so much.
1305
01:14:46.498 --> 01:14:49.331
<v SPEAKER_01>Final question, how can listeners be useful to you?
1306
01:14:49.620 --> 01:14:54.182
<v SPEAKER_00>Yeah, I mean, if you really liked Neon, you liked its taste and judgment,
1307
01:14:54.643 --> 01:15:00.466
<v SPEAKER_00>you think you are somebody with high taste and judgment on sophisticated domains,
1308
01:15:01.106 --> 01:15:04.999
<v SPEAKER_00>reach out to us, you know, work with us, come help us build the next Neon,
1309
01:15:05.049 --> 01:15:07.605
<v SPEAKER_00>come help us build the next version of Gemini.
1310
01:15:08.211 --> 01:15:11.914
<v SPEAKER_00>I think, you know, in post-training, We not only want, you know,
1311
01:15:12.424 --> 01:15:14.202
<v SPEAKER_00>RL experts and modeling experts.
1312
01:15:14.336 --> 01:15:19.181
<v SPEAKER_00>We want, you know, real world experts across domains with taste and judgment.
1313
01:15:19.502 --> 01:15:21.594
<v SPEAKER_01>Yeah. Feels like the model's solved. Now you need the product work.
1314
01:15:21.644 --> 01:15:24.317
<v SPEAKER_01>So that's the opportunity here if you're a PM. Yes.
1315
01:15:24.367 --> 01:15:26.709
<v SPEAKER_01>So much opportunity. Melvin, this was amazing.
1316
01:15:26.749 --> 01:15:28.021
<v SPEAKER_01>Thank you so much for being here.
1317
01:15:28.071 --> 01:15:30.884
<v SPEAKER_00>I enjoyed it a lot. Thank you so much, Lenny. Bye, everyone.
1318
01:15:30.934 --> 01:15:31.934
<v SPEAKER_00>Bye.
1319
01:15:32.291 --> 01:15:33.661
<v SPEAKER_01> Thank you so much for listening.
1320
01:15:33.711 --> 01:15:37.182
<v SPEAKER_01>If you found this valuable, you can subscribe to the show on Apple Podcasts,
1321
01:15:37.232 --> 01:15:39.453
<v SPEAKER_01>Spotify, or your favorite podcast app.
1322
01:15:40.193 --> 01:15:43.304
<v SPEAKER_01>Also, please consider giving us a rating or leaving a review
1323
01:15:43.354 --> 01:15:46.285
<v SPEAKER_01>as that really helps other listeners find the podcast.
1324
01:15:46.335 --> 01:15:51.116
<v SPEAKER_01>You can find all past episodes or learn more about the show at Lenny's podcast.com.
1325
01:15:51.777 --> 01:15:53.333
<v SPEAKER_01>See you in the next episode.
