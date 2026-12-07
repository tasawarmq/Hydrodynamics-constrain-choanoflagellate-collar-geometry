# Hydrodynamics constrain choanoflagellate collar geometry

Mathematica notebooks for the cylindrical NBN calculations and associated flux and far-field-velocity (FFV) plots.

The repository accompanies:

**T. Iqbal, C. Penington, C. Thomas and L. Koens**,  
“Hydrodynamics constrain choanoflagellate collar geometry,”  
*Physical Review Fluids* **11**, 063102 (2026).

[https://doi.org/10.1103/vzxt-rpf8](https://doi.org/10.1103/vzxt-rpf8)

## Contents

| Notebook | Description |
|---|---|
| `Cylindrical NBN problem First Order 11 June 2024.nb` | Cylindrical NBN first-order calculation. |
| `Cylindrical NBN problem Second Order 11 June 2024.nb` | Cylindrical NBN second-order calculation. |
| `FFV Graph against Lower Boundary with Unit Viscosity and Different Jump Stress 02 June 2024.nb` | Far-field velocity plotted against lower-boundary position for different jump-stress values at unit viscosity. |
| `FFV Graph against Viscosity and Zero Jump Stress (b) 07 June 2024.nb` | Far-field velocity plotted against viscosity at zero jump stress. |
| `Flux C-TBT against Brinkman Zero Jump Stress and Different Viscosity.nb` | C-TBT flux calculations varying Brinkman parameter and viscosity at zero jump stress. |
| `Flux C-TBT against Thickness Zero Jump Stress and Different Viscosity.nb` | C-TBT flux calculations varying layer thickness and viscosity at zero jump stress. |

## Requirements

The files are Wolfram Mathematica notebooks. The NBN and FFV notebooks were saved with Mathematica 13.1; the two flux notebooks were saved with Mathematica 12.3.

Open the relevant `.nb` file in Wolfram Mathematica to inspect and run the calculations.

## Citation

If you use these materials, please cite the associated article:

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
