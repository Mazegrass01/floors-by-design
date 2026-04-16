# CLAUDE.md — Floors by Design

## Project Overview
Editorial flooring website for **Floors by Design**, a premium architectural flooring brand based in the UAE. The design language is "The Architectural Archivist" — a high-end editorial aesthetic modelled on architectural monographs and gallery spaces.

## Tech Stack
- **HTML/CSS** — single-page static site (`index.html`)
- **Tailwind CSS** — loaded via CDN with custom config
- **Google Fonts** — Noto Serif (headlines), Newsreader (body), Manrope (labels)
- **Material Symbols Outlined** — icon set
- **Hosting** — Vercel (auto-deploys on push to `main`)
- **Repo** — github.com/Mazegrass01/floors-by-design

## Design System

### Colors (Material Design tokens)
| Token | Hex | Usage |
|---|---|---|
| `primary` | `#010101` | Wordmarks, high-contrast headlines |
| `surface` | `#fbf9f9` | Warm off-white page background |
| `surface-container-lowest` | `#ffffff` | Nav bar, floating elements |
| `primary-container` | `#1c1c1c` | Announcement bar, editorial callouts |
| `on-surface` | `#1b1c1c` | Body text |
| `on-surface-variant` | `#444748` | Labels, metadata |
| `outline-variant` | `#c4c7c7` | Ghost borders at 10% opacity |

### Typography
| Role | Font | Size | Notes |
|---|---|---|---|
| Display | Noto Serif | 3.5–6rem | Hero headlines |
| Headline | Noto Serif | 2–2.5rem | Section titles |
| Body | Newsreader | 1–1.125rem | Justified for wide containers |
| Label | Manrope | 0.65–0.75rem | All-caps, 0.15–0.32em tracking |

### Key Rules
- **No border radius** — every element is sharp (0px). Only exception: `full` for pill shapes if ever needed.
- **No shadows** — depth via tonal background shifts only.
- **No accent colours** — no red/blue/green for decoration; only `error` (#ba1a1a) for system errors.
- **No-Line rule** — no 1px dividers. Section breaks = background colour changes.
- **Zero-gutter grid** — product images touch edge to edge.
- **Glassmorphism** — floating overlays use `backdrop-filter: blur(20px)` with semi-transparent surface colour.
- **Vertical breathing room** — 80–100px (py-20 to py-28) between sections.

## File Structure
```
MAZE WEBSITE /
├── index.html          # Full single-page site
├── CLAUDE.md           # This file — guidance for Claude Code
├── project.md          # Project brief and goals
├── .env                # Local secrets (never committed)
├── .gitignore          # Excludes .env and .DS_Store
└── stitch_floors_by_design_editorial_site/
    ├── code.html       # Original design reference
    ├── DESIGN.md       # Design system documentation
    └── screen.png      # Design screenshot reference
```

## Environment Variables (.env)
```
GITHUB_TOKEN=...        # GitHub PAT — Mazegrass01
GITHUB_USER=Mazegrass01
GITHUB_REPO=floors-by-design
VERCEL_TOKEN=...        # Vercel token
```

## Deployment
```bash
# Push to GitHub — Vercel auto-deploys
git add .
git commit -m "your message"
git push
```

## Do's and Don'ts

### Do
- Use justified text (`justified-editorial` class) for body copy in wide containers
- Use `py-20` to `py-28` vertical padding between sections
- Use `font-label` + `text-[0.72rem]` + `tracking-[0.16em]` + `uppercase` for all label text
- Keep the wordmark centred in the nav at all times
- Use `glass-nav` class for frosted-glass overlays
- Add `alt` text to every image
- Keep `loading="lazy"` on all below-fold images

### Don't
- Add rounded corners (`rounded-*`) to any element
- Use box shadows
- Use bright accent colours
- Use `data-alt` — always use the real `alt` attribute
- Push `.env` to git

## Accessibility Checklist
- Skip link present (`#main-content`)
- All images have descriptive `alt` text
- Nav has `aria-label`
- Mobile menu has `aria-modal`, `aria-expanded`, Escape-to-close
- Subscribe form has `aria-live` feedback
- Product tiles are keyboard navigable (`tabindex`, Enter/Space handler)
- Focus rings visible on all interactive elements (`focus-visible`)
