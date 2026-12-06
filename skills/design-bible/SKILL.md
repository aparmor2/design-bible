---
name: design-bible
description: Design rules for web pages, apps, social posts, carousels, Instagram stories, flyers, reels and shorts, so the result looks deliberate and not made by AI. Use before designing, restyling or reviewing any screen, post, story, flyer or video, and whenever the user says "la biblia", "biblia de diseño", "design bible" or asks for a design "con la biblia".
---

# Design bible

Rules for making screens and social content that look designed by a person: clear hierarchy, real assets,
no AI tells. Three books, one per medium, plus the brand's own file.

## Files

- `references/web.md`: web and app screens. The spec sheet has every number (type scale, spacing, contrast).
- `references/social-images.md`: feed posts, carousels, stories, flyers.
- `references/social-video.md`: reels, TikToks, shorts. Every frame also follows `social-images.md`.
- `brand.md` (in the user's project, copied from this skill's `templates/brand.md`): the brand's fonts, colours,
  colour roles, assets and dated decisions. On claude.ai it lives in the Project's knowledge or is pasted in
  the chat. If there is none, offer to fill one in with the user.

## Precedence

1. The brand's decisions in `brand.md` (the owner's word wins).
2. unslop (github.com/heydamir/unslop, CC BY 4.0), if installed: the base anti-"AI slop" rules for product UI.
   A real brand (its colours, mascots, pixel art, seasonal looks) wins over unslop's neutral advice.
3. These books.

## How to work

1. Ask what it is and where it goes before starting (feed post or story, which app, which size).
2. Read `brand.md`, then the book for the medium. Write the colour roles down before designing.
3. Build from tokens (colours, sizes, spacing from the scales), in HTML/CSS or the design tool.
4. Show results as images: variants side by side (fonts, backgrounds) and before/after at the same height.
   No written analysis instead of pictures.
5. Anything that changes copy, prices or legal conditions: propose it, don't apply it. Flag contradictions.
6. When the owner settles something, add it to `brand.md` with the date.

## Quick checklist

- One idea per screen or slide; the hook reads in one second.
- Nothing rotated. No glows, gradients, particles or scanlines: a real photo with a flat overlay, or a flat colour.
- No AI-made images, sprites, icons, footage or sound effects: official assets, own photos, licensed stock.
- Two font families at most, none of the usual AI picks; text ≥ 36 px on a 1080 px canvas.
- One colour per role, the same on every slide.
- Contrast ≥ 4.5:1 on the real background. No faded text, no `·` separators, no accent stripes on card edges.
- Nothing that isn't tappable looks like a button.
- Safe zones respected; no drawn page counter on carousels.
