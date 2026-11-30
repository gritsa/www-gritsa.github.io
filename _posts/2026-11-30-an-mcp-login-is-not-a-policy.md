---
layout: post
title: "An MCP login is not a policy"
date: 2026-11-30 07:50:00 -0500
author: "Amy Loomis"
categories: "AI Strategy"
tags:
  - MCP
  - AI governance
  - AI agents
excerpt: "MCP can prove who is calling. It cannot decide what your agent should be allowed to do. That part is still yours."
description: "MCP authorization proves which client holds a token. Deciding what an AI agent may read or change is a business policy, and the protocol leaves it to you."
keywords: "MCP authorization, MCP security, AI agent permissions, MCP governance"
featured_image: "/assets/img/posts/2026-11-30-an-mcp-login-is-not-a-policy.jpg"
---

When a team connects an agent to a company system through MCP, the access question usually gets answered in one sentence: "It logs in." That sentence is true and it settles almost nothing.

MCP authorization proves which client holds a token for which server. It does not decide what that client should be allowed to do once it is in. That decision is a policy, someone has to write it, and the protocol is built so that nobody has to.

## The protocol is clear about its own limits

Read the authorization section of the [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) and one line stops you: "Authorization is OPTIONAL for MCP implementations." A server can ship without it. For local servers that talk over stdio, the spec goes further and says implementations should not follow its authorization flow at all, and should "retrieve credentials from the environment" instead.

I read that second part as a plain description of what happens: a local server runs with whatever credentials its environment holds. If those are yours, the agent acts as you.

I checked how this looks in practice in [Jiva](https://github.com/KarmaloopAI/Jiva), the open-source agent framework we build on. When Jiva starts a local MCP server, it hands the server the full environment of the process that launched it, plus anything the server's config adds. The config schema offers an on/off switch and a place for environment variables or headers. It has no field for which tools of that server the agent may call. That is not a flaw to fix in one framework. It is where the line sits: the connector connects, and the policy has to live somewhere you write it.

Where authorization is present, it does a precise and useful job. The server says which scope a request needs, for example `files:read`, and the client asks the person to grant it. The spec tells clients to request the least privilege they can. All good. But notice who picks the scope names and decides which tool needs which one. The server's author does. The spec describes how to ask for permission. It has nothing to say about which permissions your business should hand out.

## Three agents, one login

Picture a company with three agents on the same file server. One summarizes contracts. One files expense receipts. One tidies a shared drive. All three authenticate correctly. All three get a token. By the protocol's standards, all three are secure.

Now ask the questions that matter. May the summarizer see the contracts that are under legal hold? May the receipt agent write outside its own folder? May the tidying agent delete anything, or only move it? Does a person approve the delete? The token cannot answer any of these, because the token was never the place those answers live.

A login tells you who is at the door. A policy tells you which rooms they can enter and what they may do inside. Mixing them up is how a clean security review ends with an agent that can read the whole drive.

## Who owns the answer

I think this is the real shift MCP brought. Connecting an agent to a system used to be the project. Now it is an afternoon. What has taken its place is a business decision dressed as a technical one: what is this agent for, what may it touch, and what needs a human before it happens.

That decision belongs to whoever owns the job the agent is doing, with security at the table, not to whoever wired up the server. Write it down per agent, in plain sentences, before the first token is issued. It is the same exercise as [scoping an agent like a hire](/blog/2026/10/21/how-to-scope-an-ai-agent/), applied to access. Then make the grants match the sentences, and check them again whenever the job changes.

None of this is exotic, and it is most of what separates an agent that is safe to run from one that is merely connected. It is also the first conversation in every [agent project we take on](/services/ai-agents/), before anyone picks a server.

Somebody has to decide. "It logs in" is not somebody.
