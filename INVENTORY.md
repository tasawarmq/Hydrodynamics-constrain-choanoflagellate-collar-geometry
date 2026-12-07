# File inventory

Source archive: `NBN Axisymetric Paper chk.zip`  
Audit: 11 November 2026; recheck: 19 November 2026

This inventory describes the historical axisymmetric calculations. It is not a reproduction archive for the published 2026 paper.

## Original archive

- 242 file entries: 234 Mathematica notebooks, 5 PDFs, 1 DOCX, 1 `.m` file, and 1 nested ZIP.
- 38 groups of byte-identical duplicates, including 77 repeated main-ZIP entries.
- The nested ZIP contains 36 copies of files already present elsewhere.
- 164 distinct project files were retained in the deduplicated audit.

## Order notebooks identified

The following June 11, 2024 notebooks are identified as the best-documented prepublication cylindrical NBN model in the archive:

| Notebook | Contents identified in the notebook | Original size | SHA-256 |
|---|---|---:|---|
| `Cylindrical NBN problem First Order 11 June 2024.nb` | Zero-order and first-order solution material | 293,736 bytes | `8b97b9cb53d62614c1c532243d1cbbe7513313dd2f20c729673e60a1c1f72e1a` |
| `Cylindrical NBN problem Second Order 11 June 2024.nb` | Zero-, first- and second-order solution material; includes a boundary-condition section | 646,808 bytes | `4016f79eb6b1c9ee1463823f0fca43853ba358a9aff9f0a096a1327f640374a6` |

The original source path for both files is:

`NBN Axisymetric Paper/C-TBT Mathematica Files/Paper Write-up Cylindrical 26-04-2024/New Start/General Solution and Different Orders/`

**Neither notebook has yet been committed to this GitHub repository.** The source files remain in the audited archive. The June 11 pair is a prepublication model, not a verified source for the final 2026 paper.

## Other order variants and supporting files identified

- `Cylindrical NBN problem First Order 26 May 2024.nb`.
- `Cylindrical NBN problem Second Order 26 May 2024.nb`.
- RAW first- and second-order cylindrical TBT notebooks dated 10, 14 and 20 May 2024.
- `Cylindrical TBT problem Zero Order.nb`.
- `Pressure finding for cylindrical problem.nb` — includes an earlier pressure attempt labelled as incorrect.
- `Brinkmann_general_sol_05_01_23v2 (2).nb`.
- `NBN-C Formulation Problem.pdf`.
- `NBN-C Stream Function Form.pdf`.

These files have been identified in the archive but have not been uploaded to this repository. Their relationship to the final published figures has not been verified.

## Additional calculations identified (not uploaded)

- Distinct flux and far-field-velocity notebooks.
- Limiting-case checks.
- `Biological Value Table.docx` (preliminary data only).

## Still needed for the published version

- Final manuscript source and bibliography.
- The final biological table covering 13 species/forms, with measurements and sources.
- Notebooks or scripts and data used for the published contour figures (Figs. 2–4).
- A notebook-to-figure list, parameter values, software version, and reproducibility checks.

## Recheck, 19 November 2026

The biological table in this archive dates from 2023 and lists eight entries, rather than the 13 species/forms in the published comparison.

One notebook has a September 2026 ZIP timestamp, but it is in `OLD Flux` and contains the earlier Brinkman/jump-stress parameter study. That timestamp does not identify it as a final-paper notebook.

No confirmed source-to-figure match for the published radius-gap contours was found. Mathematica was not run for this check. The historical notebooks remain separate from the final-paper source until the calculations and figure data can be identified.
