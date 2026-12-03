# Buddy Cards Studio

A playful web editor for designing trading cards of your friends: upload a photo, pick an element, add a move, and build a deck. Decks can be downloaded as print-ready files or (later) ordered as printed cards.

"Buddy Cards" is a working name. The card frames are original designs.

## Status

Playable prototype: a single self-contained page, `index.html`, with no build step.

- **Slovak by default**, with an SK / EN switch in the top bar (interface, card text, Surprise me phrases, print sheets). The choice is remembered
- Three card styles: **Classic** (default), **Retro** and **Modern**
- Simple mode (photo → name, element, HP → move, with an optional second move) plus a **More options** switch for extras: title line, stage, ability, weakness/resistance/retreat, flavor text, made by, shiny frame
- A deck needs at least 5 finished cards (photo + name) before export unlocks
- The deck is saved in the browser's localStorage
- Card back: the built-in **PokeBros** back (original artwork drawn by the renderer) or **Your image** (upload any picture; stored in the browser, never in the repo)
- Print at home (export dialog):
  - **Print now:** opens the browser print dialog with exact A4 pages (no PDF needed)
  - **Download A4 PDF:** the same pages as a file
  - **Two-sided by hand (default):** "1 · Print fronts", then turn the sheets over and "2 · Print backs" (or separate fronts/backs PDFs). Meant for thick or matte paper that jams in the printer's automatic duplex. The fronts page marks the top edge, which feeds in first
  - **Automatic two-sided:** fronts and backs alternate in one job for printers that turn the sheet themselves
  - Quality: 600 dpi (default) or 300 dpi; turn the sheet on the long edge (like a book page) or the short edge (top to bottom)
  - Live preview of each sheet's front and back, numbered so you can see which back lands behind which front
  - **Alignment test sheet** (print or PDF) to measure and correct front/back offset, plus a 50 mm bar to check the print was not scaled
- **Card images (.zip):** every card as a 600 dpi PNG, plus the chosen card back
- Ordering printed cards is a mock (no checkout yet)

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
# or
python3 -m http.server 8000
```

Fonts (Google Fonts) and jsPDF (cdnjs) load from the internet.

## Print spec

| | |
| --- | --- |
| Card size | 63 × 88 mm, 3 mm corner radius (rounded after cutting with an R3 corner punch; print files are square) |
| Card images | PNG, 600 dpi (1488 × 2079 px) |
| Print sheets | A4, 3 × 3 cards (the most that fit: 9 × 67 × 92 mm incl. bleed = 201 × 276 mm), 600 dpi (1583 × 2173 px per card) or 300 dpi, 2 mm bleed per card, crop marks on the fronts |
| Backs | Every front page is followed by its back page. Each back sits at the mirror position of its front (left/right for a long-edge flip, top/bottom for a short-edge flip), so a single cut gives a finished two-sided card with no gluing. X/Y offset (mm) corrects printer misregistration |
| Alignment | Test sheet: red cut lines A and B on the front, mm rulers on the back. Cut along the lines and read the ruler values into "Shift backs right/down" |
| Printing | By hand in two passes (two-sided OFF in the print dialog) or automatic two-sided; scale 100 % (actual size), margins none, on double-sided matte photo paper; let the fronts dry before the second pass; laminate with 2 × 80 µm pouches, cut, round the corners |
| Photo check | The editor shows the photo's effective dpi in the card window: ≥ 250 sharp, ≥ 150 OK, below that blurry |

## How the code is organised (`index.html`)

- **Renderer:** one canvas renderer draws the preview, deck thumbnails and export files, in 0.1 mm units (card = 630 × 880). `drawClassic`, `drawRetro` and `drawCard` (Modern) are the three styles; `bodyContent` lays out ability, moves, stats and flavor text and auto-fits them.
- **Language:** `I18N` holds every string for `sk` and `en`; `t(key, vars)` looks them up and `applyI18n` fills elements marked `data-i` (text), `data-i-ph` (placeholder), `data-i-aria` and `data-i-title`. Surprise me draws from `MOVES_SK`/`MOVE_TEXT_SK` or the English pools. Lilita One lacks č ď ľ ĺ ň ŕ ť, so Baloo 2 ExtraBold fills in those letters; the PDF strips accents from its small notes because the built-in PDF fonts cannot show them.
- **Editor:** step panes, element picker, HP, moves and extras, bound to the current card in `state.cards`.
- **Deck tray:** thumbnails with copy/remove (remove has an undo).
- **Card backs:** `drawBack` picks the PokeBros back (`drawPokeBros`) or the uploaded image (cover-fitted, bleed filled from the image edge).
- **Print sheets:** `slotXY` computes front/back positions in mm; `buildSheets` renders pages as `{imgs, lines, texts}` which feed both `pagesToPdf` (jsPDF) and `pagesToHtml` (the print-now iframe). `buildSheets(onStep, side)` can return fronts only or backs only for two-pass printing. `testSheets` builds the alignment test.
- **Export:** a small built-in ZIP writer (store, no compression). Inside claude.ai, files are saved through the artifact `downloads` capability; in a normal browser they download directly.

## Next

- Test-print on the Epson L8180 by hand (its automatic duplex jams on thick matte paper): run the alignment test front/back, enter the offset, then print a 6–8 card sheet
- Real app: accounts, cloud storage of decks, checkout + print order flow, showcase gallery
- Final brand name and card back design
