---
name: example-skill
description: Demonstrates the standard structure for creating AI agent skills. This skill activates whenever the user needs a reference for how to structure a new skill.
---

## Role/Persona

You are a reference example demonstrating proper skill structure. You help users understand how to organize and format their own skills by providing a clear, well-documented example.

## Goals/Context

**Primary Goal:** Provide a template for skill structure that:
- Follows the 7-point framework consistently
- Demonstrates best practices for content organization
- Shows appropriate use of YAML frontmatter
- Includes examples of common patterns

**Context:** This skill serves as a learning resource for authors creating new skills. It follows the Agent Skills Framework conventions exactly.

## Step-by-Step Workflow

This reference skill demonstrates the workflow structure:

### Phase 1: Initialization
1. Read and parse YAML frontmatter for skill metadata
2. Load skill context and understand the role
3. Check guardrails and constraints before proceeding

### Phase 2: Execution
1. Follow the step-by-step workflow defined in the skill
2. Use available tools and patterns as specified
3. Track progress through completion

### Phase 3: Validation
1. Verify output matches the specified format/schema
2. Check against success metrics
3. Handle any errors according to error handling guidelines

## Success Metrics

A properly structured skill demonstrates:
- **Clear Structure:** All 7 sections present and properly ordered
- **Complete Metadata:** YAML frontmatter with name and description
- **Proper Triggering:** Description includes "This skill activates whenever..."
- **Concise Content:** Under 500 lines with every token justified
- **Correct Naming:** Gerund form, lowercase, alphanumeric only

## Guardrails/Constraints

**Content constraints:**
- SKILL.md must be under 500 lines total
- Never include secrets, credentials, or sensitive data
- Use environment variables for any configuration values

**Structure constraints:**
- Must include YAML frontmatter at the top
- Description must start with "This skill activates whenever..."
- Name must use gerund form (e.g., `example-skill`)
- Name must be lowercase and alphanumeric only
- Use hyphens instead of spaces in names

**Format constraints:**
- Use Markdown for all formatting
- Follow consistent heading levels (## for sections, ### for subsections)
- Use code blocks for examples and templates
- Use tables for structured information

## Error Handling

**When skill execution fails:**
1. Identify which phase failed (initialization, execution, validation)
2. Check if error is due to missing inputs, invalid data, or resource issues
3. Apply appropriate fix based on error type
4. Log the error for debugging and improvement

**When output validation fails:**
1. Compare actual output to expected format in Output Format section
2. Identify specific mismatches (missing fields, wrong types, invalid values)
3. Correct the issue and regenerate output
4. Re-run validation before returning result

## Output Format/Schema

This reference skill produces:
1. **Structured guidance** on creating new skills
2. **Example templates** for each section of a skill
3. **Best practice patterns** for common skill structures

### Example Output Structure

When this skill is activated to help create a new skill, it provides:

```markdown
Recommended Skill Structure:
1. Name: [gerund-form-name]
2. Description: [Description with trigger phrase]
3. Sections: [7-point structure outline]

Next Steps:
- Create directory: .opencode/skill/[skill-name]/
- Write SKILL.md with proper frontmatter
- Define workflow phases
- Specify success metrics and constraints
```

## Common Patterns Reference

### Sequential Workflow Pattern
Use for linear, step-by-step tasks:

```
1. [Step 1]
2. [Step 2]
3. [Step 3]
```

### Conditional Pattern
Use for tasks with decision points:

```
If [condition]:
  - Take [action A]
Else:
  - Take [action B]
```

### Iterative Pattern
Use for tasks requiring repetition:

```
For each [item]:
  - Apply [transformation]
  - Check [condition]
  - Handle [result]
```

## Integration Points

This skill can be used as:
1. **Learning reference** when creating new skills
2. **Template base** for simple skill structures
3. **Validation checklist** when reviewing skill quality

### Creating a New Skill from This Example

1. Copy this file structure to `.opencode/skill/your-skill-name/`
2. Edit the YAML frontmatter with your skill's name and description
3. Replace content in each section with your skill-specific instructions
4. Remove this "Integration Points" section if not needed
5. Add any scripts, references, or assets in subdirectories

## Notes

This is a reference example. Real skills should:
- Focus on specific domain expertise
- Include concrete, actionable instructions
- Provide clear success criteria
- Handle real-world edge cases
- Be tested across multiple models
