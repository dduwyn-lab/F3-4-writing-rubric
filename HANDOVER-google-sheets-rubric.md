# Handover — WL Writing Rubric Level 3–4 in Google Sheets

Paperless scoring sheet for the World Languages Interpersonal / Presentational
Writing Rubric (Level 3–4). One row per student; score each strand 1–7 from a
dropdown; the S.1 Language mean, total (/35) and percentage calculate
automatically.

Companion to the interactive HTML form (`wl-writing-rubric-level-3-4.html`)
in this repo — use whichever fits the context (HTML = one student at a time on
any device; Sheets = whole-class tracking with automatic data collection).

---

## 1. Create the sheet

1. Go to [sheets.new](https://sheets.new) → blank spreadsheet.
2. Rename the file, e.g. `WL Writing Rubric Level 3-4 — Scores`.
3. Rename the first tab to `Scores`. Add a second tab named `Rubric reference`
   (see §5).

## 2. Enter the headers (row 1)

| A | B | C | D | E | F | G | H | I | J | K | L |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Student name | Date | Assignment / task | Vocabulary | Grammar | Spelling, accents & punct. | S.1 Language mean (1–7) | Message | Text type, register & presentation | Total (/35) | % | Comments |

Scores start in **row 2**.

## 3. Add the 1–7 dropdowns (data validation)

1. Select the range `D2:F1000` (Vocabulary, Grammar, Spelling).
2. **Data → Data validation** → Criteria: *List from a range* → enter `1,2,3,4,5,6,7` in the cell provided, or use *Dropdown (from a range)*. Check **"Show dropdown list in cell"**. Click **Save**.
3. Repeat for `H2:I1000` (Message, Text type) with the same 1–7 list.

## 4. Add the formulas (row 2, then fill down)

Click cell **G2** and paste, then copy G2, J2, K2 down to row 1000
(select the cell → drag the fill handle, or copy and select the range → Ctrl+V):

- **G2 — S.1 Language mean (1–7):**
  ```excel
  =IF(COUNT(D2:F2)=0,"",ROUND(AVERAGE(D2:F2),1))
  ```
- **J2 — Total (/35):**
  ```excel
  =IF(COUNT(D2:F2,H2:I2)=0,"",SUM(D2:F2,H2:I2))
  ```
- **K2 — Percentage:**
  ```excel
  =IF(J2="","",ROUND(J2/35*100,0)&"%")
  ```

## 5. Rubric reference tab (for the ☐ descriptor ticks)

On the `Rubric reference` tab, paste the full 7-level descriptor grid from the
PDF (or copy it from the HTML form). Use it while scoring: note which
descriptor boxes you ticked in the student's **Comments** cell, e.g.
`Vocab: 6 (range, mostly accurate); Grammar: 5 (...)`.

Optional: add real checkboxes — select a range → **Data → Data validation** →
*Checkbox* — for quick tick columns per strand.

## 6. Make it look like a gradebook (optional)

- Select `D2:F1000` and `H2:I1000` → **Format → Conditional formatting** →
  *Color scale*: red (1) → yellow (4) → green (7).
- Freeze the header: **View → Freeze → 1 row**.

## 7. Using it per student / per class

- One row per student. Everything autosaves in Google Sheets (paperless, no
  "save" button).
- To hand out: **Share** with editors, or **File → Download** as PDF/XLSX per
  student (filter the row first).
- To reuse each term: **File → Make a copy**.

## 8. Score meaning (quick reference)

| Score | Label |
|---|---|
| 7 | Excellent |
| 6 | Very Good |
| 5 | Good |
| 4 | Satisfactory |
| 3 | Limited |
| 2 | Very Limited |
| 1 | Not Meeting / Beginning |

Strands: D–F = S.1 Language (mean in G), H = S.2 Message, I = S.3 Text type /
register / presentation. Max total = 35.
