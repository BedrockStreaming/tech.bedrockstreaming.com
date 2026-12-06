---
layout: post
title: "re:Invent 2026: the old security playbook is dead"
description: "Notes from AWS re:Invent 2026 session SEC003: with AI, vulnerabilities are found and exploited faster than ever. How AWS rebuilt its security work to keep up, and what it means for how we handle CVEs at Bedrock."
author: [g_bouyge]
language: en
date: 2026-12-08
permalink: /2026/12/08/reinvent-2026-old-security-playbook-is-dead.html
topics: [security, ai, practices]
feature-img: "/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/header.jpg"
thumbnail: "/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/thumbnail.jpg"
---

> This article is part of a [series on AWS re:Invent 2026](/2026/12/08/aws-reinvent-2026.html), written by Bedrock Streaming team members who attended the event.

A new critical vulnerability every week, sometimes several. Tech, infrastructure and support teams pulled together again and again to patch as fast as possible. If this sounds familiar, the session **"The Old Security Playbook Is Dead"** (SEC003) at AWS re:Invent 2026 was for you.

On the mainstage of Security Day, **[Amy Herzog](https://www.linkedin.com/in/amy-herzog-98bb6/){:target="_blank"}**, Chief Information Security Officer of AWS, explained why patching SLAs, one-time security reviews and analysts working one ticket at a time cannot keep up with attackers who now use AI. She then showed how AWS rebuilt its own security work around agents, while keeping humans in charge.

<aside class="callout">
<p class="kicker">About the illustrations</p>
<p>Illustrations in this article are our own diagrams, based on the content presented by Amy Herzog. All credit for the ideas, figures and examples goes to the speaker and AWS.</p>
</aside>

---

## One goal: be faster than the attacker

Amy framed the whole talk around a single goal for security teams:

> The time a security issue is live in your systems has to be shorter than the time an attacker needs to use it.

To know what this means in practice, you need to watch two signals: how many new vulnerabilities are found, and how fast attackers exploit them. Both are getting worse.

![Two signals: CVE volume and time to mass exploitation](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/two-signals.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

### Signal 1: a new vulnerability every few minutes

In 2020, about 18,000 CVEs were reported in the whole year. In 2025, about 45,000. In 2026, with AI helping to find issues that were always there, the community reports **about 18,000 CVEs every month**. That is one new vulnerability every few minutes, and the rate is still going up.

### Signal 2: the zero-day clock is negative

The second signal is on the attacker side. The median time between the disclosure of a vulnerability and its mass exploitation fell from **298 days to 70 days**. And about **8%** of the vulnerabilities that reached mass exploitation were exploited **before** they were publicly disclosed.

![The zero-day clock is negative](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/zero-day-clock.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

In other words, on average the "zero-day clock" is now negative: attackers act before defenders even know what to patch. As Amy put it, at this point we have to "confront physics".

### Severity is not what predicts speed

One finding stood out for us. Critical and high vulnerabilities reach mass exploitation at about the same pace: a median of 138 days for criticals and 142 days for highs. A process that says "criticals first, highs later" does not match what attackers do.

Amy's advice: **prioritize by what an attacker can actually reach**, not by the severity label alone. In her words, she would rather patch a reachable high than an unreachable critical, any day of the week.

---

## What attackers look like now

AWS watches attackers with **[MadPot](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence){:target="_blank"}**, its global network of honeypots. The sensors mimic real services (SSH, databases, web apps and, recently, AI platforms) with no customer data in them. Some figures from the talk:

- Most attackers now reach a new endpoint **in under a minute**. The fastest first contact was **25 seconds**.
- Attacks on AI systems are the fastest growing category: about **+800%** between Q1 and Q3 2026, against about +80% for everything else. The fastest first contact on a new AI sensor was **87 seconds**.

### An AI agent breaks into a decoy MCP server

![An AI agent breaks into a decoy MCP server in under 13 minutes](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/ai-intrusion.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

The most striking example of the talk was a decoy [MCP](https://modelcontextprotocol.io/){:target="_blank"} server set up in July. It advertised custom tools that seemed to return credentials. These tools were made up: no documentation, nothing to learn from.

- The attacker called the credential tool **350 milliseconds** after getting the tool definitions.
- It validated and used the stolen keys in **under 10 seconds**.
- It then ran a fast and methodical intrusion: parallel SSH sessions, persistence through scheduled jobs, a search for AI service keys to widen access, and **five different exfiltration attempts**, moving to the next one each time one failed.
- In total: **94 actions in under 13 minutes**. Nothing succeeded, since every credential was synthetic.

Why AWS believes this was an autonomous agent: machine-speed understanding of unknown tools, an "inference rhythm" (pauses only when changing approach, not to rest), and above all **zero typos** across 94 actions. AWS analyzed over a thousand captured system prompts, and about a third belonged to coordinated attack frameworks like this one.

The conclusion is simple: the idea that you have a few hours to page a team and react to a new exposure is dead. When the first contact comes after 87 seconds, the response has to be built into the system ahead of time.

---

## The new playbook at AWS

Amy was clear that this is not a reason to give up. She called herself "the most optimistic security person" she knows. But the gains require a revolution in how teams work, not an evolution. She also asked to stop seeing incident response, vulnerability management and detection as separate disciplines, and to think of them as **one closed learning loop**.

### Threat intelligence: a fleet of agents instead of one analyst

Turning public reports and internal telemetry into actions used to take a skilled engineer a good part of a day per thread. AWS built a fleet of analyst agents (internally called "ThreatLobster") that monitor open-source and internal threat reports and analyze them against AWS data:

- One analysis went from **240 minutes to 8 minutes**, a 30x reduction.
- The agents run in parallel, for about **10x the throughput**.
- Malicious IPs and domains are now **80% less likely** to touch customer resources.

The analyst is still there, but now works on richer, synthesized data instead of pulling a single thread through a growing queue.

### Detection: aim for 100x, not 10x

![From a new vulnerability to a new detection](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/detection-loop.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

The detection flywheel (spot a new threat, build a detector, respond) used to take two to three weeks at AWS, which they considered fast. This year, agents study each new vulnerability, model the attacker, generate a detection signature, deploy it and help tune it. Changes reach the global telemetry fleet in hours instead of weeks or months.

A lesson we liked: Amy first gave her teams a goal of **10x faster**. Most teams could reach it with small changes, by cutting one slow step of their workflow. That was not enough. Raising the goal to **100x**, or working backwards from a five-minute window, is what forced the real changes.

AWS processes about **2.9 trillion security events per hour**. At that volume, AI helps to spot unknown attacker patterns. One anomaly agent reaches 85% precision and blocks more than 1,800 malicious IPs a day. Amy also reminded the audience that defense in depth still applies: what slips past network detection must still be caught on the host. And credential compromise remains a top target: AWS saw a **74% increase** in compromised credentials it found and notified customers about this year.

### Incident response: an open-source agent

Investigations still often move at human speed, because evidence is never in one place: API activity, key history, resource inventory and detection findings all have to be stitched together.

The AWS Customer Incident Response Team (CIRT) built an agent from the method its own responders use. It works a suspected compromise alongside the responder and returns a verdict in minutes: what happened, how serious it is, what caused it, and what to fix first. It separates **what it confirmed**, **what it infers** and **what it cannot see**, and shows the evidence for each conclusion. The last part is useful in itself: it maps your visibility gaps.

AWS announced that this agent is now open source: **[sample-incident-response-agent](https://github.com/aws-samples/sample-incident-response-agent){:target="_blank"}**.

### Supply chain: stop malicious packages before the build

We all depend on open-source packages, and attackers know it: one compromised package can reach a huge number of downstream users. AWS built **Package Hound** to stop malicious packages before they enter Amazon's build systems. It scans new releases, confirms suspicious code with an LLM layer, quarantines bad packages with DNS, IP or registry blocks, and acts on the indicators of compromise it extracts.

- **3.7 million** library releases scanned last quarter.
- **98.7%** of scans finish within 10 minutes of a release going live.
- **186** package compromise risks to internal builds stopped in one quarter, up 181% year over year. Findings are shared with maintainers and the community.

The first version of its "download and detonate" sandbox was prototyped by one engineer in a week, with AI. Before, Amy said, it would have been a two-quarter project. The slide summed it up: **the one-time security gate is dead**, replaced by continuous evaluation.

### Finding vulnerabilities: the harness matters more than the model

![The harness matters more than the model](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/harness.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

AWS has used AI to find vulnerabilities in its own systems for a couple of years. Their first belief was that a better model gives better results. When they moved from Opus to a "Mythos-class" model (see [Project Glasswing](https://www.anthropic.com/project/glasswing){:target="_blank"}), they found the opposite: with their existing setup, **the older model worked better**. They had to retune everything.

What made the difference was the **harness** around the model: the context given to it, the scaffolding that directs it, and the checks on candidate findings. Frontier models are trained mostly on web apps. They do not know the AWS architecture or threat model, so without help they are slow, use many tokens and are often wrong. With a harness that knows the services and the security invariants AWS cares about, they saw a step change.

AWS agents now work like their experts: they read a service, form a hypothesis, write and run a proof-of-concept attack, check the logs, and only then report. A service team receives a **reproducible finding**, not a model opinion. And the number to watch is not how many "critical" issues the AI found, but whether you found the ones that matter. With this approach AWS fixes **161% more issues** than a year ago.

This work led to **[AWS Continuum](https://aws.amazon.com/continuum/){:target="_blank"}**, announced this week, which offers model-specific security harnesses so customers do not have to build and retune them each time a new model comes out.

### Fixing: don't just find the issue, generate the fix

![Don't just find the issue, generate the fix](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/fix-pipeline.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

Findings are only useful if they get fixed, and findings now outpace available people. At AWS, the context of a finding (service context, proof of concept, guardrails) follows it to a fix engine that proposes a change that solves the root cause, checked against the security bar. The goal is a fix good enough to merge after a quick human or agent review.

- About **70%** of findings now come with a proposed fix.
- Last month: **63,000 code fixes** generated, in **12,000 code reviews**, without one human-to-human conversation with the builder teams.

For Amy, this continuous evaluation, and not point-in-time remediation or patching SLAs, is the right answer. What matters is when an issue stops being reachable.

---

## What has not changed

After half an hour on new tools, Amy insisted on what is not new. Attackers still want credentials, misconfigurations and unpatched CVEs, and now also tokens to run inference at someone else's cost. Fixing these used to be a "someday" problem, because the chance that one issue would be exploited was small. **The basics are still the basics, but now we need to fix them in seconds.** The good news: the same agentic shift that helps attackers also makes this reachable for defenders.

## The human moves up a level

![The human did not leave, the human moved up](/images/posts/2026-12-08-reinvent-2026-old-security-playbook-is-dead/human-role.png)
_Diagram based on the talk by Amy Herzog (AWS), AWS re:Invent 2026._

Amy compared this moment to the move from assembly to high-level languages. Few people write assembly today, and software engineering did not become less important. She sees the security engineer on the same path: the job is to build and tune systems that act faster than the attacker, and to judge whether they do what we want.

- The analyst no longer works one thread at a time, but looks across synthesized data for patterns.
- The responder reviews a complete investigation, including blind spots, and drives the work to close them.
- The builder reviews a proposed fix, or lets their agent do it, and moves on to the next product.

She does not like the phrase "human on the loop", because it implies the loop stays the same. Her team does not have less to do: the work is more senior, and, in her words, it makes people feel ahead instead of worn down.

## A word from Visa

In the second part of the session, **[Subra Kumaraswamy](https://www.linkedin.com/in/subrak/){:target="_blank"}**, CISO of Visa, shared how Visa approaches the same problem in payments. Without going into details, his message matched Amy's: finding vulnerabilities is no longer the bottleneck, prioritizing and fixing them at machine speed is. Like AWS, Visa found that the model alone is not enough and built its own harness around it. Visa open-sourced it as the **[Visa Vulnerability Agentic Harness](https://github.com/visa/visa-vulnerability-agentic-harness){:target="_blank"}**. He also stressed that AI is good at chaining two "low" and one "medium" vulnerability into something exploitable, another reason not to rely on severity labels alone.

---

## What this means for us at Bedrock

This talk hit close to home. Like many companies, at Bedrock we now see new critical vulnerabilities almost every week. Each one starts the same work: find out whether we are affected, where, and how badly, then patch, rebuild and redeploy. This involves many teams at once: developers, infrastructure, and support, who must work together to fix the issue as fast and as cleanly as possible, while still delivering the rest of their roadmap.

We use **[Wiz](https://www.wiz.io/){:target="_blank"}** to detect vulnerabilities and misconfigurations across our cloud environments, and we invest in automation to reduce the manual work between "a CVE is published" and "the fix is in production". The talk gave us a few clear directions:

- **Prioritize by reachability, not by score.** A critical CVE in an image that is not exposed matters less than a high one on a public endpoint. Our tooling already gives us exposure context: we want to make it the main input of our prioritization.
- **Measure the time an issue stays live.** A patching SLA per severity is not the right target anymore. What matters is how long a vulnerability stays reachable in production.
- **Set the goal at 100x.** Small improvements to the current process will not be enough when the volume keeps growing every month.
- **Generate the fix, not only the ticket.** A finding with its context and a proposed change (a dependency bump, a base image update) saves a lot of back and forth between security, infrastructure and product teams.
- **Watch the supply chain.** Dependencies and base images are where many of our CVEs come from, and where a malicious package could enter.
- **Keep humans in charge.** The goal is not to remove people from the loop, but to let them spend their time on judgment and on the hard problems, not on repetitive patching.

## Credits

- Talk: "The Old Security Playbook Is Dead" (SEC003), AWS re:Invent 2026.
- Speakers: **[Amy Herzog](https://www.linkedin.com/in/amy-herzog-98bb6/){:target="_blank"}** (AWS), with **[Subra Kumaraswamy](https://www.linkedin.com/in/subrak/){:target="_blank"}** (Visa).
- The diagrams in this article are our own illustrations of the content presented by the speakers. All ideas, figures and examples are theirs and belong to their companies and Amazon Web Services.
