# PhaseSpace: statement review and mathematical boundaries

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

The review compared the implemented statements with the fixed source,
independently of the compiler. Compilation establishes correctness of the
Lean statement; the checks below concern its intended mathematical meaning.

## Holomorphic argument

The fourth coefficient moment and central block bound are derived in the
new modules. The sampled sum uses both frequency signs and all three
ranges, with the split `L^(1/3)`. It does not reuse the old degree-six
`8/3`-moment argument with split `L^(3/7)`.

The six Gamma parameters retain the real shifts `(k−1)/2` and `(k+1)/2`.
The conductor comparison constants `4` and `256` include those real
parts, for `2 ≤ k`, `3 ≤ t` and `k ≤ t`; this contains the stated
range `k ≤ t^(1/4)`. The existing analytic Fourier theorem's restricted real shifts
prevent direct reuse. Its replacement is still required: the hypotheses
`hGlobal`, `hShell` and `hSampling` in the conditional composition are
substantial open analytic obligations, not a completed proof from
Stirling's formula and the functional equation.

The abstract error and logarithmic scale also require their actual
L-function and conductor substitution, a common starting range, and a
uniform wrapper for `k ≤ t_phi^(1/4)`. The weaker proved central
prime-power exponential tail suffices for the central bound; it is not
reported as the stronger displayed tail in the source.

## Spectral argument

The squared cuspidal period has growth exponent `9/4`, hence `9/8` after
the square root. The holomorphic saving `5/6` would give `5/12`, which is
stronger than the common `29/84`. Continuous-spectrum growth is `5/4`;
the common quadratic growth is a valid relaxation. These are deductions
from the displayed original scalar inputs, not realized automorphic
period bounds.

Both signs of the integer angular weight are retained. The discrete-series
lowest weight is `2*l`. The low cutoff includes its factor `1/4`, and the
high-energy proof accordingly retains the cubed factor `64` and its
square root `8`. The dyadic count gives a summable geometric series.

The spectral lemmas use actual Bochner integrals over a general measure.
They still need identification with the joint automorphic transform,
including the continuous normalization and both discrete-series types.
The generic weighted-L² absolute convergence and difference estimate are
proved, using a bounded main function and unit L² vectors. The ordinary
`C4` differential estimate and the identification with the concrete
canonical pairing and high projections remain separate obligations.

## Whittaker argument

The differential identities and actual improper integration by parts
produce the energy and both moment recurrences. The moment Cauchy bound
handles the zero-mass case. Negative weights use multiplication by the
Gamma recurrence factor in the direction `G_(m−1) = G_m*A_(m−1)`;
reversing that direction would be incorrect.

The base Mellin value, change of variables and Gamma factors yield the
exact mass constant `pi^2/4`, followed by `exp(1/4)` for `t > 0`
and `|m| ≤ t/4`.
No bound for all weights is hidden in the family input. The original
ODE, recurrences, moment convergence, endpoint limits and base value
still require their classical Whittaker realization.

The oscillatory and recessive rational-potential inequalities do not
establish solution amplitude, positivity or an improper energy-variation
integral. Those steps, the exponential tail and the dyadic estimate remain
open. No review finding is presented as a substitute for a Lean proof.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
