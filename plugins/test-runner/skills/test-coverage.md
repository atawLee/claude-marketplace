Analyze test coverage and suggest missing test cases for the current codebase.

## Steps

1. Run the coverage command for the project:
   - JS/TS: `npx jest --coverage` or `npx vitest run --coverage`
   - Python: `pytest --cov`

2. Identify files or functions with low coverage (< 80%)

3. For each under-covered area, analyze:
   - Which branches are not tested (if/else, switch cases)
   - Which error paths are missing
   - Which edge cases are skipped

4. Generate a prioritized list of missing test cases with brief descriptions

5. Optionally generate the missing tests if the user confirms

## Output format

```
## Coverage Analysis

### Under-covered files
| File | Coverage | Missing cases |
|------|----------|---------------|
| src/utils.ts | 45% | error path in parseDate(), null input to formatUser() |

### Recommended tests to add
1. `parseDate()` — when input is not a valid date string
2. `formatUser()` — when user is null
```

## Rules

- Prioritize business-critical paths over utility functions
- Report coverage numbers accurately from the tool output — do not estimate
