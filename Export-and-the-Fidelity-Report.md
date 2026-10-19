# Export and the Fidelity Report

Export turns the approved HTML slides into a native, editable PowerPoint file on your template. Then, where
PowerPoint is installed, it has PowerPoint draw the whole deck and grades every slide against the version you
approved in the browser.

```bash
convey export my-deck/slides --brand acme -o my-deck/build/deck.pptx --pdf
```

```
12 slides -> deck/build/deck.pptx, speaker notes on 12
  yellow     08-s-8-chart.html  (text sits up to 2.52 px off (takeaway))
12 slides vs PowerPoint 16.114: 11 green, 1 yellow -> deck/build/report.html
PDF (PowerPoint's own, the one graded above) -> deck/build/deck.pdf
```

## What's in the file

Text boxes, shapes, lines, connectors, pictures and charts, all as native PowerPoint objects your team can click
and edit. Each slide lands on the template's own layout for its pattern, with its text in the layout's
placeholders, so the template's logo, footer and slide master stay in charge. Each slide's storyboard `notes`
become its speaker notes. A chart comes with its own data sheet, so "Edit Data" works in PowerPoint.

![Slide 8 as PowerPoint draws it](images/slide-08-as-powerpoint-draws-it.png)

*Slide 8 of the demo deck, drawn by PowerPoint from the exported file.*

## How the report grades a slide

```mermaid
flowchart LR
    H["Approved slide<br/>(HTML)"] --> B["Browser's PDF<br/>of the slide"]
    H --> X["export"] --> P[".pptx"] --> PP["PowerPoint's PDF<br/>of the deck"]
    P --> W["1. Every word<br/>present in the file?"]
    B --> T["2. Words compared<br/>position, line breaks,<br/>font, size"]
    PP --> T
    B --> D["3. Pixels compared<br/>plus 'spots': small<br/>missing objects"]
    PP --> D
    W --> G{"Grade"}
    T --> G
    D --> G
    G --> GR["🟢 green"]
    G --> YE["🟡 yellow"]
    G --> RE["🔴 red"]
```

Both PDFs are drawn by the same macOS PDF engine, so smoothing is the same on each side, and the words are read
from the PDFs themselves. The thresholds are the ones the project's test bench uses:

| Grade | Means | For example |
|---|---|---|
| 🟢 **Green** | The same within tolerance | Every word present, text within 2 px, under 0.05% of pixels differ |
| 🟡 **Yellow** | A small difference worth a look | Text 2 to 4 px off, 0.05% to 0.5% of pixels differ, or a conversion note |
| 🔴 **Red** | A visible difference, named | A missing word, a different line break, another font or size, text more than 4 px off, a spot that looks different, or more than 0.5% of pixels |
| **Blocked** | Lint refused the slide | Export refuses such slides unless `--force` |
| **Not tested** | PowerPoint isn't installed | Only the word check ran. Never reported as a pass |

Every line in the report names the element it's about ("text sits up to 2.52 px off (takeaway)"), and every
changed pixel is attributed to the smallest element over it.

## The report

The top of the report gives the summary line and what it does and doesn't check. Each slide gets a card with its
grade, its measurements, and three pictures: the browser's drawing, PowerPoint's, and a difference map.

![The export report: summary line and the first slides, all green](images/export-report.png)

A yellow, from the same deck. The takeaway panel's text sits 2.52 px lower in PowerPoint; the difference map shows
it in red:

![A yellow slide in the report, with its difference map](images/export-report-yellow.png)

When a slide comes back red, the assistant opens its difference map, finds the cause (the report names the
element), fixes the slide or tells you it's a limit, and exports again. Export itself prints only the slides that
aren't green; `-v` lists them all.

## PDF

`--pdf` saves PowerPoint's own PDF of the deck beside the `.pptx`. That's the PDF the report graded, so it matches
what you approved in the browser.

## Deliver

```bash
convey deliver my-deck
```

Copies the deck, its PDF and the report (with its pictures) into `~/Downloads/<the brief's title>/`, each named
after the deck, so the only copy never sits inside the project's `build/` folder. For the demo deck:

```
~/Downloads/Convey - decks your numbers can stand behind/
  Convey - decks your numbers can stand behind.pptx
  Convey - decks your numbers can stand behind.pdf
  Export report.html
  report/            the report's pictures (browser, PowerPoint, difference map per slide)
```

`--to FOLDER` delivers anywhere else. Deliver refuses a deck you haven't approved, unless `--force` (a draft).

## Options worth knowing

| Option | Does |
|---|---|
| `--no-template` | A blank deck instead of the template (with `--brand`) |
| `--numbers` | Show the layout's slide numbers |
| `--no-report` | Skip PowerPoint and the comparison |
| `--report PATH` | Write the report somewhere else |
| `--force` | Export slides that fail lint too |
