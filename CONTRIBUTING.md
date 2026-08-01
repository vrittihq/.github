# Contributing to Vritti

## Getting Started

1. Clone this repo
2. Copy `.env.example` to `.env` and fill in values
3. Follow the README for local setup

## Branch Strategy

| Branch | Purpose |
|--------|---------|
| `main` | Production — never push directly |
| `dev` | Active development — PRs target here |
| `feat/*` | Feature branches |
| `fix/*` | Bug fix branches |
| `hotfix/*` | Urgent production fixes |

## Workflow

1. Create a branch from `dev`: `git checkout -b feat/your-feature dev`
2. Make your changes, commit with clear messages
3. Push your branch and open a PR targeting `dev`
4. CI runs automatically — all checks must pass
5. Request review from a maintainer
6. After approval, your PR is merged to `dev`
7. Changes deploy to staging for verification

## Commit Messages

Use clear, descriptive commit messages:
```
feat: add leave balance calculation endpoint
fix: resolve timezone issue in attendance summary
refactor: extract email service into separate module
docs: update API endpoint documentation
```

## Code Standards

- Follow existing patterns in the codebase
- Add tests for new features
- Don't introduce new dependencies without discussion
- Never commit secrets or credentials

## Need Help?

Reach out to the project maintainers if you have questions.
