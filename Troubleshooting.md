# Troubleshooting

Most problems announce themselves in a command's output, in plain words. This page collects the common ones.

## Setup

**"no Chrome or Edge found; install one or set CONVEY_BROWSER to its binary"**
Convey looks for Chrome, Edge and Chromium in `/Applications`. Install one, or point Convey at yours:

```bash
export CONVEY_BROWSER="/path/to/Google Chrome.app/Contents/MacOS/Google Chrome"
```

**macOS asks whether your terminal or editor may control PowerPoint.**
Allow it. Convey drives PowerPoint through AppleScript to draw layouts, calibrate fonts and grade the export.
Without the permission, those steps can't run. It works inside PowerPoint's own sandbox folder, so macOS doesn't
also ask for file access.

**Every slide in the report says "not tested".**
PowerPoint for Mac isn't installed in `/Applications`, or it couldn't be driven. The `.pptx` is still written; only
the comparison is skipped. The report says why at the top.

## Template

**A font is flagged as invisible to the browser.**
Some Office themes use fonts that live only inside the Office apps. The browser can't draw them, so slides can't be
designed in them. Install the font on the computer, then ingest again (your settled calls are kept).

**Colors look wrong against the template's background.**
The template probably draws a picture or a fade under the content. Run `convey brand render N`, then settle the
`background` flag with the color it measured, and every derived color follows. If small text still struggles, keep
the content plate on (the `plate` flag).

**The content area is tight (`narrow` flag).**
Confirm it, or widen it: `convey brand settle N margin-left=... margin-right=...`.

## Building

**`intake` flags a file.**
Its text couldn't be read (a scanned PDF, an unsupported format). Give the assistant a text, CSV or PDF version.

**`check` refuses a number that isn't evidence** (a step number, a slide count).
List it in that slide's `content.not_claims` in the storyboard, or mark the element `data-not-claim` in the
slide. Years are already treated as dates.

**`check` says a number isn't at its locator.**
The message lists what the source does say at that locator. Fix the claim's locator or its number. Never change the
number on the slide to make the check pass.

**`compose` refuses.**
Either the story isn't approved yet (approve it at [the story gate](The-Story-Gate)), the slides have hand edits
(`--keep-edits` carries them, `--overwrite` drops them), or the deck is in review. A deck in review is revised by
editing slides, never by composing again.

**`compose` notes that the brand has no layout pictures.**
Run `convey brand render N` and compose again. Without the pictures, slides miss the template's own art and the
export report grades every slide red.

**Lint refuses a headline that ends past the title placeholder.**
Shorten the headline, or settle a smaller headline size for the brand: `convey brand settle N headline-size=40`.
Compose already fits headlines one size smaller across the deck when they're too long, wording untouched.

**A two-word phrase splits across lines in PowerPoint only.**
Join the words with a no-break space (`&nbsp;`), for example `Nov&nbsp;2`.

**A slide is yellow because of see-through text.**
PowerPoint's PDF draws semi-transparent text as a picture, so the report can't read it. Use the brand's solid body
color for quiet text instead of opacity.

## After restyle

**`check` fails with "brief.json $: unknown field 'restyled_from'".**
A known issue: restyle writes a `restyled_from` note into the new deck's `brief.json` that the brief's schema
doesn't allow yet. Remove that one line from the new deck's `brief.json` and run `check` again.

## Review studio

**The studio tells you to type "sent" to your assistant.**
No watcher is running. The watcher catches one send and exits, which is how it wakes the assistant, and the
assistant should restart it right away. Tell the assistant "sent", and it picks up what you sent with
`convey review show`.

**The studio's address is already in use.**
Another studio is running on port 4560. Use `convey studio DIR --port 4561`.

**A numbered pin looks like part of the slide.**
Pins are the studio's own drawing, shown only for notes still in play. They aren't in the slide file and never
reach the export.

## Still stuck?

Open an issue on [GitHub](https://github.com/WorthingtonCloud/convey/issues) with the command you ran and its
output.
