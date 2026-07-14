# HelixTranslate Website — OpenDesign Design Plan

**Revision:** 1
**Last modified:** 2026-07-14T17:46:55Z
**Status:** design-first foundation
**Reference pattern:** `HelixDevelopment/helix_ota_website` (followed, not deviated from)

This is the design plan for the HelixTranslate marketing site. It describes how
the site consumes the shared **OpenDesign `design_system`**, how light/dark and
i18n work, the typography/spacing system, and the acceptance-proof plan
(responsiveness, SEO, host-rendered visual proof). **No code is produced here** —
this is the plan the BUILD epoch ([`PLAN.md`](./PLAN.md)) implements.

---

## 1. Design-system consumption (OpenDesign)

The site is styled **entirely from the `design_system` tokens** — no ad-hoc,
one-off CSS for colour, type, or spacing. `design_system`
(`git@github.com:vasic-digital/design_system.git`, Apache-2.0) is declared in
[`../helix-deps.yaml`](../helix-deps.yaml) and consumed **by reference**
(submodule / npm), never copied.

- **Brand default:** **Helix-green** (the design_system default). The brand
  accent is **operator-selectable** — see operator-clarification flag (c) in
  [`SCOPE.md`](./SCOPE.md). If a HelixTranslate-specific accent is chosen, it is
  supplied as token overrides, not hand-written hex in components.
- **Angular adapters used (from design_system):** `ThemeService`,
  `I18nService`, `ThemeToggle`, `LanguagePicker`.
- **Tailwind v4 wiring:** Tailwind v4's theme is mapped to the design_system
  tokens (CSS custom properties) so utility classes resolve to token values.
  Missing patterns are contributed **upstream** to design_system rather than
  forked locally.

## 2. Light + dark themes (first-class)

- Both themes are first-class and shipped together for **every** component —
  never a light-only or dark-only surface.
- Theme is driven by `ThemeService` + `ThemeToggle`; colour comes from the
  light/dark token sets, never from per-component hardcoded values.
- Acceptance requires host-rendered pixel proof in **both** themes (see § 6).

## 3. Internationalisation (i18n)

- Copy is authored through `I18nService` with a `LanguagePicker`, consistent
  with the OTA pattern (a translation product marketing its own multilingual
  reach should itself be multilingual-ready).
- Default locale: English. Additional locales are a DOCS/BUILD task, not a
  foundation deliverable. String externalisation is planned from the first
  component so late-stage i18n retrofits are avoided.

## 4. Typography + spacing

- **Typography scale** comes from design_system type tokens (display / heading
  / body / mono roles). Long-form power-user/API copy uses the body + mono roles;
  hero uses the display role.
- **Spacing** uses the design_system spacing scale (consistent vertical rhythm
  between the S0–S8 sections; generous section padding for the long-scroll
  feel). No magic-number margins.
- **Elements must never overlap or overlay their labels** — enforced by the
  visual-proof oracle (§ 6) not by eyeballing.

## 5. Responsiveness + SEO plan (acceptance bar)

The acceptance bar is: **fully responsive + completely SEO-optimized + uniquely
OpenDesign-authored + bleeding-edge enterprise visual quality, each PROVEN with
captured host-rendered pixels.**

### 5.1 Responsive breakpoint × engine matrix (to be proven)

Every section (S0–S8) must render correctly — no overflow, clipping, overlap,
off-screen or unusable control — across the full matrix:

| | Chromium | Firefox | WebKit |
|---|---|---|---|
| **Large display** (≥1920) | ✔ prove | ✔ prove | ✔ prove |
| **Desktop** (1280–1919) | ✔ prove | ✔ prove | ✔ prove |
| **Laptop** (1024–1279) | ✔ prove | ✔ prove | ✔ prove |
| **Tablet** (768–1023, portrait + landscape) | ✔ prove | ✔ prove | ✔ prove |
| **Phone** (360–767, portrait + landscape) | ✔ prove | ✔ prove | ✔ prove |

Relative units, flex/grid, `max-width:100%` media, and no horizontal body
scroll (wide content — the architecture diagram, code blocks — scrolls inside
its own container). "✔ prove" = a captured host-rendered screenshot passing the
layout oracle (§ 6), not a manual claim.

### 5.2 SEO plan (complete optimization — to be proven)

- **Semantic HTML** + correct document outline (one `<h1>`, ordered headings).
- **Per-page unique `<title>` + meta description** (a long-scroll home is one
  page; sub-routes if added each get their own).
- **Open Graph + Twitter cards** (title, description, image, url, type).
- **Canonical URLs** on every route.
- **Structured data (schema.org / JSON-LD):** `Organization` +
  `SoftwareApplication` (HelixTranslate) + `WebSite`.
- **`robots.txt` + XML `sitemap.xml`** (generated at build from the prerendered
  route list).
- **Crawlable / indexable markup** — SSR + prerender (SSG) means real HTML is
  served, not a client-only shell.
- **WCAG AA** accessibility (contrast, focus order, alt text, landmark roles).
- **Core Web Vitals** budget (LCP / CLS / INP) — both accessibility and Vitals
  feed ranking.
- **Proof:** an automated audit (Lighthouse SEO + structured-data validation +
  presence checks for meta/OG/canonical/sitemap/robots) meeting a defined score
  floor (target Lighthouse SEO ≥ 95; exact floor set at TEST-epoch calibration).

## 6. Host-rendered visual-proof plan (device-independent)

Per the acceptance bar, correctness of any UI surface is proven by
**device-independent host-rendered pixels**, dual-validated:

1. **Render** the real site (prerendered output served locally, e.g. via
   Playwright driving the built site) to PNGs for every
   **{light, dark} × {large, desktop, laptop, tablet, phone} × {Chromium,
   Firefox, WebKit}** cell of the § 5.1 matrix.
2. **Oracle (i) — golden image diff:** compare against approved goldens
   (regressions fail).
3. **Oracle (ii) — OCR / DOM / contrast:** read rendered text + labels + control
   bounds to assert **no** overlap, label-over-label, clipping, off-screen, or
   collapsed/giant-unbounded widget; assert WCAG-AA contrast on text.
4. **Uniqueness:** OpenDesign-token provenance check (every layout/template
   resolves to design_system tokens, no generic off-the-shelf template).
5. Artifacts are written under a gitignored `visual-proof/` dir; only curated
   evidence is committed at release prep.

Value-equality / property-assertion "the hex is #RRGGBB" tests are **not**
accepted as the proof a UI is correct — they may supplement, never substitute,
the rendered-pixel proof.

## 7. What this foundation deliberately does NOT do

- No Angular scaffold, no `package.json`, no Tailwind config, no components.
- No design_system submodule added yet (declared in `helix-deps.yaml`, wired in
  the BUILD epoch).
- No real colours/fonts committed — those come from the tokens at build time.
- No screenshots captured yet — the visual-proof harness is a TEST-epoch task.

All of the above are enumerated as tracked items in [`PLAN.md`](./PLAN.md).
