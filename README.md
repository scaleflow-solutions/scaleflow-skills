# ScaleFlow Skills

**A collection of skills for Claude, built by [ScaleFlow](https://scaleflow.digital) — and a product of [ScaleFlow Academy](https://academy.scaleflow.digital).**

Skills give Claude ready-made abilities for specific jobs. Add this collection to Claude once, switch on the skill you need, and just talk to it in plain language — no setup, no marketing degree. More skills land here over time.

> ⭐ **Find these useful?** [Star the repo](https://github.com/scaleflow-solutions/scaleflow-skills) — it helps other founders discover them.

---

## Skills in this collection

| Skill | What it does | Talk to it / shortcuts |
|-------|--------------|------------------------|
| **sf-funnel** | Turns your offer into a high-converting **landing page** from a short interview — or **audits** a page you already have (and its checkout) and hands you a prioritized, plain-English list of fixes. Built on proven conversion principles (Alex Hormozi's Value Equation, the 7-step landing-page framework, and more). | *"build my landing page"* · *"audit https://yoursite.com"* · `/sf-funnel:build` · `/sf-funnel:analyze` |

*(More skills coming — each new one shows up here as its own row.)*

---

## Install

Add the collection to Claude **once**, then install whichever skill you want from the table. Pick how you use Claude:

### Claude Code (on your computer)
Paste these, one at a time:

```
/plugin marketplace add scaleflow-solutions/scaleflow-skills
/plugin install sf-funnel@scaleflow-skills
```

Installing another skill later is the same: `/plugin install <skill-name>@scaleflow-skills`.

### Claude on the web or desktop (claude.ai)
claude.ai installs one skill at a time:
1. Download the skill's zip from the [latest release](../../releases/latest) — for sf-funnel that's **`sf-funnel.zip`**.
2. In Claude, open **Settings → Skills** (sometimes called **Capabilities**).
3. Upload the zip.

### Claude in Cowork (for teams)
Ask your workspace admin to add the marketplace **`scaleflow-solutions/scaleflow-skills`** and switch on the skills your team needs.

---

## How to use a skill

You don't need to memorize commands — **just talk to Claude:**

- *"Build a landing page for my online course."*
- *"My page isn't converting — can you audit it? Here's the link…"*

Claude takes it from there. (In Claude Code you can also use a skill's shortcuts, e.g. `/sf-funnel:build`.)

---

## Optional power-ups (Claude Code & Cowork)

Some skills do even better with these free companions installed — used automatically when present, skipped gracefully when not:

| Add-on | Helps with | Install (paste in Claude Code) |
|--------|-----------|--------------------------------|
| **marketing-skills** | Expert copywriting + conversion checklists (sf-funnel) | `/plugin marketplace add coreyhaines31/marketingskills` then `/plugin install marketing-skills@marketingskills` |
| **ui-ux-designer** | Sharper visual design when building pages (sf-funnel) | `/plugin marketplace add softaworks/agent-toolkit` then `/plugin install agent-ui-ux-designer@agent-toolkit` |
| **playwright** | Opening & inspecting live web pages (sf-funnel audits) | `/plugin install playwright@claude-plugins-official` |

---

## Repository structure

A standard Claude plugin marketplace: the catalog lives at the root, each plugin sits in `plugins/`, and every plugin keeps its skills under `skills/`.

```
scaleflow-skills/
├── .claude-plugin/
│   └── marketplace.json          ← the catalog (lists every plugin/skill)
└── plugins/
    └── sf-funnel/
        ├── .claude-plugin/
        │   └── plugin.json        ← this plugin's manifest
        ├── skills/
        │   └── sf-funnel/         ← the skill (SKILL.md + references + assets)
        └── commands/              ← /sf-funnel:build, /sf-funnel:analyze
```

Adding a new skill = a new folder under `plugins/` (with its own `skills/`) plus one line in `marketplace.json`.

---

*Made by [ScaleFlow](https://scaleflow.digital) · a product of [ScaleFlow Academy](https://academy.scaleflow.digital) · MIT licensed.*
