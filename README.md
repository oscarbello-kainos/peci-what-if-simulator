# PECI What-If Simulator

An interactive, single-page HTML/CSS/JS tool for exploring Workday's **Payroll Effective Change Interface (PECI) Change Detection** logic.

Model whether a given Workday change (entry date, effective date) would be picked up by a PECI run based on:

- Last Successful Run Date (LSRD)
- Change Detection Mode (All Effective vs. Incremental)
- Run Type (Primary vs. Ad Hoc)
- Pay Period Status (Not Yet Started / In Progress / Complete)
- Additional Pay Periods

## Features

- Preset scenarios matching Workday's documented examples (missed future-effective change, Additional Pay Period fix, correction handling, Ad Hoc + EDI hire risk)
- Live decision-tree flowchart with highlighted path showing *why* an event was included/excluded
- Timeline visualization of LSRD, entry date, and effective date relative to the pay period window
- No build step, no dependencies — pure static HTML/CSS/JS

## Usage

Open `index.html` directly in a browser, or serve it locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Live Demo

Deployed via GitHub Pages: see repository "About" section for the link.

## Disclaimer

Built from Workday's public "Concept: Payroll Effective Change Interface Change Detection" documentation, for training/analysis purposes. Always validate against your tenant's actual PECI behavior.
