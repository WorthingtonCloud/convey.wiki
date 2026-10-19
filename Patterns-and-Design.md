# Patterns and Design

A **pattern** is a kind of slide, picked by what the audience must see: one big number, a trend, a choice between
options. A **variant** is one design of that pattern, picked by the shape of the content and the template.
Convey ships 20 patterns and 56 designs, all drawn with the Brand Profile's colors, fonts and layouts only.

## From story to slide

```mermaid
flowchart LR
    Q["What must the viewer see?<br/>(the slide's audience question)"] --> P["Pattern<br/>e.g. chart"]
    S["The shape of the content<br/>how many items, how long"] --> V["Variant<br/>e.g. takeaway"]
    P --> V
    V --> L{"Which kind?"}
    L -- default --> D["The template's own layout<br/>its placeholders filled"]
    L -- title-only --> T["Template's title, logo, footer<br/>the variant's grid underneath"]
    L -- full-bleed --> F["Paints its own ground<br/>for a few moments only"]
```

- **The default** lands on the template's own layout for that pattern, with its placeholders filled. Closest to
  what the company's own slides look like.
- **Title-only variants** keep the template's title, logo and footer and draw their own grid under the title. Most
  of a deck should be these or the defaults.
- **Full-bleed variants** paint their own ground over the whole slide, for moments: a cover, a part opener, a
  statement, a quote, the closing. The headline still sits in the template's title placeholder, so it stays the
  slide's real title in PowerPoint's outline and accessibility check.

## The 20 patterns

| Pattern | The question it answers | Designs |
|---|---|---|
| `agenda` | What will this cover, and where does the talk stand? | `numbered`, `rail` |
| `before-after` | What changed? | `arrow-row`, `two-panels` |
| `chart` | What does the trend, the ranking or the split show? | default, `keyed-labeled`, `ranked-bars`, `takeaway` |
| `closing` | What should I do now? | `call-to-action`, `echo` |
| `comparison` | How do the options differ, and which one does the evidence favor? | default, `criteria-table`, `verdict-panels` |
| `cover` | What is this deck, and what will I be asked? | default, `color-block` |
| `diagram` | How does it work, step by step? | default, `layers` |
| `executive-summary` | What do I need to know if I read only this slide? | default, `answer-first`, `numbered-columns` |
| `giant-number` | How big is it? | default, `number-left`, `number-top`, `pair` |
| `key-finding` | What is the one thing to remember? | default, `evidence-panel`, `icon-led` |
| `kpi-row` | How are the few numbers that matter doing? | default, `hero-and-supporting`, `tiles` |
| `matrix` | Where does each thing land on two questions? | `axes`, `quadrants` |
| `options` | What are the choices, and how do they differ? | default, `cards-on-baseline`, `pick-highlighted`, `rows` |
| `photo-led` | What should this feel like? | `bleed-bottom`, `framed`, `wash-left` |
| `quote` | Who says so, in their own words? | `hanging-mark`, `panel` |
| `scorecard` | Which of these held up? | `ledger`, `tally`, `tiles` |
| `section` | Which part of the argument starts here? | default, `hero-fade`, `number-band` |
| `statement` | What is the one sentence to remember? | `centered`, `color-field`, `with-proof` |
| `steps` | What do I do, in what order? | `row`, `two-rows`, `vertical` |
| `timeline` | What happened, or what happens when? | default, `milestones`, `phases` |

Each pattern's folder (`patterns/<id>/pattern.md`) lists what every design needs and where its limits are, such as
how many items fit or how long a value can be at display size.

## Three of them, on a stock theme

**steps / row**: five steps, three of them sign-offs.

![A steps slide: five numbered columns](images/slide-04-steps.png)

**giant-number / default**: one number, at display size, with its source underneath.

![A giant-number slide reading 216/216](images/slide-07-giant-number.png)

**chart / takeaway**: a native chart on the left, a raised panel saying what to take from it on the right.

![A chart slide with a stacked bar chart and a takeaway panel](images/slide-08-chart.png)

## Design rules

The rules live in `reference/design/`. The ones that matter most:

- **One hero per slide.** One thing the eye lands on first: a number, a statement, a chart, or one filled panel.
  Everything else is quieter, meaning smaller and in the body color, never lighter or see-through.
- **A type scale.** 18 px and up for anything the room must read, 16 px only for labels and sources. Each level
  about 1.5 times the one below.
- **Color blocking.** Colors are used by role: ground, raised, ink, body, muted, rule, signal and five data
  colors. Colored type only on a fill the slide painted, never straight on the template's background (which may be
  a picture or a fade).
- **Deck rhythm.** Vary the shape with the argument, never the same design three times in a row. Full-bleed
  moments are rare: about one slide in five on a company template.
- **The closing asks.** End on what to do next, never on "Questions?".

`convey lint` enforces the ones code can measure. See [The Checks](The-Checks).

## Icons and diagram parts

`assets/` holds 81 line icons and a set of diagram parts (arrows, elbows, curves, braces, brackets, steps,
callouts, chevrons), drawn in the template's colors and exported as native shapes.

```bash
convey assets find growth          # which icons stand for a word
convey assets show growth          # an icon as inline SVG, ready for a slide
convey assets part arrow key=value  # a diagram part as slide HTML
convey assets gallery -o all.html --brand acme
```

## What converts to PowerPoint

Slides are HTML, but only HTML that becomes a native PowerPoint object is allowed: text boxes, shapes, lines,
connectors, pictures and charts. The rulebook in `reference/rendering/` lists exactly what converts. A few limits
worth knowing:

- slides are 1280 × 720 (16:9)
- one font family per slide
- no tables yet (the criteria-table and scorecard designs lay rows out as text and shapes instead)
- no italic, underline, links, superscript or subscript in exported text
- charts carry no built-in value labels; labels are text placed over the bars, so they match the browser exactly
