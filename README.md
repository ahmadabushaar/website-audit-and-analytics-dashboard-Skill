# Website Audit And Analytics Dashboard

Builds two admin pages: a live Lighthouse audit and GDPR-compliant visitor analytics on Supabase.

![license](https://img.shields.io/badge/license-MIT-green) ![language](https://img.shields.io/badge/language-EN-orange) ![format](https://img.shields.io/badge/format-Agent%20Skill%20(SKILL.md)-blue) ![secrets](https://img.shields.io/badge/secrets-gitleaks%20scanned-brightgreen)

## What this is

An **Agent Skill**: a `SKILL.md` file with instructions, plus helper files (`references/`, `scripts/`, `assets/`). It follows the open [Agent Skills](https://agentskills.io) format, so it works with any AI agent or LLM, not one vendor. The agent loads it only when your request matches. The skill's instructions are written in English; the agent answers in your language.

## Features

- Mode 1: reads your site's code, runs a technical audit and turns it into a scored, branded dashboard.
- Mode 2: adds privacy-friendly visitor tracking (Supabase) and a behavior analytics dashboard.
- Uses your site's own colors and fonts so the dashboard looks like part of your brand.
- Asks about requirements first, before writing any code.

## Example prompts

Just ask in plain language, in any language. For example:

> Build me a technical audit dashboard for this website

> Add analytics to my site and show me where visitors click and drop off

> Give me one page that shows my site's health score

## What you get

A single dashboard file (and, in mode 2, the tracker and database tables).

## Install

**Any coding agent** (Claude Code, OpenAI Codex, Gemini CLI, Cursor, GitHub Copilot, Windsurf and more), one command:

```bash
npx skills add ahmadabushaar/website-audit-and-analytics-dashboard-Skill
```

**Manually:** clone this repo into your agent's skills folder, for example:

```bash
git clone https://github.com/ahmadabushaar/website-audit-and-analytics-dashboard-Skill.git ~/.claude/skills/website-analysis-dashboard   # Claude Code
git clone https://github.com/ahmadabushaar/website-audit-and-analytics-dashboard-Skill.git .agents/skills/website-analysis-dashboard     # Codex and other agents (project folder)
```

**Claude.ai / Claude Desktop:** download this repo as ZIP and upload it under *Settings → Capabilities → Skills*.

**Any chat LLM** (ChatGPT, Gemini, Mistral, local models): paste `SKILL.md` into the system prompt or custom instructions, and attach the files from `references/` when the instructions point to them.

## Works well with

- [seo-and-local-seo-audit-Skill](https://github.com/ahmadabushaar/seo-and-local-seo-audit-Skill)

## License

MIT.

<div dir="rtl">

## بالعربي

بتعمل داشبورد بيفحص موقعك تقنياً، أو بتضيف تتبع للزوار وداشبورد بيوريك سلوكهم.

هاي سكل (Agent Skill) بتشتغل مع أي وكيل ذكاء اصطناعي أو أي LLM، مو بس Claude. ركّبها بأمر واحد: `npx skills add ahmadabushaar/website-audit-and-analytics-dashboard-Skill`، أو انسخ محتوى `SKILL.md` كتعليمات للموديل اللي بتستعملو.

</div>

---

Made by [@ahmadabushaar](https://github.com/ahmadabushaar). More skills: see my profile.
