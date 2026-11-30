# RINGSS — Python

Python code for the DIMM → RINGSS (304 mm) upgrade: a port of A. Tokovinin's IDL
RINGSS **simulation + reduction**, together with the upstream reference code it
builds on.

> **The main development we did lives in `diego/`.** The `adam/` and `andrei/`
> folders are upstream / reference code kept here only so it isn't lost — they
> are **not** part of the pipeline we run.

## Folders

- **`diego/`** — our work: the RINGSS simulation + reduction pipeline, its
  drivers, and `ringss_paths.py`. This is what the technote documents and what
  you run.
- **`notebooks/`** — `testsimul.ipynb` (interactive full pipeline) and
  `simanalysis.ipynb` (reads the result CSVs and makes the analysis plots).
- **`adam/`** — reference only (see below).
- **`andrei/`** — reference only (see below).

Persistent data (`testsimul_results.csv`, `idl_testsimul_results.csv`,
`weights.json`, `zmat.json`) lives in `../datadir/`; the scripts locate it
automatically through `diego/ringss_paths.py`, so the pipeline is callable from
anywhere once installed:

```bash
pip install -e python/diego
```

## The pipeline — `diego/`

A defocused annular star image is simulated through a two-layer turbulent
atmosphere, reduced to its angular/radial statistics, and inverted into the
vertical turbulence profile, seeing, wind, coherence time and isoplanatic angle.

| Stage | Does |
|---|---|
| `simatm` | two-layer atmosphere screen → `atm.npz` |
| `ringsim` | ring-image cube → `test.fits` |
| `cubecoef` | centre each frame, project onto sector/angular masks → coefficients |
| `statmom` | angular power spectrum + covariance + radius variance |
| `weights` | per-altitude weighting functions |
| `profrest` | NNLS inversion → profile `J(z)`, seeing, wind, τ₀, θ₀ |

Drivers: `testsimul.py` (one run, appends a row to the results CSV) and
`autorunsimul.py` (many runs). Full physics and usage are in the technote
(`../index.md`).

## Reference code (not run by our pipeline)

Kept under version control so we don't lose it:

- **`andrei/`** — A. Tokovinin's original **on-sky RINGSS reduction**
  (`profrest5`, `getweight5`, `aweight`, `readstm`, `aberstm`, …) with its La
  Serena config (`par-laserena.json`). Our `diego/` code is the faithful Python
  port of this reduction half.
- **`adam/`** — A. Dobbyn's **acquisition / field-orchestration** tooling
  (`takecapture`, `findstars`, `getimage`, `cube2.2`, `createprofile` /
  `createweights`, star catalogues, `par-ardmore.json`). Covers the on-sky
  acquisition side that our simulation does not — kept for when on-sky testing
  begins.
