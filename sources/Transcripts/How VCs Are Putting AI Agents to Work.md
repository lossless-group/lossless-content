---
title: "How VCs Are Putting AI Agents to Work"
youtube_url: "https://youtu.be/Far1CjLJgXY?si=QmVQXLpF8lNzwCbv"
channel: "Venture5"
date_published: "2026-10-14"
duration_seconds: 3379
thumbnail: "https://i.ytimg.com/vi_webp/Far1CjLJgXY/maxresdefault.webp"
platform: "youtube"
language: "en"
transcript_engine: "supadata"
date_transcribed: "2026-12-03T01:37:46.128Z"
date_created: 2026-12-03
date_modified: 2026-12-03
---
[Media Site Link](https://venture5.com/the-playbook-that-writes-itself-and-other-ways-vcs-are-putting-ai-agents-to-work/)
# How VCs Are Putting AI Agents to Work

> Yohei Nakajima starts every morning by asking an AI agent what's on the day's agenda. Untapped VC runs on a set of shared repos, including a "firm OS" that reads the team's notes and LP communications and updates the fund's playbook as decisions get made. Most of it was set up by talking to Codex during a two-week RV trip.  In this Venture5 and GoingVC virtual event, made possible by our friends at Carta, John Gannon sits down with Yohei Nakajima (Untapped VC), Lindel Eakman (Eden Road Capital), and Scarlett Pierce (Carta) to talk about how fund managers are putting AI agents to work right now.  Yohei walks through the full agent system, including the meta repo that runs health checks on everything else. Scarlett demos Carta's plugins for Claude, from the Carta Home dashboard to Carta Workhub for fund operations, and shares how one fund manager turned a week-plus of quarterly reporting into a single prompt. Lindel explains why a GP's AI story only counts in diligence if the GP can show it, and why sharing what you build in public helps with fundraising.  If you run a fund or invest in emerging managers, this one is worth the hour.  🔗 Full Recap: https://venture5.com/the-playbook-that-writes-itself-and-other-ways-vcs-are-putting-ai-agents-to-work/  🔗 GoingVC: https://www.goingvc.com 🔗 Carta: https://carta.com  Mentioned in the session: Yohei's write-up on the repo-centric approach: https://x.com/yoheinakajima/status/2085784422339768686  *This content is for informational purposes only and does not constitute financial, investment, tax, or legal advice. Consult qualified professionals and advisors regarding your specific situation.  TIMESTAMPS  0:00 Welcome and housekeeping 0:49 About Carta, Venture5, and GoingVC 2:38 Meet the panel 4:38 Why agents got so much better this year 5:57 Yohei's agent system: chief of staff, personal memory, work ledger 8:02 Firm OS: a "flipped playbook" that updates itself 9:13 Can agents handle a 100-page LPA? 11:36 Why most GPs don't know their own LPA 12:42 Carta's bet: plugins for Claude over in-app agents 14:27 Demo: the Carta Home dashboard inside Claude 16:20 How fast Carta's product is changing 17:59 Letting agents move money: permissions and security 20:06 How LPs diligence the AI slide in a GP's deck 22:37 AI, analyst roles, and a 20% drop in analyst comp 23:44 Filtering cold inbound with AI 25:01 Using AI to automate learning and networking 26:15 Why learning in public helps GPs raise 27:41 Customer story: a week of quarterly reporting in one prompt 30:22 What Yohei refuses to automate 31:35 Buy vs. build: portfolio metrics collection 33:11 How two mega-firms' IR teams differ on AI, plus a tip for emerging managers 35:01 John's Venture5 workflow: CRM auto-drafts and a dinner-invite skill 36:20 Is it worth switching to a newer model? 37:53 Health checks: the meta repo that watches everything else 39:00 Built on a two-week RV trip 40:02 How to get started with Carta in Claude 41:59 Demo: Carta Workhub for fund operations 44:47 When you can't keep up with your own agents 46:09 Where to start: connect your tools and keep a repo 47:32 Inside Carta's marketing OS 51:33 How GPs should guide portfolio companies on AI 53:59 GPs incubating companies and building side gigs 55:40 Thanks and wrap-up   PANELISTS  Yohei Nakajima, General Partner, Untapped VC Untapped VC is an early-stage generalist firm that builds and researches at the frontier and invests at inception. Yohei open sources a lot of the firm's tools, including BabyAGI, one of the early projects in the agent space.  Lindel Eakman, Founder, Eden Road Capital Lindel left Foundry last year to start Eden Road Capital, which invests in emerging managers as well as secondaries and directs.  Scarlett Pierce, Product Marketing Lead, Carta Scarlett leads product marketing for Carta's investor products, including Carta's plugins for Claude, and has been at Carta for four years.  MODERATOR  John Gannon, Founder and CEO, Venture5   Venture5 connects and empowers tens of thousands of founders, funders, and operators across the global VC ecosystem. Visit us at https://venture5.com

[Watch or listen at the source](https://youtu.be/Far1CjLJgXY?si=QmVQXLpF8lNzwCbv)

:::transcript
[00:00] If you have uh any questions as we go, feel free to pop them in your uh chat or question window. Uh not sure exactly what button that would be, but there is something on there where you can kind of raise your hand and let folks know. Matteo, great question. Uh will the webinar be recorded and shared 100%. We're going to do a recap post YouTube. Uh it'll be on LinkedIn.

[00:24] Uh and we'll drop you an email as well, so you won't be able to miss the recap. We'll make sure that you get it. I know our panelists are are really excited to kind of also hear what uh you and other folks are doing in this area in terms of this intersection between AI and VC. So if we go to the next slide, the usual disclaimer uh this is not investment advice recommendations etc.

[00:47] Talk to all your legal and financial adviserss. In terms of uh how we are able to put this on uh it is due to our friends at Carta. So we have Scarlet from Carta who will be on our panel as well. So Scarlet uh if you want to share uh who Carter is for those who may not know. >> Yeah sure. So Carter is a software company that provides products across the private capital ecosystem.

[01:13] Um we support founders with our cap table and equity management products and we support investors across uh a range of products uh which all connects into a fund ERP including back, middle and front office products for um private capital firms in venture capital PE private credit all the way from emerging uh managers up to established funds.

[01:38] And I'm really looking forward to talking to the group here today about how Carter specifically is thinking about building for today's uh managers and the fund managers of tomorrow. >> Awesome. Thanks, Scarlet. And then Venture 5, if you are new to our world, uh this is us. This is what we do.

[01:56] So we connect and empower tens of thousands of founders, funders, and operators across the global VC ecosystem. every month we do it through our live events or virtual events like this and uh we also have uh a number of of partners and and related companies and one of them is going VC.

[02:18] So we're super excited to partner with going VC a company which I co-founded and uh really what we do is we help members develop knowledge, experience and a network so that they can work in a venture fund or start their own. We've had a thousand plus folks go through the program over the last decade.

[02:32] uh super proud of what the team has built there and really excited to collaborate with them on this. So without further ado, uh let's meet our our panelists. So uh we'll go left to right. Lindle, why don't you uh why don't you jump in? >> Thanks Sean. Hi everyone. Lindel Eken with Eden Road Capital.

[02:52] Uh recently from Foundry, I left last year to join uh to really create my own fund and firm where we invest both in emerging managers but also secondaries and directs. I'll pass it to Yohi. >> [snorts] >> Thanks, Lindle. Uh, I'm Yohi with Untapped Capital. We are an early stage generalist venture firm that builds and researches at the frontier and invests at inception.

[03:15] So, we open source a lot of technologies to learn about them faster and through these projects meet founders and we've built projects like baby AGI which was early in the agent space and a lot of the stuff we build are actually internal tools. So, uh excited to share some of our learnings today. Amazing. Yes, I I refer to you as the most AI pill GP I know. So, no no no no no no pressure.

[03:37] And then Scarlet, you gave the Carter overview, but what about your specific role at Carta? >> Yeah, sure. So, um I lead product marketing for C for Carter's investor products, um which includes Carter's plugins for Claude. Uh I've been at Carter for four years. I'm based in New York, but today I'm joining from San Francisco, which is where our headquarters are. Fantastic.

[04:00] And I'm John Ganon, founder and CEO of [[Sources/Media/Venture5]]. I'll be facilitating the conversation. Uh although I think most of the conversation will come between our panelists, which is uh which I'm super excited about. One more thing that I should mention is uh we will probably flash a couple of of demos during this. So uh you know, sort of stay tuned. Yo is going to sort of peel back what he's built.

[04:23] Scarlet was just showing us in the green room a little bit of of the Carta AI stuff which was was really cool. And uh I have uh something that I ginned up and clawed uh this morning that shows a little bit about the inside of our workflows with Inventure 5. So uh yeah, why don't we start Yohi? Uh you know, you're you're sort of on the bleeding edge of this stuff.

[04:47] Um you know, what is sort of the latest and greatest in terms of what you're seeing? You know, everyone's talking about agents, uh assistants, etc., But what are you particularly excited about like right at this moment? You know, Wednesday, October 14th. >> I mean, this year the agents have gotten so good at doing longunning things. The infrastructure is there to let them run in the background.

[05:12] Um, and you can connect them to most tools. Uh I think today one of the most exciting things is you can use off-the-shelf agents like Chachi PT, Claude, Gemini, Muse, Crockbot connected to your existing systems and get so much done. And our system today is really just an evolution of you know what I just described. >> Awesome.

[05:33] you know, uh, before we we hopped on, I was, uh, mentioning to to Lindle, you know, again, when I was talking about you, you know, I really think of you as an AI pill GP. You've built a lot of of cool stuff. In fact, if you have a moment to to to tee up that that thing you showed us before, I think that'd be really interesting for the group to see.

[05:54] Maybe we could just >> through some of the aspects of it briefly. Before I share the confusing thing, I I'll say the couple things that really stand out. Uh, one is like I wake up in the morning and ask my agents what I'm doing today >> and it's reliable. It knows what I'm supposed to do. It reminds me of things I've forgotten about.

[06:12] It reminds me of people I need to remind to do things for me, right? It's it's incredibly well and it's very reliable. So, that's one of the biggest things. Two, just the amount of intelligence I can extract from all of the existing data.

[06:24] I had an agent go through all of my emails that mention any portfolio company and I can tell you the the reply rate, the acceptance rates of every intro suggestion I've made to any investor via email and full stats by VC by portfolio company. And it's extremely powerful because I can also then say, hey, this company is raising a seed round, you know, who should they talk to?

[06:46] It'll go through my investor list, pull out the most relevant relevant VCs who I have relationships with. ddup it against people I've already recommended them to and then give me a list and I can just go over that list with my portfolio company.

[06:59] So those are the things that I think you can get to when you really level up your system which mine is a little bigger now but it kind of looks like this. I have uh I I talk to claude chatpt codeex any of my agents. I have a repo based system. So all of my instructions are in what what I call repos. And that's that's what I call like a firm OS is kind of our core repo.

[07:24] My chief of staff has all the instructions on how all my agents work. So if I talk to grock, it'll look at my chief of staff repo and understand how it's supposed to act as my chief of staff. Has all the instructions and pointers to the other repos. My personal memory is is what manages my tasks.

[07:39] It look it's looking at my emails, my calendar, my granola notes which capture 90% of my tasks and it also looks at what I call my work ledger. A work ledger is just a synced memory of all of my agents. So if I work on something on chat GPT, I flip over to Claude. Claude knows what chat GPT did.

[07:56] I that that allows me to use a whole bunch of agents in parallel and continue to stay on top of which ones are the best at what. The firm OS is kind of the the core repo for our fund. It has our policies, processes, and it's actually what I would call a flipped playbook. People think of a playbook as something you write down and you follow.

[08:17] But that's almost like the waterfall method of development. For a VC fund and for a lot of organizations, the playbook changes all the time as you make decisions. So the way we've designed it is it's actually sucking in our notes especially our internal notes and LP communications and extracting the decisions that it can infer we've made and updating it automatically.

[08:37] So when we so so it knows who our you know who who does our um audit but it knows be and it knows because it know sees all the emails where we've communicated with our auditor and if we start talking to a different auditor it will capture and say hey on this date they started considering another auditor on this date they switched and that that's not something we go into the firmos and write but we've designed it so it's extracting and rewriting it and we have separated the extraction from authority so it's suggesting things to me and then I say yes that's correct I'll pause for a second there before I move on because I just just did say a lot.

[09:10] But if you want I can just wrap this up and move. >> No, that's great. That's great. It it spurred a question and then you know this sort of starts to get to to Lindle's side of the universe. You know the LPA, right, is is a super super important document, right? In terms of how the firm is run, what investors can expect etc. >> You know, and that's like a 100page document typically, right?

[09:34] It's it's a it's a it's a beast. So, how do you ensure that? And and maybe, you know, maybe AI can't can't really do it yet. Maybe it's too hard of a job, but yeah, how do you sort of get the bits of the LPA and kind of embed that into these different agents and AI operations? >> Yeah.

[09:49] So, this is a newer design we've had and I think this is actually, you know, probably about six months ago, the company brain idea came along and I did explore that.

[09:57] The challenge with the company brain is that each like each employee has their own agent that they work with and they kind of need their own memory and then when you try to get them to share memory there's ddup issues um kind of like leakage issues that are difficult. So I've stripped that idea of building a company brain. The goal of a operating system is to point at where the real data lives.

[10:20] We don't try to repeat the data. So our firm OS knows where our AP LPA is stored and the important information that the firm OS needs. It's extracted and it's in there, but it points to what page on the LPA, it found that information and it only pulls in the stuff that I say I want to pull into the firm OS and it can always go to the LPA to look at it.

[10:39] And similar to like the relationship OS and co-investor intelligence LP operations or even our deck and data is effectively a projection of our firm OS because everything we're sharing to LPs is just what we've decided internally. we just filter it and or reorganize it for LPs. But but we still use a CRM. We still use Carta and that's where our real data lives. We still have a PDF LPA.

[11:02] That's that's the truth. And the operating system points just explains to the agents how to find what information where and which one is the most up-to-date one that they should look at. And that's makes it a really thin layer and allows us to leverage tools like Carta. And I know I'm sure we'll get into it. Pakard has continued to increase the ability for agents to engage with them.

[11:20] So have our banks. We have a tool called payment that's helping banks do wire. So right now banks are read only but eventually we might even be able to ask our agents to like manage the wires as well. And so this allows us to leverage all the advancements happening across the tools uh just with a thin layer explaining agents how to use those.

[11:36] >> John, I think you bring up a good point with Yohay that most GPS actually don't know their own LPAs. Like that's my experience is because they're not trained as attorneys and they don't review it carefully and they trust their attorneys, whoever they are, to sort of negotiate the best deal and they move on and start making investments, which is sort of normal.

[11:55] That's that's what you should do as the human. But now with the ability to summarize LPAs, I for example was doing something over the weekend that actually tripped a wire in my in my LPA.

[12:09] And um happily I have someone that works for me that was a six-year attorney and he and he flagged it and and that's great, but I think it's really important that you're able to run an agent against and really get to the nitty-gritty of all of the actions you're about to take.

[12:28] It was fine from a business perspective, but we did have to get an approval from an an underlying LP for us to go ahead and make this investment, you know, the next morning. And so being able to catch something like that is a perfect use case for something like Yay's design.

[12:44] >> Scarlet with what Carta has built and uh you know feel free if you want to pop up a screen and kind of show folks what what is there because it's it's pretty interesting based on what you had showed us in the green room you know sort of how does that um what y'all have kind of address some of those challenges.

[13:03] Yeah, I think uh Yohi's diagram really pays off the the bet that Carter has made about where the um where the market is going and where investors are going to want to do work and and run their funds. Something that we've seen most fund admins or a lot of tech forward fund admins and I guess most software companies in general doing in the last uh six months is is two things.

[13:31] One is releasing an M MCP. we've got a connector, plug your data in, go crazy. Uh we definitely see this as a starting point, not an end point for how we can help fund managers. And then the other thing uh that a couple of our peers are doing are building um inapp agents.

[13:50] So an inapp agentic experience whereby the users are still locked into the original software's app uh and those owned experiences and their their team's road map rather than you know putting the tools in the fund manager's hands and allowing them to define and customize their their own road map. And so um that's why we've released the the Carter plugins for Claude.

[14:15] Um I'll show you what it looks like actually. Um this >> Yeah, while you're Oh, there we go. >> Yes. Sorry. What were you gonna say? >> No, no. Uh please talk us through it. >> Okay, fantastic. So, um there's two places that you can uh pull up a dashboard today. Uh you can do it in the Carter web app or you can do it in Claude via this artifact which is called Carter home.

[14:39] Uh you can see here that it replicates the dashboard that you would have in the web app, but rather than like I said it being a a locked UX that you have to follow our predetermined workflows to get the most out of, you can do whatever you like from here. So we've organized it in terms of what we think that you're likely to want to see. We've got capital activity up here.

[15:03] Uh you can hop into here and you can send uh reminders to your LPS for anyone who's outstanding who needs to be paid uh who needs to pay in. Sorry. See there. Um and then we've got dashboards uh that again we hear fund managers um uh referencing the most and and and wanting to look at the most.

[15:22] But I think the mo the the interesting thing is what you can do from here because you're working in an AI platform rather than working in the web app which is that you can start a conversation with [clears throat] Carter uh through Claude and you can use the power of Claude or another AI agent to have a conversation to run an analysis to ask questions uh of your Carter data.

[15:48] Um, and what Yohi said about Carter being the the warehouse. It's still the it's still the source of truth, that's definitely what we see as um as our value to customers and our moat to protect.

[16:02] But what we're doing on top of that is building these um these pre-esigned experiences that bring all of the uh intelligence of of Carter and how we know that fund managers like to operate but having that as the as the beginning rather than the end of what they can do with with their data.

[16:20] Scarlet qu I mean question for you maybe it's just a bragging point for you is is just the rate of change of of your own product >> and and even [clears throat] whether it's 3 months 6 months 18 months you know even the four years you've been there >> I I [clears throat] have to think it's been almost convex just it's the the rate of change in product because I remember e-shares when e-shares was formed so you know a long time ago now.

[16:45] >> Yeah. Yes it is.

[16:48] uh you can barely recognize the company from January let alone last year or or back when I joined and it continues to accelerate and my role as a product marketer has changed a lot there's no there's no traditional launch motion where you have uh even a road map and you know what's going to happen 6 months from now and really like I see the function of my job as getting the value of what our engineering team is building into the hands of customers as as quickly as possible the skill director tory that you can see here is a great example.

[17:20] This is growing on a daily basis. This is essentially just an inventory of all of the different uh skills that we've built that we've packaged up in the in the plug-in. Um and we add to this on a regular basis. We also posted in this uh we post relevant updates in our news feed down here.

[17:36] uh so that those who are connected to the um the Carter plug-in and I believe that Yohi is connected to the the Carter MCP so is uh is on this journey as well and can also share his experience but uh that that uh the latest and greatest what we're doing is being surfaced to the people that um are going to get value out of it as quickly as possible. >> Let's uh let's think of that payment piece.

[18:01] Yo, you alluded to one of your port codes, Payman, right? That can facilitate payments >> and also uh you know, I know Carta has the ability to uh to help move money. So, I'm curious like how how this evolves in say the next 6 to 12 months. How close are we really to you know letting an agent uh you know move money around?

[18:24] And then from a Carter perspective, yeah, I'm curious, Scarlet, uh, how the team thinks about the, you know, the the sort of security aspects of that. I mean, I know we've all like flung around some PDFs related to capital calls with bank info and it's like definitely very inefficient and and and not super secure.

[18:41] So, what's the opportunity now for GPS to actually make that process maybe more secure with the help of potentially? >> Yes. I mean, I'm sure everybody saw the viral LinkedIn post last week about the um the CEO who accidentally posted his personal account balance to a to a Slack channel.

[19:00] Uh so we know that there are um there are a lot of safeguards and controls that we need to we need to have in place. Um certainly a way that we think about this is being very intentional with permissions. uh when you connect uh an MCP to your AI instance whether it's claude, codeex, GBT um the first thing that you should do very rigorously is go through the permissions.

[19:25] What can the what tool calls can the agent do on its own? What can it do only with express permission? What are oneoffs? Um we also take a lot of uh responsibility as a company for protecting the edge cases for the people who maybe aren't being uh particularly conscientious or have overlooked those sorts of things.

[19:45] And so user permissions, which is a software problem as old as time, is as important as as ever and is definitely something that that we're thinking about as we roll out more kind of read and write uh activities where you're not just like pulling data into your uh um into your AI platform, but you're like actioning uh uh on the other end of that.

[20:06] Lindle, how do you uh as an LP, how do you you know, there's sort of like, and I'm sure you see it in a lot of decks, right? You you have GPS who there's a slide devoted to like here's like the AI stuff we do and of course it's got like a cool name and and and all of that.

[20:27] So, uh, you know, how do you sort of look at that now that it's in every deck and how do you really in diligence sort of vet out like this is a thing that gives them an edge versus it's like a thing that they're doing that everyone else is doing?

[20:38] >> Yeah, it's it's interesting and and with the rate of change kind of that that that question I threw at Scarlet, it's it it over the course of the year, you're going to get a different answer from the GPS because they're all building really quickly. But but at the highest level, it's kind of table stakes now. Um you know, I was visiting with a couple of GPS.

[20:59] I I generally invest in early stage, maybe fund one, fund two managers. Like those are the new relationships versus a few existing like access managers that I've I've continued investing with. The difference is amazing. Um and the and the variability is amazing of the underlying individual solo GPS especially.

[21:17] They may be great in network and they may be great investors, but at this point if if and I met with one last week who I think has a really interesting portfolio in their fund one, but they're really not getting leverage out of AI. And to me, that's just sort of a a showstopper at this point because you have to have workflows that allow you to get leverage from from an amazing resource.

[21:39] And and I think you you lose bandwidth and and leverage immediately if you're not engaging with AI. Uh on the other hand um I recently invested with a manager who had left an existing firm. Uh she had taken the time to really invest in her workflow system a lot like what Yay's shown there.

[22:00] She has a number of interesting agents that give her specific leverage in certain areas that traditionally an analyst or two or three or interns, you know, would have given you, but so much better now with AI that you have to look for how are they how are they spending their day because a VC really their their big limitation is time and how do they get the most leverage out of their time and their relationships and their talent network.

[22:28] with that without investing in those and without using them for specific examples I sort of discount it all immediately um if they're not if they can't show me rather than tell me the uh the analyst point is super interesting I think that they're kind of using it to replace I feel like if you sort of rewind back in the early days of applying AI I did at a VC you had folks like signal fire right who were folks like who kind of like pioneered that that really Right.

[22:57] But you needed a bunch of PhDs and you know, you needed a really deep bench of of specialists to to sort of build and operate that stuff. You know, we run a VC compensation survey this uh will be our ninth year of doing it. And last year for the first time, we saw analyst comp just like go off a cliff, 20% drop.

[23:18] And so this was really the first year you know it's sort of coincident with a lot of the model improvements I think that like yeah there is pressure on that sort of layer of the the talent stack in in venture.

[23:29] So u and I've I've for the first time over the last you know year and change heard GPS literally say we will not need to hire this person that we had planned to hire because we have built all this tooling uh around us. I think there are some structural benefits for GPS too and maybe for the the industry at large in that VCs are intermediaries like we're always sort of who's touched us last.

[23:57] We're a lot like you know banks and and traditional investment bankers trying to remember who who's hit us lately. And I think having a a structural way to both remain in contact and as Yohi said know who is your best referral source. Know where it's coming from. know that you said no to everything that came from that person. Maybe they're they should sort of go down in your filter.

[24:20] I think the other piece of it is it can have you grasp the longer tail of opportunities. Even in my role, I have endless inbound on the directs side of things. How do you know where to spend time on that? Well, historically, it's always been warm referrals. Now, you can have a filtering system that incorporates a lot of other knowledge. It's not up in your head.

[24:41] and may bring may surface some of those opportunities. And I'm hearing that consistently from a lot of the GPS that they're actually spending more time with stuff that was cold inbound because they're able to filter it differently than they ever would have. I think that's a really positive thing for us as we try and you know put capital behind talent.

[25:02] >> If I can if I can add to what just Lindel said, I think so so on the upside 100% on being table stakes, right? like being able to get pulled data out of an email and make sure it's in your CRM.

[25:12] stuff we should have been doing probably were doing a little bit of making intros we were already doing we can do more of right um ideally that the amount of time you spend on operations shrinks so you get to do more stuff on the other side right going deep and learning about a technology or industry and what's great is if you use AI to do it they'll remember that you had that so when you when you bring these companies you can say hey what what do I think about this company can you reflect back on some of the earlier research we did so then you're leveraging that extra time to go deeper and actually think more.

[25:42] And then the other one is also just like branding and marketing. I think that's worked really well for me. I mean, not just, you know, I did a music video the other day, but honestly doing open- source research publicly like Baby AGI. Uh, two weeks ago, I I I'm ranked on a little model benchmark after Jev came out on ImageJet.

[26:00] And those kind of things create really strong connections with founders because they see that you're interested in the same kind of technology they are. And I think that's really the the extra opportunity for GPS is not just automating the ops. It's like automate the the learning and the and the networking.

[26:15] >> You didn't mention like the reason I know your name is because of your early sharing of your learning in public and that's the reason we ever got connected is because of of you built a brand around being you know early in AI and >> that's much more powerful than parsing your email faster. >> Right. Right. Totally.

[26:36] and and but I think it's important too to know that LPs are paying attention and the way to get their attention is to is to share and is to share ideas and and because LPS generally are addicted to learning because they get to learn from everyone founders and and VCs including in private equity and credit but you know in VC there's constant learning that happens and and I think that's a trick to fundraising for for GPS is to share and share publicly Um, in my role, I get to sort of benefit from the work GPS have done and to have them share some of the systems they've set up and sort of crib on other people's homework, especially in a in a world that's moving so fast.

[27:20] I think that's a that's an interesting nuance for the GPS that are listening. >> I would add that share a lot publicly, share more privately to LPs and tell people that you're doing that.

[27:30] Yeah, >> I'm pretty sure we have some LPS who signed up just because of our regular AI sessions, but you know, when you're raising fund one or two, like you got to do what you got to do to just like get yourself out there. >> For sure. Scarlet, to to build on that, is there an example either, you know, that you can put a firm name next to or not, right?

[27:49] Um, you know, I know sometimes it's sensitive, but where they've to Yo's point really used the the Carta AI capabilities to get get leverage enabling them to do something that's like much higher value. So, not just about the time savings, but like what did it open up for them that they were able to do that they they couldn't do before?

[28:08] Yeah, I think that um the example that that I have really ties into the uh topic we were just covering about like displacement of talent or displacement of work between kind of traditional roles within a um within a VC fund. Um a customer of ours, Kyle Rogers at the at the Delta V fund used to have a whole team of people doing his quarterly reporting. It would take a week plus.

[28:33] they were building manually in 28 spreadsheets so across all their funds and SPVS. Um when he first started working with Claude, he was feeding the uh the data in spreadsheet by spreadsheet. So he was still plugging uh an offline and an online source together. Um it was it took days. So it was a it was a it was a big time saving.

[28:55] Um but then once he was using the Carter plugin and particularly the form ADV skill to do the work uh and it was pulling the data straight from the data warehouse so from his Carter account um into Claude uh it was a single prompt. It was a hard to imagine but it was a oneshot exercise uh because we know exactly what he wants.

[29:19] we've got all of the context of how fund managers in general, but how delta V in particular uh likes to complete this exercise. And so he was then in a position at looking at weeks of work that has disappeared um from the t from the plates of him himself and then also multiple people on his team um and to the points that have already been made.

[29:44] What that unlocks is a lot of like higher value work, a lot of strategic thinking.

[29:51] uh going deep as you say Yohi on um particular industries whether it's something they're established in or a new industry that they're breaking into and then also doing hightouch nonscalable uh stuff which is LP relationships right like uh developing and improving uh your relationships with LPS is not something that we would recommend automating don't try and create a virtual equivalent of the coffee chat anytime soon um but Uh actually as as as Yohi was talking through uh his diagram earlier, a question that I actually have for for you Yohi is where are you where are you refusing to to outsource like what are the things that you're like fiercely protecting as as human?

[30:33] >> Oh, that's a great question. I have this I I I think with AI you can automate anything and I think what that means is that what you decide not to automate is is what like your brand's identity, your company's identity. For us, it's it's the decisions and relationship building. We I'm okay to use AI to filter companies that are clearly not a fit.

[30:54] But if they're possibly a fit, I don't use AI to score them. I will look at them myself and even just take a quick moment because like that's that's really my role, right?

[31:02] All the decisions have I do all the research, but ultimately I don't actually even use AI to score companies because I just want to like because I think it biases me in a way that I don't want and I so decisions are mine and also relationship building.

[31:13] there is a a gray area of the scaled relationship building that I do try to do with kind of founders at large because that I think I do think that is a role of a VC but again that's very different from relationships with portfolio founders and relationships with LPS and again even within that though there is I think an acceptance of some automation as long as it's clear that it's an automation >> if it's like if I'm sending you some you know >> we uh we started using I built an internal portfolio metric kind of tool that was really good at kind of capturing all the metrics uh from emails and notes.

[31:49] Um I ended up actually switching over to a tool called Cura. It's at cura.inc, which is great. Um I actually ended up joining as an adviser and gave them all my ideas and then they've just started building all the features I had. But one of the best features in there is uh metric collection. I can actually send an email to all my portfolio companies asking for metrics, which every VC does.

[32:10] But one of my biggest pet peeves in doing so was asking a founder for metrics. when you had them. And one of the greatest things about this tool, for me at least, is that the the update email says, "Here's the latest metrics we have from you and the date we received them. Please respond if you if there's any changes. And if they respond, it automatically updates our system."

[32:29] And the response rate is significantly higher than if you send an email without the metrics. And I think like that's a great example of of a I forgot how I landed on this, but yes, an example of a biverse build, but also >> it would be remiss of me not to mention that we have a data collection feature as part of our >> I would not be surprised at all. I I started using a little while ago.

[32:52] So we'll we'll let you guys I'll compare both. I do that a lot. >> Yeah. I mean, >> the density of information in emails has gone up so much more that I actually I like I don't mind my email as much because there's not so much back and forth and you and you and you scrape away some of the the nonsense out of it.

[33:08] John, it might be a good tea for you to show your workflow in a sec, but the I just want to come back to the the LP relations piece of it. Um, I was sitting uh with someone that leads uh leads leads fundraising for one of the very large firms last week and someone on his team uh went to another one of the very large firms and super interesting the disparity of systems between those two.

[33:34] I mean these are the mega platforms and how the the investor relations team is or is not using AI right now. And I think that is like that is the opportunity for brand building. That is the opportunity for connection if you can be forward on this. And and I know I can't name the two firms but the one that's using AI is accelerating on on a capital raising and brand building exercise right now.

[34:03] And the other one is not. >> Yeah.

[34:06] The IR piece uh is interesting as well because I think and this is very tactical and not necessarily AI related but I think it's important for the emerging managers at least from what I've seen and you know would love to hear y and and Lindel and uh Scarlet as well you know I I think emerging managers when they're raising money they there's a lot of like note swapping with other GPS and with LPs but um IR folks they're 100% focused on talking to LPS Right.

[34:36] And even if uh you know a fund may be ahead of yours in its life cycle, they have an incredible lay of the land often times about who's got a mandate for your type of fund, who's out of market, all those sorts of things.

[34:50] So, uh just a little, you know, I would say a tip if you're an eg manager raising money, which if you're an emergency manager, you probably are because it can open up a kind of a new pocket of LPS potentially. So, Lindle uh gave me a little cue there uh to show my show my workflow. So, um we have a heavily batch based uh architecture that I just run on my laptop.

[35:14] Uh it's very focused on email and CRM. Uh so, I'm going to share that right now.

[35:20] Um, and and basically what's happening is throughout the day, sometimes it's once a day, sometimes it's every hour, what's happening is my CRM is getting tapped into it's uh autodrafting but not sending emails and I've really gotten it to a point where they're quite good and I I really don't need to make a lot of changes to them. Another place I've seen a lot of leverage is we do a lot of events.

[35:52] We hosted two dinners in San Francisco last week for tech week and having in essence a dinner skill that was figuring out hey who do we need to invite uh you know who sort of fits the spec for the event who do we need to ask to invite someone else because maybe we don't know that person directly and having it talk to uh we use Luma for events and and obviously we have our CRM and email etc.

[36:16] So, you know, quite a quite a few things going on there, but uh we've kind of just built them as we as we go.

[36:22] Um Yohi, this is a question I think um you know, I'd love your thoughts on there's been a lot of talk about this new model, uh Jev, which is good for classification, and uh I switched out one of our uh really classification workflows, and uh you know, I I saw that the results were actually quite compelling. So I'm curious, should people be looking at like swapping jean in in certain cases?

[36:46] Is it going to save them on tokens? Is it going to give them more accuracy? Or is it like don't bother, just kind of stick with cloud or open AI, whatever you're doing. Now, >> honestly, like if unless you're deep, I don't think you really need to is my gut opinion. Like for mo for most people, I say like there's so much you can get out of just mastering Chachi PT or Claude.

[37:05] And I think once you feel like you've gotten close to there, then you start saying like, "Okay, I've been using Chachi Pitt. can claw do or what can Grock do? Just pick one and just get good at it because there's so much that all of them can do that I think a lot of people aren't even taking advantage of. Uh but yes, Jev is great.

[37:22] Actually, there was another one I think it was yesterday from a company called Scaleown which is kind of Jevlike for anybody who's technical here. uh instead of a decision model uh you can do structured output without generation where it points to where the token is in the input and just like spits out those tokens and structured output which is fascinating for extraction.

[37:44] Anyways, I have a whole parallel email extraction running on on top of scaleown's new system um that I set up yesterday. It's it's it's working pretty well. >> Very cool. And how do you just Oh, go on Lendel. Sorry.

[37:54] you had something on your on your deck there that said health checks and and what what is that is that so one of the challenges I've seen from a lot of our GPS is that your skills quietly fail and and I'm curious if that's you know check you know peer review basically from an agent skill checking the other agents >> I I have a meta repo uh that was I think some people wanted to see the whole thing so I'll share the whole thing again >> yeah throw it up there >> I have a meta Meta repo that's responsible for understanding all of this.

[38:27] Like the meta repo has a single job. It's a heartbeat that's tracking how this system evolves and making sure it runs healthfully and lets me lets the chief of staff know if something breaks I need to go in and fix it. And that's super helpful. And then my chief of staff also mostly doesn't do work but assigns work to other chats which allows me to run more things in parallel.

[38:48] When my chief of staff forgets to assign it, then I have to like wait for it to do what it do whatever it's doing. Um but yeah, this is the this is the kind of kind of full and it's constantly evolving as well based on new tools that come out. Um but yeah, that's that's what's great about it. >> How much time do you think you put you've put into this versus do you do on maintenance mode?

[39:06] >> So So this one was a big shift that I I sat like I said I'm going to do this in August and I actually went on this this is a fun side story. I went on an RV trip with my family. We bought one went on a two-eek RV trip. I was some days I was driving 10 hours and I was like what can I work on during when I'm driving and I set up uh someone was asking about where I run everything.

[39:27] All the repos run on my iMac on my computer and I set it up so that I had tail scale running. I had my codeex remote and I had Starlink on my RV.

[39:36] So I actually had this this whole design architecture like set up ready to go and as soon as I got on my RV trip when I if I had downtime I was driving straight for hours I would just talk to Codex and say hey I want to you know grab you know can you find my DDQA draft that we did in our drive can you go through that info read me stuff that I think should be in our firm OS and I'll say yes or no and I just was doing that talking to talking to Codeex setting this up uh most of it was that two week RB I think that's probably a great segue to like one thing we were talking about earlier in the green room is like how to get started, >> you know, and how and and versus where you are, yo, I'm, you know, light years behind.

[40:15] But we're building our own because we started playing around with other systems and and we thought that it made more sense for us to kind of have discovery as we as we built our own. And that's been really fun and insightful, sometimes frustrating. you know, how do you get started?

[40:32] And and my guess is that Scarlet has an answer for that of like what's the best way to get started with with Carta, too, >> in regards to taking advantage of it in Claude. >> Yeah. >> Well, the artifact that I that I showed and I'm going to I'm going to share my screen again. Um, is really our recommended route in uh for anyone. So, as soon as you've onboarded, you have access to this.

[40:59] I I just answered a a question in the chat about um does the um does the SOI dashboard does it does it load automatically or was it a was it a custom build? And the answer is it loads automatically. So we've um we've we've set this up in a way that allows you to get started and see value immediately. I think there we go. It is playing ball.

[41:27] Um, as you can see here, you can uh you can you can start clicking around. You can add custom views. So, you could you could say here that you wanted to add a um add a well column. And then from there, you're immediately tailoring your view.

[41:46] Um, I'm not sure if the the demo gods are going to allow me to uh to build this in real time for you, but it really does take just a handful of um handful of uh back and forths uh with Claude to start making it your own.

[42:00] Um I think the other thing that I would I would love to to show we can come back to um the schedule of investments once it's um once it's uh once it's finished customizing is the Carter workhub. Uh so this is where you move from just uh knowing in in claude uh so getting data and insights about your fund and using those to to run analyses to actually doing fund operations.

[42:26] So actively managing your your tasks. So you can see here um we've basic basically replaced the to-do list of a of a fund CFO or maybe a GP in a smaller fund um that might be managed elsewhere might be managed directly in the um in the Carter web app with the Claude interface.

[42:47] Uh so you can set up a a new action uh whether you want to call in call capital, initiate a payment, set up an LP transfer. It prompts you to add the right information, attach any necessary files, and then it sends I talked about permissions a little bit earlier. It sends that information directly back to Carter where your FA team can start working on it.

[43:11] Um, so it puts all of the power of the the Carter platform right into the um into the into the work surface where we think uh that um fund managers, GPS, and CFOs are going to be wanting to spend their time as opposed to logging into a bunch of different apps.

[43:29] Then maybe something else that I'm really excited about uh Gord and AI platforms making possible is the integration of multiple tools that maybe didn't previously talk.

[43:42] Uh because in the past if you had um one company for your fund admin and another company for your CRM and for whatever reason those companies weren't friends you were essentially uh unable to uh set up an API integration to get them to talk to each other to combine different elements of a of a tech stack that you've chosen for its specific and separate values.

[44:06] Uh Claude makes all of that possible. If there's an MCP connection for your email, your CRM, and your Carter account, you can design an entirely custom flow. Uh you can design a view that is not um doesn't need to be pre-ordained by the CPO of all of the various organizations. So I think the um what Carter is building in Claude takes uh takes GPS 80% of the way there.

[44:35] But our real message to to people wanting to get the most out of it is take it and build on top of it. Build that 20% that makes it the the most valuable tool uh for for the way that your fund specifically operates. >> So the the big sort of bright spot on that screen you had was needs action, right? Here are the four things you need to do.

[44:55] So I I have a a I guess the personal problem where now I have that system that I showed you. it's working so well that now I go into my email drafts and I'm like I'm I'm behind like I can't keep up with the machine. So I'm curious yo I'm sure you have run into this problem and I'm sure other folks who are watching listening etc have kind of come across that.

[45:17] How do you like when you're sort of feeling that way like what do you do like how do you adjust the AI or are you doing stuff ahead of time where you don't even get in that situation? I'd be curious how you you handle that. I mean, I think there's there's two questions, right? Like what what you're describing is like, yes, if I fall behind, how do I handle it?

[45:36] Is is I have I'll ask our AI to prioritize it. Just buckle down and just tackle tasks until I don't feel overwhelmed. Like that's what I think that's the solution. Um, if your AI system is is pulling up tasks that you don't even need to do, drafting emails that you don't need to respond to, that's more of an AI tuning thing, right?

[45:55] maybe you should actually have it maybe you should do a session where you sit down and say hey let's tune our drafting a little bit right like give me a couple examples we'll talk through it you take the learnings from that and update my system so that doesn't happen again um I think on one you you asked you know where to start I think yeah start with chachi cloud start connecting all the tools you use and then connect other tools that'll be that you think might be useful for you I'll just quickly plug act akta pro for private market data and then monid monid.ai which is a single API to connect with a whole bunch of APIs.

[46:31] So great for enrichment but there's a lot of other tools like that that you can add to your agent and and the more tools that you can benefit from that you add the more you'll get out of it. I'd say if I were to add one more thing because I saw some questions that I think are relevant.

[46:43] And if you wanted to kind of move over to what I'm doing, I almost always when I start a project tell my chat uh agent to first set up a local repo where you're going to store all of our learning, all the decisions that I make around this project and all like into this repo for me.

[46:59] And then I'll say, hey, okay, now now that I connected all my tools, I want to start automating stuff for my venture fund. Where should I start? And you just start talking to the agent.

[47:08] But as long as you instruct it to use that repo and that repo has instructions to store your learnings and technically chachib or cloud will do it for you but I like the repo because then you can carry that around across agents. Um uh that would be my kind of like medium level tip if you wanted to kind of move one step closer to my current approach.

[47:25] >> Yeah, massive plus one on the on the repos and the like organizing uh of information into into files and folders. Charlotte, in terms of the actual like doing of of your day-to-day at Carta, I'm curious as a as a marketer too because obviously we we do a fair amount of marketing here. You know, what are you using AI for?

[47:46] Where do you where do you personally get the highest leverage because uh you know we have a lot of founders here too and you know they're they're they're looking to improve their marketing, do it faster, do it better. >> Yeah. Um we've built something called a marketing OS. uh functions very similar to how Yohi was describing his firm OS at the beginning of the call.

[48:11] Um where we have uh stored uh the brain of marketing which used to live across um 75 different people and their Google drives and their various document sharing or not sharing settings. It now all lives uh within the OS. You can connect to the OS uh when you want to be drawing on that context. you can disconnect to the OS when you want to work independently.

[48:35] Um, and that's the way that we share um the like big brain work of marketing. Uh, and also the like the the kind of massive amount of intelligence that we've built up in the organization over the past 10 years of of running Carter.

[48:51] personally um well the instruction that that we've taken uh at Carter and and shared with everybody across all teams is if you're doing something more than once a week, you should be finding a way to automate part of the process with Claude. Uh Claude is we're all in on Claude. I'm sure you've all picked up on that by now.

[49:13] Um but uh that is the that is the uh the guidance that we've taken to heart and the way that we do that is we build plugins. um uh sorry we build skills and we package them up and share them either with a with a small local team or a wider team or the whole organization depending on how applicable they are.

[49:31] The thing that's interesting is that this has created a a whole new can of worms around governance uh governance of tools and systems because when everybody can build uh you just have this purif proliferation of uh of things that uh have a high chance of doing a very similar job to each other.

[49:52] Um, and so the the next challenge for us is to figure out um how do we make sure that the marketing OS uh or the Carter OS as a whole is intelligent enough to spot that duplication, connect the right people and refine those skills so they work better um than uh yeah having these having these silos.

[50:13] Something that I was talking to my um team about yesterday is that uh something that's happened in our organization I think is happening in a lot of medium-sized tech companies is uh over the last year we've gone from knowing very well and being very used to collaborating together in various tools to splitting off into to silos to get the most out of AI.

[50:36] And now this next wave is learning how to work together again with AI and using AI as the kind of or using an AI platform as the primary work surface for for collaboration. But it's definitely um it's definitely new territory and I don't expect that uh it'll I'm sure there'll there's something else around the corner in 3 months time that we'll be we'll be tackling.

[50:58] But the last two years is building a very resilient tech workforce is is how I see it. So it's no bad thing. >> Yeah. the pattern that you're talking about, this kind of shadow AI or shadow IT pattern where people are kind of going off using their own tools. You know, I've seen that a couple times personally um in in when cloud was was starting to really take off.

[51:18] I was at AWS and you would see that these pockets of like innovative teams within these larger companies would be like, hey, I got to get some stuff done, right? So, they spin it up and use it and then at some point it is like, okay, back up the bus. Like, we need to kind of wrap our arms around that. So, um, definitely seeing history repeat itself there.

[51:36] Uh, Lindle, I have a question for you in terms of like how how are you guiding or not guiding the GPS that you're coaching and backing in terms of how they should be coaching their, you know, their teams to use AI? Like, is that too many layers of abstraction?

[51:51] you kind of stay out of it or do you um do you see mistakes maybe GPS are making when they're working with their companies in terms of trying to guide those companies and you know sort of where and how to use AI? >> So this is working with their companies versus their internal teams. >> Yeah. So uh maybe there's a GPU back. They have you know 20 portfolio companies.

[52:10] They're probably [clears throat] going to be inclined to at least have an opinion right on on how those companies may or may not want to use AI. So how do you coach them so that they can be effective when they when they do that?

[52:21] >> You know there's a sort of a before and after challenge that you see in a lot of portfolios um that that you know sort of differs the approach that the GPS are giving advice to companies.

[52:36] One is um you built in a prior uh environment and you have a nice business and you have to immediately become AI native and basically rebuild your whole product and you have to rebuild your whole product kind of every six months and and that's that's so different than the DNA or culture of the newer startups that that are just running as fast as they possibly can like a cartoon on a treadmill to rebuild their product on their own time.

[53:02] and and speed is in some ways one of their uh advantages as a as a smaller startup as they sort of build um alongside their their customers. So I I think there's there's the before and after the the the different vintage portfolios that have a different need internally. Um and I would say that I'll just say it. I think there's a big age difference uh among what uh older GPS are generally saying.

[53:28] They're just not moving fast enough.

[53:30] And you know, I've been around long enough myself to see this this technology transition a couple times and and this is such a big one that we're rebuilding the entire stack on top of this technology that I just think people who take the time to invest in learning have such an advantage in their ability to communicate with founders, to communicate with companies what needs to happen now u versus four years ago, three years ago even.

[54:00] and and that's a big change. Um I've seen a number of our GPS do something interesting almost by accident which is they incubate a company. Um the most recent public example is is USV sort of an old guard you know firm um where Mike uh put Super and publicly recently um he was curious and he started building on his own time and it it ultimately ended up being an incubation.

[54:26] I think we're going to see a lot more of these sort of incubated companies. Really, what it is like the meta is an explosion of creativity and we're all enabled to do more among our own personal interests.

[54:39] I know GPS that have accidentally created side gigs that they're they're actually they've created something valuable and somebody's paying them for this piece of software or service they that they were able to automate. So there are like being AI native is is something we used to say being digital native when I first started this in this business.

[54:59] Now I think it's AI native and and often that's just a matter of your willingness to engage with the technology >> for sure. And and real quick I'm a side gig I'm that I'm I'm sort of proud of is you know we built this over a weekend at Venture 5. So I've reviewed hundreds of resumes over the years of people in the industry are breaking in and I have like my own personal rubric.

[55:22] So now Jeff and I have put that into AI and over the weekend you know created a product that that you know was was generating revenue. So you know we've definitely lived this and it's just like yeah it's like how do you how do you sort of go faster right because the opportunity is there you know sort of right here and now.

[55:40] On that note, uh I always love to give people a few minutes back because everyone's back toback in the VC world of meetings, etc. So, I wanted to give uh a really special thank you to Carta and Scarlet. Uh thank you so much for supporting our work here at Venture 5. Yohi, uh it's always awesome to do this. We've done a few of these now, so uh I can't wait till the next one anytime.

[56:00] And Lindle, uh a newer a newer friend in my world. Uh read your stuff, you know, as I was kind of growing up in the industry back when you were at Foundry. So also very cool to have you here and uh spend some time with us. >> Thank you so much. It's really fun. >> Thanks everyone. Bye >> bye.
:::
