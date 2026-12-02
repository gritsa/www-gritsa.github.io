---
layout: post
title: "Where should a human approve an AI agent? Between the plan and the first write"
date: 2026-12-02 07:30:00 -0500
author: "Amy Loomis"
categories: ["AI Agents"]
tags: ["AI agents", "Human in the loop", "Agent design"]
excerpt: "Approval after an agent acts is an audit. The control is a human reading the plan before the first write."
description: "Where to put the human in the loop for an AI agent: a read-only planning phase, one approval on the plan, and what a plan gate does and does not guarantee."
keywords: "human in the loop AI agents, AI agent approval, agent guardrails, plan then approve"
featured_image: "/assets/img/posts/2026-12-02-where-a-human-should-approve-an-agent.jpg"
---

Where should a human approve what an AI agent does? After the agent has planned and before it changes anything. A plan takes a minute to read and costs nothing to reject. An action may be impossible to take back. Approval that arrives after the action is an audit, and an audit tells you what went wrong without stopping it.

Most teams say "human in the loop" and mean a person somewhere, sometime. The useful version is narrower: a specific person, at a specific moment, looking at a specific artifact. This guide is about choosing that moment.

## What are the three places to put approval?

There are only three.

| Where | What the human sees | What a "no" costs | What it protects |
|---|---|---|---|
| Before the plan | The request | Nothing | Nothing the agent hasn't understood yet |
| Between plan and action | A written plan of what will change | One minute of reading | Everything the plan names |
| After the action | The result or a log | A rollback, if one exists | Nothing already done |

The first is just asking for the job. The third is review, and it is the right place for quality control. Only the middle one is a control on risk, because it is the only one where the human can say no before anything has happened.

I am not arguing against after-the-fact review. Do it too. I am arguing that when a team has one approval to spend, the middle is where it buys the most.

## What does a plan gate look like in a real agent?

I can show you one from code I can read. [Jiva](https://github.com/KarmaloopAI/Jiva) is the open framework Gritsa builds on, and its coding agent has an opt-in plan mode, switched on with a `--plan` flag. I read the source for this post rather than describing it from memory.

When plan mode is on, a request does not go straight to the agent's full toolset. The agent is first called in a separate planning phase with three tools: read a file, find files by pattern, and search file contents. The source comments call them "read-only, no side effects". The agent can look around the codebase but cannot edit a file or run a command. It gets twelve turns to explore, and the last two are spent writing the plan with no tools at all.

The plan has a fixed shape: a summary, a table of files to change (which file, whether it is an edit or a new file, what changes), numbered steps, and a section on risks. That table is the heart of it. A reviewer does not have to trust a paragraph of reassurance. They can see that the agent intends to touch four files, and that one of them is the billing module.

Then the program stops and asks a yes or no question: "Implement this plan?" A no cancels and tells the user to refine the request. A yes passes the plan to the agent along with a note that the user reviewed and approved it.

Two things in that design are worth borrowing for anything you build, code or not.

**The planning phase cannot do the thing it describes.** The gate works because the agent that writes the plan has no way to carry it out. If the planner could act, the plan would be a press release.

**The artifact is structured.** A table of "what will change" can be checked in a minute. A page of prose cannot. Ask for the shape you want to review.

## How do you apply this outside code?

The pattern is the same for any agent that changes things. Split the job into a phase that reads and proposes, and a phase that writes.

Picture an agent that handles refund requests. In the proposing phase it can read orders, policies and the customer's history. It cannot issue a refund. Its output is a list: order number, amount, reason, which policy clause applies. A person scans the list and approves it, or strikes the lines they dislike. Only then does a second step, with write access to the payment system, execute exactly the approved lines.

The reviewer is now doing the thing people are good at, which is spotting the odd line in a list, and the agent is doing the thing it is good at, which is reading forty tickets without getting bored. This is a hypothetical, not a client story, but the shape holds for invoices, outbound emails, record updates and access grants.

## What does a plan gate not guarantee?

Reading the code is also how I found the limits, and they matter more than the design.

**The approval is a sentence, not a lock.** In Jiva's plan mode, after you say yes, the agent receives its normal tools and a message that says to implement the plan "exactly as described". That is an instruction. I did not find anything in the code that confines the agent to the files in the table. The same is true of most plan-and-approve setups. If you need the boundary enforced, enforce it in permissions: the second phase should get only the access the approved plan requires. Our [scope guide](/blog/2026/10/21/how-to-scope-an-ai-agent/) makes the same point about rules on a page.

**The default can be a rubber stamp.** The confirmation prompt defaults to yes, so pressing Enter approves. That is a sensible convenience for a developer reviewing their own work and a poor default for anything with money or customers attached. If a team approves forty plans a day by tapping Enter, the gate has become a ritual. Make approval require a deliberate act, and make rejection easy to do and cheap to explain.

**A plan can be wrong in ways it does not show.** The plan lists what the agent intends, not what it understood. An agent that misread the request will produce a clean, confident plan for the wrong job. The reviewer's task is to compare the plan to the intent, not to check its grammar. Writing the intent down first, as in [writing the test before you hire the agent](/blog/2026/10/12/write-the-test-before-you-hire-the-agent/), gives the reviewer something to compare against.

**Plan mode is something you switch on.** In Jiva it is a flag. A control that depends on someone remembering to enable it will be off on the day it matters. Decide which actions always require a plan, and make that a property of the agent, not of the operator's mood.

## When do you skip the gate?

Not every action deserves one. A gate on every step trains people to stop reading. Put it where an action is hard to undo or leaves the building: money moves, messages sent to customers, deleted records, changed permissions. For reversible, internal, easily checked work, let the agent run and review the results afterward.

A rough test: if you could undo the action in a minute and nobody outside the company would see it, skip the gate. If not, the plan goes in front of a person first.

## A short checklist before you ship an agent

- Does a read-only phase exist, and is it truly unable to write?
- Is the plan a structured artifact someone can check in a minute?
- Does the executing phase get only the access the approved plan needs?
- Is approval a deliberate act, with a named person responsible?
- Is the gate placed only on actions that are hard to undo or visible outside?
- Is there still a review after the fact for quality?

If you are placing the human in the loop for a first production agent and want help deciding where, that is part of what we do on the [AI agents service page](/services/ai-agents/).
