# Patterns And Troubleshooting

## Choosing An Approach

- Problem-first: Users describe outcomes; the skill orchestrates tools.
- Tool-first: Users have tool access; the skill teaches best practices.

## Common Design Patterns

- Sequential workflow orchestration
- Multi-MCP coordination
- Iterative refinement
- Context-aware tool selection
- Domain-specific intelligence

## Pattern 1: Sequential Workflow Orchestration

Key techniques:

- Explicit step ordering
- Dependencies between steps
- Validation at each stage
- Rollback instructions for failures

## Pattern 2: Multi-MCP Coordination

Key techniques:

- Clear phase separation
- Data passing between MCPs
- Validation before moving to next phase
- Centralized error handling

## Pattern 3: Iterative Refinement

Key techniques:

- Explicit quality criteria
- Iterative improvement
- Validation scripts
- Know when to stop iterating

## Pattern 4: Context-Aware Tool Selection

Key techniques:

- Decision criteria for which tool to use
- Fallback path if a tool is unavailable
- Transparency about why a tool was chosen

## Pattern 5: Domain-Specific Intelligence

Key techniques:

- Domain expertise embedded in logic
- Compliance before action
- Comprehensive documentation or audit trail

## Upload Or Install Failures

- Ensure `SKILL.md` exists and has valid YAML frontmatter.
- Ensure frontmatter has both starting and ending `---` delimiters.
- Fix unclosed quotes or invalid YAML.
- Ensure the skill name is kebab-case and matches the folder name.
- Remove XML-like tags in frontmatter.

## Skill Does Not Trigger

- Review the description field for missing trigger phrases.
- Add example requests and file types.
- Ask the model: "When would you use this skill?" and use the answer to refine the description.

## Skill Triggers Too Often

- Remove generic wording.
- Add negative triggers that clarify out-of-scope requests.
- Make the scope narrower and more explicit.

## Instructions Not Followed

- Put critical instructions at the top.
- Use headers like `## Important` or `## Critical`.
- Reduce verbosity and ambiguity.
- Convert critical steps into a checklist.
- Consider scripts for deterministic validation.

## Model Laziness

If the model does the bare minimum:

- Make expectations explicit in instructions.
- Add quality criteria and examples.
- Encourage thoroughness in the user prompt (more effective than SKILL.md).

## MCP Tool Issues

- Confirm MCP servers are running and accessible.
- Verify tool names and schemas are correct (case-sensitive).
- Test the MCP server directly before blaming the skill.

## Large Context Issues

- Move long content into references.
- Keep SKILL.md under 5,000 words.
- Avoid loading references unless needed.
- If more than 20-50 skills are enabled, consider selective enablement or skill packs.
