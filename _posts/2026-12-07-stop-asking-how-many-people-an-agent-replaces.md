---
layout: post
title: "Stop asking how many people an agent replaces"
date: 2026-12-07 07:45:00 -0500
author: "Amy Loomis"
categories: ["AI Strategy"]
tags: ["AI strategy", "Future of work", "AI agents"]
excerpt: "Agents take tasks. Companies staff jobs. The savings are in the waiting between people, not the typing."
description: "Why headcount is the wrong question for AI agents, and how one person can own a job end to end: write it down, set the check, review the exceptions."
keywords: "how AI changes the way teams work, AI agents and headcount, redesigning work with AI"
featured_image: "/assets/img/posts/2026-12-07-stop-asking-how-many-people-an-agent-replaces.jpg"
---

Sooner or later someone senior asks the question. How many people can we cut if we put agents on this?

I understand why. It is the one number a budget has a column for. But a company that plans around it tends to get a smaller, angrier team and the same slow process. The better question is what one person can now own, start to finish.

## Agents take tasks. Companies staff jobs.

A job is not a pile of tasks. Take month-end vendor reconciliation. On paper it is a handful of tasks: pull the statements, match the invoices, flag mismatches, chase the missing ones, post adjustments. An agent can do a fair share of those. It cannot do "the reconciliation", because that includes the judgment about which mismatch is a typo and which is a vendor about to become a problem.

Subtract the tasks an agent can take and you do not get a person-shaped hole you can cut. You get a job that is still there, thinner in some places and unchanged in others. Divide the savings by a salary and you will be wrong in a way that only shows up in month three.

## The cost is in the waiting

Now look at where the time goes in that same job. Not the typing. The waiting.

Picture a process with four people on it. One pulls data and passes it on through a ticket. The next matches and passes it on. The third reviews and passes it on. Each handoff is a queue, and each queue is a day, because the person at the other end has a full calendar.

Bolt an agent onto one seat and you speed up the matching. The ticket still sits in the third person's queue. One step got faster and the job did not move, which is the usual result of adding AI to an old org chart.

Now let one person own the whole pipeline, with agents carrying the handoffs. There is no queue between the pull and the match when both run in the same minute. A four-day relay becomes a morning, and the saving came from the queue disappearing, not from anyone being replaced.

## What the person does instead

This is the part that gets skipped, and it is the real change. The person who owns the job now does three things the old relay hid.

**They write the job down.** [Jiva](https://github.com/KarmaloopAI/Jiva), the open-source agent framework Gritsa builds on, asks for this in a plain file. Its README shows a directive with four headings: purpose, tasks, constraints and context. One of the example constraints reads "Do not modify files without explicit approval." That line is a person deciding where the agent has to stop and ask. Somebody has to write it, and it should be the person who knows what a bad outcome looks like. [How to scope an AI agent](/blog/2026/10/21/how-to-scope-an-ai-agent/) covers writing one.

**They set the check.** If you cannot score a result without an argument, you cannot hand the job over. I made that case in [write the test before you hire the agent](/blog/2026/10/12/write-the-test-before-you-hire-the-agent/): the total reconciles or it doesn't.

**They review the exceptions.** Not every output: the ones that failed a check, plus anything touching money, customers or deletion. A person who reads everything is slower than the process they replaced. A person who reads nothing is a liability.

Specification, measurement, judgment. Those are senior skills, which brings up the uncomfortable part.

## The limit is review, not output

An agent's output is cheap and nearly unlimited. A person's attention is not. So how much one person can own is set by how much they can specify and check, not by how much gets produced.

That changes who is good at this. Saying exactly what done looks like, and noticing when it isn't, now matters more than fast execution. You cannot hand an agent to the newest hire and call it a multiplier. Whoever owns the job needs to know the job.

## The objection

"This is just layoffs with better manners." Sometimes it will be, and I won't pretend otherwise. But that outcome comes from the headcount question, not from the redesign. Ask how many people to cut and you will find a number. Ask what a person can own and you will find work the team never had room for, like the follow-ups nobody chased.

If you are about to put a number on an AI project, try this first: pick one job, draw the handoffs, and count the days things spend waiting. Then ask what it would take for one person to own it. If you want help making that redesign real for a specific job, [that is what we do on the AI agents side at Gritsa](/services/ai-agents/).

The team that wins is not the one with the fewest people. It is the one where each person owns something whole.
