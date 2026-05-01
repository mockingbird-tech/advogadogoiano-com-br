# Assets — advogadogoiano.com.br

## Re-scrape 2026-05-01: real images recovered

The original earlier scrape gave up on the GCS-locked logo + hero. A deeper pass through the **HostGator MyWebsiteBuilder** JS data files (`storage.googleapis.com/wzukusers/...`) revealed that the actual visible imagery on the source site is hosted on **Unsplash, not GCS**, and is fully fetchable.

| Asset | Source URL | Status | Local |
|---|---|---|---|
| Photo A · geometric monochrome wall (the source's hero background) | `https://images.unsplash.com/photo-1454117096348-e4abbeba002c?...&w=2400` | 200 OK | `_context/orig-photo-a.jpg`, `public/hero-bg-2400.jpg`, `public/hero-bg-1200.jpg` |
| Photo B · white architectural lines (secondary use on source) | `https://images.unsplash.com/photo-1517816743773-6e0fd518b4a6?...&w=1800` | 200 OK | `_context/orig-photo-b.jpg`, `public/architecture-1800.jpg` |
| Source-site thumbnail (renders the actual logo at low-res) | `https://storage.googleapis.com/wzsitethumbnails/site-49587589/800x500.jpg` | 200 OK (unblocked) | `_context/orig-site-thumbnail.jpg` |
| Logo PNG (light variant) | `https://storage.googleapis.com/wzukusers/user-34859412/sites/49587589/5cf7021d836dbronGsP0/Logo-01---fundo-claro.png` | **403** referer-locked | not downloaded; recreated as inline SVG (sword + KX wordmark) in `Hero.astro` |

The 403 on the high-res PNG is a per-asset hotlink lock on the Weebly/HostGator CDN. The unblocked thumbnail at `wzsitethumbnails/...` reveals the actual brand mark: a vertical sword glyph next to "KX Jurídico Especializado" in a serif. The redesign reproduces that mark as a small inline SVG (cross-pommel sword next to "KX") rather than embedding the unreadable thumbnail.

## How the build uses each image

| Where | Asset | Treatment |
|---|---|---|
| Hero (full-bleed background) | `hero-bg-2400.jpg` (md+) / `hero-bg-1200.jpg` (mobile) via `<picture>` | `object-cover`, `opacity-[0.22]`, `grayscale(100%) contrast(1.05)`, slate gradient overlay at the bottom seam. Matches the source site's actual hero treatment. |
| Sobre (slate dark section) | `architecture-1800.jpg` | `opacity-[0.10]`, `grayscale(100%) contrast(1.15)`. Adds depth without competing with cream-on-slate text. |
| Equipe (section seam above title) | `architecture-1800.jpg` | 32–40px tall band with `object-position: 50% 30%`, gradient fade to surface so the band reads as a transition, not a card. |

## What's still missing

- **Founder portrait** of Eduardo Kleber Xavier. Source site has none. Lead would need to provide a headshot for a future iteration.
- **Office photo**. Helpful for the Sobre or Contato section. Not present on source.
- **Real high-res logo file** (SVG ideally). The 403 on the GCS PNG is bypass-able only with a special token. The redesign uses a typeset wordmark + inline-SVG sword instead.

## Favicon

Still no source favicon. The current `public/favicon.svg` is a typeset "KX" in Lora 700 (gold on slate). Keep until the lead provides one.
