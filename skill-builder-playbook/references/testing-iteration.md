# Testing And Iteration

## Test Modes

- Manual: Run queries directly and observe behavior.
- Scripted: Batch test known prompts for repeatable validation.
- Programmatic: Use APIs or harnesses for evaluation suites.

## Recommended Testing Areas

1. Triggering tests
   - Triggers on obvious tasks
   - Triggers on paraphrased requests
   - Does not trigger on unrelated topics

2. Functional tests
   - Valid outputs generated
   - Tool calls succeed
   - Error handling works
   - Edge cases covered

3. Performance comparison
   - Compare runs with and without the skill
   - Track tool calls, tokens, and failed calls

## Iteration Strategy

- Start with one tight use case, validate it, then expand.
- Update description and instructions based on failures.

## Signals And Fixes

Under-triggering signals:

- The skill rarely activates.
- Users manually enable it.
- Support questions indicate "skill not showing up."

Fixes:

- Add more trigger phrases and synonyms.
- Include file types or deliverables.

Over-triggering signals:

- The skill activates for unrelated queries.
- Users disable it due to noise.

Fixes:

- Remove generic wording.
- Add negative triggers and tighter scope.

Execution issues:

- Inconsistent outputs.
- Failed tool calls.
- Users must correct the workflow.

Fixes:

- Add error handling.
- Simplify steps.
- Use scripts for fragile steps.

## Using Skill-Builder Tools

Skill-creator can generate skills from natural language descriptions, produce formatted SKILL.md, suggest triggers, and review skills for common issues. It does not execute automated test suites or produce quantitative evaluation results.
