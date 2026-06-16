---
description: Audit an existing landing page + its funnel (checkout/signup) against proven CRO principles, with an evidence-backed scorecard and prioritized fixes.
argument-hint: "[live URL, or path to the page/repo]"
---

Use the **Skill** tool to load the **sf-funnel** skill, then run it in **ANALYZE mode** — the user
has explicitly chosen to audit an existing page, so skip mode-detection and proceed to the analyze path.

Page to audit: $ARGUMENTS

Execute the skill's ANALYZE pipeline exactly as written (`references/analyze-pipeline.md`):
1. Load `references/principles.md` first.
2. Capture the page — read in-repo source, or for a live URL use Playwright (desktop 1440 + mobile 390). **Interact before judging**: expand every carousel/FAQ/video/tab/popup, then re-snapshot.
3. **Follow the MWA through the funnel**: click the primary CTA and traverse the checkout/booking/signup, stopping *before* any real payment or junk submission.
4. Score the 11-dimension rubric evidence-first, run the proof & credibility audit (separate first-party/founder claims from third-party proof), and the funnel & conversion-step audit.
5. Spawn an independent subagent to apply `page-cro` / `form-cro` to the captured evidence, then merge.
6. Deliver the report (funnel map → teardown → scorecard → top 3 fixes → backlog → strengths → the biggest leak). **A live URL produces a report, NOT a FUNNEL.md.**
