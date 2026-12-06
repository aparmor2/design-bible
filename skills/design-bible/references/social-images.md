# Book 2: social images (posts, carousels, stories, flyers)

For anything still that goes on Instagram, TikTok photo mode, X or a printed flyer. Book 1 (`web.md`) still
applies for type, colour and contrast; this book adds what changes on a phone feed. Nothing here is
specific to one brand: a brand's own rules and decisions go in its `brand.md`.

Goal: a stranger scrolling at full speed gets the one idea in about a second, and nothing looks made by AI.

## Spec sheet

| What | Value |
|---|---|
| Feed post and carousel | 1080×1350 (4:5). Every slide the same size. Ask whether it is a post or a story before starting. |
| Profile grid | Instagram shows posts cropped to 3:4: keep anything that matters ≥ 64 px from the sides. |
| Story | 1080×1920. Nothing to read above y 250 or below y 1600 (account bar, reply box). |
| Margins | 64 px minimum on every side; one grid shared by every slide of a carousel. |
| Carousel overlays | The app draws the "2/5" counter top right and dots below: no drawn page counter, keep the top-right corner free. |
| Text size on a 1080 canvas | A 1080 px image shows ~390 pt wide on a phone (×0.36). Text to be read ≥ 36 px; nothing < 32 px. Small print on a drawn object (a card's URL) may go to 24 px. |
| Headline | 96-180 px, one or two lines, shrunk to fit, never wrapped mid-word. |
| Contrast | ≥ 4.5:1 for text, measured on the real background (over a photo, at its busiest spot). |
| Families | Two at most (display + text), plus one brand exception (a pixel or logo face) used only for short labels. |
| Pixel art | Integer scales only (×2, ×3, ×4…), `image-rendering: pixelated`; pixel fonts at multiples of their grid, and ≥ 48 px on a 1080 canvas (they read smaller than a normal face at the same size). |

## Rules

### Composition
- One idea per slide. Slide 1 is the hook (says what it is about in one look); the last slide is the call to
  action. Billboards, not leaflets: cut the words in half, then again.
- Everything straight. **No rotated elements**: no tilted tags, stickers, cards, photos, price tags or text.
  A few degrees of tilt is the strongest "made by AI" tell. Depth comes from overlap and shadow, not angle.
- Align to the grid. Centre only short blocks (cover, one-line CTA); lists and steps are left-aligned.
- Same keys on every slide: same margins, same footer position, and the small label above each title in the
  same style, size, height and alignment on every slide.
- Groups closer inside than between (proximity). A list of conditions is one block, not five floating lines.

### Backgrounds
- A **real image** or a **flat colour**. Real image order of preference: the brand's own photos (studio,
  product, team, finished work) > licensed stock (Pexels, Unsplash: commercial use allowed) > official
  art the brand is allowed to use.
- Text over a photo sits on a **flat overlay** (one solid colour at 70-85 % over the whole photo, or a solid
  panel under the text). Never a vignette.
- **Banned:** glows, radial gradients, light leaks, lens flares, bokeh, floating confetti or particles,
  scanlines and noise textures, glassmorphism, 3D blobs, gradient meshes, neon outlines.

### Images and assets
- **No AI-generated images, icons, sprites or objects.** Use official assets, real photos or a real icon set.
  If an object must be drawn (a card, a ticket), draw it flat in code, never with an image model.
- Logos from the original file (SVG/PNG with transparency), never cropped from a screenshot.
- Third-party characters or logos in an ad for a business need permission; flag it, don't assume.

### Colour roles
- Write the colour roles down before designing and keep them on every slide: one colour per job, never
  two colours for the same job. A good default: the brand colour for structure (small labels, chips, step
  numbers, the key word of the title); a second accent for money and the payoff (prices, the key word of
  the closing line); bold in the text colour for emphasis inside a sentence; a lighter solid tone for
  supporting text.
- The closing line (CTA, logo row) sits at the same height on every slide of a set.

### Type and copy
- Avoid the faces every AI design reaches for: Inter, Poppins, Montserrat, Roboto, Open Sans, Anton,
  Bebas Neue, Oswald, Playfair Display, Space Grotesk, DM Sans, Outfit, Plus Jakarta Sans. Pick a display
  face with character that fits the brand, and test 3-4 side by side on the real slides.
- Blackletter and script faces never in all caps.
- No faded text: secondary text is smaller or lighter in weight, in a solid colour (no opacity, no alpha).
- No `·` as a separator: a spaced hyphen, a line break or a colon.
- No accent stripes along one edge of a card; a card shows its kind with its fill or its kicker colour.
- Nothing that looks tappable unless it is: prices and options are type, not raised buttons.
- Exclamation marks sparingly (wins and rewards). Numbers as digits, with a non-breaking space before €.
- Small print is still legible (≥ 32 px) and each condition is its own line. Contradictions in conditions
  get flagged to the owner, never smoothed over.
- No emoji in the design itself (the caption may have them).

### Process
- Build slides in HTML/CSS (or the design tool) from tokens: colours, sizes and spacing from the scales.
- Compare variants as images side by side (fonts, backgrounds), never as a written analysis.
- Before posting: view at phone size (390 px wide), in the grid crop (3:4), and check the safe zones.

## Checklist
Hook readable in 1 s; one idea per slide; nothing rotated; no glows or gradients; background is a real
photo or flat; no AI-made art; two families max; text ≥ 36 px (≥ 32 small print); contrast checked on the
real background; no drawn page counter; no `·`, no faded text, no edge stripes; logo from the original file;
same grid on every slide; viewed at phone size.
