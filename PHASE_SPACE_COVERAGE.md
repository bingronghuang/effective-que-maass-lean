# PhaseSpace: manuscript correspondence

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

**The canonical Wigner QUE theorem is not yet fully formalized.** This
table separates component proofs from complete manuscript claims. Build
and axiom-audit evidence for the included sources is recorded in
[`logs/phase_space/verified-checkpoint.json`](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
That evidence certifies the formal implications, not the open realizations
listed in [INPUTS.md](PHASE_SPACE_INPUTS.md).

The fixed source is
[`effective_que_phase_space_snapshot.tex`](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15),
SHA256 `BEA93A48A249CC5BC653C6FEEF0A87E85AAC935F92357F2C538DF08C36D5D5F0`.
Source labels below refer to that file.

| Source obligation | Lean proof route | Precisely what is covered | Still needed for the manuscript claim |
|---|---|---|---|
| Section 2, `eq:wigner` | `AngularPairing`, `AngularWigner` | Actual integral Cauchy–Schwarz for unit L² vectors; twice differentiable periodic profile coefficients; absolute convergence over every integer weight; integrability of every term including weight zero | Quotient and rotation action, period-pi identification, canonical vectors and phases, Haar normalization, and quantitative angular-tail bound |
| Section 3, degree-six coefficients | `HolomorphicCoefficients` | Actual complex coefficients from degree-two bounded prime-power traces and the adjoint coefficients; absolute convergence and the fourth block moment | Identification with the logarithmic derivative of the actual automorphic L-function |
| Section 3, real Gamma parameters and conductor | `HolomorphicConductor`; `Holomorphic.conductor_log_lower` | All six complex parameters, including real shifts; explicit comparison `4*t^4*(3+k)^2 ≤ C ≤ 256*t^4*(3+k)^2` for `2 ≤ k`, `3 ≤ t`, `k ≤ t`, including the source range `k ≤ t^(1/4)`; logarithmic lower comparison | Uniform Gamma and Fourier estimates for those parameters |
| Section 3, central blocks | `HolomorphicCentral` | Central block bound from the reused raw Rankin/local inputs and an actual higher-prime-power sum | Realization of those original inputs for the common automorphic family; the proved sufficient exponential tail is weaker than the source's displayed tail, as recorded in `Holomorphic.md` |
| Section 3, frequency sum and `lem:holomorphic` | `HolomorphicSampling`; `Holomorphic.weak_bound_of_fourier_inputs` | Full positive/negative-frequency central, middle and far summation with true infinite sums; fourth moment and `L^(1/3)` split; conditional `L^(-5/6)` composition | Real-shift Gamma/Fourier global and shell energies, contour sampling formula, actual central L-value and conductor substitution, uniform weight-range wrapper. **The lemma is not closed.** |
| Section 4, low spectral summation | `SpectralDyadic`, `SpectralSummation` | A genuine measure integral from measurable cubic dyadic counting; reciprocal-energy integrability; weighted Cauchy–Schwarz; actual complex restricted period integral | The complete automorphic measure, discrete/continuous count and spectral-coefficient realization |
| Section 4, eigenvalues and low period | `SpectralEigenvalues`, `SpectralPeriods` | Both angular-weight signs, principal and discrete eigenvalue inequalities, lowest weight `2*l`, low-cutoff ranges, scalar deductions from Nelson-type input and individual L-value estimates | Exact canonical-vector normalization and uniformity of Nelson's input; actual L-value bounds and spectral identification |
| Section 4, high energy | `SpectralHighEnergy` | Actual restricted integral above `sqrt(t)/4`; factors `64` and `8`; `t^(-1/4)` decay from fourth energy | Continuous Wigner pairing identification, joint Plancherel, and the fourth-order ordinary weighted `C4` expansion. **`prop:spectral` is not closed.** |
| Section 4, noncompact angular pairing | `SpectralWignerExtension`: `Wigner.extension_bound`, `Wigner.difference_bound` | Actual integral pairing over every integer weight for a measurable bounded main function and unit L² vectors; absolute convergence from the weighted L² coefficient energy and a difference bound; no compact-support hypothesis; difference-energy summability is derived | Identification with the canonical quotient pairing and the actual high joint spectral projection |
| Section 5, Gamma normalization | `WhittakerGamma` | Actual `Complex.Gamma`, positive and negative integer recurrences, reciprocal normalization | Identification with the paper's actual Whittaker function |
| Section 5, energy and normalized mass | `WhittakerDifferential`, `WhittakerMassAlgebra`, `WhittakerMoments`, `WhittakerMass` | Improper integration by parts from actual derivatives/ODE/endpoints; energy and two moment recurrences; integral Cauchy–Schwarz; positive-weight growth and negative-weight monotonicity; actual change of variables and normalized mass bound | Classical Whittaker ODE/recurrence/asymptotic realization, moment convergence and initial Mellin value |
| Section 5, ODE coefficient ranges | `WhittakerPotential` | Rational potential inequalities in oscillatory and recessive ranges | Small-argument amplitude and energy-variation integral, exponential-tail comparison, and dyadic bound. **`lem:whittaker` is not closed.** |
| Section 6, `eq:three-fields`, `eq:divergence-decomposition` | `CoveringFields.field_combination`, `.divergence_coefficients`, `.divergence_decomposition` | The exact coordinate vector fields, actual derivatives of the rational coefficients, and Fréchet product rule for complex differentiable functions | Left-translation pushforwards, compact quotient lift, construction of the angular primitive and periodization |
| Section 6, `lem:weighted-period`, `prop:nonzero-angles` | Applicable surface shifted-sum and Fourier modules are available; the new coordinate identities supply one part | Reuse preserves the surface modules' actual hypotheses | Signed normalized Whittaker expansion, unfolding, length/shift ranges, opposite-sign and tail bounds, horizontal zero-mode cancellation, four-derivative coefficient estimate and infinite double-series assembly. **Both claims remain open.** |
| Section 7, exponent and range assembly | `Parameters`, `ParametersClosing` | Exact fractional-power comparison, strict `1/50` margins, large-adjoint division, polynomial absorption and uniform bounded-range scalar implication | Supply the two completed analytic estimates, the zero-mode identification and the actual bounded Wigner estimate. **`thm:phase` remains open.** |

## Statement review

The source requires arbitrary smooth tests in a fixed compact set. The
formal angular convergence theorem uses all `m : Z`; it is not a theorem
only about K-finite tests. The spectral integral lemmas permit general
measures, but this flexibility must not be confused with a construction of
the full automorphic spectral measure.

The differential fields are represented on `(x,y,theta)` coordinates, with
`y ≠ 0`; the manuscript's domain `y > 0` lies within that range. Their
product-rule theorem accepts an arbitrary differentiable complex function.
Supplying an angular primitive is a later geometric step, not an assumption
that the divergence identity already holds.

The normalized Whittaker mass is derived from original differential,
endpoint and base-value inputs. The new mass bound is not included among
the family's input fields. Small-argument and large-argument pointwise
estimates remain distinct from this integral statement.

The final scalar implication takes analytic range estimates as explicit
hypotheses. Its name and this table do not treat it as a proof of the
canonical Wigner theorem. Uniformity of concrete constants must hold
before choosing the test function, angular weight and main spectral
parameter. Wigner positivity is never used.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
