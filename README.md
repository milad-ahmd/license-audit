> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/license-audit)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/license-audit/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# ⚖️ license-audit

**Can we ship this? Every dependency's license vs how you ship (SaaS, app, library), plus NOTICE file and SBOM. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/license-audit)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/license-audit?style=social)](https://github.com/milad-ahmd/license-audit)
![Category](https://img.shields.io/badge/category-Security%20%26%20Maintenance-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/license-audit/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- license-audit
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/license-audit /tmp/license-audit
mkdir -p ~/.claude/skills && cp -r /tmp/license-audit/skills/license-audit ~/.claude/skills/
```

**Per project:** copy `skills/license-audit` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/license-audit/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Do we have any GPL or AGPL dependencies in our SaaS?
Generate a NOTICE file and SBOM CSV for our app
```

The full workflow, rules and output format are in [`SKILL.md`](skills/license-audit/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
