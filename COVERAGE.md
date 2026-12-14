# Surface: Manuscript-to-proof correspondence

[Project homepage](README.md#surface-main-development) · **Surface — main development**

This project formalizes the conditional proof chains for Sections 2–6
and the appendix of *Effective QUE for Maass*. It includes the arithmetic
and analytic deductions, the assembly of quantitative QUE, and the
measure-theoretic deductions for fixed domains and shrinking balls.
The integrated entry point is `PaperRevision.lean`.

**The theorems about Maass forms are conditional on the stated upstream
inputs and their realization for the intended family.** The local
convolution constructions and upper-half-plane area estimates concern
actual functions, derivatives, metric sets and measures. The complete
modular quotient, test-space connections and algorithms for every
effective constant remain realization obligations.

The source is the fixed manuscript snapshot with SHA256

```text
4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD
```

The integrated build contains 357 production Lean source files. Its
complete axiom audit checks 6,313 declarations, including definitions,
private declarations and generated helpers. These are not counts of
independent manuscript theorems. Lean is pinned to 4.36.0; mathlib is
pinned to `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`, and all dependency
revisions are recorded in `lake-manifest.json`. The
verification record (archive: `logs/verified-checkpoint.json`) identifies the
compiled sources by hash and links the successful build and axiom logs.

## Mathematical objects and normalization

| Object or convention | Formal route | Interpretation |
|---|---|---|
| Mass and area pairings | `Section3.MassNormalization`, `Section56.MassMeasure` | Actual integrals against the measure and its density `‖φ‖²`; the constant term is `(3/π) μ(ψ)` |
| Ordinary weighted C³ norm | `Section3.TestFunctionEnergy`, `Section3.C3Norm`, `Section3.Conditional.EnergyFamily` | Sum of the suprema of the ten ordinary partial derivatives of orders at most three, with the corresponding powers of the height coordinate |
| Shared spectral and test data | `Section3.Conditional.CoreData` | The mass, test function, test norm, spectral parameter and L-values used throughout the family; concrete Maass and modular-surface realization is required |
| Shared arithmetic and analytic data | `FullPaper.RawArithmetic`, `PaperUpdate.RawArithmetic`, `PaperUpdate.BodyData`, `PaperUpdate.AppendixData` | The coefficient, Satake, Rankin, adjoint and central-value objects are linked to the same family; the body is indexed by its actual parameter |

## Section 2: arithmetic and analytic preliminaries

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| Hecke relations, Rankin coefficients, conductors and normalization | `Section2`, `FullPaper` and `PaperUpdate.ArithmeticInput` | Algebraic and analytic consequences of the linked coefficient and L-function data; the family and its original identities remain explicit inputs |
| Lemma 2.1, `arith:prime-eight` | `Section2.ArithmeticEighth`; `Appendix.PrimePower.eighth_moment`, `eighth_moment_prime_powers`; `PaperUpdate.RawArithmetic.toOld` | Eighth moments, including the prime-power contribution, are derived from Satake data, positive symmetric fourth series and the stated original logarithmic-derivative input |
| Lemma 2.2, `lem:euler` | `Section2.Euler*` and the arithmetic family constructors | Zero multiplicity inclusion, the small zero-free rectangle, logarithmic-derivative control, integration, undamping and endpoint comparison; original analytic factorization, Euler/Hadamard, Gamma and adjoint inputs remain explicit |
| Lemma 2.3, `lem:bessel-estimates` | `Section2.Bessel*`, `CoefficientGrowth`, `CoefficientGlobal`; `FullPaper.BesselFamily` | Bessel and coefficient estimates used in the Fourier argument; the original special-function identities and their application to the Maass family are inputs |

## Section 3: spectral estimates

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| Lemma 3.1, `lem:weak-subconvexity` | `PaperUpdate.AppendixWeak`, `AppendixData.toSplitWeakBounds` | The appendix constructs the degree-three and degree-six weak bounds, with exponents `2/3` and `29/42`, for the body's identical arithmetic and spectral data |
| Lemma 3.2, `lem:spectral-coefficients` | `Section3.Conditional.SpectralCoefficients.lemma32`, `spectral_energy_expanded`, `weighted_spectral_sum` | The ordinary-derivative energy and weighted spectral-coefficient bounds follow from the raw Parseval, integration-by-parts and Weyl inputs |
| Cuspidal and continuous period estimates | `Section3.Conditional.PeriodFamily`, `PaperUpdate.SpectralSplit` | The discrete logarithmic exponent is `−δ6/2`; the continuous exponent is `−δ3`. Watson, unfolding and the indicated original analytic bounds are inputs |
| Proposition 3.3, `prop:large-A` | `PaperUpdate.SpectralEstimate.proposition_bound` | The complete spectral estimate retains the two distinct logarithmic powers and the high-spectrum term, with uniform constants |

Automorphic Parseval is an explicit hypothesis for the modular spectral
expansion. The pinned library's Euclidean Fourier transform and spectral
theory are used only where their hypotheses apply. The exact retained
interfaces and library links are listed in [Upstream inputs](ASSUMPTIONS.md).

## Section 4: shifted convolution sums

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| Moments over large primes and Lemma 4.2, `arith:rough-moment` | The large-prime, divisor and prime-power modules in `Section4` | Interval moment bounds are derived from coefficient and prime-moment data, including the higher prime-power contribution |
| Lemma 4.3, `arith:exceptional-set` | The exceptional-set and Rankin modules in `Section4` | The contribution from integers with large small prime parts is bounded using the linked Rankin and adjoint data |
| Lemma 4.4, `arith:small-moment` | `Section4.Conditional.Sieve` and the small-prime sieve modules | Coprime grouping, affine residue classes and the sieve denominator are constructed; the classical large sieve remains an original input |
| Proposition 4.1, `prop:shifted` | `Section4.Conditional.Shifted` and the arithmetic family constructors | The absolute shifted sum bound follows for `0<a<1`, `4<k<8`, positive losses and the stated interval/shift ranges; constants and starting values precede the form, interval and signed shift |
| Saving function and Corollary 4.5, `arith:limiting-exponent` | `Section4.Exponent`, `EffectiveEndpoint`, `EndpointSeries`, `CorollaryAnalysis`, `Section4.Conditional.Corollary` | The real-power saving, its positive lower bound, the choice of `k<8`, the endpoint saving and its remainder estimates are proved |

The formal shifted sum uses the conditions `1 ≤ n ≤ N` and `n+h ≥ 1`,
with `h` an integer. The proposition keeps
`tφ^(1−ε₀) ≤ N ≤ tφ^(1+ε₀)`, `0<ε₀≤1/2`, `0<|h|≤N`, and the small-adjoint
hypothesis. Proposition 4.1 and its three key lemmas are derived theorems
within the stated arithmetic and large sieve inputs.

## Section 5: geometric recovery

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| Poincare estimate, `geom:poincare-estimate` | `Section56.Poincare*`, connected to the shifted-sum corollary | Bounds for the actual unfolded coefficients, using the Bessel family, interval conversion, small shifts and tail estimates |
| Horizontal Fourier coefficients, `lem:horizontal-fourier` | The Fourier, multiplier and partition modules in `Section56`; `PaperRevision.SignedFourier` | Ordinary derivative control, Fourier summation and the signed coefficient convention, including the absolute shifted-product identity |
| Incomplete Eisenstein unfolding | The zero-mode, unfolding and spectral realization modules in `Section56` | The zero-frequency and mass identities from the specified spectral and unfolding inputs; the required horizontal spectral identity remains a realization input |
| Direct partition, `lem:direct-partition` | `PaperUpdate.SpectralContinuous`, `SpectralRecovery` | The actual partition is summed and its zero-frequency contribution is bounded using `δ3`; its direct continuous constant uses the degree-three weak bound |
| Proposition 5.1, `prop:geometric` | `Section56` geometric recovery and the `BodyData` constructor | The geometric estimate is assembled with the same coefficient, mass, area and C³ data; concrete test/partition realization remains explicit |

## Section 6: quantitative QUE and parameter selection

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| General saving conditions, `eq:saving-conditions` | `PaperUpdate.Optimization.SavingConditions`, `AssemblyRanges` | The middle/small parameter choices and the exhaustive three adjoint ranges, using all four strict saving inequalities |
| Formula `eq:input-saving` and endpoint inequalities | `PaperRevision.OptimizationBounds`, `Optimization`, `ExplicitParameters` | Full range `0<δ3,δ6≤1`, the exact saving formula, strict endpoint margins, and an explicit valid choice of `a` |
| Quantitative conclusion, `eq:QUE-delta` | `PaperUpdate.AssemblyFinal.quantitative_que`; `PaperRevision.quantitative_que_general_explicit` | One positive constant before the form and test; the same actual integral discrepancy and ordinary C³ norm; the body is supplied at the displayed parameter |
| Theorem 1.1 with saving `1/50`, `eq:main-QUE` | `PaperUpdate.main_theorem` | Body data at `a=13/40`, the proved choice `b=1/2`, and appendix data indexed by that body's arithmetic family; bounded spectral parameters are included |
| Appendix-to-main theorem at the explicit general parameter | `PaperRevision.default_main_theorem_explicit` | Same-family appendix data imply the saving `660185/32006016`, whose positive excess over `1/50` is proved exactly |
| Qualitative QUE | `PaperUpdate.qualitative_main_theorem`; `PaperRevision.qualitative_que_general_explicit` | Convergence for each fixed test along any family whose spectral parameter tends to infinity |

The general saving is

```math
\eta=\min\left\{
 \frac{\delta_6^2}{24}\left(1+\frac{\delta_6}{18}\right),
 \frac{\delta_3^2}{16}\right\}.
```

The type `BodyData R a` makes the parameter part of the input. A main
theorem using `explicitA δ3 δ6` requires body data at that value. Its
default appendix input has type `AppendixData E.arithmetic`, for the same
body `E`. These interfaces retain the parameter dependence and the
identity of the arithmetic family.

## Fixed domains and shrinking balls

| Mathematical step | Formal route | Proved content and input boundary |
|---|---|---|
| Positive-measure cutoff sandwich | `PaperRevision.SmoothingBasic`, `SmoothingFamily`, `Domains` | Pointwise cutoff inequalities give actual integral bounds; set mass is identified with the integral of `‖φ‖²` |
| Local mollification and finite stabilizers | `CutoffConvolution`, `CutoffAveraging` | Normalized convolution, smoothness, compact support, indicator sandwich, finite invariant averaging and derivative-compatible averaged jets |
| Ordinary convolution derivatives | `CutoffDerivatives`, `CutoffDerivativesJet`, `CutoffDerivativesScaling`, `CutoffDerivativesBump` | Differentiation under the integral, mixed-partial symmetry, exact scaling and identification with the normalized cutoff |
| Finite patching and derivative support | `CutoffPatching`, `CutoffPatchingBounds`, `CutoffPatchingConvolution`, `CutoffDerivativesSupport`, `CutoffSupport` | Actual products and sums satisfy a weighted C³ bound of order `h⁻³`; value support of fixed multipliers yields derivative support, including on unbounded domains |
| Hyperbolic ball and annulus area | `HyperbolicMeasure`, `HyperbolicMeasureAnnulus`; `GeometryHyperbolic` | Actual Poincare metric/invariant-measure bounds of orders `r²` and `rh`, uniform in all centers; separate estimates for the radial expression are also proved |
| Quantitative cutoff data | `SmoothingConstruction`, `SmoothingFromUpperHalfPlane` | Norm, gap and area fields follow from raw convolution identities, strip information and quotient projection/multiplicity; the UHP route uses actual metric-ball and annulus measures |
| Fixed domains, `cor:domains`, `eq:domain-QUE` | `Domains`, `GeneralSmoothing` | A smooth-test saving `η>0` gives domain error `(log tφ)^(−η/4)`, including bounded-range compensation; `η=1/50` gives `1/200` |
| Shrinking balls, `cor:shrinking-balls`, `eq:shrinking-ball-QUE` | `Balls`, `SmoothingParameters`, `GeneralSmoothingParameters`, `GeneralSmoothing` | For `r=(log tφ)^(−β)` and `0<β<η/5`, actual relative mass has saving `(η−5β)/4`, with one starting range for every center; `η=1/50` gives `(1−250β)/200` |

Module names without another prefix in this table are under
`PaperRevision`. The final set conclusions require realized cutoff data
in the same test space as the smooth theorem. Constructing these data for
every relatively compact domain with piecewise smooth boundary, or every
fixed compact family of modular balls, remains conditional. The common
kernel identities have not been shown to follow from the complete
nonlinear atlas construction. The actual upper-half-plane area bounds
do not assert the exact radial area formula or quotient multiplicity.

## Appendix: uniform weak subconvexity

| Manuscript item | Formal route | Proved content and input boundary |
|---|---|---|
| Local second moment, `app:local-second-moment` | `Appendix.Local.local_prime_second_moment` and the `LocalRankin*`, correlation and contour modules | Rankin logarithms, correlation, contour shift, positive tails and the prime window from the stated original L-function inputs |
| Coefficient moments, `app:coefficient-moments` | `CoefficientLogMoments`, `CoefficientCentralLog`, `Local.central_sixth_moment`; `PaperUpdate.AppendixMoments` | Coefficient blocks, global fourth/eight-thirds and central sixth moments, including higher prime powers |
| Fourier estimates, `app:fourier-estimates` | `FourierActualLemma`, `SamplingFinal`, `FourierPhysicalDifference*`, `WeakActualBounds` | The integral representation, contour identities, smoothness, rapid decay, sampling and global/shell energies for the actual functions |
| Sampled-block inequality and frequency summation | `FourierLiteralSampling`, `WeakGeometry`, `WeakDyadic`, `WeakDegreeThree`, `WeakDegreeSix` | Both signs and the near/middle/far ranges, including the first far dyadic shell and convergent tails |
| Central weak bounds, `eq:weak-delta` | `Appendix.Weak.actual_degreeThree_weak`, `actual_degreeSix_weak`; `PaperUpdate.AppendixWeak` | The coefficient and moment constructors supply the inputs to both weak bounds for the same degree-three and degree-six central values |

Unqualified module names in this table are under `Appendix`. The
original analytic continuation, Euler identities, functional equations,
growth and per-factor Gamma inputs remain explicit. The local moment,
Fourier estimates and final weak bounds are derived within that boundary.

## Interpreting the result

The [statement review](VERIFICATION_REPORT_EN.md) explains the objects,
parameter ranges, normalization and order of constants. The
[upstream-input table](ASSUMPTIONS.md) identifies the retained formal
interfaces and the pinned library results.

The remaining obligations are the actual Maass-family realization,
the stated original arithmetic and analytic inputs, the modular atlas
and test-space identifications, appropriate domain strips and quotient
estimates, and algorithmic effectivity of all constants. The varying-level
remark concerns a different family and is outside this development.
Bibliographic attributions and prose are not mathematical declarations
certified by the kernel audit.
