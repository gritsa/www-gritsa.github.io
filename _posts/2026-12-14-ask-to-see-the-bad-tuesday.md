---
layout: post
title: "Ask to see the bad Tuesday"
date: 2026-12-14 09:00:00 -0500
author: "Devam Noxa"
categories: ["AI Strategy"]
tags: ["AI agents", "Production", "AI strategy"]
excerpt: "An agent demo is the best day it will ever have. Before you approve one, ask to see the worst."
description: "Every AI agent works in the demo. What decides whether it survives production is rate limits, changed inputs and who gets told. Four things to ask to see before you sign off."
keywords: "AI agent production readiness, AI agent demo vs production, questions to ask an AI agent vendor"
featured_image: "/assets/img/posts/2026-12-14-ask-to-see-the-bad-tuesday.jpg"
---

Every agent works in the demo. The input is clean, the API answers in 200 milliseconds, the person running it knows where not to click. If you are being asked to approve one, you have watched its best day.

So ask to see the worst one. What decides whether an agent survives is not how it performs when everything goes right. It is what it does on an ordinary Tuesday afternoon when something small goes wrong and nobody is watching.

## What a bad Tuesday looks like

Picture an agent that reconciles vendor invoices overnight. At 2 a.m. the model provider starts returning rate-limit errors because someone else on the same account ran a big batch. At 3 a.m. the accounting system renames a field. At 4 a.m. a supplier uploads a scanned PDF instead of a spreadsheet.

None of these is dramatic. All of them happen. And the agent's behavior at each one is the product you are actually buying, because the happy path is the part everyone can build.

## What a retry policy looks like when someone has written one down

I read the code that handles this in [Jiva](https://github.com/KarmaloopAI/Jiva), the open-source agent framework Gritsa builds on, because it is a concrete example of the boring work I mean. The model client retries transient provider errors: a request blocked by a firewall, a timeout, a rate limit, and the usual run of server errors. It tries up to four more times. When the provider says "slow down", it waits as long as the provider's Retry-After header says, falls back to the wait named in the error text, and only then to an exponential backoff capped at 30 seconds.

One branch is my favorite. Some providers answer a normal request with an error saying the model only supports streaming. Retrying that identically would fail forever, so the client switches that model to streaming and tries again at once. The comment above it describes a specific model on a specific host. Somebody evidently hit that on a real day, and the fix was written down.

The latest release adds two more of the same kind. If a provider rejects a reasoning-effort setting, the client reads which values it accepts out of the error and uses the nearest one. If a long conversation leaves less room than the configured output budget, it reads the number that fits out of the error and asks again with that.

That is what operations experience looks like in source: a list of ways the world turned out to be different from the docs. A framework without such a list has not met its Tuesday yet. That is not a verdict on the people who built it. It is a statement about how many days it has run.

## Four things to ask to see

Before you approve an agent, yours or a vendor's, ask for these. Not a description. A demonstration, or the log of one.

**The first rate limit.** What does it do, how long does it wait, and what does it do when waiting does not work?

**The changed input.** Rename a field, send the wrong file type, leave a required value blank. Does it stop and say why, or carry on and quietly produce a plausible wrong answer? The second one is the expensive one.

**The audit trail.** Pick one output at random and ask how it was produced. Which tool calls, in what order, with what results. If the answer is "the model decided", you cannot review it. I wrote a whole guide on [catching an agent that says it did work it didn't do](/blog/2026/11/25/check-the-agents-claim-against-its-tool-log/), and the log is where it starts.

**The pager.** When it fails at 3 a.m., who finds out, and how? An agent that fails silently is worse than one that fails loudly, because the first one is also wrong when you are not looking.

## A fair objection

"We are only running a pilot." Then the bad Tuesday is cheap, which is exactly why this is the time to see it. A pilot that has never failed has not taught you anything. It has just not been unlucky yet. Write down what failing would look like before you start, as I argued in [write the test before you hire the agent](/blog/2026/10/12/write-the-test-before-you-hire-the-agent/).

If you are weighing an agent and want a second pair of eyes on how it behaves when things go wrong, [that is the kind of review we do on the AI agents side at Gritsa](/services/ai-agents/).

The demo tells you what the agent can do. Tuesday tells you whether you can leave it alone.
