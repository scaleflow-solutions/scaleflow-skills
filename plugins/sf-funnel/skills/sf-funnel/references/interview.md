# Discovery Interview — the rigorous loop

> This is the heart of the skill. A landing page is only as good as the strategy behind it, and the
> strategy is only as good as the questions asked. Drive this loop, then synthesize it into `FUNNEL.md`.

## How to run it
- **One question at a time.** Never paste the whole bank. Ask, listen, **reflect the answer back in your
  own words**, then ask the next. It should feel like a sharp strategist interviewing them, not a form.
- **Adapt and dig.** If an answer is vague ("everyone is my customer", "it's just better"), push: ask for a
  specific person, a specific moment, the exact words they'd use. Thin answers are where conversions die.
- **Skip what you already know.** If `.claude/product-marketing-context.md` or an existing `FUNNEL.md`
  answers a question, confirm it instead of re-asking.
- **Prefer concrete over abstract.** Ask for real quotes from customers, real numbers, real objections.
- **Use AskUserQuestion** for genuine forks (MWA choice, offer type, design direction) where options help;
  use open questions for discovery (pains, outcomes, objections).
- **Don't fabricate to fill gaps.** If they don't have proof/data, record it as a gap — never invent it.
- **Confirm before building.** End by playing back the funnel *tactic* (below) and getting a yes.

## The bank (by phase)

### Phase A — Conversion goal & MWA
- What is the **single action** you want a visitor to take on this page? (the Most-Wanted Action)
- Macro (buy/book/subscribe) or micro (email/lead/waitlist)? Why this one for this traffic?
- What happens **immediately after** they convert? (thank-you, call booking, checkout, email sequence)
- How do you measure success — what counts as a conversion, and what's a good rate for you today?

### Phase B — Audience & awareness
- Who **specifically** is this for? Describe one real person (role, situation, what triggered the search).
- What problem are they trying to solve, in **their** words?
- Where are they on the **awareness ladder** — problem-aware, solution-aware, or product-aware?
- What are their top **objections / hesitations** right before saying yes?
- What have they already tried that didn't work?

### Phase C — Offer & value (run through the Value Equation)
- What exactly are you offering, and what's the **transformation** (before → after)?
- **Dream Outcome:** the single biggest result they want — phrased as they'd say it.
- **Perceived Likelihood:** why should they believe it'll work *for them*?
- **Time Delay:** how fast do they see a result? Can it feel faster?
- **Effort & Sacrifice:** what work/risk/change is required? How do we shrink it?
- What makes this **different** from alternatives (including doing nothing)?
- Pricing on the page? If yes, how is it framed/anchored? (consider `pricing-strategy`)

### Phase D — Proof & trust (inventory only what's real)
- What proof do you **actually have**: testimonials (with names/photos?), case studies, numbers, logos,
  ratings, media, certifications, guarantees?
- Strongest single proof point? Anything verifiable above the fold?
- Any compliance/trust needs (privacy, payment security, regulated claims)?
- **Flag gaps:** where proof is missing, note it — we design around it, we don't fake it.

### Phase E — Traffic & message match
- Where will traffic come from (paid ad, organic, email, social, QR, partner)? One source or many?
- What **ad / hook / promise** did they click to get here? (the page must echo it)
- What do they already know about you on arrival (cold vs warm)?

### Phase F — Brand & design inputs
- Brand assets: logo, colors (hex), fonts, existing design system / Tailwind config?
- Voice & tone (e.g. bold/playful vs precise/premium)? Any words to use or avoid?
- 1–3 reference pages/sites you love (and what specifically you like)?
- Hard constraints: must-keep sections, legal footers, languages (RTL?), accessibility targets.

### Phase G — Scope & tech
- Where does this page live — new project, or a route inside an existing app? (confirm host stack)
- Any CMS/forms/integrations to wire (email tool, CRM, payments, calendar)?
- Deploy target (Vercel/Netlify/self-host) and timeline?
- What's explicitly **out of scope** for v1?

## Synthesize → the funnel tactic
Before building, write and play back a tight synthesis:
> "For **[audience]** arriving from **[traffic]** aware at the **[awareness]** level, the page's one job is
> **[MWA]**. We lead with **[dream outcome headline]**, prove it with **[strongest proof]**, lower friction
> via **[fewest fields / risk reversal]**, and handle the **[top objection]** with **[mechanism]**. Success
> = **[metric]**."

Get explicit confirmation (and capture any correction) — *then* proceed to `FUNNEL.md` + build.
