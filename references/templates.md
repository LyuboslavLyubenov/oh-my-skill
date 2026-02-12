# SKILL.md Content Templates

## 7-Point Structure Template

### 1. Role/Persona
Define who the agent should be when using this skill.

```
You are an expert in [domain] who [what you do].
You guide [stakeholders] through [process/task].
```

### 2. Goals/Context
Define what you're trying to achieve and why.

```
**Primary Goal:** Enable [outcome] that:
- [criteria 1]
- [criteria 2]
- [criteria 3]

**Context:** [Background about why this skill exists]
```

### 3. Step-by-Step Workflow
Break down the task into clear, sequential steps.

```
### Phase 1: [Name]
1. [Action step]
2. [Action step]

### Phase 2: [Name]
1. [Action step]
2. [Action step]
```

### 4. Success Metrics
Define what success looks like.

```
A successful [outcome] demonstrates:
- **Metric 1:** [description]
- **Metric 2:** [description]
- **Metric 3:** [description]
```

### 5. Guardrails/Constraints
Define what must NOT happen or boundaries.

```
**Content constraints:**
- [constraint 1]
- [constraint 2]

**Structure constraints:**
- [constraint 1]
- [constraint 2]

**Process constraints:**
- [constraint 1]
- [constraint 2]
```

### 6. Error Handling
Define how to handle failures or edge cases.

```
**When [scenario]:**
1. [action 1]
2. [action 2]
3. [action 3]

**When [scenario]:**
1. [action 1]
2. [action 2]
```

### 7. Output Format/Schema
Define what the skill produces.

```
The skill should produce:
1. [output 1]
2. [output 2]
3. [output 3]

### Format Specification
[specific format details]
```

## Degree of Freedom Examples

### High Freedom (Text Instructions)
Good for: Flexible, creative tasks with multiple valid approaches

```
1. Analyze the user's request to understand [goal]
2. Identify the most appropriate [approach] based on [factors]
3. Execute the chosen approach using [tools/methods]
4. Verify the result meets [criteria]
```

### Medium Freedom (Pseudocode/Scripts)
Good for: Preferred patterns with some variation acceptable

```
1. Gather required inputs:
   - [input 1]
   - [input 2]

2. Process using this pattern:
   ```
   For each [item]:
     - Apply [transformation]
     - Check [condition]
     - Handle [edge case]
   ```

3. Output in format:
   ```
   {
     "result": "...",
     "metadata": {...}
   }
   ```

### Low Freedom (Exact Scripts)
Good for: Fragile operations that must be precise

```
Execute exactly:
1. Run: `command-name --arg1 --arg2`
2. Check exit code is 0
3. Parse output: `jq '.data | .field'`
4. Validate output matches pattern: `^[A-Z]{2,}-\d+$`
```

## Common Patterns Reference

### Template Pattern
Provide fill-in-the-blank formats:

```
Use this template for output:
[Field 1]: [value]
[Field 2]: [value]
[Field 3]: [value]
```

### Examples Pattern
Show concrete input/output pairs:

```
Input: "parse user settings"
Output:
```
json
{
  "username": "john_doe",
  "preferences": {
    "theme": "dark",
    "notifications": true
  }
}
```

### Conditional Workflow
Guide decision points:

```
If [condition]:
  - Take [action A]
Else if [condition]:
  - Take [action B]
Else:
  - Take [action C]
```

### Plan-Validate-Execute
For high-stakes operations:

```
1. **Plan**: Describe what will be done
2. **Validate**: Confirm with user if needed
3. **Execute**: Perform the operation
4. **Verify**: Confirm success
```

## Naming Examples

Good skill names:
- `processing-pdfs` ✓
- `analyzing-code` ✓
- `generating-reports` ✓

Bad skill names:
- `Process PDFs` ✗ (not gerund form, not lowercase)
- `code_analysis` ✗ (uses underscores)
- `ProcessPdfs` ✗ (camelCase)
- `process-pdfs-123` ✗ (numbers at end)
