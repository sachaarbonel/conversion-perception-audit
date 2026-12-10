# conversion-perception-audit

An open-source [Agent Skill](https://agentskills.io) for running a full-stack **Conversion, Information Scent, and AI Perception (GEO) Audit** on any SaaS, developer tool, consumer app, or content-led product.

Instead of giving generic copywriting opinions, the skill grounds every finding in your **real codebase/live routes** and pairs a **6-pillar behavioral conversion rubric** with a **10-prompt live AI Overview / LLM buyer-perception battery**.

## What It Audits

### 1. Ground-Truth Site & AI Crawler Inventory (Phase 1)
- Maps header navigation, footer links, `#anchor` targets, and real CTA destinations (catching label-to-destination lies, duplicate `Sign in` / `Sign up` routes, signed-in signup loops, and cross-page contradictions).
- Checks `robots.txt`, `sitemap.xml`, `llms.txt`, and live HTTP access for AI search crawlers (`OAI-SearchBot`, `PerplexityBot`, `Claude-SearchBot`, `GPTBot`, `Google-Extended`, `Googlebot`).
- Audits AI snippet hygiene across first-party copy, docs, OpenAPI descriptions, benchmarks, and SSR images: self-sabotaging disclaimers, worst-case framing, stale proof, and hidden trust/privacy capabilities.

### 2. 6-Pillar On-Page Behavioral Rubric (Phase 2)
Evaluates your live pages and codebase against [references/conversion-rubric.md](./references/conversion-rubric.md):
1. **Information Scent** — nav clarity, CTA destination honesty, footer intent, zero dead-end interactive modules.
2. **Message Match (Congruence)** — inbound promise vs. above-the-fold reality and returning-user handling.
3. **Cognitive Fluency** — sentence economy, plain language over internal jargon, scannable question-framed headings, literal utility framing.
4. **Ethical Loss Aversion & Risk Reversal** — honest cost of inaction paired with explicit risk removal and zero dark patterns.
5. **Choice Architecture & Friction Reduction** — Hick's Law discipline, one primary CTA per viewport, calm pricing architecture, minimal first-step ask.
6. **Contextual & Quantified Social Proof** — concrete proof placed at hesitation peaks instead of stranded at the bottom.

### 3. 10-Prompt AI Perception & GEO Competitive Battery (Phase 3)
Instantiates [references/ai-perception-prompts.md](./references/ai-perception-prompts.md) for your product's ICP, pricing, and 3 competitor clusters:
- **Prompts 1–3:** Unbranded category discovery (do AI search engines surface you organically?).
- **Prompt 4:** Simulated skeptical ICP site & signup audit.
- **Prompts 5–7:** Head-to-head competitive bake-offs across 3 competitor clusters.
- **Prompt 8:** Devil's-advocate objection stress-test (*"Why NOT buy this?"*).
- **Prompt 9:** Pricing & value-anchor perception.
- **Prompt 10:** Third-party citation & source independence gap audit.

### 4. Prioritized Fix Backlog (Phase 4)
Cross-references what humans experience on-page with what AIs perceive and cite using [references/report-template.md](./references/report-template.md), producing an executive scorecard and a **P0 / P1 / P2** backlog mapped to exact files, URLs, and off-site citation targets.

Includes an own-site quote audit tracing AI-cited limitations to their sources, prioritizing self-inflicted copy leaks separately from true product gaps and off-site authority gaps.

## Install

### Using the Skills CLI
```bash
npx skills add sachaarbonel/conversion-perception-audit
```

### Manual Install

**Antigravity / Gemini CLI**
```bash
git clone https://github.com/sachaarbonel/conversion-perception-audit.git \
  ~/.gemini/skills/conversion-perception-audit
```

**Claude Code**
```bash
git clone https://github.com/sachaarbonel/conversion-perception-audit.git \
  ~/.claude/skills/conversion-perception-audit
```

**Codex**
```bash
git clone https://github.com/sachaarbonel/conversion-perception-audit.git \
  ~/.codex/skills/conversion-perception-audit
```

## Example Usage

Once installed, prompt your coding agent inside your product repository:

> Run a full `conversion-perception-audit` on `https://example.com` and this repo. Our ICP is indie SaaS founders migrating off legacy tools, our pricing is Free / $19 / $49, and our main competitor clusters are [Cluster A], [Cluster B], and [Cluster C]. Produce the scorecard, raw AI perception evidence, and P0/P1/P2 fix backlog.

## Repository Structure

```text
conversion-perception-audit/
├── SKILL.md                             # Main 4-phase workflow and execution rules
├── references/
│   ├── conversion-rubric.md             # 6-pillar behavioral conversion checklist + scoring scale
│   ├── ai-perception-prompts.md         # 10-prompt GEO & competitive bake-off battery
│   └── report-template.md               # Executive scorecard & P0/P1/P2 report structure
├── README.md
└── LICENSE
```

## Guardrails

- **Grounded in real code and live routes:** audits inspect actual URLs, components, and responses rather than guessing.
- **Zero CAPTCHA or bot-gate bypassing:** never attempts to solve or bypass CAPTCHAs, Turnstile, or login walls; uses built-in web search or connected SERP/AI-visibility tools by default.
- **Zero dark patterns:** explicitly flags fake urgency, hidden charges, and misleading CTA labels.

## License

MIT © [Sacha Arbonel](https://github.com/sachaarbonel)
