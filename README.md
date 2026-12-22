# FORM-20223: Complete Algorithmic Resolution of Open Problems 12 and 35 in $`n`$-Cyclic Refined Neutrosophic Rings of Integers

[![unsolved-science PR #5024](https://img.shields.io/badge/unsolved--science-PR%20%235024-blue)](https://github.com/Okidoki9903/unsolved-science/pull/5024) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542862.svg)](https://doi.org/10.5281/zenodo.25542862)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20223-informational.svg)](https://github.com/Okidoki9903/unsolved-science)

This repository package contains a standalone, `Init`-only Lean 4 (`v4.36.0`) formalization and an independent stdlib-only Python 3 verification suite resolving **Open Problem 12** and **Open Problem 35** from:

> A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali,
> "On Some Open Problems About $`n`$-Cyclic Refined Neutrosophic Rings And Number Theory",
> Journal of Neutrosophic and Fuzzy Systems (JNFS), Vol. 3, No. 2, pp. 37–42 (2022),
> DOI: `10.54216/jnfs.030204`.

## Problems Resolved

For every positive integer $`n \ge 1`$, let $`\mathbb{Z}_n(I) = \{ a_0 + \sum_{k=1}^n a_k I_k \mid a_0, \dots, a_n \in \mathbb{Z} \}`$ be the $`n`$-cyclic refined neutrosophic ring of integers with multiplication law $`I_i I_j = I_{(i+j) \bmod n}`$ (identifying residue $`0`$ with $`n`$, so $`I_n^2 = I_n`$).

1. **Open Problem 35 (Division in $`\mathbb{Z}_n(I)`$):**
   - Exact divisibility decision and quotient computation algorithm `divideZNI` for all $`a, b \in \mathbb{Z}_n(I)`$ (including zero-divisors), with proved soundness, completeness, decidability, and full affine parametrization of all quotients.
   - Complete decidable characterization of non-zero-divisors in $`\mathbb{Z}_n(I)`$ (`nonZeroDivisor_iff`).
   - Canonical Euclidean-style division with remainder `divRemZNI` for every non-zero-divisor $`a \in \mathbb{Z}_n(I)`$ and every $`b \in \mathbb{Z}_n(I)`$, with proved existence, canonical remainder bounds, divisibility criterion ($`r = 0 \iff a \mid b`$), and uniqueness.

2. **Open Problem 12 (Linear Congruences in $`\mathbb{Z}_n(I)`$):**
   - Exact decision and solver algorithm `solveLinCongZNI` for any linear congruence $`a \cdot x \equiv b \pmod{m}`$ in $`\mathbb{Z}_n(I)`$ (for arbitrary $`a, b, m \in \mathbb{Z}_n(I)`$, including zero-divisors), with proved soundness, completeness, decidability, and full affine lattice parametrization of all solutions.
   - Generalization to arbitrary finite simultaneous systems of linear congruences `solveSystemLinCongZNI` ($`a_r \cdot x \equiv b_r \pmod{m_r}`$ for $`r \in \mathrm{Fin}\, k`$).

## Files

- `Form20223CongruenceDivision.lean` — Standalone Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization with `#print axioms` audit on all 16 headline theorems.
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable stdlib-only Python 3 verification script (static hygiene audit, Lean 4 compilation and axiom check, and independent Python reference stress tests across $`n = 1, \dots, 6`$).
- `REPORT.md` — Full technical report detailing the mathematical construction, theorem inventory, novelty audit, and verification results.

## Verification

Run the complete verification suite from this directory:

```bash
python verify_all.py
```

Expected final line: `ALL CHECKS PASSED`.

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542862](https://doi.org/10.5281/zenodo.25542862)
- **Concept DOI (all versions):** [10.5281/zenodo.25542861](https://doi.org/10.5281/zenodo.25542861)
- **Zenodo Record:** https://zenodo.org/record/25542862
