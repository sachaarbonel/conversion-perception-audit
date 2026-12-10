# 6-Pillar On-Page Behavioral Conversion Rubric

Use this checklist during **Phase 2** to audit any landing page, navigation shell, pricing page, and signup flow. Always verify claims against the real routes, codebase, and product behavior.

---

## 1. Information Scent
*Can a visitor predict what happens after clicking any link or button without guessing?*

- **Top Navigation Labels:** Replace vague or generic SaaS labels (`Features`, `Tools`, `Resources`, `Docs`, `Guides`) with domain-specific scent that matches the actual destination and surfaces core differentiators (`Templates`, `Integrations`, `API Reference`, `Field Guides`).
- **CTA Destination Honesty:** Button text must match the *immediate* next screen.
  - Flag buttons that sound like an instant purchase when they route to a generic free trial, buttons that sound like an unauthenticated demo when they hit a signup wall, and adjacent `Sign in` / `Sign up free` buttons that route to the exact same URL/mode.
  - Pair action-oriented verbs (`Start free trial`, `Create a free API key`) with low-friction subtext directly underneath (`3 free exports · No card needed`).
  - Explicitly signal download vs. open-in-tab vs. scroll actions on sample/resource links.
- **Anchor & Section Alignment:** Verify every `/#anchor` scrolls to a section whose heading matches the link label (e.g., a `Features` link scrolling to a problem-framing contrast table breaks scent).
- **Footer High-Intent Links:** Under `Compare`, `Tools`, or `Developers`, surface the 3–5 highest-intent comparisons, utilities, or SDK/API entry points directly—not just generic index links. Verify every linked route actually exists (zero 404s).
- **No Dead-End Mid-Page Sections:** Interactive previews, free micro-tools, tabbed boards, and step storyboards where visitors engage should end with a lightweight contextual bridge to the next logical step (main converter, dashboard settings, pricing, or docs).
- **Cross-Page Consistency:** Check Hero, Pricing, Docs, FAQ, and Roadmap for contradictions (e.g., stale CLI versions, mismatched tool counts, or conflicting free-tier rules) and convert plain-text URLs into clickable links.

---

## 2. Message Match (Congruence)
*Does the landing experience immediately fulfill the promise of the link, ad, search result, or article that brought the visitor here?*

- **Headline & Offer Echo:** The above-the-fold H1, subhead, and visual should mirror the core pain/outcome promised by the referring channel (paid search ad, SEO blog post, competitor comparison page, or email).
- **Blog / Comparison-to-App Bridge:** Articles and `/compare/[competitor]` pages should link to contextually matched CTAs (not generic broken or off-topic boilerplate) and preserve attribution parameters where supported.
- **Returning / Signed-In Visitor Congruence:** Signed-in users revisiting `/pricing` or `/` should not be trapped in a `/trial` signup redirect loop; CTAs should adapt cleanly (e.g., `Go to App`, `Upgrade to Plus`, `Manage billing`).

---

## 3. Cognitive Fluency
*How effortless is the page to scan, read, and trust in 10–15 seconds?*

- **Sentence Economy:** Aim for 15–20 words per sentence in hero subheads, feature blurbs, and FAQ answers. Cut throat-clearing filler and abstract buzzwords.
- **Plain Language over Internal Jargon:** Explain technical mechanisms in concrete user outcomes (e.g., *"Exports clean, editable files in seconds"* before mentioning internal engine or pipeline terms).
- **Question-Framed Scannable Subheadings:** Structure mid-page headings and FAQs around the exact questions a skeptical buyer asks in order (*What does it actually do? → How is it different? → How long does it take? → What happens after the free limit?*).
- **Constructive Confidence:** Flag defensive H2s, FAQs, and disclaimers that undermine confidence without helping buyers decide. Apply the cross-cutting snippet hygiene check below while preserving honest, specific boundaries.
- **Visual Hierarchy & Whitespace:** One dominant headline, clear contrast between primary and secondary actions, generous spacing, and zero crowded multi-row nav wrapping at tablet widths (`md:`).
- **Literal Job-to-be-Done Scent on Utility Pages:** Poetic H1s on micro-tools or category hubs should be paired with immediate literal subcopy/badges (e.g., *"Unlimited · No account required · Runs in your browser"*) so visitors know in 1 second what the page does and whether it is gated.

---

## 4. Ethical Loss Aversion & Risk Reversal
*Does the page honestly show the cost of staying stuck while removing fear of trying?*

- **Honest Cost of Inaction:** Frame the concrete friction, wasted time, or stalled progress the visitor keeps paying by doing nothing or sticking to passive tools—without fear-mongering.
- **Risk Reversal at Doubt Peaks:** Place explicit risk-removal facts right next to CTAs and pricing cards:
  - Trial duration + `No card needed` / `Nothing to cancel`
  - Exact transparent downgrade behavior (e.g., exact Free tier daily quota, not a vague *"daily limit"*)
  - Refund / cancellation policy in plain terms (`Cancel anytime`, `30-day money-back guarantee`).
- **Zero Dark Patterns:** Never invent fake countdown timers, fabricated scarcity, or hidden auto-charges.
- **Discoverable Trust & Privacy:** Surface verified retention, training, and local-processing guarantees where buyers hesitate, with links to crawlable docs explaining scope and conditions. Separate implemented but invisible protections from missing capabilities.

---

## 5. Choice Architecture & Friction Reduction
*Are we eliminating decision paralysis (Hick's Law) and making the first step feel effortless?*

- **One Primary CTA per Viewport:** Distinguish clearly between the single primary action and any secondary exploration link (`outline` / text link).
- **Focused Navigation on Conversion Pages:** Use compact navigation on `/` and minimal/no distraction on `/trial`, checkout, or onboarding flows.
- **Pricing Clarity:** Limit primary cards to 2–3 clear options with an unmistakable recommended plan and explicit price anchors; put high-volume or enterprise tiers into a compact table/selector rather than 6–10 competing primary buttons. If serving dual personas (e.g., end-users vs. API developers), provide an immediate top-of-page persona jump bar.
- **Minimal First-Step Ask:** Ask for the smallest possible commitment upfront (e.g., instant unauthenticated preview, 1-click OAuth / single email field, instant first value before configuration bloat).

---

## 6. Contextual & Quantified Social Proof
*Is credible, specific proof placed right where hesitation peaks?*

- **Placement Matters:** Put proof next to the hero headline, pricing cards, and primary CTA—not stranded in a generic testimonial carousel at the bottom.
- **Specific > Generic:** Quantified usage metrics, concrete before/after product evidence (real output samples, measurable deltas, named methodology/benchmark citations), and authentic peer quotes beat vague *"Loved by thousands!"* banners.
- **Proof Against Skepticism:** Address the #1 buyer doubt with visible evidence before signup (e.g., live interactive sample, real side-by-side output comparison, clear methodology page, or independent reviews/community proof).

---

## AI Snippet Hygiene & Self-Sabotaging Copy (Cross-Cutting Check)

Apply across all 6 pillars and first-party AI-harvested surfaces: `llms.txt`, OpenAPI descriptions, `/docs`, `/benchmarks`, FAQs, hero/H2 headings, and raw SSR HTML.

- **Defensive / Self-Deprecating Copy:** Flag vague concessions such as *"We don't claim to be better; another tool does this better"* or *"Needs a quick manual check"* H2s. Replace them with concrete, verifiable strengths and constructive production checklists specifying what to check, when, and why. Honest boundaries identify affected use cases and practical next steps; retain material limitations and supported competitor advantages.
- **Worst-Case Ceilings as Expectations:** Flag timeout ceilings and edge-case limits stated without typical speed/quality. Lead with measured typical results, including p50/p95 turnaround and workload/test context where applicable; put hard safety ceilings second in parentheses or technical references. If typical measurements are unavailable, request evidence instead of inventing numbers.
- **Stale Examples & Benchmarks:** Flag public visuals showing resolved artifacts, comparison pages conceding obsolete limitations, and capability caveats that conflict with the current live product. Verify behavior and benchmark methodology before refreshing proof.
- **Invisible Trust / Privacy Guarantees:** Check whether implemented zero-retention flags, zero-training policies, stateless API modes, local execution, and security docs are visible to crawlers and buyers. State verified scope, defaults, and opt-in conditions so assurances do not exceed the actual policy or behavior.
- **SSR Crawler Image Gaps:** Inspect raw HTML for interactive demos and visual comparisons whose `<img>` tags lack a non-empty static `src` or descriptive `alt`. Provide crawlable representative images and captions so proof remains understandable before client hydration.

Record exact source files/URLs and current text or markup. When an AI response cites a limitation, trace it to first-party copy or third-party evidence; mark unattributed claims as unverified. Prioritize confirmed self-inflicted quote leaks while keeping true product gaps and missing independent proof distinct.

---

## Scoring Scale (Per Pillar)

- **Strong (4/4):** Clear, verified, zero scent/destination contradictions, strong proof placement.
- **Solid with Gaps (3/4):** Core works well, 1–2 specific friction points or missed continuation links.
- **Leaky (2/4):** Ambiguous labels, vague limits, missing proof at doubt peaks, or dead-end sections causing hesitation.
- **Broken (1/4):** Misleading CTA destinations, broken links/loops, contradictions across pages, or severe cognitive clutter.
