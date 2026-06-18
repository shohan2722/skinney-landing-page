# SKINNEY Medspa brand spec

Source: user-provided brief, attached sales-page copy, and supplied SKINNEY image set.

## Color tokens

```css
:root {
  --bg: oklch(97.2% 0.012 77);
  --surface: oklch(99% 0.004 80);
  --fg: oklch(23% 0.012 78);
  --muted: oklch(48% 0.018 45);
  --border: oklch(88% 0.018 75);
  --accent: oklch(69% 0.055 335);
}
```

Notes: source brief gives soft mauve-lavender `#9B819C`, champagne gold `#C8A46D`, charcoal `#2A2928`, warm ivory `#F7F3EF`; sales-page source includes neutral ivory/black/soft-gray values.

## Type stacks

- Display: `Cormorant Garamond`, `Iowan Old Style`, `Charter`, `Georgia`, serif
- Body: `Montserrat`, `Avenir Next`, `Helvetica Neue`, system-ui, sans-serif
- Mono: `ui-monospace`, `JetBrains Mono`, `SF Mono`, Menlo, monospace

## Layout posture

- Image-led, editorial split layouts; never use portrait or face-critical imagery as wide backgrounds.
- Warm ivory and white surfaces with fine champagne hairlines; depth comes from spacing and borders, not heavy shadows.
- CTA budget is restrained: charcoal or champagne buttons, repeated consistently at decision points.
- Cards use moderate radius and generous internal padding; avoid left-border accent cards and generic icon grids.
- NYC prestige leads the location story, with Saks / Flatiron / East 60th used as credibility proof rather than decoration.
