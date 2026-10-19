# The Checks

Three automatic checks run before you see a slide, and one more after export. Each prints only what's wrong
(`-v` prints everything), so a clean run is short.

```mermaid
flowchart LR
    E["edit a slide"] --> L["convey lint<br/>can PowerPoint draw it?<br/>is it readable?"]
    L --> C["convey check<br/>does every number trace?<br/>does the slide match the story?"]
    C --> K["convey look<br/>pictures to look at"]
    K --> E
    K --> X["convey export<br/>did PowerPoint draw<br/>what you approved?"]
```

## `convey check`: the evidence

Runs on the whole deck folder. Six checks:

| Check | Makes sure that |
|---|---|
| structure | The brief, evidence and storyboard match their schemas, IDs are unique, and each slide's content fits its pattern |
| claims | Every claim a slide cites exists. Only covers, closings, sections, agendas and photo slides may cite none |
| sources | Every observed number appears in its source file, at its locator |
| derived | Every derived claim has a script, its inputs exist, and the script still prints its numbers |
| numbers | Every number shown on a slide (text, chart data, speaker notes) traces to a cited claim, is a date, or is marked as not a claim |
| bindings | Every bound slide text equals its storyboard field |

It also prints the headline chain (when it changed), the gaps that could reverse the conclusion, what wasn't
supplied, and, every time, what code can't judge.

```
PASS  structure
PASS  claims
PASS  sources
PASS  derived
PASS  numbers
PASS  bindings
...
Not checked by code (judgment, for the agent's rubric and the person's review): whether a claim overstates
cause, readiness or money; whether a chart's encoding is honest; design quality.
check passed: 0 of 6 checks failed
```

It reads numbers the way people write them: "$83 billion" is 83e9, "$340K" matches a claim kept in thousands, a
spelled-out "three" in a source matches a "3" on a slide, and years are dates, not figures. In testing it refused
all 8 number errors planted in a deck.

## `convey lint`: conversion and layout

Runs on the slides. It refuses anything PowerPoint can't draw as a native object, and the layout problems a
browser hides but PowerPoint shows:

- elements outside the rulebook (`reference/rendering/`)
- text that runs past the top or bottom of its box, or past the edge of the panel it sits in
- text over other text, and text under a box painted on top of it
- text sitting on the template's own drawn marks (a layout's printed "01 02 03", a logo)
- text over a chart's axis labels, and a chart category label wider than its column (PowerPoint would turn or cut it)
- a headline that ends past the template's title placeholder
- icons drawn smaller than 32 px

## Design lint: readability and rhythm

Lint also refuses design problems code can measure, from `reference/design/lint.md`:

| Problem | The rule |
|---|---|
| **contrast** | At least 4.5:1, or 3:1 for large text, measured on the slide's real pixels with the words hidden, at the worst tenth of the background under each line. A picture or a fade in the template counts |
| **small** | Live deck: 18 px for anything the room must read, 16 px for labels and sources. Read-ahead: 16 and 14 |
| **crowded** | About 60 words on a live slide, 120 on a read-ahead, not counting labels and sources |
| **color** | Signal, data or muted type straight on the template's own background |
| **rhythm** | The same design three slides in a row |

Text in the template's own placeholders keeps the template's size and color (the company chose them), so only
contrast applies to it. `convey lint --no-design` checks conversion only, for a deck in the middle of a redesign.

### A real refusal

Moving the demo deck onto a narrower template, lint refused one slide:

```
REFUSED  08-s-8-chart.html
    headline: text box overlaps kicker's text box by 152x4px: move one, or mark a deliberate overlap with data-overlap
    kicker: text runs past the top edge of the panel it sits in (panel): give it room or less text
    takeaway: text runs past the top edge of the panel it sits in (panel): give it room or less text
    caveat: text runs past the bottom edge of the panel it sits in (panel): give it room or less text
    design: kicker: "The takeaway" is the brand's signal straight on the template's background; color type goes only on a fill the slide paints (a panel, a band), else ink or body
12 slides in deck/slides: 11 pass, 1 refused
```

The fix shrank the panel's type, which tripped the size rule on the next run:

```
REFUSED  08-s-8-chart.html
    design: caveat: "One deck and one agent; the project's au…" is 16 px; text the room must read on a live slide needs 18 px
```

One more edit and all 12 passed. The finished slide is on [Patterns and Design](Patterns-and-Design).

## `convey look`: pictures for the assistant

Lint and check don't look at a slide. `convey look` draws every slide at full size, plus a contact sheet, so the
assistant looks before you do. It lists only the pictures that changed since the last look.

```bash
convey look my-deck/slides -o my-deck/build/look
```

![The contact sheet: all 12 slides of the demo deck, small](images/slides-contact-sheet.png)

## What code can't judge

No check here can tell whether a claim overstates cause, readiness or money, whether a chart's encoding is honest,
whether one hero stands out, or whether the design is good. Lint also can't see two lines inside one text box
overlapping, a caveat running into a diagram, or a date split across lines. Those stay with the assistant's own
look at every slide and with your review in the [studio](The-Review-Studio). Convey prints that limit every time
`check` runs, so nobody mistakes a pass for a verdict.

## After export

The [fidelity report](Export-and-the-Fidelity-Report) is the fourth check: it grades each slide as PowerPoint
really draws it against the version you approved.
