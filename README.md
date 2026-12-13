# Claude Skills

A collection of skills for [Claude Code](https://claude.ai/product/claude-code) and [Claude Cowork](https://claude.com/product/cowork).

## Available Skills

| Skill | Description |
|---|---|
| [agy-code-review](./agy-code-review) | Get a second-opinion code review from Google Antigravity CLI |
| [codex-code-review](./codex-code-review) | Get a second-opinion code review from OpenAI Codex CLI |
| [domain-brainstorm](./domain-brainstorm) | Brainstorm domain names and check availability in real time |
| [no-use-effect](./no-use-effect) | Avoid useEffect in React — use derived state, event handlers, and data-fetching libraries instead |

## Installing a Skill

Skills are installed by placing them in `~/.claude/skills/` on your machine.

### Option A — Ask Claude to install it

Open Claude Code or Cowork and say:

> Install the domain-brainstorm skill from github.com/umangjaipuria/claude-skills

Claude will handle the rest.

### Option B — Two terminal commands

```bash
git clone https://github.com/umangjaipuria/claude-skills.git
cp -r claude-skills/domain-brainstorm ~/.claude/skills/
```

That's it. The skill will be available the next time you start a Claude session.

## Requirements

Typically bash and python3. Anything more involved will be mentioned in the skill's own README file.
