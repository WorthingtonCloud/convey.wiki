# How It Works

Convey is two things that work together. `SKILL.md` is a set of instructions your AI assistant follows. `bin/convey`
is a set of small tools the assistant runs, written in plain Python. The assistant does the thinking and the
writing; the tools do everything that can be measured, and refuse what fails.

You sign off three times. Everything between the sign-offs is the assistant's job.

## The whole workflow

```mermaid
flowchart TD
    T["Company template<br/>.potx / .pptx / .thmx"] --> BI["brand ingest<br/>colors, fonts, layouts, placeholders"]
    BI --> BR["brand render<br/>every layout as PowerPoint draws it"]
    BR --> FL["flags.md + brand sheet<br/>the calls only you can make"]
    FL --> BS["brand settle"]
    BS --> G1{{"🔒 Sign-off 1<br/>You approve the Brand Profile"}}
    G1 --> CAL["brand calibrate<br/>where PowerPoint sets each font"]

    M["Your material<br/>xlsx, csv, docx, pdf, pptx, md"] --> IN["intake<br/>copy + extract text with locators"]
    Q["Your request"] --> BF["brief.json<br/>2-4 questions, never a form"]
    IN --> EV["evidence.json<br/>the claim ledger"]
    EV --> AN["analysis/*.py<br/>scripts for derived numbers"]
    BF --> SB["storyboard.json<br/>message, pillars, one entry per slide"]
    EV --> SB
    SB --> CK1["check<br/>numbers, sources, headline chain"]
    CK1 --> G2{{"🔒 Sign-off 2<br/>You approve the story"}}

    G2 --> CO["compose<br/>first draft on your layouts"]
    CAL --> CO
    CO --> DS["design each slide<br/>inside the rulebook"]
    DS --> LT["lint + check + look"]
    LT -- refused --> DS
    LT --> TX["trial export"]
    TX --> ST["review studio<br/>typed fixes, notes, Send"]
    ST -- "a round of changes" --> DS
    ST --> G3{{"🔒 Sign-off 3<br/>You approve the deck"}}
    G3 --> EX["export<br/>.pptx + PDF + fidelity report"]
    EX --> DL["deliver<br/>~/Downloads/your-deck-title/"]
```

## The steps in plain words

| Step | What happens | Tool | Page |
|---|---|---|---|
| Template | Read once per company template into a reusable Brand Profile | `convey brand …` | [Brand Profile](Brand-Profile) |
| Brief | Two to four questions about audience, goal, mode and length | (the assistant) | [Getting Started](Getting-Started) |
| Evidence | Every claim logged with its source file and line; derived numbers from scripts | `convey intake`, `convey check` | [Evidence and the Claim Ledger](Evidence-and-the-Claim-Ledger) |
| Story | The argument slide by slide, with the headlines read alone in order | `convey check` | [The Story Gate](The-Story-Gate) |
| Slides | Composed on your layouts, then designed and checked as they go | `convey compose`, `lint`, `look` | [Patterns and Design](Patterns-and-Design) |
| Review | In the browser: type fixes, leave notes, Send, Approve | `convey studio`, `convey review …` | [The Review Studio](The-Review-Studio) |
| Export | Native PowerPoint, its PDF, and a per-slide grade against PowerPoint's own drawing | `convey export`, `convey deliver` | [Export and the Fidelity Report](Export-and-the-Fidelity-Report) |

## Why the order matters

Most slide tools start with the look. Convey starts with the evidence because that is where decks fail: someone
asks where a number came from, and nobody knows. By the time any design starts, every number has a source, every
derived number has a script, and you have approved what the deck argues. Design can't quietly change the story,
because every slide's text is bound to the storyboard and `convey check` refuses drift.

## What the code checks, and what it doesn't

The tools check numbers, sources, derivations, bindings, what PowerPoint can draw natively, contrast, type size,
crowding, overlaps and how faithfully PowerPoint reproduced each slide.

They don't judge whether a claim overstates cause, readiness or money, whether a chart's encoding is honest, or
whether a design is good. Those stay with the assistant's judgment and your review, and Convey says so in its
output every time. See [The Checks](The-Checks).

## "Just build it"

If the brief says `"autonomy": "just-build"`, the assistant skips the story gate and records every choice it made
in `storyboard.choices`, so you can read them afterward. You still approve the finished deck.
