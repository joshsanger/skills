# Structure And Frontmatter

## Required Files

A skill folder must contain:

- `SKILL.md` with YAML frontmatter.
- Optional `references/`, `scripts/`, or `assets/`.

## File And Folder Rules

- `SKILL.md` must be exactly that name (case-sensitive).
- Skill folder name must be kebab-case (lowercase, hyphens only).
- Do not include `README.md` inside the skill folder.

## Folder Layout

```
/skill-name
- SKILL.md
- /references
  - topic-1.md
  - topic-2.md
```

## YAML Frontmatter (Required)

```
---
name: skill-name
description: What it does. Use when a user asks for specific triggers.
---
```

Field requirements:

- `name` should be kebab-case and match the folder name.
- `description` must include what the skill does and when to use it.
- `description` must be under 1024 characters.
- No XML-style tags (`<`, `>`).

## Optional Fields

- `license`: for open-source skills (examples: MIT, Apache-2.0).
- `compatibility`: 1-500 characters describing environment requirements.
- `allowed-tools`: restrict tool access (example: `Bash(python:*) Bash(npm:*) WebFetch`).
- `metadata`: custom fields such as `author`, `version`, `mcp-server`.
- `category`: e.g., productivity.
- `tags`: e.g., `[project-management, automation]`.
- `documentation`: documentation location.
- `support`: support contact.

## Security Notes

Allowed:

- Standard YAML types (strings, numbers, booleans, lists, objects).
- Custom metadata fields.
- Long descriptions up to 1024 characters.

Forbidden:

- XML angle brackets (`<`, `>`).
- Code execution in YAML (safe parsing only).
- Skill names with reserved prefixes like "claude" or "anthropic".
