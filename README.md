# Topological Phase Transitions in Classical Spin Models

**Status:** In progress
**Target journal:** Physical Review B
**arXiv:** [link when posted]
**DOI:** [link when published]

## One-line summary

Topological invariants (winding number, vortex signatures) in classical XY and Heisenberg models on non-standard lattices (kagome, honeycomb) — real-space signatures of BKT-type transitions.

## Background

The Berezinskii-Kosterlitz-Thouless (BKT) transition (Nobel Prize 2016) is driven not by symmetry breaking but by **topological defects** — vortex-antivortex pairs. Below T_BKT pairs are bound; above T_BKT they unbind and destroy quasi-long-range order.

This is well understood on square lattices. On **frustrated lattices** (kagome, honeycomb) geometric frustration competes with topological order — the phase diagram is largely unexplored.

The same mathematical structure (winding numbers, Chern numbers) underlies **topological insulators** and **topological qubits** (Microsoft Majorana 1, 2025) — making this fundamental work directly relevant to quantum computing.

## Approach

### Step 1: Reproduce BKT on square lattice
- Monte Carlo simulation of 2D XY model
- Target: T_BKT ≈ 0.893 J/k_B
- Finite-size scaling of helicity modulus (superfluid stiffness)

### Step 2: Transfer to honeycomb lattice
- Implement honeycomb geometry
- Measure vortex density, correlation functions, structure factors
- Map phase diagram

### Step 3: Kagome lattice
- Geometric frustration → exotic phases expected
- Compare universality class with square lattice BKT

### Analytical
- Winding number calculation via discrete lattice discretization
- Renormalization group equations (Kosterlitz 1974)
- Scaling predictions for non-standard coordination numbers

## Structure

```
paper/          LaTeX source
  main.tex      Journal-agnostic content
  revtex/       APS wrapper (PRL, PRE, PRB)
  si.tex        Supplementary Information
  references.bib
notebooks/      Jupyter notebooks (exploration → production)
src/            Python package (reusable code)
data/
  raw/          MC simulation outputs
  processed/    Cleaned / computed results
figures/        Final publication figures (PDF + SVG source)
tests/          Unit tests for src/
```

## Reproduce results

```bash
uv sync
uv run jupyter notebook notebooks/
```

## References

- Berezinskii V.L. (1971). Destruction of long-range order in one-dimensional and two-dimensional systems. *JETP* 32, 493
- Kosterlitz J.M., Thouless D.J. (1973). Ordering, metastability and phase transitions in two-dimensional systems. *J. Phys. C* 6, 1181
- Kosterlitz J.M. (1974). The critical properties of the two-dimensional XY model. *J. Phys. C* 7, 1046

## Citation

```bibtex
@article{Matiushkin2026,
  author  = {Matiushkin, Lev},
  title   = {Topological phase transitions in classical spin models on frustrated lattices},
  journal = {Physical Review B},
  year    = {2026},
}
```
