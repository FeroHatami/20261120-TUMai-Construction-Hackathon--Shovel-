# Shovel

**A red pen for construction bills of quantities.** Shovel reads a German tender (Leistungsverzeichnis: GAEB, PDF, Excel or a phone photo) and gives it back to the estimator marked up with contradictions, gaps and price risks, each with a drafted question to the client.

| | |
|---|---|
| **Event** | TUM.ai Construction Hackathon 2026, Garching near Munich, 20–22 Nov 2026 · Challenge A (errors and risks in bills of quantities) |
| **Stack** | TypeScript on Node ≥ 23.6 (runs `.ts` directly) · Hono · React 19 + Vite · pdf.js · ExcelJS · docx · Anthropic SDK · Apple Vision OCR (Swift) |
| **Status** | Hackathon prototype, archived. Runs locally; never deployed. |
| **Live demo** | none. See the video below. |

### Start here: the whole project in 74 seconds

![Explainer: the problem (an order that grew from €50,000 to €600,000), what Shovel does in four steps, the app on the organisers' real tenders with captions, how it works (rules, prices, AI that must quote), and the measured results](docs/media/shovel-explainer.gif)

*Silent, with captions. Problem → what Shovel does → the app on real tenders → how it works → results.*

▶ **Demo video with voice-over (72 s):** [`demo/Shovel-Demo.mp4`](demo/Shovel-Demo.mp4) · **Pitch slides (7 pages):** [`docs/slides/Shovel-Slides.pdf`](docs/slides/Shovel-Slides.pdf)

## New to construction tendering? Five terms

| Term | Meaning |
|---|---|
| **Bill of quantities** (German: *Leistungsverzeichnis*, LV) | The client's list of every piece of work to be priced: item number, a short text, a long text, quantity and unit. A building has one per trade (screed, plumbing, roofing …), often with hundreds of items each. |
| **Estimator** (*Kalkulator*) | The person at the construction company who reads the bill and prices every item to make a bid. |
| **GAEB** | The German data-exchange standard for bills of quantities: GAEB XML (`.X83`, `.X84`) and the older fixed-width GAEB 90 (`.D83`, `.D84`). Many bills also arrive only as PDF or on paper. |
| **Change order** (*Nachtrag*) | Extra payment claimed after the contract when the bill was wrong or incomplete. The source of most cost overruns and disputes. |
| **Bidder question** (*Bieterfrage*) | A formal written question to the client before the bid deadline, so an unclear item is settled before it is priced. |

## The problem

Before bidding on a construction job, an estimator has to read the client's bill of quantities: often hundreds or thousands of items, spread over several files and formats. Errors in it (a pipe that is DN 125 in the short text and DN 100 in the long text, work that no trade's bill includes, vague phrases like "including all ancillary work") turn into change orders and disputes later. The Rechnungshof Baden-Württemberg found that change orders added 17 % to the cost of refurbishment projects, and in one case an order for inspection hatches grew from €50,000 to about €600,000. Nobody has time to read 3,000 items twice.

## One finding, start to finish

A real example from the organisers' dataset (`8209.003_Leistungsverzeichnis_leer.X83`, 159 items), produced by the deterministic rule `W-KURZ-LANG` in `Shovel/src/core/rules.ts`:

1. **The tender says two things.** Item 05.01.4, short text: *"Edelstahl-Rohr DN 125"* (stainless pipe, 125 mm nominal diameter). Long text: *"Edelstahlrohr DN 100 …"*. Priced wrong, the difference goes into every metre of pipe, fitting and flange.
2. **Shovel underlines both quotes** in the document and writes a margin note: *contradiction, short text vs long text, nominal diameter*. It cites the legal basis (VOB/A § 7: a tender must be unambiguous) and suggests a 6 % risk surcharge if it cannot be cleared.
3. **The estimator clicks "Ask the client".** The question is already drafted, in German, as it goes to the client:
   > Zu Pos. 05.01.4 „Edelstahl-Rohr DN 125": Kurztext („DN 125") und Langtext („DN 100") widersprechen sich. Wir bitten um Klarstellung, welche Angabe gilt.
4. **Shovel writes the letter.** Every question the estimator accepted lands in one Word letter to the client; the decisions also go into an Excel review report and a GAEB X84 bid draft with the surcharges.

The same tender has the same contradiction on the matching flange (05.01.46). Shovel finds both.

## The solution

Shovel does the second reading. The document itself is the interface: every problem is underlined in the tender text, with a note in the margin. The estimator decides each note with one click (ask the client, price the risk in, keep it as a change-order chance, or dismiss it), and Shovel writes the paperwork.

| Part | Problem | How it is solved | Code | Tests |
|---|---|---|---|---|
| Import | Tenders come as GAEB XML, GAEB 90, PDF, Excel/CSV or on paper | Four parsers into one data model; PDF via a line-based state machine on pdf.js text; photos and scans via local Apple Vision OCR with perspective and tilt correction | `Shovel/src/core/parse/`, `Shovel/tools/ocr.swift` | `core`, `excel`, `dataset` |
| Rules | Contradictions, gaps, vague wording, withdrawn standards, missing items per trade, hand-over gaps between trades | ~45 deterministic checks; most rules are plain data (regex, VOB reference, severity, surcharge, question text) | `src/core/rules.ts`, `src/core/knowledge.ts` | `core`, `npm run eval` |
| Prices | Is a unit price or quantity plausible? | Price book from own awarded bids plus seed values, TF-IDF similarity search; detects Mischkalkulation (cent prices next to an inflated site setup) | `src/core/prices.ts`, `src/core/refprices.ts` | `core` |
| AI review (optional) | Judgement where rules end | Claude reviews items in chunks; every AI finding must quote the tender literally or it is dropped; prices are never generated | `src/llm/review.ts` | `core` (quote validation) |
| Ranking | Too many notes | Score = severity × confidence × money at stake; repeated notes are folded | `src/core/engine.ts` | `core` |
| Bid package | Turning decisions into documents | Letter of questions to the client (.docx), review report (.xlsx), bid draft with risk surcharges (GAEB X84) | `src/core/export/` | `core` |
| What changed? | The client sends a revised tender days before the deadline | Matches items by number and reports added and removed items, changed quantities, prices and texts (word diff), plus the new risks on changed items | `src/core/compare.ts`, `web/src/Compare.tsx` | `compare` |
| Interface | A dashboard between the estimator and the document | The tender as paper with red-pen marks and margin notes, keyboard-driven, English/German | `Shovel/web/src/` | `lang` |

## Architecture

```mermaid
flowchart TD
  F["Tender file<br/>GAEB XML · GAEB 90 · PDF · Excel · photo"] --> P["Parsers + Vision OCR"]
  P --> M[("One data model<br/>items, texts, quantities")]
  M --> R["Rules<br/>~45 checks"]
  M --> S["Price book<br/>statistics"]
  M -. optional .-> A["Claude review<br/>must quote the tender"]
  R --> E["Engine<br/>merge · rank by € at stake · fold repeats"]
  S --> E
  A --> E
  E --> UI["Hono server + React UI<br/>the marked-up document"]
  UI -- "estimator's decisions" --> X["Exports<br/>letter .docx · report .xlsx · bid X84"]
```

Findings come from three labelled layers: **rules** and **statistics** are deterministic (the same tender always gives the same result), and the **AI** layer is optional and has to quote the tender. An AI finding whose quote is not found word for word in the item is thrown away, and numbers are always computed, never generated. This keeps the tool explainable to an estimator who has to defend every surcharge and every question to the client.

## Screenshots

| | |
|---|---|
| ![Home](docs/media/home.png) | ![Review](docs/media/review.png) |
| **Home:** one drop zone; documents grouped by project, each with what is left to decide. | **Review:** the tender as paper, problems underlined, margin notes with a drafted question and decision buttons. |
| ![Bid package](docs/media/package.png) | ![What changed](docs/media/compare.png) |
| **Bid package:** the letter to the client writes itself; risk surcharges, change-order list and three downloads. | **What changed?** Two versions of one tender: changed quantities, texts, new and removed items. |
| ![Interface gap](docs/media/interface.png) | ![The app alone](docs/media/shovel-demo.gif) |
| **Across trades:** the screed tender says insulation is "by the heating contractor", which none of the other 26 trade tenders of the building contains. | **The app alone** (38 s, no captions): the same walkthrough, faster. |

Screenshots and the video show the organisers' anonymised real tenders (`[FIRMA_071]`, `[PERSON_129]` are their placeholders). The changes in the "What changed?" example were made by us for the demo.

## Results

All numbers below were measured on 18 Dec 2026 with the commands shown.

| What | Result | Reproduce |
|---|---|---|
| Test suite | 37 / 37 pass with the dataset; without it (fresh clone) 22 pass and 15 are skipped | `cd Shovel && npm test` |
| Planted defects in our own demo tenders | 67 / 67 found. This is a regression test, not an accuracy measure: the rules were written knowing these defects. | `npm run eval` |
| Organisers' dataset | 43 tender files parsed, 4,239 items, 657 findings (104 high) | `npm run eval -- data` (dataset not included) |
| Same tender in two formats | Identical quantities and units on all 6 format pairs in the dataset (e.g. X83 ↔ 136-page PDF dossier, 159/159 items) | pinned in `test/dataset.test.ts` |
| Speed | 5,005 items (2.1 MB GAEB XML): import 155 ms, full check 545 ms, without the AI layer | `node scripts/stress.ts 5000` |

No estimator has judged the precision of the findings yet, so there is no measured false-positive rate.

## Run

Requirements: **Node 23.6 or newer** (tested with Node 26.7), npm. Text recognition for photos and scanned PDFs needs **macOS** with Xcode command-line tools (`swiftc`); everything else runs anywhere.

```bash
git clone https://github.com/FeroHatami/20261120-TUMai-Construction-Hackathon--Shovel-.git
cd 20261120-TUMai-Construction-Hackathon--Shovel-/Shovel
npm install
npm run build
npm start
```

Open http://localhost:8787 and drop in a file. Demo tenders are in [`Shovel/fixtures/`](Shovel/fixtures/).

Environment variables (all optional, see [`.env.example`](.env.example)): `ANTHROPIC_API_KEY` or `ANTHROPIC_AUTH_TOKEN` for the live AI check, `SHOVEL_MODEL`, `PORT`. Without a key the app works offline and shows the cached AI findings.

More commands (evaluation, parser cross-check, stress test, screenshots) are in [`Shovel/README.md`](Shovel/README.md).

## Deploy

Shovel was never deployed; it ran locally for the demo. It is a single Node process that serves the API and the built front end, so any Node host works:

```bash
cd Shovel && npm ci && npm run build && PORT=8080 npm start
```

Photo/scan OCR only works on a macOS host. Uploaded files are stored on local disk in `Shovel/cache/uploads/`, so a host needs a persistent disk.

## Repository map

| Folder | Contents |
|---|---|
| [`Shovel/`](Shovel/) | The app: parsers, checks, price book, AI review, server, React front end, tests, demo fixtures |
| [`demo/`](demo/) | Final demo video and the scripts that record it (Playwright walkthrough + local Kokoro voice); `explainer/` has the cards and recipe for the explainer GIF |
| [`docs/slides/`](docs/slides/) | Pitch slides (PDF) and their HTML source and build scripts |
| [`docs/notes/`](docs/notes/) | Research, concept, plan and pitch notes from the hackathon |
| [`docs/media/`](docs/media/) | GIFs and screenshots used in this README |
| [`tools/playwright/`](tools/playwright/) | Shared Playwright install used by the video, slide and screenshot scripts |

## What is real and what is not

- **Computed:** parsing, all rule findings, price statistics, rankings, euro exposure, version comparison, and the exports. All of it is deterministic and covered by tests.
- **Real data:** tested on the organisers' 43 anonymised real tender files. The dataset itself is not in this repository.
- **Invented:** the six demo tenders in `Shovel/fixtures/` and their 67 planted defects; the demo revision for "What changed?" (our edits on a real tender); the 166 seed reference prices, surcharge percentages and trade templates, which are our estimates and not verified market prices.
- **AI:** the live Claude call was **never run** during the hackathon (no API key on the machine). The AI findings shown come from `Shovel/cache/ai/`, produced offline with the same prompt and imported through the same quote check (`scripts/ai-offline.ts`). Their conclusions were not checked by an expert.
- **Scripted:** the demo video is an automated Playwright walkthrough of the real app, with a synthetic voice. The explainer GIF adds cards we wrote in the pitch deck's style around that video (sped up 1.25×); its numbers are the measured ones in Results.
- **Not solved:** precision judged by a professional estimator; GAEB 2000 (`.P8x`); Excel import tested only on generated layouts; legal references are pointers, not legal advice.

## What I would do next

1. Have two or three estimators judge the findings on real tenders, and drop or tighten the noisy rules.
2. Run the live AI check end to end and measure what it adds over the rules.
3. Learn surcharges and reference prices from a company's own awarded bids instead of seed values.
4. Package it as a desktop app, so tenders never leave the estimator's machine.
