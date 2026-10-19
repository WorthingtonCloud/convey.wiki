Once a deck is approved, `convey restyle` makes the same deck on another template: a second brand, a partner's
template, a light version of a dark one. The story stays one story; only the look changes.

```bash
convey restyle my-deck --brand other -o my-deck-other
```

```
note: headlines fitted to the template's title area, wording kept: deck headlines 44 -> 40 px; S-1 80 -> 72 px
12 slides -> my-deck-other/slides on other; 10 design edit(s) carried from my-deck/slides
next: convey lint my-deck-other/slides; convey look my-deck-other/slides -o ...; convey check my-deck-other
```

Every screenshot in this wiki is a restyle: the demo deck was designed and approved on one template, then
restyled onto the dark and the light versions of Ledger, the demo template. Both restyles passed lint and check on
the first run, with 10 design edits carried.

![The cover, dark](images/slide-01-cover-dark.png)

![The same cover, light](images/slide-01-cover-light.png)

## What's shared and what's copied

```mermaid
flowchart LR
    subgraph A["my-deck/"]
        A1["evidence.json"]
        A2["storyboard.json"]
        A3["sources/  analysis/"]
        A4["brief.json"]
        A5["slides/"]
    end
    subgraph B["my-deck-other/"]
        B1["evidence.json"]
        B2["storyboard.json"]
        B3["sources/  analysis/"]
        B4["brief.json<br/>(names the new brand)"]
        B5["slides/<br/>composed on the new brand"]
    end
    A1 -. "linked" .- B1
    A2 -. "linked" .- B2
    A3 -. "linked" .- B3
    A4 -- "copied" --> B4
    A5 -- "design edits carried" --> B5
```

The new folder **links** to the plan files (evidence, storyboard, sources, analysis), so a typed fix in either
deck's studio reaches both. Its brief is its own copy, naming the new brand.

## How design edits are carried

Compose keeps a copy of everything it writes in `slides/.composed/`. That's how restyle tells your edits from its
own. For each slide it compares three versions:

```mermaid
flowchart TD
    BASE["What compose wrote<br/>on the first brand<br/>(my-deck/slides/.composed/)"] --> M{"three-way merge<br/>per slide"}
    MINE["What you designed<br/>on the first brand<br/>(my-deck/slides/)"] --> M
    THEIRS["What compose writes<br/>on the new brand"] --> M
    M --> C["Carried: your CSS rules, styles,<br/>a chart's look, an added callout"]
    M --> K["Kept from the new brand:<br/>placeholder positions,<br/>the template's own type"]
    K --> R["Listed for you to judge"]
```

- Where the new brand drew the same thing compose drew on the first one, your edit is carried.
- Where it drew something else (a placeholder in another position, the template's own type), the new brand's
  value stays, and restyle lists the edit so you can decide.

## Then check it like any deck

Positions you set by hand may not suit the new template. Lint, look at and check the new deck as you would any
other, then review it in the studio. In the demo, the new template's content area was narrower, so lint refused one
slide until its side panel was made to fit. That refusal is shown on [The Checks](The-Checks).

## Composing again on the same brand

`convey compose --keep-edits` uses the same merge on one brand: it composes again (for example after a new skill
version) and carries your hand edits. `--overwrite` drops them. Compose refuses a deck that is in review unless `--overwrite`.
