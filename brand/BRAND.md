# Brand system

One visual language for ThetaPollinator Research repos, plugins and covers. It borrows the Theta EdgeCloud surface language (black field, violet and magenta light, ember horizon) and keeps ThetaPollinator's own signal in the cyan tag and gold accent.

## Palette

| Token | Hex | Use |
|---|---|---|
| `ink` | `#04020C` | cover field, title band, page background |
| `indigo` | `#0B1026` | raised surfaces, gradients |
| `violet` | `#8B5CF6` | primary glow, trace lines, subtitle text |
| `magenta` | `#E040FB` | title bloom, hot accents, active states |
| `cyan` | `#78F0FF` | ThetaPollinator tag, links, data flow |
| `ember` | `#FF7A18` | horizon light, warnings, hardware rim |
| `gold` | `#F5C451` | legacy accent, print and certificate use only |
| `paper` | `#FFFFFF` | display type |
| `muted` | `#B9A7FF` | secondary type on dark |

Theta brand anchors, for work that must match Theta materials: `#000022`, `#FFC107`, `#00E5FF`, `#E8702A`.

Rules: magenta is a light source, not a fill. Never put magenta type on violet. Cyan appears in small quantities only. One accent per surface.

## Type

| Role | Face | Size @1600×800 | Treatment |
|---|---|---|---|
| Display | Impact | 126 px | uppercase, white, 14 px magenta bloom |
| Subtitle | Bahnschrift | 27 px | uppercase, 3 px tracking, `muted` |
| Label | Consolas | 15 px | uppercase, 3 px tracking, cyan 75% |
| Body | app UI font | default | sentence case |

Impact is the display face for covers and banners only. Never set body copy in it.

## Layout (1600×800, 2:1)

- Brand tag top-left at (72, 56), rule 236 px wide at y=84.
- Logo lockup top-right, right edge at x=1528, top y=44. Height 46 px (Theta EdgeCloud), 60 px (Theta).
- Title bottom-left at (72, 604).
- Subtitle at title +150 px.
- Disclaimer bottom-right at y=712, version at y=738, both 15 px mono at 35% white.
- Art sits in the top two thirds; the bottom third stays dark for type.
- Icons: 512×512 crop of the subject, no text.

## Art direction

Near-black field, volumetric light, one hero object (hardware, statue, or holographic wall), thin circuit traces, particle dust, ember horizon. Render with no text; all type is composited after. Palette locked to the tokens above. Nothing cute, nothing busy in the lower third.

## Logo usage

Official Theta and Theta EdgeCloud marks are used unmodified and screen-blended over the dark field, never recolored, redrawn or boxed. Every cover carries `NOT AFFILIATED WITH THETA LABS`. Marks belong to their owners.

## Asset log

| Asset | Repo | File | Size | SHA-256 (16) | Source |
|---|---|---|---|---|---|
| Edge node cover | ThetaPollinator/hermes-theta-edge-node | `assets/cover.png` | 1600×800, 1,188,378 B | `131fa9540ec250ad` | krea-3 job `dc3e710b`, 2026-12-12 |
| Edge node icon | same | `assets/icon.png` | 512×512 | — | crop |
| Launchpad cover | ThetaPollinator/tec-launchpad | `assets/cover.png` | 1600×800, 1,586,022 B | `51ec2fade66ae7a8` | krea-3 job `af06088f`, 2026-12-12 |
| Launchpad icon | same | `assets/icon.png` | 512×512 | — | crop |
| Dashboards cover | ThetaPollinator/tec-dashboards | `assets/cover.png` | 1600×800, 1,541,037 B | `0200b19b81f94f64` | krea-3 job `5889b571`, 2026-12-12 |
| Dashboards icon | same | `assets/icon.png` | 512×512 | — | crop |
| Ace desktop wallpaper | thetapollinator-org `brand/wallpapers/ace` | `ace-wallpaper-5472x3072.png` | 5472×3072, 16,977,321 B | `689c0806f3e2381e` | krea-3 job `0f9c5abf`, 2026-12-22 |
| Ace desktop wallpaper 4K | same | `ace-wallpaper-3840x2160.png` | 3840×2160, 8,567,479 B | `e2aae02176d0e615` | Lanczos downscale of the 5472 master |
| Org page hero | ThetaPollinator/.github | `profile/banner.png` | 1600×800, 1,647,069 B | `6907dd6441079745` | concepts/55 `swarm-river-aisle.png` (krea-3 job `0db3b002`, 2026-12-18), Lee's pick 2026-12-22 |

## Checklist for a new repo or plugin

1. Copy `assets/` from `tec-dashboards` and replace the base render.
2. Keep 1600×800 and the type positions; do not invent a new layout.
3. Take the palette from `brand.json`, not from the render.
4. Add the logo lockup top-right and the disclaimer bottom-right.
5. Log the asset here with size and SHA-256.
6. README opens with the cover, one line of description, then the work.

## Templates

- `brand.json`: tokens for scripts and future automation.
- `palette.png`: swatch sheet for review.
