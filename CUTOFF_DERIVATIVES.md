# Surface: Ordinary derivatives of local cutoffs

[Project homepage](README.md#surface-main-development) · **Surface — main development**

The local cutoff construction proves ordinary derivative identities and
uniform `C³` bounds for actual functions and Bochner integrals on the real
coordinate plane. The identities instantiate the hypotheses of
`CutoffKernelScaling.c3Norm_le_of_convolution_derivatives`. A modular
orbifold atlas is outside the scope of this construction.

## Mathematical construction

For a smooth compactly supported kernel `K`, a positive smoothing width
`h`, and a locally integrable function `g`, the construction uses

```math
 K_h(x)=h^{-2}K(h^{-1}x),\qquad u_h=K_h*g.                 \tag{1}
```

The measure is any additive Haar measure on the coordinate plane. The
coordinate plane is represented by `ℝ × ℝ`, with mathlib's product norm.
In particular, the metric balls in this local construction are balls for
that norm. Relating them to hyperbolic balls or to a chosen coordinate
atlas is a separate geometric realization.

`directional_convolution` applies mathlib's theorem on differentiation
under the integral. Repeating that theorem gives the identity for every
finite word of directions. The ordinary chain rule gives

```math
 \partial^\alpha K_h(x)
   =h^{-2-|\alpha|}(\partial^\alpha K)(h^{-1}x).        \tag{2}
```

`smoothJet` then packages the ten ordinary partial derivatives of order
at most three. Its twelve derivative compatibility relations are proved
from the smoothness of the function and the symmetry of the second
Fréchet derivative. Those compatibility relations are not supplied as
assumptions.

Combining (1) and (2), `jetPartial_convolutionJet` proves

```math
 \partial^\alpha u_h(z)
 =\int h^{-2-|\alpha|}(\partial^\alpha K)(h^{-1}x)
       g(z-x)\,d\mu(x),\qquad |\alpha|\le3.             \tag{3}
```

For real `g` with `|g| ≤ 1`, Haar change of variables and the integral norm
bound apply to (3). For `0 < h ≤ 1`, `Y ≥ 1`, and a set `D` on which
`0 ≤ y ≤ Y`, `convolutionJet_c3Norm_le` gives

```math
 \|u_h\|_{C^3(D)}
 \le Y^3\!\sum_{|\alpha|\le3}\|\partial^\alpha K\|_{L^1(\mu)}
       \,h^{-3}.                                       \tag{4}
```

The norm in (4) is the repository's sum of the ten actual suprema of
`y^{|α|}|∂^αu|`. The kernel is fixed before `h` is chosen. The displayed
constant depends only on `Y`, the Haar measure, and the fixed kernel;
it is independent of `h` and of the set whose indicator is smoothed.

## Normalized bump cutoffs

The seed kernel is the normalized `halfRadiusBump 1`, lifted from real to
complex values. `halfRadiusBump_normed_scaling` proves that its scaled
kernel is precisely the normalized `halfRadiusBump h` used in
`CutoffConvolution`.

For any measurable set `s`, `smoothIndicatorJet_f` identifies the value
field of the jet with the normalized convolution
`smoothIndicator (halfRadiusBump h) s`. The theorem
`smoothIndicatorJet_c3Norm_le` specializes (4) to that actual function.
The pointwise cutoff sandwich and the derivative estimate therefore
refer to the same normalized convolution.

## Source map

| Module | Main contribution |
| --- | --- |
| `PaperRevision/CutoffDerivatives.lean` | Actual directional differentiation under the convolution integral and coordinate derivatives. |
| `PaperRevision/CutoffDerivativesJet.lean` | Repeated derivative identities, commuting mixed derivatives, and the ordinary `C³` jet. |
| `PaperRevision/CutoffDerivativesScaling.lean` | Chain-rule scaling, all ten convolution identities, and the uniform `h⁻³` bound. |
| `PaperRevision/CutoffDerivativesBump.lean` | Identification with the normalized bump cutoffs. |
| `PaperRevision/CutoffDerivativesSupport.lean` | Derivation of all derivative support conditions from support of the value function. |

`wordDerivative_tsupport_subset` proves that every repeated derivative is
supported in the support of the function being differentiated. Consequently,
`jetPartial_smoothJet_eq_zero_above` derives the vanishing of all ten
derivatives above height `Y` from the single condition on the value function
`f(x,y)=0` for `y>Y`. The finite-patching argument need not assume ten
separate derivative support conditions for jets constructed this way.

## Scope and assumptions

The derivative representation (3) is proved for the displayed coordinate
convolutions. The construction does not prove the existence of a
particular finite modular atlas, realize the nonlinear
coordinate pullbacks of local cutoffs on that atlas, or derive their
geometric support and partition data. The separate finite-patching
theorems operate once their stated multiplier and local-function data
are provided.

The constant in (4) is an exact finite expression in derivative
integrals. This result does not evaluate that constant numerically or
certify an algorithm computing it. The repository's statements about
actual automorphic forms retain their explicit upstream assumptions.
