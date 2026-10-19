# Evidence and the Claim Ledger

Every number on a slide has to answer one question: where did it come from? Convey answers it with a claim ledger,
`evidence.json`, and a check that refuses any number the ledger can't account for.

## The chain

```mermaid
flowchart LR
    S["Slide 4<br/>'Pilot stores sold 15% more'"] -- "data-claims" --> C["Claim D-1<br/>derived: +15% weekly orders"]
    C -- "inputs" --> C1["Claim O-1<br/>1,240 orders a week"]
    C -- "inputs" --> C2["Claim O-2<br/>1,080 orders a week"]
    C1 -- "source + locator" --> F1["sources/pilot.csv<br/>row 14"]
    C2 -- "source + locator" --> F2["sources/pilot.csv<br/>row 27"]
    C -- "script" --> P["analysis/lift.py<br/>prints D-1: 1240, 1080, 15"]
    P -. "convey check re-runs it" .-> C
```

1. **A slide** names the claims it rests on: `data-claims="D-1"` on the element.
2. **A claim** says what kind of statement it is, which numbers a slide may show for it, how confident it is and
   why, and its limitations.
3. **An observed claim** points at a file in `sources/` and a locator inside it: a line, a row, a cell, a
   paragraph, a slide or a page.
4. **A derived claim** lists its inputs and names a script in `analysis/`. The script prints the claim's numbers
   as JSON. `convey check` runs it again every time and refuses the deck if the numbers don't match.

The assistant never does arithmetic in its head. If a number is computed, a script computed it.

## Getting the sources in

```bash
convey intake q3-results.xlsx notes.md --project my-deck
```

Intake copies each file into `sources/` untouched, fingerprints it, and extracts its text with locators into
`sources/text/`:

| File | Locator a claim can cite |
|---|---|
| `.txt` `.md` `.html` `.json` | `line N` |
| `.csv` | `row N`, or a cell such as `B4` |
| `.xlsx` | `<sheet> row N`, or a cell such as `Sheet1!B4` |
| `.docx` | `para N` (tables included, one paragraph per cell) |
| `.pptx` | `slide N` |
| `.pdf` | `page N` |

A file whose text can't be read is listed with a flag, never skipped in silence. The assistant then asks you for a
readable version. Photos and drawings are copied for use on slides, but they aren't evidence.

## A small example

`sources/pilot.csv`, as intake read it:

```
[row 14] B14: pilot stores, average weekly orders, 1240
[row 27] B27: comparison stores, average weekly orders, 1080
```

`evidence.json`:

```json
{
  "schema": "convey.evidence/1",
  "claims": [
    {
      "id": "O-1", "kind": "observed",
      "statement": "Pilot stores averaged 1,240 orders a week over the 8-week pilot.",
      "numbers": [{"value": 1240}],
      "source": {"file": "sources/pilot.csv", "locator": "row 14"},
      "confidence": {"level": "high", "reason": "Read straight from the export."}
    },
    {
      "id": "O-2", "kind": "observed",
      "statement": "Comparison stores averaged 1,080 orders a week over the same 8 weeks.",
      "numbers": [{"value": 1080}],
      "source": {"file": "sources/pilot.csv", "locator": "row 27"},
      "confidence": {"level": "high", "reason": "Read straight from the export."}
    },
    {
      "id": "D-1", "kind": "derived",
      "statement": "Pilot stores sold about 15% more each week than comparison stores.",
      "numbers": [{"value": 1240}, {"value": 1080}, {"value": 15, "unit": "%"}],
      "inputs": ["O-1", "O-2"],
      "method": "(1240 / 1080 - 1), as a whole percent.",
      "script": "analysis/lift.py",
      "confidence": {"level": "medium", "reason": "Stores weren't randomly assigned."},
      "limitations": "A difference, not proof of cause: the pilot stores were picked, not drawn at random."
    }
  ],
  "gaps": [
    {"id": "G-1", "text": "No data on what the pilot cost per store.", "could_reverse": true}
  ],
  "not_supplied": ["Cost per store", "Results after the pilot ended"]
}
```

`analysis/lift.py`:

```python
import json
pilot, comparison = 1240, 1080   # O-1, O-2
print(json.dumps({"D-1": [pilot, comparison, round((pilot / comparison - 1) * 100)]}))
```

A slide that says "15% more orders" passes. A slide that says "16% more", or "1,250 orders", is refused before
anyone sees it, with a message that lists what the source does say at that locator.

## Kinds of claims

| Kind | Means |
|---|---|
| `observed` | Read directly from a record. Nothing computed |
| `derived` | Computed from observed values by a stated method (and a script) |
| `estimated` | A projection or model output, with its assumptions and a range |
| `inferred` | A reading of what the facts mean, scoped to what was measured |
| `hypothesis` | A possibility worth testing. Not yet supported |
| `proposed` | An action someone could take. Not something that happened |

A claim never moves up this list because the story would read better with it there. A 25% faster median doesn't
mean 25% more throughput or a safe rollout, and the rulebook in `reference/communication/evidence.md` walks through
that ladder step by step.

## Gaps, contradictions and what wasn't supplied

The ledger also records what's missing. **Gaps** marked `could_reverse` are the ones that could flip the
conclusion; the assistant brings them to the story gate. **Contradictions** name the claims that disagree.
**Not supplied** lists facts the deck must not invent: if it isn't in the sources, it isn't on a slide.

## Numbers that aren't claims

A slide count, a step number or a year isn't evidence. Each slide lists those in its storyboard entry's
`content.not_claims`, and the check exempts that number only where it stands alone. Years are treated as dates,
never as figures.

## The hard stop

If an essential claim has no source and no defensible derivation, the assistant stops and asks. It never invents a
figure, a baseline, a period, a sample size, a cause or a readiness date.
