# Service Cards Conversion Builder

Researches competitors and builds conversion-focused service cards as HTML and JSON.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic; the agent answers in your language.

## Features

- Builds service cards (the boxes that present each service) designed to get clicked.
- Based on proven conversion principles: clear benefit, proof, one call to action.
- Checks how competitors present the same service first.
- Outputs a ready HTML component, then reviews its quality.

## Example prompts

Just ask in plain language, in any language. For example:

> Make a service card for 'solar panel installation'

> Rewrite my service cards so people actually click them

> Create 6 cards for a roofing company's homepage

## What you get

Card copy plus a ready-to-paste HTML component.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/service-cards-conversion-builder-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/service-cards-conversion-builder-Skill.git ~/.claude/skills/click-system-cards   # Claude Code
git clone https://github.com/ahmadabushaar/service-cards-conversion-builder-Skill.git .agents/skills/click-system-cards     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [service-website-quote-wizard-architect-Skill](https://github.com/ahmadabushaar/service-website-quote-wizard-architect-Skill)
- [service-website-ux-audit-Skill](https://github.com/ahmadabushaar/service-website-ux-audit-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتعمل كروت خدمات مقنعة بتنكبس، مع كود HTML جاهز.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/service-cards-conversion-builder-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
