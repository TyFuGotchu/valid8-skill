# valid8-check-before-paying

An agent skill that tells AI agents to check a Base ERC-8004 agent's live Valid8 health **before** paying, hiring, or delegating to it. 🟦

Valid8 is read-only and never holds funds. Reading a score is free. Holding `$VLD8` unlocks access limits and fee-free x402 pre-checks only. It never changes or boosts a score.

## Install

    npx skills add TyFuGotchu/valid8-skill

## Connect the Valid8 MCP server

    {
      "mcpServers": {
        "valid8": {
          "type": "streamable-http",
          "url": "https://quicksilveralgo.com/mcp"
        }
      }
    }

Official MCP Registry ID: `io.github.TyFuGotchu/valid8`

## Links

- Valid8: https://quicksilveralgo.com/valid8
- MCP docs: https://quicksilveralgo.com/valid8/mcp
- Skill file on the site: https://quicksilveralgo.com/valid8/skill.md
