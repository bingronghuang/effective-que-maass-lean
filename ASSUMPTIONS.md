# Surface: Upstream inputs and library support

[Project homepage](README.md#surface-main-development) · **Surface — main development**

This document describes the mathematical inputs to the project's
formalization of Sections 2–6 and the appendix. The main theorems are
kernel-checked implications from explicit arithmetic, analytic and
geometric data. Foundational automorphic results remain inputs;
identifying all of the supplied data with the intended Maass forms and
modular surface is a separate realization obligation.

The manuscript is fixed by
`SOURCE_MANIFEST.json` (archive: `SOURCE_MANIFEST.json`). The definitions,
hypotheses and uniformity conditions in the linked Lean interfaces
specify the exact versions used by the proofs.

The following audit uses mathlib commit
`fc4f59e577feb1a4956671bc04ac18aaaf8cd842`, with Lean 4.36.0. Links to
library code are fixed to that revision.

## Library support

| Subject | Available result | What it establishes here |
|---|---|---|
| Euclidean Fourier Plancherel | [`MeasureTheory.Lp.fourierTransformₗᵢ`, `norm_fourier_eq`, `inner_fourier_eq`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Fourier/LpSpace.lean) | An actual isometric Fourier transform on Euclidean L². The appendix's normalization and integral bridges are project proofs. This is not automorphic Parseval. |
| Spectral theory | [`Analysis/InnerProductSpace/Spectrum`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/InnerProductSpace/Spectrum.lean) | Finite dimensional self-adjoint diagonalization and results on compact self-adjoint operators. These hypotheses do not supply the unbounded modular Laplacian and its Eisenstein continuous spectrum. |
| Mixed partial derivatives | [`ContDiffAt.isSymmSndFDerivAt`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Calculus/FDeriv/Symmetric.lean) | Schwarz symmetry for actual Fréchet derivatives. The convolution jet uses this theorem to establish compatibility of ordinary partial derivatives. |
| Hyperbolic metric | [`UpperHalfPlane.image_coe_ball`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Complex/UpperHalfPlane/Metric.lean) | The exact Euclidean image of a ball in the actual Poincaré metric. This supplies geometry, not merely an expression called an area. |
| Hyperbolic measure | [`UpperHalfPlane.volume_def`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/Complex/UpperHalfPlane/Measure.lean) | The actual invariant measure with density `1 / y²`. The project derives ball and annulus estimates from this measure and the metric. |

The pinned
[`NumberTheory/ModularForms/EisensteinSeries`](https://github.com/leanprover-community/mathlib4/tree/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/NumberTheory/ModularForms/EisensteinSeries)
development concerns holomorphic modular forms. Its existence does not
discharge the real-analytic Eisenstein expansion used in this paper.
Likewise, the factorial formula in
[`Analysis/SpecialFunctions/Stirling`](https://github.com/leanprover-community/mathlib4/blob/fc4f59e577feb1a4956671bc04ac18aaaf8cd842/Mathlib/Analysis/SpecialFunctions/Stirling.lean)
is not the uniform complex Gamma estimate on vertical strips needed here.
The relevant library search and hypothesis inspection did not locate a
ready-made realization of this project's automorphic spectral interface.

## Retained mathematical inputs

The entries below are hypotheses or fields of explicit structures.
Their exact types, including domains and quantifier order, are part of
the provided sources. They are not declared as Lean axioms.

| Input | Exact project boundary | Internally proved consequences |
|---|---|---|
| Automorphic spectral Parseval | `Section3.SpectralPairing.RawParseval` (archive: `Section3/SpectralPairing.lean`): a universal L² pairing identity, with the constant contribution `3/π`, the discrete sum and continuous spectral measure `dt/(4π)` | Actual normalized mass pairing, integrability of the period energy, and its fourth-moment bound |
| Spectral integration by parts | `Section3.Conditional.EnergyFamily` (archive: `Section3/Conditional/EnergyFamily.lean`): coefficient relation, two raw Parseval identities and Green's identity | Cubic spectral energy identity and the bound using the ten ordinary partial derivatives in the paper's C³ norm |
| Weyl counting | `Section3.WeylCount` (archive: `Section3/WeylWeight.lean`), consumed by `CoreData.weyl`: finite spectral sublevel sets with exact membership and one quadratic counting constant, with multiplicity carried by the index type | Summability and quantitative bounds for the reciprocal cubic spectral weight |
| Normalized forms and sup norm | `Section3.Conditional.CoreData` (archive: `Section3/Conditional/Proposition.lean`): measurable forms, their L² normalization, and the uniform bound `abs(phi) <= C * sqrt(t_phi)` for the specified starting range, with links between mass coefficients and the spectral transform | Fourth-moment control from the sup norm and normalized mass, and the estimate for the high spectral range |
| Period formulas and elementary analytic bounds | `Section3.Conditional.PeriodPrimitives` (archive: `Section3/Conditional/PeriodFamily.lean`): Watson, parity vanishing, unfolding, convexity, adjoint and zeta bounds, and per-factor Gamma estimates | The paper's low-period estimates, including uniform control of the bounded auxiliary spectrum |
| Classical large sieve | `Section4.Conditional.Sieve.LargeSieveBound` (archive: `Section4/Conditional/Sieve.lean`): arbitrary intervals, prime sets and excluded residue classes, with one common constant | The actual affine residue classes, sieve denominator estimates and shifted-sum application; Proposition 4.1 is not installed as an input |
| L-function theory | `Appendix.RawLFunction` (archive: `Appendix/RawLFunction.lean`) and `Appendix.Local.RawRankin` (archive: `Appendix/LocalRankinInput.lean`): analytic continuation, Euler identities, functional equations, strip growth and the indicated pole removal | Contour shifts, local moments, Fourier estimates and the two appendix weak bounds |
| Per-factor Gamma asymptotics | `Section3.RawStirlingInput` (archive: `Section3/Periods.lean`), `Appendix.Fourier.RawStirling` (archive: `Appendix/FourierGamma.lean`) and `Appendix.Local.RawRankinStirling` (archive: `Appendix/LocalRankinInput.lean`): the stated Gamma-factor and Gamma-ratio bounds on their specified ranges | Products, conductor cancellations, and the resulting period, contour and Fourier estimates. The combined estimates are proved internally. |
| Bessel identities | `FullPaper.BesselFamily` (archive: `FullPaper/AnalyticInputs.lean`), through `Section2.BesselPrimitiveInput.RawData` (archive: `Section2/BesselPrimitiveInput.lean`): the primitive identities for the supplied Bessel function | Section 2 Bessel bounds and the subsequent Fourier argument |
| Symmetric fourth input | `FullPaper.SymmetricFourthInput` (archive: `FullPaper/SymmetricFourthInput.lean`) and `Appendix.PrimePower.Sym4Data` (archive: `Appendix/PrimePowerInput.lean`): the series identity for `0 < η ≤ 1`, the Soundararajan--Thorner logarithmic-derivative bound and local tensor traces at primes or prime powers | Nonnegative coefficients, the specialized conductor estimate, and the eighth prime and prime-power moments. The prime interface stores nonnegativity; the prime-power interface derives it from its coefficient identity. |
| Zeros and adjoint logarithmic derivatives | `Section2.Euler.AnalyticZeroData` (archive: `Section2/EulerMultiplicity.lean`) and `Section2.Euler.AdjointDifferentialData` (archive: `Section2/EulerLogIntegration.lean`): completed analytic factorization, zero-strip and conjugation data, real nonvanishing near 1, Euler/Hadamard identities, Gamma logarithmic-derivative bounds and the real differential identity | Zero multiplicity inclusion, the small zero-free rectangle, short-interval logarithmic-derivative control and comparison with the endpoint value |
| Shared arithmetic family | `PaperUpdate.RawArithmetic` (archive: `PaperUpdate/ArithmeticInput.lean`), its constructor for `FullPaper.RawArithmetic` (archive: `FullPaper/ArithmeticInputs.lean`), and `Section2.Euler.ArithmeticData` (archive: `Section2/EulerArithmetic.lean`): consistent Hecke/Satake coefficients, Rankin series and factorization, adjoint endpoint, large sieve and the quoted adjoint lower bound | The Section 2 arithmetic estimates and the shared arithmetic inputs to the shifted-sum, Fourier and appendix arguments |
| Appendix family compatibility | `PaperUpdate.AppendixData` (archive: `PaperUpdate/AppendixInput.lean`): Rankin analytic data, auxiliary-form Satake and symmetric fourth data, parity, degree-three and degree-six completed L-functions, and their identification with the central values in the same spectral family | The two weak bounds used by the default main theorem, with the same coefficients and spectral parameters as the body |
| Fourier normalization and unfolding | `FullPaper.NormalizationData` (archive: `FullPaper/FourierNormalization.lean`), `FullPaper.RawRealization` (archive: `FullPaper/DirectRaw.lean`), and `Section56.ManuscriptInputs.FixedUnfoldingData` (archive: `Section56/ManuscriptInputsDecomposition.lean`): the Eisenstein residue equation and literal Fourier/Poincaré unfolding identities | The normalized Fourier coefficient, period expressions, zero-mean identities and their ensuing bounds |
| Cusp and continuous-spectrum realization | `FullPaper.RawGeometricData` (archive: `FullPaper/GeometricRaw.lean`): coordinate and invariance data, cusp-mass bound, Eisenstein growth and Mellin-contour identity, and the constant-term spectral identity | Geometric recovery and its quantitative combination with the Fourier and shifted-sum estimates |
| Modular quotient and tests | `Section3.Conditional.CoreData` (archive: `Section3/Conditional/Proposition.lean`), `PaperUpdate.BodyData` (archive: `PaperUpdate/BodyFromRaw.lean`), `RealizedCutoffPair` (archive: `PaperRevision/SmoothingFamily.lean`), `DomainCutoffData` (archive: `PaperRevision/Domains.lean`), and `BallCutoffData` (archive: `PaperRevision/Balls.lean`) | Uniform conditional QUE and the domain/ball deductions. The actual modular atlas, pullback identities, periodization/test-space identification and quotient projection/multiplicity require realization. |

These interfaces include more than a bibliography citation: they state
the version consumed by the proof. Constants in a uniform input are
chosen before the varying form and auxiliary parameters. The explicit
parameter theorem takes body data at its actual chosen parameter, and
its default wrapper uses appendix data for the same arithmetic family.
The arithmetic and appendix family assemblies link the coefficient,
Rankin, Satake and adjoint objects to that same family. They fix uniform
constants and starting ranges before the varying form. The body also
requires the compatible fixed-coordinate, dyadic-partition and ordinary
derivative data in
`FixedMultiplierData` (archive: `Section56/ManuscriptInputsMultiplier.lean`)
and `FixedFourierData` / `FixedZeroData` (archive: `Section56/ManuscriptInputsPartition.lean`).
These realization data are not inferred merely from the existence of
abstract smooth functions.

Strip-growth constants in `RawLFunction` and `RawRankin` are allowed to
depend on a fixed form and strip. They are used to justify contour
convergence; this permitted dependence is distinct from the common
constants required by the quantitative estimates.

## Relation to the cited literature

The fixed manuscript cites Iwaniec and Kowalski, *Analytic Number Theory*,
Chapter 15 for spectral Parseval and Theorem 7.14 for the large sieve.
It cites Watson's thesis, Theorem 3, for the triple-product formula, and
Iwaniec--Sarnak, *L∞ norms of eigenfunctions of arithmetic surfaces*,
Annals of Mathematics 141 (1995), 301--320, for the quoted sup-norm input.
The cusp-mass input is attributed to Soundararajan, *Quantum unique
ergodicity for SL₂(Z)\\H*, Annals of Mathematics 172 (2010), 1529--1538,
Proposition 2 and its proof.

For the arithmetic inputs, the manuscript cites Soundararajan--Thorner,
*Weak subconvexity without a Ramanujan hypothesis*, Duke Mathematical
Journal 168 (2019), 1231--1268, for the logarithmic-derivative estimate.
It cites the Kim--Sarnak appendix to Kim's symmetric fourth paper for
the Satake bound, and Goldfeld--Hoffstein--Lieman's appendix to
Hoffstein--Lockhart, *Coefficients of Maass forms and the Siegel zero*,
Annals of Mathematics 140 (1994), 161--181, for the adjoint inputs.
The complete source attributions appear in the
fixed manuscript bibliography (archive: `source/quantitative_maass_que_snapshot.tex`).

These are the manuscript's source attributions. The input audit compares
the formal interfaces with the manuscript and the pinned library code;
it does not certify every cited book or article. A reviewer can check
the cited theorem against the displayed input without reading the rest
of the formal development first.

## Proof coverage and realization boundary

The project proves the parameter choice by an explicit formula, the
ordinary derivatives of actual convolutions, the finite product and
sum rules with quantitative C³ bounds, and the ball and annulus
estimates for the actual upper-half-plane measure. The
[geometry proof](HYPERBOLIC_MEASURE.md) and
[finite patching proof](FINITE_PATCHING.md) state their precise
hypotheses and constants.

The connector
`UpperHalfPlaneBallData.toBallCutoffData` (archive: `PaperRevision/SmoothingFromUpperHalfPlane.lean`)
uses those area estimates to derive the ball-area and boundary-gap
bounds. Its quotient projection, multiplicity, and test/cutoff
realization data remain explicit inputs. In particular, a proof of
Euclidean convolution identities does not by itself identify a cutoff
with a member of the modular-surface test space.

The realization of the modular-surface atlas and the identification of
all abstract forms with classical Maass forms remain outside the proved
chain. Algorithms for every effective constant have not been certified.
A closed formula involving real powers and square roots is
mathematically explicit; it is not by itself a verified numerical
approximation algorithm. The varying-level remark is outside the
level one development.

The axiom audit checks proof dependencies. The statement and input audit
checks a different issue: whether the formal assumptions and conclusions
express the intended mathematics. Both are necessary for interpreting
the result accurately.
