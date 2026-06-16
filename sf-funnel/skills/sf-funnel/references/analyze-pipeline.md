# Analyze Pipeline

> How to audit an EXISTING landing page **and the funnel it feeds** against the principles, and produce a
> prioritized, evidence-backed improvement plan. Prerequisite: `references/principles.md` is loaded.
>
> Two failure modes this pipeline guards against: (a) judging the page from a static first snapshot and
> mis-reading the proof (§1, §4); (b) auditing the page in isolation and missing where the funnel actually
> leaks — the checkout/booking/signup step (§1, §5).

## Contents
1. Capture the page — and follow the funnel
2. Section-by-section teardown
3. The scoring rubric (evidence before verdict)
4. The proof & credibility audit (the dimension most often botched)
5. The funnel & conversion-step audit (don't stop at the page)
6. Independent CRO pass (subagent) + merge
7. Deliver the report — live URL = NO FUNNEL.md
8. Offer to apply fixes

## 1. Capture the page — and follow the funnel
- **In-repo page:** read the route/page + components, styles, content/copy files, and design tokens. Also
  trace where the CTA leads (the checkout/booking/signup route/component) and read that too.
- **Live URL:** Playwright — `browser_navigate`, screenshot **desktop (1440)** and **mobile (390)** with
  `browser_take_screenshot`. **Save all captures to a temp/output dir, NEVER the project root.**
- **Interact before you judge — mandatory.** Proof, objections, and offer detail hide behind interaction. A
  static snapshot makes you miss/misread it. Before scoring you MUST: **expand every carousel/slider** (click
  through all slides), **open every accordion/FAQ**, **play/open every video testimonial**, **reveal tabs,
  modals, "show more", popups**; re-`browser_snapshot` after interacting.
- **Follow the MWA through the funnel — mandatory.** The page is one step. **Click the primary CTA and
  traverse every subsequent step** (checkout, booking calendar, lead/signup form, thank-you/confirmation),
  capturing desktop + mobile of each, until the conversion would complete.
  - **⚠️ Stop before completing a real transaction** — do not submit payment, place a real order, or create
    junk leads/accounts. Capture and evaluate the checkout/step *up to* (not through) the irreversible action.
    Fill fields with obvious test data only if needed to reveal the next step; never pay.
- Establish basics: page type, the intended **MWA**, the **traffic source**, and the **full funnel shape**
  (what's the conversion step? what happens after?). Ask / check context if unknown.

## 2. Section-by-section teardown
Before any score, walk the page top → bottom. For each section state its **job**, **what works**, **what's
weak** (tied to a named principle). Quote real copy and name real elements. Then do the same, briefly, for
each downstream funnel step captured in §1.

## 3. The scoring rubric (evidence before verdict)
For **each** dimension: first **list the concrete elements observed** (quote the headline, count CTAs, count
form fields, name each proof asset you actually opened), **then** score **1–5** tied to `principles.md`. **No
score without evidence.** Frame weaknesses as **testable hypotheses**, not unsupported pejoratives.

| # | Dimension | What a 5 looks like |
|---|-----------|---------------------|
| 1 | Value-prop clarity | Stranger gets what/who/why in 5s; benefit-led, customer's words |
| 2 | Headline | Outcome-driven, specific, matches traffic intent |
| 3 | Above-the-fold | Headline+subhead+CTA+visual+a trust signal present without scrolling |
| 4 | Single MWA / attention ratio | ~1:1; no nav or competing CTAs leaking attention |
| 5 | **Proof & trust** | Strong **third-party** proof, well-attributed, some above the fold (see §4) |
| 6 | Friction & forms | ≤3 fields; risk reducers; frictionless next step |
| 7 | Copy quality | Benefits not features; skimmable; plain, active voice |
| 8 | Mobile & performance | Mobile-first, tap-friendly, < 3s, no layout breaks |
| 9 | Visual hierarchy | Eye flows to the CTA; clean spacing; clear order |
| 10 | Value-equation balance | Outcome+likelihood high; time+effort low across the page |
| 11 | **Funnel continuity & conversion step** | Page→checkout offer/price/brand match; low-friction, trusted conversion step (see §5) |

Compute a total/55, but lead with the **lowest-scoring, highest-impact** dimensions.

**Also evaluate (full-coverage checks — tie each finding to `principles.md`):**
- **Headline** against the proven formulas (§7) — is it outcome+specific, or generic/feature-led?
- **CTA colour/contrast** (§6) — does the button visibly stand out? Low contrast = low clicks.
- **Social-proof depth** (§6) — real-time/activity widgets, micro-testimonials under the CTA, photo/video attribution.
- **Personalization** (§8) — does the page adapt to segment/source, or is it one-size-fits-all?
- **Testing maturity** (§9) — any sign of A/B/experimentation, heatmaps, or an iteration cadence?
- **Diagnostic KPIs** (§10) — if the user has analytics, read conversion rate, **bounce, scroll depth, time
  on page, form abandonment** to locate *where* the funnel leaks, not just that it does.
- **Awareness-stage match** (§4) — does the message fit problem/solution/product-aware traffic?

## 4. The proof & credibility audit (the dimension most often botched)
1. **Inventory every proof asset you actually inspected** (after interacting): testimonials, result
   screenshots, video testimonials, ratings, logos, case studies, counts, guarantees, media.
2. **Separate by source — never conflate:** **first-party / founder claims** = **positioning, NOT proof**
   (inherently biased; note it, don't score proof on it); **third-party proof** (customers/students) = the
   real proof — evaluate on its own merits.
3. **Rate each third-party asset on the credibility ladder** (`principles.md`): video (face+name) > photo+name
   > named quote > attributed result screenshot > anonymous. Weigh specificity, verifiability, relevance, and
   placement (any above the fold?).
4. **Score dimension 5 from the third-party proof.** Credit a genuine results section; then name the
   *specific* upgrade (attribution, surface a video higher, one proof point above the fold).

## 5. The funnel & conversion-step audit (don't stop at the page)
The landing page's job is to drive the MWA; the **conversion step** (checkout/booking/signup) is where the
sale completes or leaks. Evaluate every step captured in §1:
- **Continuity / message-&-offer match.** Does the next step echo the page — **same offer, same price, same
  scarcity/guarantee, same brand**? A price that changes, a promise that disappears, or a jarring design
  shift at checkout destroys trust and conversion. Flag any mismatch as high-priority.
- **Conversion-step friction.** Count steps and fields; guest vs forced account; **local/relevant payment
  methods** (e.g. InstaPay/Fawry/cards for Egypt-MENA); autofill/validation; clear inline errors; no
  navigation or exits on the checkout; mobile checkout quality; load speed.
- **Point-of-conversion trust.** Is the guarantee/refund, security/secure-payment, and payment-options
  reassurance present **right where they pay** (not only on the landing page)?
- **Post-conversion.** Is there a confirmation/thank-you that sets next steps, and a follow-up (email/DM)?
  Gaps here waste won conversions.
- **Route to the right specialist** (via the independent pass, §6): payment/checkout forms → `form-cro`;
  account creation → `signup-flow-cro`; post-signup activation → `onboarding-cro`; upgrade/paywall →
  `paywall-upgrade-cro`; pricing presentation → `pricing-strategy`.
- Score **dimension 11** from continuity + conversion-step friction + point-of-conversion trust.

## 6. Independent CRO pass (subagent) + merge
Don't rely on a single inline perspective — invoking a skill inline only loads its checklist into your head.
- **Spawn a subagent** (Agent tool, `general-purpose`) that applies `marketing-skills:page-cro` to the
  captured page evidence (post-interaction snapshot + screenshot description + MWA + traffic). **Spawn
  additional subagents for the conversion step**: `form-cro`/`signup-flow-cro`/`paywall-upgrade-cro` as the
  step type dictates, given the captured checkout evidence.
- For a high-stakes funnel, add a **second adversarial reviewer** ("argue it converts fine — find what's
  actually broken").
- **Merge** all findings with your rubric across **page + funnel**, de-duplicate, resolve conflicts from
  `principles.md` with a stated reason.

## 7. Deliver the report — live URL = NO FUNNEL.md
- **Live website / external URL with no local repo → do NOT create a `FUNNEL.md`.** Deliver a **report**:
  **funnel map** (each step, its job, conversion event, observed friction, mini-score) → section teardown →
  scorecard (11 dims, evidence + scores) → **top 3 fixes** (problem → principle → fix → impact × effort) →
  backlog → strengths → **the biggest leak** in the funnel called out explicitly. Keep captures in temp.
- **In-repo page or build work → write/update `FUNNEL.md`** at the project root (template Audit section);
  include the funnel map.
- Lead with the 3 highest-leverage fixes; be specific; quote the page/step. No generic advice.

## 8. Offer to apply fixes
Offer to implement the top fixes — meaningful **only when the page/step is in a repo you can edit** (not an
external URL). If accepted, switch to a focused build loop (`build-pipeline.md`) + render→critique, re-score,
show before/after. Fixes may span the page **and** the conversion step.
