The review studio is where you look at the deck and say what should change. It runs in your browser, on your own
computer, and talks to the assistant through files in the deck folder.

```bash
convey studio my-deck            # http://localhost:4560/studio/
```

![The review studio: thumbnails on the left, the slide in the middle, notes on the right](images/studio-overview.png)

Thumbnails run down the left, the slide sits in the middle, and your notes and the checks sit on the right. Arrow
keys move between slides, **F** is full screen, **N** starts a note, **Esc** lets go of a selection. The bar under
the slide says whether lint and check pass on this slide.

## Two ways to say what should change

**Type a fix.** Click any text on the slide and type. The change goes straight into the slide and, through its
binding, into `storyboard.json`, and lint and check run at once. It is held, undoable, until you send.

![A typed fix on slide 6 of the light deck, held until Send, with Undo](images/studio-fix-held.png)

**Leave a note.** Pick an object on the slide (or "This slide", or "Whole deck"), choose a quick ask if one fits
(Move it, Bigger, Smaller, Less busy, Remove it), optionally mark a spot with a box or an arrow, and say what you
want in your own words.

![Writing a note on the chart](images/studio-note-typing.png)

![The note added: a numbered pin on the slide and the note in the side panel](images/studio-note-added.png)

## Send

Nothing reaches the assistant until you press **Review & send**. You see everything you did this round, in order,
and can undo any of it first.

![The send sheet: everything you did this round, with Undo on each](images/studio-send-sheet.png)

## A round, start to finish

```mermaid
sequenceDiagram
    actor You
    participant Studio as Review studio<br/>(browser)
    participant Files as Deck folder<br/>(review/, slides/, storyboard.json)
    participant Watcher as convey review wait
    participant Agent as Your AI assistant

    Agent->>Studio: convey studio my-deck (round 1 opens)
    Agent->>Watcher: start it in the background
    You->>Studio: type fixes, pin notes
    Studio->>Files: typed fixes written at once (held, undoable)
    You->>Studio: Review & send
    Studio->>Files: snapshot of what was sent
    Watcher-->>Agent: exits: "sent: round 1"
    Agent->>Files: convey review show
    Agent->>Watcher: start it again right away
    Agent->>Files: revise slides + storyboard, lint, check
    Agent->>Files: convey review resolve n-0001 --said "what changed"
    Agent->>Files: convey review open (round 2, version 2)
    Studio-->>You: round 2 opens with what changed
    You->>Studio: Looks right / Still wrong, more fixes, or Approve
```

**On the assistant's side**, a round looks like this:

```
$ convey review show my-deck
round 1, version 1: sent

notes to resolve (1):
  n-0001  S-8 › chart  ask: bigger
         object: 08-s-8-chart.html [data-id=chart]
         mark: a click at 41% across, 68% down
         "Give the chart more of the slide; it's the evidence."

start the watcher again now, in the background: convey review wait my-deck

$ convey review resolve my-deck n-0001 --said "The chart now takes about two thirds of the width. To make room, the takeaway panel is narrower and its type one size smaller (panel, takeaway)."
n-0001 resolved: the next round measures it

$ convey review open my-deck
round 2 open on version 2 (versions/v2/)
  n-0001 resolved, measured changed: The chart now takes about two thirds of the width. ...  [box 714×433 at 64,179 → 783×433 at 64,179]
  beyond what was asked: S-8  (outside the named objects)
```

Every note gets an answer: resolved with what changed, `--wontdo` with why, or a question back with
`convey review ask`. The assistant keeps every typed fix exactly as typed; the next round reports any it changed.

## The next round opens with what changed

Round 2 starts by showing what happened to each thing you sent. For every note, the studio measures whether its
target really changed, shows the assistant's answer, and asks you to say "Looks right" or "Still wrong". It also
lists anything changed beyond what you asked.

![Round 2: the note marked changed, the agent's answer, and Looks right / Still wrong](images/studio-round2.png)

Here the chart grew from 714 to 783 px wide, measured. To make room, the assistant also narrowed the takeaway panel,
so the studio lists slide 8 under "Changed beyond what you asked". It said so in its answer, which is what the
studio asks for: nothing changes behind your back.

## Approve

When nothing else is waiting, the studio's main button is **Approve the deck**, and it sends. Approving with fixes
still held sends them together. This is the third sign-off.

![Approving the deck: the last check before it goes to the assistant](images/studio-approve-sheet.png)

The assistant can confirm it with `convey review status my-deck --ready`, which exits 0 only once the deck is
approved and nothing waits. Then it [exports](Export-and-the-Fidelity-Report).

## Versions and the watcher

- Each new round snapshots `storyboard.json` and `slides/` to `versions/vN/`. `convey restore vN my-deck` brings
  an earlier version back.
- `convey review status my-deck` says whose move it is.
- **The watcher catches one send and exits.** That's how it wakes the assistant. The assistant restarts it right
  away, so a late note or an Approve in the same round is still heard. If no watcher is running, the studio tells
  you to type "sent" to your assistant instead.
- One studio per deck. `--port` picks another port when you review two decks at once; `--no-open` prints the
  address without opening a tab.
