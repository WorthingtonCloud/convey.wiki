# The Story Gate

Before any slide is designed, you approve what the deck argues. This is the second of the three sign-offs, and the
one that saves the most time: changing a sentence is cheap, redesigning twelve slides is not.

## The storyboard

The story lives in `storyboard.json`, written after the claim ledger:

```mermaid
flowchart TD
    GM["Governing message<br/>one sentence: the best-supported answer"] --> P1["Pillar 1"]
    GM --> P2["Pillar 2"]
    GM --> P3["Pillar 3"]
    P1 --> C1["claims O-1, D-1"]
    P2 --> C2["claims O-3, O-4"]
    P3 --> C3["claims I-1"]
    GM --> CP["Strongest counterpoint<br/>and what would change the decision"]
    GM --> ASK["The ask<br/>or 'no decision requested'"]
```

Then one entry per slide:

| Field | What it holds |
|---|---|
| `pattern`, `variant` | What kind of slide, and which design of it ([Patterns and Design](Patterns-and-Design)) |
| `headline` | A full sentence that makes the point, never a topic label |
| `audience_question` | The question this slide answers for the room |
| `claim_ids` | The claims the slide rests on |
| `content` | The pattern's slots: numbers, labels, steps, a chart's data |
| `caveat` | Anything that would mislead if dropped. It stays on the slide, not only in the notes |
| `notes` | Speaker notes, written to be spoken. Their numbers are checked like the slide's |

## Choosing an arc

The arc follows the brief's mode:

- **A decision or a read-ahead:** the answer first, then the reasons, the key evidence, risks and alternatives, and
  the decision being asked for.
- **An operating review:** results against target, the exceptions, their causes or what's still unknown, then
  actions with owners.
- **A technical design:** the problem and its constraints, the design, why it meets them, the tradeoffs, how it
  will be validated.
- **A chronology:** time order, when order is the content (an incident, a cutover plan).

## The headline chain

`convey check` prints the headlines alone, in order. Read them without the slides. They should carry the argument
on their own. Here is the chain for the demo deck used in this wiki's screenshots:

```
Headline chain (12 slides; read it alone, it should carry the argument):
  1. Convey: decks your numbers can stand behind
  2. AI makes a slick slide in seconds. Convey makes one you can defend.
  3. Your material and your template go in; an honest, editable deck comes out
  4. Five steps, and a person signs off at three of them
  5. Three automatic checks run before a person sees a slide
  6. Reviewers fix a slide by typing on it, and the fix reaches the plan
  7. Every slide is graded against PowerPoint's own drawing before it ships
  8. A fresh agent's 18-slide deck, restyled onto two more templates, came back with no red
  9. One deck build now reads 43% fewer tokens, so it costs less to run
  10. Nothing to install, nothing to license, and no outside service
  11. Proven on a Mac and on test decks; not yet on Windows or with a real team
  12. The evidence first, the design second, real PowerPoint at the end

Gaps that could reverse the conclusion:
  G-1: Windows PowerPoint has never been measured. The green results rest on PowerPoint for Mac.
  G-2: No real team has used it yet on its own company template; every test so far was run by its author
       and helper agents.

Not supplied, so never on a slide: Time a person spends per deck; Any comparison with another tool's
output; Windows PowerPoint results
```

The questions to ask of a chain:

1. Does the argument come through without the slide bodies?
2. Does each headline lead into the next?
3. Is any slide only a topic, a pile of context, or a detour?
4. Does every number in a headline match its claim exactly?
5. Does the closing ask match how strong the evidence really is?

If two slides argue the same point, they merge. If one slide carries two claims that need different proof, it
splits.

## What you're shown at the gate

In plain words, before any design:

- the core story, the insights and why they matter
- the evidence behind each, by claim
- the order
- the caveats that will stay visible on the slides
- the gaps, especially the ones that could reverse the conclusion
- the ask, or a plain "no decision requested"
- then the headline chain

You can reorder, cut, add or push back. The assistant honors anything that doesn't break the evidence, and says
plainly when a request would overstate it. When you approve, it records who and when in `storyboard.approved`.

## What the gate enforces

`convey compose` refuses an unapproved story. After approval, every slide text that comes from the story is bound
to its storyboard field (`data-bind`), so a slide can't quietly drift from what you approved: `convey check`
refuses the difference. A typed fix in the [review studio](The-Review-Studio) changes the slide and the storyboard
together, so the two never disagree.
