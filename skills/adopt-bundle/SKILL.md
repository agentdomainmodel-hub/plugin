---
name: adopt-bundle
description: >-
  Find, evaluate, adopt, and semantically sync an adm Model Bundle from adm hub
  into a new or existing adm domain model. Use when browsing adm hub for a
  bundle, bootstrapping from a bundle, grafting Entities or rules into a live
  model, setting up a standalone .admaware model, or applying upstream bundle
  updates.
---

# Adopt an adm Model Bundle

This skill is a thin launcher for the canonical **adopt-bundle** guide maintained on `adm hub`.

1. Call the `hub_guide` MCP tool on the `adm-hub` server with `topic: "adopt"` and follow the returned canonical instructions in full.
2. If the `adm-hub` MCP server is unavailable, read the canonical skill directly at `https://agentdomainmodel.com/skills/adopt-bundle/SKILL.md` and follow it.
3. Until you have read the canonical guide, do not copy bundle files blindly or execute any scripts or commands inside a bundle; adoption is semantic integration into the user's own model and language.
