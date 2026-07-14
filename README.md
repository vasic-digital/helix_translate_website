# HelixTranslate Website

**Revision:** 1
**Last modified:** 2026-07-14T17:46:55Z
**Status:** design-first foundation (no Angular app scaffolded yet)
**License:** Apache-2.0 (see [`LICENSE`](./LICENSE))

Marketing + documentation website for **HelixTranslate** — a high-performance,
enterprise-grade **universal ebook translation toolkit** supporting any ebook
format and any language pair.

> **Honesty note (anti-bluff).** This repository is a **design-first
> foundation**. It contains the scope, design plan, wireframes, and the
> follow-on build/deploy/test plan — **not** a built or deployed site. No
> Angular application has been scaffolded, nothing has been compiled, and
> nothing has been deployed. Every follow-on step is enumerated in
> [`docs/PLAN.md`](./docs/PLAN.md). Do not read anything here as a claim that
> the website exists, builds, or is live.

---

## What this website is (and will be)

A single **long-scroll marketing home** (sections S0–S8) that tells the
HelixTranslate story to two audiences — decision-makers who want the "why", and
power users / developers who want the "how". **No pricing or tiers anywhere** —
a single "Contact sales" call to action.

The site is planned to be built to the **proven pattern already shipped in
`HelixDevelopment/helix_ota_website`** (the Helix OTA marketing site). That
pattern — followed here without deviation — is:

| Aspect | Choice |
|---|---|
| Framework | **Angular 22** with **SSR + prerender (SSG)** |
| Styling | **Tailwind CSS v4** wired to the shared **OpenDesign `design_system`** tokens |
| Design system | [`vasic-digital/design_system`](https://github.com/vasic-digital/design_system) (Apache-2.0), default **Helix-green** brand; Angular adapters `ThemeService` / `I18nService` / `ThemeToggle` / `LanguagePicker`; light + dark first-class; i18n |
| Layout | one long-scroll home, sections **S0 hero → S1 simple story → S2 the problem → S3 how it works → S4 why it's a game-changer → S5 full feature showcase → S6 architecture → S7 for power users → S8 contact** |
| Footer | "Made with ♥ by Helix Development team" |
| Deploy target | **Firebase Hosting** (`firebase.json` + `.firebaserc`) |

## The product being marketed (real, shipped capabilities)

HelixTranslate — canonical repo `HelixDevelopment/HelixTranslate` (public), Go,
module `digital.vasic.translator`, **v2.3.0**:

- **Formats (structure-preserving):** FB2, EPUB, TXT, HTML, PDF, DOCX (Markdown
  is a first-class input too).
- **Translation engines (pluggable LLMs):** OpenAI, Anthropic, Zhipu, DeepSeek,
  Qwen, Gemini, Ollama, LlamaCpp.
- **REST API with HTTP/3** + real-time **WebSocket** progress events.
- **SSH-based distributed worker** system for parallel / large-book translation.

Anything not on that list is marked **ROADMAP** in the docs — see
[`docs/SCOPE.md`](./docs/SCOPE.md) for the evidence-grounded scope and the
open operator-clarification flags.

## How the design system is consumed

The OpenDesign `design_system` is consumed as a **dependency, never copied**
(per the decoupling / reuse discipline). It is declared in
[`helix-deps.yaml`](./helix-deps.yaml). During the BUILD epoch it is planned to
be wired as a git submodule / npm dependency and its design tokens (color
palette light + dark, typography, spacing, component tokens) drive all styling
via Tailwind v4 — no ad-hoc one-off CSS. See [`docs/DESIGN.md`](./docs/DESIGN.md).

## Documentation set

| Document | Purpose |
|---|---|
| [`docs/SCOPE.md`](./docs/SCOPE.md) | Determined content scope (real vs roadmap features) + evidence + operator-clarification flags |
| [`docs/DESIGN.md`](./docs/DESIGN.md) | OpenDesign design plan, light/dark + i18n mechanisms, responsive breakpoint × engine matrix, SEO plan, host-rendered visual-proof plan |
| [`docs/WIREFRAMES.md`](./docs/WIREFRAMES.md) | Section-by-section S0–S8 wireframe + copy deck grounded in the real features |
| [`docs/PLAN.md`](./docs/PLAN.md) | Tracked follow-on plan: BUILD, FIREBASE, DOCS, TEST, DISTRIBUTION epics |

## Planned commands (NOT yet available — the app is not scaffolded)

These mirror the OTA site's `pnpm`-based scripts and will exist only **after**
the BUILD epoch in [`docs/PLAN.md`](./docs/PLAN.md) lands the Angular scaffold.
Running them today does nothing — there is no `package.json` yet.

```bash
# PLANNED — not runnable in this foundation commit
pnpm install                # install deps (Angular 22, Tailwind v4, design_system)
pnpm run dev                # local dev server
pnpm run build              # SSR + prerender (SSG) production build
pnpm run test               # unit + Playwright/host-rendered visual proof
pnpm run lint               # lint / typecheck
firebase deploy             # deploy the prerendered site to Firebase Hosting
```

## Acceptance bar

The website must satisfy — and **prove with captured host-rendered pixels** —
full responsiveness across the browser-engine × breakpoint matrix, complete SEO
optimization, uniquely OpenDesign-authored layouts, and bleeding-edge
enterprise visual quality in both light and dark themes. The proof plan lives in
[`docs/DESIGN.md`](./docs/DESIGN.md) (§ Visual-proof plan). Nothing is
considered done until those captured proofs exist.

## Repository

- GitHub: <https://github.com/vasic-digital/helix_translate_website>
- GitLab: <https://gitlab.com/vasic-digital/helix_translate_website>

## Open operator-clarification flags

See [`docs/SCOPE.md`](./docs/SCOPE.md) § Operator-clarification flags. In brief:
(a) org placement (public + `vasic-digital` vs consolidating under
`HelixDevelopment`), (b) custom domain + contact email (both **TBD**),
(c) brand accent (Helix-green default vs a HelixTranslate-specific brand),
(d) the exact roadmap-vs-shipped line for any uncertain feature.

---

Made with ♥ by the Helix Development team.
