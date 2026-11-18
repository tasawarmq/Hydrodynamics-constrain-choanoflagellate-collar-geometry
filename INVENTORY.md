# File inventory

Source archive: `NBN Axisymetric Paper chk.zip`  
Audit: 11 November 2026

This is a summary of the earlier axisymmetric calculations. It is not yet a reproduction archive for the 2026 paper.

## Original archive

- 242 file entries: 234 Mathematica notebooks, 5 PDFs, 1 DOCX, 1 `.m` file, and 1 nested ZIP.
- 38 groups of byte-identical duplicates, including 77 repeated main-ZIP entries.
- The nested ZIP contains 36 copies of files already present elsewhere.
- 164 distinct project files were retained in the deduplicated audit.

## Calculations identified (not uploaded)

- `New Start/General Solution and Different Orders/Cylindrical NBN problem First Order 11 June 2024.nb`
- `New Start/General Solution and Different Orders/Cylindrical NBN problem Second Order 11 June 2024.nb`
- `New Start/General Solution and Different Orders/Pressure finding for cylindrical problem.nb` — includes an earlier pressure attempt labelled as incorrect.
- `New Start/General Solution and Different Orders/NBN-C Formulation Problem.pdf`
- `General Solution and Different Orders/NBN-C Stream Function Form.pdf`
- Distinct flux and far-field-velocity notebooks, limiting-case checks, and `Biological Value Table.docx` (preliminary data only).

The relation between these notebooks and the published 2026 figures has not been verified. The notebooks were not executed during the file audit.

## Still needed for the published version

- Final manuscript source and bibliography.
- The final biological table covering 13 species/forms, with measurements and sources.
- Notebooks or scripts and data used for the published contour figures (Figs. 2–4).
- A notebook-to-figure list, parameter values, software version, and reproducibility checks.

No research notebooks or numerical datasets have been committed to this repository yet.


## Recheck, 19 November 2026

The biological table in this archive dates from 2023 and lists eight entries, rather than the 13 species/forms in the published comparison.

One notebook has a September 2026 ZIP timestamp, but it is in `OLD Flux` and contains the earlier Brinkman/jump-stress parameter study. That timestamp does not identify it as a final-paper notebook.

I found no confirmed source-to-figure match for the published radius-gap contours. Mathematica was not run for this check. The historical notebooks remain off GitHub until the final calculations and figure data can be identified.
