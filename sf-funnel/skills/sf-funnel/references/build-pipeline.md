# Build Pipeline

> How to turn a confirmed `FUNNEL.md` strategy into a beautifully designed, high-converting page.
> Prerequisite: the interview is done, `FUNNEL.md` is written and confirmed.

## Contents
1. Host-stack detection (+ Next.js fallback)
2. The canonical section skeleton
3. Briefing the ui-ux-designer agent
4. Copy via the copywriting skill
5. Implementation rules
6. Funnel continuity & the conversion step
7. Render → screenshot → self-critique loop
8. Instrumentation + deploy

## 1. Host-stack detection (+ Next.js fallback)
Inspect the project **before** writing any code, and build to fit:
- Read `package.json` dependencies and config files. Detect, in order: **Next.js** (`next`), **Astro**
  (`astro`), **Remix**, **Vite + React/Vue/Svelte**, **plain React**, **SvelteKit**, **Nuxt**, a static
  site (HTML/CSS), or a CMS theme (e.g. WordPress/Shopify Liquid).
- Detect styling: **Tailwind** (`tailwind.config.*`), CSS modules, styled-components, vanilla CSS, a UI
  kit (shadcn/ui, MUI, Chakra). **Reuse the project's tokens and components** — don't fork the design system.
- Find where pages/routes live and **follow that convention** (e.g. `app/`, `pages/`, `src/routes/`,
  `src/pages/`). Place the new page where similar pages already are.
- **Greenfield / no framework found → default to Next.js (App Router) + Tailwind.** Scaffold minimally
  (`npx create-next-app` only if the dir is empty and the user agrees); otherwise add a single route/page
  with co-located components. Keep dependencies lean. (The local `frontend-design` skill can raise build
  quality here — invoke it for greenfield.)
- Record the chosen stack + file locations in `FUNNEL.md` → *Tech & scope*.

## 2. The canonical section skeleton
Default order (cut/reorder per strategy, but justify deviations against `principles.md`). One MWA throughout;
repeat the **same** primary CTA at each decision point.
1. **Hero (above the fold)** — benefit headline + subhead + primary CTA + hero visual + 1 trust signal.
2. **Social proof bar** — logos / ratings / "trusted by N" (only if real).
3. **Problem → outcome** — name the pain in their words; bridge to the dream outcome ("so that" framing).
4. **How it works** — 3 steps; lowers perceived effort + time delay.
5. **Benefits** (not feature dump) — each tied to an outcome.
6. **Proof** — testimonials (faces/names), case study, or before/after; strongest near the CTA.
7. **Objection handling / FAQ** — the top hesitations from Phase D.
8. **Risk reversal** — guarantee / "no credit card" / easy cancel, if true.
9. **Primary conversion block** — the form (≤3 fields) or booking/checkout, restated value + final CTA.
10. **Minimal footer** — privacy/contact only; **no** distracting nav.
Map the 15 essential elements onto these sections; ensure none of the above-the-fold four is missing.

## 3. Briefing the ui-ux-designer agent
Invoke `agent-ui-ux-designer:ui-ux-designer` (Agent tool). Give it:
- the funnel tactic + section skeleton from `FUNNEL.md`;
- brand inputs (colors, type, logo, tone) — or, if none, ask it for a **neutral-premium** direction;
- the reference pages the user liked and why;
- a request for: visual direction (type scale, color usage, spacing rhythm, component style), an
  above-the-fold layout, and a critique of the proposed hierarchy against attention-ratio + 5-second clarity.
Use its design spec to implement. If brand exists, design **to it**; never override a real design system.

## 4. Copy via the copywriting skill
Invoke `marketing-skills:copywriting` (Skill tool) with the `FUNNEL.md` strategy (audience, awareness,
offer, value-equation framing, proof, message-match). Get headline + subhead + CTA + per-section copy. Then
run `marketing-skills:copy-editing` for a polish pass. For heavy objection/persuasion sections, consult
`marketing-skills:marketing-psychology`; for a pricing block, `marketing-skills:pricing-strategy`.
**Use the real proof inventory** — never let copy invent testimonials or numbers.
- **Headlines:** draft from the proven formulas in `principles.md` §7 and give 2–3 variants to A/B later.
- **Structure** copy with AIDA/PAS/VIA; benefits over features; the "so that" frame; customer's words.
- **CTA:** action-verb label ("Get my free quote", not "Submit"); ensure a **high-contrast** button (§6).

## 5. Implementation rules
- **Mobile-first**: build/verify at 375px first, then scale up. Tap targets ≥44px; no horizontal scroll.
- **Performance**: target < 3s; optimized/responsive images (next/image or `<img loading=lazy>`), minimal
  blocking JS, system/variable fonts where possible.
- **Accessibility**: semantic landmarks + one `<h1>`, labeled inputs, visible focus, sufficient contrast,
  alt text, `prefers-reduced-motion` for animations.
- **Real content only** — pull copy from the copywriting output and proof from `FUNNEL.md`; no lorem ipsum,
  no placeholder logos in a deliverable.
- **One MWA** — wire every primary CTA to the same action; secondary actions are visually subordinate.

## 6. Funnel continuity & the conversion step
If the MWA is purchase/booking/signup, **the funnel doesn't end at the page** — design it through the
conversion step (from `FUNNEL.md` scope):
- **Map it:** page → CTA → conversion step (checkout/booking/form) → confirmation → follow-up. Decide what's
  in scope for v1 and build or spec each step.
- **Continuity:** the conversion step must echo the page — same offer, price, scarcity, guarantee, brand.
  Carry the value/trust through; don't drop the visitor into a bare, off-brand checkout.
- **Build the conversion step:** minimize fields/steps; guest checkout where possible; wire the relevant
  payment methods (e.g. InstaPay/Fawry/cards for Egypt-MENA); inline validation + clear errors; no nav/exits;
  mobile-first; **restate guarantee/refund + security at the point of payment.**
- **Route to specialists:** `form-cro` (checkout/lead forms), `signup-flow-cro` (account creation),
  `onboarding-cro` (post-signup activation), `pricing-strategy` (price presentation).
- **Confirmation + follow-up:** build a thank-you that sets next steps; trigger a follow-up (email/DM).
- If the conversion step is **out of scope / owned elsewhere**, still wire the CTA to it correctly and record
  the continuity requirements in `FUNNEL.md`.

## 7. Render → screenshot → self-critique loop
1. Render: start the dev server (or open the built file). Capture the local URL.
2. Screenshot **desktop (1440)** and **mobile (375)** using the Playwright browser tools
   (`browser_navigate` → `browser_resize` → `browser_take_screenshot`).
3. Score against the **self-critique checklist** in `references/principles.md`. Be adversarial — pretend to
   be a cold visitor with 5 seconds.
4. Fix every **No**, re-render, re-score. Optionally pass a screenshot back to the ui-ux-designer agent for
   a visual critique round.
5. Stop when the checklist passes; then present to the user with a short rationale tied to the principles.

## 8. Instrumentation + deploy
- Add conversion tracking + (optional) an A/B scaffold via `marketing-skills:analytics-tracking` and
  `marketing-skills:ab-test-setup`. Define the primary conversion event explicitly, and track the
  **diagnostic KPIs** (`principles.md` §10): conversion rate, bounce, scroll depth, time on page, form
  abandonment — so the leak is findable later. Consider heatmaps/session recordings (Hotjar / Microsoft Clarity).
- Seed the **iteration cadence** (§9): ship the strong v1, then ~one CRO test/week (headline first). Note any
  **personalization** opportunities (§8) where traffic segments differ.
- Update `FUNNEL.md`: final section map, stack/locations, instrumentation, open experiments.
- **Offer** a deploy (e.g. Vercel) and return a URL — only if the user wants it. Don't deploy unprompted.
