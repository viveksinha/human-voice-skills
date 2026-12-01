# human-voice-skills

Two Claude skills for writing that reads like a person wrote it.

| Skill | Use it for |
|-------|------------|
| `human-voice` | Drafting or rewriting articles, blog posts, emails, chat messages, docs and speaker notes. Covers nine tells of AI writing, channel presets, a rewrite pass and an 11-check scorecard. Sentence case by default; lowercase in chat if you ask for it. |
| `message-rephraser` | Rewriting a draft message for a specific tone or audience while keeping every fact intact. |

## Layout

```
skills/
├── human-voice/SKILL.md
└── message-rephraser/SKILL.md
```

## Install

Claude Code reads personal skills from `~/.claude/skills/`. Copy the folders there:

```bash
git clone https://github.com/viveksinha/human-voice-skills.git
mkdir -p ~/.claude/skills
cp -R human-voice-skills/skills/* ~/.claude/skills/
```

To use them in one project only, copy them into that project's `.claude/skills/` instead.

## VS Code

The Claude Code extension shares its setup with the CLI, so the install steps above cover it. Type `/` in the extension to see the skills listed.

VS Code's own agent chat reads the same `SKILL.md` format. The folder depends on which agent you run:

| Agent | Project folder | Personal folder |
|-------|----------------|-----------------|
| GitHub Copilot | `.github/skills/` | `~/.copilot/skills/` |
| Claude | `.claude/skills/` | `~/.claude/skills/` |
| Codex | `.agents/skills/` | `~/.agents/skills/` |

These paths come from the [VS Code Agent Skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference), checked on 2026-12-01.

## Source

`human-voice` cites Rodrigues, Sturm & Pinheiro, *iScience* 29:114976 (2026), a comparison of human and LLM news writing. The study covered Portuguese news, so the skill treats its percentages as direction and magnitude, not as constants for English.

## License

MIT. See [LICENSE](LICENSE).
