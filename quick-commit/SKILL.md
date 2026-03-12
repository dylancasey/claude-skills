---
name: quick-commit
description: Stage all changes, generate a commit message, commit, and push in one step. Use when the user says "quick commit", "commit and push", or "/quick-commit".
---

# Quick Commit

Automate the full commit-and-push workflow:

1. Run `git status` and `git diff` to understand the changes
2. Stage all modified and new files (excluding .env, credentials, and secrets)
3. Generate a concise, conventional commit message based on the diff
4. Commit with the generated message
5. Push to the current branch

## Rules

- Never commit files matching: `.env*`, `*credentials*`, `*secret*`, `*.pem`, `*.key`
- Use conventional commit format: `type: short description`
- Always confirm the commit message with the user before committing
- If there are no changes, say so and stop
