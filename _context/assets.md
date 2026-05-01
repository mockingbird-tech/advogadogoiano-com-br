# Assets

## Status: BLOCKED — current site's assets cannot be hotlinked

The existing site stores assets in a Google Cloud Storage bucket that returns **HTTP 403** to direct requests (referer-locked or signed-access only). Direct linking from the new landing **will not work**.

| Asset | URL (do not use directly) | Status |
|---|---|---|
| Logo (light variant) | `https://storage.googleapis.com/wzukusers/user-34859412/sites/49587589/5cf7021d836dbronGsP0/Logo-01---fundo-claro.png` | 403 |
| Hero (existing) | `https://storage.googleapis.com/wzukusers/user-34859412/sites/49587589/5cf9a4d80d8cezINiz8k/107932-design-line-white-monochrome-wall-4556x3037.jpg` | 403 |

## Plan for the build

1. **Logo** — typeset a wordmark in the heading font (Lora, semi-bold). Use **"KX"** as the favicon initial, **"KX Jurídico"** as the nav wordmark, and **"KX Jurídico Especializado"** as the long-form on the footer. This is consistent with how serious law firms brand themselves — typography over logo file when one isn't provided.
2. **Hero image** — no hero photograph. Per the Luxury/Refined archetype, lean on typography and generous whitespace; the hero is a left-aligned headline + subhead + single CTA, with a small ornamental rule and the firm's address as a meta line below the fold. **No stock photo of a gavel or a courtroom.**
3. **Section dividers** — custom SVG (a single thin gold rule, optionally with a small geometric mark). No emoji, no icon font.

## What to ask the lead before deploy

- Official logo file (SVG preferred), light and dark variants
- Hex codes for primary and accent (the redesign currently uses inferred Luxury/Refined values)
- A single high-quality photo of the office or team (optional, would lift About section)
- A favicon (PNG 32×32 + 192×192, or SVG)

## Favicon — none found on the original

Probed every standard path, all 404:

| Path | Result |
|---|---|
| `/favicon.ico` | 404 |
| `/favicon.png` | 404 |
| `/favicon.svg` | 404 |
| `/apple-touch-icon.png` | 404 |
| `/apple-touch-icon-precomposed.png` | 404 |
| `/icon.png` | 404 |
| `/favicon-32x32.png` | 404 |

The HostGator MyWebsiteBuilder shell ships no `<link rel="icon">` either. The og:image is a builder-generated 800×500 thumbnail of the home page, unsuitable for a square favicon.

**Fallback applied**: typeset "KX" wordmark in Lora 700, gold on slate, in `public/favicon.svg`. Reads as a deliberate brand mark rather than a default browser glyph. Replace with a real favicon if/when the lead provides one.
