A Brand Profile is what Convey knows about one company template: its colors, fonts, layouts, placeholders, logo
and footer, plus the calls you made about anything it had to guess. It is built once per template and reused by
every deck after that.

It lives in `~/.convey/brands/<name>/` (or anywhere you like with `--out DIR`):

```
brand.json         everything read from the template, with where each value came from
tokens.css         the same values as CSS variables, which every slide uses
flags.md           what needs your call
brand-sheet.html   one page to look at it all
assets/            pictures from the template, and layout pictures from render
calibration/       how PowerPoint sets each font (after calibrate)
template.*         a copy of the template itself (.potx, .pptx or .thmx)
```

## The steps

```mermaid
flowchart LR
    T["template<br/>.potx .pptx .thmx"] --> I["ingest"]
    I --> R["render<br/>(PowerPoint)"]
    R --> F["flags.md<br/>+ brand sheet"]
    F --> S["settle<br/>one call at a time"]
    S --> F
    S --> A{{"🔒 approve"}}
    A --> C["calibrate<br/>(PowerPoint)"]
    C --> D["ready for decks"]
```

**Ingest** reads the template's theme, master and every layout. It records each color's source (theme slot, master
style or derived), each font and whether the browser can see it, every placeholder's position and type style, and
which layout each slide pattern should land on.

```bash
convey brand ingest company.potx --name acme
```

**Render** asks PowerPoint to draw every layout, so the brand sheet shows real slides instead of swatches. It also
measures the color actually under the content area, which matters when a template draws a picture or a fade. It
decides nothing on its own.

```bash
convey brand render acme
```

**Flags** are the things Convey guessed, or the things only you can decide. The assistant walks you through them a
few at a time. Typical flags:

| Flag | The question |
|---|---|
| `signal` | Which color means "this is the thing"? (A guess from the theme's first accent) |
| `raised`, `muted`, `rule` | The card fill, quiet text and line colors, where the template doesn't name one |
| `binding-<pattern>` | Which of your layouts a slide pattern should use, for example key findings on "Title Only" |
| `background` | The template draws a picture or a fade: which color should slides assume is under the text? |
| `plate` | The background can't carry small text, so content sits on a panel. Keep it, or turn it off |
| `pictures` | Which picture is the logo, or `none` |
| `narrow` | The content area is tight for some designs. Confirm, or widen the margins |

**Settle** records each call. A bare ID confirms the value as it stands; `ID=VALUE` sets it:

```bash
convey brand settle acme signal raised=#383838 binding-key-finding="Title Only" pictures=none
```

Settled values survive a re-ingest, so you never answer the same question twice. Any brand color can be settled
this way, with or without a flag, and so can `headline-size=N`, `plate-color=#RRGGBB`, `margin-left=N` and
`margin-right=N`.

**Approve** is the first of the three sign-offs. Nothing marked "inferred" is used until you confirm it.

```bash
convey brand approve acme --by "Your Name"
```

**Calibrate** measures where PowerPoint puts each font's lines, how wide it sets each size, and where it puts chart
labels. It draws a few hundred test boxes in PowerPoint and fits the results, so the browser's drawing and
PowerPoint's land within a pixel or two. `--width-only` re-measures widths and chart labels only.

```bash
convey brand calibrate acme
```

## The brand sheet

One page shows the whole profile: the flags still open, every brand color with where it came from, the theme's own
slots, the fonts, which layout each pattern uses, and every layout as PowerPoint draws it, with its placeholders
outlined in blue.

![The brand sheet for the dark demo template, top of the page](images/brand-sheet-top.png)

The light version of the same template, read the same way:

![The brand sheet for the light demo template, top of the page](images/brand-sheet-light-top.png)

<details>
<summary>The full brand sheet (long image)</summary>

![The full brand sheet for the dark demo template](images/brand-sheet.png)

</details>

If your assistant can't open a browser, it can still look at the sheet:

```bash
convey look --full ~/.convey/brands/acme/brand-sheet.html -o some-folder
```

## Things worth knowing

- **Fonts installed only inside Office** (some Office themes use fonts that live inside the PowerPoint app) are
  invisible to the browser. Ingest flags them. Install the font on the computer before designing.
- **Without layout pictures** (no PowerPoint, or render skipped), slides miss the template's own art and the
  export report grades every slide red. Run `convey brand render` and compose again.
- **One profile per template.** Two templates from the same company are two profiles. [Restyle](Restyle) moves an
  approved deck from one to the other.
