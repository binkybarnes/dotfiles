# dotfiles

Claude Code config, skills, and rules.

## What's here

| Path | Purpose |
|---|---|
| `.claude/settings.json` | Plugins, permissions, status line, effort level |
| `.claude/CLAUDE.md` | Global instructions given to Claude on every session |
| `.claude/rules/context7.md` | Rule: use ctx7 CLI for library docs |
| `.claude/skills/` | Personal skills (context7-mcp, find-docs, etc.) |

## Plugins (reinstall after copying)

These are stored in `settings.json` under `enabledPlugins` — Claude Code will prompt to reinstall them automatically on first launch. If not, run:

```
claude plugin install superpowers@claude-plugins-official
claude plugin install context7@claude-plugins-official
claude plugin install frontend-design@claude-plugins-official
claude plugin install figma@claude-plugins-official
```

## Restore on a new machine

```bash
git clone https://github.com/<you>/dotfiles ~/dotfiles
cp -r ~/dotfiles/.claude ~/
```

Or with symlink (changes sync back automatically):

```bash
git clone https://github.com/<you>/dotfiles ~/dotfiles
ln -s ~/dotfiles/.claude ~/.claude
```
