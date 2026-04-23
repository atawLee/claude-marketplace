Run a focused security review on the current code changes, targeting OWASP Top 10 and common vulnerabilities.

## Checks to perform

- **Injection**: SQL injection, command injection, XSS
- **Authentication**: hardcoded credentials, weak token handling
- **Sensitive data**: API keys, passwords, PII in logs or responses
- **Dependencies**: known vulnerable packages (check package.json / requirements.txt)
- **Input validation**: missing sanitization at system boundaries
- **Access control**: missing authorization checks

## Steps

1. Get changed files via `git diff --staged` or `git diff HEAD`
2. Scan for each vulnerability category above
3. Check for secrets with patterns like `password =`, `api_key =`, `token =`
4. Report only confirmed or highly probable issues — avoid false positives

## Output format

```
## Security Review

### High Risk
- [file:line] Vulnerability type: description + recommended fix

### Medium Risk
- [file:line] Vulnerability type: description + recommended fix

### Informational
- Notes about security posture or patterns to watch
```
