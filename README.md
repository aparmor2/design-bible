# Design bible

Design rules for web pages, social posts, Instagram stories, flyers and short videos that look made by a
person and not by AI. It works as a Claude skill: install it, then ask Claude for a design "with the bible".

*Reglas de diseño para webs, posts, historias de Instagram, flyers y vídeos cortos que no parezcan hechos
por IA. Funciona como skill de Claude: instálala y pídele a Claude un diseño "con la biblia".*

## What's inside

| File | For |
|---|---|
| `skills/design-bible/SKILL.md` | How Claude uses the bible: precedence, workflow, checklist |
| `references/web.md` | Web and app screens, with a spec sheet of every number |
| `references/social-images.md` | Feed posts, carousels, stories, flyers |
| `references/social-video.md` | Reels, TikToks, shorts |
| `templates/brand.md` | Your brand's fonts, colour roles, assets and decisions |

The brand file is yours: copy it into your project, fill it in, and the bible obeys it over its own rules.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add aparmor2/design-bible
/plugin install design-bible@design-bible
```

**Claude Code (by hand):** copy `skills/design-bible/` to `~/.claude/skills/design-bible/`.

**claude.ai / Claude desktop:** download `design-bible-skill.zip` from the
[latest release](https://github.com/aparmor2/design-bible/releases/latest) and upload it in
Customize > Skills > + > Create skill > Upload a skill (older menus: Settings > Capabilities > Skills).
"Create and edit files" (code execution) must be on. Put your filled-in `brand.md` in the Project's knowledge.

## Use

- "Con la biblia, hazme 5 historias de Instagram anunciando las gift cards."
- "Use the design bible to review this flyer and show me before/after."
- "Usa la biblia y rellena conmigo el brand.md de mi estudio."

Claude asks what the piece is and where it goes, reads your `brand.md`, designs in HTML/CSS and shows the
results as images to compare.

## Credits

Built on top of [unslop](https://github.com/heydamir/unslop) by heydamir (CC BY 4.0), which is worth
installing alongside. The web book condenses Refactoring UI, The Non-Designer's Design Book, Thinking with
Type, Don't Make Me Think, The Design of Everyday Things, Laws of UX, Nielsen Norman Group, WCAG 2.2,
Material Design 3, Apple's HIG and Practical Typography, in our own words.

## License

[CC BY 4.0](LICENSE): use it, change it, share it, with credit.
