Review the current staged or recently changed code for quality issues, bugs, and best practices.

## What to check

1. **Code quality**: naming conventions, readability, unnecessary complexity
2. **Bugs**: off-by-one errors, null/undefined handling, edge cases
3. **Performance**: inefficient loops, unnecessary re-renders, memory leaks
4. **Best practices**: DRY principle, single responsibility, proper error handling

## Steps

1. Run `git diff --staged` or `git diff HEAD` to get the changed code
2. Analyze each changed file systematically
3. Report findings grouped by severity: Critical > Warning > Suggestion
4. Provide specific line references and concrete fix examples

## Output format

```
## Code Review Results

### Critical
- [file:line] Issue description + suggested fix

### Warnings
- [file:line] Issue description + suggested fix

### Suggestions
- [file:line] Optional improvement
```

Keep feedback actionable and specific. Do not restate what the code does — focus on what could go wrong or be improved.
