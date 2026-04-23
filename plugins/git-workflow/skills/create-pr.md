Create a pull request with an auto-generated title and description based on the branch's commits.

## Steps

1. Run `git log main...HEAD --oneline` to list commits on this branch
2. Run `git diff main...HEAD` to understand all changes
3. Draft a PR title (≤70 chars) and body:
   - **Summary**: 2-4 bullet points covering what changed and why
   - **Test plan**: checklist of how to verify the changes
4. Confirm with the user before creating
5. Push the branch if not already pushed: `git push -u origin <branch>`
6. Create the PR: `gh pr create --title "..." --body "..."`

## Output format for PR body

```markdown
## Summary
- bullet 1
- bullet 2

## Test plan
- [ ] step 1
- [ ] step 2

🤖 Generated with Claude Code
```

## Rules

- Never force-push to main/master
- Check for open PRs before creating a duplicate: `gh pr list`
