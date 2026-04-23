# Sample Claude Code Marketplace

A sample Claude Code plugin marketplace with 4 development plugins.

## Plugins

| Plugin | Skills | Description |
|--------|--------|-------------|
| `code-review` | `/review`, `/security-check` | Code quality and security review |
| `git-workflow` | `/smart-commit`, `/create-pr` | Git automation and PR creation |
| `frontend-helper` | `/component-gen`, `/design-review` | Frontend component generation and UI review |
| `test-runner` | `/gen-tests`, `/test-coverage` | Test generation and coverage analysis |

## Installation

Add this marketplace to Claude Code:

```bash
/plugin marketplace add <your-github-username>/claude-marketplace
```

Then install individual plugins:

```bash
/plugin install code-review
/plugin install git-workflow
/plugin install frontend-helper
/plugin install test-runner
```

## Structure

```
claude-marketplace/
├── .claude-plugin/
│   └── marketplace.json        # Marketplace index
├── plugins/
│   ├── code-review/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── review.md
│   │       └── security-check.md
│   ├── git-workflow/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── smart-commit.md
│   │       └── create-pr.md
│   ├── frontend-helper/
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── component-gen.md
│   │       └── design-review.md
│   └── test-runner/
│       ├── .claude-plugin/plugin.json
│       └── skills/
│           ├── gen-tests.md
│           └── test-coverage.md
└── README.md
```

## Publishing

1. Push this repository to GitHub
2. Share with users: `/plugin marketplace add <owner>/claude-marketplace`
3. Update plugins by pushing changes — users refresh with `/plugin marketplace update`
