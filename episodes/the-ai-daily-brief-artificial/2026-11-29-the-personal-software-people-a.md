---
record_id: "podcast:6a646140-6984-4350-ad17-6a97cbd0f8ed"
episode_id: 6a646140-6984-4350-ad17-6a97cbd0f8ed
title: The Personal Software People Are Actually Building With AI
podcast_title: "The AI Daily Brief: Artificial Intelligence News and Analysis"
url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/the-personal-software-people-are-actually-building-with-ai/6a646140-6984-4350-ad17-6a97cbd0f8ed"
audio_url: "https://pocketcasts.com/podcast/the-ai-daily-brief-artificial-intelligence-news-and-analysis/d41026a0-bb2a-013b-f3ee-0acc26574db2/the-personal-software-people-are-actually-building-with-ai/6a646140-6984-4350-ad17-6a97cbd0f8ed"
feed_guid: null
feed_url: "https://anchor.fm/s/f7cac464/podcast/rss"
published_at: null
published_local_date: null
played_date: 2026-11-29
played_at: "2026-11-29T12:00:00Z"
play_count: 1
duration_seconds: 1320
source: pocketcasts-history-browser
played_label: Yesterday
history_order: 3
played_at_precision: date-from-history-label
progress_percent: null
listened_seconds: null
transcript_source: audio-parakeet-mlx-remote
transcript_status: fetched
transcript_gap_reason: null
transcript_content_hash: 3dd8a16e91de423d80ef19b2e6440a642c0be9fe3c47c802043231111f608370
analysis_mode: health
summary_source: local
model_source: local
summary_status: ready
item_status: ready
wealth_eligible: false
summary_model: Qwen3.8-Flash-Next-UD-Q4_K_XL
tagging_model: kev-latest
proposed_tags: [.research.json, research/*.md, "system:<area>", "system:cognitive", "goal:risk-reduction"]
proposed_entities: []
status: new
routed_to: null
---

## Summary

Narratives around AI-built personal software swung from the MIT report claiming 95% of generative AI pilots were failing to an Opus 4.5/OpenClaw “personal agent era,” SaaS-pocalypse fears, and then a narrower reality: individuals and small teams are building bespoke tools, especially CRMs, while durable shared systems remain hard to replace. Named examples include Dan Shipper’s Every teams making tools such as a thumbnail designer, Dan Tao’s Atlassian observation that many are disposable bespoke tools, Claire Vaux’s How IAI end-to-end agentic podcast studio, Peter Yang’s five-minute Claude-built Chrome extension replacing a $200/year YouTube research subscription, Zara Zhang’s many personal utilities, Alex Shartzis’s Claude Desktop personal CRM, and six of fourteen reviewed cases being CRM rebuilds. Nicholas Sherrier’s “Butler Agents and Gardener Agents” framework, echoed by Ali Spittle’s “I want to use my agent to use your thing,” separates one-person agents like OpenClaw, Grokbot, Muse, Duet, and Dot from shared-space systems such as code bases, CRMs, and company brains. Concrete cases include Julian’s French training-center CRM after 50–100K agency quotes, Josh Lohman’s Pipeline on Supabase with hourly agents, Chris Scott’s abandoned personal CRM because six model round trips caused 30–45 second waits, Curative replacing a $600K Salesforce contract while Anthropic costs rose roughly 600%, Joe Carlson’s CloudQuery transition from personal Claude skills to owned internal tooling, and a Meter Vibe public app whose fail-open auth let an attacker consume about 600,000 donated credits over three weeks. A KPMG/University of Texas at Austin study of more than 500 early-career professionals found top “AI amplifiers” succeeded by guiding, evaluating, and refining AI outputs rather than relying on similar skills alone.

For the user, the actionable takeaway is to start with single-user, low-risk custom software for repetitive workflows—meeting follow-ups, CRM logging, content production, receipts, transcription, or agent orchestration—where the tool only needs to serve one person and can be treated as an advanced interface over Claude Code/Codex-style agents, especially where the new mono-thread/coordinator paradigm leaves too much on the table. Avoid putting the model in every action: use deterministic CRUD/database operations for routine updates and reserve agent calls for judgment, synthesis, or coordination, because latency can destroy adoption. If a personal tool is shared, treat it as a product: assign an owner, require PR review, document usage, create a single source of truth with history, add role permissions, and run security/compliance review before public or team deployment. Research leads include the KPMG/UT Austin “AI amplifiers” finding and the butler/gardener distinction; decisions to consider are whether a custom CRM or workflow tool saves more than it adds in maintenance, model API, legal/compliance, and support costs, and whether vendor-agent lock-in is worth escaping. Useful follow-up questions: which repeated workflow has the highest time cost, what is the maximum acceptable latency per action, who owns the shared tool, what data obligations transfer from SaaS vendors, and how will model updates be tested before they change behavior.

## Transcript

The AI Daily Brief is a daily podcast and video about the most important news and discussions in AI.
All right, friends, quick announcements before we dive in.
First of all, thank you to today's sponsors, KPMG, Granola, Gartner, and Blitzy.
For an ad-free version of the show, go to patreon.com/slash AIDailybrief, or you can subscribe on Apple Podcasts.
And if you want to learn more about sponsoring the show, send us a note at sponsors at AIDailyBrief.ai.
Today, we are returning to a theme that has been simmering around AI throughout the year, and that is whether people will use AI to build custom or personal software and what specifically they will build.
Now, if you look between about September of 2025 to March-April-ish of 2026, you could get whiplash from how the narratives were changing.
At the beginning of that period, we had the MIT report proclaiming that 95% of generative AI pilots at companies were failing.
That contributed to all sorts of talk about the AI bubble bursting, only for that a couple months later to be completely replaced as Opus 4.5 came out, OpenClaw came online, and the personal agent era was born.
And then what happened is that everyone started open clawing and clawed coding.
All of a sudden, the narrative was that no one was going to pay for software anymore because you could just build it yourself.
This is what led to the whole SaaS Pocalypse narrative on Wall Street, where the market absolutely ripped value off of traditional SaaS vendors on the idea that even if they didn't get replaced, their pricing power was going to be extremely limited going forward.
Now, that narrative eventually dissipated a bit, as we remembered that the vast majority of companies don't also want to be in the business of maintaining their own CRMs in addition to whatever it is, the main thing that they're doing.
But the build-your-own software thing has never fully gone away.
It started to come back a little bit over the last, I don't know, I might say six to eight weeks.
Part of it was that people started reverse engineering software and making their own versions of it.
But whatever the case, I've seen the narrative starting to bubble up again.
Now, in this instance, it's not necessarily that every company is going to go out and replace all of the things that they've built, but you're starting to see actual examples crop up of how individuals or small teams on the Vanguard are in fact building their own software.
Dan Shipper from Every recently posted: There is something crazy happening right now.
Everyone at Every is making their own tools to do the work.
The one he shared was a thumbnail designer from the company's design and marketing teams.
Now, people were a little skeptical in the comments.
One person wrote, Every team making its own tools means every team now has a backlog.
Another said, creating the MVP is easy, but maintaining these tools consistently and fixing bugs and new features still requires dev hours.
Dan Tao from Atlassian added, seeing a similar trend at Atlassian, but I would describe most of these as disposable tools, i.e., something you create for a very bespoke purpose and then you move on.
My expectation is that highly specialized but ephemeral tools like these will become more common, but will not actually replace longer-lived durable tools.
There will be some equilibrium reached where they coexist.
And yet, every time I turn around, I see more and more instances of these things, and some seem fairly complex in scope.
How IAI's Claire Vaux actually shared her custom podcast studio that she says includes an end-to-end agentic producer, along with eval-backed agents that are optimizing task performance and cost across every creative step in their publishing flow.
So, let's talk about how people are actually using AI to build custom software with a bunch of examples that I could dig up and what I think might be useful for many of you to try.
And before we get into the specific examples, I want to share a framework that was written up by Nicholas Sherrier.
Nicholas is currently at Notion and wrote an essay called Butler Agents and Gardener Agents.
His argument is that while on the surface they look similar, both running loops with access to tools against a goal, they in fact are different.
And the confusion between them can be summed up in a tweet by Ali Spittle, who wrote, I really don't want to use your agent.
I want to use my agent to use your thing.
And so Nicholas introduced the split between what he calls butler agents, which serve one person, and gardeners, which tend a shared space.
Butlers are inherently one player.
A butler agent works for you and nobody else.
As Nicholas writes, they remember your preferences, adapt to your expectations, work in your preferred style.
Because a butler has one user, it is inherently one player.
Nicholas writes, that's what makes them useful and it also makes them easier to build.
And this is in many ways the main template for agents that we've seen this year.
Openclaw kicked it off, but Grokbot, Muse, Duet, and Dot are all in some ways commercial versions of a generalist butler agent that can be deployed for lots of different purposes.
Gardeners, on the other hand, look after some shared space.
And this gets back to the multiplayer AI theme that we've been exploring throughout the fall.
Nicholas writes, A garden is a shared space which outlives the people working in it.
A code base, a CRM, a company brain.
Because that shared space is not solely the job of any one person, that also means that it's not the job of any one butler.
The simplest test to tell the butler and the gardeners apart comes from imagining if a person leaves the company.
If they do and the agent leaves with them, that's a butler.
If it stays, it's a gardener.
Summing up, he wrote: A butler answers to one person where a gardener answers to a shared space.
When the person leaves, the butler goes with them, but the gardener stays.
The butler remembers your preferences, but the gardener remembers institutional memory.
The butler's time horizon is the task, but the gardener is focused on long-term upkeep.
Butlers are maintained by an individual, while gardeners are maintained by a team.
And using a butler feels like paying for labor, while using a gardener feels like paying for outcomes for your data.
And his point is not just to be able to tell the difference, but to understand their different roles and to not force them into each other's roles.
As he puts it, a butler might notice a weed, but I don't think it will take responsibility for the weeding.
The model he gives is the pull request.
A butler says what it wants to change, but the shared system's own process decides whether to accept it or not.
As you'll see, when it comes to AI-built custom software, the examples suggest that the butler-style software that people built for themselves had a much better chance of sticking so far than the gardener agents that other people came to depend on.
So let's talk now about some of the examples of personal software that people had built.
Content creator and AI educator Peter Yang found himself paying $200 a year for a YouTube research subscription.
In what Yang described as five minutes, however, Claude was able to build a Chrome extension that does the same job.
The extension has an audience of one.
It has to work for Peter and Peter alone.
Newsletter Zara Zhang, meanwhile, has built a number of different pieces of custom software.
In a substack post from earlier this year, she wrote about all the different tools she had built to try on her own work: bulk meeting transcription, receipt renaming, desktop cleanup, and a lock screen generator for Japanese flashcards.
At the time, she said she had more than 60 other ideas queued, and importantly, she noted that the workflows just need to work for me.
What's interesting to me about Zara is that rather than fixating on one single idea for where custom software could be useful, it sounds like she is more systemically going through all sorts of different parts of her work to experiment and see where AI-built software could help.
Alex Shartzis built a personal CRM.
And in many ways, it sounds like just a very dialed-in instance of Claude.
Claude Desktop connected to Gmail, Calendar, Grain, and Stripe, gives Alex follow-up lists, campaign lists, and a Monday meeting summary.
And in each of these cases, because their audience is an audience of one, all they have to do to be useful is continue to be useful for that person.
Now, building off of Alex's idea of a personal CRM, CRMs are in fact some of the most common custom software that people are sharing examples of building with AI right now.
In fact, of the 14 cases that I ended up looking at for this show, six are in some ways someone rebuilding a CRM.
I think on an intuitive level, this makes sense.
Every person who is involved with any sort of business has some list of contacts that they need to manage for some set of reasons.
Because traditional CRM builders have to design for a general use case, CRMs, even the very powerful ones, tend to require a lot of customization and frankly a lot of learning to really dial in and know how to work well with.
As much as they might try to make them easy and user-friendly, you really don't get the big value out of Salesforce or HubSpot just by firing them up and using them raw.
And it turns out that increasingly, some portion of people are saying they'd rather just design the exact CRM customized for themselves from the ground up rather than messing around and spending all of that time and energy learning someone else's system.
Now, a CRM is one of the key examples that Shireer gives of gardens.
And the challenge is that someone who builds a CRM for themselves can quickly find themselves maintaining what becomes a shared system.
Julian is the founder of a small training center in France, and when no off-the-shelf CRMs easily fit, and agencies quoted him 50 to 100K with a six-month minimum, he decided to build a CRM himself.
It handles everything from telephony to SMS and WhatsApp, bank reconciliation, invoicing for government-funded courses, and even role permissions.
Agency owner Josh Lohman had previously used Adio as a CRM.
At some point, however, its MCP connection failed and its API lacked commands he needed, so his AI agents were, in his words, handcuffed.
In response, he built his own CRM, which he called Pipeline.
It's basically a Kanban board that lives on Superbase, and every hour, his agents read email, Slack, meetings, and calendar, and move deals in Pipeline on their own.
As it started to work, he canceled the entire Addio subscription, and his whole team now uses Pipeline.
Marketer Chris Scott, meanwhile, also built himself a personal CRM, and while it worked and looked good, he found that pretty soon he had stopped using it.
The reason, as he put it, had nothing to do with whether the AI was smart enough, but because the system as it had been built simply took too long.
Every update and interaction was being routed through the model and took anywhere between 30 to 45 seconds or even longer to go through, which Chris said doesn't seem like much when you write it down, but in practice, as you're using it throughout the day, was effectively a non-starter.
The example that he gives is logging a single conversation.
Chris writes: The assistant reads the spreadsheet to find the contact, checks the history for a duplicate, writes the new row, updates the last touchdate, recalculates when the next touch is due, and stamps the record.
Each of those steps means the model decides what to do, calls a tool, waits for the result, and reads it back.
Six of those round trips stacked leads to a 45-second wait time.
And the problem, he continues, is that typing a note into a CRM field takes four seconds and your attention never leaves the task.
Waiting 45 seconds for the same note to be logged is long enough to check your email, and now the call you were about to make has left your head.
I hit that wall repeatedly, he said.
Every time the work got done correctly, but every time the cost was the thing I was in the middle of.
Chris hasn't given up entirely and is now trying to make the system work more efficiently.
A new study from KPMG and the University of Texas at Austin found that when people work with AI, similar skills don't guarantee similar outcomes.
Researchers studied more than 500 early career professionals and found that the best performers consistently amplify the value of AI by guiding, evaluating, and refining its outputs.
These top performers, called AI amplifiers, weren't defined by what they knew alone, but by how they worked with AI.
Learn more about what separates AI amplifiers from everyone else at kpmg.com/slash uslash AI amplifiers.
You're in back-to-back meetings all day, you're trying to stay present, but you're also worried you'll forget the decision, the action item, the important next step.
This is a scenario that we absolutely live here at the AI Daily Brief, given how fast things move and change and how quickly we're evolving everything that we do.
That's where Granola comes in.
Granola is an AI-powered notepad for meetings.
You jot down rough notes like you always do, and in the background, Granola transcribes and turns them into clear, useful notes when the meeting ends.
No bots joining your calls, no distractions, just a clean notepad that helps you focus.
During or after the call, you can chat with your notes, ask Granola to pull out action items, help you negotiate, write a follow-up email, or even coach you using recipes which are pre-made prompts.
Once you try it on a first meeting, it is very hard to go without.
Head to granola.ai/slash AI Daily and use code AI Daily to get 100% off for three months for new users.
That's granola.ai/slash AI Daily and Code AI Daily to get 100% off for new users for three months.
AI is reshaping how work gets done, and C-suite executives have critical questions.
What skills do your employees really need in an AI world?
Are you reinventing how you work or just tacking on AI?
How do you govern AI in employee decisions?
How do you redesign key roles and processes for the AI era?
Gartner works with business and IT executives and thousands of technology providers to find the right balance between humans and machines and prepare for how AI is reshaping work.
Find out how they can help.
Visit them at gartner.com/slash AI to learn more.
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
The example of Curative shows that sometimes building custom software isn't as clear-cut as paying less, but might be just moving payment from one vendor to another.
The team at Curative built a replacement CRM over the course of a couple of months.
When it was working, they sent Salesforce a cancellation notice on a contract worth about $600,000 a year.
It was part of a plan to cut the company's SaaS spending by about 80%.
However, the team noted that over the same period, their bill with Anthropic grew roughly 600%.
Plus, they now had a new cost, which was the time that it took to maintain things.
CEO Fred Turner said that maintenance was one of the most challenging pieces.
Across many of these examples, problems arose from when a butler started having to act like a gardener.
In other words, when a person who had built a tool for themselves shared it with others and now had to both update and maintain it for that shared type of use.
Josh Lohman's pipeline provides another example.
When he shared the CRM with his team, three problems quickly showed up.
There were two sources of truth, so a deal that moved to a new stage would sometimes snap back.
There was no stage history, so past months' numbers were gone.
And an agent being used by someone else generated about 500 sales tasks that later had to be manually deleted.
The point was that these problems only arose from trying to shift a piece of personal software to use by a group.
When this started to happen at Joe Carlson's CloudQuery, he navigated the transition successfully by changing how he thought about the software in question.
He had originally kept a personal repo of Claude's skills, including things for social, SEO analysis, as well as a brand voice file for the marketing team of which he was the only engineer.
Co-workers asked to use it, and before long, as he put it, it accidentally became internal tooling.
To navigate that, Joe decided to run it like a full product.
It now has an owner, PR review, and documentation.
Another way to put it is that he built the right infrastructure around it to transition it from a butler to a gardener.
And of course, there are other challenges as well.
Security is a huge one.
A researcher at Meter Vibe coded an app for orchestrating agents, running it on a personal cloud instance and making it public.
It had, as they described later, a fail-open vulnerability that silently disabled authentication.
An attacker got the model API key and used roughly 600,000 of donated credits over three weeks without anybody noticing.
Meter now requires an additional security review before anyone publicly deploys an app.
Curative shift to its own CRM also dramatizes another challenge.
Even when you get rid of something like Salesforce, legal obligations in how a company handles personal incentive data don't go away.
Now they shift from that third party whose job it is to manage them back into the company as well, which might be worth it, but creates its own additional type of overhead.
So, what are some of the green flags and reasons to consider going out and experimenting with building some custom software?
First of all, it's pretty clear from these examples that it's much safer and has less risk of unintended consequences if you are the only user.
Another compelling reason that people are finding to experiment is about how every software vendor is increasingly trying to manage the way that its users' agents interact with it.
Many people are increasingly dissatisfied with being forced into using their software vendors' agents and instead simply want to use their own.
This, I think, will become an increasingly important reason why people go out and experiment with things.
A third common thread that I'm seeing in a lot of the software that people are getting most value out of is that when you squint at it, it almost looks like one subtle notch up from a workflow that might have previously simply lived in Claude Code or Codex.
I'm thinking of both the examples from Dan Shipper's Every Team with their thumbnail builder, as well as Claire Vaux's How IAI podcast studio, where all of the things that they're doing in this custom software are things that as a content creator, I do versions of in Claude Code and Codex, but which those teams have found having a custom interface for and user experience around improves the process in some meaningful way.
I wouldn't be surprised, especially as the new mono thread paradigm gets more and more dominant, if one reaction to that is people realizing that certain parts of their workflows would actually benefit from this sort of UX layer.
What I mean by the mono thread paradigm is that if you haven't tried Claude Code's projects features yet, it's different than the way projects used to work.
Projects used to be basically a folder of all your sessions related around a particular theme or topic.
Those older versions of projects had shared context and files, and it was basically a way to keep your brain and folders organized into different categories of work.
Projects in Claude Code, in some ways, do the same thing, where you initiate a project for a specific set of work, but what's different now is that all of it runs from a single managed thread, where you are primarily interacting with a coordinator agent that is managing dozens, hundreds, or even thousands of sub-agents that are all interacting with different threads.
So in any given minute, you might have five or six threads going at once, but you're not switching between different session windows for each of those threads, you're just recalling them with your coordinator agent.
Earlier today, I was talking about three different AIDB episodes I was planning all at once, and I was able to do that because the coordinator agent was the one behind the scenes, keeping all of that work separate.
Now, this, I think, is a major upgrade and will become the standard-based paradigm for interacting with your agents.
But for a lot of the type of repeated work, like the sort of thumbnail review and improvement that is happening in both Dan and Claire's examples, that don't worry what's going on behind the scenes, just talk with me, the coordinator sort of experience might leave a little bit too much on the table.
Now, if we want to take some lessons for what people have found so far, even when it comes to tools that they've built only for themselves, some of the takeaways are: one, try not to put the model in every action.
Remember, that's what caused one person to abandon their personal CRM because every update going through the model meant that it simply took too long for all the information to get back to them.
Another recommendation is to have a standard set of processes by which you test how new model updates changes the ways that your personal custom software works.
And when it comes to building software that's closer to the Gardner paradigm than the Butler, the big meta takeaway is a reminder to treat it not like an ephemeral or disposable piece of personal software, but as something that has to be managed and reviewed with higher shared standards.
Shared tools, whether they're built by you or your team or not, need an owner.
They need a process for reviewing before changes to those tools ship.
They need documentation that allows others to come into those tools and use and modify them.
They need sources of truth with history to resolve discrepancies.
And they need security and governance reviews so that they're not exposing the team to more risk.
So where do I think that this nets out?
I think that we were generally correct to move away from the idea that somehow the ability of AI to build software meant that we were all of a sudden going to replace all of our SaaS tools.
There are simply too many challenges, too much overhead, too much maintenance, too much risk, too much additional work that has nothing to do with your actual work for most companies to want to be willing to do that.
Now, whether the fact that we could do that changes the pricing is a totally different question, but I think that we will in general have the category of SAS with us for a long time to come.
That said, I do think that we are in for an absolute flowering of custom software experimentation for both individuals and small teams, especially.
Sometimes those small teams will just be small companies, other times they will be small teams within bigger teams.
But I think as you think about this, it very much feels to me like the type of software that people are building and getting value out of is almost closer to an advanced interface for agents than it is to how we might have once thought of software.
The guts powering all of these systems are agents doing things in the way that agents do.
The software that we're talking about is in many ways a better system for managing those agents.
That's why I'm arguing that a lot of the valuable custom software that we build will be around repeated workflows, where the default settings in our harnesses like Claude Code and Codex simply don't fit the regularity of that process.
And I don't think that that will just be for individuals.
I think in fact that in many cases, software will be built explicitly when an individual is trying to share the workflows that they've dialed in with their agents with other members of their team.
Right now, for example, as I figure it all out, I am managing end-to-end 100% without anyone else the entire animation and b-roll pipeline of the new How We Got Here podcast.
But at some point, I have a whole bunch of editors who are going to be brought into that process.
And it's not necessarily easy to do that in some shared cloud harness space.
In fact, I think it might actually be easier to do it in a custom built home where we can all be interacting with the same agent, but from our different vantages.
Anyways, I think it is going to be a very fertile time for experimentation.
And please do keep sharing with me what you build when you build it.
For now, I hope you're coming off this episode with some new ideas.
And that's going to do it for today's AI Daily Brief.
Appreciate you listening or watching, as always.
And until next time, peace.
