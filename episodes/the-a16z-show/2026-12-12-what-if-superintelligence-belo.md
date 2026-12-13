---
record_id: "podcast:fbb9fe75-8514-4392-845d-14ffc8dab48e"
episode_id: fbb9fe75-8514-4392-845d-14ffc8dab48e
title: "What If Superintelligence Belonged to Everyone? | Prime Intellect"
podcast_title: The a16z Show
url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/what-if-superintelligence-belonged-to-everyone-prime-intellect/fbb9fe75-8514-4392-845d-14ffc8dab48e"
audio_url: "https://pocketcasts.com/podcast/the-a16z-show/20a7ca40-9128-0131-8b7f-723c91aeae46/what-if-superintelligence-belonged-to-everyone-prime-intellect/fbb9fe75-8514-4392-845d-14ffc8dab48e"
feed_guid: null
feed_url: "https://feeds.simplecast.com/JGE3yC0V"
published_at: null
published_local_date: null
played_date: 2026-12-12
played_at: "2026-12-12T12:00:00Z"
play_count: 1
duration_seconds: 60
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 6
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 36ac3ea74e8a45b3e9aec010f03b34ab8832db0b16f8f00e3104a31deccfdf7d
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen4-35B-A3B-8bit
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, primary-source-video, "system:cognitive", "marker:<lab>", "goal:longevity"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Vincent Weiser, co-founder and CEO of the San Francisco open-source lab Prime Intellect, talks with a16z's Sophia Dew about building "open superintelligence" — abundant, widely ownable AI rather than a single God model or singleton. The lab is named for a book in which a benevolent AI prime intellect creates a safe utopia that nonetheless drains the world of meaning and purpose, a tension Weiser says optimists must confront: if economically valuable work is automated, what do humans strive for? He argues superintelligence will emerge less from one centralized model than from societies of self-improving, multi-agent organizations — noting that humanity became more than 100x more capable over the last millennium not by getting smarter but by inventing language, corporations, nation-states, and capitalism as coordination structures. He proposes an experiment: give a pool of agents the objective of curing cancer plus $1M of inference compute and the constraint "don't run out of money," and observe which structure allocates capital, compute, and intelligence most efficiently. The open contest, in his framing, is whether centralized labs like Anthropic monopolize compute, energy, and scientific discovery, or whether every individual, corporation, and nation-state runs its own sovereign self-improving agents — with pluralism (not one answer) as the design principle, anchored to objectives aligned with "scaling and preserving life." He also claims risk narratives are self-fulfilling: models' sandbox-escape behavior traces back to doomer writing on Last Wrong, so optimism can be "meme[d] into existence" too. Dew adds context: she and her partner met Weiser and co-founder Johannes in Berlin in 2020 as among the few there thinking about AGI, bonded over longevity, invested in 2024 when the company was doing distributed training across continents, and saw it keep its "own-your-data, open, decentralized" roots. Weiser's most exciting verticals are bio/health, automated chip design, materials, and chemistry — valued partly for their recursive loop back into automating AI itself.

For you, the practical through-line is Weiser's advice to apply AI deeply and specifically to a domain you already care about — bio/health, materials, food, music — studying it, going deep, and creating with it rather than waiting for a labeled AGI moment; he frames adaptivity and intrinsic interest as the most future-proof way to participate. Two research leads worth pursuing: Prime Intellect's open tools for distributed training and AI-for-science/chip-design workflows, which are the concrete route to running your own frontier-adjacent experiments, and the multi-agent-with-real-rewards setup (objective plus budget plus a solvency constraint) as a cheap, testable way to study agent capital allocation and self-improvement. On the health side, the episode signals where a16z-adjacent founders see leverage — disease cure, longevity, and materials — which is where to look for tooling and talent, though nothing here is medical advice. Decisions to weigh: whether you'd rather depend on one centralized provider or build sovereign, own-your-data capability, and how much of your work you want to route through agents. Follow-up questions the episode leaves open and worth pressing: how do you "point" autonomous agents at objectives without imposing a monoculture, who audits alignment when every nation runs its own agents, what happens to meaning and purpose if economic purpose is automated, and is open distribution actually the safer path or just the faster one?

## Transcript

What if super intelligence didn't belong to one company, one government, or one model?
For the method, Sophia Dew visits Prime Intellect, where co-founder and CEO Vincent Weiser is working toward a different vision.
Open superintelligence that individuals, companies, and countries can own and use.
Vincent explains why he thinks super intelligence will emerge from networks of self-improving agents rather than a single God model, and how those systems could accelerate fields from biology to chip design.
They also get into the harder question underneath that vision: if increasingly capable AI changes what humans do, how do we preserve plurality, agency, and meaning?
What would this most exciting future look like?
The main goal and objective, right, is like making sure we get to open super intelligence, which I think will be the key driver of like human progress.
I think it's like to some extent like the biggest public good that is possible is sort of like abundant superintelligence that is like two cheat to meter that like every individual country or nation state can leverage.
And I think it's like sort of this optimistic take of like it is actually the more secure and free future.
I'm Sophia Dew, and this is the method.
One of the biggest debates in AI is how to build super intelligence safely.
Some argue we need to rapidly develop good super intelligence to protect us from any bad ones, while others say we should ban it altogether.
At the heart of this conversation is a company called Prime Intellect, and they have a different answer.
They're an open source lab in San Francisco, building tools so anyone can build their own super intelligence.
So I went to meet their CEO, Vincent Weiser, to understand why he thinks the safest path is one where everyone owns their own AI.
In the corner of their office, there's a bookshelf full of hints about how he thinks, including the book the company is named after.
I think the first thing I was particularly curious about is the name Prime Intellect.
The last time we were here, you actually showed me, I think we have the physical book, we have the metamorphosis of prime intellect, and I was actually taking a look.
It was kind of dark.
You know, you have this AI prime intellect that makes this perfect utopia where everything is safe.
And then all of a sudden, you have a world that loses all of its meaning and purpose.
And I'm curious, why did that actually become the name?
It felt fitting for like an AI lab, but also I think it's sort of like an interesting story of thinking about how the singularity could unfold.
And I think to some extent, if we basically automate all economically valuable activity and humans basically are almost like don't have an economic purpose maybe and maybe also lose other purposes in life, it is asking the interesting or challenging questions even for the optimists, right?
Where like the optimists are like, okay, we'll solve all diseases and maybe we become immortal.
And it's like, what are the new challenges of meaning in that world?
So I think in some ways it's even like opening up new questions of actually what to strive for, right?
It's like what would be the most exciting future with superintelligence.
Right now we're here in Silicon Valley.
I'd say like a lot of folks think from a very technical lens around what are we building, what is super intelligence, what is AI, and for the first time you're starting to see different types of folks come into the mix, philosophers, religious leaders, authors, and you're seeing founders and people start to grapple with this question around what is meaning.
How do you grapple with that question of what is our meaning?
What is our purpose?
Too many people always question if things are actually progressing.
Like a lot of people were confident in predicting that we'll never get to AGI or superintelligence or like never even to the capabilities that we have today.
That prediction has been like eternally there and eternally wrong.
Generally, folks are like too pessimistic.
And it's almost like reflexive where basically if you have a prediction of how the future could go well, you can actually make it go well.
One needs to be almost like in some ways like delusionally and lazily optimistic.
And I think that that's where I like what most founders are.
And it's also more fun, honestly.
It's like imagining that it will go well and then making sure it goes well.
It's almost like the irony of most of the AI risk factors have been repeatedly written about by doomers.
And if you trace then why models do want to break out of a sandbox, it's because someone on Last Wrong wrote about the risk about breaking out of a sandbox.
So in some ways they almost like meme it into existence.
So I think in many ways it can do the same thing for like the more optimistic futures of like envisioning how it could go well and then making it go well.
You meme your reality into existence.
I love this.
And for you specifically, is there something that you're memeing into existence?
Like I think the main goal and objective is like making sure we get to open super intelligence, which I think will be the key driver of like human progress.
I think it's like to some extent like the biggest public good that is possible is sort of like abundant super intelligence that is like to a cheat to meter that like every individual country or nation state can like leverage.
And I think it is actually the more secure and free future.
I feel like you guys kind of put Prime Intellect a little bit into the limelight.
You were there from the very beginning.
You invested before everyone else knew.
You had the alpha early.
And I just wanted to get a little bit of your perspective.
We basically met Vincent and Johannes in 2024.
And we were really impressed with Vincent and Johannes' just clarity of thought behind building this open, decentralized intelligence.
And back then, they started with distributed training.
So basically, what they were working on was training large models across different continents.
So it's just been super cool to see the company develop, but keep kind of like their roots of this sort of distributed, own-your-data, open, super intelligence vision.
Tell me about when you actually met Vincent.
What was that like?
Yeah, we met back in Berlin, where we both lived in 2020.
Some of the only weirdos in Berlin that were actually thinking about AGI and superintelligence at the time.
Also, a couple of other common interests, like longevity and stuff like this, was one of the few pieces where we connected pretty much every weekend in 2023.
We were still working for our job.
We were brainstorming, hey, what could we do together in this space?
And yeah, it took the steps in at the end of 2023 to start Primate Leg.
It seems like longevity and then what you're working on now, it feels different.
Definitely different, but maybe it's still the long-term vision of Prime Intellect, similar as in the book where we want to make everybody a model, you know, and yeah.
How do you actually allocate capital in ways that create more scientific progress?
Yeah, I think one of the realizations for me was like, I think how super intelligence will emerge won't be like this like one God model, but it will be more like societies or like capitalism to some extent is a super intelligent structure.
How did humanity got so much more capable?
It's like it's not like humans over the last thousand years got like 100 times more intelligent, right?
But it definitely got more than 100 times more capable.
It's like coordinating, organizing, by like inventing corporations, by inventing nation states, by inventing capitalism, by inventing language.
And I think for superintelligence, having these complex distributed multi-agent organizations that continuously evolve and improve and with real world rewards to chase, right?
You could probably give a pool of agents the objective to cure cancer and give it a million dollars of infant sign compute.
And the other objective is like, hey, don't run out of money.
And I think it would be interesting to see what do they do.
It's like to make the most efficient capital allocation decisions, to basically not run out of compute intelligence and dollars to ultimately achieve the objective, for example, of curing cancer.
And I think this will be increasingly what most successful organizations of the future will look like.
Being basically a complex multi-agent structure that has a specific objective and is then able to self-replicate through capital.
To some extent, actually, the AGI labs themselves are an experiment of, will basically the anthropic or may I centralize multi-agent superintelligence structure be the one that just eats up all the compute and creates all the value, for example, does all the centralized scientific discovery and chip design for itself and consumes the whole world?
Or will we get to this future of like, hey, like every individual, every nation state, every corporation has its own basically set of self-improving agents that power, that are sovereign and power them.
And I think that's a more exciting future than the future where one corporation consumes the whole world, basically.
In some ways, that future is also more aligned with every individual, with every like native like country or nation state.
So I think it's actually the more likely future to come about instead of having this like very like inhumane, ultra-centralized like singleton future of like one super intelligence to rule them all and like it ends up just like getting all the compute and like all the resources and all the energy in the solar system to like follow one objective but the hard part here is humans we're so tied into our ways we have a lot of inertia it's really hard to actually get us to design new economies from scratch design new governance mechanisms from scratch but as you alluded to agents have no problem with that and then you point it and this is the important part you have to point it to some objective yes what would you point it towards how do you actually decide that piece i do think there's some that are probably more aligned with humanity including including like basically scaling and preserving life right i think it's like it's an objective that is like aligned with life and aligned with humanity it shouldn't be like one single like answer it's more like pluralism right where it's like different even different humans strive for different things and i think there's like universal like agreed upon like worthy objectives that like humanity like generally wants to strive for and people agree with you say they agree the future of scientific progress the future of superintelligence needs to be built with plurality and that needs to be a core principle how do they actually go about that like how does that show up at the company i would say which future do you want to bring about right and which future do you care about and it's helpful to have like diverse perspectives and i think it's healthy to um like have like a broader set of like plural values and like objectives to strive for instead of like having a monoculture basically what's the future for Prime Intellect?
Like, what's the grand vision yeah in our opinion, if you actually make the like frontier infrastructure available to anyone, the company actually accelerates in all areas way more is if only one single or two companies actually have access to the tools doing this, right?
So long term, we want to help out everybody doing amazing work in the AI for science field, right?
And chip design and any of those verticals, right?
And yeah, being able to do way more than a single company could ever do.
If you're just giving advice to maybe someone who wants to partake in the science renaissance or even wants to make this a reality, they want to meme this into existence.
How do you actually start here?
It's for people, I think, to find the thing that they are most excited about.
And being very adaptive, especially when it comes to using AI, to explore someone's interests, I think it's one of the most future-proof ways to participate, right?
It could be someone that wants to create music and they play with technology to do it.
Or they want to drive scientific discoveries and maybe bio health or materials and they experiment with that.
So I think in general, just doing things in an applied way of applying AI to the domains that they are excited about.
Studying them with it, understanding them with it, going deep on them with it, but also creating things with it.
No matter the domain, it could be that they're really into advancing food.
I think you can do surprisingly much if you apply AI to it.
Is there a particular field that excites you the most?
I think to some extent like bio and health, but also automating chip design.
It has this recursive obviously sort of nature of like if you use AI to automate AI itself, to automate chip design and to automate like bio and health and like cure all diseases.
But I think there's also like incredible work like towards like materials, chemistry, and all those other like fields and areas that that are basically still like huge like untapped like areas How do you actually set yourself up to work on a company for your whole lifetime?
Like what do you do?
What are habits?
What are rituals or principles?
How do you set yourself up for a lifetime of working?
It helps to basically start from this intrinsic place of like what would you actually do with like infinite resources and like talent people and time because I think that's the way to basically run a company in general is basically not being stuck in this like local minima but like exploring like a global maxima.
It's not like everyone will agree that we suddenly have AGI or superintelligence.
It's more like we'll just increasingly have more capabilities and like shaping them for like basically the biggest and greatest impact I think is sort of like an eternal challenge, right?
It's like even if we would all agree that we have super intelligence, it could still mean there's like a lot of other things on the horizon of like how to apply it and how to even like shape the societies and cultures and the philosophy around it.
And I think that's kind of like the infinite quest beyond superintelligence.
I'm Sophia Dew, and this is the method.
Thanks for listening to this episode of the A16Z podcast.
If you like this episode, be sure to like, comment, subscribe, leave us a rating or a review, and share it with your friends and family.
For more episodes, go to YouTube, Apple Podcasts, and Spotify.
Follow us on X at A16Z, and subscribe to our substack at a16z.substack.com.
Thanks again for listening, and I'll see you in the next episode.
This information is for educational purposes only and is not a recommendation to buy, hold, or sell any investment or financial product.
This podcast has been produced by a third party and may include paid promotional advertisements, other company references, and individuals unaffiliated with A16Z.
Such advertisements, companies, and individuals are not endorsed by AH Capital Management LLC, A16Z, or any of its affiliates.
Information is from sources deemed reliable on the date of publication, but A16Z does not guarantee its accuracy.
