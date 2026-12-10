# Handover — Rubric Scores Dashboard in Google Sheets

How to turn the rubric scores (see `HANDOVER-google-sheets-rubric.md`) into a
live **Dashboard** tab in the same Google Sheet: class averages per strand,
S.1 Language mean, score distribution, and per-student overview — all
updating automatically as new rows are scored. Works with standard Google
Sheets charts (no add-ons, no Apps Script).

Assumes the `Scores` tab layout: headers in row 1, data from row 2, columns
A–L as defined in the scoring-sheet handover (D=Vocabulary, E=Grammar,
F=Spelling, G=S.1 mean, H=Message, I=Text type, J=Total, K=%).

---

## 1. Add a Dashboard tab

1. Click **+** next to the `Scores` tab → rename it `Dashboard`.
2. Put this title in **A1**: `WL Writing Rubric — Class Dashboard` (bold, size 16).

## 2. Summary stats table (A3:C9)

Headers in A3:C3: `Metric | Value | Note`. Then in A4:A9 and B4:B9:

| Cell | A (metric) | B (formula, row 4 shown — fill down where relevant) |
|---|---|---|
| A4 | Students scored | `=COUNTA(Scores!A2:A1000)` |
| A5 | Class mean — S.1 Language (1–7) | `=IFERROR(ROUND(AVERAGE(Scores!G2:G1000),2),"–")` |
| A6 | Class mean — Total (/35) | `=IFERROR(ROUND(AVERAGE(Scores!J2:J1000),1),"–")` |
| A7 | Class mean — % | `=IFERROR(ROUND(AVERAGE(Scores!J2:J1000)/35*100,0)&"%","–")` |
| A8 | Highest total | `=IFERROR(MAX(Scores!J2:J1000),"–")` |
| A9 | Lowest total | `=IFERROR(MIN(Scores!J2:J1000),"–")` |

## 3. Average per strand (chart data, E3:G8)

| E | F | G |
|---|---|---|
| Strand | Average (1–7) | Students scored |

Rows 4–8, formulas (row 4 shown):

- E4 `Vocabulary`, F4 `=IFERROR(ROUND(AVERAGE(Scores!D2:D1000),2),"–")`, G4 `=COUNT(Scores!D2:D1000)`
- E5 `Grammar`, F5 `=IFERROR(ROUND(AVERAGE(Scores!E2:E1000),2),"–")`, G5 `=COUNT(Scores!E2:E1000)`
- E6 `Spelling & punct.`, F6 `=IFERROR(ROUND(AVERAGE(Scores!F2:F1000),2),"–")`, G6 `=COUNT(Scores!F2:F1000)`
- E7 `Message`, F7 `=IFERROR(ROUND(AVERAGE(Scores!H2:H1000),2),"–")`, G7 `=COUNT(Scores!H2:H1000)`
- E8 `Text type & register`, F8 `=IFERROR(ROUND(AVERAGE(Scores!I2:I1000),2),"–")`, G8 `=COUNT(Scores!I2:I1000)`

## 4. Charts on the Dashboard

**Chart 1 — Average per strand (bar chart):**
Select `E3:F8` → **Insert → Chart** → Chart type *Bar chart*. Set horizontal
axis min 0, max 7 (Chart editor → Horizontal axis). Title: "Average score per
strand (1–7)".

**Chart 2 — Score distribution (column chart):**
Build a small table in I3:J10:

| I | J |
|---|---|
| Score | Count |
| 7 | `=COUNTIF(Scores!D2:I1000,7)` — see note below |
| 6 | … |
| … | … |
| 1 | … |

Note: `D2:I1000` spans all five strand columns (D:F and H:I; G is the mean and
J/K are totals, so exclude them — use two COUNTIFs added together, e.g.
`=COUNTIF(Scores!D2:F1000,7)+COUNTIF(Scores!H2:I1000,7)`). Then select `I3:J10`
→ **Insert → Chart** → *Column chart*, title "Distribution of all strand
scores".

**Chart 3 — Per-student totals (bar chart):**
Select `Scores!A2:A1000` and `Scores!J2:J1000` (Ctrl-click the two columns) →
**Insert → Chart** → *Bar chart*, title "Total per student (/35)". Move the
chart onto the Dashboard tab (cut/paste).

## 5. Layout tips

- Arrange charts in a grid: stats table top-left, strand averages top-right,
  distribution bottom-left, per-student totals bottom-right.
- **View → Freeze → 1 row** on the Dashboard so the title stays visible.
- Set chart widths ~450px so labels are readable.

## 6. Keeping it live

- All formulas reference `Scores!2:1000`, so new students appear automatically —
  just extend the data-validation and formula fill-down on `Scores`.
- To snapshot a class/term: **File → Make a copy** of the whole sheet.
- Optional: share the Dashboard tab as view-only (**Share → anyone with link
  can view**, or publish: **File → Share → Publish to web** → select the
  Dashboard tab as a live web page).

## 7. Quick checklist

- [ ] `Scores` tab has dropdowns (1–7) and formulas filled to row 1000
- [ ] `Dashboard` tab created with title
- [ ] Stats table A3:C9 filled
- [ ] Strand averages E3:G8 filled
- [ ] Distribution table I3:J10 filled
- [ ] 3 charts inserted and moved to Dashboard
- [ ] Spot-check: score a fake row on `Scores`, confirm Dashboard updates
