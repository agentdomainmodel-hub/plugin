---
name: author-bundle
description: >-
  Author, structure, verify, and publish a shareable adm Model Bundle for adm
  hub. Use when extracting a bundle from a live adm model, turning an existing
  workflow or skill pack into a bundle, writing bundle.yaml and README.md,
  running pre-publish checks, or preparing a tagged release for adm hub
  submission.
---

# Author an adm Model Bundle

This skill is a thin launcher for the canonical **author-bundle** guide maintained on `adm hub`.

1. Call the `hub_guide` MCP tool on the `adm-hub` server with `topic: "author"` and follow the returned canonical instructions in full.
2. If the `adm-hub` MCP server is unavailable, read the canonical skill directly at `https://agentdomainmodel.com/skills/author-bundle/SKILL.md` and follow it.
3. Before writing bundle files, confirm the scope with the user and exclude secrets, personal details, and machine-local setup.
