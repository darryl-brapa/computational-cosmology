# Computational Cosmology

**Darryl Brown | Engineering Physics, Tecnológico de Costa Rica**

## Overview

April 2025 academic study of flat ΛCDM expansion, density fractions, deceleration, transition redshift and cosmic age using numerical root finding and quadrature.

## Getting started

Clone this repository and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/project.ipynb
```

[Open the academic notebook](notebooks/project.ipynb). Original cell source is preserved; cached outputs and platform metadata were removed. Run cells in order; interactive inputs or widgets may be required. Dependencies are unpinned and not yet validated.

## Technical review and limitations

H0 = 67.27 km/s/Mpc is an input, not an independent estimate. The introductory acceleration equation and redshift derivative have sign errors; pressureless matter has w=0. Check radiation parameters and age conversion against Planck. NumPy 2 requires np.inf rather than np.infty.

This academic notebook has received a preliminary source review, but has not been executed or independently validated for this release.

[Author profile](https://github.com/darryl-brapa) · [Original portfolio](https://drive.google.com/drive/folders/1vthIRYNlqYG0z2O9dUxXrM33D2x9GMQ6?usp=sharing)
