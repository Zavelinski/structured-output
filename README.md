# structured-output

[![License: MIT](https://img.shields.io/github/license/Zavelinski/structured-output)](LICENSE)
[![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)](https://claude.com/claude-code)

Define a schema first and make machine-consumed output conform to it (tool args, payloads, extraction, agent handoffs), instead of free text you then regex.

## What you get

`/structured-output` (skill): see [SKILL.md](skills/structured-output/SKILL.md) for the method, the evidence behind it, compose-with, and honest limits. Skill-only by design: no always-on overlay, zero per-session cost.

## Install

### Option 1 - claude-code-skills marketplace (recommended)

```bash
/plugin marketplace add Zavelinski/claude-code-skills
/plugin install structured-output@claude-code-skills
```

### Option 2 - standalone marketplace

```bash
/plugin marketplace add Zavelinski/structured-output
/plugin install structured-output@structured-output
```

## License

MIT

---

Part of the **[claude-code-skills](https://github.com/Zavelinski/claude-code-skills)** collection: a one-line [Claude Code](https://claude.com/claude-code) plugin marketplace of focused skills, plugins, and MCP servers.

```
/plugin marketplace add Zavelinski/claude-code-skills
```
