# PhaseSpace: holomorphic coefficients, frequency summation and parameters

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

The `PhaseSpace.Holomorphic` modules formalize the arithmetic blocks and the
near, middle, and far frequency summation in Section 3 of the
[fixed source](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
The `PhaseSpace.Parameters` modules formalize the scalar adjoint-range split
and bounded-range compensation in Section 7. **These modules do not constitute
a complete verification of Lemma `lem:holomorphic` or Theorem `thm:phase`.**

## Source correspondence

| Source step | Lean result | Scope |
|---|---|---|
| `eq:holo-coefficients` | `coefficient_prime_power`, `norm_coefficient`, `weight_eq` in [HolomorphicCoefficients](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | Literal complex coefficients with the von Mangoldt factor; the holomorphic trace satisfies the retained Deligne bound only on prime powers. |
| Absolute Euler convergence | `absolute_convergence` | Derived from the existing symmetric-fourth input and the proved eighth moment. |
| `eq:holo-block-four` | `block_fourth`, `fourth_global`, `fourth_conductor` | Fourth moments of the actual half-open logarithmic blocks, including convergence of the infinite series. No fourth block bound is an input. |
| `eq:holo-central-block` | `central_block` in [HolomorphicCentral](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | Derived from `RawRankin`, its original Stirling input, the companion's proved local second moment, and a proved higher-prime-power tail. |
| `eq:holo-conductor` | `gammaParameter`, `conductor_comparison_weight_range`, `conductor_quarter_bound` in [HolomorphicConductor](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | All six complex parameters include their real parts; explicit uniform comparison constants. The identity of this Gamma factor with that of the actual automorphic L-function remains a realization input. |
| `eq:unit-sampling`, central and middle frequencies | `bounded_near_samples`, `bounded_shell_samples` in [HolomorphicSampling](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | Actual unit intervals and Sobolev energy integrals. Both signs of the frequency are included. |
| Fourth-moment far frequencies and geometric sums | `sample_bound` | An actual infinite sample sum and genuinely truncated far dyadic series, with explicit constants. |
| Final saving `5/6` | `sampling_to_weak_bound`, `weak_bound_of_fourier_inputs` in [HolomorphicWeak](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | Conditional composition from the stated Fourier energy and contour-sampling estimates; these estimates for the weight-dependent Gamma parameters remain unfinished. |
| Section 7, split at `13/40` | `cubic_witness`, `cubic_comparison`, `shifted_saving`, `large_adjoint_factor`, `two_range_bound` in [Parameters](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | Exact real-power arithmetic; the spectral and nonzero-angle estimates remain explicit analytic premises of the scalar assembly. |
| Section 7, polynomial error and bounded initial range | `polynomial_error_absorption`, `bounded_range_absorption`, `extend_bounded_range` in [ParametersClosing](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15) | The same enlarged constant works for all tests. The bounded Wigner-pairing estimate itself is a separate obligation. |

## Arithmetic and uniformity

For the real Satake trace `a` and complex holomorphic trace `b`, the coefficient
is exactly

\[
c(n)=\Lambda(n)(a(n)^2-1)b(n),\qquad
w_\sigma(n)=|c(n)|n^{-\sigma}.
\]

The Deligne interface is `deligneBound b`: `norm (b n) <= 2` for prime powers
`n`. It imposes no condition away from prime powers, where the von Mangoldt
factor vanishes. In particular, it is a trace bound, not a false bound of 2
for all normalized Hecke coefficients at higher prime powers.

The fourth block proof gives

\[
M_\ell^4\le 16 C_{\rm Cheb}^3 E_\ell.
\]

The energy series is the existing proved eighth-moment construction from
`Sym4Data`. With `sigma = 1 + 1/L`, `L >= 1`, and `log t <= L`, the total fourth
moment is at most `fourthConstant error * L`. The constant depends on the
shared symmetric-fourth input bound, and not on `b`, the holomorphic weight,
the block, or `L`.

For `abs (l - L/2) <= L/20`, `L >= 100`, and `4 log t <= L`, the block lies in
the companion's proved local range `l >= max 2 ((3/2) log t)`. The prime part
is bounded by twice the local second moment. The higher-prime-power part is
bounded internally by `393216 exp(-l/8)`. This tail is weaker than the
source's displayed `O(exp(-l/4))`, but proves precisely the same uniform
conclusion `M_l <= centralConstant Gamma error`. The stronger displayed
tail is not certified by this module.

The six conductor parameters are

\[
\mu_{j,r}=(k-1)/2+r+2(j-1)it,
\quad j\in\{0,1,2\},\ r\in\{0,1\}.
\]

For `k >= 2`, `t >= 3`, and `k <= t^(1/4)`, the proof gives

\[
4t^4(3+k)^2\le\prod_{j,r}(3+|\mu_{j,r}|)
\le256t^4(3+k)^2,
\qquad \mathfrak C^{1/4}\le4t(3+k)^{1/2}.
\]

Thus the real parts have not been discarded. The comparison also implies
`4 log t <= log conductor`, the range input used for the central blocks.

## Frequency summation

The frequencies are the existing literal functions
`frequency positive L (log n)`, namely `log n - L/2` and `-log n - L/2`.
The functions `nearSample` and `shellSample` restrict the actual sample
series. Their block sets are finite sets of the actual contributing
logarithmic blocks, with the proved cardinality bounds `5 W` and `7 R`.

Let `W = L^(1/3)`. The explicit starting condition `L >= 1000` proves both
`W >= 2` and `W <= L/100`. After the fourth moment and central block bound,
the sample contributions before division by `L` are bounded by constants
times

\[
W^{1/2},\qquad L^{1/4}R^{-1/4},\qquad
L^{1/2}R^{-1/2}.
\]

The middle shells use the central block bound only when `R <= L/100`.
The far sum is restricted to shells with `R > L/100`; it is not replaced
by a full geometric series starting at `W`. Infinite-series convergence,
the frequency cover, the two signs, and this lower cutoff are all part of
the proof. The resulting sample sum is at most
`sampleConstant C D G H * L^(1/6)`. The additive 1 in the contour-sampling
formula is also absorbed, yielding the power `L^(-5/6)`.

The constants `G`, `H`, and `K` in `weak_bound_of_fourier_inputs` respectively
bound the global Fourier energy, shell Fourier energy, and contour-sampling
formula. To apply this result uniformly to holomorphic tests, one must still
construct these constants uniformly in `k` and `t`; the composition theorem
does not produce that missing analytic construction.

The theorem also leaves `E` and `L` as abstract real quantities and `f` as a
complex-valued function with the stated regularity and energy estimates.
There is not yet an actual-L-function wrapper identifying
`E = abs (F (1/2)) / conductor^(1/4)`, `L = log conductor`, and `f` with the
Fourier transform of the manuscript's displayed `U`, and then producing the
stated unnormalized bound in `t` and `k`. The proved conductor inequalities
are available components for that wrapper; they do not supply those
identifications by themselves.

## Reused results and remaining analytic obligations

The actual reusable components include the companion's Chebyshev weights,
weighted Holder inequalities, eighth moments, literal logarithmic blocks,
local Rankin second moment, unit-interval Sobolev inequality, block geometry,
frequency decomposition, and convergent truncated dyadic sums.

The existing `Appendix.WeakDegreeSix.degreeSix_sample_bound` cannot be used
unchanged: it uses the exponent `8/3`, a central sixth moment, and the cutoff
`L^(3/7)`. The present proof uses a fourth moment, a pointwise central block
bound, and `L^(1/3)`.

The existing `Appendix.Fourier.actual_fourier_estimates` also cannot be used
unchanged. Its `RawStirling` input and theorem require each real Gamma shift
to be 0 or 1, and its `gammaConductor` depends only on imaginary shifts.
Holomorphic shifts `(k-1)/2` and `(k+1)/2` are not in that permitted range.
The following remain open:

- A uniform original Stirling interface for these nonnegative real shifts,
  with the conductor containing both real and imaginary parts.
- The resulting Gamma product, normalized weight, and derivative bounds.
- The contour-sampling and Fourier shell estimates for that weight,
  including the actual transform and its regularity and energy integrability.
- The actual automorphic realization: functional equation, Gamma factors,
  and logarithmic-derivative coefficients of `L(s, Ad phi times f)`.
- The uniform realization of the phase-space spectral, nonzero-angle, and
  bounded Wigner-pairing inputs used by the Section 7 scalar assembly.

The retained original inputs `CoefficientData`, `Sym4Data`, `RawRankin`, and
`RawRankinStirling` retain their companion-project meaning and mathematical
scope. They have not become unconditional theorems about actual Maass forms.
No holomorphic weak bound, central block bound, or fourth block moment is
introduced as a new mathematical axiom.

## Final exponents and bounded ranges

The strict source calculation is verified at the actual fractional power:

\[
(77/100)^3-(27/40)^2=227/250000>0,
\qquad (27/40)^{2/3}<77/100,
\qquad \mathcal F_8(13/40)>1/50.
\]

The large-adjoint factor gives `29/84 - 13/40 = 17/840 > 1/50`.
For `t > 3`, the proof also verifies `1 < log t` and
`t^(-1/4) <= (log t)^(-1/50)`. No assumed decimal approximation is used.

For a common starting value `T` with `log T >= 1`, a common bounded-range
estimate `error t psi <= Csmall * normTest psi` is absorbed with the explicit
factor `(log T)^(1/50)`. The enlarged constant is
`Cbig + Csmall * (log T)^(1/50)`. Its quantifiers put the constant before the
test and the spectral point. The argument concerns a real error and does
not assume that a Wigner distribution is a positive measure.

Direct compilation logs are saved in `logs/phase_space/` under the matching
`holomorphic-*-direct.log` and `parameters*-direct.log` names. The integrated
build of the included PhaseSpace modules and its axiom audit must be read
from the independent phase-space checkpoint; the surface checkpoint does
not certify these modules.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
