# human-voice-skills

Three Claude skills for writing that reads like a person wrote it.

| Skill | Use it for |
|-------|------------|
| `human-voice` | Drafting or rewriting Slack messages, emails, speaker notes, docs and posts. Covers nine tells of AI writing, channel presets, a rewrite pass and an 11-check scorecard. Allows lowercase in chat. |
| `human-voice-sentence-case` | The same rules, but always normal sentence case. |
| `message-rephraser` | Rewriting a draft message for a specific tone or audience while keeping every fact intact. |

## Layout

```
skills/
├── human-voice/SKILL.md
├── human-voice-sentence-case/SKILL.md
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

## Source

`human-voice` cites Rodrigues, Sturm & Pinheiro, *iScience* 29:114976 (2026), a comparison of human and LLM news writing. The study covered Portuguese news, so the skill treats its percentages as direction and magnitude, not as constants for English.

## License

MIT. See [LICENSE](LICENSE).
