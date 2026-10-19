# Getting Started

## What you need

| | Needed for | Notes |
|---|---|---|
| **macOS** | Everything | Windows isn't supported yet ([FAQ](FAQ#does-it-work-on-windows)) |
| **Python 3.9 or newer** | Everything | Standard library only. Nothing to `pip install` |
| **Google Chrome or Microsoft Edge** | Drawing, measuring and checking slides | The one already on your computer. Chromium works too |
| **Microsoft PowerPoint for Mac** | The fidelity report, the PDF, layout pictures and font calibration | Optional. Without it you still get the `.pptx`, and the report marks every slide "not tested" |
| **An AI assistant that can read files and run commands** | Doing the work | Claude Code, GitHub Copilot agent mode in VS Code, and similar |

Convey looks for Chrome, Edge and Chromium in `/Applications`. If yours lives somewhere else, set
`CONVEY_BROWSER` to the browser's program file.

## Install

### Claude Code

Clone it into your skills folder. Claude Code picks it up the next time it starts.

```bash
git clone https://github.com/WorthingtonCloud/convey ~/.claude/skills/convey
```

### GitHub Copilot in VS Code, and other assistants

Clone it anywhere:

```bash
git clone https://github.com/WorthingtonCloud/convey ~/convey
```

Then point your assistant at `SKILL.md`. In VS Code, add it to the chat's context, or reference it from your
instructions file (for example `.github/copilot-instructions.md`). Every tool runs as:

```bash
python3 ~/convey/bin/convey --help
```

### Check that it works

```bash
python3 ~/.claude/skills/convey/tests/test_stdlib_only.py
```

This test confirms the tools import nothing outside Python's standard library. The other test files run the same way:
`python3 tests/test_<name>.py`.

## Your first deck

```mermaid
flowchart TD
    A["Put your material and your template<br/>in one folder"] --> B["Ask your assistant, in plain words"]
    B --> C{"First deck on<br/>this template?"}
    C -- yes --> D["Brand Profile:<br/>a few questions about the template<br/>🔒 you approve it"]
    C -- no --> E
    D --> E["Two to four questions<br/>about audience and goal"]
    E --> F["The story in plain sentences<br/>🔒 you approve it"]
    F --> G["Slides in the review studio<br/>🔒 you approve the deck"]
    G --> H["PowerPoint, PDF and report<br/>in your Downloads folder"]
```

**1. Gather your material.** Put the source files and the company template in one folder. Sources can be text,
Markdown, CSV, Excel, Word, PowerPoint or PDF. The template can be a `.potx`, `.pptx` or `.thmx`.

**2. Ask in plain words.** For example:

> Make a 10-minute deck for the leadership meeting from `q3-results.xlsx` and `notes.md`. They need to decide
> whether to extend the pilot. Use the template in `company.potx`.

**3. Answer a few questions about the template** (first time only). The assistant reads it into a
[Brand Profile](Brand-Profile), shows you a brand sheet, and asks about anything it had to guess, such as which
color means "this is the thing". You approve the profile once. Every later deck on that template reuses it.

**4. Answer two to four questions about the deck.** Who is in the room, what they should do afterward, live or
read-ahead, how long. Never a form.

**5. Approve the story.** Before designing anything, the assistant shows you the argument in plain sentences, the
evidence behind each point, the caveats that will stay on the slides, and the headlines alone in order. See
[The Story Gate](The-Story-Gate). If you'd rather skip this step, say "just build it": the assistant records every
choice it made so you can read them afterward.

**6. Review in the browser.** The deck opens in the [review studio](The-Review-Studio). Click any text and type a
fix, or pin a note on a slide. Press Send, and the assistant revises. When it's right, press Approve.

**7. Get the files.** The assistant exports native PowerPoint, its PDF and a
[fidelity report](Export-and-the-Fidelity-Report), then puts all three in `~/Downloads/<your deck's title>/`.

## Where things live

```
~/.convey/brands/<name>/        one Brand Profile per template, reused across decks

my-deck/                        one folder per deck
  brief.json                    who it's for, what it's for
  evidence.json                 the claim ledger
  storyboard.json               the story, slide by slide
  sources/                      your files, plus their extracted text in sources/text/
  analysis/                     small scripts that compute derived numbers
  slides/                       one HTML file per slide
  review/  versions/            review rounds and a snapshot of every version
  build/                        deck.pptx, deck.pdf, report.html
```

The only other places Convey writes are the delivered copy in `~/Downloads/` and a scratch folder inside PowerPoint's own sandbox while it draws the deck.
