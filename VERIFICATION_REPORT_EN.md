# Surface: Statement and dependency review

[Project homepage](README.md#surface-main-development) · **Surface — main development**

This page explains how the formal statements express the proof of
*Effective QUE for Maass*: the arithmetic and spectral estimates,
shifted convolution sums, geometric recovery, final parameter choice,
and deductions for domains and shrinking balls. The appendix supplies
the weak subconvexity bounds used by the spectral argument. The
[coverage table](COVERAGE.md) gives the corresponding theorem and
module names.

The conclusions about actual Maass forms are **conditional on the stated
inputs and concrete family realizations**. The project also contains
proofs about actual integrals, derivatives, convolution cutoffs and the
metric and measure of the upper half-plane. These components have the
mathematical hypotheses displayed in their statements; their connection
to the full modular-surface family requires the realization data described
below.

The fixed manuscript snapshot has SHA256
`4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD`.
Lean 4.36.0 and mathlib commit
`fc4f59e577feb1a4956671bc04ac18aaaf8cd842` are locked, together with the
remaining dependencies. The integrated build checks 357 production source
files. The complete axiom audit covers 6,313 declarations, including
definitions and generated helpers, with only `propext`, `Classical.choice`
and `Quot.sound` permitted. Exact source hashes and logs are in the
machine-readable record (archive: `logs/verified-checkpoint.json`). The record
certifies the compiled implications; the statement descriptions explain
their mathematical meaning and input boundary.

The evidence-consistency check confirms that all **6,313 Surface
declarations** occur unchanged in the combined audit, with the same names,
source modules, theorem classifications and axiom dependency sets. The
combined audit adds exactly **355 declarations, all from PhaseSpace**.
Recorded source, configuration and log hashes match both fixed checkpoints.
Both named proof archives pass archive-integrity, exact manifest-coverage
and file-hash checks; the saved downloaded copies are byte-for-byte
identical to the respective archives.

This comparison checks saved successful kernel audit records and their
corresponding files. It is **not a fresh kernel compilation**, and it does
not discharge the remaining mathematical inputs or concrete realizations.

## Objects, normalization and uniformity

The mass and area pairings denote actual integrals:

```math
\nu_\phi(\psi)=\int \psi(z)|\phi(z)|^2\,d\mu(z),\qquad
\mu(\psi)=\int\psi(z)\,d\mu(z). \tag{1}
```

The intended hyperbolic area is unnormalized, with total area \(\pi/3\),
and the form has total mass one. Thus the normalized average in the
conclusions is \((3/\pi)\mu(\psi)\). `MassNormalization` and `MassMeasure`
connect these integrals to the spectral and set-mass expressions.
The abstract `CoreData` contains the appropriate measure, function and
normalization data; identifying them with the classical modular surface
and Maass family is an explicit obligation.

The C³ norm uses ordinary partial derivatives of the lift:

```math
\|\psi\|_{C^3}
 =\sum_{r+s\leq3}\sup_{z=x+iy\in\mathcal F}
 y^{r+s}\bigl|\partial_x^r\partial_y^s\psi(z)\bigr|. \tag{2}
```

The formal norm is the sum of ten actual suprema over the supplied
domain. `OrdinaryC3Jet` records the ten components and twelve derivative
compatibility relations. The energy, geometric and smoothing estimates
use this same norm. The intended invariant lift and fundamental domain
must be realized through the test data.

Uniform estimates choose their constants and starting values before the
varying form and the relevant interval, shift, test or center. The main
smooth-test conclusion has the order \(\exists C>0,\ \forall\phi,\psi\).
Its bound is linear in (2), and the supplied spectral parameters satisfy
\(t_\phi>3\). Bounded spectral parameters are included through the proved
total-mass compensation step. Algorithms for all input constants are a
separate effectivity obligation.

## Arithmetic, L-functions and the appendix

The arithmetic structures connect Satake parameters, Hecke coefficients,
Rankin coefficients, the adjoint value and the L-values of one family.
The eighth prime and prime-power moments are derived from the positive
symmetric fourth series and its stated original analytic input. The
adjoint comparison uses proved multiplicity, zero-free, integration and
endpoint steps, with the original analytic factorization, Euler/Hadamard,
Gamma and adjoint bounds supplied explicitly. The Bessel deductions use
the original special-function identities in `BesselFamily`.

The appendix proves its local second moment, coefficient moments,
integral representation, Fourier estimates, sampled-block bound and
frequency summations from the original L-function inputs. The contour
and Fourier objects are actual functions and integrals. Both signs and
all near, middle and far frequency ranges occur in the summation.
Higher prime powers are included in the coefficient moment arguments.
The original analytic continuation, Euler identities, functional
equations, growth and per-factor Gamma bounds remain inputs.

`AppendixData.toSplitWeakBounds` constructs the two bounds with exponents
\(\delta_3=2/3\) and \(\delta_6=29/42\). The appendix data are indexed by
the body's arithmetic data, so the coefficient estimates, conductors and
central values used in the appendix and spectral argument refer to the
same family. The final weak estimates and the appendix's key local and
Fourier lemmas are consequences of the proof chain within these inputs.
The conductors use the manuscript's factors `3+|...|`. The weak bounds
retain the auxiliary range \(|t|,|t_j|\leq t_\phi^{1/4}\), with their
constants and starting value fixed before the form and auxiliary
spectral parameter.

## Spectral and shifted-sum arguments

The spectral pairing contains the constant contribution \(3/\pi\), the
cuspidal sum and the continuous measure \(dt/(4\pi)\). Raw automorphic
Parseval, spectral integration by parts, Weyl counting, Watson's formula,
unfolding and the indicated analytic bounds remain explicit interfaces.
The project derives the energy and weighted spectral-coefficient bounds
and combines them with the period estimates. Watson's square root yields
the discrete saving \(\delta_6/2\); the continuous contribution keeps
\(\delta_3\). Proposition 3.3 retains both powers. The direct continuous
recovery uses the degree-three weak constant and the same normalized
mass and area pairings.

The shifted sum in Section 4 is

```math
S_h(N)=\sum_{\substack{1\leq n\leq N\\n+h\geq1}}
 |\lambda_\phi(n)\lambda_\phi(n+h)|. \tag{3}
```

The formal statements retain integer shifts, both signs, the restriction
\(0<|h|\leq N\), the range
\(t_\phi^{1-\varepsilon_0}\leq N\leq t_\phi^{1+\varepsilon_0}\) with
\(0<\varepsilon_0\leq1/2\), and the small-adjoint hypothesis. The
parameter ranges are \(0<a<1\), \(4<k<8\), and error and shift losses
\(\varepsilon,\tau>0\). Constants and starting values are fixed before
\(\phi,N,h\).

The rough moment, exceptional-set removal and small-prime sieve are
derived from the linked arithmetic data and the classical large sieve.
The grouping, affine residue classes and denominator estimates are
part of the formal argument. The saving function and its lower bound
are real-analysis theorems. For Corollary 4.5, the choice of \(k<8\)
depends only on \(a\) and the allowed error; it supplies the endpoint
saving

```math
F_8(a)=\frac32\bigl(1-(1-a)^{2/3}\bigr)-a. \tag{4}
```

The endpoint expansion and its remainder bounds are proved. Proposition
4.1 and Lemmas 4.2–4.4 are consequences of the preceding proof steps.

## Geometric recovery and final assembly

The Section 5 development connects (3) to Poincare estimates using the
specified Fourier coefficients, Bessel family and unfolding data. It
includes interval conversion, small-shift and tail bounds, ordinary
derivative control of horizontal Fourier coefficients, the signed
coefficient convention, and summation of the actual fixed partition.
The zero-frequency contribution uses the same spectral family. The
horizontal spectral identity required for this calculation remains a
realization input; an L² identity alone is not asserted to supply the
needed pointwise or local-uniform statement.

Section 6 treats three exhaustive ranges of the adjoint value. For
\(0<a<b<1\) and \(\eta>0\), it uses

```math
\eta<\delta_6/2-a,\qquad
\eta<\delta_3-b,\qquad
\eta<F_8(a),\qquad
\eta<F_8(b)/2. \tag{5}
```

The branches retain their endpoint inequalities, and the constants and
starting ranges are combined before the form and test are chosen.
The resulting quantitative estimate uses (1) and (2); qualitative QUE
then follows along any spectral family tending to infinity.

For the full range \(0<\delta_3,\delta_6\leq1\), the explicit parameter
theorems define

```math
\begin{aligned}
\eta&=\min\left\{\frac{\delta_6^2}{24}
             \left(1+\frac{\delta_6}{18}\right),
             \frac{\delta_3^2}{16}\right\},\\
b&=\sqrt{12\eta},\qquad m=\min\{b,\delta_6/2-\eta\},\\
a&=m-\min\left\{\frac m2,\frac{F_8(m)-\eta}{2}\right\}.
\end{aligned}\tag{6}
```

The endpoint estimates give \(0<m<1/2\) and \(F_8(m)>\eta\).
The proved derivative bound \(F_8'\leq1\) on \([0,1/2]\) implies
\(F_8(m)-F_8(a)\leq m-a\). Formula (6) therefore gives
\(a\geq m/2>0\), \(a<m\), and
\(F_8(a)\geq(F_8(m)+\eta)/2>\eta\). Together with the continuous
endpoint bounds, these inequalities establish every condition in (5).
The exact default arithmetic is

```math
\eta(2/3,29/42)=\frac{660185}{32006016},\qquad
\eta(2/3,29/42)-\frac1{50}
 =\frac{501617}{800150400}>0. \tag{7}
```

The parameter is part of the body's type. A theorem using (6) takes
`BodyData R (explicitA δ3 δ6)`; its default appendix input is
`AppendixData E.arithmetic` for that body `E`. The theorem with exponent
\(1/50\) also has a direct specialization at \(a=13/40\), \(b=1/2\),
with its corresponding body and same-family appendix data. These are
distinct valid parameter choices, each requiring data at its stated
parameter. No interface transfers a body from one parameter to another
without proof.

## Cutoffs, area and set-mass conclusions

The local cutoff is an actual normalized convolution with a measurable
indicator. The derivative theorems use smooth compactly supported kernels
and bounded locally integrable functions.
Differentiation under the Bochner integral, mixed-partial symmetry and
the chain rule prove its ten ordinary derivatives and the scaling of
their kernels. Finite products and sums construct patched jets. Their
weighted C³ bound has an explicit constant independent of the smoothing
width and the bounded functions being smoothed. Fixed multipliers have
specified bounds and value support; derivative uniqueness implies that
all their derivatives vanish above the same height. The norm estimate
therefore applies on an unbounded domain contained in \(y\geq0\).
These are constructions in common plane coordinates, with that plane's
product norm.

The upper-half-plane geometry uses the actual Poincare metric and
invariant area \(dx\,dy/y^2\). Ball areas have positive quadratic lower
bounds for \(0<r\leq1\); annuli have bounds of order \(rh\) for
\(0\leq h\leq r\leq1\), with constants uniform in every center.
Measurability, nestedness and finiteness justify set subtraction and
conversion to real areas.
The constants are sufficient uniform bounds; the exact radial area
formula is not identified with the actual measure by these theorems.

The UHP-to-smoothing constructor uses two quotient inputs: the strip
area is bounded by the actual UHP annulus area, and the actual UHP ball
area is at most a fixed positive multiplicity constant times the
quotient ball area. These imply the required \(rh\) gap and \(r^2\)
lower-area bounds. The constructor also requires `TestConvolution`
identities for cutoffs in the main theorem's test space. The local
convolution and patching constructions do not automatically realize
these identities after nonlinear coordinate changes, or construct the
full modular atlas, partition and test-space identification.

For realized cutoff pairs, the pointwise indicator sandwich gives a
positive-measure integral sandwich. The set mass is the actual integral
of \(|\phi|^2\). If the smooth theorem has saving \(\eta>0\), the domain
width \(h=(\log t_\phi)^{-\eta/4}\) balances the norm and area-gap errors
and gives the saving \(\eta/4\). Bounded spectral parameters are covered
by total-mass compensation.

For balls, take

```math
r=(\log t_\phi)^{-\beta},\qquad
h=r^{-1/4}(\log t_\phi)^{-\eta/4},\qquad 0<\beta<\eta/5.
```

The two relative errors satisfy the exact identity

```math
\frac{(\log t_\phi)^{-\eta}}{r^2h^3}
 =\frac hr=(\log t_\phi)^{-(\eta-5\beta)/4}. \tag{8}
```

The denominator is the actual ball area, and its positivity is proved
before division. One starting value makes both \(r<r_0\) and \(h<r/2\)
hold uniformly in the center and form. Constants also precede the
center and form. At \(\eta=1/50\), these formulas give the manuscript's
domain exponent \(1/200\), ball range \(0<\beta<1/250\), and relative-ball
exponent \((1-250\beta)/200\).

## Formalization boundary

The original automorphic spectral and analytic results appear as
hypotheses or fields of structures with explicit types.
[Upstream inputs](ASSUMPTIONS.md) records those interfaces,
the manuscript's literature attributions and applicable pinned library
results. The audit's permitted axiom set concerns logical proof
dependencies; it does not instantiate a theorem's mathematical hypotheses.

The remaining obligations include actual Maass-family realization,
the original arithmetic and analytic inputs, the modular atlas and
nonlinear coordinate pullbacks, test-space connections, appropriate
domain strips, and quotient projection and multiplicity. In particular,
the precise common-kernel cutoff interface has not been shown to follow
from every domain or compact-set hypothesis in the manuscript.

Closed formulas for real parameters and starting values preserve their
mathematical dependence. They do not by themselves provide verified
numerical approximation algorithms or algorithms for every effective
constant. The varying-level remark is outside this level one
development. These boundaries are part of the meaning of the project's
conditional quantitative QUE and set-mass theorems.
