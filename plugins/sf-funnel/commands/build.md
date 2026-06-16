---
description: Build a high-converting landing-page funnel — runs the sf-funnel discovery interview, writes FUNNEL.md, then designs and builds the page on your stack (Next.js fallback) with a render → critique loop.
argument-hint: "[project path or what you're building]"
---

Use the **Skill** tool to load the **sf-funnel** skill, then run it in **BUILD mode** — the user
has explicitly chosen to build, so skip mode-detection ambiguity and proceed to the build path.

Target / context: $ARGUMENTS

Execute the skill's BUILD pipeline exactly as written:
1. Load `references/principles.md` (the CRO knowledge every choice traces to).
2. Detect the host project (Phase 0) and read any existing `FUNNEL.md` / `.claude/product-marketing-context.md`.
3. Run the rigorous one-question-at-a-time discovery interview (`references/interview.md`) — never dump a questionnaire.
4. Write `FUNNEL.md` at the project root and seed the product-marketing context, then build via `references/build-pipeline.md` (copy → design → implement on the host stack, Next.js + Tailwind if greenfield).
5. Finish with the render → screenshot → self-critique loop before showing the user.

Do not start building until the interview is complete and `FUNNEL.md` is confirmed.
