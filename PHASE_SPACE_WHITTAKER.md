# PhaseSpace: Whittaker normalization and moment estimates

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

This development concerns Section 5, `lem:whittaker`, of the fixed
`source/phase_space/effective_que_phase_space_snapshot.tex`, with SHA256
`BEA93A48A249CC5BC653C6FEEF0A87E85AAC935F92357F2C538DF08C36D5D5F0`.
The Fourier expansion in Section 6 uses both signs of the integer weight,
so the normalization and moment arguments retain positive and negative
weights separately.

**Scope: a conditional development from raw differential and special
function data. It is not a complete verification of `lem:whittaker` for
the classical Whittaker function.** The pinned mathlib contains the
complex Gamma function, its recurrence, conjugation and reflection
formulas, but no definition of the classical function `W_{m,it}` with its
ODE and endpoint expansions.

## Gamma normalization

`WhittakerGamma.lean` uses mathlib's actual `Complex.Gamma`. For real
`t ≠ 0` and integer `m`, it defines

\[
 G_m(t)=\left|\frac{\Gamma(1/2+it)}{\Gamma(1/2+m+it)}\right|^2,
 \qquad A_m(t)=t^2+(m+1/2)^2.                       \tag{1}
\]

`gamma_at_weight_ne_zero` excludes Gamma poles and zeros by the nonzero
imaginary part. `gammaWeight_succ` and `gammaWeight_pred` prove

\[
 G_{m+1}=G_m/A_m,\qquad G_{m-1}=G_m A_{m-1}.        \tag{2}
\]

The second identity multiplies by `A_{m-1}` when moving towards negative
weights. `gammaWeight_neg_nat_mul` proves
`G_{-n}G_n=1` for every natural `n`. These identities do not postulate a
Gamma-like sequence in place of the actual Gamma function.

## Differential data and integration by parts

`DifferentialData t m` consists of real functions `w`, `dw`, `ddw`,
their two ordinary derivative identities on `(0,∞)`, and the equation

\[
 w''(x)=\left(\frac14-\frac m x-
                    \frac{t^2+1/4}{x^2}\right)w(x). \tag{3}
\]

It also requires absolute integrability on `(0,∞)` of
`w²/x`, `w²`, `xw²`, and `x(dw)²`, and zero limits at both endpoints of
`w²`, `xw²`, and `xw dw`. These are explicit convergence and endpoint
obligations. Realizing them from the small-argument expansion and the
recessive asymptotic of the classical Whittaker function is outside this
backend.

The moments are actual Bochner integrals:

\[
 I=\int_0^\infty w^2\frac{dx}{x},\quad
 J=\int_0^\infty w^2dx,\quad
 M=\int_0^\infty xw^2dx,\quad
 D=\int_0^\infty x(w')^2dx.                         \tag{4}
\]

The common primitive is

\[
 \mathcal F_{a,b}(x)=xw(x)w'(x)+(a+bx)w(x)^2.       \tag{5}
\]

`flux_hasDerivAt` differentiates (5). The three endpoint conditions make
its limits zero, and `integral_derivative_zero` applies mathlib's
improper integration-by-parts theorem. With `a=-1/2`, `b=0`, equation
(3) therefore gives

\[
 D+M/4=mJ+(t^2+1/4)I.                              \tag{6}
\]

For functions `w_+`, `w_-` satisfying the pointwise identities

\[
 \begin{aligned}
 w_+&=-\bigl(xw'+(m-x/2)w\bigr),\\
 xw'+(x/2-m)w&=\bigl(t^2+(m-1/2)^2\bigr)w_-,
 \end{aligned}                                    \tag{7}
\]

the choices `(a,b)=(m-1/2,-1/2)` and `(-m-1/2,1/2)` in (5) give

\[
 \begin{aligned}
 I_+&=(t^2+m^2+1/4)I+J/2,\\
 \bigl(t^2+(m-1/2)^2\bigr)^2I_-
    &=(t^2+m^2+1/4)I-J/2.
 \end{aligned}                                    \tag{8}
\]

Equations (6) and (8) are conclusions of
`DifferentialData.energy`, `raising_moment`, and `lowering_moment`.
They are not fields of `DifferentialData` or `RecurrenceFamily`.

## Cauchy--Schwarz and normalized mass

`DifferentialData.cauchy` obtains `J² ≤ MI` from the nonnegative integral
of `(x-c)²w(x)²/x` for each real `c`, including the case `I=0`.
Together with (6), this proves

\[
 J\le 2\bigl(m+\sqrt{m^2+t^2+1/4}\bigr)I.          \tag{9}
\]

For a family satisfying (3) and (7) at every integer weight,
`RecurrenceFamily.normalizedMoment_succ_le` and
`normalizedMoment_pred_le` combine (2), (8), and (9) to give, for `t>0`,

\[
 \begin{aligned}
 G_{m+1}I_{m+1}&\le(1+t^{-1})G_mI_m &&(m\ge0),\\
 G_{m-1}I_{m-1}&\le G_mI_m &&(m\le0).
 \end{aligned}                                    \tag{10}
\]

The positive-weight induction uses
`(1+1/t)^n ≤ exp(n/t)`. The negative-weight induction gives the stronger
bound `G_{-n}I_{-n} ≤ I_0`.

`normalizedFunction` has the manuscript's exact real normalization,

\[
 \mathcal W_m(x)=
 \sqrt{\frac{\pi\cosh(\pi t)}{2x}}\sqrt{G_m}\,w_m(2x).
                                                               \tag{11}
\]

Its Lean definition uses the norm of the Gamma quotient for `sqrt(G_m)`.
The square identity and change of variables identify its integral as
`(π cosh(πt)/2) G_m I_m`; integrability is proved from that of `w_m²/x`.
With the separate base Mellin input

\[
 I_0=\frac\pi{2\cosh(\pi t)},                       \tag{12}
\]

the mass deduction is

\[
 \int_0^\infty |\mathcal W_m(x)|^2dx
 \le\frac{\pi^2}{4}\exp(|m|/t)
 \le\frac{\pi^2}{4}\exp(1/4)\quad (|m|\le t/4).    \tag{13}
\]

The constants in (13) are independent of the weight and the positive
spectral parameter. No mass bound is supplied as an input.

## Coefficient ranges for the pointwise estimates

`WhittakerPotential.lean` proves the following inequalities for the
literal ODE coefficients:

\[
\begin{aligned}
 t^2+mz-z^2/4&\ge t^2/2
       &&(t\ge0,\ |m|\le t/4,\ 0\le z\le t),\\
 2|m|/t+1/2&\le1 &&(t>0,\ |m|\le t/4),\\
 1-2m/x-(t^2+1/4)/x^2&\ge25/36\ge1/2
       &&(t\ge1,\ |m|\le t/4,\ x\ge3t).
\end{aligned}                                                   \tag{14}
\]

The named results are `oscillatoryPotential_lower`,
`oscillatoryVariation_budget`, `recessivePotential_lower`, and
`recessivePotential_half`. The second line checks the final numerical
budget; it does not assert a proved integral bound for the logarithmic
derivative of the energy. The passage from these coefficient estimates
to pointwise bounds on the solution is listed among the open obligations.

## Source correspondence and open obligations

| Source statement | Formal work |
| --- | --- |
| `eq:normalized-whittaker` | Actual Gamma normalization, both integer signs, and the normalized real function. |
| `eq:whittaker-ode` | Explicit differential input (3); no concrete `W_{m,it}` realization. |
| `eq:whittaker-raise`, `eq:whittaker-lower` | Explicit pointwise inputs (7). |
| `eq:whittaker-energy` | Derived by differentiating (5) and improper integration by parts. |
| `eq:whittaker-ip`, `eq:whittaker-im` | Derived from (3), (5), and (7). |
| `eq:whittaker-mass` | Deduction (13) from raw family data and the base Mellin value (12). |
| `eq:whittaker-small` | Coefficient bounds are treated separately; the normalized incoming Gamma amplitude, limiting energy, and energy-growth argument still require implementation. |
| `eq:whittaker-tail` | Coefficient positivity is treated separately; positivity, monotonicity, comparison for the recessive solution, and the pointwise tail deduction still require implementation. |
| `eq:whittaker-dyadic` | The small-argument estimate and the two-range integral deduction require completion. |

The hand calculation of the source identities found matching signs and
normalizing factors in (6), (8), and (10). The lower bound `t_phi>3` from
the source suffices for its displayed oscillatory and recessive coefficient
estimates. This check does not replace the unfinished analytic proofs
listed in the table.

Build and complete declaration-audit status must be read from the
separate PhaseSpace checkpoint. The surface checkpoint does not
certify these files. Until the listed obligations are discharged, the
Whittaker lemma and its use in the weighted-period theorem remain only
partially formalized.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
