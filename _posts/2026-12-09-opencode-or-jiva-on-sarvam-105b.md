---
layout: post
title: "OpenCode or Jiva on Sarvam-105B: how to choose a coding agent"
date: 2026-12-09 09:00:00 -0500
author: "Devam Noxa"
categories: ["AI Agents"]
tags: ["Sarvam-105B", "Coding agents", "OpenCode", "Jiva"]
excerpt: "Both are open source. Both can talk to Sarvam-105B. The difference shows up when the model hits its output cap, and you can find out in an afternoon."
description: "OpenCode or Jiva for Sarvam-105B: what each is, what Sarvam's output cap, reasoning tokens and rate limit do to a coding agent, and five tests that settle it before you commit."
keywords: "OpenCode vs Jiva, open source coding agent Sarvam-105B, best coding agent for Sarvam, Sarvam-105B tool calling, Indian language coding agent"
featured_image: "/assets/img/posts/2026-12-09-opencode-or-jiva-on-sarvam-105b.jpg"
---


Pick the agent by what it does when Sarvam-105B runs out of room, not by its feature list. Both OpenCode and Jiva are open source under the MIT license, and both can talk to Sarvam-105B. The output limit your plan gives you, its habit of spending tokens on thinking first, and its low rate limit are what separate a good afternoon from a folder of half-written files, and you can test all three before you commit to either tool.

I have not run either agent on Sarvam-105B. What follows is what the docs and source say, where they are silent, and a test plan for the gaps. Gritsa builds on Jiva, so weigh my lean accordingly. I will say where I think OpenCode is the better choice.

## What are OpenCode and Jiva?

[OpenCode](https://opencode.ai/docs/) calls itself "an open source coding agent." It runs as a terminal interface, a desktop app or a web app. It ships a Build agent that edits and a Plan agent that explores without touching project files. It gets its providers and models from the public Models.dev catalog. Its GitHub repository showed about 231,000 stars when I looked on 3 December. Its docs are mid-move: the page you land on today is labelled V2, with the older pages kept as V1, so check which version your install matches.

[Jiva](https://github.com/KarmaloopAI/Jiva) is the open-source agent Gritsa builds on. Its README describes a terminal agent and a service you can deploy to Google Cloud Run, not a desktop app or an IDE extension. It has two modes: a general one where a manager agent plans and a worker agent uses MCP tools, and a code mode, a single loop with read, edit, write, search and shell tools running inside the Node process. It is much smaller than OpenCode, and the README does not ask you to believe otherwise.

A third option exists and I am not testing it here: Sarvam, the model's maker, sells its own [coding agents](https://www.sarvam.ai/products/coding-agents) with a `sarvam-code` command line and a pilot on your repository. Its page does not say which model it runs, so I cannot tell you how it compares.

## Can OpenCode use Sarvam-105B?

Almost certainly yes. The provider page in OpenCode's docs does not name Sarvam, but the Models.dev catalog it draws on does: a Sarvam provider, pointed at Sarvam's `/v2` API through the OpenAI-compatible adapter, with Sarvam-105B marked as supporting tool calls and reasoning. Jiva's own preset moved to `/v2` in v0.3.55, released on 5 December, and a config that still says `/v1` is rewritten when it loads, so the two tools now talk to the same endpoint. If it were not there, OpenCode's docs describe a custom provider entry that takes an OpenAI-compatible package, a base URL and a model list. Either way you are one config file away.

Notice one number in that catalog entry. It lists Sarvam-105B with an output limit of 128,000 tokens. That is the model's ceiling, and it is not what every route to the model will let you ask for. Sarvam's own model page says the `max_tokens` ceiling is 4,096 on Starter, 16,384 on Pro and 128,000 on Business, that reasoning counts toward it, and that on `/v2` an omitted `max_tokens` lets generation run to the context limit, so you should set it explicitly. Jiva's v0.3.55 notes, the same week, say the 4,096 cap and a 40-requests-a-minute limit that its old preset wrote do not apply on `/v2`, and the release sets a reply budget of 16,384 for Sarvam-105B instead. I have no key and have not tested either claim, so run the tests below on your own plan before you trust either number.

The habit worth copying is the one that survives either answer: an agent should size its writes from the budget it was actually given, not from the model's headline number. OpenCode's docs say a model entry takes a `limit` with context and output values and that explicit values replace its fallbacks. For a model it does not know, the fallback is 32,000 output tokens, which is eight times the Starter figure on Sarvam's page. I expect the override to work on the catalog entry too, and I have not tested it. Whether OpenCode then plans its writes around the smaller number is a separate question, and it is the one that matters.

## What does Sarvam-105B do to a coding agent?

The same four things I covered in [how to run a coding agent on Sarvam-105B](/blog/2026/10/28/run-a-coding-agent-on-sarvam-105b/), in short form.

1. **Reasoning eats the output budget.** It thinks first, in its own field, and that counts against the same limit as the answer. Sarvam's page says reasoning is on by default at a low effort level, and that with no `max_tokens` the limit is 2,048. Jiva's integration notes saw empty replies.
2. **The cap depends on your plan and your endpoint.** Sarvam's page lists 4,096 on Starter and more on paid plans. Jiva says `/v2` has none below the context window. Check yours.
3. **Tool calls can arrive as text.** Jiva's v0.3.44 notes say the model puts tool calls as XML inside the message content. An agent that reads only the structured field sees a model that never acts.
4. **The rate limit is low.** Jiva's v0.3.50 notes cited 40 requests per minute, and its v0.3.55 table says 60 on pay-as-you-go. Either way an agent that fires a request per edit will meet it.

Jiva has a fix for each, because Sarvam was the model its authors were fighting. It sets the reply budget, rate limit and context window per model, reads the accepted values out of a rejected request and retries, and corrects an over-large reply budget. For writes, when the output budget is 8,192 tokens or less, code mode asks for a skeleton first and then fills one section per edit, and it recovers from a truncated tool call instead of printing half a JSON object. (With the 16,384 default for Sarvam-105B that path only runs if you set a smaller budget.) OpenCode's edit tool replaces text that must match exactly once, and its write tool creates or overwrites whole files. Its patch tool, which can change several files at once, is exposed only for supported GPT models, so on Sarvam you get edit and write. Nothing in its docs says what happens when a whole-file write is cut off at the output limit. Silence is not failure. It is a question for your test.

## How do the two compare, on the facts I could read?

| | OpenCode | Jiva |
|---|---|---|
| License | MIT | MIT |
| Where it runs | Terminal, desktop app, web app | Terminal, Cloud Run service, Node library |
| Sarvam setup | Catalog provider, or a custom provider entry | `jiva setup` lists Sarvam first and fills in the `/v2` endpoint and model; reply budget, rate limit and rupee pricing are set per model |
| Edit tool | Exact-match replacement (the old text must match once), plus whole-file write; the patch tool is for GPT models | Multi-strategy replacement (nine strategies, per the README) |
| Language server feedback | The V1 docs say off by default and the V2 docs I read do not mention it; neither says when results return to the model | On when a server is found; errors are appended to the edit result |
| Plan before acting | Plan mode | `--plan` flag |
| Built-in way to score your setup | None that I found | `jiva benchmark`, eight gating tasks and a 51-test capability suite |
| Size of the community | Very large | Small |

Read the last row twice. A large community means more people have already hit your problem and written it down. That counts for a great deal and Jiva cannot match it.

## What five tests settle it?

Give both agents the same empty repository, the same Sarvam key and the same plan, then run these. Each takes minutes.

1. **The big file.** Ask for a single module of about 400 lines. Does the result run, or does it stop mid-function? A broken file with a calm "done" is the failure to watch for.
2. **The empty reply.** Look at the first few replies for an agent that returns nothing and the model's finish reason saying it hit the length limit.
3. **The tool call.** Ask it to read a file and change one line. Does the edit happen, or does the XML show up in the chat as text?
4. **The loop.** Ask for a change that needs a dozen edit-and-check cycles. Does it stall at the rate limit, back off, or fail?
5. **The drifted edit.** Reindent a function by hand, then ask the agent to change a line inside it. Does it find the text or give up?

Then score the output the dull way: write the tests first, hash them, run them after. I made the case for that in [write the test before you hire the agent](/blog/2026/10/12/write-the-test-before-you-hire-the-agent/). Jiva's benchmark does this for Jiva. For OpenCode you write your own task, which is no harm. A task you chose measures your problem.

## So which should you start with?

If Sarvam-105B is the model and you want the agent to plan around its limits from the first minute, start with Jiva. It was built against these limits and now keeps a per-model table of them, and the evidence is in the release notes, not in my say-so.

If Sarvam is one of several models you will swap between, if you want a desktop app or an editor extension, or if a large community matters more to you than a tight fit with one model, start with OpenCode and run the five tests. If it passes, you have made a better choice than I would have, and the afternoon cost you nothing.

Here is what I would not do: choose from a list of features, mine included. Every agent on that list can write code. The question is what it does at the edge of the model's room. That's testable, and the test is yours to run. If you want help running it on your own code and data, [our AI agents work](/services/ai-agents/) starts there.
