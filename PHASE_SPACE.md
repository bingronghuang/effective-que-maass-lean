# PhaseSpace: checked components and open main theorem

[Project homepage](README.md) · **PhaseSpace — secondary extension**

**The canonical Wigner QUE theorem is not yet fully formalized.** This
development in the same repository contains genuine Lean proofs of
specified components. It does not treat the new holomorphic, spectral,
Whittaker or nonzero-angular estimates as proved simply by assuming them.

The target is effective QUE for the canonical Wigner distribution on
`SL2(Z)\SL2(R)`, for arbitrary smooth tests supported in a fixed compact
set, with the paper's ordinary weighted `C4` norm and logarithmic saving
`1/50`. All integer angular weights are required. Wigner distributions
are not assumed to be positive measures.

[Manuscript correspondence](PHASE_SPACE_COVERAGE.md) ·
[Inputs and open obligations](PHASE_SPACE_INPUTS.md) ·
[Statement review](PHASE_SPACE_REVIEW.md) ·
[Chinese report](PHASE_SPACE_REPORT_ZH.md)

## Checked mathematical components

- Actual periodic Fourier coefficients, actual integral pairings and
  absolute convergence over all integer angular weights.
- Holomorphic coefficient fourth moments, central blocks, all frequency
  ranges and a conditional `5/6` composition; the six-parameter conductor
  retains its weight-dependent real Gamma shifts.
- Dyadic spectral measure integrals, weighted Cauchy–Schwarz, scalar period
  deductions, signed-weight eigenvalue ranges and the high-energy bound.
- An infinite weighted angular `L2` pairing and difference bound for a
  bounded main function and unit `L2` vectors, without compact support.
- Actual Gamma normalization, improper integration by parts, Whittaker
  energy and moment deductions, and normalized positive/negative-weight mass.
- The exact three covering vector fields and their differential divergence
  decomposition, using actual derivatives and the product rule.
- The strict parameter inequalities at `13/40`, polynomial-error absorption
  and the uniform bounded-range scalar implication.

The substantial open items include the real-shift Gamma/Fourier estimates,
Whittaker pointwise and dyadic bounds, complete spectral and quotient
realizations, the ordinary `C4` differential estimate, and the full weighted
period and nonzero-angular assembly. The [input table](PHASE_SPACE_INPUTS.md)
distinguishes original upstream inputs from these new proof obligations.
The actual canonical Wigner main theorem is therefore not a completed result
of this checkpoint.

## Build and audit evidence

The integrated build covers **380 production sources**,
including **23 PhaseSpace sources** (the import root
included). The full source-module audit checks **6,668
declarations**, including **355 PhaseSpace
declarations**, with private and generated declarations included.

Only `propext`, `Classical.choice` and `Quot.sound` occur as axiom
dependencies. The source scan rejects proof placeholders, new mathematical
axioms and `native_decide`. All 361 surface Lean files in the baseline
manifest are unchanged. The fixed surface release is retained.
Declaration counts are not counts of manuscript theorems or completion
percentages.

The fixed phase-space snapshot SHA256 is:

```text
BEA93A48A249CC5BC653C6FEEF0A87E85AAC935F92357F2C538DF08C36D5D5F0
```

## Download and reproduce

[Component release](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) · [Complete project archive](https://github.com/bingronghuang/effective-que-maass-lean/releases/download/phase-space-components-2026-12-15/maass_que_lean_with_phase_components_bea93a48a249.zip)

The named archive contains the surface project and the checked PhaseSpace
sources, fixed snapshots, coverage/input tables, exact build logs and full
declaration audit. A clone of this reader repository, or GitHub's
automatic source ZIP, contains the reader pages rather than the proof project.

Archive SHA256:

```text
4634AFA73D1D9B500043C5DB6FF519C69566E7D06930A300B1D0C014394C89BB
```

After obtaining the pinned dependencies, run
`bash scripts/phase_space/check.sh`. See the
[reproduction guide](PHASE_SPACE_REPRODUCE.md),
[dependency map](PHASE_SPACE_DEPENDENCIES.md), and the detailed notes on
[holomorphic inputs](PHASE_SPACE_HOLOMORPHIC.md),
[spectral summation](PHASE_SPACE_SPECTRAL.md), and
[Whittaker moments](PHASE_SPACE_WHITTAKER.md).

This evidence establishes the stated formal implications. It does not
complete the remaining automorphic identifications or certify executable
algorithms for every effective constant. No copyright license is selected
on the author's behalf.
