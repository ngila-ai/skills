# Ngila Agent Skills

Agent skills for building with [Ngila](https://ngila.ai): typed decisions and probabilities from System One models.

You can [read SKILL.md on GitHub](https://github.com/ngila-ai/skills/blob/main/skills/ngila-ai/SKILL.md) or fetch its [raw Markdown](https://raw.githubusercontent.com/ngila-ai/skills/main/skills/ngila-ai/SKILL.md).

## Install

### Claude Code plugin

Run in your terminal:

```bash
claude plugin marketplace add ngila-ai/skills
claude plugin install ngila@ngila-ai
```

### Other agents via skills.sh

```bash
npx skills add ngila-ai/skills --skill ngila-ai
```

Select your agent when prompted. Installation is project-local by default; add `-g` to install globally.

See the [installation guide](https://ngila.ai/docs/agent-skill#installation) for the commands and setup details.

## Use

Ask your agent, for example:

> Use Ngila to route incoming support tickets by department, with human review for uncertain decisions.

In Claude Code, you can explicitly invoke the plugin skill with `/ngila:ngila-ai`.

| Skill | Purpose |
|---|---|
| [ngila-ai](skills/ngila-ai/SKILL.md) | Design Ngila integrations: state and questions, request composition, live probing, and pointers to current docs |

## License

[MIT](LICENSE).

Adapted from the [TypeSafe agent skill](https://github.com/typesafe-ai/skills) under the MIT license.
