# HelixTranslate Website — Content Scope

**Revision:** 1
**Last modified:** 2026-07-14T17:46:55Z
**Status:** design-first foundation
**Authority:** operator kickoff brief (2026-07-14)

This document pins down **exactly what the website is allowed to claim** about
HelixTranslate. It is the anti-bluff boundary for the marketing copy: every
capability the site states as shipped MUST appear in the "Shipped" table below;
anything else is **ROADMAP** and must be visually/textually marked as such (or
omitted). No feature may be invented.

---

## 1. Product identity (grounded)

- **Name:** HelixTranslate
- **Canonical repo:** `HelixDevelopment/HelixTranslate` (public)
- **Language / module:** Go, module `digital.vasic.translator`
- **Version referenced:** **v2.3.0**
- **One-line positioning (from the source):** "a high-performance,
  enterprise-grade **universal ebook translation toolkit** supporting any ebook
  format and any language pair."

> Evidence basis: the capabilities below are the operator-supplied,
> evidence-grounded feature set from the kickoff brief describing the canonical
> `HelixDevelopment/HelixTranslate` repository. This foundation does **not**
> re-verify them against the live repo tree; the DOCS epoch in
> [`PLAN.md`](./PLAN.md) includes a cross-check task before any marketing copy
> ships (see § Operator-clarification flag (d)).

## 2. Shipped capabilities — SAFE to present as real

| # | Capability | Detail |
|---|---|---|
| C1 | **Universal ebook formats** (structure-preserving) | Input/output: **FB2, EPUB, TXT, HTML, PDF, DOCX**. **Markdown** is a first-class input. |
| C2 | **Multiple LLM translation engines** (pluggable) | **OpenAI, Anthropic, Zhipu, DeepSeek, Qwen, Gemini, Ollama, LlamaCpp**. |
| C3 | **REST API with HTTP/3** | Programmatic translation over a modern HTTP/3 REST surface. |
| C4 | **Real-time WebSocket progress events** | Live progress streaming during a translation job. |
| C5 | **SSH-based distributed worker system** | Parallel / large-book translation across workers over SSH. |
| C6 | **Any language pair** | Positioning claim ("any ebook format and any language pair"). |

These six are the **only** capabilities the marketing copy may present as
shipped. The WIREFRAMES copy deck ([`WIREFRAMES.md`](./WIREFRAMES.md)) draws
exclusively from this table.

## 3. ROADMAP / unverified — MUST be marked ROADMAP or omitted

The following are **NOT** on the shipped list and MUST NOT be presented as
shipped. If the site wants to gesture at them, they carry an explicit `ROADMAP`
badge; otherwise they are omitted:

- Any hosted / SaaS / cloud-managed offering (the source is a toolkit/library +
  API server, not a described hosted product).
- Any GUI / desktop / mobile app, browser extension, or web dashboard.
- Any specific translation-quality benchmark, BLEU/quality score, or
  accuracy guarantee (no such number is in the grounded set).
- Named integrations beyond the C2 engine list (no CMS, e-commerce, or
  store-publishing integrations are grounded).
- Team/collaboration, user accounts, or billing features.
- Specific throughput / latency / "books per hour" numbers (none grounded).

If any of these is in fact shipped, it moves to the § 2 table only after the
DOCS-epoch cross-check confirms it — never on assumption.

## 4. Non-goals of the website itself

- **No pricing, no tiers, no plan comparison** anywhere on the site. A single
  **"Contact sales"** CTA is the only conversion path.
- No login / app surface — this is a marketing + docs site only.
- No analytics/tracking decision is made in this foundation (deferred to the
  BUILD/DISTRIBUTION epochs; if added it must respect the SEO/consent plan in
  [`DESIGN.md`](./DESIGN.md)).

## 5. Audiences

1. **Decision-makers** (S0–S4): what HelixTranslate is, the problem it solves,
   why it's a game-changer — plain language, no jargon.
2. **Power users / developers** (S5–S7): the format grid, the multi-engine
   showcase, the HTTP/3 + WebSocket + distributed-worker architecture, and the
   API/power-user section.

---

## 6. Operator-clarification flags (OPEN — need operator decision)

> These are recorded here per the kickoff brief and returned to the operator.
> None blocks the design-first foundation; each blocks a specific later epoch.

- **(a) Organisation placement.** The repo was created **public under
  `vasic-digital`** per operator instruction. The precedent site
  `HelixDevelopment/helix_ota_website` lives under **`HelixDevelopment`** and is
  **private**. **Decision needed:** confirm public + `vasic-digital` is intended
  vs. consolidating this site under `HelixDevelopment` (and public vs private).
  *Blocks:* nothing yet; affects DISTRIBUTION + any private-visibility choice.
- **(b) Custom domain + contact email.** Both are **TBD**. Placeholders used
  in the docs: custom domain **TBD**, contact **`contact@TBD`**. The OTA site
  uses `contact@hxota.com` — that is **not** reused here; HelixTranslate needs
  its own contact email + domain. *Blocks:* the S8 contact section final copy +
  the FIREBASE custom-domain task.
- **(c) Brand accent.** Default is **Helix-green** (design_system default).
  **Decision needed:** keep Helix-green, or define a HelixTranslate-specific
  brand accent (and supply the token values). *Blocks:* final theming in DESIGN.
- **(d) Roadmap-vs-shipped line.** The § 2 shipped list is taken from the
  operator's evidence-grounded brief, not re-derived from the live repo tree in
  this foundation. **Decision needed / task:** confirm the § 2 vs § 3 split
  against `HelixDevelopment/HelixTranslate` @ v2.3.0 before marketing copy
  ships. *Blocks:* publishing any capability copy as final.
