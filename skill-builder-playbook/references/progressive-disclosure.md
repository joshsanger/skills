# Progressive Disclosure

## Three Levels

Skills use a three-level loading model:

- Metadata (name + description) is always loaded and powers triggers.
- SKILL.md body is loaded when the skill triggers.
- References and scripts are loaded only when needed.

## Keep SKILL.md Lean

- SKILL.md should contain the core workflow and navigation to references.
- Move detailed examples, domain knowledge, and long lists into `references/`.
- If SKILL.md approaches 500 lines or 5,000 words, split it.

## Organize References By Need

Use separate reference files when:

- There are multiple variants or options (e.g., different tools or providers).
- The content is only needed in specific situations.
- A topic would bloat SKILL.md.

## Linking Pattern

In SKILL.md, point to references with clear instructions on when to read them:

- "Use `references/xyz.md` for advanced cases."
- "If the user chooses option A, open `references/a.md`."
