# FishyBizness Aquatics — skill and connector for AI assistants

[FishyBizness Aquatics](https://fishybiz.in) is an aquarium shop in Secunderabad / Hyderabad, India:
freshwater and marine fish, shrimp, snails, aquatic plants, and aquarium equipment, food, medicine
and aquascaping.

This repository holds an [Agent Skill](https://agentskills.io) that lets an AI assistant search the
shop's live catalogue, read care facts, check prices (₹) and stock, and place an order that the shop
confirms by phone. Nothing is paid online.

## Easiest: add the connector

No download needed. Add this remote MCP server (Streamable HTTP, no sign-in):

```
https://fishybiz.in/mcp
```

- **Claude:** Settings → Connectors → Add custom connector → paste the address.
- **Claude Code:** `claude mcp add --transport http fishybizness https://fishybiz.in/mcp`
- **Other MCP clients:** add a remote server of type Streamable HTTP with the address above.

Tools: `search_catalog`, `get_item`, `check_order`, `place_order`, `shop_info`.

## Or install the skill

The skill is in [`fishybizness-aquatics/`](fishybizness-aquatics/SKILL.md).

- **Claude (claude.ai / desktop):** download the zip from <https://fishybiz.in/ai/fishybizness-skill.zip>
  and upload it in Settings → Capabilities → Skills.
- **Claude Code:** copy the `fishybizness-aquatics` folder into `~/.claude/skills/`.

The skill calls the shop's public web endpoints, so your assistant needs internet access.

## Ordering rules (for assistants)

- Show the customer the items, quantities and total, and get a clear yes before ordering.
- Use the customer's **own** mobile number; the shop calls or WhatsApps it to confirm. Never invent one.
- No online payment: pay at the shop or on delivery (cash, UPI or card). Delivery within Hyderabad and
  Secunderabad only.

More: <https://fishybiz.in/ai> · Guide for AI tools: <https://fishybiz.in/llms.txt>
