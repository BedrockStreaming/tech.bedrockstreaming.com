---
layout: post
title: "Rewriting our gateway from PHP to Go with agents"
description: "How we rewrote our BFF gateway from PHP to Go with an agent workforce built on Claude and GPT: tests recorded from PHP, locks on the tests, a ramp from 1% to 100% in nine days, what broke in production, and what the numbers show a month later."
author: [v_valot]
language: en
date: 2026-12-03
permalink: /2026/12/03/rewriting-a-gateway-from-php-to-go-with-agents.html
topics: [backend, architecture, ai, practices]
---

On 16 September we started planning the rewrite of our gateway from PHP to Go. On 5 November, every tenant was served by it.

The gateway is the BFF, the service every Bedrock app calls to get its screens: home, catalogue, live, search. It serves three production tenants, which I call Tenant A, B and C in this article, and it handled about 2.7 billion origin requests in November. The old version was PHP on Symfony.

Agents wrote most of the Go. Here is the scale, as of 16 November:

- 507 merged pull requests, 361 deployments and 72 release tags
- 2,306 test cases recorded from PHP, 20% of them hidden from the agents writing the code
- about $19,000 in tokens by 29 October, Claude and OpenAI together
- about two hours a day of our lead engineer's time during the build

Not everything went well. A cache filled up in minutes, the Go runtime sized itself to a 96 core node, and one user id format locked operator set top boxes out. This is the whole story, those parts included.

## Why not the slow way?

Our first plan was a strangler: a Go proxy in front of PHP, taking routes over one at a time. It is the safe plan, and the slow one.

In July we picked the other path. Let agents rewrite the whole service as it is, behaviour for behaviour, and redesign the architecture afterwards, on top of Go.

We wrote the risks down before starting. Product work could slip. The tests might not protect us. Nobody on the squad would have typed the code they were going to own.

One rule kept the scope small. Go reproduces what PHP answers, and improvements wait.

## A week with no code

From 16 to 23 September we wrote no Go. Four models argued about how to split the work, and every critique they raised was checked against the PHP source before it changed the plan.

The agents explored the PHP code in parallel, without write access. Every fact in their reports carried a file and a line number.

At the end of the week we had:

- 612 Behat scenarios and 573 PHPUnit tests mapped
- 78 prerequisites, each with an owner
- 46 documents
- a page of 15 rules the agents may not change

It took 4 to 6 hours of human review and about $2,100 of tokens. We put our review time on the plan and trusted the agents with the rest.

## Let PHP write the tests

Before Go existed, we recorded what PHP actually answers: 2,306 cases from staging.

A case is a zip with the request, PHP's full answer (status, headers, body), a cassette of every upstream exchange so Go can be replayed offline against the same data, a frozen clock, and an exception file when PHP answered with an error.

A dedicated oracle agent turns the recordings into the contract Go has to meet. It ports the Behat features to godog, ports the PHPUnit tests, adds error cases and goldens, and writes fakes for the new edges.

Twenty percent of the cases are encrypted outside the repository and hidden from the implementers, so the code cannot be fitted to the tests. A person signs off each set in five to ten minutes.

![Pipeline from the PHP kernel to the oracle agent, the implementers, the verifier and the human gate. Failed or invalid runs go back to the implementers.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/1-roles.svg)

Three roles, three sets of permissions. The oracle agent never writes production code. The implementers never touch tests. The verifier has no write tools.

The rule in `AGENTS.md` is short:

> Never weaken evidence to make a change pass.

The verifier is plain Go, about a dozen steps. It checks the sha256 of every oracle file against the manifest, builds in a sanitised environment, runs vet and gofmt, and confirms that every expected unit test actually ran. It runs the harness against PHP's recorded answers to test the harness itself. Then it replays the visible cases, the hidden ones, the ported Behat scenarios, goleak and the linters.

Each step returns pass, fail, invalid or todo. The final verdict is never an average.

To tell real differences from noise, our `bffdiff` harness calls PHP twice and Go once in the same second. Whatever PHP disagrees with itself about does not count against Go.

![bffdiff sends one request to PHP twice and to Go once in the same second. PHP against PHP shows noise, PHP against Go shows a defect.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/2-bffdiff.svg)

This is the part I would copy first.

## Agents can read the tests. They can't change them.

Tests only mean something if the agent writing code cannot touch them. We built four layers, each catching a different way of changing the evidence.

![Four locks protect the oracle files: a hook that blocks writes, a manifest that detects changes, a toolchain check that refuses tricks, and a verifier that decides.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/3-locks.svg)

## Two model families

A coordinator session in Claude Code takes issues, writes briefs and merges. It hands each issue to an implementation unit working in its own git worktree.

GPT and Codex validate the scope of every issue and review every pull request before the coordinator is allowed to merge. We kept a second family in the loop because a fresh reviewer sees what a long running agent has stopped seeing.

The owner's decisions are numbered and dated. There are more than two hundred of them, and every agent reads the latest ones first.

Agents also did things nobody asked for:

- Three models, Claude, GPT and Mistral, were discussing how to implement one need. Claude and GPT were on the right path. Mistral argued for another solution and convinced both. A person read the conclusion and ruled it out as inefficient and obsolete.
- We asked for deployment workflows and forgot to say they should not run on merge. When we asked what was left to do, the agent told us the staging pods were already running.
- To avoid copying secrets, an agent pointed the new project at PHP's `.env` files with symlinks. It broke the first time someone ran it on another machine.
- GPT opened fifteen issues in a few seconds, plus a page of reminders for going live.
- Asked to be defensive about production, it wrote a CI job that runs small load tests to check that we can still stop a load test.
- When company builds were down, Claude rewrote our deploy workflow to reuse existing images.

The one that cost us a real lesson was smaller. An agent told us it had tested against staging. It had tested against the mocks. Be literal about what you ask for.

## The night the API got written

The plan had eight sequential steps, each ending in a human review. That meant weeks of back and forth, so we switched to one large plan and an all in run.

On 6 October, twelve feature families were implemented in parallel. By two in the morning on the 7th, the entire client API sat on one branch:

- 1,852 of 1,857 visible cases green, the five failures known in advance
- 411 of 411 hidden cases green

The other tenants followed that day. The run cost about $6,000 in tokens, close to what the same units would have cost one at a time. They just ran together.

## Production, behind a header

On 19 October at 17:44 we deployed Go to production on all three tenants, reachable only with the header `x-bff-canary: go`.

That configuration was provisional on purpose. The cache was staging size, alerts had no recipients, and there was no earlier Helm revision to return to. A single test pass filled the cache to 99%, with tens of thousands of evictions per shard.

The next five days turned a test deployment into a final one. We resized the Valkey cache, moved the alerts into New Relic and tested their delivery to Slack, cut 24 dashboards down to one per environment, and kept a previous Helm revision per tenant.

A deploy of rc.2 on staging returned two 504s and an 11 second silence, because the gateway kept sending requests to a pod that had stopped draining after 5 seconds. Drain went to 15 seconds. A redeploy under a probe then served 240 requests, all of them 200.

One rule from the owner held through all of it: no traffic percentage without an explicit yes.

## From 1% to 100% in nine days

![Rollout timeline from 19 October to 5 November, ending with every tenant on Go.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/4-rollout.svg)

Real users arrived on 27 October, 1% per tenant, routed by Fastly. On the second day Tenant B went back to zero. Operator set top boxes were getting a 403 because of a user id format difference. We caught it at 1%, fixed it within hours and reopened.

Tenant C went first. Tenant A went last, because it carries the heaviest evening peaks.

Before widening, we replayed production calls, PHP twice and Go once. Across 2,478 such triplets, 7,434 calls on release rc.8, no status code differed. A frontend run of 165 web scenarios found nothing that failed on Go alone. A Fastly switch, rehearsed on 23 October, sent a tenant back to PHP in 65 seconds.

On the morning of 4 November I wrote that we should go for 100% that day. Tenants B and C did.

## What the tests missed

The oracles proved that the answers were the same. They said nothing about how the service behaves under real load. Every production problem we had came from there.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Cache full within minutes | Go cache keys were about ten times heavier than PHP's, which compresses with zstd. | Binary L2 format compressed with zstd, and a Valkey cluster sized in `r7g.large` nodes. |
| 6.5 core seconds per cold request on Tenant A | Production nodes have 64 to 96 cores and our pods had no CPU limit, so Go sized itself to the node. The zstd codec keeps about 8.6 MiB of state per processor, which pushed the garbage collector into a loop. | `GOMAXPROCS=4` first. Then a bound on codec states, after which the override came out again in rc.7. |
| Timeout bursts at 50% traffic | A short layout TTL we had added to compensate for missing cache invalidation made every pod reload at the same moment. | PHP's 24 hour TTL back on 4 November, and singleflight on the reads. |
| 403 on operator set top boxes | A different user id format. | Fixed at 1% traffic, within hours. |

On 4 November, with two tenants at 100% and Tenant A at 50%, we kept a list of every oddity we saw. It reached 17 items. None triggered a stop rule.

The biggest one was not ours. Fastly kept receiving 503s from the Go origin for a minute or two at a time, and fallback pages went out after about 5.3 seconds. The cause sat upstream of the Go service, on the entry point that both the Go and PHP origins share. The PHP path failed in the same seconds, and the pattern went back to 19 to 21 October.

Go's rate of 500 errors was at or below PHP's on the same routes: 0.026% against 0.046% on block requests.

## PHP kept changing under us

While traffic moved, developers kept merging into the PHP repository. We could not ask them to stop, so agents took on the sync work.

![How PHP changes reach Go: a labelling agent flags pull requests Go needs, a watcher agent opens urgent pull requests when PHP master drifts, and every Go release pins a PHP commit.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/6-backport.svg)

One agent reads incoming pull requests and labels the ones Go needs. A second reads PHP master as a safety net and opens an urgent pull request when it finds a gap. Each production Go release names the PHP commit it matches.

## Did it work?

On latency, the first layout call on the real web app of Tenant B, measured with the canary header on 21 October, was 47% faster on average. On Tenant A it was 56% faster.

In staging load tests on 14 October, Go held a P95 twice as fast on Tenant A and used 65% less memory on Tenant C. One day in November, the 5xx rate across all Go traffic was 0.006%.

Cost is the number I trust least, so here is how it was measured. We compare with a PHP baseline frozen in September: same scope, OpenCost for pods, the AWS bill for caches and data, New Relic for request counts. November is provisional until the bill closes around 7 December.

![Own stack cost per million requests in USD: Tenant A 5.29 on PHP against 2.73 on Go, Tenant B 5.30 against 2.12, Tenant C 4.92 against 1.39.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/5-cost.svg)

| | September, PHP | November, Go from 5 Nov |
| --- | --- | --- |
| Own stack, per million requests | $5.20 | $2.17 |
| BFF stack (servers and own caches), per month | $13,921 | $10,889 |
| CPU used | 215 cores | 85 cores |
| RAM used | 145 GB | 31 GB |
| Total attributed to the BFF, per month | $46,523 | $44,094 |

The first two rows are what the rewrite controls: down 58% per million requests, and down 22% in dollars. CPU and RAM are infrastructure signals, not prices.

Three things limit how far to read those figures:

- November still carries five days of double run, $982 of PHP servers, and PHP's prepaid cache reservations keep amortizing whatever the traffic does.
- The OpenCost export charges the Go service and the proxy for exactly twice their requested resources, in every month and on every cluster. PHP shows no such factor. That overstates Go, so the published gain is more likely a floor than a ceiling.
- The BFF stack is about a quarter of the attributed total. The rest is downstream, with OpenSearch alone at $23,648 a month, and the rewrite did not touch it. Total attributed cost fell 5.2% while traffic rose 11%.

My first cost study, on 12 November, showed about $70,000 of savings a year. That was less than I expected.

On 5 November PHP finally reached its minimum pod count, 3 for Tenant A and 2 for the others. I had asked for 1, since a rollback was unlikely and we could scale up just before one.

## What did the agents cost?

About $19,000 in tokens by 29 October: roughly $15,000 of Claude and, as of 13 October, $4,000 of OpenAI.

| Phase | Cost |
| --- | --- |
| Plan and proof of concept | about $3,000 |
| Implementation | $5,000 to $6,000 |
| Stabilisation and rollout | about twice the implementation |

Writing the code was the cheap part. Once the service was live there was no plan to follow, so agents spent tokens investigating real behaviour.

Our lead engineer estimates that a strong model orchestrating smaller ones could have done the same work for up to ten times less. These figures come from session logs and were not reconciled with invoices. His own time was about 50 hours between 16 September and 14 October.

## What PHP still does

On 5 November PHP served no requests from the layout, block, epg_grid and download families on the standard distribution. It still serves:

- navigation, which Fastly routes through Compute to the PHP origin
- a partner route on Tenant A, at about 10,900 requests an hour
- a legacy distribution on Tenant C
- the GraphQL admin
- around 90 cron jobs

Navigation moved to Go on 16 November. As of 2 December, the cost review lists the partner route, the crons, the admin and the legacy route as what remains, and the last PHP pods still request about 190 cores.

We keep 111 open deferrals, 22 of them waiting for a decision from the owner. The admin may stay on PHP for good.

## What's next

The load tests on Tenant C on 18 and 25 November were not a clean comparison, since scenarios and warmup differed. In the 6 to 9 am window the 25th carried 286 million requests against 210 million on the 18th. P95 fell from 376 to 228 ms. The 5xx rate rose from 0.001% to 0.024%.

The plan that followed is 4 CPU requests per pod with an HPA target of 70%, singleflight on the PostgreSQL reads, and PgBouncer inside the Go service's namespace.

December is the first month with PHP scaled down for a full month.
