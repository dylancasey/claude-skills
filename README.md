# claude-skills

My personal Claude Code skills. Install with:

```bash
git clone https://github.com/dylancasey/claude-skills.git ~/.claude/skills/dylancasey
cd ~/.claude/skills/dylancasey && ./setup
```

## Skills

| Skill | Command | Description |
|-------|---------|-------------|
| Quick Commit | `/quick-commit` | Stage, commit, and push in one step with an auto-generated message |
| Explain | `/explain` | Explain the current file or selection in plain English |

## Adding a new skill

1. Create a folder: `mkdir my-skill`
2. Add a `SKILL.md` inside it with frontmatter (`name`, `description`) and instructions
3. Run `./setup` to symlink it
