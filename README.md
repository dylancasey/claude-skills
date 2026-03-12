# claude-skills

My personal Claude Code skills. Install with:

```bash
git clone https://github.com/dylancasey/claude-skills.git ~/.claude/skills/dylancasey
cd ~/.claude/skills/dylancasey && ./setup
```

Requires [Bun](https://bun.sh) v1.0+ for the browse binary.

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| Browse | `/browse` | Fast headless browser via persistent Chromium daemon |
| CEO Plan Review | `/plan-ceo-review` | Founder-mode plan review — 10-star product thinking |
| Eng Plan Review | `/plan-eng-review` | Engineering manager-mode plan review |
| Review | `/review` | Pre-landing PR review for structural issues |
| Ship | `/ship` | Automated merge, test, version bump, and PR creation |
| Retro | `/retro` | Weekly engineering retrospective with trend tracking |
| Quick Commit | `/quick-commit` | Stage, commit, and push in one step |
| Explain | `/explain` | Explain code in plain English |

## Adding a new skill

1. Create a folder: `mkdir my-skill`
2. Add a `SKILL.md` inside it with frontmatter (`name`, `description`) and instructions
3. Run `./setup` to symlink it

## Credits

Browse, plan-ceo-review, plan-eng-review, review, ship, and retro skills adapted from [gstack](https://github.com/garrytan/gstack) by Garry Tan.
