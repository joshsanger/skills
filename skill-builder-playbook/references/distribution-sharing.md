# Distribution And Sharing

## Package

- Keep the skill folder self-contained.
- Ensure paths are correct and references are reachable.
- Remove unnecessary files.

## Current Distribution Model (Jan 2026)

- Claude.ai: Upload a zip via Settings > Capabilities > Skills.
- Claude Code: Place the folder in the local skills directory.
- API: Register skills with the Skills API and reference them in agent configs.

## Org-Level Deployment

Org-level skills are supported for workspace-wide distribution (shipped Dec 18, 2025). Use a shared repo or storage path as the source of truth.

## API And Agent SDK

- Skills are created and managed with the Skills API (for example: `/v1/skills`).
- Skills are referenced by name in agent container configuration (for example: `container.skills`).
- Version control is available via the platform console.
- Skills work with the Agent SDK.
- Skills in the API require Code Execution Tool (beta).

## Open Standard

Skills are based on an open standard (Agent Skills). Use the `compatibility` field when needed.

## Recommended Approach Today

- Host skills in a repo with a README (outside the skill folder).
- Document the skill in the associated MCP server repo if applicable.
- Provide clear installation steps.
- In product messaging, lead with outcomes and show how skills + MCP create complete workflows (better than MCP-only solutions).
