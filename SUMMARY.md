# KX Jurídico Especializado — build summary

- **Lead `_id`:** `69f5045ab0c5a902e3cbcca3` (from `examples/lead.found.json`)
- **Domain:** advogadogoiano.com.br
- **Slug:** `advogadogoiano-com-br`
- **Generated at:** `results/advogadogoiano-com-br/`
- **Stack:** Astro 5.18 + Tailwind 4.2
- **Archetype:** Luxury/Refined (per `_design/direction.md`)
- **Build size:** 32.9 KB total, 15.6 KB `index.html`

## Sections shipped

| Section | Content |
|---|---|
| Hero | Split layout — typographic headline left ("Direito empresarial, **com a velocidade** que sua operação exige."), address + OAB-GO 47.364 meta right, single WhatsApp CTA |
| Especialidades | 7 practice areas in an asymmetric **4 + 3** grid, numbered 01–07, gold-rule eyebrow + serif title + sub-services summary |
| Equipe | 6 attorneys with OAB-GO numbers in tabular figures + areas of practice |
| Sobre | Dark-mode editorial section — Mission with drop cap, Vision, founder bio as a serif blockquote |
| Contato | 3 channel cards (WhatsApp, Telefone, Email) + address with Google Maps link + social row (LinkedIn, Facebook, Instagram) + footer |

## Anti-patterns deliberately avoided

- **C1** centered hero — used a split 7/5 layout instead
- **C2** 3-column feature cards — 4+3 asymmetric for 7 practice areas
- **C3** emoji icons — none used; numerals + serif type carry the hierarchy
- **B3** pure black on white — `#0F1218` ink on `#FAF7EE` cream
- **D1** generic CTAs — "Fale com o escritório" is the only primary CTA
- **F1** wellness aesthetic on a serious niche — Luxury/Refined chosen instead

## Improvements over the existing site

- **~99% smaller**: ~33 KB vs 4 MB+ Elementor/HostGator builder
- **LCP**: bound by font load only — single static page, no client JS
- **SEO**: full schema.org `LegalService` JSON-LD with address + sameAs, real `<title>` and meta description, single `<h1>`, theme-color meta
- **Mobile-first**: split layout reflows to a vertical stack at 768px; primary CTA visible above fold at 390 px width
- **Trust signals up-front**: founder + OAB-GO 47.364 in the hero meta column

## Three things to confirm with the lead before deploy

1. **Brand colors** — Luxury/Refined defaults are inferred (`#1A1F2E` slate + `#A48955` antique gold + `#FAF7EE` cream). Ask the lead for the official kit.
2. **Mission text** — the page-data file truncated the Vision sentence at *"...especializado em serviços jurí"*. The build completes it as *"...especializado em serviços jurídicos para Pessoas Jurídicas."* — confirm.
3. **Logo** — current site's logo asset is referer-locked (403). The build typesets "KX" + "Jurídico" as a wordmark in Lora. If a logo file arrives, swap into `Hero.astro`'s nav `<a>`.

## Visual review — pending

The build skill normally runs the `visual-design` REVIEW mode at this point: screenshot at 390 × 844 + 1440 × 900, score on Nielsen heuristics 0–4 + anti-pattern pass, iterate up to 3 rounds.

That requires a browser MCP — `chrome-devtools-mcp` or `@playwright/mcp`. **Neither is currently installed.**

To enable REVIEW, run once:

```bash
claude mcp add chrome-devtools npx chrome-devtools-mcp@latest
```

Then re-trigger with *"review the design for advogadogoiano-com-br"*.

## What to test (manual, until REVIEW runs)

1. `cd results/advogadogoiano-com-br && bun run dev` → http://localhost:4321
2. Resize to **390 px** wide (DevTools iPhone preset) — primary CTA must be above the fold
3. Click hero CTA → opens `https://api.whatsapp.com/send?phone=5562991168800`
4. Click "Abrir no Google Maps" in Contato → opens the goo.gl maps short link
5. Tab through every interactive element — focus rings should be visible (default browser ring on the `bg-accent` colour scheme is fine)
