Analyze staged changes and generate a conventional commit message, then commit.

## Conventional commit format

```
<type>(<scope>): <short summary>

[optional body]
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `style`

## Steps

1. Run `git diff --staged` to see what is staged
2. Identify the primary change type and affected scope
3. Write a commit message:
   - Subject line: ≤72 chars, imperative mood ("add" not "added")
   - Body (if needed): explain WHY, not what
4. Show the message to the user for confirmation before committing
5. Run `git commit -m "..."` using a heredoc to preserve formatting

## Rules

- Never use `--no-verify`
- Never include unrelated changes in one commit
- If nothing is staged, prompt the user to stage files first
