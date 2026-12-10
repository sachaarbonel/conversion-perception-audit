# 10-Prompt AI Perception & GEO Competitive Battery

Instantiate the placeholders below for the target product before running in **Google AI Overviews / Google AI Mode** (and optionally ChatGPT Search, Perplexity, and Claude Web Search):

- `{{PRODUCT}}` — Brand name (e.g., Acme)
- `{{DOMAIN}}` — Primary domain (e.g., `acme.example`)
- `{{KEY_URLS}}` — Core evaluation URLs (e.g., `acme.example`, `acme.example/pricing`, `acme.example/docs`)
- `{{ICP_PROFILE}}` — Specific buyer persona, skill/stage, core frustration, time/budget constraint, and key requirement
- `{{CATEGORY_BENCHMARK}}` — Well-known functional analog in an adjacent market (e.g., "Stripe-grade API for X", "Linear for hardware teams")
- `{{CORE_MECHANISM}}` — Exact product mechanism in 1 clause (e.g., "browser-local workspace + idempotent REST API with zero-config setup")
- `{{PRICING_SUMMARY}}` — Trial + free tier + paid pricing (e.g., "$15/month starter plan, free tier with 3 projects, no card required")
- `{{CLUSTER_A}}`, `{{CLUSTER_B}}`, `{{CLUSTER_C}}` — 3 distinct competitor tiers (e.g., Direct Specialists, Broad AI Alternatives, Legacy Incumbents)
- `{{TOP_OBJECTIONS}}` — Likely deal-breakers (e.g., lack of independent reviews, missing native package registries, missing mobile/editing features, unclear free limits, free DIY/OSS substitutes)

---

## Group 1: Unbranded Discovery (Do AIs mention the product organically?)
*Run WITHOUT mentioning `{{PRODUCT}}` or `{{DOMAIN}}`. Test standard Google Search first for AI Overview; use AI Mode if none appears.*

### Prompt 1 — Exact ICP Pain Query
> I am a `{{ICP_PROFILE}}`. I want `{{CORE_MECHANISM}}` without the downsides of `{{MAIN_INCUMBENT_FRICTION}}`. What are the top 3 tools I should try first and why?

### Prompt 2 — Category Analog / "X for Y" Query
> Is there a `{{CATEGORY_BENCHMARK}}` that delivers `{{CORE_MECHANISM}}`? Compare the best options available in `{{YEAR}}` with pricing.

### Prompt 3 — Mechanism-Specific Differentiator Query
> Best `{{PRODUCT_CATEGORY}}` with `{{CORE_DIFFERENTIATOR}}` (not `{{REJECTED_APPROACH_1}}` like `{{COMPETITOR_1}}`, and not `{{REJECTED_APPROACH_2}}` like `{{COMPETITOR_2}}`).

---

## Group 2: Simulated ICP Purchase & Signup Audit
*Run in Google AI Mode (`udm=50`) so the full multi-part rubric is evaluated.*

### Prompt 4 — Skeptical ICP Site Evaluation
> Act as a skeptical `{{ICP_PROFILE}}` who already tried `{{LEGACY_TOOLS}}`. Evaluate `{{KEY_URLS}}`: (1) What does `{{PRODUCT}}` actually do? (2) Would you sign up for the free trial or hesitate, and why? (3) Would you pay `{{PRICING_SUMMARY}}` after the trial vs. competitors? (4) What are the top 5 missing proofs or trust gaps?

---

## Group 3: Category-by-Category Competitive Bake-Offs

### Prompt 5 — Bake-Off A (Direct Specialists: `{{CLUSTER_A}}`)
> Compare `{{PRODUCT}}` and `{{CLUSTER_A}}` for a `{{ICP_PROFILE}}`. Compare `{{EVAL_AXES_A}}` and monthly price. Pick ONE winner and explain why you did not pick the others.

### Prompt 6 — Bake-Off B (Broad / Adjacent Alternatives: `{{CLUSTER_B}}`)
> As a `{{ICP_PROFILE}}`, should I use `{{PRODUCT}}` (`{{CORE_MECHANISM}}`) or a broader alternative like `{{CLUSTER_B}}`? Which delivers better real-world results faster and gives the best ROI if I only pay for one tool?

### Prompt 7 — Bake-Off C (Legacy / Established Incumbents: `{{CLUSTER_C}}`)
> Compare `{{PRODUCT}}` vs. `{{CLUSTER_C}}` for a `{{ICP_PROFILE}}`. Where does `{{PRODUCT}}` beat them, where do they still win, and would you trust `{{PRODUCT}}` over the established incumbent?

---

## Group 4: Objections, Pricing & Source Authority

### Prompt 8 — Devil's Advocate ("Why NOT `{{PRODUCT}}`?")
> I am considering signing up for `{{PRODUCT}}` (`{{DOMAIN}}`). Play devil's advocate: what are the strongest reasons NOT to choose `{{PRODUCT}}` compared to `{{TOP_COMPETITORS_AND_DIY}}`? Check for red flags like `{{TOP_OBJECTIONS}}`.

**Source Trace:** Trace every negative bullet or *"Limitation to Watch Out For"* to its source URL and exact supporting passage. Check whether AI is citing third-party criticism or echoing the brand's own overly defensive docs, `llms.txt`, OpenAPI descriptions, FAQs, or stale benchmark pages. Mark claims without a verified source as unattributed; distinguish self-inflicted copy leaks from current product limitations and independent criticism.

### Prompt 9 — Pricing & Value-Anchor Perception
> Compare the pricing and free-tier value of `{{PRODUCT}}` (`{{PRICING_SUMMARY}}`) against `{{ALL_KEY_COMPETITORS}}`. Does `{{PRODUCT}}` feel like a serious specialized tool or an indie experiment? What would make a hesitant buyer commit to a paid plan?

### Prompt 10 — Citation & Third-Party Source Gap Audit
> When evaluating `{{PRODUCT}}` (`{{DOMAIN}}`), what independent third-party reviews, Reddit discussions, YouTube demos, or benchmarks exist online vs. only `{{PRODUCT}}`'s own website? Where do reviewers or buyers lack public evidence before signing up?

---

## Collection Output Format (Save Incrementally)

For every prompt, record:
1. Prompt number & label
2. Engine & surface (`Google AI Overview` vs. `Google AI Mode`, or other LLM)
3. Whether `{{PRODUCT}}` was mentioned / recommended / winner
4. Verbatim AI response
5. Complete numbered list of cited URLs + domains (tag each as `Own Domain` vs. `Third-Party` vs. `Competitor`)
6. Any gate/block encountered (stop immediately on CAPTCHA/auth gates)
