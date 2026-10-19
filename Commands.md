# Commands

The assistant runs these. You never have to, but they're all here. Every command runs as
`python3 <path-to-convey>/bin/convey …`; `convey --help` and `convey <command> --help` list every option.

`N` is a Brand Profile's name (`~/.convey/brands/N/`) or its folder. `DIR` is a deck's project folder.

## Where each command sits

```mermaid
flowchart LR
    subgraph Template["Template, once"]
        b1["brand ingest"] --> b2["brand render"] --> b3["brand settle"] --> b4["brand approve"] --> b5["brand calibrate"]
    end
    subgraph Plan["Plan"]
        i["intake"] --> c1["check"]
    end
    subgraph Build["Build"]
        co["compose"] --> l["lint"] --> c2["check"] --> lk["look"]
    end
    subgraph Review["Review"]
        s["studio"] --> r["review open / show / wait / resolve"]
    end
    subgraph Ship["Ship"]
        e["export"] --> d["deliver"]
    end
    Template --> Build
    Plan --> Build --> Review --> Ship
    Ship -. "another template" .-> rs["restyle"]
```

## Brand Profile

| Command | Does |
|---|---|
| `convey brand ingest TEMPLATE --name N` | Read a `.potx`, `.pptx` or `.thmx` into `~/.convey/brands/N/`. `--out DIR` writes anywhere |
| `convey brand render N` | Picture every layout as PowerPoint draws it, and measure the background under the content (needs PowerPoint) |
| `convey brand settle N ID[=VALUE] ...` | Record your call on a flag: `signal`, `raised=#383838`, `binding-key-finding="Title Only"`, `pictures=none`, `headline-size=N`, `margin-left=N` |
| `convey brand sheet N` | Rebuild `tokens.css`, `flags.md` and `brand-sheet.html` from `brand.json` |
| `convey brand approve N --by NAME` | Record that the Brand Profile was approved |
| `convey brand calibrate N` | Measure where PowerPoint sets each font's lines, how wide it sets each size, and where it puts chart labels (needs PowerPoint). `--width-only` skips the line fit |

## Evidence and story

| Command | Does |
|---|---|
| `convey intake FILE... --project DIR` | Copy sources into `DIR/sources/` and extract their text with locators |
| `convey check DIR` | Trace every number to a claim; check sources, derivations, bindings; print the headline chain. `-v` prints everything |

## Slides

| Command | Does |
|---|---|
| `convey compose DIR` | First-draft slides from the approved story, on the brand's layouts. `--brand N` overrides the brief's brand. `--keep-edits` composes again and carries hand edits; `--overwrite` drops them; `--force` composes an unapproved story (for testing) |
| `convey lint SLIDES...` | Refuse anything that can't become a native PowerPoint object, and design problems. `-v` lists passing slides too; `--no-design` checks conversion only; `--brand N` checks text against each layout's drawn marks |
| `convey look SLIDES... -o DIR` | A full-size picture of every slide plus `sheet.png`; lists the ones changed since the last look. `--all` lists every picture; `--full PAGE` pictures a long page such as the brand sheet or the report |
| `convey assets find WORD` | Which icons stand for a word |
| `convey assets show ID` | An icon as inline SVG, ready for a slide (`--size`, `--id`) |
| `convey assets part NAME key=value ...` | A diagram part as slide HTML: arrow, elbow, curve, brace, bracket, step, callout, chevrons |
| `convey assets gallery -o FILE` | Every icon and part on one page (`--brand N` for its colors) |

## Review

| Command | Does |
|---|---|
| `convey studio DIR` | Open the deck in the browser for review (port 4560). `--port`, `--no-open` |
| `convey review open DIR` | Start the next round: snapshot to `versions/vN/` and report what changed |
| `convey review show DIR` | What the person sent: typed edits and notes |
| `convey review wait DIR` | Wait for the next send and exit with it. Run in the background. `--hours`, `--replace` |
| `convey review status DIR` | Whose move it is. `--ready` exits 0 only when approved and nothing waits |
| `convey review resolve DIR n-0001 --said "..."` | Answer a note. `--wontdo` (with why in `--said`), `--removed`, `--files` |
| `convey review ask DIR n-0001 "..."` | Ask the person a question about a note |
| `convey restore vN DIR` | Put a version's `storyboard.json` and `slides/` back |

## Ship

| Command | Does |
|---|---|
| `convey export SLIDES... --brand N -o deck.pptx --pdf` | Native `.pptx` on the template, PowerPoint's PDF, and `report.html`. `--no-template`, `--numbers`, `--no-report`, `--report PATH`, `--force`, `-v` |
| `convey deliver DIR` | The approved deck, its PDF and the report in `~/Downloads/<title>/`. `--to FOLDER`, `--deck FILE`, `--force` |
| `convey restyle DIR --brand N -o DIR2` | The same approved deck on another template, design edits carried. `--overwrite` |

## Environment

| Variable | Does |
|---|---|
| `CONVEY_BROWSER` | The browser program to use, if Chrome, Edge or Chromium isn't in `/Applications` |
