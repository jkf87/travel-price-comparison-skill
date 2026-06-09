# Travel Price Comparison Skill

OpenClaw/Codex skill for robust travel price comparison.

It is designed for tasks such as:

- Comparing hotel room types, including double vs twin
- Comparing accommodation shortlists with live prices
- Comparing flight fares, routes, baggage, and schedule tradeoffs
- Keeping travel comparison answers compact for chat surfaces

The skill emphasizes live lookup, fixed comparison conditions, like-for-like checks, volatile price caveats, and explicit user confirmation before booking-related actions.

## Install

Copy this repository folder into your Codex/OpenClaw skills directory, or copy `SKILL.md` into a skill directory named `travel-price-comparison`.

Example:

```bash
mkdir -p ~/.openclaw/agents/main/agent/codex-home/skills/travel-price-comparison
cp SKILL.md ~/.openclaw/agents/main/agent/codex-home/skills/travel-price-comparison/SKILL.md
```

## Usage

Ask for travel comparisons in natural language:

- "Compare these two hotels by double and twin room prices."
- "Find the best value among these Sapporo hotels."
- "Compare flights for these dates, including baggage and timing."

The skill defaults to Korean output when used in Korean travel-planning conversations.
