Generate unit tests for the specified file or function using the project's existing test framework.

## Steps

1. Identify the test framework in use (Jest, Vitest, pytest, etc.) by checking:
   - `package.json` → `devDependencies`
   - `pyproject.toml` or `setup.cfg`
   - Existing test files for patterns

2. Read the target file/function carefully

3. Generate tests covering:
   - **Happy path**: expected inputs → expected outputs
   - **Edge cases**: empty input, null/undefined, boundary values
   - **Error cases**: invalid input, thrown exceptions

4. Write tests that follow the existing project conventions (file naming, import style, describe/it structure)

5. Output the test file — do not modify the source file

## Rules

- No mocking of the database or external services unless the project already does this
- One `describe` block per function/class under test
- Test names should read as sentences: "returns empty array when input is null"
- Keep tests independent — no shared mutable state between tests
