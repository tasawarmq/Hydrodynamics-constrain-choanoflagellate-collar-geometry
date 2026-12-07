# Hydrodynamics constrain choanoflagellate collar geometry

Research archive associated with the published study:

**T. Iqbal, C. Penington, C. Thomas and L. Koens**,  
“Hydrodynamics constrain choanoflagellate collar geometry,”  
*Physical Review Fluids* **11**, 063102 (2026).

[https://doi.org/10.1103/vzxt-rpf8](https://doi.org/10.1103/vzxt-rpf8)

## Research context

This project concerns the hydrodynamic analysis of choanoflagellate collar geometry. The associated paper reports the published study; this repository is intended to organise the underlying calculations and supporting research materials.

## Archive status

**This repository is not yet a complete reproduction package for the published 2026 article. The source Mathematica notebooks and numerical datasets have not yet been committed to GitHub.**

The audited source archive, `NBN Axisymetric Paper chk.zip`, contains several generations of cylindrical NBN calculations. The June 11, 2024 first- and second-order notebooks are identified in the audit as the best-documented prepublication model in that archive. They are not the complete source of the published 2026 paper.

The first-order notebook contains zero-order and first-order solution material. The second-order notebook contains zero-order, first-order and second-order solution material, including a boundary-condition section.

See [INVENTORY.md](INVENTORY.md) for the archive structure, exact source paths, identified order variants, and the outstanding source-to-figure checks.

## Calculations identified in the archive

The audit identifies:

- June 11, 2024 cylindrical NBN first- and second-order notebooks.
- May 26, 2024 first- and second-order variants.
- Earlier May 2024 RAW first- and second-order variants, together with a zero-order notebook.
- A pressure-finding notebook that includes an earlier attempt labelled as incorrect.
- NBN-C formulation and stream-function PDFs.
- Distinct flux and far-field-velocity notebooks, limiting-case checks, and a preliminary biological-value table.

These are archive findings, not claims that the files reproduce the final published figures. The notebooks were not executed during the file audit.

## Reproducibility status and outstanding materials

The following items are still needed before this repository can be described as a reproduction package for the published paper:

1. Final source notebooks or scripts used for the published calculations.
2. The final biological comparison table covering 13 species/forms, with measurements and source references.
3. Notebooks, scripts and data used to generate the published contour figures (Figs. 2–4).
4. A mapping from each source file to the corresponding figure or result, including parameter values.
5. The Mathematica version and documented reproduction checks for the final calculations.

The November 2026 inventory recheck found that the available biological table dates from 2023 and contains eight entries, rather than the 13 species/forms in the published comparison. No confirmed source-to-figure mapping for the published radius-gap contours was found. Mathematica was not run during that audit.

## Citation

If you refer to the published research, please cite the journal article:

```bibtex
@article{Iqbal2026ChoanoflagellateCollar,
  author  = {Iqbal, Tasawar and Penington, Catherine and Thomas, Christian and Koens, Lyndon},
  title   = {Hydrodynamics constrain choanoflagellate collar geometry},
  journal = {Physical Review Fluids},
  volume  = {11},
  pages   = {063102},
  year    = {2026},
  doi     = {10.1103/vzxt-rpf8}
}
```

## Access and reuse

This repository remains private. No reuse licence has been assigned. Keep it private until the final research materials have been checked, the intended public release has been approved, and an appropriate licence has been selected.
