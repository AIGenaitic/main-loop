# Icons

Custom monoline SVG icons for Main Loop. All 24×24 viewBox, 1.5 stroke, currentColor.

## Files

| File | Use case |
|------|----------|
| `lightning.svg` | Speed, breaking news, fast updates |
| `trending-up.svg` | Stock-style trend, growth, market |
| `chip.svg` | Hardware, GPUs, NVIDIA-related |
| `robot.svg` | AI agents, autonomous systems |
| `rocket.svg` | Launches, releases, ship |
| `globe.svg` | Global news, international |
| `play.svg` | Video play, watch CTA |
| `arrow-up-right.svg` | External link, "see more" |
| `target.svg` | Goal, top story, focus |
| `dots-menu.svg` | More options menu |
| `live-badge.svg` | LIVE indicator (filled, Alert Red) |
| `brackets.svg` | Frame focus, scope, code-related |

## Refining the icons

These are first-pass approximations. They follow the system rules but the proportions can be improved by a designer in Figma. For production launch, consider one round of refinement.

## Usage in code

See `design-system/ICONOGRAPHY.md` for the React component pattern. Quick example:

```tsx
import LightningIcon from '@/design-system/icons/lightning.svg';

<LightningIcon className="w-5 h-5 text-cyan" />
```

(Requires `@svgr/webpack` configured in Next.js to import SVG as components.)
