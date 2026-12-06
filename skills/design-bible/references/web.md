# Book 1: web and app screens

Sources: Refactoring UI (RUI), The Non-Designer's Design Book (NDD), Thinking with Type (TWT), Don't Make
Me Think (DMMT), The Design of Everyday Things (DOET), Laws of UX (LUX), Nielsen Norman Group (NNG),
WCAG 2.2, Material Design 3 (MD3), Apple HIG, Practical Typography (PT), lawsofux.com.
Goal: the person understands the screen at a glance, knows what to tap, and sees at once what happened.

## Top 10

1. One focus per screen: the important thing clearly big, the rest clearly secondary. Nothing "a bit" different.
2. Group by meaning: more space between groups than inside them.
3. Closed scales: 9 type sizes, 10 spacings, 3 radii, 2-3 weights, 4 shadows. Nothing by eye.
4. Hierarchy with weight and colour before size.
5. Tappable looks tappable, and what isn't doesn't. At least 44 px tall.
6. Response in < 100 ms: every tap changes something visible at once.
7. Never colour alone: add arrow, icon, shape or text (unless the brand file records an exception).
8. Prevent errors before reporting them: autocomplete, accept accents and case, separate the dangerous, undo.
9. Use the genre's conventions (a shop's cart top right, green = right in a game, logo top left).
10. Test with 3 people before arguing taste.

## Spec sheet (every number)

| What | Value | Source |
|---|---|---|
| Type sizes | 12 14 16 18 20 24 30 36 48 (60, 72 covers only) | RUI |
| Body text | 16-18 px on phones; nothing under 12 px | TWT, PT, RUI |
| Line height | body 1.4-1.5; headings 1.05-1.2; never 1 on multi-line | PT, TWT, RUI |
| Line length | 45-75 characters; 90 max | RUI, PT |
| Weights | 400 500 700 800 (800 headings only); nothing thin when small | RUI, HIG |
| Uppercase | one line at most; letter-spacing 0.05-0.12 em | PT, TWT |
| Changing numbers | `font-variant-numeric: tabular-nums` | TWT |
| Spacing | 4 8 12 16 24 32 48 64 96 128 | RUI |
| Radii | 6 12 999 | RUI |
| Shadows | 4 elevation levels, two layers each | RUI |
| Greys | 9-10 warm tones, 50-900 | RUI |
| Text contrast | ≥ 4.5:1; large (24 px, or 18.66 px bold) ≥ 3:1; light and dark | WCAG 1.4.3 |
| Control contrast | input borders, icons, graphics ≥ 3:1 | WCAG 1.4.11 |
| Touch target | 44-48 px recommended; 24 px legal minimum | HIG, MD3, WCAG 2.5.8 |
| Gap between targets | ≥ 8 px | MD3 |
| Keyboard focus | always visible, ≥ 2 px, 3:1, never covered | WCAG 2.4.7/11/13 |
| Response time | < 0.1 s instant; < 0.4 s keeps rhythm; > 1 s loader; > 10 s progress bar | NNG, LUX |
| Animation length | small 100-200 ms; transitions 250-400; large 450-600 | MD3 |
| Easing | enter `cubic-bezier(.05,.7,.1,1)`; standard `cubic-bezier(.2,0,0,1)`; exit `cubic-bezier(.3,0,.8,.15)` | MD3 |
| Flashes | ≤ 3 per second | WCAG 2.3.1 |
| Min width | works at 320 px with no sideways scroll (data tables may scroll) | WCAG 1.4.10 |
| Zoom | 200 % text doesn't break | WCAG 1.4.4 |
| Text spacing | survives line 1.5, letters +0.12 em, words +0.16 em, paragraphs 2× | WCAG 1.4.12 |
| Inputs | ≥ 16 px font (no iOS zoom) | practice |
| Hidden menu levels | 2 max | NNG |
| Buttons in a row | 2 with text or 3 with icons max | HIG |

## 1. Process
- Start from the feature, not the layout. Design in grey first; colour last.
- Be pessimistic: empty states, 2000 items, errors, text twice as long when translated.
- Systematise every value into scales. NDD order: remove noise, pick focus, group, align, repeat, contrast.
- Solve the right problem (ask why). Always: does this bring players?
- Test with 3 people early; ignore colour opinions unless most agree. Resist feature creep.

## 2. Hierarchy and contrast
- Primary, secondary, tertiary, and it shows. Size isn't the only tool: weight and colour.
- Emphasise by de-emphasising competitors. Very different or equal: never "almost".
- Labels secondary or gone ("5-day streak", not "Streak: 5").
- Buttons by importance: one solid primary; secondary outline or soft; tertiary as link.
- ≤ 3 signals per level. No grey text on colour: use a tone of the background hue.
- The HTML tag doesn't set the size.

## 3. Space, grouping, grid
- Proximity: a title is closer to its content than to the previous block.
- Start with too much space and remove. Don't fill the screen; design at 400 px and grow.
- Everything aligns with something; centre only short blocks.
- Repeat the same visual keys across screens and sites. Fewer borders: space, shadow or tint.
- Gestalt: common region, similarity, connection.

## 4. Typography
- Closed scale; px/rem, never nested em. Body ≥ 16 px; nothing < 12 px.
- Judge size by x-height; match x-heights when mixing families.
- Uppercase: open spacing, one line max. Large headings: tighten slightly.
- Two weights in the UI. Bold or italic, never both; underline only for links.
- No faux styles (`font-synthesis: none`), never `scaleX`.
- Tabular numerals for scores, timers, streaks. Left-aligned text, numbers right in tables.
- Sentence case for what is read. Max two families, clearly different.
- Real typography: “ ” « » ’ — – …, non-breaking space between number and unit.
- Words before icons; every icon button has an accessible name.
- Pixel art and sprites at integer scales with `image-rendering: pixelated`.

## 5. Colour
- More shades than you think: greys 8-10, brand 5-10, semantic accents. Defined up front, no ad-hoc lighten().
- Think HSL; rotate hue when lightening/darkening. Pick warm or cool greys and stick to it.
- 4.5:1; if white fails on a light hue, switch to dark text instead of darkening the hue.
- Never colour alone (unless the brand file records an exception). Luminance difference matters most; check in greyscale.
- Warm advances, cool recedes: little red, calm backgrounds.
- Dark mode: dimmed backgrounds, lighter text, less saturation; check contrast in both.
- One colour, one meaning, on every site (same result green/yellow/grey across the family).

## 6. Depth, images, finish
- Light from above: lighter top edge, shadow below; inputs slightly inset.
- Shadows as an elevation system; pressed buttons lose shadow.
- Text over images needs an overlay, tint or soft text-shadow.
- Fix user images with `object-fit` and fixed ratio boxes. Design empty states with an action.

## 7. Motion
- With purpose or not at all; don't animate what is tapped often.
- Duration by size of change (see the spec sheet). Enter decelerating, exit accelerating.
- Never make anyone wait for an animation. Reduced motion: fades instead of movement; no falling particles, no flips.
- Nothing flashing > 3/s; anything moving > 5 s can be paused.

## 8. Navigation and usability
- Don't make me think; billboards, not novels. Mindless clicks beat few clicks.
- Remove half the words, then half again.
- Persistent navigation in the same place. Page title equals the link tapped. "You are here" with two signals.
- Trunk test on any inner page. Home answers "where do I start?".
- Ads never between the main input and its result; no sign-up before the first use.
- Obvious names over clever ones. Accessible is usable. Hidden things don't exist (no hover-only on phones).

## 9. Nielsen heuristics
Visibility of status; match the real world; user control and exits (X, Escape, tap outside); consistency;
error prevention; recognition over recall; flexibility (Enter, arrow keys); minimalist design; help recover
from errors ("We don't know \"Barcelna\". Did you mean Barcelona?"); short help in context.

## 10. Writing
- People scan (79 %). Concise, scannable, objective. Front-load the meaning.
- Error messages next to the field, plain words, what to do, no blame, keep what was typed.
- Links and buttons say what they do. No marketing tone.

## 11. Interaction
- Norman's seven stages; signifiers over affordances (a label on a door is a design failure).
- Natural mapping (↑ = higher). Feedback < 100 ms, proportional. A simple mental model.
- Constraints before errors; be liberal in what you accept (case, accents, punctuation, nicknames).
- Slips vs mistakes: keep "give up" far from "submit", different style, a second step.
- Avoid modes; show them if they exist. Undo beats confirm. Knowledge in the world, not in a toast.
- Design for interruption: resume where left. Progressive disclosure, two levels max.
- Feels fast: skeletons, optimistic UI. Fitts: big targets in thumb reach.
- Sound never the only channel.

## 12. Accessibility (WCAG 2.2 AA)
Contrast for text and controls; everything by keyboard with visible focus not covered by sticky bars;
everything named (alt, labels, icon buttons); announce changes with `aria-live`; zoom, reflow, spacing;
time limits adjustable; targets ≥ 24 px (44 recommended) and drag alternatives; `lang` per language;
help in the same place on every page.

## 13. Psychology and ethics
Visceral, behavioural, reflective levels. Peak-end rule: the win is the peak, the loss ends kind
(answer, "come back tomorrow", countdown). Aesthetic-usability. Jakob's law. Hick: one recommended option.
Flow: hints step from vague to concrete. Goal gradient and Zeigarnik ("3 of 8 steps left").
Serial position. Banner blindness: own notices must not look like ads. Remove extraneous load.
Ethics: streaks that motivate without guilt, no paying to save a streak, no dark patterns.

## Checklist before shipping a screen
Understood in 5 s by a stranger; one focus and one primary button; values from the scales; more space
between groups than within; aligned; 4.5:1 in every theme; nothing by colour alone (brand exceptions aside);
targets ≥ 44 px; response < 100 ms; lenient input; undo or a second step; title matches link and current
mode shown twice; text cut in half twice; works at 360 px and in the longest language; keyboard and
visible focus; everything named; reduced motion removes flips and particles; helpful error messages; no
animation blocks play; tested by someone else.
