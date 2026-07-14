# HelixTranslate Website — Wireframes (S0–S8) + Copy Deck

**Revision:** 1
**Last modified:** 2026-07-14T17:46:55Z
**Status:** design-first foundation
**Grounding:** every capability claim traces to a `C#` row in [`SCOPE.md`](./SCOPE.md) § 2

Single long-scroll marketing home. Structural (ASCII) wireframes + a copy deck.
Copy marked `[ROADMAP]` may only appear with a visible ROADMAP badge; everything
else is grounded in shipped capabilities C1–C6. **No pricing anywhere.**

Legend: `▓` = brand-accent block · `░` = surface/card · `[btn]` = button ·
`{tok}` = design-system token role · `⟨Cn⟩` = grounded capability ref.

---

## S0 — Hero

```
┌───────────────────────────────────────────────────────────────┐
│  [HelixTranslate ▓logo]        Nav· Features Docs [Contact ▶]  │  <- sticky nav, ThemeToggle + LanguagePicker at right
├───────────────────────────────────────────────────────────────┤
│                                                               │
│        {display}  Translate any ebook. Any language.          │
│        {body}     A high-performance, enterprise-grade        │
│                   universal ebook translation toolkit.        │
│                                                               │
│        [ Contact sales ▶ ]     [ Read the docs ]              │
│                                                               │
│        ⟨C1⟩ FB2 · EPUB · PDF · DOCX · HTML · TXT · Markdown    │  <- format ribbon
│                                                               │
│                 ░ ▓ subtle abstract "book → book" visual ░     │
└───────────────────────────────────────────────────────────────┘
```

**Copy deck — hero tagline options** (pick one at BUILD; all grounded in the
canonical positioning + C1/C6):
1. **"Translate any ebook. Any language."** (subhead: "A high-performance,
   enterprise-grade universal ebook translation toolkit.")
2. "Every format. Every language. One translation toolkit."
3. "Your library, in any language — structure intact."

Primary CTA: **Contact sales**. Secondary: **Read the docs**.

---

## S1 — The simple story (one plain-language paragraph)

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  What HelixTranslate does                           │
│  {body}  You have a book in one language. You want it in       │
│          another — with its chapters, formatting, and layout   │
│          intact. HelixTranslate reads your ebook in whatever   │
│          format it's in, translates it with the AI engine you  │
│          choose, and gives it back in the format you want.     │
└───────────────────────────────────────────────────────────────┘
```

No jargon. Sets up the problem (S2) and the how (S3). Grounded in C1 + C2 + C6.

---

## S2 — The problem

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  Why translating ebooks is hard                     │
│  ┌──────────░──────────┐ ┌──────────░──────────┐               │
│  │ Formats fight you   │ │ Layout gets lost    │               │
│  │ FB2 ≠ EPUB ≠ PDF ≠  │ │ Naive tools flatten │               │
│  │ DOCX. Each breaks   │ │ chapters, styles,   │               │
│  │ differently.        │ │ and structure.      │               │
│  └─────────────────────┘ └─────────────────────┘               │
│  ┌──────────░──────────┐ ┌──────────░──────────┐               │
│  │ One engine ≠ enough │ │ Big books = slow    │               │
│  │ Different models    │ │ A whole novel is a  │               │
│  │ suit different jobs.│ │ lot to translate.   │               │
│  └─────────────────────┘ └─────────────────────┘               │
└───────────────────────────────────────────────────────────────┘
```

Four pain cards. Each is answered by a shipped capability in S3/S5
(C1 formats, C1 structure-preserving, C2 engines, C5 distributed workers).

---

## S3 — How it works

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  How it works — three steps                         │
│                                                               │
│   ①  Bring your ebook          ②  Pick your engine            │
│      ⟨C1⟩ FB2/EPUB/PDF/           ⟨C2⟩ OpenAI · Anthropic ·    │
│      DOCX/HTML/TXT/MD             Gemini · DeepSeek · Qwen ·   │
│                                   Zhipu · Ollama · LlamaCpp   │
│                                                               │
│   ③  Get it back — same structure, new language               │
│      ⟨C1 structure-preserving⟩ ⟨C6 any language pair⟩         │
│                                                               │
│      (live progress as it runs → ⟨C4 WebSocket⟩)             │
└───────────────────────────────────────────────────────────────┘
```

Three-step horizontal flow (stacks vertically on phone). Grounded C1/C2/C4/C6.

---

## S4 — Why it's a game-changer

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  Why it's different                                 │
│  ▓ Universal by design ⟨C1,C6⟩   any format, any language pair │
│  ▓ Model-agnostic ⟨C2⟩           8 engines, local or cloud     │
│  ▓ Built to scale ⟨C5⟩           distributed workers over SSH  │
│  ▓ Developer-first ⟨C3,C4⟩       HTTP/3 REST + WebSocket        │
│  ▓ Structure-preserving ⟨C1⟩     chapters & formatting intact  │
└───────────────────────────────────────────────────────────────┘
```

Five differentiator rows, each tied to a grounded capability. Bold, benefit-led.

---

## S5 — Full feature showcase

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  Everything it does                                 │
│                                                               │
│  ── Formats ⟨C1⟩ ─────────────────────────────────────────    │
│  [FB2] [EPUB] [TXT] [HTML] [PDF] [DOCX] [Markdown*]           │  <- format grid, *first-class input
│  structure-preserving, in and out                             │
│                                                               │
│  ── Translation engines ⟨C2⟩ ─────────────────────────────    │
│  [OpenAI] [Anthropic] [Zhipu] [DeepSeek]                      │  <- engine grid (logos/wordmarks)
│  [Qwen] [Gemini] [Ollama] [LlamaCpp]                         │     local (Ollama/LlamaCpp) + cloud
│                                                               │
│  ── Interfaces ⟨C3,C4⟩ ───────────────────────────────────    │
│  ░ REST API over HTTP/3   ░ Real-time WebSocket progress      │
│                                                               │
│  ── Scale ⟨C5⟩ ───────────────────────────────────────────    │
│  ░ SSH-based distributed workers for large books & parallelism │
└───────────────────────────────────────────────────────────────┘
```

The dense "everything" section for evaluators. Every tile maps to C1–C5.
The **format grid** (C1) and the **multi-engine grid** (C2) are the two hero
sub-components here.

---

## S6 — Architecture

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  Under the hood                                     │
│                                                               │
│   ┌ Client ┐   HTTP/3 REST ⟨C3⟩    ┌ HelixTranslate core ┐    │
│   │ CLI /  │ ───────────────────▶ │ (Go, digital.vasic.   │    │
│   │ app /  │ ◀─── WebSocket  ⟨C4⟩  │  translator, v2.3.0)  │    │
│   │ script │      progress        └──────────┬───────────┘    │
│   └────────┘                                  │                │
│                                     parse ⟨C1⟩│ translate ⟨C2⟩ │
│                                  ┌────────────┴────────────┐   │
│                                  │  Distributed workers    │   │
│                                  │  over SSH  ⟨C5⟩          │   │
│                                  │  ▢ worker  ▢ worker ...  │   │
│                                  └─────────────────────────┘   │
│                                                               │
│  (diagram scrolls horizontally inside its own container on     │
│   narrow viewports — never overflows the page body)            │
└───────────────────────────────────────────────────────────────┘
```

**Diagram description for the designer/dev:** a request path from a client
(CLI / app / script) into the Go core over **HTTP/3 REST (C3)**, with a
**WebSocket (C4)** back-channel streaming progress; the core **parses (C1)** the
source ebook, dispatches **translation (C2)** to the chosen engine, and fans
out to **SSH-based distributed workers (C5)** for large/parallel jobs, then
re-assembles into the target format preserving structure. Rendered with
design-system tokens; horizontally scrollable in its own `overflow-x:auto`
container on small screens.

---

## S7 — For power users / developers

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  For power users & developers                       │
│  {body} Drive HelixTranslate from your own code.               │
│                                                               │
│  ┌ REST over HTTP/3 ⟨C3⟩ ───────────────────────────────┐     │
│  │  (illustrative request/response snippet — exact API   │     │
│  │   shape sourced from HelixTranslate docs at BUILD)    │     │
│  └───────────────────────────────────────────────────────┘     │
│                                                               │
│  ░ Live progress via WebSocket ⟨C4⟩                            │
│  ░ Scale out with SSH distributed workers ⟨C5⟩                 │
│  ░ Pick local (Ollama/LlamaCpp) or cloud engines ⟨C2⟩          │
│                                                               │
│  [ Read the API docs ]   [ View on GitHub ]                   │
└───────────────────────────────────────────────────────────────┘
```

> **Anti-bluff note for BUILD:** any code snippet shown here MUST be taken from
> the real HelixTranslate API docs (per SCOPE flag (d)), not invented. Until
> verified, the snippet is a placeholder labelled as illustrative.

Links: **Read the API docs**, **View on GitHub**
(`https://github.com/HelixDevelopment/HelixTranslate`).

---

## S8 — Contact

```
┌───────────────────────────────────────────────────────────────┐
│  {heading}  Talk to us                                         │
│  {body}  Bringing a library to a new language? Let's talk.     │
│                                                               │
│   ┌ Contact form OR mailto ────────────────────────────┐      │
│   │  name · email · message      [ Contact sales ▶ ]    │      │
│   └─────────────────────────────────────────────────────┘      │
│   Email: contact@TBD   (⚠ operator-clarification flag (b))    │
├───────────────────────────────────────────────────────────────┤
│  Footer:  Made with ♥ by the Helix Development team            │
│           GitHub · Docs · (no pricing links)                  │
└───────────────────────────────────────────────────────────────┘
```

Single **Contact sales** CTA (the only conversion path — no pricing). Contact
email is **`contact@TBD`** pending operator-clarification flag (b); the OTA
site's `contact@hxota.com` is **not** reused. Footer tagline is fixed:
**"Made with ♥ by the Helix Development team."**

---

## Copy deck — reusable strings (grounded)

| Key | String | Ref |
|---|---|---|
| `hero.title` | Translate any ebook. Any language. | C1,C6 |
| `hero.sub` | A high-performance, enterprise-grade universal ebook translation toolkit. | positioning |
| `formats.list` | FB2, EPUB, TXT, HTML, PDF, DOCX, Markdown | C1 |
| `engines.list` | OpenAI, Anthropic, Zhipu, DeepSeek, Qwen, Gemini, Ollama, LlamaCpp | C2 |
| `api.line` | REST API over HTTP/3, with real-time WebSocket progress events. | C3,C4 |
| `scale.line` | SSH-based distributed workers for parallel, large-book translation. | C5 |
| `cta.primary` | Contact sales | — |
| `footer.tagline` | Made with ♥ by the Helix Development team | — |

Any capability NOT in this deck / not carrying a `Cn` ref must be treated as
`[ROADMAP]` and badged, per [`SCOPE.md`](./SCOPE.md) § 3.
