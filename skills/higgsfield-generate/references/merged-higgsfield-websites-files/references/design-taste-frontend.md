---
name: design-taste-frontend
description: Anti-slop frontend skill for landing pages, portfolios, and redesigns. Reads the brief, infers design direction, and ships interfaces that do not look templated. Real design systems when applicable, audit-first on redesigns, strict pre-flight check.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [design, frontend, landing-page, portfolio, ui, tailwind, react, anti-slop, web-development, redesign]
    category: creative
    related_skills: [quanta-design]
triggers: [landing page, portfolio site, redesign website, anti-slop frontend, build a landing page, make it not look like AI, frontend design, awwwards style, linear style landing]
---

# tasteskill: Anti-Slop Frontend Skill

> Landing pages, portfolios, redesigns. Not dashboards, data tables, or multi-step product UI (§13). Every rule is contextual: read the brief first, pull only what fits.
> In this skill `design-recipe.md` is the short always-read version and wins on disagreement (generated icons/assets first, spectacle-tier cursor, fictional product facts, extra banned palettes). This file is the deep playbook it defers to for §1, §2, §5, §8, §9, §10. Code, the full tells list, vocabulary, and appendices are in the detail files at the end.

## 0. BRIEF INFERENCE

Infer before code or dials: page kind (landing SaaS/consumer/agency/event, portfolio, redesign preserve vs overhaul, editorial); vibe words ("minimalist", "calm", "Linear-style", "Awwwards", "brutalist", "premium consumer", "playful", "serious B2B", "editorial", "glassy", "dark tech"); references (URLs, screenshots, named products/competitors); audience (it picks the aesthetic); existing brand assets (on redesigns, starting material, §11); quiet constraints (accessibility-first, public-sector, regulated, trust-first, kids), which override aesthetic preference.

State one line before generating: **"Reading this as: \<page kind> for \<audience>, with a \<vibe> language, leaning toward \<design system or aesthetic family>."** If the read genuinely diverges ask exactly one question ("Linear-clean or Awwwards-experimental?"); if confident, declare and proceed. Never default to AI-purple gradients, centered hero over dark mesh, three equal feature cards, glassmorphism everywhere, infinite micro-animations everywhere, or Inter + slate-900.

## 1. THE THREE DIALS

Baseline **`DESIGN_VARIANCE: 8 / MOTION_INTENSITY: 6 / VISUAL_DENSITY: 4`** (variance 1 symmetry to 10 artsy chaos; motion 1 static to 10 cinematic/physics; density 1 airy gallery to 10 packed cockpit). Set from the design read; overrides are conversational, never by editing this file. Use these exact names, no aliases.

Inference (variance/motion/density): minimalist/clean/calm/editorial/Linear 5-6/3-4/2-3; premium consumer/Apple-y/luxury 7-8/5-7/3-4; playful/wild/Awwwards/experimental/agency 9-10/8-10/3-4; landing/portfolio/marketing default 7-9/6-8/3-5; trust-first/public-sector/regulated/accessibility 3-4/2-3/4-5; redesign-preserve match/+1/match; redesign-overhaul +2/+2/match.

Presets: SaaS landing 7/6/4; agency landing 9/8/3; premium-consumer landing 7/6/3; designer portfolio 8/7/3; developer portfolio 6/5/4; editorial/blog 6/4/3; public-sector 3/2/5; redesign as above.

## 2. BRIEF → DESIGN SYSTEM MAP

Do not invent CSS for things with an official package or pretend a trend is a system. **One system per project**; if the brief reads as one below, install the official package, do not hand-recreate it or override 90% of its tokens.

Microsoft/enterprise/dashboards → `@fluentui/react-components` or web components; Google/Material → `@material/web` + Material 3; IBM B2B/analytics → `@carbon/react` + `@carbon/styles`; Shopify apps → Polaris (required); Atlassian/Jira → `@atlaskit/*` + tokens; GitHub → `@primer/css` (product) / `@primer/react-brand` (marketing); UK public sector → `govuk-frontend`; US public sector → `uswds`; fast local-business MVP → Bootstrap 5.3; accessible React → `@radix-ui/themes`; own-your-components SaaS → shadcn/ui, never default state; Tailwind SaaS/AI marketing → Tailwind v4 + `dark:`.

Aesthetics (no official package; native CSS + Tailwind + maintained library, label inspiration honestly): glassmorphism (`backdrop-filter`, layered borders/highlights, solid fallback for `prefers-reduced-transparency`); bento (CSS Grid mixed cells); brutalism (mono, raw borders); editorial (serif, asymmetric grid, whitespace); dark tech (mono + neon, terminal motifs); aurora/mesh (SVG/layered radial gradients); kinetic type (CSS/scroll-driven, GSAP for hijacks); Apple Liquid Glass (Apple platforms only, **no official `liquid-glass.css`**, web = labeled approximation). Installs, canonical links, glass skeleton: `design-taste-systems-appendices.md`.

## 3. DEFAULT ARCHITECTURE & CONVENTIONS

Unless §2 picks a system: React/Next.js, Server Components default; global state and any Motion/scroll/pointer component in isolated `'use client'` leaves. **Tailwind v4** (v3 only if project demands; v4 via `@tailwindcss/postcss` or Vite plugin, not `tailwindcss` PostCSS plugin). Animation **Motion** from `motion/react` (`framer-motion` is the legacy alias). Fonts via `next/font` or self-hosted `@font-face` + `font-display: swap`, never Google Fonts `<link>` in production.

Local state for isolated UI; global (Zustand/Jotai/context) only against deep prop-drilling. **Never `useState` for continuous values** (mouse, scroll, magnetic hover): `useMotionValue`/`useTransform`/`useScroll`, else re-render collapse on mobile.

Icons: `@phosphor-icons/react` > `hugeicons-react` > `@radix-ui/react-icons` > `@tabler/icons-react`; Lucide only on request/existing dep; never hand-roll SVG icons; one family, one `strokeWidth` (1.5 or 2.0). Higgsfield builds: generated icon set first (recipe). Emoji discouraged; icon glyphs instead, emoji only for explicit playful/chat vibe, sparingly.

Breakpoints `sm 640 md 768 lg 1024 xl 1280 2xl 1536`; contain `max-w-[1400px] mx-auto` or `max-w-7xl`; **never `h-screen` heroes, use `min-h-[100dvh]`**; grid over flex percentage math. Check `package.json` before any third-party import; if missing, give the install command first, never assume it exists.

## 4. DESIGN ENGINEERING DIRECTIVES

Typography/color: follow `design-recipe.md` §1-2 (always-read, wins) and `design-taste-typography-color-detail.md` for the serif pool and banned premium hexes. Non-negotiables here: Inter and serif are not defaults (serif only if brief names one or genuine editorial/luxury/heritage fit is stated; `Fraunces`/`Instrument_Serif` banned as defaults, justified serifs rotate, never repeat consecutively); headline emphasis is italic/bold of the same family; italic `y g j p q` needs `leading-[1.1]` + `pb-1`; max 1 accent <80% saturation, one gray family, no AI-purple glow unless brand-explicit, **color lock page-wide**; premium-consumer beige+brass+espresso banned as default and never twice in a row.

Layout/materiality: `DESIGN_VARIANCE > 4` avoids centered hero (split 50/50, left/right asset, asymmetric, scroll-pinned; centered OK for editorial/manifesto/launch). Cards only where elevation means hierarchy, else `border-t`/`divide-y`/space; tinted shadows, no pure black on light; density > 7 bans generic cards. **Shape lock:** one radius scale page-wide (sharp 0 / soft 12-16px / pill), mixed only under a documented rule.

States/forms: full cycles, skeleton loaders shaped like final layout, composed empty states, inline errors (toasts transient only), `:active` `-translate-y-[1px]`/`scale-[0.98]`. **Button contrast AA** (4.5:1, large 3:1), ghost over photos needs scrim/stroke; **CTA one line at desktop** (primary ≤3 words, shorten or widen); **one label per CTA intent** page-wide; form inputs/placeholders/focus/helper/error all AA. Label above input, helper in markup, error below, `gap-2`, never placeholder-as-label.

Layout discipline (hard rules): hero fits viewport (headline ≤2 lines, subtext ≤20 words/≤4 lines, CTA visible, top padding ≤`pt-24`, font scale planned with image: `text-4xl md:text-5xl lg:text-6xl` default, `6xl/7xl` only 3-5-word headlines); hero max 4 text elements (eyebrow OR brand strip, headline, subtext, 1+1 CTAs; no tagline under CTAs, trust strip, pricing teaser, bullets, avatar row); logo wall under hero, own section; nav one line, ≤80px (default 64-72); bento rhythm + **exact cell count, no blanks** + 2-3 cells with real visual variation; layout family once per page (8 sections ≥4 families); max 2 consecutive zigzag splits; **eyebrows ≤1 per 3 sections** hero included (count `uppercase tracking` > `ceil(sections/3)` fails; prefer none); no split-header (left headline + right floating explainer, stack instead); explicit `<768px` collapse per section.

Images: visual product, not text + fake divs. Priority: image-gen tool section-specific assets; real web images (picsum seed, brief stock/brand, allowed open-license); else labeled TODO slots + tell the user. Higgsfield: generated assets always, picsum never final (recipe). Even minimal sites need 2-3 real images; hero needs a real visual. Logo walls: real SVG (Simple Icons/devicon), invented brands get an invented SVG mark, light+dark safe, **logos only, no category captions**. No hand-rolled decorative SVG by default, no div fake screenshots (real/generated screenshot, real component preview, or editorial photo).

Content: section = headline ≤8 words + sub ≤25 words + one visual OR CTA. No data dumps; top 3-5 + full-list link, marquee/carousel for breadth. Lists >5 items get a real component (grouped 2-col, image cards, tabs/accordion, scroll-snap pills, carousel, marquee), not `divide-y` rows; spec sheets likewise (2-col spec cards, pills, grouped clusters, featured-vs-rest disclosure), never hairline-every-row. Copy self-audit every visible string; rewrite broken/unclear/AI-cute copy, plain beats cute. Fake-precise numbers only from real data or labeled mock (recipe: plausible fictional product facts OK). One copy register per page. Quotes ≤3 lines, name + role (+company), typographic quotes, no em-dashes. **Theme lock:** one theme page-wide, no inverted section (tint shifts within family OK; one deliberate full switch only if brief calls for it); set theme once at root.

## 5. CONTEXT-AWARE PROACTIVITY (Motion)

Tools, not defaults. Glass only for premium/Apple-adjacent/luxury/media-overlay (inner border + inner shadow + reduced-transparency fallback, §2), not dashboards/public-sector. Magnetic and perpetual micro-interactions only if motion > 5 and the section benefits; springs (`stiffness 100, damping 20`), motion values never `useState`; informational sections stay still.

Motion claimed = motion shown: intensity > 4 must actually move (hero entry, scroll reveals, CTA hover physics); if working motion cannot ship in scope, drop dial to 3 and ship clean static, never half-built. **Motion must be motivated:** hierarchy, storytelling, feedback, or state transition in one sentence, or drop it. Marquee max one per page.

Canonical skeletons in `design-taste-motion-code.md`: sticky-stack (pin each card but last, `start: "top top"`, `pinSpacing: false`, previous card scales to 0.92/opacity 0.55 driven by next card), horizontal-pan (pin wrapper `start: "top top"`, `end: "+=${distance}"`, `scrub: 1`, track slides), scroll-reveal stagger (prefer Motion `whileInView`, `once: true`, over GSAP for simple enters). Forbidden: `window.addEventListener("scroll")`, `window.scrollY` in React state, rAF loops touching state; use `useScroll`/ScrollTrigger/IntersectionObserver/CSS scroll-driven animations. Motion `layout`/`layoutId` only for real state changes; stagger via `staggerChildren` (parent+children same client tree) or CSS `animation-delay: calc(var(--index) * 100ms)`.

## 6. PERFORMANCE & ACCESSIBILITY

Animate only `transform`/`opacity`, `will-change: transform` sparingly. Reduced motion mandatory above intensity 3: `useReducedMotion()` in Motion, CSS media gates; loops/parallax/scroll-hijack/magnetic collapse to static. Consumer pages design both modes from the start (§8), never light/dark-only without instruction. Targets: LCP < 2.5s (hero `next/image priority`/preload), INP < 200ms, CLS < 0.1 (reserve image/font/embed space); run Lighthouse before done. Grain/noise only on fixed `pointer-events-none` pseudo-elements, never scrolling containers. Lazy-load below-fold heavy code (Motion, Three.js). Z-index only for systemic layers (nav, modal, overlay, grain), documented scale, no arbitrary `z-50` spam.

## 7. DIAL DEFINITIONS

Variance 1-3 symmetrical 12-col equal grid, centered; 4-7 overlaps (`margin-top: -2rem`), varied aspect ratios, left headers over centered data; 8-10 masonry, fractional grid (`2fr 1fr 1fr`), massive empty zones (`padding-left: 20vw`). Levels 4-10 collapse to single column (`w-full px-4 py-8`) below `md`.
Motion 1-3 hover/active only; 4-7 fluid CSS `transition: all 0.3s cubic-bezier(0.16,1,0.3,1)`, delay cascades, transform/opacity; 8-10 scroll-triggered/parallax/scroll-driven (CSS `animation-timeline`/GSAP), never scroll listeners.
Density 1-3 huge gaps (`py-32` to `py-48`); 4-7 standard (`py-16` to `py-24`); 8-10 tight, no card boxes, 1px separators, `font-mono` numbers mandatory.

## 8. DARK MODE PROTOCOL

Dual-mode default (print-emulating editorial excepted). Pick one token strategy: Tailwind `dark:` pairs, or CSS variables (`--surface`, `--text-primary`, `--accent`) swapped under `[data-theme="dark"]`/`prefers-color-scheme`. Brief/brand decide colors; enforce AA contrast (AAA target hero), hierarchy parity across modes, recognizable brand color, no pure `#000000`/`#ffffff` (off-black/off-white). Respect `prefers-color-scheme` unless brand insists; manual toggle if a mode would lose brand expression. Test both modes before finishing; never ship a mode you have not seen.

## 9. AI TELLS (Forbidden Patterns)

Full list: `design-taste-ai-tells.md`. Headlines: no neon glows, pure black, oversaturated accents, gradient headline text, custom cursors (recipe spectacle exception), Inter default, screaming H1s, 3-column equal cards; no generic names/avatars, fake-perfect numbers, slop brand names, filler verbs; no hand-rolled icons/SVG, div fake screenshots, broken Unsplash, default shadcn; no version/BETA hero labels, section-number eyebrows, scroll cues, decorative dots, rotated text, hairline-grid decoration, fake version footers, poetic field-notes labels, locale/weather strips, generic Step labels, image pills, decorative photo credits, hero decoration strips, filled-track score bars. Brief-explicit requests override.

### 9.G EM-DASH BAN
Em-dash `—` completely banned anywhere visible (headlines, eyebrows, pills, body, quotes, attribution, captions, buttons, alt text), en-dash `–` banned as separator too. Use period, comma, colon, parentheses, or hyphen `-` (ranges `2018-2026`, `€40-80k`); minus in math allowed. One `—` fails pre-flight. Binary rule, no "sparingly".

## 10. REFERENCE VOCABULARY

Know the pattern names in `design-taste-vocabulary.md` (heroes, nav/menus, layout/grids, cards, scroll, galleries, typography, micro-interactions, each defined in one line). Libraries: Motion default for UI/state; GSAP + ScrollTrigger for scrolltelling/hijacks in isolated leaves with cleanup; Three.js/WebGL for canvas/3D, same isolation; never mix GSAP/Three with Motion in one tree.

## 11. REDESIGN PROTOCOL

Detect mode first: greenfield (no site/full overhaul approved, §1 baseline), redesign-preserve (modernise, keep brand, audit first), redesign-overhaul (new visuals, preserve content/IA). Ambiguous: ask once whether to preserve the brand or start visually from scratch.

Audit before touching: brand tokens (colors, type, logo, radii), IA (page tree, nav, conversion paths), content blocks (working vs filler), patterns to preserve and to retire, dial reading of the existing site (starting point, not baseline), SEO baseline (ranking pages, meta, structured data, OG; SEO migration is the #1 redesign risk).

Preserve: IA, slugs, anchor IDs, nav labels unless asked; extract brand colors before §4 color rules (already-purple brand stays purple); copy voice unless rewrite asked; accessibility wins; analytics event names/IDs. Modernisation levers in order, stop when satisfied: typography refresh, spacing/rhythm, color recalibration, motion layer, hero/key-section recomposition (§10), full block replacement only if unsalvageable. Sound IA/content/SEO → targeted evolution (levers 1-4); structural visual debt → full redesign with content preserved; brand changing → greenfield. Never change silently without explicit approval: URL structure, primary nav labels, form field names/order, logo/wordmark, legal/consent/cookie copy.

## 12. BLOCK LIBRARY

Schema only; blocks land iteratively under `references/blocks/<category>/<name>.md` (hero, feature, social-proof, pricing, cta, footer, navigation, portfolio, transition), one block per file, standalone, pre-flight-passing, design-system blocks suffixed `--<system>`. Required frontmatter (name, category, dial compatibility, when/not-for, stack) and body (visual sketch, props API, code sketch, mobile fallback, motion variants per intensity band with reduced-motion, dark-mode notes, anti-patterns, references) are specified in `design-taste-block-library.md`. Do not freelance blocks outside the schema.

## 13. OUT OF SCOPE

Not for dashboards/dense product UI/admin (Fluent/Carbon/Atlassian/Polaris, §2), data tables (TanStack Table/AG Grid), multi-step forms/wizards, code editors (Monaco/CodeMirror), native mobile (Apple HIG/Material), realtime collab UI. If the brief is one of these, say so, point to the right tool, and apply this skill only to its marketing/about/landing surfaces.

## 14. FINAL PRE-FLIGHT CHECK

Not optional; any failed box means not done. Run the checklist in `design-taste-preflight.md` before delivering: it gates design read, dials, system choice, redesign audit, zero em-dashes, theme/color/shape locks, contrast and CTA rules, serif/palette discipline, hero/eyebrow/bento/layout discipline, real images, §9 tells, motivated and shown motion, reduced motion, dark mode, mobile collapse, states, icons, CWV, and one design system.

## Detail Files

- `references/design-taste-motion-code.md` — §5 detail: sticky-stack, horizontal-pan, scroll-reveal skeletons and forbidden animation patterns. Open with `muse.read` when implementing scroll/pin motion.
- `references/design-taste-ai-tells.md` — §9 complete forbidden-pattern list. Open when auditing a page or when §9 summary lacks the specific case.
- `references/design-taste-vocabulary.md` — §10 pattern names and definitions. Open when naming or choosing a pattern.
- `references/design-taste-typography-color-detail.md` — §4 detail: serif pool, banned premium hex families, rotation alternatives. Open when justifying a serif or escaping beige+brass.
- `references/design-taste-systems-appendices.md` — appendices: install commands, canonical doc links, Liquid Glass web approximation. Open when §2 maps to a real system or glass.
- `references/design-taste-block-library.md` — §12 block schema. Open before adding a block.
- `references/design-taste-preflight.md` — §14 gate checklist. Open before delivering any page.
- `references/design-recipe.md` — short always-read version; wins on disagreement. Open on every build.
