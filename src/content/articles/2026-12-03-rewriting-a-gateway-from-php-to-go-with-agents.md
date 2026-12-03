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

On 5 November, every one of our tenants was served by Go. Seven weeks earlier the rewrite existed as a plan, and there was no Go code at all.

The service is the BFF, the gateway behind every app screen we ship: home, catalogue, live, search. In November it handled about 2.7 billion origin requests for three production tenants, which we call Tenant A, B and C in this article. The old version was PHP on Symfony. The new one was written mostly by agents. Claude models coordinated and implemented, and GPT and Codex reviewed every pull request from the outside. People decided traffic shares, rollbacks, secrets and production rights.

By 16 November the repository counted 507 merged pull requests, 361 deployments and 72 release tags. This article covers how the work was organised, what the rollout looked like, what broke after the tests were green, and what the numbers show a month later.

* TOC
{:toc}

## The bet

The first plan was a Go proxy that would take routes over from PHP one at a time. In July we chose a riskier path: rewrite the whole service as it is, behaviour for behaviour, and redesign the architecture afterwards, on top of Go. We wrote down the risks before starting. Product work could slip, the tests might not protect us, and nobody on the squad would have typed the code they were going to own.

One rule kept the scope small. Go reproduces what PHP answers, and improvements wait.

## A week with no code

From 16 to 23 September we only planned. Four models argued about how to split the work, and every critique was checked against the PHP source before it changed the plan. The agents explored the PHP code in parallel without write access, and each fact in their reports carried a file and line number. We mapped 612 Behat scenarios and 573 PHPUnit tests, listed 78 prerequisites with an owner each, and produced 46 documents. Before any of that, we wrote a page of 15 rules the agents are not allowed to change.

The week took 4 to 6 hours of human review and roughly $2,100 of tokens. We put our review time on the plan and gave the agents the rest.

## The tests are recorded from PHP

Before Go existed, we recorded what PHP actually answers: 2,306 cases from staging, each one a zip named after its route, section, entity, platform, identity and capacity token. A case holds the request, PHP's full answer with status, headers and body, a cassette of every upstream exchange so Go can be replayed offline against the same data, a frozen clock, and an exception file when PHP answered with an error.

A dedicated oracle agent turns the recordings into the contract Go has to meet. It ports the Behat features to godog, ports the PHPUnit tests, adds error cases and goldens, and writes fakes for the new edges. Twenty percent of the cases are encrypted outside the repository and hidden from the implementers, so the code cannot be fitted to the tests. A person signs off each oracle set in five to ten minutes.

<div class="mermaid">
flowchart LR
    php["PHP kernel<br>on staging"] -- "records 2,306 cases" --> oracle["Oracle agent<br>writes tests,<br>never production code"]
    oracle -- "80% visible<br>20% hidden" --> impl["Implementers<br>write Go,<br>never touch tests"]
    impl -- "branch" --> verifier["Verifier<br>no write tools,<br>runs hidden cases"]
    verifier -- "pass" --> human["Human gate<br>5 to 10 minutes"]
    verifier -. "fail or invalid" .-> impl
</div>

The rule in `AGENTS.md` is short:

> Never weaken evidence to make a change pass.

The verifier is plain Go with about a dozen steps. It checks the sha256 of every oracle file against the manifest, builds in a sanitised environment, runs vet and gofmt, confirms that every expected unit test actually ran, and runs the harness against PHP's recorded answers to test the harness itself. Then it replays the visible cases, the hidden ones, the ported Behat scenarios, goleak and the linters. Each step returns pass, fail, invalid or todo, and the final verdict is never an average.

To tell real differences from noise, our `bffdiff` harness calls PHP twice and Go once in the same second. Whatever PHP disagrees with itself about does not count against Go.

<div class="mermaid">
flowchart LR
    req["One recorded request"] --> php1["PHP, call 1"]
    req --> php2["PHP, call 2"]
    req --> go["Go, call"]
    php1 --> noise(["PHP against PHP<br>PHP's own run to run difference"])
    php2 --> noise
    php2 --> defect(["PHP against Go<br>what remains is a defect"])
    go --> defect
</div>

## Agents can read the tests, not change them

Tests only mean something if the agent writing code cannot touch them. We built four layers, each catching a different way of changing the evidence.

<div class="mermaid">
flowchart TB
    attempt["An agent tries to change a test"] --> hook["Hook<br>blocks the write"]
    hook --> manifest["Manifest<br>detects the change"]
    manifest --> toolchain["Toolchain check<br>refuses the trick"]
    toolchain --> verifier["Verifier<br>decides with hidden cases"]
</div>

| Layer | What it does |
| --- | --- |
| Hook | A Claude Code `PreToolUse` hook blocks writes on every oracle path, in every worktree: the Edit and Write tools, shell redirects, `sed -i`, `cp`, `mv`, `rm`, `gofmt -w`, and `git reset`, `restore`, `stash` and `clean`. |
| Manifest | A sha256 per oracle file. The manifest's own hash goes in the message of an annotated freeze tag that only the owner validates. A changed, missing or undeclared file makes the run invalid. |
| Toolchain check | The verifier refuses a `replace` or `exclude` in `go.mod`, a `vendor` folder, a `go.work` file, a failing `go mod verify`, and inherited `GOFLAGS` such as an overlay. |
| Verifier | Works on a clean copy with no write tools. Checks that the diff since the tag touches no tests, fixtures or tools, replays the hidden 20%, and runs at least six code mutations. |

## Two model families, and one rule about literal questions

A coordinator session in Claude Code takes issues, writes briefs and merges. It hands each issue to an implementation unit working in its own git worktree. GPT and Codex validate the scope of every issue and review every pull request before the coordinator is allowed to merge. We kept a second family in the loop because a fresh reviewer sees what a long running agent has stopped seeing. The owner's decisions are numbered and dated, there are more than two hundred of them, and every agent reads the latest ones first.

Multiple models also gave us our favourite failure. Claude, GPT and Mistral were discussing how to implement one need. Claude and GPT were on the right path. Mistral argued for another solution and convinced both. A person read the conclusion and ruled it out as inefficient and obsolete. A debate between models is only as good as the human who reads where it ends.

The other lesson was about wording. An agent told us it had tested against staging. It had tested against the mocks.

## The whole client API in one night

The plan had eight sequential steps, each ending in a human review. That would have meant weeks of back and forth, so we switched to one large plan and an all in run. On 6 October, twelve feature families were implemented in parallel. By two in the morning on the 7th, the entire client API sat on one branch with 1,852 of 1,857 visible cases green, the five failures known in advance, and all 411 hidden cases green. The other tenants followed that day. The day cost about $6,000 in tokens, close to what the same units cost one at a time. They ran together.

## Production, behind a header

On 19 October at 17:44 we deployed Go to production on all three tenants, reachable only with the header `x-bff-canary: go`. That configuration was provisional on purpose: the cache was staging size, alerts had no recipients, and there was no earlier Helm revision to return to. A single test pass filled the cache to 99%, with tens of thousands of evictions per shard.

The following five days turned a test deployment into a final one. We resized the Valkey cache, moved the alerts into New Relic and tested the delivery to Slack, cut 24 dashboards down to one per environment, and kept a previous Helm revision per tenant. A deploy of rc.2 on staging returned two 504s and an 11 second silence because the gateway kept sending requests to a pod that had stopped draining after 5 seconds. Drain went to 15 seconds, and a redeploy under a probe then produced 240 requests, all 200. One more rule from the owner: no traffic percentage without an explicit yes.

<div class="mermaid">
timeline
    title From the first header request to every tenant on Go
    19 Oct : Production behind a header
    27 Oct : 1% of users per tenant, routed by Fastly
    28 Oct : Tenant B back to 0 after a 403 on operator boxes
    2 Nov : Tenant C at 25%
    3 Nov : Tenant C at 50%
    4 Nov : Tenants B and C at 100% : Tenant A at 25%, then 50%
    5 Nov : Tenant A at 100%, every tenant on Go
</div>

Real users arrived on 27 October at 1% per tenant, routed by Fastly. On the second day Tenant B went back to zero: operator set top boxes were getting a 403 because of a user id format difference. We caught it at 1%, fixed it within hours and reopened. Tenant C went first and Tenant A last, because Tenant A carries the heaviest evening peaks.

Before widening, we replayed production calls, PHP twice and Go once. Across 2,478 such triplets, 7,434 calls on release rc.8, no status code differed. A frontend run of 165 web scenarios found nothing that failed on Go alone. A Fastly switch rehearsed on 23 October sent a tenant back to PHP in 65 seconds.

## What the tests did not catch

The oracles proved that the answers were the same. They said nothing about how the service behaves under real load, and every production problem we had came from there.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Cache full within minutes | Go cache keys were about ten times heavier than PHP's, which compresses with zstd. | Binary L2 format compressed with zstd, and a Valkey cluster sized in `r7g.large` nodes. |
| 6.5 core seconds per cold request on Tenant A | Production nodes have 64 to 96 cores and our pods had no CPU limit, so Go sized itself to the node. The zstd codec keeps about 8.6 MiB of state per processor, which pushed the garbage collector into a loop. | `GOMAXPROCS=4` first. Then a bound on codec states, after which the override came out again in rc.7. |
| Timeout bursts at 50% traffic | A short layout TTL we had added to compensate for missing cache invalidation made every pod reload at the same moment. | PHP's 24 hour TTL back on 4 November, and singleflight on the reads. |
| 403 on operator set top boxes | A different user id format. | Fixed at 1% traffic, within hours. |

On 4 November, with two tenants at 100% and Tenant A at 50%, we kept a list of every oddity we saw. It reached 17 items, and none triggered a stop rule. The biggest one was not ours. Fastly kept receiving 503s from the Go origin for a minute or two at a time, and the fallback pages went out after about 5.3 seconds. The analysis put the cause upstream of the Go service, on the entry point that both the Go and PHP origins share, because the PHP path failed in the same seconds and the pattern went back to 19 to 21 October. Go's rate of 500 errors was at or below PHP's on the same routes: 0.026% against 0.046% on block requests.

## Keeping PHP and Go aligned during the ramp

While traffic moved, developers kept merging into the PHP repository. Agents took on the sync work.

<div class="mermaid">
flowchart LR
    pr["PHP pull request"] -- "squad approves the merge" --> master["PHP master"]
    pr -- "reads each PR" --> label["Labelling agent<br>backport-bff-go"]
    label -- "if Go needs it" --> backport["Backport PR on bff-go"]
    master -- "watches" --> watcher["Watcher agent<br>diffs master for Go impact"]
    watcher -- "if master drifts" --> urgent["Urgent PR on bff-go"]
    backport --> release["bff-go release<br>pinned to a PHP commit"]
    urgent -- "deployed by hand" --> release
</div>

One agent reads incoming pull requests and labels the ones Go needs. A second one reads PHP master as a safety net and opens an urgent pull request when it finds a gap. Each production Go release names the PHP commit it matches.

## What a month showed

On latency, the first layout call on the real web app of Tenant B, measured with the canary header on 21 October, was 47% faster on average, and 56% faster on Tenant A. In staging load tests on 14 October, Go held a P95 twice as fast on Tenant A and used 65% less memory on Tenant C. One day in November, the 5xx rate across all Go traffic was 0.006%.

The cost comparison uses the same method as our September PHP baseline: same scope, OpenCost for pods, the AWS bill for caches and data, New Relic for request counts. November is provisional until the bill closes around 7 December. The stack that the rewrite controls, servers plus the BFF's own caches, went from $13,921 to $10,889 a month, down 22%. Per million requests, it went from $5.20 to $2.17.

<div class="mermaid">
xychart-beta
    title "Own stack cost per million requests, in USD (PHP in September, Go in November)"
    x-axis ["A PHP", "A Go", "B PHP", "B Go", "C PHP", "C Go"]
    y-axis "USD per million requests" 0 --> 6
    bar [5.29, 2.73, 5.30, 2.12, 4.92, 1.39]
</div>

That is 48% less for Tenant A, 60% less for Tenant B and 72% less for Tenant C. Three things limit how far those figures can be read. November still carries five days of double run, $982 of PHP servers, and PHP's prepaid cache reservations keep amortizing whatever the traffic does. The OpenCost export charges the Go service and the proxy for exactly twice their requested resources, in every month and on every cluster, while PHP shows no such factor. That overstates Go, so the published gain is more likely a floor than a ceiling. And the BFF stack is about a quarter of the $44,094 we attribute to the BFF in total. The rest is downstream, with OpenSearch alone at $23,648, and the rewrite did not touch it. Total attributed cost fell 5.2% while traffic rose 11%. On the infrastructure side, CPU used fell from 215 to 85 cores and RAM used from 145 to 31 GB.

The agents themselves cost about $19,000 in tokens by 29 October: roughly $15,000 of Claude and, as of 13 October, $4,000 of OpenAI. Planning and the proof of concept came to about $3,000, implementation to $5,000 or $6,000, and stabilisation and rollout to about twice the implementation. Once the service was live there was no plan to follow, so agents spent tokens investigating real behaviour. Our lead engineer estimates that a strong model orchestrating smaller ones could have done the same for up to ten times less. These figures come from session logs and were not reconciled with invoices. His time was about 50 hours between 16 September and 14 October, close to two hours a day.

## What PHP still does

On 5 November PHP served no requests from the layout, block, epg_grid and download families on the standard distribution. It still served navigation, which Fastly routes through Compute to the PHP origin, a partner route on Tenant A at about 10,900 requests an hour, a legacy distribution on Tenant C, the GraphQL admin and around 90 cron jobs. Navigation moved to Go on 16 November. As of 2 December, the cost review lists the partner route, the crons, the admin and the legacy route as the remaining pieces, and the last PHP pods still request about 190 cores. We keep 111 open deferrals, 22 of them waiting for a decision from the owner, and the admin may stay on PHP for good.

The load tests on Tenant C on 18 and 25 November were not a clean comparison, since scenarios and warmup differed. In the 6 to 9 am window the 25th carried 286 million requests against 210 million on the 18th, P95 fell from 376 to 228 ms, and the 5xx rate rose from 0.001% to 0.024%. The plan that followed is 4 CPU requests per pod with an HPA target of 70%, singleflight on the PostgreSQL reads, and PgBouncer inside the Go service's namespace.
