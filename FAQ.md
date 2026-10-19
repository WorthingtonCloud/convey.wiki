Straight answers, including the ones about what isn't done yet.

## Platform

### Does it work on Windows?

**Not yet.** The browser lookup and the PowerPoint check are Mac-only today, and Windows PowerPoint has never been
measured. The `.pptx` Convey writes is a standard PowerPoint file and opens on Windows, but nobody has measured
whether Windows PowerPoint places text exactly where PowerPoint for Mac does. Every green grade so far rests on
PowerPoint for Mac.

### Do I need PowerPoint?

Only for four things: the fidelity report, the PDF, picturing your template's layouts (`brand render`) and
measuring its fonts (`brand calibrate`). Without PowerPoint for Mac you still get the editable `.pptx`, and the
report marks every slide "not tested". It never claims a pass it didn't measure. The report needs PowerPoint for
Mac specifically.

### Do I need to install anything?

No packages. Convey uses Python's standard library and the Chrome or Edge already on your computer. There are no
accounts and no sign-ups.

### Which AI assistants work?

Any assistant that can read files and run shell commands on your computer: Claude Code, GitHub Copilot agent mode
in VS Code, and similar. `SKILL.md` is plain instructions with nothing tied to one vendor, and the studio calls it
"the agent". An assistant with no browser of its own can still see slides: `convey look` makes pictures of them.

## Privacy and cost

### Does my material leave my computer?

**The tools don't send it anywhere.** Convey's tools call no outside service: no web requests, no telemetry. The
review studio runs on your own computer (`localhost`).

**Your AI assistant does see it.** The assistant reads your sources to build the claim ledger and writes the
slides, so your material goes to whatever AI service your assistant uses, under that service's terms, like any
other request you make of it. If a file shouldn't go to that service, don't give it to the assistant.

### What does it cost?

Convey itself is free. What you pay for is your assistant's usage. One measured build of a deck read about 120,000
tokens. A real build varies with the size of the deck and the number of review rounds.

### What's the license?

[MIT-0](https://github.com/WorthingtonCloud/convey/blob/main/LICENSE): use it, change it, ship it inside your
company. No credit line is required. Your template, fonts and material stay under their own terms; Convey only
copies them locally into your Brand Profile and deck folders.

## What it does

### Will it make up numbers?

No. Every number on a slide must trace to a claim, and every claim to a source line or a script. `convey check`
refuses any number that doesn't, before you see the slide. If an essential figure has no source, the assistant
stops and asks you. See [Evidence and the Claim Ledger](Evidence-and-the-Claim-Ledger).

### Does it check whether the argument is fair?

Partly. Code checks numbers, sources, derivations and bindings. It can't tell whether a claim overstates cause,
readiness or money, whether a chart's encoding is honest, or whether the design is good. Those are the assistant's
judgment and your review, and Convey prints that limit every time `check` runs.

### Can I edit the PowerPoint file afterward?

Yes. Text, shapes, connectors and charts are native PowerPoint objects on your template's layouts, with speaker
notes, so anyone can click and edit them. Charts carry their data sheet.

### Does it use my company's real template?

Yes. It reads your `.potx`, `.pptx` or `.thmx` (colors, fonts, layouts, placeholders, logo, footer) and puts each
slide's text in the layout's own placeholders. See [Brand Profile](Brand-Profile).

### I don't have a company template. Can I still use it?

Yes. Any theme that ships with PowerPoint works, such as Madison or Berlin. The screenshots in this wiki use
Ledger, a plain light and dark template made for these demos.

### Can it tidy up an existing deck?

No. It needs source material to argue from. An old deck can be one of the sources, and its text is read slide by
slide, but Convey builds a new argument rather than restyling slides it didn't make.

### Can I skip the story review?

Yes. Say "just build it". The assistant records every choice it made in the storyboard so you can read them
afterward. You still approve the finished deck.

### Can I move a finished deck to another template?

Yes, with [Restyle](Restyle). The story stays shared and your design edits are carried where the new template
allows.

## Limits

### Tables? Italics? Fonts?

- **No tables yet.** The comparison and scorecard patterns lay rows out as text and shapes instead.
- **No italic, underline, links, superscript or subscript** in exported text.
- **One font family per slide.** Weights map to the font's named faces, because PowerPoint has only bold on or off.
- **Fonts must be installed on the computer.** Some Office themes use fonts that live only inside the Office apps,
  where the browser can't see them. Ingest flags those; install the font before designing.
- **Slides are 16:9** (1280 × 720).

### Has it been compared with other slide tools?

No. There's been no side-by-side with other AI slide tools, so Convey makes no claim to beat any of them.

### Has a real team used it?

Not yet. Every test so far was run by its author and helper agents, on stock and custom templates. A real team on
its own company template is the next test that matters.

### What has been tested?

On PowerPoint for Mac: a range of 216 slides across four template setups came back green, a fresh helper agent
built and restyled an 18-slide deck onto two more templates with no red, and the number check refused all 8 errors
planted in a test deck. The 12-slide demo deck in this wiki exported 8 green, 3 yellow and 1 red; the red is a known chart-label gap,
shown on [Export and the Fidelity Report](Export-and-the-Fidelity-Report).

## Still stuck?

See [Troubleshooting](Troubleshooting), or open an issue on
[GitHub](https://github.com/WorthingtonCloud/convey/issues).
