# Direction — advogadogoiano-com-br

## Concept
- archetype: **Luxury/Refined**
- one-line concept: *"A serious Goiânia firm typeset like a 1980s legal opinion — bronze and ink on warm paper, the OAB lineup is the cover of the book."*
- niche: legal-pro
- niche confidence: high (B2B-only firm targeting Pessoas Jurídicas, Terceiro Setor, prefeituras; 6+ named attorneys with OAB numbers; corporate copy register)

## Palette
- surface: `#FAF7EE` (warm cream — 60% of pixels)
- ink: `#0F1218`
- muted: `#5C5749`
- primary: `#1A1F2E` (deep slate — 30%, used for nav, dark sections, body emphasis)
- primary-fg: `#FAF7EE`
- accent: `#A48955` (antique gold — 10%, CTAs and ornamental rules only)
- soft: `#F0EBE0`
- inferred: `true`
- source-note: existing site exposes only `#92C348` (light green) over `#EDEEE9` (near-white) — a weak accent for a firm that targets corporate clients. Luxury/Refined defaults swapped in. **Confirm with the lead before sending the preview**.

## Typography
- heading family: **Lora** (variable, 500/600/700)
- body family: **Inter Tight** (400/500/600)
- @import URL: `https://fonts.googleapis.com/css2?family=Lora:wght@500;600;700&family=Inter+Tight:wght@400;500;600;700&display=swap`
- heading scale ratio: **1.333** (Perfect Fourth) — fits the editorial cadence
- body size: 17 px desktop / 16 px mobile
- line-height: 1.6

## Layout
- density: **low-medium**
- section vertical padding: `py-32` hero · `py-24` body sections · `py-20` closer
- hero pattern: **split — typographic left, meta right**. Eyebrow ("ESCRITÓRIO DE ADVOCACIA · GOIÂNIA"), large serif headline (3 lines max), short subhead, single primary CTA (WhatsApp), thin gold rule. Right column carries address + OAB-GO 47.364 (founder) as a vertically aligned business card.
- grid notes: `max-w-6xl` outer, asymmetric **7/5** split (sections of 12), hero text spans 7 cols, meta card spans 5. On mobile, stack vertically with the meta card collapsing into a small footer-like strip below the CTA.

## Motion
- page load: single fade-in on the hero block (300 ms, ease-out). No stagger — Luxury archetype calls for restraint.
- scroll trigger: practice-area cards reveal one row at a time as the Especialidades section enters viewport (subtle `translate-y-2` → 0 with 100 ms stagger). Disable for users with `prefers-reduced-motion`.

## Sections (in order)

1. **Hero** — split layout per above. CTA: *"Fale com o escritório"* → `https://api.whatsapp.com/send?phone=5562991168800`. Address meta below the fold on mobile.

2. **Especialidades** (replaces Features) — 7 practice areas in an asymmetric **4 + 3** grid. Each card: gold-rule eyebrow + serif title + 3-line summary of sub-services. No icons, no emoji.

3. **Equipe** — 6 attorneys in a 3 × 2 grid. Each: name in Lora 600, OAB number in Inter Tight tabular figures, areas of practice in muted body. No headshots (we don't have them).

4. **Sobre / Missão & Visão** — editorial layout. Mission verbatim on left column with a drop cap; Vision verbatim on right; founder's bio paragraph spans both columns below as a pull quote.

5. **Contato** — three cards: WhatsApp, Email, Telefone (landline). Below: full address with link to `goo.gl/maps/TC1FwxLiyR5RyiLy6`, plus a final social row (LinkedIn · Facebook · Instagram).

## Anti-patterns deliberately avoided

- **C1** — split layout, not a centered hero with text + button.
- **C2** — 7 practice areas as a 4+3 asymmetric grid, not a 3-column card set.
- **C3** — no emoji icons (none belong in legal-pro).
- **B3** — ink is `#0F1218` on cream `#FAF7EE`, not pure black on pure white.
- **F1** — no wellness aesthetic, no soft pastels, no rounded-everything; restraint and serif typography per the niche.
- **D1** — CTA reads "Fale com o escritório", not "Get Started" or "Saiba mais".

## Open questions (don't block — flag for the user)

- Brand colors are inferred (Luxury/Refined defaults). Confirm against the official kit if any.
- Logo asset is 403-locked — the build typesets "KX Jurídico" as a wordmark in Lora 600. If the lead provides an SVG logo, swap it into `Hero.astro`'s nav `<a>`.
- Mission text is truncated in the page data (`...especializado em serviços jurí`). The build will end the sentence at the last clean clause; confirm with the lead.
- No team headshots available. The Equipe grid is text-only by design and looks intentional (per Luxury/Refined restraint), but if photos arrive, the grid converts to circular portraits (32 px, gold-ringed) without other changes.
