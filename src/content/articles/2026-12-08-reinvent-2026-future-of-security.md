---
layout: post
title: "re:Invent 2026: the future of security, from human analysis to AI agents"
description: "Notes from AWS re:Invent 2026 session SEC001: how security moves from human analysis to AI agents while keeping humans in the loop, and how security jobs change."
author: [g_bouyge]
language: en
date: 2026-12-08
permalink: /2026/12/08/reinvent-2026-future-of-security.html
topics: [security, ai, practices]
feature-img: "/images/posts/2026-12-08-reinvent-2026-future-of-security/header.jpg"
thumbnail: "/images/posts/2026-12-08-reinvent-2026-future-of-security/thumbnail.jpg"
---

> This article is part of a [series on AWS re:Invent 2026](/2026/12/08/aws-reinvent-2026.html), written by Bedrock Streaming team members who attended the event.

For decades, security was built for humans: telemetry, queries, dashboards and alerts that a person reads and acts on. What happens when software, and attackers, move at machine speed? This was the question of **"The Future of Security"** (SEC001), the mainstage session that opened the first ever Security Day at AWS re:Invent 2026 in Las Vegas.

**Chet Kapoor**, VP of Security, Search and Observability at AWS, spent the first 20 minutes on the shifts he sees in the industry, after talking with about 150 CISOs over the past year. He then hosted a panel with:

- **Evan McHenry**, CISO and VP at Robinhood Markets
- **Derek Bush**, CISO and SVP at Infor
- **Sunil Potti**, SVP and GM Security, Observability and Data Platform at Cisco
- **Michael D'Angelo**, Member of Technical Staff, Cyber, at OpenAI

The thread running through the session: security is moving from human analysis to AI agents that act on their own, but the human does not leave. The human moves from approving every action to setting the boundaries agents work within.

<aside class="callout">
<p class="kicker">About the illustrations</p>
<p>Illustrations in this article are our own diagrams, based on the content presented by Chet Kapoor. All credit for the ideas and examples goes to the speakers, their companies and AWS.</p>
</aside>

---

## Part 1: five shifts redefining security

Chet opened with a question: is our biggest threat the attacker, or the way we run security? His answer: both. Attackers are faster than ever, and the way enterprises organize security has not kept up.

![Five shifts redefining security](/images/posts/2026-12-08-reinvent-2026-future-of-security/five-shifts.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

### 1. From finding vulnerabilities to eliminating risks

Everybody already had a backlog of vulnerabilities. With AI, finding vulnerabilities got much easier, so the backlog got bigger, and it keeps growing every day. The focus now has to be on **fixing**.

To know whether you are getting better, you need the right metric. The one Chet proposed is not the number of vulnerabilities, but **exploitable risk eliminated per engineering hour**.

### 2. From teams to outcomes

![Teams vs. outcomes: the attack moves through the gaps between teams](/images/posts/2026-12-08-reinvent-2026-future-of-security/teams-vs-outcomes.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

Inside a company, security is split between infrastructure, application, SRE, SOC and IT teams. When one team needs something from another, it opens a ticket and waits. Attackers do not work like this. They organize around one outcome (find a vulnerability, get access, deploy ransomware, get paid), and AI lets them do it with fewer and fewer people. The attack moves through the gaps between teams.

The answer is **defensive workflows that run continuously and across organizational boundaries**.

### 3. From identity to intent

![Identity to intent: every check passes, and the payment is still stolen](/images/posts/2026-12-08-reinvent-2026-future-of-security/identity-to-intent.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

We always told software **how** to do things. With agents, we tell them **what** to do, and they figure out the how. This makes their intent harder to know. In the example on the slide, the agent is authenticated, authorized and sends a valid request. It then reads a supplier document with a hidden instruction, and a payment is rerouted and stolen.

Registering agents is not enough. You need to understand what an agent intends to do, because without that you cannot define its guardrails. The tools named: **ephemeral credentials, scoped access and intent evaluation**.

### 4. From periodic tests to continuous evidence

Pen tests, red teaming and audits are useful, but they are snapshots. With the pace at which code is now written with AI, the system is "a movie, not a snapshot". Testing, fixing and verifying must happen in **one continuous loop**.

### 5. From controlling technology to governing autonomy

![Controlling technology vs. governing autonomy](/images/posts/2026-12-08-reinvent-2026-future-of-security/governing-autonomy.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

Classic software waits for humans. An agent plans and acts on its own. If you try to control every step, you are not really using AI, you are using it as classic software. If you give it blanket permissions, you take a risk. Chet's answer: **agent security is about setting the boundaries of autonomy**.

---

## Building security software for agents

Software development already moves at the speed of AI. According to Chet, an average developer works with 4 to 14 agents, and developers at AWS with 8 to 14. The question AWS asked itself: does security software move at the same speed?

### Two architectures

![From dashboards for humans to actions by agents](/images/posts/2026-12-08-reinvent-2026-future-of-security/humans-to-agents.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

The world we come from is **telemetry, storage, queries and dashboards, for humans**. It has worked well. The new world is **telemetry, context, reasoning and action, by agents**. AWS will keep building for both, but they are two different architectures, and architecture is in the DNA of a product: you cannot simply turn one into the other.

### Automation is not autonomy

If there was one thing to remember from his talk, Chet said, it was the difference between the two words people often use as synonyms:

- **Automation** is about automating a workflow that a human designed.
- **Autonomy** is about the system doing the work without a human driving each step.

We must keep automating everything we can. But in parallel, we have to move toward autonomy. Pen testing is a good example: many companies replaced manual pen tests with tools, which is automation. The next step is to test continuously and autonomously everything that is exposed.

### Autonomy needs a foundation

![Autonomy needs a foundation: identity, telemetry, context, reasoning, action](/images/posts/2026-12-08-reinvent-2026-future-of-security/foundation.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

None of this works without a foundation:

- **Identity**: authentication and authorization for every human and non-human identity, including agents acting for a person.
- **Telemetry**: record everything. "There is no AI without data."
- **Context**: one shared context across build, run and challenge, not silos. Context is what lets an agent tell an alert from a test box apart from one on a purchasing system.
- **Reasoning**: with that context, agents decide what matters and what to do. This is autonomous security.
- **Action**: policy enforcement, containment and remediation.

### Build, run, challenge, and close the loop

![Security at machine speed: AWS Continuum on top of AWS security services](/images/posts/2026-12-08-reinvent-2026-future-of-security/continuum.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

AWS sees three areas to cover:

- **Build**: fix vulnerabilities while the product is being built, by developers and by their agents. Secure the software supply chain: we do not write software from scratch, we pull packages, images and now MCP servers, and these must come from trusted sources and be blocked at runtime when they are not.
- **Run**: secure agents and detect threats. The first thing customers ask is how to discover **shadow agents**, the ones nobody registered. Then you need to know each agent's intent, check it behaves as intended, and enforce it. Threat detection and response must be proactive and continuous.
- **Challenge**: test what is exposed, continuously.

Finding faster is not enough, you also have to fix. That is why the loop must be closed. AWS used these principles to build **[AWS Continuum](https://aws.amazon.com/continuum/){:target="_blank"}**, announced in the keynote, with components for code vulnerabilities, software supply chain, agents, threats and pen testing. Chet added that it also works with partner products, including ones running on other clouds.

### The trust ramp: keeping humans in the loop

![Build the trust ramp: human in the loop, human on the loop, autonomy](/images/posts/2026-12-08-reinvent-2026-future-of-security/trust-ramp.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

This was, for us, the most practical part of the talk. You cannot turn autonomous security on in one day. You build trust step by step:

1. **Human in the loop**: a person approves every action. It looks a lot like dashboards for humans, and that is where you start.
2. **Human on the loop**: a person watches and steps in on exceptions.
3. **Autonomy**: the agent acts inside boundaries that have been proven.

Different tasks can sit at different steps at the same time.

### The CISO role is changing

![A new era of security leadership](/images/posts/2026-12-08-reinvent-2026-future-of-security/security-eras.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

Chet asked a CISO group: if your board gave you 30% more security budget today, could you reduce security risk by 30%? The answer was no. We link spending to protecting and defending, but not to measurable risk reduction over time. This is something the industry has to get good at.

The CISO role has changed before. From 1995 to 2012, it was about protecting and complying, and the question was "did we pass the audit?". From 2013, breaches started to cost CEOs their jobs, security became a board-level risk, and the question became "what are the risks?". The new era is about **accelerating and governing at the same time**, and the question is "can security operate at AI speed?".

![The CISO role shift](/images/posts/2026-12-08-reinvent-2026-future-of-security/ciso-role-shift.png)
_Diagram based on the talk by Chet Kapoor (AWS), AWS re:Invent 2026._

He closed with a Formula 1 image: race cars have the best brakes in the world so they can take corners at full speed. Security should let the company use AI at full speed, and turn the corners safely.

---

## Part 2: the panel

### Where we are today: a vulnerability storm

The panel agreed that we are in the middle of a storm. Each time a new model is released, bug bounty programs see a spike of reports, the models find the vulnerabilities, they get fixed, and the next model release starts the cycle again. With every model generation, older and older vulnerabilities are found, and new categories appear.

The panelists expect this to calm down, but not to disappear:

- The most critical issues in existing ("brownfield") code should be fixed within months to one or two years, with tools like Continuum or in-house vulnerability management. Companies with a longer software history will take longer.
- Michael D'Angelo said that if you start from scratch with a frontier model and a good harness, you can get much closer to secure by default, even if it will not be perfect.
- Vulnerabilities will not go away: there is still human error, and AI code generation and remediation are not perfect.
- After classic vulnerabilities, the next concern will be **business logic vulnerabilities**.

Attacks also move faster. Ten years ago, it took about two years on average for a vulnerability to be exploited in the wild. Now, some are exploited before the CVE is even published.

### Fix attack chains, not single vulnerabilities

Chet asked about the idea of rewriting everything in a memory-safe language such as [Rust](https://www.rust-lang.org/){:target="_blank"}. The panel found the idea reasonable (the cost of rewriting is much lower with AI), but not the first priority. What matters more than the rating of one vulnerability is the **attack chain**: a low-rated vulnerability with no external access can become critical if it sits next to two exposed ones with lateral movement to sensitive data. Fix the chains first, and know your choke points and blast radius.

### Where to draw the line between AI and human judgment

This was the heart of the discussion, and the panelists did not fully agree.

- **Use risk and reversibility.** Low-risk, reversible tasks are easy to hand to AI. The interesting question is how to move, step by step, toward high-risk, high-value tasks.
- **Business context and judgment.** Derek Bush argued that AI can handle the basics (an endpoint sees something wrong and blocks it), but deeper decisions need an understanding of the business and of the "domino effect" a decision can have on customers. This is human judgment, and AI is not there yet.
- **Judgment can be packaged.** Evan McHenry explained that Robinhood has spent about two years putting its security knowledge into a knowledge graph for agents: its security standards and the history of every exception it reviewed and approved. Engineers now write their design and architecture proposals with an agent that has this context. The proposal gets security feedback before it reaches a human reviewer. Security has shifted left into the document writing phase, and the team is now comfortable letting an agent do an architecture review.
- **Context is the key.** Michael D'Angelo described how OpenAI puts its corporate context (Slack, email, code and other systems) into [Codex](https://openai.com/codex/){:target="_blank"} through connectors. Organizations that do this safely will work much more effectively.
- **The line keeps moving.** Derek's conclusion: the line will keep moving as we get better with AI, but there will always be a line where human judgment is needed.

### Verification is the unsolved problem

One panelist added that how much AI an organization uses depends on how comfortable it is with **verifying** the results. A few companies can do it. Hundreds of thousands of others do not know whether a given agent works, or works consistently, and that is a risk in itself.

Chet agreed: the industry has mostly solved the building part, but has not cracked verification, and does not talk about it enough. One panelist expects that in the next one to two years, the conversation will move from "how do we fix all the vulnerabilities" to "how do we continuously and formally verify our whole environment". Others were more careful: formal verification is hard and expensive, and the first gains will probably come at runtime (reading logs and fixing issues), or from applying risk-based judgment using the systems of record a company already has.

### How security jobs change

How do security jobs change with AI? The panel gave several answers:

- **The CISO becomes one of the most technical people in the room.** They must understand what happens at every level of the organization and push safe AI adoption across the company without killing productivity. Evan expects more hybrid CIO, CISO and CTO roles.
- **From "the no police" to business partner.** Derek described security teams moving from saying no to guiding the business on risk. The CISO must speak the technical language, think like a builder, understand every part of the business, and have the risk-versus-reward conversation with every leader and every engineer.
- **Educator, and the calmest person in the room.** With CVEs coming out faster than ever, part of the job is to explain the real impact before stopping the whole company.
- **Security teams become product teams.** Michael said security teams already work more like product teams that build tools embedded in software teams, so that engineers fix issues at the source without being slowed down. One CISO gave an example: a developer in their company built and shipped a tool to find which IAM roles you need, on the security platform, after a safety by design review. Security was happy about it.
- **Analysts become builders.** A key challenge raised at the end: how do you turn security analysts into builders and engineers, fast enough? It is a real change of skills.
- **Accept losing some control.** Chet summed it up as "engineering trust": the CISO cannot have every decision go through them anymore, and has to trust the guidance, tools and processes in place. This is what "governing autonomy" means.
- **Bigger, not smaller.** Sunil expects the role to keep growing, maybe as important as the CFO within five years.

### What to tell a board

Asked what they would tell a board of non-security people:

- The rate of change is much higher than with cloud or mobile. AI is a double-edged sword. Embrace it more openly than past technologies, still measured, but less than before.
- Classic security KPIs no longer work. Not all security is equal: development, production and finance need different controls and different measures.
- Better questions to ask: what share of our operational workflows is fully agentic, and how effective is each agent? What threats is our business uniquely exposed to (not a generic risk register)? Which controls apply, and what are we doing to improve?
- Automate security reviews, and focus on business risk first.

### One year from now

The biggest surprise each panelist expects in one year:

- Entire classes of vulnerabilities eliminated, with supply chain still a pain point.
- A moment where security systems visibly improve themselves.
- Trust in **self-healing and self-remediation** arriving much faster than people expect today, even if many teams still say they are not ready.
- **Vendor risk** turned upside down: with so much changing, CISOs will start asking whether they can still trust their critical vendors.

Chet's practical advice for companies with no agents yet: ask every employee to pick one piece of their daily work and, within 30 days, have an agent do it end to end. Then ask them to make it run in half the time.

### How the panel feels

To close, Chet asked each panelist for one word to describe how they feel about where security is today:

- Evan McHenry: **optimistic**
- Derek Bush: **energized**
- Sunil Potti: **thoughtful**
- Michael D'Angelo: **excited**

Despite the pressure, all four words were positive. As one panelist put it during the discussion, trying to stay ahead of AI is a losing game: what matters is to learn faster than everybody else.

---

## What we take away at Bedrock

- **Humans stay in the loop, but their place changes.** The trust ramp (in the loop, on the loop, autonomy) is a simple way to decide, task by task, how much we let an agent do.
- **Measure risk removed, not vulnerabilities found.** AI will keep finding more. What matters is what we fix, and how fast.
- **Think in attack chains.** A low-rated finding can be the missing link to sensitive data.
- **Know your agents.** Shadow agents, MCP servers and packages pulled by agents are now part of our attack surface and our supply chain.
- **Package our knowledge.** Robinhood's knowledge graph of standards and past exceptions is a good model to give agents the context they need, and to get security feedback earlier, at design time.
- **Security as a builder.** Security people who build tools that engineers use, and engineers who contribute to them, is the direction all panelists described.

## Credits

- Talk: "The Future of Security" (SEC001), AWS re:Invent 2026.
- Speaker: **Chet Kapoor** (AWS).
- Panel: **Evan McHenry** (Robinhood Markets), **Derek Bush** (Infor), **Sunil Potti** (Cisco) and **Michael D'Angelo** (OpenAI).
- The diagrams in this article are our own illustrations of the content presented by the speakers. All ideas and examples are theirs and belong to their companies and Amazon Web Services.
