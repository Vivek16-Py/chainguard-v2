# ChainGuard v2 Seminar Report — Canonical Path & Upgrade Record

Companion to `PROJECT_UPGRADES.md`. Both projects live in the earlier E path in this chat:
the actual app (`src/`) and the report project (`report/` + deliverables in the E root).

## Canonical path (earlier path — follow this one)
- **Working / deliverable directory: `E:\Project\My seminar`**
- Do NOT use `C:\Users\Vivek\OneDrive\Desktop\seminar` as the working source.
  That folder is reference/inputs only (template PDF, attached extracts).
- Report project: `report\build_report.py`, `report\content_a.py`, `report\content_b.py`,
  `report\export_pdf.py`, `report\make_diagrams.py`, `report\diagrams\`
- Canonical deliverables (exact filenames, no suffix):
  - `E:\Project\My seminar\ChainGuard_v2_Technical_Seminar_Report.docx`
  - `E:\Project\My seminar\ChainGuard_v2_Technical_Seminar_Report.pdf`
- Template reference (input only): `C:\Users\Vivek\OneDrive\Desktop\seminar\Seminar_Report_Edited_Header.pdf`
- Front-pages layout reference (input only): `C:\Users\Vivek\Downloads\Seminar report front pages.docx`

## Upgrades that must be preserved (verified 2026-12-06 in the E-drive PDF)
1. **Single student everywhere:** Vivek Rathod, Roll No. B49
   - Title page student table: `Vivek Rathod | B49`
   - Certificate student table: `Vivek Rathod | B49`
   - Acknowledgement sign-off: `Vivek Rathod` / `Roll No: B49` / `Third Year Computer Science and Engineering`
   - DOCX core author: `Vivek Rathod`
   - Removed everywhere: Pallavi Kokate (B34), Anil Kewat (B45), Nikita Sagar (B50). Use "Roll No.", not "PRN No."
2. **NMIET front pages** (from the front-pages DOCX, filled with ChainGuard content):
   - Letterhead on title + certificate: NMVPM / NMIET / Autonomous / PCET lines, AICTE–NAAC–SPPU row, college + university logos.
   - Certificate signature table: Seminar Guide (Miss. Sakshi Ambadkar) / HOD (Dr. Mahesh Wankhede) / Principal (Dr. Pramod Patil) — "Principal", not "Director".
3. **Acknowledgement page (page II)** — template structure, 3 paragraphs:
   guide thanks with seminar title → HOD/Principal/staff thanks → researchers + parents/friends thanks.
4. **List of Tables / List of Figures (report pages 5–6, front matter IV–V)** — template style:
   full 0.75 pt black grid, shaded header `#DDEBF7`, 13 pt bold headers, 11 pt body,
   columns ≈ 1.10" / 3.55" / 1.05" (Figure No/Table No, Name, Page no), page numbers centred.
   TOC front-matter entries are not bold.
5. **List of Abbreviations (page VI)** — table, not loose text:
   running header "CHAINGUARD V2: A TAMPER-EVIDENT LAST-MILE LOGISTICS CONTROL PLANE" above the list, footer "VI",
   two columns (Abbreviation | Full Form ≈ 1.05" / 4.65"), 0.75 pt grid, shaded header `#DDEBF7`,
   header 9.5 pt bold, body 9.9 pt (abbreviation column not bold).
6. **Layout invariants:** Letter 612×792, double page border on every page (thickThinMediumGap),
   front matter I–VI, body 1–17, 24 pages total, no overflow/blank pages, TOC field live.
7. **Content/references preserved:** all ChainGuard chapters, 4 figures, 5 tables, case study DSP-1030,
   seal `SEAL-DDDD-C`, token `UNLK-XXXX-XXXX`, trust score `100 − 22M − 4C − 3X`;
   literature/references include Christopher (2016), Olsson et al. (2019), Mangiaracina et al. (2019),
   Boysen et al. (2019), Kshetri (2018), Azzi et al. (2019), Rose et al. NIST SP 800-207 (2020),
   Beck (2016), Saltzer & Schroeder (1975).

## Not canonical — do not use as source
- `ChainGuard_v2_Technical_Seminar_Report_NewFormat.pdf` (untracked, in E root):
  differs from the canonical upgrades — contains "PRN No: 72421319E", "Director" for Dr. Pramod Patil,
  "Acknowledgments" heading, and text overflowing the right margin. Left untouched; canonical files above win.

## Rebuild (in E:\Project\My seminar)
```powershell
# kill Word first if it is holding the DOCX open, remove ~$*.docx / mso*.tmp locks
py report\build_report.py
py -u report\export_pdf.py
# export_pdf.py refreshes fields/TOC via Word COM and writes the E-drive PDF
```
