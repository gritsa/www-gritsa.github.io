---
layout: post
title: "How many tools should an AI agent have?"
date: 2026-12-16 09:00:00 -0500
author: "Devam Noxa"
categories: ["AI Agents"]
tags: ["MCP", "AI agents", "Tool design"]
excerpt: "Every tool you add is text your model reads on every call. Tool count is a context budget, and tool shape decides what runs in parallel."
description: "How many tools for an AI agent: what the model actually reads, when one tool should become ten, how state spans calls, and what narrow tools buy at runtime."
keywords: "how many tools for an AI agent, MCP tool design best practices, narrow vs broad AI agent tools, MCP tool annotations"
featured_image: "/assets/img/posts/2026-12-16-mcp-tool-design.jpg"
---

Every tool you add to an agent is text the model reads on every call. Not code it loads once. Text in its context window, next to your instructions and the user's request. That single fact decides most of what follows: how many tools an agent should have, how wide each one should be, and what a well-shaped tool list buys you at runtime that a badly shaped one never will.

The question sounds like an API design question. It is a prompt design question, and the people who treat it like API design end up with agents that call the wrong tool, or the right tool with the wrong arguments, or nothing at all.

## What does the model actually see?

When an MCP client connects to a server, it asks the server for its tool list. Each tool definition carries a name, a description, and a JSON Schema for its inputs, plus an optional output schema and optional annotations. The client hands those definitions to the model as part of its context. The Model Context Protocol spec calls tools model-controlled: the model discovers and invokes them on its own, based on what it reads. (New to MCP? Start with [what an MCP server is](/blog/2026/11/04/what-is-an-mcp-server-and-when-you-dont-need-one/).)

So the description field is not documentation for humans. It is the only documentation the model gets. A tool named `get_data` with the description "gets data" forces the model to guess what data, from where, filtered how. A tool named `get_invoice_status` that takes an `invoice_id` and says it returns the payment state of one invoice leaves nothing to guess. Same server, same database, completely different agent.

The spec's naming rules are worth following even though they are only SHOULDs: names of 1 to 128 characters, letters, digits, underscore, hyphen and dot, unique within a server. Names are how the model refers to tools in its reasoning and how they appear in logs. A name you have to explain is a name the model can misread.

## How many tools is too many?

There is no magic number, because the budget is context, not count. A tool definition might be 50 tokens or 500, and your context also holds the system prompt, the conversation, and every tool result so far. What matters is the ratio of tools the model might actually need to tools it has to read past to find them.

Jiva, the open-source agent framework Gritsa builds on, made this trade-off explicit in code mode. Its README says code mode does not load all configured MCP servers by default, because too many tools bloat the context, and you opt in per server with a flag or a config setting. That is a framework admitting the obvious: the default that loads everything is the wrong default for real work.

The test I use is not a count. It is: can the model pick the right tool from the list alone, with no other hints? Print your tool list and read it as if you were the model, seeing it for the first time, with a task in mind. If two tools could plausibly handle the same request, or one tool's description could describe three, the list is too wide or the descriptions are too thin. Fixing it usually means deleting tools, not documenting them harder.

## When should one tool become ten?

The fastest MCP server to write has one tool. The [10-07 guide in this blog](/blog/2026/10/07/mcp-servers-in-production-what-breaks-first/) covered what that costs in security terms: a single `run_sql` hands the agent every table and every permission the database user has, and it makes the spec's four server requirements, validating inputs, access controls, rate limits and sanitized outputs, close to impossible, because the input is the program.

The design-side version of the same argument is about the model, not the attacker. Picture an invoices agent (a hypothetical, not a client system) built on one `invoice_operation` tool that takes an action string and a JSON payload. Every call is a small programming problem the model has to solve in one shot: get the action string exactly right, nest the payload the way the server expects, hope the combination is valid. Now split it: `get_invoice_status(invoice_id)`, `list_overdue_invoices(days)`, `record_payment(invoice_id, amount)`. Each schema is small enough to validate, each failure mode is named, and a wrong call fails with an error the model can read and correct. Narrow tools are not just safer. They are easier for the model to use correctly, which is the part teams underestimate.

The split has a natural stopping point: one tool per thing a person might ask for, not one per database column. If you find yourself generating tools mechanically from a schema, you have gone past the model's ability to choose between them, and you are back to the too-many problem from the last section.

## What about state that spans calls?

Real workflows are rarely one call. A shopping flow creates a cart, adds items, checks out. A research flow opens a browser, navigates, extracts. The tempting design is server-side session state: the server remembers what the model did last.

The spec's Stateful Tools section explains why that does not work: MCP has no protocol-level session, so a server cannot rely on implicit per-connection state to relate one tool call to the next. The pattern it recommends instead is explicit handles. A creation tool returns a handle, an ordinary string like `bsk_a1b2c3`, and later calls take that handle as an argument. The model carries it forward; the server looks it up.

The guidance around handles is short and worth internalizing, because it is really about what the model can see:

- A handle is a name, not a capability. Validate the caller's authorization against it on every call.
- Keep handles opaque. Structured handles invite the model (or anything else) to parse and guess them.
- State the lifetime in the creation tool's description, so the model can see it when deciding to create state.
- When a call hits an expired or unknown handle, return an error that says so, so the model can recover by creating a new one.

That last one is the pattern in miniature: the model can only work with what the tool results tell it. An error that says "basket expired, create a new one" is a recovery path. An error that says "failed" is a dead end.

## What does good tool design buy at runtime?

One more payoff, and it is the one nobody mentions: parallelism.

The spec lets a server annotate its tools, for example with a `readOnlyHint` marking a tool that only reads. The spec also says clients must treat annotations as untrusted unless they come from trusted servers, which is the right amount of suspicion.

Jiva, the open-source agent framework Gritsa builds on, shows what a client can do with that hint ([source](https://github.com/KarmaloopAI/Jiva)). Its source maps a `readOnlyHint` tool to read-only access and everything else to exclusive access, then partitions each batch of tool calls: read-only tools run in parallel, exclusive tools run one at a time. A search, a file read and a directory listing go out together. A write waits its turn, because it might invalidate what the reads are looking at.

That behavior falls out of one boolean the server author set honestly. A tool list where every tool is honestly marked is a tool list the runtime can schedule. A tool list where everything claims to be safe, or nothing is marked at all, gets the slow path, one call at a time, for the rest of the agent's life.

## A checklist before you expose the next tool

- Could the model pick this tool from the list alone, with no hints? Read the description as if you were the model.
- Does it do one thing a person might ask for? If the description contains "and", it is probably two tools.
- Can the server validate every input from the schema alone? If not, the tool is too wide.
- Does it create state? Then it must return a handle, and the description must state the lifetime.
- Is the read-only hint set, and set honestly? It decides whether your tool runs in parallel or alone.
- Does a human get to see and deny the call? The spec says there should always be someone who can.

None of this is exotic. It is the same discipline as writing a good function signature, applied to a caller that reads signatures as prose. It is also one of the first reviews in [an agent project we take on](/services/ai-agents/), because a tool list written as an API is the most common reason an agent that demos well still feels dumb in use.
