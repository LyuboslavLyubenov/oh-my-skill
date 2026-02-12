# Creating Skills Skill

This skill helps you create new AI agent skills following best practises and personal experience.

## Quick Start

### Using the Skill

1. Place it in your skills folder
2. Simply ask opencode/claude/whatever to create a new skill

## The 7-Point Framework

Every SKILL.md must include these sections:

1. **Role/Persona** - Who the agent should be when using this skill
2. **Goals/Context** - What you're trying to achieve and why
3. **Step-by-Step Workflow** - Clear phases for executing the task
4. **Success Metrics** - What successful execution looks like
5. **Guardrails/Constraints** - What must NOT happen or boundaries
6. **Error Handling** - How to handle failures or edge cases
7. **Output Format/Schema** - What the skill produces

## Naming Conventions

- **Name**: Gerund form, lowercase, alphanumeric only
  - ✅ `processing-pdfs`
  - ✅ `analyzing-code`
  - ❌ `Process PDFs`
  - ❌ `code_analysis`

- **Description**: Must start with "This skill activates whenever..."
  - ✅ "Processes PDF files to extract data. This skill activates whenever PDF processing tasks are mentioned."

## Degrees of Freedom

Choose based on task requirements:

| Freedom | When to Use | Format |
|---------|-------------|--------|
| **High** | Flexible tasks with multiple valid approaches | Text instructions |
| **Medium** | Preferred pattern with some variation | Pseudocode/scripts |
| **Low** | Fragile, error-prone operations needing consistency | Exact scripts |

## Resources

- **SKILL.md**: The main skill instructions
- **references/templates.md**: Template file for a skill
- **assets/example-skill.md**: Complete example skill for reference

## Best Practices

 **DO:**
- Keep SKILL.md under 500 lines
- Build evaluations before writing the skill
- Test across multiple models
- Use clear, plain language
- Break complex tasks into steps
- Handle errors explicitly

**DON'T:**
- Include secrets or credentials
- Over-explain (assume the agent is smart)
- Create skills for one-off tasks
- Use complex nested structures
- Skip validation steps

## Example Workflow

Here's a complete example of creating a new skill:

### 1. Start with the Problem
"I need to regularly convert CSV files to JSON format for my API. It's repetitive and has specific requirements."

### 2. Assess Candidacy
Is it repetitive? Yes
Specific expertise? Yes (CSV parsing, JSON formatting)
Clear patterns? Yes

All good!

### 3. Define Evaluations First
```
Test Case #1
- Input: Simple CSV with headers
- Expected: JSON array of objects
- Result: Pass

Test Case #2
- Input: CSV with quoted fields containing commas
- Expected: Properly parsed JSON
- Result: Pass

Test Case #3
- Input: Empty CSV
- Expected: Empty JSON array
- Result: Pass
```

### 4. Create the skill
Use this skill to create your skill. Follow the llm instructions and answer its questions. 

### 5. Enjoy your freshly made, organic skill
