# HelixTranslate Website — Follow-on Plan (tracker seed)

**Revision:** 1
**Last modified:** 2026-07-14T17:46:55Z
**Status:** design-first foundation — plan authored, nothing implemented

This is the tracked follow-on plan for turning this design-first foundation into
a shipped, deployed website. It is this repo's tracker seed: five epochs, each
with numbered checkbox items. Nothing below is done yet — every box is
unchecked. Items are ordered roughly by dependency.

Cross-references: [`SCOPE.md`](./SCOPE.md) (what to say),
[`DESIGN.md`](./DESIGN.md) (how it looks/proves), [`WIREFRAMES.md`](./WIREFRAMES.md)
(section layout + copy).

---

## Epoch A — BUILD (Angular 22 + Tailwind v4 + design_system)

- [ ] A1. Scaffold Angular 22 app with SSR + prerender (SSG) enabled, mirroring
      `HelixDevelopment/helix_ota_website` project structure.
- [ ] A2. Add `pnpm` workspace + scripts (`dev`, `build`, `test`, `lint`) matching
      the OTA site's script names.
- [ ] A3. Wire **Tailwind v4** and map its theme to the design_system tokens
      (CSS custom properties) — no ad-hoc colour/type/spacing.
- [ ] A4. Add `design_system` as a git submodule / npm dependency per
      [`../helix-deps.yaml`](../helix-deps.yaml) (consumed by reference, never
      copied); run `install_upstreams` if applicable.
- [ ] A5. Integrate the design_system Angular adapters: `ThemeService`,
      `I18nService`, `ThemeToggle`, `LanguagePicker`.
- [ ] A6. Implement the sticky nav + footer shell (footer tagline fixed:
      "Made with ♥ by the Helix Development team").
- [ ] A7. Build sections **S0–S8** per [`WIREFRAMES.md`](./WIREFRAMES.md), copy
      from the grounded copy deck only (no invented capability text).
- [ ] A8. Implement light + dark for every component (first-class, both themes).
- [ ] A9. Externalise all strings through `I18nService` (i18n-ready from day one).
- [ ] A10. Configure prerender route list; verify real HTML is emitted (SSG).
- [ ] A11. Resolve the format grid (C1) + multi-engine grid (C2) as reusable
      components.
- [ ] A12. Add the architecture diagram (S6) as a token-styled, horizontally
      scrollable component (own `overflow-x` container, no body overflow).

## Epoch B — FIREBASE (Hosting + deploy)

- [ ] B1. Create the Firebase Hosting project (project id TBD — operator).
- [ ] B2. Add `firebase.json` (public dir = prerendered output, SPA/SSG rewrites,
      caching headers) and `.firebaserc` (default project).
- [ ] B3. Wire the prerender/SSR output into the Firebase deploy artifact.
- [ ] B4. First deploy to the default `*.web.app` URL; verify served HTML.
- [ ] B5. (Gated on flag (b)) Configure the custom domain once decided.

## Epoch C — DOCS (site content + this docs set in sync)

- [ ] C1. **Cross-check SCOPE § 2 vs § 3 against `HelixDevelopment/HelixTranslate`
      @ v2.3.0** (operator-clarification flag (d)); update SCOPE if the shipped
      set differs. Blocks publishing capability copy as final.
- [ ] C2. Source the real API request/response shape for the S7 snippet from the
      HelixTranslate docs (replace the illustrative placeholder). Verify against
      latest official docs before publishing.
- [ ] C3. Finalise hero tagline (choose 1 of the 3 options) + all S0–S8 copy.
- [ ] C4. Keep `README` + `docs/*` in sync as the site evolves (revision headers
      bumped on every change).
- [ ] C5. (If adopted for this repo) add a docs/exports pipeline (md → html/pdf)
      consistent with the wider project's doc-export discipline.

## Epoch D — TEST (host-rendered visual proof + SEO + a11y)

- [ ] D1. Stand up Playwright (or equivalent) host-rendered screenshot harness
      for the full **{light,dark} × {5 breakpoints} × {Chromium,Firefox,WebKit}**
      matrix from [`DESIGN.md`](./DESIGN.md) § 5.1/§ 6.
- [ ] D2. Implement the layout oracle (OCR/DOM/contrast): no overlap /
      label-over-label / clipping / off-screen / collapsed-or-giant widget;
      WCAG-AA contrast on text.
- [ ] D3. Add golden-image diffing (approve goldens; regressions fail).
- [ ] D4. Lighthouse SEO audit + structured-data (JSON-LD) validation +
      presence checks (title/meta/OG/Twitter/canonical/sitemap/robots); set +
      enforce the score floor (target SEO ≥ 95).
- [ ] D5. Core Web Vitals budget check (LCP/CLS/INP).
- [ ] D6. OpenDesign-token-provenance check (uniqueness: every layout resolves to
      design_system tokens; no generic off-the-shelf template).
- [ ] D7. Unit tests for the reusable components (format grid, engine grid, nav,
      theme toggle, language picker).
- [ ] D8. Curate + commit the release-prep visual-proof evidence (raw artifacts
      stay gitignored under `visual-proof/`).

## Epoch E — DISTRIBUTION

- [ ] E1. Resolve operator-clarification flag (a): confirm org placement (public +
      `vasic-digital` vs consolidate under `HelixDevelopment`; public/private).
- [ ] E2. Resolve flag (b): custom domain + contact email; update S8 + Firebase.
- [ ] E3. Resolve flag (c): brand accent (Helix-green vs HelixTranslate-specific).
- [ ] E4. Custom domain DNS + Firebase domain verification (TBD).
- [ ] E5. Announcement / launch checklist (out of scope for this foundation).

---

## Blocking operator-clarification flags (mirror of SCOPE § 6)

| Flag | Question | Blocks |
|---|---|---|
| (a) | Public + `vasic-digital` vs consolidate under `HelixDevelopment`? Public/private? | E1 |
| (b) | Custom domain + contact email (both TBD) | B5, E2, E4, S8 final copy |
| (c) | Brand accent: Helix-green default vs HelixTranslate-specific | A3/A8 final theming, E3 |
| (d) | Confirm shipped-vs-roadmap split vs live repo @ v2.3.0 | C1 (publishing capability copy) |
