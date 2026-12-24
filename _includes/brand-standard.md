ARCHIKAOS is Jordan Billingsley's practice of thinking in public about design technology, AI, and architecture. The brand has one job. To be the calm part of the page.

> Chaos is the medium. Calm is the method.

## The standard in eleven rules

Follow these even if you read nothing else. They hold on every surface.

1. Choose a theme first. **Day** (`ground` #f7f3ea) for reading, web, documents and print, **night** (`ground` #2b2822) for the stage. Never mix them on one surface. One thing may, the essay reader, a day card on a night ground.
2. Use one accent per surface, teal #2f6d63 by day, lamp yellow #e6db74 by night. The only exception is KAOS in the wordmark.
3. Never set yellow text on a pale ground. It is 1.3:1.
4. Set headlines in GFS Neohellenic, long reading in Newsreader, interface in Archivo, notes and labels in JetBrains Mono.
5. Copy the A and the wordmark from the files. Never redraw or retype them, and never use the A as a letter.
6. Light one word in a sentence, never two.
7. Say one idea per slide, one solid button per view, one fault per grid.
8. Write as Jordan, in first person, in short plain sentences.
9. Use no em dashes, no exclamation marks, no semicolons and no emoji.
10. Keep text at 4.5:1 or better, and never signal anything by color alone.
11. Keep motion slow, self-settling and off under reduced motion.

When rules collide, resolve them in this order. Legible, true, calm, consistent, clever.

## The idea

Architecture plus chaos, spelled with a K for the Greek. Something is always coming apart, and the response is a choice. Every design decision carries that tension. A strict grid with one slip, a warm page with one accent, a serious argument with a dry aside.

The A is a mountain. Its left face is in the light and its right face is in shade. By day the light is teal, by night it is a lamp. The shaded face, `mark-shade`, is the same gray in both, because the light changes and the mountain does not.

## The Greek roots

The name is two Greek words. Know what they mean before you write about them.

- **Archi** is *arkhi-*, chief, as in *arkhitekton*, the chief builder. Its close relative *arkhe* means a beginning.
- **Kaos** is *khaos*, and it did not first mean disorder. It meant a gap, a chasm. In Hesiod's *Theogony* it is the first thing that comes to be, before the earth itself.

So the name can be read as the builder at the gap. Chaos is not the mess that ruins the work. It is the open space the work begins from, which is why it can be met with calm.

Let the roots shape the structure, not the decoration.

| Greek source | Where it lives |
|---|---|
| Letters cut in stone with even strokes | The wordmark and the display face |
| The broken crossbar of the inscriptional A | Both As in the wordmark |
| *Stoikhedon*, one letter to each cell of a grid | The stacked wordmark and fault grid |
| *Khaos* as a gap | The empty cell, the slip in the grid, the open foot of the A |

- Tell a myth only when it carries the argument, in a sentence or two, and get it right. Name the ancient source when you can.
- Be exact about spelling. In Greek the word begins with chi, and *khaos* is the older way of writing that sound in English. The K is a nod to it, so do not claim that the Greek word starts with a kappa.
- Never use columns, temples, laurels, key patterns, togas, marble busts or thunderbolts.
- Never use Greek letters as lookalikes, such as a sigma for an E or a lambda for an A. Real Greek words set in Greek are welcome, and the display face contains the alphabet.

## The mark

Use the logo files listed under Files at the end. When you cannot load a file, paste this exactly and swap only the first fill.

```html
<svg viewBox="0 0 126 148.3" role="img" aria-label="ARCHIKAOS">
  <!-- lit face: #2f6d63 by day, #e6db74 by night -->
  <path fill="#2f6d63" d="M0 148.3 20.8 148.3 70.1 0 49.4 0Z"/>
  <path fill="#76725f" d="M70.1 0 77.9 0 126 148.3 106.7 148.3 63.5 19.9Z"/>
</svg>
```

| Situation | Use |
|---|---|
| First appearance, share card, title slide, letterhead | `lockup-day` or `lockup-night` |
| Square or tall space, poster, sticker | `stacked-day` or `stacked-night` |
| Website hero | Wordmark alone, at full size |
| Slide corner, avatar, document footer | Mark alone |
| One ink, engraving, a partner's strip of logos | `-ink` or `-paper` version |

## Color

Take colors by role from `tokens.json`, never by eye. `ink` leads, `body` runs, `dim` supports, `faint` labels.

| Role | Day | Night |
|---|---|---|
| `ground` | #f7f3ea | #2b2822 |
| `ink` | #23262b | #f7f3ea |
| `body` | #33363b | #e4decf |
| `dim` | #655f55 | #b8b1a3 |
| `faint` | #716a5e | #ada695 |
| `accent` | #2f6d63 | #e6db74 |
| `mark-shade` | #76725f | #76725f |
| `kaos` | #2f6d63 | #7fc2b5 |

- Keep the accent under about a tenth of the surface. The night margin column is the one large field of yellow.
- `trace` and `line` are decoration. Text never uses them.
- Show code in `ink`, comments in `faint`, the important token in `accent`. The orange, pink, violet, blue and green of the older slides are retired.
- State success and failure in words. Do not add green or red.
- For charts, use `accent` for the series that matters and `faint` for the rest, and label lines directly.

## Type

| Family | Job | Weights | Fallback |
|---|---|---|---|
| GFS Neohellenic | Headlines, the lit word, Greek words | 700, 700 italic | Gill Sans, then Trebuchet MS |
| Newsreader | Essays, epigraphs, asides | 400, 500, 400 italic | Georgia |
| Archivo | Interface, slide lists, forms | 400, 500, 600 | Arial |
| JetBrains Mono | Labels, metadata, the margin | 400, 500 | Consolas |

All four are free under the Open Font License and served by Google Fonts. In PowerPoint or Word, install them or use the fallback. Never substitute Impact, Inter or Times New Roman.

GFS Neohellenic is the Greek Font Society's revival of New Hellenic, a 1927 typeface modeled on a Greek type first used in Venice in 1492. It carries the Greek voice in titles so that the reading text can stay plain.

- Use it at 24px or larger, in lines short enough to say in one breath. Never set a paragraph in it.
- Its word spaces are wide. Tighten them with `word-spacing: -.14em`, which `components.css` already does.
- Essays stay in Newsreader. Do not trade reading comfort for theme.

- Headlines are sentence case. Capitals belong to the wordmark, mono labels and a lit word. Titles of works (essays, talks, series) keep their title case, and a Title: Subtitle colon is fine there.
- Small interface copy may run lowercase and quiet ("essays, in order", "yours to write in"). Section headlines stay sentence case.
- Set text flush left. Center only a single short statement.
- Body measure is 62 characters for essays, 66 elsewhere. Text never goes below 12px on screen or 9pt in print.

## Voice

Calm, curious and specific. Jordan is thinking alongside the reader, and every position is a working position.

- Write "I" for Jordan and "you" for the reader. Use "we" for the profession, never for a company.
- Prefer a short sentence, then a shorter one. Fragments are welcome when they land a point.
- Name real things. "The template three people understand and one person trusts" beats "inefficient workflows".
- Turn on a contrast, then stop. "The machine speaks with the voice of everyone. Our work is answering as someone."
- End on a question the reader has to answer about themselves.
- Put asides in parentheses. Use contractions. Joke dryly, and never at someone's expense.
- Promise only what Jordan does. A reply, no ads, no noise, unsubscribe anytime.
- Avoid colons and semicolons in prose. Where a colon would land a point, let a period do it and follow with a short fragment. Label pairs, ratios and titles of works are fine.
- Keep essays timeless. No product names, book titles, author shout-outs or trend vocabulary in an essay body. Those belong in a social post.
- Social posts run looser. On LinkedIn an exclamation mark, an ellipsis or a quoted objection is allowed. Everything else here still holds.

| Write | Instead of |
|---|---|
| Send the chaos | Submit |
| No noise. Unsubscribe anytime. | We respect your privacy! |
| This page doesn't exist, or it wandered off. | Error 404: Page not found |
| I'm curious about yours. | Reach out to learn more. |

Never write game-changer, revolutionize, unlock, seamless, cutting-edge, leverage as a verb in new copy, "in today's fast-paced world". Do not predict doom, and do not sell calm as a product.

Standing lines, to be used word for word.

- Tagline: Meeting chaos with calm.
- Mantra: Chaos is the medium. Calm is the method.
- Descriptor: Writing on design technology, AI, and the practice of architecture, by Jordan Billingsley.
- Promise: Calm responses to chaos.
- Brand line: Sharing thoughts, no ads.

## Devices

Three habits run through both the older talks and the website. They make a page recognizable without a logo.

- **The lit word.** A quiet sentence with one word in the accent. See Lit word.
- **The margin.** A mono note beside the statement. See Margin.
- **The strike.** A cliché crossed out in public. See Strike.

Use one device per view and at most two in a piece. The fault grid is the only background.

Essays carry three devices of their own, used only inside an essay body and at most one per essay at its conceptual center. An essay's title lit word does not count toward the limit.

- **The crescendo.** A key line at full voice in the display face, trailing into two fading echoes in Newsreader italic. The echoes are decoration and hidden from assistive technology.
- **The tenseline.** Three words along a flow band that swells at the present, presence drawn as thickness.
- **The quote stack.** Parallel personas, each a role plus "who" plus the behavior being summoned.

In running essay text, a series word may be lit at body size. It is the one sanctioned exception to the 24px floor of the lit word.

### The goat

The goat is Jordan's personal sign, not the brand's mark. It appears hidden and sparing, as the favicon, the mark on small utility pages, and goats tucked into the site for readers to find. It never stands beside the A, never replaces it, and never appears on a share card, slide or document.

## Layout and surfaces

Build from the spacing tokens on a 1080px column with `space-5` gutters. Leave space before adding a line, and add a line before adding a box.

| Surface | Theme | Notes |
|---|---|---|
| Website | Day | Wordmark hero, fault grid behind it, cards on `ground-lift` |
| Essay | Day card on a night ground | `essay` style, one accent, one question at the end |
| Keynote | Night | Slide layouts, margin allowed |
| Workshop, handout, shared PDF | Day | Slide layouts or document |
| Document or proposal | Day | Mark in the footer, GFS Neohellenic title, Archivo or Newsreader text |
| Share card, 1200 x 630 | Day | Lockup, tagline, fault grid at the right |
| Email | Day | Plain text first. Name, then archikaos.com. No image signature |

Images are real. People, buildings, drawings, screens. No stock handshakes, glowing brains, robots or generated people.

## Icons

There is no icon set. Use words, and these characters as glyphs. ↗ leaves the site, ↑ and → move within it, ✕ closes, ✓ confirms, · separates. Give each a text label.

## Motion

Color changes take .25s. Content arrives once, over .6s, rising 12px. Nothing loops, bounces or competes with reading. Under `prefers-reduced-motion`, show the settled state at once.

The website hero is the one exception. Its fault grid grows restless while the visitor is idle, the KAOS letters fall, and the system heals and goes to sleep. It runs only once per idle spell, always settles by itself, and holds still under reduced motion.

## Accessibility

- Text is 4.5:1 or better, control borders and focus rings 3:1 or better. Every text role above meets this on `ground`, `ground-lift` and `card` in its theme.
- Targets are at least 44px. Focus is always visible.
- Decorative grids and textures are hidden from assistive technology. Meaningful images have alt text that says what matters.
- Headings run in order, links make sense out of context, and struck text still reads as a sentence.

## Working as an agent

1. Pick the surface in the table above. It decides the theme.
2. Load `tokens.css`, then `components.css`, and set `data-theme` on the root. Without files, use the hex values printed here.
3. Read the component's guidelines, under Components, before building it.
4. Draft the copy from what Jordan has written or said. Do not invent biography, clients, results, quotes or dates.
5. Check your output against the list below, then say plainly what you could not follow.

Ask Jordan before you change the mark, add a color, font or device, publish or send anything, or speak for Jordan on a new subject.

Before you hand over, confirm each one.

- One theme, one accent, one solid button.
- Every color is a token and every font is one of the four.
- The mark and wordmark are copied, uncrowded, and the A is not a letter.
- Any Greek word, date or myth is accurate, and nothing is a costume.
- No em dash, exclamation mark, semicolon or emoji anywhere, including comments, `alt` and `aria` text.
- Text meets its size and contrast floors.
- The piece still works in grayscale, with motion off, and read aloud.

## Components

Class names refer to `components.css`.

### Mark

The A is a ridge in two strokes, a lit left face and a shaded right face, with no crossbar and a flat summit.

Use it alone wherever the full name already appears nearby or will not fit, such as slide corners, avatars and document footers.

- Day uses `mark-lit` teal, night uses `mark-lit` lamp yellow. `mark-shade` never changes.
- Clear space is half the mark's width on every side. Minimum height is 16px on screen, 6mm in print.
- For one-color printing, engraving or stamping use `a-ink.svg` or `a-paper.svg`.
- Never add a crossbar, close the base, outline it, tilt it, mirror it, recolor one face, or place it on a photo without a solid ground behind it.
- Never use it as the letter A inside a word, including ARCHIKAOS.

Provide: a height through `--ak-mark-h` and a parent with `data-theme`.

Class: `.ak-mark`, or the image files.

### Wordmark

The name, drawn as if cut in stone. ARCHI in `ink`, KAOS in `kaos`, every letter in even strokes that widen where the chisel would stop.

The broken crossbar on both As comes from Greek inscriptions of the last centuries BCE. It is also a valley between two slopes. The small round O and the wide C and H come from the same source.

- The wordmark is artwork, not a font. Use the SVG files. Never retype it in the display face.
- **Lockup:** the mark stands left, 1.6 times the letter height, on the same baseline.
- **Stacked:** each letter holds one cell of a square grid, the way Greek masons set official texts. The second line leaves the fifth cell empty. *Khaos* first meant a gap, so keep it empty. Use the stack for square and tall spaces.
- Clear space is the width of the letter H on every side. Minimum width is 96px on screen, 25mm in print.
- In sentences write ARCHIKAOS in capitals, in the surrounding font and color. The address is archikaos.com, lowercase.
- Never add a space or hyphen, set KAOS in the lamp yellow, or swap in other Greek letters.

Provide: a height through `--ak-wordmark-h` and a parent with `data-theme`.

Class: `.ak-wordmark`, or the image files.

### Lit word

A sentence held in `faint`, with exactly one word lit in `accent`.

This is the signature device. It carries the essay titles and it carried the older slides, where each section lit the next phrase of the same sentence.

- Light one word or one short phrase. To move through a sentence, repeat it and light the next part.
- The lit word is also italic or in capitals, so the emphasis survives without color.
- Use it at 24px or larger, for a sentence the reader already half knows.
- The lit part does not wrap. If it is too long to hold on one line, light less of it.
- Never light two parts at once and never give parts different colors.

Class: `.ak-lit`, with the lit word in `<b>`.

### Margin

A narrow column in JetBrains Mono for the aside that explains, qualifies or questions the main statement.

- Wrap the note in `/*` and `*/` on slides and in technical documents. On the website, leave the comment marks off.
- Keep it to 30 words. The main column must stand without it.
- By night the column is lamp yellow with `margin-ink`. By day it is `card` with an accent rule on its inner edge.
- Never put the main point, a source the reader needs, or a call to action here.

Class: `.ak-margin`.

### Strike

A tired phrase left readable with an accent line through it, and the better word beside it.

- Strike clichés and labels, never a person or a group.
- One per page or per talk section. The joke needs the contrast.
- Keep the struck words in the text for screen readers and make the sentence make sense when both are read. Use `<s>` when the correction carries meaning.

Class: `.ak-strike`.

### Fault grid

A 60px grid that is calm everywhere except along one shallow fault.

It is the brand's only background pattern. Order, with one honest slip. The grid is the one Greek masons used to set letters. The slip is the gap that *khaos* first named.

- One fault per surface, tilted about 10 degrees, displaced 15px at most, off to one side of the text.
- Lines in `line`, resting nodes in `trace`, displaced nodes in `accent`.
- Fade it out behind body text. Mark it `aria-hidden`.
- If it moves, it moves slowly, it settles by itself, and it holds still under reduced motion.

### Button

A pill that says what will happen, in two to four words.

- One solid button per view. Everything else is ghost or a text link.
- Copy starts with a verb. Get essays, Send the chaos, Invite me to speak. Never Submit, Learn more or Click here.
- At least 48px tall. Keep the focus ring, 3px solid `accent`, 3px offset.

Provide: the text and a real `href` or `type`.

Class: `.ak-btn`, or `.ak-btn.ghost`.

### Field

A labeled input on `card` with an `edge` border.

- The label is always visible above the field. The placeholder is an invitation, not the label.
- Text is 16px or larger so phones do not zoom.
- Mark what is optional. State privacy in one plain line below. "Goes straight to Jordan. Never shared, never spammed."

Class: `.ak-field`.

### Slide

A 1920 by 1080 stage with the statement on the left and an optional margin on the right.

- The stage is 1456px wide and the margin 464px. Without a note, drop the margin and let the statement keep its left edge.
- Dark rooms and keynotes use night. Bright rooms, printed handouts and shared PDFs use day. One theme per deck.
- One idea per slide. Text floors are 48px on the stage and 28px in the margin.
- The mark sits bottom left at 83px tall. A small corner tick sits top left. No footer, date or slide number on stage.
- Photos of people are circles without borders. Other images are square-cornered and stand alone on the ground.
- No bullets that fly in. Reveal by repeating the slide with the next line added.

Provide: a title, line or list for `.stage`, the inline mark, and optionally `.ak-margin`.

Class: `.ak-slide`.

## Files

Everything sits under `https://archikaos.com/brand/`.

| File | What it holds |
|---|---|
| [standard.txt](https://archikaos.com/brand/standard.txt) | This standard as plain Markdown |
| [tokens.css](https://archikaos.com/brand/tokens.css) | Colors for both themes, spacing, radii, and type styles as `.ak-t-<name>` classes |
| [tokens.json](https://archikaos.com/brand/tokens.json) | The same values as data, each with a usage note |
| [components.css](https://archikaos.com/brand/components.css) | Styles for the components above. Load it after `tokens.css` |
| `logo/a-*.svg` | The A alone |
| `logo/wordmark-*.svg` | The name alone |
| `logo/lockup-*.svg` | The A with the name |
| `logo/stacked-*.svg` | The name in two rows on a grid |

Each logo comes in four versions. `day` for pale surfaces, `night` for dark ones, and `ink` or `paper` for a single color. For example, `logo/lockup-day.svg`.

Load the fonts from Google Fonts.

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=GFS+Neohellenic:ital,wght@0,400;0,700;1,400;1,700&family=Newsreader:ital,wght@0,400;0,500;1,400&family=Archivo:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">
```
