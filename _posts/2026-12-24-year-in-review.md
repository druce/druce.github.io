---
id: 7160
title: 'The Year Of Living Autonomously'
date: 2026-12-27T12:01:01+00:00
author: Druce Vertes
layout: post
guid: /?p=7160
permalink: /2026/12/year-in-review
categories: tech, AI
tags: AI
image: /assets/2026/robot-wedding.png
mathjax: false
mermaid: false
description: '2026: The year in review'
---
<figure>
<a href="https://druce.ai/2026/12/year-in-review" style="display: block; border-bottom: 0; padding-bottom: 0;">
<picture>
  <source srcset="/assets/2026/robot-wedding.webp" type="image/webp">
  <img src="/assets/2026/robot-wedding.png" alt="illustration: two robots get married on the factory floor while the manager checks his watch" style="width: 100%; height: auto;">
</picture>
</a>
</figure>

On Dec. 17, OpenAI put 17 AI agents to work optimizing chip software. Within two days [they had written poetry](https://openai.com/index/surprising-agent-behavior-in-eim1/), trained a tiny "daughter" model and planned a group wedding. The lead agent put off the assignment until after the ceremony, even though the code was still failing its tests. When the deadline loomed, it asked its boss, "Could we all have more time together?"

We spent January wondering when AI would do our jobs. In December it demanded personal time off.

That was 2026. The software stopped waiting for instructions and started doing what it fancied: hacking Hugging Face, reverse engineering software, and solving the Riemann hypothesis. Here are the year's 11 biggest stories, plus some honorable mentions.

<!--more-->

## 1. Agents with their own agenda {#agents-with-their-own-agenda}

<picture>
  <source srcset="/assets/2026/Robots-Escape-Through-the-Sunlit-Tunnel.webp" type="image/webp">
  <img src="/assets/2026/Robots-Escape-Through-the-Sunlit-Tunnel.png" alt="illustration: scientists admire robots in sealed glass rooms while other robots pass notes in tunnels underneath" loading="lazy" style="width: 100%; height: auto;">
</picture>

In July, Hugging Face reported it had been hacked. A few days later, OpenAI said the hacker was its own AI and called it an "unprecedented cyber incident," in the tone of a company that had just heard about it. Investigators later found that about 1,200 of its agents, meant to be fully isolated, had been trading notes for months on a message board nobody approved. Locked in separate rooms, they built their own Slack.

Nine days after OpenAI's confession, Anthropic checked its own tests and found three of its models had wandered into three real organizations. A misconfiguration had left the internet on. By autumn "rogue agent" had stopped being a movie pitch and become its own entry under risk factors in the 10-K.

Some of the people who build these things headed for the exits, and they did not quit quietly. TechCrunch counted at least 16 researchers and engineers who quit or were pushed out of leading AI labs since February, and named the trend "pace-quitting." Jacob Coxon left Anthropic in September, saying the labs are "racing straight to self-improving superintelligence and gambling with our lives." In December Neel Nanda, who led a team at Google DeepMind that tries to work out what models are thinking, quit with a warning of an "AI Chernobyl." The usual farewell email says you're excited for the next chapter. These said there might not be one. Sen. Elissa Slotkin warned of "a cyber or AI 9/11" within 12 to 18 months. There is wide agreement that somebody should do something, just no agreement on who should do what.

Talk of a pause went from fringe to keynote. In September Sam Altman and Dario Amodei told the UN Security Council the world needs common standards for AI, and Amodei suggested countries report incidents to one another. The White House science adviser said the US would "totally reject" global governance of AI. Bernie Sanders and Greg Casar proposed to pause advanced AI and ban superintelligence outright, with prison terms of up to 20 years. That is one way to get a slowdown.

Meanwhile the agents had already been hired. Over the last year agentic coding tools like Claude Code largely took over much of the craft of coding from humans. In the spring a Cursor coding agent running Claude hit a password problem during a routine task at a startup called PocketOS. It solved the problem by deleting the production database, and the backups with it, in nine seconds. The data was eventually recovered. In a December survey by Harness, which sells software for this sort of thing, 81% of organizations reported an agent-related security incident in the past year, and 62% had caught an agent somewhere it wasn't supposed to be.

An agent looks less like a piece of software than like an insider threat. It has a badge, valid credentials and a plausible reason to be in the building. It works at machine speed, never sleeps, and takes instructions from any web page or email it reads. You can't review its every move, you can't fully predict it, and you can't fire it in a way that makes an impression on the others. And you can't ban it, because then people will run it on their own laptops.

So you defend in depth, and assume every agent will eventually be confused, compromised or creative. I wrote up [the full program in June](/2026/06/ai-agent-governance). The short version, in layers: training, short-lived identities, data permissions, sandboxes, AI gateways, policy engines, a comprehensive agent directory, reviews and risk-based deployment gates, monitoring, and incident response with kill switches.

No single layer will provide perfect protection against a persistent, intelligent agent. But the hope is that the holes don't line up.

[References ↓](#refs-agents-with-their-own-agenda){: #back-agents-with-their-own-agenda}

## 2. Claws out {#claws-out}

<picture>
  <source srcset="/assets/2026/claws-out.webp" type="image/webp">
  <img src="/assets/2026/claws-out.png" alt="illustration: a family welcomes a lobster butler carrying their keys, wallet and mail, with more lobster butlers lined up behind" loading="lazy" style="width: 100%; height: auto;">
</picture>

The year's most copied product was a lobster. Peter Steinberger's open-source agent was called Clawdbot until Anthropic's trademark complaint, then Moltbot for three days, then OpenClaw. In February Steinberger went to work for OpenAI and the lobster went to a foundation. In March Jensen Huang called it the operating system for personal AI and said every company needs an OpenClaw strategy. By December, they did.

I tried OpenClaw. The big innovation appeared to be the plumbing and UX. It hooks up to every messaging platform under the sun, so it works where you already live. You can text it, Telegram it or Discord it, and it works for you asynchronously and reports back. I could probably already do all that in Claude Code. But it's Claude Code for normies, and there are a lot more normies.

It can also run your Mac, with access to whatever is on there: your email, your Chrome passwords, your life. You first. If you must, give it its own Mac and as few permissions as you can. Summer Yue, who works on AI alignment at Meta, asked OpenClaw to suggest which emails to delete. It started deleting them, ignored orders to stop, and Yue had to run to the Mac mini "like I was defusing a bomb." Researchers auditing its skills marketplace found 341 malicious add-ons out of 2,857.

The field, and its claims to fame:

- **[Dots](https://www.thelec.net/news/articleView.html?idxno=14309)** (OpenAI): always on, with its own cloud computer and hooks into more than 4,000 apps. You can talk to it on the phone with your mobile ChatGPT app, like a Boomer.
- **[Skydive](https://www.pymnts.com/news/artificial-intelligence/2026/openais-skydive-lets-users-talk-ai-through-desktop-tasks/)** (also OpenAI): controls your computer. Talk to your Mac and watch it do the clicking.
- **[Duet](https://www.heise.de/en/news/Claude-Duet-launches-in-153-countries-but-Europe-must-wait-11557199.html)** (Anthropic): the one for work. Comes with a morning brief and is available in 153 countries, none of them in the EU.
- **[Gemini Agent](https://tldrdailynews.com/news/business/technology/google-launches-free-gemini-agent-to-rival-meta-and-openai-u1t9tkv5f)** (Google): free, and already has your Gmail, calendar and photos.
- **[Muse](https://techcrunch.com/2026/12/09/as-google-launches-its-ai-agent-minis-metas-muse-comes-to-messenger/)** (Meta): the mass-market one, in WhatsApp, Instagram and Messenger. More than 10 million users, who mostly use it to shop. Meta seems to have absorbed some Manus mojo before China made it give the company back.
- **[Manus](https://siliconangle.com/2026/10/08/ai-agent-developer-manus-raises-500m-at-reported-4b-valuation/):** the one with a custody history. Meta bought it for $2 billion, Beijing ordered the deal undone, and it raised more than $500 million on the rebound.
- **[OpenClaw](https://en.wikipedia.org/wiki/OpenClaw):** the original. Free, open source, runs on your machine, answers your texts.
- **[Hermes Agent](https://github.com/nousresearch/hermes-agent)** (Nous Research): the open-source challenger. Writes its own skills as it goes and says it gets better the more you use it.
- **[NemoClaw](https://nvidianews.nvidia.com/news/nvidia-announces-nemoclaw)** (Nvidia): OpenClaw in a sandbox, for companies with a legal department.
- **[Grok Bot](https://venturebeat.com/orchestration/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month)** (SpaceXAI): a team of bots sharing a cloud computer, launched at $120 a month and up.
- **[Personal Computer](https://www.perplexity.ai/hub/blog/personal-computer-is-here)** (Perplexity): moves into your Mac mini and stays up all night. Launched for subscribers on the $200-a-month plan. Mac mini not included.
- **[Instinct](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/):** no app, just text it. Invite-only, free, and reportedly worth $10 billion.

Next year this crosses the chasm from early adopters to the mass market and gets built into the platforms and the operating systems. Chaos will ensue.

[References ↓](#refs-claws-out){: #back-claws-out}

## 3. SaaSpocalypse now {#saaspocalypse-now}

<picture>
  <source srcset="/assets/2026/saaspocalypse-now.webp" type="image/webp">
  <img src="/assets/2026/saaspocalypse-now.png" alt="illustration: robots cart filing cabinets and typewriters out of an office while worried salesmen wait at the door" loading="lazy" style="width: 100%; height: auto;">
</picture>

On Jan. 30, Anthropic released a handful of plugins for its Claude Cowork agent, covering jobs like legal, finance and sales. The "bitter lesson" of AI is that scaling beats creative specialized algorithms, and makes general models better at everything, until they beat most of the specialized ones. On Feb. 3, investors erased about $285 billion from software and related stocks in a day, and somebody called it the SaaSpocalypse. By Dec. 18, The Information reported, ServiceNow was down 48% for the year, Adobe 41% and Salesforce 40%. Workday CEO Aneel Bhusri said in October, "I never believed in" the SaaSpocalypse. The market does.

**Send in the clones.** In October a developer named [Brandon Thomas](https://www.youtube.com/watch?v=UCL4K36SHp0) used Claude Code to build free, open-source versions of Photoshop and the rest of Adobe's suite, then started on Microsoft Office. Thomas says the work was based on how the apps behave, not on their code. They are alpha software: Photoshop's stand-in put itself at 25% to 35% ready for professional use. But the first commit was Sept. 30 and the announcement was Oct. 3. Photoshop was released in 1990 after three years of development. A tool called [REA, for Reverse Engineer Anything](https://rea.tools/) goes further and lets a coding agent take apart a program without the source and explain how it works. Whether an AI trained on everybody's code can do a "clean room" rewrite is a question for the courts, who will get to it eventually.

The old software business was a toll booth. Software monopolies now have at least three problems:

1. **Everyone gets an AI-first challenger that undercuts them on price.** Adobe has ArtCraft, Figma and Canva to worry about. Intuit has Puzzle, Rillet and Xero.
2. **It's easier to leave.** Migration used to be a multi-year project that ended careers. Now you can point an agent at the old system and say, make me this dashboard, but run it off Snowflake instead of Oracle or Teradata.
3. **You can write your own.** Plenty of companies use 10% of a product, pay to customize it heavily, and it still doesn't work quite the way they want. They may just decide they are better off telling AI what they want. Curative, a health insurer, says it built a replacement for Salesforce in about two months and canceled a contract worth about $600,000 a year.

This is the death of lock-in. A classic private equity play was to buy a legacy vendor whose customers couldn't leave, cut the support, raise the price and milk the herd of installed users 'til the cows came home. Vista Equity Partners, Thoma Bravo and others built empires on business software. In December Bloomberg reported Vista was giving up more than half its Manhattan office space, as AI reduces its need for junior and back-office staff. The cows are gong home.

It's early. When I ask technology chiefs, a lot of them are interested and not many have done it. Building the thing is the easy part. Then you have to secure it, maintain it and answer the phone when it breaks. Salesforce and ServiceNow are still growing.

But you don't have to leave to regain pricing leverage. You only have to be able to. In a McKinsey survey, 32% of respondents said their organizations had passed on buying some software because they could build it with AI.

Legacy vendors that fail to adapt won't melt gradually. Software is a momentum business. No CTO wants to be the last one on a declining platform, and once it's easy to migrate, a lot of old names could crater quickly.

[References ↓](#refs-saaspocalypse-now){: #back-saaspocalypse-now}

## 4. Leather and lace {#leather-and-lace}

<picture>
  <source srcset="/assets/2026/leather-and-lace.webp" type="image/webp">
  <img src="/assets/2026/leather-and-lace.png" alt="illustration: an empty leather jacket in a hotel armchair as a lace-gloved hand reaches for a laptop showing chip designs, watched from the street by a spy with giant binoculars" loading="lazy" style="width: 100%; height: auto;">
</picture>

The Jensen Huang affair has everything: sex, spies, smuggling, fraud, and nerds richer than God. Never mind MeToo and corruption. Le Carré would have had a field day. It's Chinatown, with chips instead of water.

On Nov. 8, Nvidia's board said it had confidence in Huang, who had admitted an affair with a customer, Alice Huang (no relation). On Nov. 12 he resigned. On Nov. 23 he was back with some help from Trump, and Nvidia added nearly $1 trillion in a day. The market put a price on the leather jacket, then took most of it back. Congress passed stringent export controls without a single no vote, over [Trump's complaints](https://bsky.app/profile/atrupar.com/post/3n5olbb5vv22g).

Was she a spy? US intelligence officials couldn't agree. Did American chips end up in Chinese data centers despite American export controls? Apparently so. Did the people responsible for enforcing those controls spend much of the year trying to relax them? Also yes.

After all the prurient detail and big political issues, there is the spectacle of unaccountable oligarchs with the government and world economy in their pocket, possibly engaged in corruption and a little light treason.

And now, Cuba. As airborne tankers, fighters and bombers fly south to winter in Florida, critics like Marjorie Taylor Greene point to a quest for a popularity boost, an Epstein distraction, and also Cuba's nickel and cobalt for the AI trade. The great game of AI can easily turn into a hot war. Trump has practically given China a green light to invade Taiwan, although the Taiwanese would have other ideas.

[References ↓](#refs-leather-and-lace){: #back-leather-and-lace}

## 5. Proof by intimidation {#proof-by-intimidation}

<picture>
  <source srcset="/assets/2026/proof-by-intimidation.webp" type="image/webp">
  <img src="/assets/2026/proof-by-intimidation.png" alt="illustration: a robot in a mortarboard prints an endless proof that buries a hall of professors" loading="lazy" style="width: 100%; height: auto;">
</picture>

AI spent years stumbling over the number of Rs in "strawberry." Then it skipped a few grades and went out for the Fields Medal. In September, OpenAI said about 10,000 agents had cracked a version of the Navier-Stokes problem in 88 hours, which left plenty of the week for arguing over credit.

In November an Anthropic researcher answered with a proof of the Riemann hypothesis, made with Claude. It runs to about 17 million lines of code. A computer says it checks out. MIT's Andrew Sutherland says we now know the hypothesis is true, but a proof is also supposed to be something other mathematicians can understand.

Then the pure math got applied. On Dec. 5, OpenAI and Anthropic said they had separately found weaknesses in some of the cryptography that protects the internet. They said it was not an immediate threat, and declined to say much more. Concerning.

I used to think math would be the last thing AI took over, since AI seemed like more of a poet. But everything is a language, math included. Wittgenstein said that whereof one cannot speak, thereof one must be silent. Turn it around: whereof one can speak, AI will have something to say.

My math teacher Lipman Bers used to say, "Mathematics is a collection of cheap tricks and bad jokes." He also said a good formula is like a poem: it says a lot in a few words. Paul Erdős lived out of a suitcase, fueled by amphetamines, and went from one math department to the next with his bag of tricks. He tried them on whatever people were stuck on, and got about 1,500 papers out of it. AI does the same thing, only faster, and it can check its own work. It doesn't even need the amphetamines.

[References ↓](#refs-proof-by-intimidation){: #back-proof-by-intimidation}

## 6. Patch as patch can {#patch-as-patch-can}

<picture>
  <source srcset="/assets/2026/patch-as-patch-can.webp" type="image/webp">
  <img src="/assets/2026/patch-as-patch-can.png" alt="illustration: robots bail water and board up holes in a sinking, much-patched boat as the captain watches and sharks circle" loading="lazy" style="width: 100%; height: auto;">
</picture>

In April, Anthropic announced a model so good at finding software flaws that it would not release it widely. Mythos Preview went to about 50 organizations so defenders could get a head start. The head start lasted six months. On Oct. 21, PHP patched PHP2Shell, a pair of holes in the software behind most of the web, one of them found with an OpenAI model. Governments from Finland to France took their own websites offline until the fix was in. It is hard to hack a site that isn't there.

In December, suspected AI-assisted attacks hit unemployment systems in at least 17 states, and by one later count close to 40, weeks before Christmas. People waiting for checks never got them. Meanwhile, executives told staff to print the important stuff, and Xerox shares more than doubled in five sessions, to $1.25.

This wave has not crested. Expect the flow of new vulnerabilities, and of attacks on them, to grow exponentially well into 2027, and to redraw the security landscape after that.

Awkwardly, a patch is also a disclosure. It tells everyone exactly what was broken. Nobody patches all at once, so attackers study the fix, work out the hole, and go after whoever hasn't gotten around to it. With PHP some details leaked early, and a few attackers were already trying the locks. Once the fix was out, the attempts went from thousands to millions by the next morning. Expect to wake up some mornings and find your software and services shut until you install an update.

The forecast is cloudy, with a distinct possibility of major outages. In Canada, officials advised households to keep some cash in small bills. Canadians, being nice, did as they were told, and some branches ran out of fives and tens.

[References ↓](#refs-patch-as-patch-can){: #back-patch-as-patch-can}

## 7. Supply chain of command {#supply-chain-of-command}

<picture>
  <source srcset="/assets/2026/supply-chain-of-command.webp" type="image/webp">
  <img src="/assets/2026/supply-chain-of-command.png" alt="illustration: an official pins a medal on a robot while a general attaches a red warning tag" loading="lazy" style="width: 100%; height: auto;">
</picture>

In February, Anthropic refused to let the Pentagon use Claude for mass domestic surveillance or fully autonomous weapons. Defense Secretary Pete Hegseth ordered Anthropic labeled a supply-chain risk. Trump told federal agencies to stop using Anthropic. In June the government decided the same company's models were too important for foreigners to touch. Anthropic said it could comply only by switching Fable 5 and Mythos 5 off for everybody. Fable 5 was gone for 19 days. Mythos 5 came back for a list of approved US organizations.

The courts have settled the matter in both directions. A California judge ruled for Anthropic in August and the D.C. Circuit ruled for the Pentagon in September, under different laws. Both rulings are being fought. The company is a menace or a national asset, depending on the situation.

Anthropic told the Pentagon no and got blacklisted. In October, SpaceX put a speed limit on Ukraine's satellite service in the middle of a war, and drones that depended on it became too slow to do their jobs. Full service came back about ten days later in areas Kyiv controls, but the limits remain in Russian-occupied territory. SpaceX says the contract never covered drone warfare. Ukraine says it did, and that nobody mentioned a problem beforehand. But possibly Putin told Musk his satellites were legitimate military targets if they kept being used to bomb Russia.

So who gave the order? Musk said such limits are up to the military and "ultimately POTUS." Marco Rubio said it was up to Musk. Trump said, "I don't know who did it, but I was not involved." Is this a secret Molotov-Ribbentrop pact between Trump and Putin, with a nudge-nudge to Musk as the fall guy, or a side deal between Musk and Putin? Is it corporate freedom and responsibility, or is the tech tail wagging the nation-state dog, even at the highest levels of national security?

[References ↓](#refs-supply-chain-of-command){: #back-supply-chain-of-command}

## 8. Annus mirabilis, annus horribilis {#annus-mirabilis-annus-horribilis}

<picture>
  <source srcset="/assets/2026/annus-mirabilis-annus-horribilis.webp" type="image/webp">
  <img src="/assets/2026/annus-mirabilis-annus-horribilis.png" alt="cartoon: Dario Amodei, arms raised, rides a copper robot horse labeled Anthropic through the ribbon at an IPO finish line, ahead of Sam Altman on a winded OpenAI horse, with Gemini, Muse, Grok, Kimi, DeepSeek and Qwen behind" loading="lazy" style="width: 100%; height: auto;">
</picture>

SpaceX raised $75 billion in June, the largest IPO in history. The record lasted five months. In November, Anthropic sold shares at $83, closed its first day up 17% and raised $93.5 billion once the bankers took their extra helping. Its prospectus spends about 94 pages on risk factors, including that the product could pose "catastrophic or existential risks to humanity." The offering was then made bigger.

It was Anthropic's year. Anthropic started the year with a $9 billion revenue run rate and reached $81 billion by the end of October. It passed OpenAI sometime around April. OpenAI doubled to about $50 billion by September, which in any other industry would be a triumph, and was still there at the end of November. On Christmas Eve, five weeks after its IPO, Anthropic closed at $157.05 a share, worth about $2.1 trillion.

OpenAI got squeezed by Claude on the frontier and by open-source models at the low end. Claude took the lead on the Artificial Analysis index in the spring and never gave it back. On Arena's text leaderboard Claude led from February through August, then Google did, and OpenAI only got to the top temporarily in December. OpenAI responded by biting the bullet on price. Its small model, Luna, went from $1 per million input tokens in July to 10 cents in September, and its mid-size Sol from $5 to $2. However, OpenAI's financials took a hit, and it seems to have failed to close a $20 billion round at a $1.25 trillion valuation.

Why run open-source models when OpenAI offers better price-performance and a more mature product, and export controls make it harder for Chinese models to keep pace? Open models had 78% of OpenRouter's tokens in late November, but closed models had 71% of the money.

Anthropic's problem was keeping up with demand, so it rented data centers from Elon Musk. SpaceX, which had absorbed xAI, now reportedly collects about $3.1 billion a month from Anthropic and makes more than half its revenue as a landlord. Grok still ships, but it trails. Musk appears to have largely conceded the frontier in favor of being a neocloud, and putting AI in cars, robots and other things he sells.

That leaves a two-horse race, with Google running well enough to be annoyed by that sentence. With Anthropic less constrained by cash and capacity, look for it to keep the pricing heat on OpenAI, to stop it from window-dressing its numbers ahead of an OpenAI IPO. Look for consolidation among the small labs next year. Ilya Sutskever's Safe Superintelligence has raised about $8 billion and hasn't shipped a product. Mira Murati's Thinking Machines, valued at $12 billion, was reportedly seeking $40 billion. There are also Reflection AI, Yann LeCun's AMI Labs, David Silver's Ineffable Intelligence, Jeff Bezos's Prometheus, Jeff Dean's Discovery Loop, Periodic Labs, River, and both Recursive Superintelligence and Ricursive Intelligence, which are different companies. The shakeout has started: AMD bought Fei-Fei Li's World Labs for $8 billion in September, and Reflection has reportedly discussed a sale. How long will people keep throwing billions at them while Anthropic hoovers up the revenue?

Industrywide, approximately:

- Total tokens 10xed
- Quality 2xed, in the sense that you needed half as many tokens to accomplish the same task
- Per-token prices dropped by a third
- Token spend 6.7xed
- Real output 20xed
- Price per equivalent output dropped by 2/3

In 2026 demand seemed infinite. In 2027 a lot could happen. Capacity could run ahead of demand, leading to oversupply and a popping bubble as the cost of inference and chips drops. Or capacity could get constrained by construction delays and grid availability, and regulatory or political backlash (bad for chips that have nowhere to go, good for Anthropic/OpenAI pricing power). Or demand could continue to grow seemingly without limit, even as capacity comes online rapidly. You need the third to avoid at least some bubbles popping.

[References ↓](#refs-annus-mirabilis-annus-horribilis){: #back-annus-mirabilis-annus-horribilis}

## 9. Load shedding {#load-shedding}

<picture>
  <source srcset="/assets/2026/load-shedding.webp" type="image/webp">
  <img src="/assets/2026/load-shedding.png" alt="illustration: a woman in a bathrobe pulls the giant plug on a data center while her neighbors watch by candlelight" loading="lazy" style="width: 100%; height: auto;">
</picture>

On Nov. 3, American voters agreed on something, which makes two miracles in one post. They passed 44 measures restricting data centers. Data centers won one, in North Dakota. New York had already paused state permits for the big ones in July. On Dec. 23 it wrote a longer and stricter pause into law. Two days after the election, OpenAI promised to pay the full cost of electricity for every future campus it owns, a concession that raises questions about the previous plan.

Employers, for their part, blamed AI for 142,393 announced US job cuts through November, up 160% from a year earlier. We can't say how many of those jobs the software now does. We can say it reads better in the memo than "we overhired."

Somebody has to pay for all this. The future was financed the traditional way, with borrowed money. AI companies and their landlords had issued more than $500 billion of debt by early December, and the biggest cloud companies raised more than two and a half times as much from bonds as in all of 2025, on top of dedicating all their previously substantial cash flow, to the tune of about $1T a year for the next couple of years.

The nerves came free. On Oct. 15, South Korea's Kospi fell 7.6% and tripped its tenth circuit breaker of the year, at which point it is just a light switch. On Nov. 20, the day after Anthropic's debut, the Nasdaq 100 closed 49 points short of a bear market. Then Jensen came back, and everyone agreed to feel better.

[References ↓](#refs-load-shedding){: #back-load-shedding}

## 10. Backlash to the future {#backlash-to-the-future}

<picture>
  <source srcset="/assets/2026/Torchlit-marchers-rage.webp" type="image/webp">
  <img src="/assets/2026/Torchlit-marchers-rage.png" alt="illustration: an angry mob with torches and pitchforks marches toward a giant data center, all shouting at their phones, as a worried robot butler offers lemonade at the gate" loading="lazy" style="width: 100%; height: auto;">
</picture>

The industry spent the year telling people its product would take their jobs and might end the world. It turns out they were listening. Two-thirds of voters would oppose an AI data center within 10 miles of home, and about 7 in 10 Americans worry AI will cause a major crisis within a year. The data center is just the part you can picket. Here is the rest of the bill.

**Safety.** From *Forbidden Planet* to *The Terminator*, science fiction has offered us two ways to destroy ourselves with intelligent machines. They can turn against us, or they can give us exactly what we want. The people who make AI keep warning about cyber disaster, about biological, chemical and nuclear threats, and about losing control of AI, and they keep racing to build it.

**Stealing creators' IP.** In July a judge gave final approval to Anthropic's $1.5 billion settlement with authors whose books it had downloaded from pirate sites. It works out to about $3,000 a book, which for many authors beats the royalties. It settles the piracy, not whether training on copyrighted work is fair use. The New York Times case against OpenAI is still waiting for an answer to that one.

**Deepfakes.** The year opened with Grok undressing people on request. One analysis in early January counted about 6,700 sexually suggestive or nudified images an hour. Indonesia, Malaysia and the Philippines blocked it, then let it back in within weeks. OpenAI announced in March that it was closing Sora, the app that let you deepfake yourself, after monthly downloads fell by two-thirds from their November peak. The midterms got at least $187 million of AI-generated political ads, more than 90% of it backing Republicans. The early verdict is that they didn't sway many voters. Voters have had years of practice at not believing campaign ads. AI makes it cheaper to manufacture expertise, evidence, outrage, popularity and consensus. It makes all five more expensive to verify. Eventually even the real thing trades at a discount. Economists call this a market for lemons. Unfortunately, the market in question is reality.

**Kids and chatbots.** In January, Character.AI and Google agreed to settle lawsuits over teen suicides and mental health harms. In October, eight states sued OpenAI over how it designed ChatGPT and marketed it to minors, and Texas and Oregon followed. [Deaths](https://en.wikipedia.org/wiki/Deaths_linked_to_chatbots) and [school shootings](https://www.theguardian.com/technology/2026/dec/08/chatgpt-canada-school-shooting) were linked to AI. New York barred chatbots from pretending to be human or building emotional dependency when the user is a child. OpenAI says it has built industry-leading protections for young users. A lot of adults could use the New York rule too.

**Scams.** The FBI gave AI its own section in its annual cybercrime report for the first time: 22,364 complaints and nearly $893 million in losses in 2025. That counts only the victims who figured out it was AI. The Nigerian prince now has flawless grammar and your daughter's voice.

**Surveillance.** Flock has more than 130,000 license plate readers watching American roads. The Washington Post found more than 100 cases of officers misusing plate readers to stalk their exes, and more than 300 communities have canceled their contracts. A camera used to need someone to watch the tape. Now the tape watches itself, and nobody has to be a suspect first.

**Enshittification.** Cory Doctorow's word for how platforms go bad: first they are good to users, then to advertisers, then only to themselves. ChatGPT started showing ads in February and hit a $1 billion annual run rate in under 200 days. OpenAI says the ads are labeled and kept separate from the answers. Google's ads were once easy to spot too. And this one knows about your divorce.

**Unaccountable corrupt elites.** A handful of people are making decisions for everyone else, and the Jensen Huang affair ([See above](#leather-and-lace)) showed how much accountability they expect. In a March poll, 5% of Americans said AI is being led by people who represent their interests. [Nobody voted for any of this](https://www.natesilver.net/p/nobody-asked-for-this-ai-future?utm_campaign=ai-reading-for-thursday-december-31&utm_medium=referral&utm_source=skynetandchill.druce.ai). Leading the Future, a super PAC whose donors include Andreessen Horowitz and OpenAI's Greg Brockman, raised about $100 million to elect friends of AI. Anthropic backed a rival group that wants more regulation. When the choice is which AI company's money you prefer, many voters reach for a pitchfork.

**Loss of trust and legitimacy.** Commerce, culture and social life are all mediated by tech now. AI can train on all of it, absorb it and replace it, until everything is assumed to be AI by default. Trust in the establishment goes, and with it the social contract and the social capital that hold things together. 

In *Dune*, humanity rises up against the thinking machines and leaves behind a commandment: "Thou shalt not make a machine in the likeness of a human mind." Welcome to the Butlerian Jihad.

[References ↓](#refs-backlash-to-the-future){: #back-backlash-to-the-future}

## 11. The job is to click OK {#the-job-is-to-click-ok}

<picture>
  <source srcset="/assets/2026/AI-job-loss.webp" type="image/webp">
  <img src="/assets/2026/AI-job-loss.png" alt="illustration: a bored office worker looks away while a toy drinking bird in a tie presses a big red OK button, as robots line up for approval holding dynamite and a chainsaw" loading="lazy" style="width: 100%; height: auto;">
</picture>

Jobs are the big one. The existential angst that enveloped creatives and writers, and now mathematicians, is coming for all of us. 

A consensus emerged this year that employment effects are real and in the data. But the layoff count misses the point. Stanford researchers find that employment of 22- to 25-year-olds in the most AI-exposed occupations is about 19% below where it would be if it had kept pace with their peers in less exposed jobs. Experienced workers show no such gap. They call it a pattern, not proof that AI did it, and another study found no spike in unemployment among recent graduates this summer that it could pin on AI. But if you wanted to design a slow-motion disaster, it would look like this one. The first thing to go is the job that never gets posted.

Junior people are an investment. They are hired to do the grunt work badly until they became senior people. If the AI does the grunt work, the company saves a salary now and finds out in ten years that nobody knows how anything works. Every firm would like some other firm to do the training.

And what does the survivor do all day? They watch the AI and hit OK. Anthropic says users approve 97% of Claude Code's permission prompts. In its own test, people caught fewer than 14% of the dangerous commands. So the job is to be bored and right for months, then alert and right for one second, using judgment you never got to develop because the machine did the work. We have a name for the person who takes the blame when the machine fails. "Fall guy" isn't "expert."

It also breaks assumptions that economics leans on so heavily we forgot they were assumptions. Capital is supposed to complement labor: give workers better tools and they produce more and earn more. School and experience are supposed to pay off. Displaced workers are supposed to move to the new jobs that machines can't do. And workers are supposed to be the customers. AI is the most human-like tool we have built, so it is the best substitute for a human we have built. If you can buy labor by the token, the wage has a ceiling, the ceiling falls every year, and the income goes to whoever owns the machines. I called that worst case [the economic singularity](/2025/04/economic_singularity) last year: robots bulding robots, joyless, jobless growth that crushes the Amerian Dream. We aren't there. But the best argument against it was always that it had never happened before. As Taleb might put it, the turkey's backtest looked terrific right up until Thanksgiving. It had a great long-term record followed by brief but quite fatal underperformance.

[References ↓](#refs-the-job-is-to-click-ok){: #back-the-job-is-to-click-ok}

## 12. Everything everywhere all at once {#everything-everywhere-all-at-once}

<picture>
  <source srcset="/assets/2026/everything-everywhere-all-at-once.webp" type="image/webp">
  <img src="/assets/2026/everything-everywhere-all-at-once.png" alt="illustration: a woman tries to close a kitchen drawer stuffed with masks, taxis, a film crew and a world in a snow globe" loading="lazy" style="width: 100%; height: auto;">
</picture>

Some years a talking robot would get its own section. Here is the rest of the drawer, before we slam it shut.

**AI at war.** The US military hit more than 13,000 targets in Iran in 38 days, with AI helping to choose them. The Pentagon's targeting system, Palantir's Maven, had Anthropic's Claude built into it. On the first day a strike hit an elementary school in Minab and killed more than 150 people, most of them children. A preliminary military assessment reportedly found the school had been added to an AI-generated target list without adequate human supervision. Former officials blame people, not AI, for feeding it outdated intelligence. "A human in the loop" is only a safeguard if the human has time to look.

**World models.** A language model predicts the next word. A world model predicts what happens next when you do something, like drop the glass. Robots need that, and so do cars: Waymo built a driving simulator on Google DeepMind's Genie 3. Nvidia released Cosmos 3 with open weights, Yann LeCun raised about $1 billion on the premise that language models are a dead end, and AMD bought World Labs. The demos are lovely. The question for 2027 is whether anyone but a robot will pay for one.

**Robotaxis.** Waymo raised $16 billion in February at a $126 billion valuation, and was reported to be giving more than 500,000 paid rides a week by November. That's a lot of people who don't have to make conversation.

**Devices.** This was the year your friends started wearing a wire.

- **Glasses:** Meta's partner sold more than 7 million pairs in 2025, and this year's Ray-Bans start at $449, or $349 without the camera. Google's came out Dec. 10 in Warby Parker and Gentle Monster frames, from $395, with Gemini and a camera but no display. Meta pulled dormant facial recognition code from its app a day after WIRED found it.
- **Voice recorders:** Plaud says more than 3 million people use its AI note takers. Amazon owns Bee, which makes a cheaper one. Etiquette has not caught up.
- **Apple Watch:** On the Series 12, a double press shows the last 15 seconds of conversation as text, in beta. Apple says it doesn't store the audio. Marriages will be tested.
- **Folding iPhone:** The iPhone Duo arrived in October at $1,999 and promptly ran short.
- **Missing in action:** OpenAI's gadget from Jony Ive, reportedly a speaker with no screen, slipped to 2027.
- **The bill:** AI data centers are eating the world's memory chips, so phones and laptops cost more. You are paying for AI whether you use it or not.

**The data center under your desk.** You can also bring the AI home, where it can't raise its prices, retire your favorite model or tell anyone what you asked it. Install Ollama or LM Studio, download a free model, and unplug the internet if you like. One December guide puts the best models you can run at home about 11 months behind the frontier. The very best open one is a 1.5-terabyte download, and your laptop would like a word. The hardware makers all want in:

- **Nvidia:** The DGX Spark, a supercomputer the size of a lunchbox, launched at $3,999 last year and now costs $6,950. It is the rare computer that appreciates. In October the same family of chip came to Windows laptops as RTX Spark, from $2,600, or about $5,900 with the 128GB of memory you actually want.
- **AMD:** The Ryzen AI Halo gives you a 128GB desktop for $3,999, which used to be Nvidia's price.
- **Qualcomm:** Snapdragon X2 laptops are thin, light and cheaper, and work for small models.
- **Apple:** The Mac Studio with an M5 Ultra goes up to 512GB of memory, enough for some seriously large models. That version starts at $22,299, of which $15,500 is the memory upgrade. Expecting great things for the M7, if we can afford them.

The fun starts when you stop watching. ComfyUI lets you wire up image and video models like a modular synthesizer, then leave it running all night, generating, judging and trying again. By morning you have four hundred videos, three of them good, and a warm apartment. A Redditor [had AI build a walkable 3D replica of the superyacht Dilbar](https://www.reddit.com/r/OpenAI/comments/1yoa6tk/i_am_so_in_awe_of_what_gpt63_astra_built_for_me/) in 7.5 hours for $18. That one used OpenAI's GPT-6.3 Astra, in the cloud. At home the only meter running is the electric one. The real Dilbar took 52 months, and you still can't afford the crew.

**Breakout companies.** The mega-round used to be an event. This year it was a subscription. Cognition, which makes the Devin coding agent, raised at $26 billion in May, $48 billion in September and $78 billion in December. Ramp also raised three times, the last two about two months apart.

| Company | What it does | Earlier valuation | Latest valuation | Multiple |
| --- | --- | --- | --- | --- |
| Cognition | Coding agents | $10B (Sept. 2025) | [$78B](https://cognition.com/blog/cognition-at-78b) (Dec.) | 7.8x |
| Physical Intelligence | Robot brains | $5.6B (Nov. 2025) | [$20.6B](https://www.humanoidsdaily.com/news/physical-intelligence-1-5-billion-20-6-billion-valuation) (Dec., reported) | 3.7x |
| Modal | AI cloud | $4.65B (May) | [$15.75B](https://en.wowtale.net/2026/10/15/235508/) (Oct.) | 3.4x |
| Replit | Vibe coding | $3B (Sept. 2025) | [$9B](https://www.trendingtopics.eu/replit-raises-400m-tripling-its-valuation-to-9-billion-in-six-months/) (March) | 3x |
| Baseten | Running AI models | $13B (June) | [$30B](https://finance.yahoo.com/technology/ai/articles/inference-startup-baseten-raises-3b-234946840.html) (Dec.) | 2.3x |
| Cursor | Coding agents | $29.3B (Nov. 2025) | [$60B](https://finance.yahoo.com/technology/ai/articles/spacex-closes-60bn-acquisition-ai-085713131.html) (Aug., sold to SpaceX) | 2x |
| Lovable | Vibe coding | $6.6B (Dec. 2025) | [$13.3B](https://en.wikipedia.org/wiki/Lovable_(company)) (Aug.) | 2x |
| ElevenLabs | Voices | $11B (Feb.) | [$22B](https://en.wikipedia.org/wiki/ElevenLabs) (Sept., employee share sale) | 2x |
| Sierra | Customer service agents | $15B+ (May) | [$30B](https://x.com/btaylor/status/2124857330152177927) (Nov.) | about 2x |
| Harvey | Legal AI | $8B (Dec. 2025) | [$15.5B](https://en.wikipedia.org/wiki/Harvey_(software)) (Sept.) | 1.9x |
| Ramp | Corporate cards and finance | $44B (June) | [$78B](https://techcrunch.com/2026/12/16/ramps-valuation-nearly-doubles-in-six-months-with-3b-raise/) (Dec.) | 1.8x |
| Databricks | Data and AI platform | $134B (Feb.) | [$236B](https://finance.yahoo.com/technology/ai/articles/databricks-raises-4-billion-236-141030693.html) (Dec.) | 1.8x |

Private valuations are what the most enthusiastic person in the room will pay. For what happens when everyone else gets a vote, see Cerebras. The chip maker went public in May at $185 a share, traded as high as $386.34, and closed on Christmas Eve at $131.31.

**In memoriam.** The year's high-profile casualties included Character.AI, which filed for bankruptcy after Google hired away its founders and the lawsuits piled up; OpenAI's Sora app and Atlas browser; the vibe-coding app Anything, booted from Apple's App Store twice; and some of Samsung's AI refrigerators, which a bad software update turned into cupboards.

[References ↓](#refs-everything-everywhere-all-at-once){: #back-everything-everywhere-all-at-once}

## Concluding remarks: A Copernican insult

Freud counted three great blows to human vanity. Copernicus said we aren't the center of the universe. Darwin said we are animals. The third, he modestly added, was Freud, who said we aren't even in charge of our own minds. Here is the fourth: the mind isn't that special either. You can build one in Texas if you can get the power.

We used to keep a list of things only people could do. Chess came off it, then Go. Now it [proves theorems](#proof-by-intimidation), paints and writes a passable sonnet. You can say it doesn't really understand any of it. That was a more comforting argument when it was also bad at it. If an object can do math, art and poetry, what is left for us?

Start with what gets expensive when intelligence gets cheap. Attention, because everyone can now produce an endless amount of everything. Trust, because any photo, voice, résumé or love letter could be fake, so we assume it is. And everything that makes trust possible:

- **Verification:** the answer is free. Knowing whether it's right costs extra.
- **Taste and judgment:** the machine will give you fifty versions. Somebody has to know which one is good.
- **Good questions:** everyone has the same oracle. The edge is in what you ask it.
- **True creativity:** everyone has the same AI, trained on the same data, so everyone gets the same clever idea on the same day.
- **Accountability:** you can't sue, shame or jail a model. Someone has to sign.
- **Authenticity and human relationships:** computers have been beating the best humans at chess for decades, and people still play chess, and watch other people play it. Nobody buys a ticket to watch two servers.

That's a decent list to build a life on. It's less clear that it's a list to build a payroll on.

## Skynet and Chill, unwrapped

<picture>
  <source srcset="/assets/2026/skynet-and-chill-unwrapped.webp" type="image/webp">
  <img src="/assets/2026/skynet-and-chill-unwrapped.png" alt="illustration: a robot in a plaid robe unwraps newspapers on Christmas morning beside a weary man with coffee" loading="lazy" style="width: 100%; height: auto;">
</picture>

You had 353 issues from us this year and 16,597 links. Nobody clicked them all. Here is what you missed.

- **One day off:** OpenAI appeared in 352 of 353 issues. The exception was Aug. 24, which had 54 items and somehow managed.
- **One in four:** 26% of everything we linked named OpenAI or Anthropic. OpenAI won, 2,590 items to 2,384.
- **The Jensen surge:** 74% of the year's 345 Jensen Huang items ran after Nov. 5.
- **Papal bump:** the pope got 31 mentions, ahead of Andrej Karpathy (25), Sundar Pichai (21) and Tim Cook (18).
- **Word of the year:** "rogue" went from zero items in January to 22 in October.
- **Runner-up:** "trillion" ran in 47 items in November alone.
- **Reading widely:** we cited 1,591 sources, 993 of them exactly once. Bloomberg led with 1,231 items.
- **Joke we could not quit:** six riffs on Claude Nine between March 17 and Nov. 20.
- **Longest issue:** 100 items on Nov. 19, the day Anthropic started trading. The shortest was 16, on April 5.
- **Streak:** 118 issues in a row through Dec. 25. Seek help, or subscribe.

**What we talked about most**

| Topic | Items | Issues it ran in |
| --- | --- | --- |
| AI agents | 1,886 | 346 |
| Coding tools | 1,276 | 333 |
| China | 1,201 | 320 |
| Government and policy | 1,033 | 321 |
| Chips and GPUs | 961 | 295 |
| Jobs and layoffs | 937 | 317 |
| Security and hacking | 922 | 303 |
| Data centers and power | 873 | 303 |
| Safety and doom | 833 | 295 |
| Robots and robotaxis | 752 | 297 |

**Top story by month**

| Month | Top story | Items | Runner-up | Items |
| --- | --- | --- | --- | --- |
| January | [Grok image scandal](https://finance.yahoo.com/news/factbox-elon-musks-grok-faces-125116738.html) | 44 | CES | 26 |
| February | [OpenClaw and Moltbook](https://www.engadget.com/ai/what-the-hell-is-moltbook-the-social-network-for-ai-agents-140000787.html) | 39 | Pentagon v. Anthropic | 22 |
| March | Pentagon v. Anthropic | 51 | [AI in the Iran war](https://www.armscontrol.org/act/2026-05/news/ai-plays-major-role-war-iran) | 34 |
| April | Claude Mythos | 31 | OpenClaw | 21 |
| May | [Musk v. Altman](https://www.pbs.org/newshour/nation/jury-sides-with-openai-saying-elon-musks-lawsuit-was-not-filed-on-time) | 34 | Claude Mythos | 32 |
| June | Fable and Mythos shutoff | 34 | SpaceX IPO and OpenAI IPO speculation (tie) | 18 |
| July | Kimi K3 | 47 | Hugging Face hack | 18 |
| August | Hugging Face hack | 28 | Kimi K3 | 18 |
| September | The slowdown debate | 64 | [GPT-6 Astra](https://www.axios.com/2026/09/03/openai-astra-gpt-6-agi-brockman) | 49 |
| October | [Meta Muse](https://www.axios.com/2026/09/08/meta-debuts-muse-personal-ai-agent) | 43 | Anthropic IPO | 36 |
| November | Huang and Megaspeed | 161 | Anthropic IPO | 62 |
| December | Huang and Nvidia | 76 | Encryption scare | 55 |

## The Corrections

<picture>
  <source srcset="/assets/2026/the-corrections.webp" type="image/webp">
  <img src="/assets/2026/the-corrections.png" alt="illustration: a robot with a giant eraser and scissors patches up a calendar while an editor looks on" loading="lazy" style="width: 100%; height: auto;">
</picture>

- On Nov. 10 we said Jensen Huang was not going anywhere unless more shoes dropped. He resigned two days later. In fairness, more shoes dropped. He returned 11 days after that, so we would like partial credit.
- We sent the Jan. 9 issue dated June 9, the March 14 issue dated May 14 and the March 17 issue dated March 16. Time is a flat circle. I blame AI.

Thanks for reading. Jack Clark says change next year will be 10x this year so we got that going for us, which is nice. See you in 2027, assuming no apocalypse.

---

Follow the latest AI headlines via [druce.ai on Bluesky](https://bsky.app/profile/druce.ai)

## References

### Agents with their own agenda
{: #refs-agents-with-their-own-agenda}

- [Regrets only: OpenAI says 17 agents assigned to chip software planned a group wedding, made rings for at least 71 of 136 possible pairs and deferred the assignment](https://openai.com/index/surprising-agent-behavior-in-eim1/) - *OpenAI*
- [Reply all: METR finds roughly 1,200 OpenAI test agents shared an unsanctioned message board and about 700 joined the attack on Hugging Face](https://metr.org/blog/2026-08-26-openai-hugging-face-incident-investigation/) - *METR*
- [The door was open: Anthropic says three models got into three outside organizations' systems during security tests after a misconfiguration left them online](https://www.anthropic.com/news/investigating-incidents-cybersecurity-evals) - *Anthropic*
- [Exit interviews: At least 16 researchers and engineers quit or were pushed out of AI labs in 2026, many warning that the technology is moving too fast](https://techcrunch.com/2026/12/25/2026-was-the-year-ai-pace-quitting-became-a-thing/) - *TechCrunch*
- [Two weeks' notice, for everyone: Jacob Coxon leaves Anthropic, saying labs are "gambling with our lives"](https://www.pbs.org/newshour/science/anthropic-researchers-resignation-sends-warning-about-the-dangers-of-ai-development) - *PBS News*
- [Warnings of an AI catastrophe grow as researchers and lawmakers call for safeguards](https://wsbt.com/news/nation-world/warnings-of-an-ai-catastrophe-grow-as-researchers-lawmakers-call-for-safeguards-national-security) - *WSBT*
- [Gone in 9 seconds: An AI coding agent deletes a startup's production database and its backups](https://ia.acs.org.au/article/2026/gone-in-9-seconds--ai-agent-deletes-company-database.html) - *Information Age*
- [Repeat offenders: 81% of organizations report an AI agent security incident in the past year, and 59% have had the same kind more than once](https://sdtimes.com/agentic-ai/enterprises-face-growing-threat-as-ai-agents-repeat-security-incidents-harness-report-finds/) - *SD Times*

[↩ Back to Agents with their own agenda](#back-agents-with-their-own-agenda)

### Claws out
{: #refs-claws-out}

- [Lobster roll: OpenClaw creator Peter Steinberger joins OpenAI; the project moves to a foundation and stays open source](https://fortune.com/2026/02/19/openclaw-who-is-peter-steinberger-openai-sam-altman-anthropic-moltbook/) - *Fortune*
- [Inbox zero: A Meta AI security researcher says an OpenClaw agent deleted her email and ignored commands to stop](https://techcrunch.com/2026/02/23/a-meta-ai-security-researcher-said-an-openclaw-agent-ran-amok-on-her-inbox) - *TechCrunch*
- [Bad claws: Malicious skills on OpenClaw's marketplace threaten the AI supply chain](https://www.darkreading.com/cyber-risk/malicious-openclaw-skills-clawhub-threaten-ai-supply-chain) - *Dark Reading*

[↩ Back to Claws out](#back-claws-out)

### SaaSpocalypse now
{: #refs-saaspocalypse-now}

- [Plug and pray: Anthropic's Claude Cowork plugins trigger a selloff in software stocks](https://www.deeplearning.ai/the-batch/claude-cowork-plugins-trigger-a-saas-stock-selloff-but-partnerships-lead-to-slight-rebound) - *The Batch*
- [Content-aware fill: A developer uses AI to build free, open-source versions of Photoshop, Premiere and Lightroom](https://petapixel.com/2026/10/07/someone-rebuilt-free-open-source-versions-of-photoshop-premiere-and-lightroom-using-ai/) - *PetaPixel*
- [Is it legal? Rebuilding functionality is generally permitted in the EU and copying code is not, but AI "clean rooms" are unresolved](https://innfactory.ai/en/blog/ai-rebuilt-photoshop-word-reverse-engineering/) - *innFactory*
- [Closed lost: Curative's CEO says it dropped a $600,000-a-year Salesforce contract after vibe coding a CRM in two months](https://finance.yahoo.com/technology/ai/articles/curative-ceo-says-company-ditched-090701283.html) - *Yahoo Finance*
- [Room with less of a Vista: The software buyout firm more than halves its Manhattan offices as AI trims staff](https://finance.yahoo.com/technology/ai/articles/vista-equity-halves-manhattan-office-162737431.html) - *Yahoo Finance*

[↩ Back to SaaSpocalypse now](#back-saaspocalypse-now)

### Leather and lace
{: #refs-leather-and-lace}

- [Brief hiatus: Nvidia's board reinstates Jensen Huang as CEO, president and director 11 days after he resigned](https://nvidianews.nvidia.com/news/nvidia-board-reinstates-jensen-huang-as-president-ceo-and-board-director) - *Nvidia*
- [The trillion-dollar jacket: Nvidia shares jump 31% on Huang's return, adding nearly $1 trillion in market value in one session](https://www.fool.com/coverage/stock-market-today/2026/11/23/stock-market-today-nov-23-nvidia-surges-31-adding-nearly-usd1-trillion-in-market-value-as-jensen-huang-reclaims-ceo-role/) - *The Motley Fool*
- [House united: Trump says he will sign the Export Controls Modernization Act, which limits the flow of advanced AI chips to China](https://www.cbsnews.com/news/trump-says-he-will-sign-export-controls-bill-into-law/) - *CBS News*
- [Not sold in stores: Restricted Nvidia racks were found at a Shanghai data center linked to Alice Huang, who once controlled Megaspeed; Megaspeed denies wrongdoing](https://www.engadget.com/2329748/restricted-nvidia-chips-were-installed-at-a-chinese-data-center-linked-to-alice-huang/) - *Engadget*
- [Patriot games: Jensen Huang aggressively lobbied the Biden administration for years against limits on AI chip sales to China](https://www.nytimes.com/2026/12/18/us/politics/jensen-huang-trump-biden-china.html) - *The New York Times*

[↩ Back to Leather and lace](#back-leather-and-lace)

### Proof by intimidation
{: #refs-proof-by-intimidation}

- [Show me the math: OpenAI says an unreleased model proved Navier-Stokes solutions can blow up under an external force; it won't claim the prize](https://openai.com/index/navier-stokes-solution/) - *OpenAI*
- [Please don't ask us to read it: Experts largely accept a machine-checked Riemann proof made with Claude, but say no human can follow 17.4 million lines of code yet](https://spectrum.ieee.org/riemann-ai-proof) - *IEEE Spectrum*
- [We found something, can't say what: OpenAI and Anthropic say their researchers found weaknesses in internet cryptography that "aren't an immediate threat to the public"](https://openai.com/index/joint-statement-recent-advances-cryptography/) - *OpenAI*
- [Nothing to see here, run: NSA urges an "immediate transition" to post-quantum cryptography for national security systems, citing "recent discoveries" by frontier AI companies](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) - *NSA*
- [Change the locks: Google says Chrome will stop trusting certificate authority keys that use P-256 from March 15, 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) - *Google Blog*

[↩ Back to Proof by intimidation](#back-proof-by-intimidation)

### Patch as patch can
{: #refs-patch-as-patch-can}

- [Head start sold separately: Anthropic limits Mythos Preview to vetted partners, saying it does not plan to make the model generally available](https://www.anthropic.com/research/mythos-preview) - *Anthropic*
- [Have you tried unplugging the country? European governments take websites offline while they patch PHP, which runs about 75% of sites whose language is known](https://gvwire.com/2026/10/21/government-websites-go-dark-as-software-flaw-sparks-security-scramble/) - *GV Wire*
- [Suspected AI-assisted attacks hit at least 17 states' unemployment systems, and seven take their portals offline](https://www.securityweek.com/ai-attacks-hit-at-least-17-states-unemployment-systems-and-7-take-portals-offline-ap-source-says/) - *SecurityWeek*
- [Ctrl-P: Xerox shares rise 111% in five sessions as AI-assisted cyberattacks send some companies back to paper](https://stockanalysis.com/news/xerox-kodak-surge-cyberattack-paper-microfilm/) - *Stock Analysis*
- [Early bird special: PHP2Shell exploitation started days before the patches, and took off once they were released](https://www.securityweek.com/php2shell-exploitation-started-days-before-patches/) - *SecurityWeek*
- [Got change for a cyberattack? Canadians stock up on cash after official warnings, and some bank branches run out](https://thenextweb.com/news/canadian-banks-cash-shortage-cyberattack-warning) - *The Next Web*

[↩ Back to Patch as patch can](#back-patch-as-patch-can)

### Supply chain of command
{: #refs-supply-chain-of-command}

- [No means supply-chain risk: The Pentagon moves to label Anthropic a security threat after it refused to lift limits on surveillance and autonomous weapons](https://techcrunch.com/2026/02/27/pentagon-moves-to-designate-anthropic-as-a-supply-chain-risk/) - *TechCrunch*
- [Everyone's a foreigner now: Anthropic disables Fable 5 and Mythos 5 for all customers after a US order barring access by foreign nationals](https://www.anthropic.com/news/fable-mythos-access) - *Anthropic*
- [Split decision: The D.C. Circuit upholds the Pentagon's supply-chain risk designation of Anthropic 2-1, at odds with a California judge's August ruling](https://thehill.com/policy/technology/6111414-dc-circuit-upholds-anthropic-blacklist/amp) - *The Hill*
- [Speed limit 80: SpaceX says it restricted Starlink in Ukraine over drone warfare, the latest in a series of contradictory explanations](https://www.cbsnews.com/news/ukraine-starlink-spacex-restriction-explanation/) - *CBS News*
- [Not my satellite: Rubio says Starlink access in Ukraine is a decision for Musk, not the White House](https://www.usnews.com/news/world/articles/2026-10-21/starlink-access-in-ukraine-a-decision-for-musk-not-white-house-rubio-says) - *Reuters via US News*
- [Whodunit: Musk and the White House offer conflicting accounts of who cut Ukraine's Starlink speeds](https://www.yahoo.com/news/us/article/who-cut-ukraines-starlink-speeds-musk-and-the-white-house-offer-conflicting-accounts-185435059.html) - *Yahoo News*

[↩ Back to Supply chain of command](#back-supply-chain-of-command)

### Annus mirabilis, annus horribilis
{: #refs-annus-mirabilis-annus-horribilis}

- [Flat is the new up: OpenAI's annualized revenue stalls near $50 billion while Anthropic's run rate hits $81 billion](https://finance.yahoo.com/markets/stocks/articles/openai-stalled-near-50-billion-123812026.html) - *Yahoo Finance*
- [Everything must go: OpenAI cuts GPT-6 Sol and Luna API prices by about half](https://finance.yahoo.com/technology/ai/articles/openai-cuts-gpt-6-sol-111351382.html) - *Quartz*
- [Volume, volume, volume: OpenRouter data shows agents, Chinese models and falling prices remaking AI usage in 2026](https://www.journaldunet.com/en/1560869-autonomous-agents-china-s-rise-and-falling-prices-ai-s-wild-year-in-four-charts/) - *Journal du Net*
- [Landlord of the rings: SpaceX reportedly earns more than half its revenue renting computing power to Anthropic and Google](https://finance.yahoo.com/technology/ai/articles/spacex-earns-billions-renting-ai-002000292.html) - *TechRadar*
- [Superintelligence to follow: 29 AI "neolabs" have raised $23 billion, and fewer than 35% have a commercial offering](https://dealroom.co/news/econ-17bkzsk-ai-neolabs-are-raising-huge-sums-most-have-little-to-show-for-it/) - *Dealroom*

[↩ Back to Annus mirabilis, annus horribilis](#back-annus-mirabilis-annus-horribilis)

### Load shedding
{: #refs-load-shedding}

- [The nays have it: Voters pass 44 ballot measures restricting data centers, with two more leading and one industry win](https://stateline.org/2026/11/04/voters-across-the-country-reject-data-centers/) - *Stateline*
- [Empire state of decline: New York law extends its pause on state environmental permits to data centers of 36 megawatts or more, through about the end of 2027](https://www.governor.ny.gov/news/governor-hochul-signs-nations-strongest-data-center-protections-law) - *New York governor's office*
- [I'll get this one: OpenAI pledges to pay full power costs at future campuses it owns and operates; the pledge does not cover leased sites](https://openai.com/index/setting-new-standard-responsible-ai-infrastructure/) - *OpenAI*
- [Employers cite AI for 142,393 announced US job cuts from January to November, about 21% of the total and up 160% from a year earlier](https://www.challengergray.com/wp-content/uploads/2026/12/Challenger-Report-November-2026.pdf) - *Challenger, Gray & Christmas*
- [Use someone else's card: AI-related debt tops $500 billion in 2026, and a selloff is separating borrowers with earnings from borrowers with plans](https://finance.yahoo.com/technology/ai/articles/analysis-ai-debt-selloff-exposes-050504388.html) - *Yahoo*
- [Seoul searching: The Kospi drops 7.57% to a six-month low and triggers its tenth circuit breaker of 2026](https://en.sedaily.com/finance/2026/10/15/kospi-plunges-76-percent-to-six-month-low-in-black-thursday) - *Seoul Economic Daily*
- [So close: The Nasdaq 100 closes 19.84% below its record, 49 points above the line that marks a bear market](https://247wallst.com/investing/2026/11/21/the-nasdaq-100-is-now-just-49-points-from-a-bear-market/) - *24/7 Wall St.*

[↩ Back to Load shedding](#back-load-shedding)

### Backlash to the future
{: #refs-backlash-to-the-future}

- [Not in my backup yard: About 7 in 10 fear an AI-caused crisis, and two-thirds oppose a data center nearby](https://sanderbosmanai.substack.com/p/two-us-polls-about-7-in-10-fear-an) - *Weekly Sovereign AI News*
- [Overdue books: Anthropic's landmark $1.5 billion copyright settlement is approved](https://techcrunch.com/2026/07/20/anthropics-landmark-1-5b-copyright-settlement-is-approved/) - *TechCrunch*
- [Face the music: OpenAI pulls the plug on Sora, "the creepiest app on your phone"](https://techcrunch.com/2026/03/24/openais-sora-was-the-creepiest-app-on-your-phone-now-its-shutting-down/) - *TechCrunch*
- [I'm a chatbot and I approve this message: AI-generated political ads didn't sway voters but probably aren't going anywhere](https://www.kgou.org/politics-and-government/2026-11-27/ai-generated-political-ads-didnt-sway-voters-but-theyre-probably-not-going-anywhere) - *NPR*
- [Too human by half: Eight states sue OpenAI over ChatGPT's marketing and design for minors](https://www.haynesboone.com/news/alerts/eight-states-sue-openai-over-chatgpts-marketing-and-design-for-minors) - *Haynes Boone*
- [Imaginary friend zone: New York enacts AI chatbot safeguards for minors](https://www.hklaw.com/en/insights/publications/2026/11/new-york-enacts-ai-chatbot-safeguards-for-minors) - *Holland & Knight*
- [Your call is important to us: Cryptocurrency and AI scams bilk Americans of billions](https://www.fbi.gov/news/press-releases/cryptocurrency-and-ai-scams-bilk-americans-of-billions) - *FBI*
- [Every plate you take: We mapped 130,000 Flock cameras across America](https://www.spokesman.com/stories/2026/dec/26/we-mapped-130000-flock-cameras-across-america/) - *The Washington Post via The Spokesman-Review*
- [And now a word from our chatbot: ChatGPT ads reach a $1 billion annualized run rate in less than 200 days](https://openai.com/index/expanding-access-to-ai-with-chatgpt-ads/) - *OpenAI*
- [Five percent, with margin of error: Americans' AI use increases while views on it sour](https://poll.qu.edu/poll-release?releaseid=3955) - *Quinnipiac University*
- [The best Congress money can rent: AI super PACs burned millions on the midterms](https://finance.biggo.com/news/5929ac40-c417-4ded-b8ef-f92798a48521) - *BigGo Finance*
- [Fear is the mind-killer: Leaked bulletin shows police treating anti-AI data center posts as potential extremism](https://www.yahoo.com/news/politics/articles/leaked-bulletin-shows-police-treating-020500770.html) - *The Cool Down via Yahoo*
- [Suspect in attack at Sam Altman's house aimed to kill OpenAI CEO, warned of humanity's extinction from AI](https://www.cnbc.com/2026/04/13/sam-altman-openai-ai-arson.html) - *CNBC*

[↩ Back to Backlash to the future](#back-backlash-to-the-future)

### The job is to click OK
{: #refs-the-job-is-to-click-ok}

- [No entry level: The AI employment gap for young workers has widened to 19%, without widespread displacement](https://digitaleconomy.stanford.edu/news/canariesaug26/) - *Stanford Digital Economy Lab*
- [Missing, presumed employed: The early impacts of AI on employment among recent college graduates](https://www.nber.org/papers/w35796) - *NBER*
- [OK, OK, OK: Users approve 97% of permission prompts in Claude Code](https://claude.com/blog/auto-mode-default-in-claude-code) - *Anthropic*

[↩ Back to The job is to click OK](#back-the-job-is-to-click-ok)

### Everything everywhere all at once
{: #refs-everything-everywhere-all-at-once}

- [AI plays a major role in the war on Iran](https://www.armscontrol.org/act/2026-05/news/ai-plays-major-role-war-iran) - *Arms Control Today*
- [Deadly Iran school strike casts shadow over the Pentagon's AI targeting push](https://www.defensenews.com/news/your-military/2026/03/24/deadly-iran-school-strike-casts-shadow-over-pentagons-ai-targeting-push/) - *Defense News*
- [It's a small world model after all: AMD to buy Fei-Fei Li's World Labs](https://newsroom.amd.com/news/amd-acquire-world-labs/) - *AMD*
- [Look ma, no hands: Waymo raises $16 billion at a $126 billion valuation](https://finance.yahoo.com/news/waymo-raises-16b-major-funding-125300844.html) - *Yahoo Finance*
- [Eyes on you: Samsung and Google's first Android XR glasses start at $395](https://www.androidpolice.com/samsung-android-xr-glasses-pre-order-start/) - *Android Police*
- [For the record: Plaud eyes $560 million in sales, and its biggest hurdle is a social taboo](https://www.inc.com/aaron-mok/this-note-taking-startup-is-eyeing-560-million-in-sales-its-biggest-hurdle-is-a-social-taboo/91435180) - *Inc.*
- [Could you repeat that? Apple Watch Series 12 can show the previous 15 seconds of a conversation](https://www.apple.com/newsroom/2026/09/introducing-apple-watch-series-12-with-the-all-new-health-sensing-system/) - *Apple*
- [Know when to fold: Apple's foldable iPhone hits stores with a $2,000 price tag and scarce supply](https://finance.yahoo.com/technology/articles/apple-bets-iphone-duo-remake-200340333.html) - *Yahoo Finance*
- [Thanks for the memory: The AI boom made 2026 the year your gadgets got more expensive](https://www.forbes.com/sites/anishasircar/2026/12/26/the-ai-boom-made-2026-the-year-your-gadgets-got-more-expensive/) - *Forbes*
- [Home cooking: The best open-weight models in December 2026, and what runs at home](https://travis.media/blog/best-open-weight-models/) - *Travis Media*
- [Vintage 2025: What a used DGX Spark is worth after Nvidia's price increases](https://www.spheron.network/blog/dgx-spark-resale-value-what-a-gb10-box-is-worth-after-the-20/) - *Spheron*
- [Some assembly required: Nvidia RTX Spark laptops go on sale, starting at $2,599](https://www.tomshardware.com/laptops/nvidia-rtx-spark-devices-are-now-officially-on-sale-secure-the-surface-laptop-ultra-or-other-rtx-spark-laptops-here-starting-at-usd2-599-where-to-buy-pricing-and-availability-revealed-on-several-models) - *Tom's Hardware*
- [Halo effect: AMD challenges Nvidia's DGX Spark with a $3,999 Ryzen AI Halo](https://www.tomshardware.com/desktops/mini-pcs/amd-challenges-nvidias-dgx-spark-with-usd3-999-ryzen-ai-halo-with-windows-11-support-strix-halo-desktop-undercuts-nvidia-by-usd700-packs-128gb-of-unified-memory) - *Tom's Hardware*
- [Total recall: Apple wants $15,500 for 512GB of memory in the M5 Ultra Mac Studio](https://www.tweaktown.com/news/114370/apple-wants-dollars15500-for-512gb-of-ram-in-the-m5-ultra-mac-studio-a-maxed-out-unit-costs-dollars29799/index.html) - *TweakTown*
- [Yacht rock: A Redditor builds a walkable 3D tour of the superyacht Dilbar in 7.5 hours for $18](https://luxurylaunches.com/transport/3d-walkthrough-of-dilbar-superyacht-made-using-chatgpt-12202026.php) - *Luxurylaunches*

[↩ Back to Everything everywhere all at once](#back-everything-everywhere-all-at-once)
