# Convey

**An agent skill that turns your material and your company's PowerPoint template into a deck you can defend.**

You give your AI assistant a spreadsheet, a report, an old deck or your notes, and say what the presentation is
for. Convey has the assistant build the argument first and the slides second. You get native, editable PowerPoint
on your own template, with every number traced back to the line in the source it came from.

![Twelve slides of a finished demo deck, dark version](images/slides-contact-sheet.png)

![The same twelve slides, light version](images/slides-contact-sheet-light.png)

*A 12-slide demo deck about Convey itself, built with the skill on Ledger, a plain light and dark template made for
these demos. The light deck is the dark one, restyled. Every screenshot in this wiki comes from these two decks.*

## Start here

- **[Getting Started](Getting-Started)**: what you need, how to install it, and your first deck.
- **[How It Works](How-It-Works)**: the whole workflow on one page, with the three places you sign off.
- **[FAQ](FAQ)**: honest answers on Windows, privacy, cost, fonts and which assistants work.

## The parts

| Page | What it covers |
|---|---|
| [Brand Profile](Brand-Profile) | Reading your template once: colors, fonts, layouts, and the few calls only you can make |
| [Evidence and the Claim Ledger](Evidence-and-the-Claim-Ledger) | How every number on a slide traces to a source line or a script |
| [The Story Gate](The-Story-Gate) | The storyboard and headline chain you approve before any design starts |
| [Patterns and Design](Patterns-and-Design) | 20 slide patterns, 56 designs, and the design rules lint enforces |
| [The Review Studio](The-Review-Studio) | Reviewing in the browser: type a fix, pin a note, send, approve |
| [Export and the Fidelity Report](Export-and-the-Fidelity-Report) | Native PowerPoint, its PDF, and a green / yellow / red grade per slide |
| [The Checks](The-Checks) | `check`, `lint` and design lint: what each catches, and what code can't judge |
| [Restyle](Restyle) | The same approved deck on another template |
| [Commands](Commands) | Every command and its options |
| [Troubleshooting](Troubleshooting) | Common errors and what to do about them |

## In one picture

```mermaid
flowchart LR
    A["Your material<br/>spreadsheets, reports, notes"] --> C["Convey<br/>(your AI assistant<br/>following SKILL.md)"]
    B["Your template<br/>.potx / .pptx / .thmx"] --> C
    C --> D["Editable .pptx<br/>on your layouts"]
    C --> E["PDF"]
    C --> F["Fidelity report<br/>green / yellow / red"]
```

## What it is not

- It isn't a slide designer for decks with no source material. It needs something to argue from.
- It isn't a hosted service. It runs on your computer, under the AI assistant you already use.
- It isn't proven on Windows yet. See the [FAQ](FAQ).

Convey is free and open under [MIT-0](https://github.com/WorthingtonCloud/convey/blob/main/LICENSE).
