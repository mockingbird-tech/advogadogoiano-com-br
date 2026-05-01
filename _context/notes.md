# Build notes — KX Jurídico Especializado

## What looks dated on the current site

- **HostGator MyWebsiteBuilder** (drag-and-drop builder, 2013–2016 era) — the entire stack is the issue, not any specific element
- Empty `<title>` ("Início"), zero meta description, no `<h1>`, no canonical, no `og:title` (lead.analysis.issues confirms)
- LCP 13.3s, performance score 46 — the builder runtime is heavy and renders the entire page client-side
- Logo and hero are referer-locked GCS assets — they look fine on the live site but cannot be reused
- 7 practice areas displayed as numbered uppercase initials (e.g. *"D ireito T ributário"*) — clearly a builder text-styling artifact, not a deliberate typographic choice

## What to keep

- **Brand name "KX Jurídico Especializado"** + the abbreviation "KX" (it's a strong, terse mark for a wordmark redesign)
- **All 7 practice area names** verbatim — they are the firm's actual offer surface
- **All 6+ attorney names + OAB numbers** — these are the trust signal in this niche, no exception
- **Mission / Vision wording** — copy is corporate but specific; reuse with light editing
- **Address + WhatsApp + email** — all functional; only fix the formatting

## What to drop

- The "Conheça os Serviços" / "Conheça o Currículo" / "Enviar Mensagem" / "Solicitar Orçamento" CTA stack — collapse to **one** primary CTA (WhatsApp the firm) + one secondary anchor
- Stock photos of "monochrome wall texture" backgrounds — replace with whitespace
- The `D ireito T ributário` styling — render as proper typeset section labels

## Niche & archetype recommendation (per references/archetypes.md)

- **Niche:** legal-pro — confidence: high
- **Archetype recommendation: Luxury/Refined**
  - Why: KX targets *Pessoas Jurídicas* (corporate clients, Terceiro Setor, prefeituras), describes itself as "excelência e alta eficiência", and has a 6+-attorney lineup with OAB credentials. The audience expects quiet authority, not friendliness. Luxury/Refined (navy + antique gold on cream, serif heading + clean sans body) is the strongest fit.
  - Secondary candidate: **Editorial/Magazine** (multi-section practice-area structure, drop caps, single accent). Pick this if the user wants to lean into "specialized practice areas" as the dominant story rather than premium positioning.
  - Avoid: Maximalist Chaos, Playful, Retro-Futuristic.

## Tone

- **Formal corporate.** Use *"você"*-formal voice; no slang. Brazilian Portuguese (pt-BR).
- Match the existing copy's register — neither overly stiff nor breezy. The verbatim mission/vision is a good benchmark.

## Sections to include (proposal)

1. **Hero** — headline ("Direito empresarial em Goiânia, com a velocidade que sua operação exige" or similar), sub, single primary CTA (WhatsApp), thin gold rule, address meta below
2. **Especialidades** (instead of generic Features) — 7-card practice-area grid (or asymmetric 4+3 layout)
3. **Equipe** — attorneys with OAB numbers (the trust strip the lead currently has but executed cleanly)
4. **Sobre / Missão** — verbatim mission + vision + the founder's bio paragraph
5. **Contato** — phone (landline + WhatsApp), email, address, embedded Google Maps preview optional

## Open questions (don't block — flag for the user)

- Brand colors are inferred (Luxury/Refined defaults). Confirm with the lead's official kit if any.
- Logo: build will typeset a "KX Jurídico" wordmark unless the lead provides a file.
- The mission text is truncated in the page data (`...especializado em serviços jurí`). Confirm the full sentence with the lead.
