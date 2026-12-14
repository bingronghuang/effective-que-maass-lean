# PhaseSpace: spectral estimates

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

This development concerns the fixed phase-space manuscript in
[`effective_que_phase_space_snapshot.tex`](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15),
SHA256 `BEA93A48A249CC5BC653C6FEEF0A87E85AAC935F92357F2C538DF08C36D5D5F0`.
It does not transfer the surface verification status to the new manuscript.

The Lean files prove scalar eigenvalue deductions and actual integral
estimates on a general spectral measure space. They do **not** yet realize
the full automorphic spectral decomposition or the canonical Wigner
distribution. Consequently they are conditional components of
Proposition `prop:spectral`, not a complete verification of that proposition.

## Proved mathematical chain

The dependencies are:

```text
explicit eigenvalues -> low parameter/weight ranges and angular energy

Nelson period inequality + individual L-value bounds
    -> cuspidal growth 9/8, savings 29/84 and 5/12
    -> continuous growth 5/4, saving 2/3
    -> common low-period bound with (1 + sqrt(e))^2

cubic dyadic counting -> integrability of e^(-2)
    -> weighted spectral Cauchy--Schwarz
    -> integrability and bound for the complex low pairing

fourth spectral energy + cutoff e > sqrt(t_phi)/4
    -> first-energy tail <= 64 t_phi^(-3/2) fourth energy
    -> after the density factor, t_phi^(-1/4) decay

bounded main function + unit L2 weight vectors + weighted angular energy
    -> absolute convergence of the actual infinite integral pairing
    -> quantitative continuity, including noncompact test coefficients
```

All measures and integrals in the dyadic and energy files are mathlib
measures and Bochner integrals. Integrability is proved where used. The
coefficient space is not required to be finite or discrete. The bounds
therefore apply to a measure containing all integer angular weights and
both continuous and discrete components once that measure has actually
been constructed and its inputs proved.

| Manuscript step | Lean declarations | Scope |
|---|---|---|
| `eq:discrete-eigenvalue` and low cutoff | `principalEigenvalue_lower`, `discreteEigenvalue_lower`, `principal_low_parameter`, `low_angular_weight`, `discrete_low_weight` in `SpectralEigenvalues.lean` | Explicit scalar formulas; the lowest weight is `2*l`, and both signs of integer `m` are retained. |
| Consequence of `eq:elliptic-energy` | `angular_energy_comparison` | Proves `1 + 4*m^2 <= (4/3)*e` from `1 + 3*m^2 <= e`. This is not the integration-by-parts identity itself. |
| Cuspidal deduction in `eq:low-period` | `cuspidal_square_from_inputs`, `cuspidal_sqrt_bound`, `cuspidal_low_period` in `SpectralPeriods.lean` | Deduces the period bound from the individual local period, test L-value, main L-value and adjoint-inverse inequalities. The desired low-period estimate is not assumed. |
| Continuous deduction in `eq:low-period` | `continuous_from_inputs`, `continuous_low_period` | Uses explicit zeta and reciprocal-zeta upper bounds of degree `1/2`, and the main input of degree `1/4`. The resulting degree `5/4` is bounded by the same quadratic spectral weight. |
| Summability in `eq:spectral-sum` | `shell_cover`, `shell_disjoint`, `reciprocal_integrable`, `reciprocal_integral_bound` in `SpectralDyadic.lean` | Actual dyadic partition and integration from `CubicCount`; proves the integral of `e^(-2)` is at most `16*C`. |
| Weighted Cauchy--Schwarz in `eq:spectral-sum` | `weighted_summation` in `SpectralSummation.lean` | Proves integrability and `integral ((1+sqrt(e))^2*f) <= 16*sqrt(C)*sqrt(integral(e^4*f^2))`. |
| Entire complex low pairing | `restricted_period_bound` | Actual integral of complex coefficient times complex period on a measurable low region. This combination lemma accepts the pointwise period estimate; `SpectralPeriods.lean` supplies its scalar deduction from earlier inputs. |
| Extension preceding `eq:high-spectrum` | `mode_bound`, `l1_of_weighted_l2`, `extension_bound`, `energy_sub_summable`, `difference_bound` in `SpectralWignerExtension.lean` | Actual mode integrals and absolutely convergent sum over all integers, with a bound for differences in the weighted angular `L2` norm. No compact support or smoothness assumption is imposed on these coefficients. |
| Final inequality in `eq:high-spectrum` | `high_pointwise`, `first_energy_integrable`, `high_energy_bound`, `high_quarter_decay` in `SpectralHighEnergy.lean` | Actual restricted energy integral and explicit constant `8` after multiplication by `t_phi^(1/2)`. No compact-support assumption on the high projection is inserted. |

The abstract extension is particularly relevant to the high projection.
For any measure space, a measurable function `phi` bounded by `B`, unit
`L2` vectors `v_m`, and `L2` coefficients `h_m`, set

\[
 S=\sum_{m\in\mathbb Z}(1+4m^2)^{-1},\qquad
 W(h)=\sum_{m\in\mathbb Z}\int h_m\phi\overline{v_m}.
\]

The reciprocal-weight series is proved summable. From summability of
`sum_m (1+4m^2) integral |h_m|^2`, the code derives integrability of
each mode, absolute convergence of `W(h)`, and

\[
 |W(h)|\le B\sqrt S\left(\sum_m(1+4m^2)\int|h_m|^2\right)^{1/2}.
\]

It also derives finiteness of the difference energy from the energies of
`h` and `k`, proves subtraction for the actual integral series, and proves
the same bound for `|W(h)-W(k)|` with `h_m-k_m` on the right. Thus the
quantitative continuity argument no longer depends on a smooth or
compactly supported high projection. Its identification with the
canonical automorphic distribution and the joint spectral transform
remains a separate step.

## Inputs and incomplete realizations

The following remain explicit obligations for a complete verification of
the actual automorphic proposition:

1. Construct the quotient, normalized Haar measure and full joint spectral
   transform, including Maass representations, both orientations of the
   discrete series, every allowed integer angular weight, and continuous
   measure `dt/(4*pi)`. Prove Plancherel and the identification of the
   fourth spectral energy with `||E^2 psi||_2^2`.
2. Prove the actual joint counting bound from the ordinary Maass Weyl
   upper bound, holomorphic dimension bound, angular multiplicities and
   continuous parameter volume. `CubicCount` is currently a stated raw
   counting hypothesis. It is not an alias for the target spectral
   pairing estimate, but it still needs this concrete realization.
3. Identify the period and L-value quantities with the actual forms and
   prove or supply the stated cited original inputs with a single choice
   of constants uniform in all weights. In particular, the translation
   of Nelson's local normalization and its uniformity is not silently
   discharged by the scalar period file. The holomorphic weak bound
   requires its separate Section 3 proof.
4. Prove the elliptic integration-by-parts identity and the actual
   fourth-order ordinary derivative expansion giving the manuscript's
   weighted `C4` estimate. The scalar eigenvalue and energy lemmas do not
   prove this differential-operator statement.
5. Identify the proved abstract weighted-angular `L2` pairing with the
   canonical Wigner distribution, prove the quotient vectors' stated
   norms and the boundedness of the main form, identify each spectral
   component, and justify the exchanges with the joint spectral transform.
   The generic absolute convergence and difference bound are now proved
   in `SpectralWignerExtension.lean`; this concrete identification is not
   supplied by those measure-space theorems. The high projection need not
   have compact support.
6. Identify the constant spectral vector and its contribution
   `(3/pi)*mu_Y(psi)`. No positivity of the Wigner distribution is used or
   assumed here.

The constants in the formal inequalities are explicit functions of their
input constants. Uniformity in a concrete family therefore requires
uniform input constants chosen before the test function and angular
weight. This checkpoint does not produce algorithms for all upstream
automorphic constants or effective starting ranges.

## Mathematical review

The summation uses dyadic eigenvalue shells
`4^n <= e < 4^(n+1)`. A cubic count contributes `8^(n+1)` and the
reciprocal energy contributes `16^(-n)`, yielding the summable factor
`8*(1/2)^n`. A unit-width spectral shell argument using only a cumulative
cubic count would instead give a divergent harmonic majorant and is not
used.

The high cutoff retains its factor `1/4`. Cubing it gives the exact
factor `64` in the squared energy inequality; taking square roots and
including the density factor gives `8*t_phi^(-1/4)`. The discrete-series
cutoff also retains the factor two in the lowest weight `2*l`.

## Build evidence

Each production module is intended to be imported by the independent
phase-space root and checked by its declaration audit. A successful
surface build or audit alone is not evidence for these additions. The
final phase-space checkpoint report records the successful logs, hashes
and axiom audit. The acceptable foundational dependencies are only
`propext`, `Classical.choice` and `Quot.sound`; no new mathematical axioms
or proof placeholders are introduced by these files.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
