# sf-funnel — landing pages that convert, just by talking to Claude

**Built by [ScaleFlow](https://github.com/scaleflow-solutions).** Tell Claude about your offer and **sf-funnel** turns it into a high-converting landing page — or takes the page you already have and tells you exactly why it isn't converting and how to fix it.

No marketing degree required. sf-funnel asks you the right questions, then does the work for you, using the same proven conversion principles the pros use (Alex Hormozi's Value Equation, the 7-step landing-page framework, and more).

---

## What it does

There are two ways to use it — just say what you want:

### 🛠️ Build me a page
Say something like *"build my landing page."*

It interviews you one question at a time — your offer, who it's for, what proof you have, and the single action you want visitors to take — writes the plan into a simple file called `FUNNEL.md`, then designs and builds the page for you.

### 🔎 Check my page
Say something like *"audit this landing page: https://yoursite.com."*

It opens your page (and clicks through to your checkout), scores it on the things that matter most for conversions, and hands you a short, prioritized list of fixes — **biggest problem first** — in plain English.

---

## Install

Pick how you use Claude:

### Using Claude Code (on your computer)
Paste these two commands, one at a time:

```
/plugin marketplace add scaleflow-solutions/scaleflow-skills
/plugin install sf-funnel@scaleflow-skills
```

That's it. Now just tell Claude *"build my landing page"* or *"audit https://yoursite.com"* — or use the shortcuts **`/sf-funnel:build`** and **`/sf-funnel:analyze`**.

### Using Claude on the web or desktop app (claude.ai)
1. Download **`sf-funnel.zip`** from the [latest release](../../releases/latest).
2. In Claude, open **Settings → Skills** (it may be labelled **Capabilities**).
3. Upload the zip.

Then just say *"build my landing page"* in any chat. (On claude.ai the `/sf-funnel:` shortcuts aren't available — talking to it works exactly the same.)

### Using Claude in Cowork (for teams)
Ask your workspace admin to add the marketplace **`scaleflow-solutions/scaleflow-skills`** and switch on **sf-funnel** for the team. Then use it just like in Claude Code.

---

## How to use it

You don't need to remember any commands — **just talk to Claude in plain language:**

- *"Build a landing page for my online course."*
- *"My page isn't converting — can you audit it? Here's the link…"*
- *"Help me plan the funnel for my new offer."*

It takes the lead from there: asks what it needs, writes down the strategy, and either builds the page or hands you the fixes.

---

## Optional power-ups (Claude Code & Cowork)

sf-funnel works great on its own. For the sharpest possible results you can add these free companions — sf-funnel uses them automatically when they're installed, and quietly does the job itself when they're not:

| Add-on | What it adds | Install (paste in Claude Code) |
|--------|--------------|--------------------------------|
| **marketing-skills** | Expert copywriting + conversion checklists | `/plugin marketplace add coreyhaines31/marketingskills` then `/plugin install marketing-skills@marketingskills` |
| **ui-ux-designer** | Sharper visual design when building a page | `/plugin marketplace add softaworks/agent-toolkit` then `/plugin install agent-ui-ux-designer@agent-toolkit` |
| **playwright** | Lets it open and inspect live web pages when auditing | `/plugin install playwright@claude-plugins-official` |

---

## What you'll get

- **`FUNNEL.md`** — a clear, written strategy for your page (offer, audience, proof, and the plan) that you can keep and reuse.
- **A built landing page** — designed to convert and ready to launch, matched to your existing website if you have one.
- **An audit report** — when checking an existing page: a scorecard plus a prioritized, plain-English list of fixes.

---

*Made by ScaleFlow · MIT licensed.*
