# Effective QUE for Maass: Lean 4 formalization

**Private working repository pending the paper's public release.** Access to
the pages and proof packages requires an authorized GitHub account. The
repository can be made public after the paper is released.

The main development is **Surface**, for effective QUE on the modular
surface. Its scope, inputs, results and verification evidence are presented
first. **PhaseSpace** is a separate, secondary extension described at the
end of this page.

[Surface: main development](#surface-main-development) ·
[PhaseSpace: secondary extension](#phasespace-secondary-extension) ·
[Chinese project guide](PROJECT_GUIDE_ZH.md)

## Surface: main development

This project formalizes the quantitative QUE argument in Bingrong Huang's
*Effective QUE for Maass*, covering the stated proof chains in Sections 2–6
and the appendix. It provides Lean sources, a manuscript correspondence
table, a statement review, explicit input interfaces, locked dependencies,
and reproducible build and axiom-audit records.

**The main conclusions are proved from explicitly stated arithmetic,
analytic, spectral and geometric inputs.** The formal development establishes
the implications between those inputs and the conclusions. Identifying all
inputs with actual Maass forms and completing the modular-surface geometric
realization are separate obligations, detailed below.

[Statement review](VERIFICATION_REPORT_EN.md) ·
[Assumptions and library support](ASSUMPTIONS.md) ·
[Manuscript correspondence](COVERAGE.md) ·
[Chinese report](VERIFICATION_REPORT_ZH.md)

### Mathematical results and proof chain

| Part of the paper | Formalized argument |
|---|---|
| Section 2 | Hecke and Satake identities, conductor and normalization calculations, the eighth prime moment, adjoint Euler comparison, and derived Bessel and coefficient bounds |
| Section 3 | Spectral energy with the ordinary weighted C³ norm, weighted spectral sums, period estimates and the spectral QUE estimate |
| Section 4 | The rough and small prime moments, exceptional-set estimate, affine sieve application, shifted-sum estimate and limiting exponent |
| Section 5 | Poincaré and Fourier manipulations, signed coefficient identities, partition estimates, continuous zero mode and mass normalization |
| Section 6 | Combination of the adjoint ranges, strict parameter inequalities, explicit parameter selection, the uniform quantitative conclusion and qualitative limit |
| Appendix | Local second moments, coefficient moments, contour and Fourier arguments, sampled-block estimates and the degree-three and degree-six weak bounds |
| Domain and shrinking-ball corollaries | Positive-measure smoothing and actual mass-integral deductions, conditional on the required cutoff families; local convolution derivatives, finite averaging and patching, and actual upper-half-plane area bounds |

The [correspondence table](COVERAGE.md) gives the Lean proof routes
and the scope of each manuscript item. A row in this table does not assert
that every upstream theorem used there has been re-proved in Lean.

The parameter argument covers `0 < δ3, δ6 ≤ 1` and proves the saving

```math
\eta=\min\left\{\frac{\delta_6^2}{24}
 (1+\delta_6/18),\frac{\delta_3^2}{16}\right\}.
```

The appendix supplies the weak exponents `δ3 = 2/3` and `δ6 = 29/42` from
its stated inputs. The resulting saving is exactly
`660185/32006016 > 1/50`. With realized cutoff data, a smooth-test saving
`η` yields a domain rate `η/4` and a relative-ball rate `(η−5β)/4` for
`0 < β < η/5`. Parameter inequalities and rational comparisons are Lean
proofs, not numerical experiments.

### Inputs and remaining realization obligations

The retained inputs are explicit hypotheses or fields of structures, not
added mathematical axioms. Their types specify the objects, normalization,
ranges and uniform constants consumed by the proofs. The
[input table](ASSUMPTIONS.md) identifies their exact source files
and links to applicable mathlib results at the pinned revision.

| Input group | What is supplied |
|---|---|
| Spectral theory | Automorphic Parseval with its discrete and continuous spectra, spectral coefficient and integration-by-parts identities, Weyl counting, and the stated uniform sup-norm bound |
| Period and special-function formulas | Watson's formula, unfolding and parity identities, Bessel identities, and the required uniform per-factor Gamma estimates |
| Arithmetic and L-functions | The common Hecke/Satake family, original analytic continuation, functional equations and Euler/Hadamard identities, real nonvanishing near 1, adjoint lower bounds and analytic zero data, symmetric fourth theory and its logarithmic-derivative bound, and elementary analytic bounds in the period interfaces |
| Sieve | A uniform classical large-sieve theorem for intervals and excluded residue classes; the project's shifted-sum application and moment deductions are proved |
| Geometric and continuous-spectrum realization | The actual modular test space, coordinate charts and pullbacks, the cusp-mass bound, Eisenstein growth and Mellin-contour/constant-term identities, cutoff-family identification, domain boundary strips, and quotient projection and multiplicity estimates |

The local convolution derivatives and their C³ estimates, finite products
and sums, and ball/annulus estimates for mathlib's actual Poincaré metric
and invariant measure are proved. Completing the corresponding modular
atlas and test-family connections still requires work. The area estimates
use sufficient uniform bounds; equality with the exact radial area formula
is not established for the actual measure in these modules.

The normalization is the unnormalized area `dμ = dx dy/y²`, total area
`π/3`, mass density `|φ|²`, and constant contribution `3/π`. The test norm
uses the paper's ten ordinary partial derivatives through order three,
with the corresponding powers of height. The statement review checks these
objects, the order of the uniform quantifiers, parameter ranges, and the
use of the same arithmetic data in the body and appendix.

Explicit real formulas and uniform existence statements do not certify
executable numerical algorithms for all effective constants and starting
ranges. Full algorithmic effectivity remains outside the formalization.
The varying-level remark concerns a different family and is also outside
this level one development.

### Build and audit evidence

The integrated build and complete declaration audit passed on
**15 December 2026 (Asia/Shanghai)**.

| Check | Result |
|---|---|
| Production Lean sources | 357; integrated build successful |
| Audited project declarations | 6,313, including private declarations and generated helpers |
| Permitted axiom dependencies | Only `propext`, `Classical.choice` and `Quot.sound` |
| Production source scan | No `sorry`, `admit`, added mathematical `axiom` or `native_decide` |
| Toolchain | Lean 4.36.0; mathlib and dependency revisions locked |

Declaration counts include definitions and generated helpers; they are not
counts of independent manuscript theorems. Compatibility and style warnings
are retained in the successful build log. The statement review is an
internal mathematical correspondence check, distinct from the kernel audit.

In the source package, `logs/verified-checkpoint.json` records the checked
source hashes and the hashes of the complete build and axiom logs. The
audit establishes that the formal conclusions follow from their displayed
hypotheses; it does not by itself establish the outstanding realizations.

### Obtain the proof project and reproduce

[Repository](https://github.com/bingronghuang/effective-que-maass-lean) ·
[Surface proof package](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-15)

Download **[maass_que_lean_verified_4f25a1accb07.zip](https://github.com/bingronghuang/effective-que-maass-lean/releases/download/checkpoint-2026-12-15/maass_que_lean_verified_4f25a1accb07.zip)**
from the release while signed in with repository access. This named
attachment contains the complete surface proof project.
GitHub's automatically generated **Source code (zip/tar.gz)** and a clone
of the landing repository contain reader pages rather than the Lean project.

Extract the named archive. With Git, Python 3 and elan on Linux, macOS or
WSL, enter its source directory and run:

```sh
bash scripts/reproduce.sh
```

The script uses `lean-toolchain` and `lake-manifest.json`, builds the
integrated root, enumerates the project declarations and checks all axiom
dependencies. `PUBLICATION_MANIFEST.json` lists the packaged file hashes;
the release page records the ZIP checksum.

Readers who prefer a mathematical explanation can begin with the four
documents linked above. Detailed proof notes cover
[convolution derivatives](CUTOFF_DERIVATIVES.md),
[finite patching](FINITE_PATCHING.md),
[hyperbolic measure](HYPERBOLIC_MEASURE.md), and
[parameters and smoothing](PARAMETERS_AND_SMOOTHING.md).

The fixed manuscript snapshot SHA256 is:

```text
4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD
```

The verification refers to this snapshot. No copyright license is selected
on the author's behalf.

## PhaseSpace: secondary extension

The independent PhaseSpace development studies canonical Wigner pairings
on `SL2(Z)\SL2(R)`, with arbitrary smooth tests in a fixed compact set,
the ordinary weighted `C4` norm, and the target logarithmic saving `1/50`.
It shares the pinned toolchain and applicable Surface proofs, retaining
their hypotheses. **The canonical Wigner QUE main theorem remains
incomplete.** Wigner pairings are not assumed to be positive measures.

Checked components include infinite angular pairings, holomorphic
coefficient moments and frequency summation, spectral summation and a
noncompact weighted `L2` pairing, Whittaker energy and mass deductions,
covering vector-field identities, and strict parameter comparisons.
Uniform Gamma/Fourier and Whittaker pointwise estimates, complete spectral
and quotient realizations, and the final geometric assembly remain open.

The separate integrated audit covers 23 PhaseSpace sources (including the
root) and 355 PhaseSpace declarations, within 380 sources and 6,668
declarations overall. These include generated helpers and do not measure
the percentage of the manuscript proved. The fixed Surface package and
its own audit remain separate.

[PhaseSpace overview](PHASE_SPACE.md) ·
[Coverage](PHASE_SPACE_COVERAGE.md) ·
[Inputs and open obligations](PHASE_SPACE_INPUTS.md) ·
[Reproduction](PHASE_SPACE_REPRODUCE.md) ·
[Chinese report](PHASE_SPACE_REPORT_ZH.md)

The [PhaseSpace component package](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15)
contains the checked extension together with the Surface sources. It is
marked as a partial component release and requires repository access.
