# Website Legal Pages Generator

Creates and checks a website's legal pages: imprint, privacy policy (GDPR) and terms and conditions.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-AR%20%7C%20DE-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

> **Not legal advice.** Generated texts are a solid draft; have a lawyer check them before going live.

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in Arabic and German; the agent answers in your language.

## Features

- Creates a website's legal pages: imprint, privacy policy (GDPR) and terms and conditions.
- Path A: analyzes your live site from its URL (cookies, trackers, embedded tools) and reports gaps before changing anything.
- Path B: asks structured questions when there is no site yet.
- Checks the current law instead of relying on memory.

## Example prompts

Just ask in plain language, in any language. For example:

> Check the privacy policy on https://example.com

> Write an imprint and privacy policy for my online shop

> Which tools on my site need to be mentioned in the privacy policy?

## What you get

An analysis report, then the finished legal texts, ready to paste.

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/website-legal-pages-generator-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/website-legal-pages-generator-Skill.git ~/.claude/skills/impressum-datenschutz-agb   # Claude Code
git clone https://github.com/ahmadabushaar/website-legal-pages-generator-Skill.git .agents/skills/impressum-datenschutz-agb     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## License

MIT.

<div dir="rtl">

## بالعربي

بتعمل وبتفحص الصفحات القانونية لموقعك: Impressum وسياسة الخصوصية (GDPR) والشروط. مو بديل عن محامي.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/website-legal-pages-generator-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
