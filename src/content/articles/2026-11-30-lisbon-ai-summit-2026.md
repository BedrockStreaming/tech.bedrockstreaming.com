---
layout: post
title: "Lisbon AI Summit 2026: What Happens After the AI Demo"
description: "Our takeaways from the Lisbon AI Summit 2026: AI trust, guardrails for agents, the quality gap between prototype and production, and why the hallway conversations mattered as much as the talks."
author: [s_nayem, h_marin, r_arani]
language: en
date: 2026-11-30
permalink: /2026/11/30/lisbon-ai-summit-2026.html
topics: [machine-learning, practices, culture]
thumbnail: /images/posts/2026-11-30-lisbon-ai-summit-2026/team.jpg
---

In June, Shahadat, Hermenegildo and Reza attended the **Lisbon AI Summit 2026**, an event about enterprise AI adoption, AI product development, agents, automation and the future of work. It is not a developer conference: there was little live coding and few deep dives. But it was a great place to hear how companies actually put AI into production, and to talk with the people doing it. One message came back in almost every session: **AI is no longer a side experiment, and the hard part starts after the demo**.

![Shahadat, Hermenegildo and Reza in front of the Lisbon Summit AI wall](/images/posts/2026-11-30-lisbon-ai-summit-2026/team.jpg)

Here is what we learned, what it means for the way we build streaming products, and why events like this are worth it for engineers.

---

## 🏛️ Three Rooms, One Hallway

The summit ran three parallel rooms, so we split up and compared notes during the breaks:

- **Room 1:** business, strategy, enterprise AI, governance and product leadership.
- **Room 2:** AI product development, practical implementation, adoption challenges and change management.
- **Room 3:** workshops and masterclasses, with a more hands-on approach.

Coffee breaks took place in Pavilion 4, which quickly became the real networking hub. Coffee, water and a generous lunch were available all day, which kept the conversations going between sessions.

![The lunch buffet at the Lisbon AI Summit](/images/posts/2026-11-30-lisbon-ai-summit-2026/lunch.jpg)

---

## 🚀 AI Is Leaving the Experimentation Phase

A recurring message across talks: companies are now integrating AI into products, operations and internal workflows. The question has shifted from **"Can we use AI?"** to **"How can we use AI safely and efficiently at scale?"**

For engineers, that shift has a very concrete meaning. An AI feature gets the same requirements as any other production feature: monitoring, alerting, on-call, cost budgets and security reviews. It is the same discipline we already apply to the APIs and players that serve our viewers every day, now applied to models.

---

## 🔐 Trust Is the Real Bottleneck

Several sessions focused on trust, governance, privacy and security. Dr Bertie Müller (Swansea University) framed it well in his talk, _The AI Trust Challenge: Securing Autonomous Systems_.

![Dr Bertie Müller presenting The AI Trust Challenge: Securing Autonomous Systems](/images/posts/2026-11-30-lisbon-ai-summit-2026/ai-trust-challenge.jpg)

Companies are excited about AI, but the same concerns came up again and again. Each one maps to an engineering practice:

- **Hallucinations:** ground answers in your own data, show the sources, and measure accuracy with evaluations instead of trusting a few manual tries.
- **Data privacy:** know exactly what data leaves your infrastructure, and strip personal data before it reaches a prompt. With viewer data and GDPR, this is a baseline for us, not an option.
- **Security:** treat model output and retrieved content as untrusted input. Prompt injection is the new SQL injection.
- **Governance and accountability:** log prompts, tool calls and decisions, so you can explain afterwards why the system did what it did.
- **Agent autonomy:** keep a human in the loop for anything irreversible.

Many speakers agreed that **trust will be one of the biggest factors deciding which AI projects succeed**.

---

## 🤖 Agentic AI: Opportunities and Guardrails

AI agents were one of the most discussed topics. The opportunities are clear: automation, productivity gains and faster execution. So are the concerns: quality gaps, monitoring, control, decision transparency, security risks and unexpected behaviour.

Dmytro Butenko (EPAM) put numbers on the quality gap. AI gets you roughly 80% of the way at the ideation stage (prototypes, quick concepts), but in production design work the result can land anywhere between 20% and 80%. What makes the difference is not the model but the context around it: **design system quality, instruction quality, harness quality and expert judgement**.

![Dmytro Butenko presenting the quality gap between AI ideation and production design](/images/posts/2026-11-30-lisbon-ai-summit-2026/quality-gap.jpg)

This matches our own experience with AI-assisted development: agents perform much better on a codebase with clear conventions, good tests and up-to-date documentation. Investing in that context pays off for humans and agents alike.

The general consensus was that agents will become more and more important, but they need strong guardrails. In practice, that looks like a loop where every step is controlled and traced:

<div class="mermaid">
flowchart LR
    R[Request] --> P[Agent plans next step]
    P --> Q{Read-only action?}
    Q -->|yes| T[Run tool]
    Q -->|no| H[Human approval] --> T
    T --> L[Trace step, tokens and cost]
    L --> B{Goal met or budget spent?}
    B -->|no| P
    B -->|yes| O[Answer or stop]
</div>

- **Least privilege:** give the agent only the tools it needs, read-only by default.
- **Approval for write actions:** anything that changes data or talks to the outside world goes through a human.
- **Budgets:** cap the number of steps, tokens and cost per task.
- **Tracing:** record every step, so a weird result can be replayed and understood.

---

## 🧪 Reality Is Harder Than the Demo

One of the most interesting themes was the gap between AI demos and production systems. Antonio Rocha described a pattern that many in the room clearly recognized:

![Antonio Rocha presenting the Day One to Month Six pattern](/images/posts/2026-11-30-lisbon-ai-summit-2026/day-one-to-month-six.jpg)

- **Day one:** the demo works, and progress feels real because the prototype is visible.
- **Month two:** unvalidated assumptions become architecture, data flows and promises.
- **Month four:** teams, integrations and stakeholder expectations grow, and the choices get harder to walk back.
- **Month six:** the cost appears. Adoption is weak, outcomes are unclear, and correction is expensive.

> "With AI, by the time the problem becomes visible, the cost of fixing it is no longer small."

Several speakers insisted that a successful AI product depends less on picking the best model and more on:

- **Data quality:** a model answering from stale or messy data gives confidently wrong answers.
- **Evaluation:** outputs are not deterministic, so classic assertions are not enough. A set of real inputs with expected behaviours, run on every prompt or model change, works like a regression test suite.
- **Reliability:** timeouts, rate limits and provider outages need fallbacks, like any external dependency.
- **Operational maintenance:** models get deprecated and behaviour changes between versions. Pin versions and treat prompts as code.
- **User adoption:** a technically great feature nobody uses is still a failure.

Many of these challenges only show up after deployment, which is exactly why they need to be planned from day one.

---

## 🤝 Beyond the Talks: What We Learned From People

The most valuable part of the summit was not the presentations but the people. Engineers, founders, AI practitioners, consultants, product managers and business leaders, many of them already running agents, copilots and automation platforms in production. The atmosphere was very positive, and people were genuinely happy to share what worked and what did not.

- **Ask what broke, not what you use:** "What went wrong after launch?" opened far better conversations than "Which model do you use?".
- **Listen to non-engineers:** product managers and business leaders talked about AI in terms of value and risk. A useful reminder for engineers who tend to start from the technology.
- **Explain your context in 30 seconds:** a short, clear description of what we build made people engage and share comparable experiences.
- **Breaks are part of the agenda:** the coffee line taught us as much as some sessions.

---

## 🎓 Why Events Like This Are Worth It

An enterprise AI summit might look like an odd fit for engineers. Here is why we think it is worth it:

- **See where the industry really is:** meeting people who deploy AI in production gave us a much clearer picture than any newsletter.
- **Validate our direction:** hearing other companies struggle with the same trust, cost and quality questions confirmed some of our choices and challenged others.
- **Grow AI literacy beyond tech:** a lot of what we heard (trust, governance, measurable value) is just as relevant for non-technical teams. Sharing it is part of the job.
- **Build a network:** every conversation is a contact we can reach out to when we face a similar problem.

---

## 💬 Final Thoughts

The summit offered a good balance between strategy, practical implementation and hands-on workshops. The talks were useful, but the networking was just as valuable. The overall message was optimistic: AI adoption is accelerating and the opportunities are significant, but **success depends on trust, governance, adaptability and practical execution rather than on technology alone**.

For us, that means focusing on measurable value rather than AI for its own sake, keeping clear guidelines on how AI is used, and building agents with the same engineering discipline as the rest of our platform.
