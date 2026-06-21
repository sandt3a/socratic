# Socratic — Claude Code Skill

A demanding Socratic tutor skill for Claude Code. Relentlessly quizzes you on course material, forces you to articulate concepts in your own words, and drills down until understanding is solid.

## What it does

- **Socratic deep-dive**: 5-level question chain (What → Why → How → Connections → Edge cases)
- **Feynman mode**: Role-swap — you teach, it plays dumb student
- **Progress tracking**: Remembers weak points across sessions, revisits them every 3-4 sessions
- **Configurable intensity**: `狠一点` / `轻一点` / `给个提示` / `过`

## Install

```bash
mkdir -p ~/.claude/skills/socratic
git clone git@github.com:sandt3a/socratic.git ~/.claude/skills/socratic
```

Or copy `SKILL.md` into any directory under `~/.claude/skills/`.

## Usage

In Claude Code, type:

```
/拷打我 计算机网络第4章
```

Or trigger by saying any of: `拷打我`, `quiz me`, `test me`, `study chapter`, `复习`, `grill me`, `提问我`, `考考我`, `socratic`.

## File storage

Progress is saved to `~/.claude/socratic-progress.json`. Weak points accumulate across sessions and are swept every 3-4 sessions.

## License

MIT
