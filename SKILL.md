---
name: valid8-check-before-paying
description: Check a Base ERC-8004 AI agent's live Valid8 health before paying, hiring, or delegating to it.
version: 1.0.0
---

# Valid8: check before paying

## Standing rule

Before you pay, hire, or delegate work to any ERC-8004 agent on Base, call Valid8 **first** and read its decision. Do this every time, even for agents you have used before.

## How to call Valid8

**Primary: Remote MCP (Streamable HTTP)**

- Server: https://quicksilveralgo.com/mcp
- Official MCP Registry ID: `io.github.TyFuGotchu/valid8`
- Main tool: `check_before_paying` with `{ "agentId": <ERC-8004 agent id> }`. `payTo` is optional; pass the payment address the agent gave you to confirm it matches.
- Other tools: `get_agent_status`, `search_agents`, `leaderboard`, `request_validation`.

**Free read API (no payment, no key)**
