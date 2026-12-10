---
name: conversion-perception-audit
description: >-
  Run a full-stack Conversion, Information Scent, and AI Perception (GEO) audit
  for any product, landing page, or SaaS site. Evaluates 6 on-page behavioral
  conversion pillars (Information Scent, Message Match, Cognitive Fluency,
  Ethical Loss Aversion, Choice Architecture & Friction Reduction, and
  Contextual Social Proof) alongside a 10-prompt live AI Overview / AI Mode
  buyer-perception and competitive bake-off battery, then produces a
  prioritized fix backlog grounded in the real product and codebase. Use when
  the user asks to audit conversion, landing-page UX/copy, information scent,
  or how Google AI Overviews / LLMs perceive their product vs. competitors.
---

# Conversion, Information Scent & AI Perception Audit

Use this workflow to audit **any product** (SaaS, consumer app, marketplace, B2B tool, or content-led business) from two complementary perspectives:
1. **On-Page Behavioral Conversion Audit** — how a human visitor actually experiences the site (scent, congruence, fluency, risk framing, choice load, proof placement).
2. **External AI Perception & GEO Buyer Audit** — how Google AI Overviews / AI Mode (and LLMs with web search) discover, compare, critique, and decide whether an ICP should sign up or buy.

## Inputs to Gather First

Before running the audit, establish (from the user or by inspecting the live site/codebase):
- **Product & Core URLs:** homepage, pricing, product/workflow pages, signup / trial, developer/API pages (if applicable), and key comparison or blog entry pages.
- **ICP (Ideal Customer Profile):** who they are (note if the product serves **dual personas**, e.g. end-users + developers/AI agents), what they already tried, their main pain/trigger, time/budget constraints, and core objections.
- **Offer & Pricing:** free tier / trial mechanics (note any separate allowances, e.g. web vs. API), credit-card requirement, paid tiers, guarantee/cancellation terms.
- **Competitor Matrix (2–4 clusters):** group direct and adjacent competitors by job-to-be-done (e.g., direct specialists, broader AI alternatives, legacy incumbents, free DIY substitutes).
- **Live vs. In-Flight Scope:** distinguish live production pages from pending branches/PRs so already-fixed items are tracked accurately rather than double-reported.
- **Collection Engine (for Phase 3):** prefer built-in web search (or connected SERP / AI-visibility tools) or user-supplied Google AI Mode outputs; only use a signed-in browser session when explicitly requested by the user, and never bypass CAPTCHAs or bot gates.

---

## Phase 1: Ground-Truth Codebase, Live Site & Crawler Inventory

Never audit from guesses. Inspect the actual rendered pages, links, routes, crawler policies, and copy first:
1. List all header navigation links, footer columns, anchor targets (`#id`), primary/secondary CTAs, and their **real destinations** (explicitly check whether `Sign in` and `Sign up` route to distinct modes/URLs).
2. Verify every comparison page, roadmap item, free-tier limit, and pricing route that actually exists so you catch **label-to-destination lies**, **404 risks**, **stale version/CLI/pricing copy**, and **cross-page contradictions**.
3. Check whether returning signed-in users hit signup loops on landing/pricing pages, and whether free utility/micro-tool pages clearly distinguish unlimited free tools from gated account limits.
4. **AI Crawler, Copy & Indexability Gate:** inspect `robots.txt`, `sitemap.xml`, `llms.txt` (if present), and live HTTP status codes for AI search bots (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`, `GPTBot`, `Google-Extended`, `Googlebot`) to verify no accidental WAF/CDN blocks or stale machine-readable summaries. Scan first-party AI-harvested surfaces: `llms.txt`, OpenAPI descriptions, `/docs`, `/benchmarks`, FAQ sections, hero/H2 headings, and raw SSR HTML `<img>` tags.
   - **Self-Inflicted AI Snippet Leaks:** flag overly defensive H2s, FAQs, and self-deprecating caveats that AI Overviews could extract verbatim into *"Limitations to Watch Out For"*. Preserve honest boundaries; record exact source text and distinguish potential leaks from observed AI quotes.
   - **Worst-Case Framing:** flag hard API timeout ceilings or edge-case limits presented as typical user expectations without measured p50/p95 turnaround and workload context. Lead with verified typical performance, then explain safety ceilings; record missing measurements rather than inventing them.
   - **Stale Proof & SSR Image Gaps:** compare public benchmark visuals and capability caveats with current live behavior, including resolved artifacts or limitations still conceded on comparison pages. Inspect raw HTML for empty/unhydrated `<img>` assets or client-only previews missing static `src` or descriptive `alt`.
   - **Invisible Enterprise Trust & Privacy:** check whether implemented stateless/zero-retention API modes, zero-training policies, local processing, or security docs are discoverable to crawlers and AI buyers. Verify scope and conditions before surfacing guarantees.

---

## Phase 2: 6-Pillar On-Page Behavioral Audit

Read [references/conversion-rubric.md](./references/conversion-rubric.md) and evaluate the product against all 6 pillars:
1. **Information Scent** — Do nav labels, CTAs, footer links, and anchors accurately telegraph what awaits after the click? Are mid-page interactive sections dead ends?
2. **Message Match (Congruence)** — Do inbound entry points (search snippets, ads, comparison pages, blog CTAs, emails) match the landing page's above-the-fold headline, offer, and immediate action?
3. **Cognitive Fluency** — Are sentences crisp (15–20 words), jargon-free, scannable with question-framed subheadings, clear hierarchy, and breathing room?
4. **Ethical Loss Aversion & Risk Reversal** — Is the real cost of waiting/doing nothing framed honestly and paired with low-risk trials, no-card reassurance, or guarantees (with zero dark patterns or fake urgency)?
5. **Choice Architecture & Friction Reduction** — Are competing links minimized on high-intent pages, is there one unmistakable primary CTA per viewport, and is the first-step ask as small as possible?
6. **Contextual & Quantified Social Proof** — Are specific metrics, peer outcomes, and concrete product proof placed right at hesitation peaks (headline, pricing, primary CTA) rather than buried at the bottom?

Record every finding with: **exact location/file/URL**, **current text/behavior**, **why it causes hesitation or bounce**, and a **concrete grounded fix**.

---

## Phase 3: 10-Prompt AI Perception & GEO Competitive Audit

Read [references/ai-perception-prompts.md](./references/ai-perception-prompts.md) and instantiate all 10 prompts with the product's real ICP, pricing, and competitor clusters:
- **Prompts 1–3:** Unbranded category discovery (do AIs surface the product organically without its name?).
- **Prompt 4:** Simulated skeptical ICP site & purchase audit across `{{KEY_URLS}}`.
- **Prompts 5–7:** Category-by-category competitive bake-offs (1 prompt per competitor cluster, forcing a winner + explicit reasons the others lost).
- **Prompt 8:** Devil's-advocate objection & trust stress-test (*"Why NOT buy this?"*).
- **Prompt 9:** Pricing & value-anchor perception (*serious specialist vs. indie experiment?*).
- **Prompt 10:** Citation & third-party source gap audit (*own domain only vs. Reddit, YouTube, independent reviews, benchmarks*).

### Execution Rules for Live Collection
- **Browser / Google AI Overview mode (when explicitly requested):** Run Prompts 1–3 on standard Google Search (`hl=en&gl=us`) to check for Google AI Overviews, falling back to Google AI Mode (`udm=50`) when no AI Overview appears or for long multi-part Prompts 4–10.
- **Built-in web-search / tool fallback (default when browser automation is unavailable or gated):** Execute all 10 queries via built-in web search (or connected AI-visibility/SERP tools), preserving actual returned URLs and summaries, and explicitly label the collection engine (e.g., `web-search` vs. `Google AI Overview` / `Google AI Mode`) on every row.
- **Incremental saving:** Save verbatim answers + every visible citation URL after each prompt to a raw scratch file so partial runs are never lost.
- **Strict anti-bot & auth compliance:** NEVER attempt to solve, click through, wait out, or bypass any CAPTCHA, reCAPTCHA, Turnstile, "unusual traffic", or login/2FA wall. Stop immediately, save collected results, and report the exact prompt/page that was gated.

---

## Phase 4: Synthesize Report & Prioritized Fix Backlog

Read [references/report-template.md](./references/report-template.md) and deliver a crisp report that cross-references **what humans experience on-page (Phase 2)** with **what AIs perceive and cite (Phase 3)**:

1. **Executive Scorecard:** grade each of the 6 behavioral pillars + AI Discovery + AI Conversion Conviction + Citation Independence.
2. **Where AI Perception Diverges from Product Reality:** distinguish **self-inflicted copy leaks** (AI quoting the site's own defensive or stale words against it) from other **messaging/proof gaps** (fixable on-site today), **missing product proof** (demos, transparent quotas, benchmarks), **true product gaps** (verified current limitations), and **off-site authority gaps** (Reddit, YouTube, third-party comparisons/reviews). Trace negative claims to source URLs and record confirmed own-site quotes in the quote audit table; never reframe a real product gap as merely a copy problem.
3. **Prioritized Action Plan (P0 / P1 / P2):**
   - **P0 (Quick on-site copy/scent/proof wins):** prioritize confirmed self-inflicted copy leaks as highest-leverage fixes because AI Overviews are quoting the site's own words against it. Supply exact file/component targets and grounded replacement copy that preserves material limitations.
   - **P1 (Missing comparison pages, interactive proof, & pricing/quota clarity):** high-leverage conversion & GEO assets.
   - **P2 (Off-site citation & authority building):** independent reviews, demos, and community presence where AIs actually pull sources.
4. **Verification Gate (if implementing fixes):** verify every new link resolves (zero 404s), copy stays aligned across FAQ/roadmap/pricing, i18n/a11y/unit tests pass, and no unverified claims are introduced.
