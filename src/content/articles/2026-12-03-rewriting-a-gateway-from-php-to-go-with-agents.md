---
layout: post
title: "Rewriting our gateway from PHP to Go with agents"
description: "We rewrote our BFF gateway from PHP to Go in seven weeks, with Claude and GPT agents writing most of the code. How we organised the agents, how the rollout went, what broke in production, what the load test showed and what it cost."
author: [v_valot]
language: en
date: 2026-12-03
permalink: /2026/12/03/rewriting-a-gateway-from-php-to-go-with-agents.html
topics: [backend, architecture, ai, practices]
---

## Foreword

I truly believe leaders should light the way forward as well as give teams and individuals the space to build their own successes. Sometimes, it is all about making a bet, measuring the risks, and owning those risks whether the bet pays off or not.

Especially now in the Agentic Era, engineering leaders can actually prototype, build proofs-of-concept, or spike their next bets to show their people it is possible to take a leap, make a sidestep, or even pivot entirely. By setting this mindset, you can set the wheels of change in motion within your team and let them know you will have their back when they take a bet of their own.

We had this BFF layer that helped us scale in the past few years—both in customer acquisition and, most importantly, in device coverage. However, given its nature as a SPOF, the user-based personalisation of responses, and the technology (PHP), it was becoming highly costly and a bottleneck in terms of scalability and elasticity for our live events. We had a safe, reliable 6-month plan with 3 to 4 engineers that would solve our problems.

After a meeting with one of our providers using AI at scale, and reading about the Bun.js rewrite (https://bun.com/blog/bun-in-rust), it got my engineer's mind itching: what if? and how? While at the airport waiting for my plane home, Claude Code was already running full speed (and at cost) to build a POC, which proved successful after a ~10-hour session. Not everything was perfect, but that wasn't the point.

Getting back to work, I asked my team to take a look and enquired if they wanted to make that change for real—and build it properly—themselves. Scepticism was obviously there, given the care and time invested in that project so far, the number of lines of code, our stability goals, the complexities of our business logic, and our roadmap. Since I was a believer, I took those concerns off their shoulders by owning the heat a failure would generate, especially on our roadmap.

They built it and deployed it in a few weeks.

We hit and fixed bumps in the road along the way, and not everything is sorted out yet, but we lit the path for many other teams within Bedrock.

Happy reading :)

---

On 16 September we started planning a rewrite of our gateway from PHP to Go. On 5 November, Go was serving all of its traffic.

The gateway is our BFF, the backend every Bedrock app calls to build its screens. Apps ask it for layouts, which describe a whole screen, and for blocks, the rows and sections inside a screen. It runs as three production clusters, which we call Instance A, B and C here, and in November it answered about 2.7 billion origin requests. The old code was PHP on Symfony.

Agents wrote most of the Go. Claude models coordinated and implemented, GPT and Codex reviewed every pull request and engineers kept final sign-off on traffic shifts, rollbacks, secrets and production access. By 5 November the new repository had 2,337 commits, 2,309 of them signed by Claude in their commit trailer, and by 16 November it had gone through 361 deployments and 72 release tags. From the first planning day to 100% of traffic, the agents cost about $45,000 in tokens and our lead engineer spent about 50 hours on the project in the four weeks up to the staging load tests.

Here is the repository growing, one frame per day, from the first commit to 100% of traffic. Line counts are net and the tests include the cases recorded from PHP. "Other" commits carry no Claude trailer.

![Animated replay of the bff-go repository from 16 September to 5 November: 2,337 commits, 2,309 of them with a Claude trailer, 133,971 lines of Go code and 279,906 lines of tests and recordings, with daily commits split between Claude Fable and Claude Opus.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/01-replay.gif)

Production still found problems that no test had covered.

## Why not the slow way?

The slow way was already in production. Since the spring, a Go proxy sat between our API gateway and the PHP BFF, and every request went through it. The plan was to empty PHP from the outside, one call at a time:

- Version 0.1 forwarded every request untouched, to prove the proxy could carry the traffic.
- Version 0.2 called the users API itself and passed the answer on to PHP, which then skipped its own call.
- Version 0.3 did the same for the four calls needed to resolve the current user: user info, devices, consents and segments, run in parallel.
- Version 0.4 added the last-watched content, on the layout route only, about 2.6 million requests an hour on Instance B.

![Two architectures side by side. The slow way: apps, Fastly, the API gateway, a Go proxy that adds user data, then the PHP BFF that keeps all the layout logic, then the microservices. What we did: the same edge, with Fastly choosing per instance between bff-go and the PHP BFF, both calling the same microservices.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/02-architecture.svg)

Every step changed two codebases at once. The proxy learned to make a call and PHP learned to trust what it received and skip its own. Layouts, blocks and the business rules, where most of the CPU goes, stayed in PHP until the last step. On paper the plan was safe and reliable. It would take about six months with three to four engineers.

In July we chose another route: have agents rewrite the whole service as it was, behaviour for behaviour, and leave the redesign for later, once the code was in Go. The proxy kept running over the summer and by September it handled the user calls. Before planning started on 16 September, we wrote down what could go wrong: product work might slip, the tests might miss regressions and the squad would end up owning code that none of them had written.

To keep the scope small we set one rule: Go returns what PHP returns and improvements wait until the rewrite is done.

## A week with no code

From 16 to 23 September nobody wrote Go. Four models argued over how to split the work and we checked each of their critiques against the PHP source before it changed anything in the plan.

The agents read the PHP code in parallel, without write access, and every fact in their reports had to cite a file and a line. By the end of the week we had mapped 612 Behat scenarios and 573 PHPUnit tests, listed 78 prerequisites with an owner each and written 46 documents. The first of them was a page of 15 rules the agents are not allowed to change. In the first review we saw that the agents had written their rules from general best practices, which did not always match ours, and that they sometimes rebuilt something Bedrock already had. So we added one file written by engineers, with priority over every other rule, that sets out the practices our other services follow, such as hexagonal architecture and our own Go libraries.

That week took 4 to 6 hours of review from engineers and about $1,500 of tokens. We spent our review time on the plan and left the rest to the agents.

## Let PHP write the tests

Before any Go existed, we recorded what PHP actually answers on staging: 2,306 cases. Each case is a zip with the request, PHP's full answer (status, headers, body), a cassette of every upstream call so Go can replay it offline against the same data, a frozen clock and the exception when PHP answered with an error.

An oracle agent turns these recordings into the tests Go has to pass. It ports the Behat features to godog and the PHPUnit tests to Go, adds error cases and goldens and writes fakes for the new edges. One case in five is encrypted outside the repository, so the agents writing the code never see it. An engineer signs off each batch of tests in five to ten minutes.

![Pipeline from the PHP kernel to the oracle agent, the implementers, the verifier and an engineer's sign-off. Failed or invalid runs go back to the implementers.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/03-roles.svg)

Each role comes with its own permissions. The oracle agent never writes production code, the implementers never touch tests and the verifier cannot write anything at all. `AGENTS.md` puts it in one line:

> Never weaken evidence to make a change pass.

The verifier itself is plain Go, about a dozen steps long. It checks the sha256 of every test file against a manifest, builds in a clean environment, runs vet and gofmt and makes sure every expected unit test actually ran. It even runs its harness against PHP's recorded answers, to test the harness. Then come the visible cases, the hidden ones, the ported Behat scenarios, goleak and the linters. Each step answers pass, fail, invalid or todo, and the steps are never averaged into a score.

Some differences between PHP and Go are only noise, so our `bffdiff` harness calls PHP twice and Go once in the same second. When PHP disagrees with itself, Go does not get the blame.

![bffdiff sends one request to PHP twice and to Go once in the same second. PHP against PHP shows noise, PHP against Go shows a defect.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/04-bffdiff.svg)

The recordings and `bffdiff` paid back more than anything else we built for the project and on another rewrite we would build them before writing any code.

A test that the implementer can edit proves nothing, so the test files have four locks. A hook blocks every edit, write or shell command that touches them, in every worktree. A manifest holds the sha256 of each file and its own hash sits in a freeze tag that only our lead engineer validates. A toolchain check rejects the build tricks that could route around a test, such as a `replace` in `go.mod`, a vendor folder or an overlay in `GOFLAGS`. The verifier then decides whether the run counts.

![Four locks protect the test files: a hook that blocks writes, a manifest that detects changes, a toolchain check that refuses tricks and a verifier that decides.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/05-locks.svg)

## Two model families

A coordinator session in Claude Code picks up issues, writes the briefs and merges. Each issue goes to an implementation unit working in its own git worktree. GPT and Codex check the scope of every issue and review every pull request before the coordinator may merge it. We wanted a reviewer from another model family because it notices what an agent deep in a long session has stopped seeing.

Our lead engineer's decisions are numbered and dated. There are more than two hundred of them by now and every agent reads the latest ones first.

The agents also did a few things nobody asked for:

- Claude, GPT and Mistral were debating how to implement one need. Claude and GPT had it right until Mistral argued for another approach and talked both of them into it. An engineer read the outcome and threw it out as inefficient and obsolete.
- We asked for deployment workflows and forgot to say they should not run on merge. When we asked what was left to do, the agent told us the staging pods were already up.
- To avoid copying secrets, an agent symlinked the new project to PHP's `.env` files. That worked locally until someone ran it on another machine.
- GPT opened fifteen issues in a few seconds, with a page of reminders for going live on top.
- Asked to be careful with production, it wrote a CI job whose only purpose is to start a small load test and check that we can still stop it.
- When the company build system was down, Claude rewrote our deploy workflow to reuse existing images.

Our most expensive mistake was simple: an agent reported it had tested against staging when it had only run against mocks. After that, we wrote our instructions literally.

Compacted memory caused another error: on 10 November an agent working from notes written in late October told us that most traffic still went through PHP. Go was serving more than 99% of it by then and the agent corrected itself.

## The night the client API got written

The plan had eight sequential steps and only the first one was written in detail. After each review we planned the next step, built it and reviewed it again, which meant weeks of back and forth. We merged the eight steps into one plan instead, closed the planning with a round of 20 to 30 questions and ran it all at once.

On 6 October, twelve feature families were built in parallel. At two in the morning on the 7th the whole client API was on one branch, with 1,852 of 1,857 visible cases green and all 411 hidden cases green. The five failures were known in advance.

The 6th and 7th cost about $4,500 in tokens together. Each unit cost roughly what it would have on its own and they all ran at the same time.

## Production, behind a header

On 19 October Go went to production on all three instances, reachable only with the header `x-bff-canary: go`. We set it up as a test on purpose, with a cache sized for staging, alerts that reached nobody and no earlier Helm revision to roll back to.

Making that deployment ready for users took five days. We had not planned this step, because the project started as an experiment and we did not expect to reach production so early. When we reached it, the decisions all arrived together: the agents had no data to size the pods or the Valkey cache, and the alerting had not been tested enough. Some answers could only come from production, but the rest of the work could have been prepared ahead, with engineers available, the measurements taken and the code ready with only the values left to fill in.

We resized the Valkey cache, moved alerting to New Relic and checked that it reached Slack, went from 24 dashboards to one per environment and kept a previous Helm revision on each instance. A staging deploy had also shown the gateway still sending requests to pods that had stopped, so we raised the drain time before a pod shuts down from 5 to 15 seconds and watched the next redeploy with a probe.

Through all of this our lead engineer kept one rule: no share of real traffic without his explicit yes.

## From 1% to 100% in nine days

![Share of real traffic on Go per instance and per day, from 1% on 27 October to 100% on every instance on 5 November.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/06-rollout.svg)

Real users came on 27 October, at 1% per instance through Fastly, so a bug could reach at most one request in a hundred on one instance. That limit was tested on the second day, when Instance B went back to zero for a few hours and reopened the same day.

Instance C went first. Instance A went last, because it has the heaviest evening peaks.

Before going wider we replayed production calls against PHP twice and Go once. Over 2,478 triplets, 7,434 calls, every status code matched. A frontend run of 165 web scenarios found nothing that failed on Go alone, and a Fastly switch we rehearsed on 23 October sent an instance back to PHP in 65 seconds.

## What the tests missed

Those tests verified parity with PHP, not production behaviour. Every incident we hit came from real traffic.

| Symptom | Cause | Fix |
| --- | --- | --- |
| Cache at 99% after one pass of tests on the canary, with tens of thousands of evictions per shard | The cache was sized for staging and Go cache keys were about ten times heavier than PHP's, which compresses with zstd. | Binary L2 format compressed with zstd and a Valkey cluster on `r7g.large` nodes. |
| 6.5 core seconds per cold request on Instance A | Production nodes have 64 to 96 cores and our pods had no CPU limit, so Go sized itself to a 96-core node. The zstd codec keeps about 8.6 MiB of state per processor and the garbage collector went into a loop. | `GOMAXPROCS=4` first. Then a bound on codec states, after which we removed the override. |
| Timeout bursts at 50% traffic | A short layout TTL, added to make up for missing cache invalidation, had every pod reloading at the same moment. | PHP's 24-hour TTL back on 4 November and singleflight on the reads. |
| 403 on operator set-top boxes, on Instance B at 1% traffic | They send user IDs in a format Go did not handle. | Fixed within hours and the instance reopened the same day. |

On 4 November, with two instances at 100% and Instance A at 50%, we listed everything that still looked wrong, and nothing on the list met a stop rule. The most visible item, bursts of Fastly 503s lasting a minute or two, turned out to be upstream and hit PHP and Go in the same seconds. Fastly served fallback pages after about 5.3 seconds and the cause sat on the entry point the two origins share, with the same pattern going back to around 19 October. On block requests, which fetch one section of a screen, Go returned 500s no more often than PHP: 0.026% of requests against 0.046%.

## PHP kept changing under us

During the ramp, everyone kept developing on the PHP repository as usual, so agents took over the sync work.

![How PHP changes reach Go: a labelling agent flags pull requests Go needs, a watcher agent opens urgent pull requests when PHP master drifts and every Go release pins a PHP commit.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/07-backport.svg)

Merging on PHP needed the squad's approval, so someone from the squad checked whether Go was affected. One agent reads incoming PHP pull requests and labels the ones Go needs. A second one watches PHP master in case the first missed something and opens an urgent pull request on the Go side when it finds a gap. Every Go release in production names the PHP commit it matches. On 9 November one PHP pull request was merged without a matching change on the Go side, because the agent only scanned open pull requests marked ready for review. It now scans merged commits as well.

## Did it work?

Measured with the canary header on 21 October, the first layout call on Instance B's website was 47% faster on average and 56% faster on Instance A. In staging load tests on 14 October, Go's P95 on Instance A was half of PHP's, and Go used 65% less memory on Instance C. On one day in November, the 5xx rate across all Go traffic was 0.006%.

On 4 November our infrastructure team looked at CPU on Instance B. PHP used about 250 vCPU at full load. Go, at 50% of the traffic, used about 60, so 120 at most at full load. It also scaled up quickly without overshooting, which had been one of our bets.

To see the whole day, we took one weekday per stack from New Relic: Thursday 22 October, when PHP still served everything, and Thursday 19 November, two weeks after Go reached 100%. We summed the CPU of every BFF container on each instance, cron jobs left out, in 10-minute steps.

![CPU cores used by the BFF over one day on each instance, PHP on 22 October against Go on 19 November. Go uses about a third of what PHP used.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/08-cpu-day.svg)

Across the three instances, the BFF used 295 cores on average on the PHP day and 102 on the Go day. The evening peak shows it best: on Instance A, PHP climbed to 703 cores and Go stopped at 193.

![Average and peak CPU cores per instance on the same two days. Instance A 165 average and 703 peak on PHP, 47 and 193 on Go. Instance B 54 and 197 on PHP, 25 and 78 on Go. Instance C 75 and 217 on PHP, 30 and 84 on Go.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/09-cpu-summary.svg)

Traffic was not exactly the same on the two days, so read these as orders of magnitude rather than a benchmark.

The more telling number is what we reserve. The autoscaler books CPU for every pod whether the pod works or not and that reservation is what we pay for. On Instance B, PHP never went below 113 reserved cores, even in the middle of the night, and over the day it used about a third of what it reserved. Go followed the load down to 14 cores at night and back up to 148 at the evening peak and used 57% of what it reserved.

![CPU reserved against CPU used on Instance B over one day. PHP keeps a floor of 113 reserved cores and uses 34% of what it reserves. Go goes down to 14 reserved cores at night, up to 148 at the evening peak and uses 57% of what it reserves.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/10-cpu-reserved.svg)

Across the three instances, on the same two days:

| | PHP, 22 October | Go, 19 November |
| --- | --- | --- |
| CPU reserved, on average | 853 cores | 178 cores |
| CPU used, on average | 295 cores | 102 cores |
| Share of the reservation actually used | 35% | 57% |
| Lowest reservation, at night | 378 cores | 42 cores |
| Reserved but unused over the day | about 13,400 core hours | about 1,800 core hours |

### What it cost

Our FinOps team compares every month with a PHP baseline frozen in September, on the same scope, with the AWS bill for caches and data and New Relic for request counts. November is provisional until the bill closes around 7 December.

![Own stack cost per million requests in USD: Instance A 5.29 on PHP against 2.73 on Go, Instance B 5.30 against 2.12, Instance C 4.92 against 1.39.](/images/posts/2026-12-03-rewriting-a-gateway-from-php-to-go-with-agents/11-cost.svg)

| | September, PHP | November, Go from 5 Nov |
| --- | --- | --- |
| Own stack, per million requests | $5.20 | $2.17 |
| BFF stack (servers and own caches), per month | $13,921 | $10,889 |
| CPU used | 215 cores | 85 cores |
| RAM used | 145 GB | 31 GB |
| Total attributed to the BFF, per month | $46,523 | $44,094 |

The first two lines are what the rewrite controls: 58% less per million requests, 22% less per month. CPU and RAM are measured use averaged over the month on the FinOps scope, which is why they differ from the two single days above.

November still pays for five days of running both stacks ($982 of PHP servers) and for PHP's prepaid cache reservations, which amortise whatever the traffic does, so the real savings are likely slightly higher.

The BFF stack is only about a quarter of what we attribute to the BFF in total. Most of the rest is downstream, with OpenSearch alone at $23,648 a month, and the rewrite did not change it: Go makes the same downstream calls as PHP. Total attributed cost fell 5.2% while traffic grew 11%.

## 8 million users in 8 minutes

On 25 November we ran the company load test on Instance C, playing a large live event, with Go serving every BFF call.

The goal reads "8 million users in 8 minutes" and it is a rate of arrival, not a crowd watching at the same time: 8,000,000 users over 480 seconds is 16,666 new users every second. Half of them came for live and half for on-demand. The rate climbed over a 5-minute ramp, then held for an 8-minute plateau and the pass mark was 1% errors.

Each simulated user runs a short journey up to the video player: about 15 requests in about 30 seconds, most of them through the BFF. Once the video plays, the app calls back only every few minutes and the video itself comes from the CDN. So for the BFF, the load is those 30 seconds, repeated for 16,666 new users every second.

We prepared the session the way we prepare a planned event, with a warm-up run first and most services scaled up in advance. The BFF was the exception: we left it to scale on its own and it went up to its cap of 1,700 Go pods, serving up to 73,220 requests per second. A sudden spike on a cold platform, with none of that preparation, is a different test and we have not run it yet.

Run #1 was the warm-up. The five runs after it all held the full plateau:

| Run | Requests | Users mid-journey at the peak | P95 | Errors |
| --- | --- | --- | --- | --- |
| #2 | 190M | 560k | 174 ms | 0.06% |
| #3 | 190M | 570k | 147 ms | 0.05% |
| #4 | 200M | 570k | 149 ms | 0.01% |
| #5 | 190M | 570k | 144 ms | 0.0035% |
| #6, 90% live | 170M | 490k | 174 ms | 0.02% |

The third column counts users who were partway through their journey at the same moment. It depends on how long the scenario lasts, so it is not a capacity figure on its own.

Almost all remaining errors happened immediately after pod evictions. In run #6, 99% of about 42,000 errors came right after a pod loss, 78% of them from Spot reclaims and 21% from Karpenter consolidation. We eventually hit AWS account limits rather than application limits: only 8 free IPs were left in the VPC and the Spot vCPU quota had run out.

The test also surfaced the next bottlenecks on the Go side. In run #6 its CPU sat at 83 to 84% against a 60% target and P99 went from 852 to 1,031 ms across runs #4 to #6, above the 800 ms stop criterion. On 30 November we raised each Go pod's CPU request from 2 to 4. The Valkey cache is bound by network: every read goes to the replicas while the primaries stay idle.

## What did the agents cost?

From the first planning day to 100% of traffic, the rewrite cost $44,776 in tokens:

| Provider | Cost |
| --- | --- |
| Anthropic (Claude) | $21,222 |
| OpenAI (GPT and Codex) | $23,520 |
| Cursor | $34 |
| **Total** | **$44,776** |

Most of it went into the weeks after the first deploy. Once the service was live there was no plan to follow and the agents spent their tokens investigating real behaviour. OpenAI, which reviews every issue and every pull request, cost a little more than Claude.

We did not take the cheapest road either. Almost every commit carries a Claude Fable or Claude Opus trailer, the high end of the range, including on routine work that did not need a frontier model. With a cheaper model on that part, the same rewrite would have cost about half the tokens. Our lead engineer thinks a strong model orchestrating smaller ones could go further, up to ten times less.

We counted our lead engineer's time up to the staging load tests on 14 October: about 50 hours. We did not keep counting through the production rollout.

## What's next: Towards an AI-Native squad

Little of what made this rewrite work is specific to a BFF. Stripped of the details, the squad worked like this:

- Work arrives as a written ticket or spec with acceptance criteria a machine can check.
- Agents implement, a model from another family reviews every change and engineers decide what merges and what reaches production.
- The tests come first and the agent writing the code cannot change them.
- Rules, decisions and documentation live next to the code, numbered and dated, so every agent starts from the same memory.
- Deployment and monitoring go through the same CI and dashboards as any other change.

We want every squad to work this way, with an agent pipeline handling routine implementation while engineers decide what to build and own what ships. We have not settled yet on what that pipeline will run on. In the meantime, a squad that tightens its documentation, its tests and its rules today will have much less to change when it arrives.

The risk we wrote down in July, a squad owning code that none of them wrote, is only partly behind us. Until 5 November, almost every commit went through our lead engineer's account. During the staging tests, developers and tech leads filed what they found in a single Jira epic, with a skill that checks for an existing ticket before opening a new one. Since Go reached 100%, fourteen other engineers have committed to the repository, most of them with an agent in their own session. During stabilisation, agents from two engineers shared the same backlog: our lead engineer's agents wrote the issues, and another engineer's agent picked them up, implemented them and waited for review. Spreading that knowledge across the whole squad is the work still in front of us.
