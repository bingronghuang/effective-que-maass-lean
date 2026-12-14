# Surface: Explicit parameters and general smoothing

[Project homepage](README.md#surface-main-development) · **Surface — main development**

The parameter and smoothing theorems correspond to the frozen source
`source/quantitative_maass_que_snapshot.tex`, SHA256
`4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD`.
They give an explicit parameter satisfying the inequalities following
`eq:input-saving` and connect the general saving to the deductions for
fixed domains and shrinking balls.

## An explicit parameter with a proved positive margin

For the full stated range \(0<\delta_3,\delta_6\leq1\), put

```math
\eta=\min\left\{\frac{\delta_6^2}{24}
 (1+\delta_6/18),\frac{\delta_3^2}{16}\right\},\qquad
b=\sqrt{12\eta},\qquad
m=\min\{b,\delta_6/2-\eta\}. \tag{1}
```

The endpoint bounds in `OptimizationBounds.lean` give
\(0<m<1/2\) and \(\eta<F_8(m)\), where

```math
F_8(x)=\frac32\bigl(1-(1-x)^{2/3}\bigr)-x.
```

`parameterEndpoint_bounds` proves these facts for the literal minimum in
(1). The parameter is the following closed formula:

```math
a=m-\min\left\{\frac m2,\frac{F_8(m)-\eta}{2}\right\}.
\tag{2}
```

To justify (2), `savingExponent_eight_deriv_le_one` uses the derivative
of the actual real-power function. On \([0,1/2]\),

```math
F_8'(x)=(1-x)^{-1/3}-1
 \leq (1-x)^{-1}-1\leq1. \tag{3}
```

The mean-value inequality then gives
\(F_8(m)-F_8(a)\leq m-a\) for \(0\leq a\leq m\leq1/2\).
By (2), both quantities in the minimum are positive. The first bounds
the subtraction by \(m/2\), and the second bounds it by half the saving
gap. Consequently `leftParameter_bounds` proves

```math
\frac m2\leq a<m,\qquad a>0,\qquad
F_8(a)\geq\frac{F_8(m)+\eta}{2}>\eta. \tag{4}
```

Using (1), (4), and the continuous endpoint estimates,
`explicitA_conditions` proves all fields of
`PaperUpdate.Optimization.SavingConditions`:

```math
0<a<b<1,\quad \eta>0,\quad
\eta<\delta_6/2-a,\quad \eta<\delta_3-b,\quad
\eta<F_8(a),\quad \eta<F_8(b)/2. \tag{5}
```

None of the inequalities in (5) is supplied as an input. The formula
`explicitA` depends only on the two input exponents; its definition takes
neither a proof of the parameter range nor a selected witness as an
argument. The quantitative and qualitative theorems
with suffix `general_explicit` use this formula as their parameter.

The body input in these theorems is explicitly

```lean
E : PaperUpdate.BodyData R (PaperRevision.Optimization.explicitA δ3 δ6)
```

Thus `BodyData` is required at the parameter (2). The default theorem
additionally takes
`B : PaperUpdate.AppendixData E.arithmetic`, which forces the appendix
and the body to refer to the same arithmetic data. It constructs the
split weak bounds using `B.toSplitWeakBounds`.

The exact rational calculations are also kernel checked:

```math
\eta(2/3,29/42)=\frac{660185}{32006016},\qquad
\eta(2/3,29/42)-\frac1{50}
 =\frac{501617}{800150400}>0. \tag{6}
```

## The general saving in actual set-mass deductions

Assume the smooth-test estimate has the form

```math
\left|\nu_\phi(\psi)-\frac3\pi\mu(\psi)\right|
 \leq C\|\psi\|_{C^3}(\log t_\phi)^{-\eta},
 \qquad \eta>0, \tag{7}
```

with one constant before the choice of the form and the test function.
The actual Lean expression uses the norm of the complex integral; the
set conclusions use the real integral of \(\lVert\phi\rVert^2\).
The generic smoothing theorems derive set estimates from (7).
Their main-theorem specializations supply (7) at the parameter (2).

For a fixed domain, the geometric interface gives cutoff norms at most
\(N h^{-3}\), an area gap at most \(G h\), and an allowed range
\(0<h<h_0\). With \(h=(\log t_\phi)^{-\eta/4}\),

```math
h^{-3}(\log t_\phi)^{-\eta}=h. \tag{8}
```

The positive-measure sandwich for the realized cutoffs
therefore bounds the set discrepancy by
\((CN+(3/\pi)G)(\log t_\phi)^{-\eta/4}\) in the large range.
The proof uses the total-mass bound and bounded-range
compensation to cover every form with \(t_\phi>3\). One possible uniform
constant, explicitly constructed in the proof, is

```math
CN+(3/\pi)G+2(\log T_\Omega)^{\eta/4}+1. \tag{9}
```

Here \(T_\Omega\) is the real starting value defined below. Thus the
domain conclusion does not discard the bounded spectral range.

For balls, the interface supplies constants \(N,G,c,r_0\), independent
of the center, with \(c>0\), cutoff norm at most \(Nh^{-3}\), gap at
most \(Grh\), and actual area at least \(cr^2\). For
\(0<\beta<\eta/5\), choose

```math
r=(\log t_\phi)^{-\beta},\qquad
h=r^{-1/4}(\log t_\phi)^{-\eta/4},\qquad
\gamma=\frac{\eta-5\beta}{4}>0. \tag{10}
```

The two errors in the proved relative-mass estimate balance exactly:

```math
\frac{(\log t_\phi)^{-\eta}}{r^2h^3}
 =\frac hr=(\log t_\phi)^{-\gamma}. \tag{11}
```

Consequently the relative discrepancy, with the actual ball area in
the denominator, is bounded by

```math
\left(CN/c+(3/\pi)G/c+1\right)
 (\log t_\phi)^{-(\eta-5\beta)/4}. \tag{12}
```

The positivity of that area follows from the interface's lower bound;
it is not silently assumed when dividing. The constant in (12) is
chosen before both the form and the center.

The common starting ranges use the real formula

```math
\operatorname{decayStart}(u,v)
 =\exp\left(\max\{1,(2/v)^{1/u}\}\right),
```

which gives \((\log t)^{-u}<v\) whenever \(u,v>0\) and
\(t\geq\operatorname{decayStart}(u,v)\). The chosen starting values are

```math
\begin{aligned}
T_\Omega&=\max\{9,\operatorname{decayStart}(\eta/4,h_0)\},\\
T_{\mathrm{ball}}&=\max\{9,
 \operatorname{decayStart}(\beta,r_0),
 \operatorname{decayStart}(\gamma,1/2)\}.
\end{aligned}\tag{13}
```

The latter implies simultaneously \(0<r<r_0\) and \(0<h<r/2\),
uniformly in the form and center. At \(\eta=1/50\), the domain exponent
is \(1/200\), the ball exponent is \((1-250\beta)/200\), and the
allowed ball range is \(0<\beta<1/250\). The general ball width,
saving, and starting formulas specialize exactly to the corresponding
fixed-saving formulas at \(\eta=1/50\).

## Connection to actual upper-half-plane geometry

`SmoothingFromUpperHalfPlane.lean` connects the preceding shrinking-ball
deduction to the independently proved metric and volume estimates in
`HyperbolicMeasure.lean` and `HyperbolicMeasureAnnulus.lean`. Here
\(\mathbb H\) has mathlib's Poincare metric and invariant measure
\(dV=dx\,dy/y^2\). For every center \(w\in\mathbb H\), those files prove

```math
\begin{aligned}
\frac{\pi}{\exp(1)^2}r^2
 &\leq V(B_{\mathbb H}(w,r)) &&(0\leq r\leq1),\\
V\bigl(B_{\mathbb H}(w,r+h)\setminus B_{\mathbb H}(w,r-h)\bigr)
 &\leq4\pi\exp(2)^2\cosh(1)^4rh &&(0\leq h\leq r\leq1).
\end{aligned}\tag{14}
```

These are bounds for the actual metric sets and their actual measure.
They follow from the density of the invariant measure and the
Euclidean images of hyperbolic balls. This connection does not require
an assumed identification with the separate formula `diskArea` and
does not claim the optimal radial area constants.

The structure `UpperHalfPlaneBallData` specifies the input data.
It includes realized cutoff pairs, their `TestConvolution`
data, a measurable strip outside which the cutoffs agree, and lifts
\(w_z\) of the centers. The two quotient assumptions are exactly

```math
\begin{aligned}
\mu(S_{z,r,h})
 &\leq V\bigl(B_{\mathbb H}(w_z,r+h)
                 \setminus B_{\mathbb H}(w_z,r-h)\bigr),\\
V(B_{\mathbb H}(w_z,r))
 &\leq M\mu(B(z,r)).
\end{aligned}\tag{15}
```

The positive multiplicity constant \(M\), kernels, support height,
and allowed radius \(0<r_0\leq1\) are fixed before the center, radius,
and width. The constructor `UpperHalfPlaneBallData.toBallCutoffData`
derives the lower area bound and cutoff gap bound from (14)--(15),
with the uniform constants

```math
c=\frac{\pi}{\exp(1)^2 M},\qquad
G=4\pi\exp(2)^2\cosh(1)^4. \tag{16}
```

It derives the cutoff norm from the raw derivative identities using
`TestConvolution.norm_le`. Thus the final \(h^{-3}\), \(rh\), and
\(r^2\) estimates are all conclusions of the connector. The
`conditional_balls_from_upperHalfPlane` theorem supplies the fixed
\(1/50\) saving and the `conditional_balls_default_upperHalfPlane`
theorem supplies the default general saving from (6), at the explicit
parameter (2), with the same arithmetic-family connection. Both retain
the actual set integral, actual ball area denominator, and one starting
range independent of the center. Constructing a modular quotient and
proving (15) for it remain explicit obligations.

## Correspondence and verification

| Step | Lean result |
| --- | --- |
| Derivative and increment control in (3) | `Optimization.savingExponent_eight_deriv_le_one`, `Optimization.savingExponent_eight_increment_le` |
| Endpoint (1), explicit choice (2), and margin (4) | `Optimization.parameterEndpoint_bounds`, `Optimization.leftParameter_bounds`, `Optimization.leftParameter_saving` |
| All saving conditions (5) | `Optimization.explicitA_conditions` |
| General quantitative and qualitative QUE at (2) | `quantitative_que_general_explicit`, `qualitative_que_general_explicit` |
| Same-family appendix-to-main connection | `default_main_theorem_explicit` |
| Exact default arithmetic (6) | `default_generalSaving_exact`, `default_generalSaving_excess` |
| Domain balance (8) | `Smoothing.general_domain_balance` |
| Domain integral bound, including bounded range | `Smoothing.conditional_domain_from_smooth_bound` |
| Ball balance and ratio (11) | `Smoothing.general_ball_balance`, `Smoothing.general_ball_ratio` |
| Uniform admissibility from (13) | `Smoothing.general_ball_admissible` |
| Actual relative-ball bound (12) | `Smoothing.conditional_balls_from_smooth_bound` |
| Connection to the general main theorem | `Smoothing.conditional_domain_general_explicit`, `Smoothing.conditional_balls_general_explicit` |
| Connection to the same-family default appendix input | `Smoothing.conditional_domain_default_explicit`, `Smoothing.conditional_balls_default_explicit` |
| Specialization of the ball formulas at \(\eta=1/50\) | `Smoothing.general_ball_width_one_fiftieth`, `Smoothing.general_ball_saving_one_fiftieth`, `Smoothing.general_ball_start_one_fiftieth` |
| Actual UHP geometry and raw convolutions to quantitative cutoff data | `Smoothing.UpperHalfPlaneBallData.toBallCutoffData` |
| Fixed-saving shrinking-ball corollary from actual UHP projection and multiplicity inputs | `Smoothing.conditional_balls_from_upperHalfPlane` |
| Default general-saving shrinking-ball deduction from the same actual geometry | `Smoothing.conditional_balls_default_upperHalfPlane` |

All names in this table are under `PaperRevision`. The project uses the
pinned Lean 4.36.0 environment. The integrated build and complete axiom
audit for the proof package are identified in
`logs/verified-checkpoint.json`.

## Scope and assumptions

The real-analysis and exact-parameter results above have no Maass-form
inputs. The main and smoothing wrappers are **conditional
formalizations**. The arithmetic and analytic fields of `CoreData`,
`BodyData`, and `AppendixData` must be realized for the actual
Maass family. `DomainCutoffData` and `BallCutoffData` require
actual geometric cutoff constructions with the asserted test norms,
gaps, and area lower bound. The upper-half-plane connector derives
these quantitative fields from its lower-level convolution and
quotient inputs (15); it does not construct the quotient or its
cutoffs. The formal proofs cover the measure deductions,
parameter choices, balancing, normalization, and common-range deductions.

The explicit parameter and starting values are closed real formulas.
Their Lean definitions use noncomputable real analysis; the formalization
does not provide executable interval certificates or algorithms for
all arithmetic, analytic, and geometric constants. Effective
realizations of those upstream inputs remain necessary for a complete
effective theorem about the concrete Maass family. Mathematical axioms
and proof placeholders are not used in place of these realizations.
