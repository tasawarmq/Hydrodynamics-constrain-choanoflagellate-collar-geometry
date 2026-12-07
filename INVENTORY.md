# File inventory

Source archive: `NBN Axisymetric Paper chk.zip`  
Audit: 11 November 2026; recheck: 19 November 2026

This inventory describes the historical axisymmetric calculations. The repository now contains a small, explicitly labelled prepublication notebook package; it is **not** a reproduction archive for the published 2026 paper.

## Original archive

- 242 file entries: 234 Mathematica notebooks, 5 PDFs, 1 DOCX, 1 `.m` file, and 1 nested ZIP.
- 38 groups of byte-identical duplicates, including 77 repeated main-ZIP entries.
- The nested ZIP contains 36 copies of files already present elsewhere.
- 164 distinct project files were retained in the deduplicated audit.

## Uploaded: June 2024 order notebooks

The two notebooks below were extracted from the deduplicated original-path archive and packaged without changing their contents:

`prepublication_model_2024/june_11_order_notebooks.zip`

| Notebook | Contents identified in the notebook | Original size | SHA-256 |
|---|---|---:|---|
| `Cylindrical NBN problem First Order 11 June 2024.nb` | Zero-order and first-order solution material | 293,736 bytes | `8b97b9cb53d62614c1c532243d1cbbe7513313dd2f20c729673e60a1c1f72e1a` |
| `Cylindrical NBN problem Second Order 11 June 2024.nb` | Zero-, first- and second-order solution material; includes a boundary-condition section | 646,808 bytes | `4016f79eb6b1c9ee1463823f0fca43853ba358a9aff9f0a096a1327f640374a6` |

The source archive path for both files is:

`NBN Axisymetric Paper/C-TBT Mathematica Files/Paper Write-up Cylindrical 26-04-2024/New Start/General Solution and Different Orders/`

The ZIP includes a README and a SHA-256 manifest. Its SHA-256 is:

`3feef925f76fabe626fc8c444793caa6c58452f7d5e7555f9b0f18d4239dc8ab`

These are the best-documented 2024 prepublication model notebooks identified in the archive. They were not executed during this upload and are not asserted to reproduce the final 2026 published figures.

## Identified but not yet uploaded

- `New Start/General Solution and Different Orders/Pressure finding for cylindrical problem.nb` — includes an earlier pressure attempt labelled as incorrect.
- `New Start/General Solution and Different Orders/NBN-C Formulation Problem.pdf`.
- `General Solution and Different Orders/NBN-C Stream Function Form.pdf`.
- Earlier May 2024 first- and second-order variants.
- Distinct flux and far-field-velocity notebooks, limiting-case checks, and `Biological Value Table.docx` (preliminary data only).

Their relationship to the published 2026 figures has not been verified. The notebooks were not executed during the file audit.

## Still needed for the published version

- Final manuscript source and bibliography.
- The final biological table covering 13 species/forms, with measurements and sources.
- Notebooks or scripts and data used for the published contour figures (Figs. 2–4).
- A notebook-to-figure list, parameter values, software version, and reproducibility checks.

## Recheck, 19 November 2026

The biological table in this archive dates from 2023 and lists eight entries, rather than the 13 species/forms in the published comparison.

One notebook has a September 2026 ZIP timestamp, but it is in `OLD Flux` and contains the earlier Brinkman/jump-stress parameter study. That timestamp does not identify it as a final-paper notebook.

No confirmed source-to-figure match for the published radius-gap contours was found. Mathematica was not run for this check. The historical notebooks remain separate from the final-paper source until the calculations and figure data can be identified.
