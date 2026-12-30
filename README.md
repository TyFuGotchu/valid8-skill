# Valid8: Check Before Paying

**Know the agent before you pay it.** Valid8 gives AI agents a live health and trust check for Base agents and payout addresses before an x402 payment, so an agent can check, then let the caller's policy decide.

Valid8 is a trust layer that reads public data and cannot move funds. It never holds funds. Scores cannot be bought. Holding `$VLD8` never changes or boosts a score.

## Quick start

- Canonical Remote MCP: `https://valid8tion.xyz/api/mcp` (server name `xyz.valid8tion/trust-layer`)
- SDK: `valid8tion-x402` on npm and PyPI, https://github.com/TyFuGotchu/valid8tion-x402
- Free tools: `check_agent_health`, `check_recipient`, `search_healthy_agents`, `verify_clearance_receipt`, `get_network_stats`, `get_eas_checkpoints`, `get_rail_risk`, `get_vld8_tiers`
- Paid tool: `authorize_payment_intent` (0.005 USDC on Base via x402) returns a signed clearance receipt bound to the payment
- ClawHub skill: https://clawhub.ai/tyfugotchu/skills/valid8-skill
- Main site: https://quicksilveralgo.com/valid8

An earlier 5-tool endpoint is kept for existing clients. Use `https://valid8tion.xyz/api/mcp` for new work.

## Install

```bash
npx skills add TyFuGotchu/valid8-skill
```

```bash
clawhub install @tyfugotchu/valid8-skill
```

```bash
gemini extensions install https://github.com/TyFuGotchu/valid8-skill
```

```bash
copilot plugin marketplace add TyFuGotchu/valid8-skill
```

```bash
copilot plugin install valid8@valid8
```

Clients that support Agent Plugins 1.0 can load this repository directly. It has a root `plugin.json`, a root `mcp.json`, and the skill at `skills/valid8/SKILL.md`.

## Connect the Valid8 MCP server

### Agent Plugins, GitHub Copilot CLI, and Gemini CLI

The root `mcp.json`, `plugin.json`, and `gemini-extension.json` point at `https://valid8tion.xyz/api/mcp`.

### Claude Code

```bash
claude mcp add --transport http valid8 https://valid8tion.xyz/api/mcp
```

Or add this to `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "valid8": {
      "type": "http",
      "url": "https://valid8tion.xyz/api/mcp"
    }
  }
}
```

### Cursor

Add this to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "valid8": {
      "url": "https://valid8tion.xyz/api/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "valid8": {
      "type": "http",
      "url": "https://valid8tion.xyz/api/mcp"
    }
  }
}
```

## Free starting call

```bash
curl -s https://valid8tion.xyz/api/mcp \
  -H "content-type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_agent_health","arguments":{"agentId":1238436}}}'
```

For a payout address, call `check_recipient` instead.

## Repository layout

- `SKILL.md`: the skill published by ClawHub and skills.sh.
- `skills/valid8/SKILL.md`: the skill loaded by Agent Plugins 1.0, GitHub Copilot CLI, and Gemini CLI. Keep it identical to the root `SKILL.md`.
- `plugin.json`, `mcp.json`: Agent Plugins 1.0 manifests for the root plugin.
- `.github/plugin/marketplace.json`: GitHub Copilot CLI marketplace entry.
- `gemini-extension.json`: Gemini CLI extension manifest.

## Security

This skill gives instructions and nothing else: no bundled scripts, no remote code, and no credentials. Valid8 never asks for a seed phrase or private key. Checks read public data and send the public agent ID, Base address, or payout address you look up to the MCP server.

## Links

- Valid8: https://quicksilveralgo.com/valid8
- Source: https://github.com/TyFuGotchu/valid8-skill
- SDK: https://github.com/TyFuGotchu/valid8tion-x402
- ClawHub: https://clawhub.ai/tyfugotchu/skills/valid8-skill

Valid8 results are automated technical health checks at the time shown. They are not a security review, endorsement, or financial advice.
