# Planning And Design

## Start With Use Cases

Identify 2-3 concrete use cases before writing anything. For each, define:

- Trigger phrasing a user would actually say
- Steps the workflow should follow
- The expected result

Example format:

- Use Case: Project Sprint Planning
- Trigger: "help me plan this sprint" or "create sprint tasks"
- Steps: fetch status, analyze capacity, prioritize tasks, create tasks
- Result: fully planned sprint with tasks created

## Ask These Questions

- What does a user want to accomplish?
- What multi-step workflows does this require?
- Which tools are needed (built-in or MCP)?
- What domain knowledge or best practices should be embedded?

## Common Skill Categories

1. Document and asset creation
   - Consistent, high-quality outputs (docs, designs, code, etc.).
   - Techniques: embedded style guides and brand standards, template structures, quality checklists, built-in tool usage.

2. Workflow automation
   - Multi-step processes with consistent methodology.
   - Techniques: step-by-step workflow with validation gates, templates, built-in review, iterative refinement loops.

3. MCP enhancement
   - Workflow guidance layered on top of MCP tool access.
   - Techniques: sequential MCP calls, embedded domain expertise, context provisioning, error handling.

## Success Criteria

Quantitative examples:

- Triggers on 90% of relevant queries (test 10-20 prompts).
- Completes workflow in fewer tool calls vs baseline.
- Zero failed API calls during the workflow.

Qualitative examples:

- Users do not need to prompt for next steps.
- Workflows complete without correction.
- Consistent results across sessions.
