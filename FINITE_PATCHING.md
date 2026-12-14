# Surface: Finite patching of convolution cutoffs

[Project homepage](README.md#surface-main-development) · **Surface — main development**

The local convolution calculation must survive multiplication by fixed
partition functions and finite summation. The project proves this
step in common plane coordinates by deriving the ordinary partial
derivatives of the resulting patch.

Let `W_a` be a finite family of ordinary C³ jets. Each jet includes the
actual one-variable derivative relations for its ten partials. Let `U_a`
be another such family. `patchedJet W U` constructs

```math
 p(x,y)=\sum_a W_a(x,y)U_a(x,y).                    \tag{1}
```

The product derivatives come from `Section56.Partition.productJet`;
`sumJet` supplies all twelve derivative compatibility proofs for the
finite sum. If each weighted partial of `W_a` is at most `M_a`, and
each weighted partial of `U_a` is at most `B_a s`, then the product rule
gives a bound of `8 M_a B_a s` on every weighted partial of that term.
For `M_a >= 0`, `B_a >= 0`, `s >= 0`, and `D ⊆ {y>=0}`, the
triangle inequality and the ten-component C³ norm give

```math
 \|p\|_{C^3(D)}\leq80\Bigl(\sum_a M_aB_a\Bigr)s.  \tag{2}
```

This is `patchedJet_c3Norm`. Empty index types and empty domains are
allowed. The proof never divides by their size.

## Substituting actual convolutions

`patchedConvolution` uses the actual functions

```math
 U_{a,h}(z)=\int h^{-2}K_a(h^{-1}t)v_a(z-t)\,d\kappa(t),
 \qquad 0<h\leq1,\quad |v_a|\leq1,                 \tag{3}
```

where each `K_a` is smooth and compactly supported, each `v_a` is locally
integrable, and `κ` is an additive Haar measure on the real coordinate
plane. The derivative identities in the convolution modules apply to
(3); none is a hypothesis of `patchedConvolution_c3Norm_le`.

Fix `Y ≥ 1`. Suppose the values of every multiplier vanish for `y>Y`,
and their weighted partials on `D ∩ {y≤Y}` have the fixed bounds `M_a`.
`CutoffSupport.jetPartial_eq_zero_above` deduces vanishing of all their
partials above `Y` from the value condition alone. Its proof uses
uniqueness of derivatives on the open set `y>Y`, successively through
orders one, two and three. The boundary `y=Y` is in the controlled region.
The same argument applied to (1) controls the patch outside that region.

For any `D ⊆ {y≥0}`, including unbounded `D`, substituting the actual
convolution bounds into (2) therefore gives

```math
 \|p_h\|_{C^3(D)}\leq
 80Y^3\sum_a M_a\sum_{|\alpha|\leq3}
       \|\partial^\alpha K_a\|_{L^1(\kappa)}\,h^{-3}.
                                                        \tag{4}
```

All ten coordinate multi-indices occur in the inner sum. The constant
in (4) is independent of `h` and of the bounded functions `v_a`. Thus a
uniform family may allow those functions to depend on `h`, provided the
same kernels, multiplier bounds and support height are used throughout.
Neither a bound nor a derivative identity for the final patch is assumed.

## Correspondence and remaining realization

| Source module | Proved step |
|---|---|
| `PaperRevision/CutoffPatching.lean` | Actual finite sum/product jet, with all derivative relations, and (2). |
| `PaperRevision/CutoffPatchingBounds.lean` | Weighted pointwise control from scaled integral kernels, including bounds using a support-height condition. Its local integral identities are explicit hypotheses. |
| `PaperRevision/CutoffSupport.lean` | All derivative support conditions from value support alone. |
| `PaperRevision/CutoffPatchingConvolution.lean` | Actual construction (3), identification of the value in (1), and (4), supplying those local identities by proof. |

The statement retains fixed smooth multiplier data. It does not assert
that these data constitute a normalized partition of unity, build a
modular atlas, perform the nonlinear chart pullbacks, or identify the
result with the invariant lift of an actual test on the modular surface.
The positive cutoff sandwich is a separate property; multiplication by
arbitrary complex multipliers in this generic theorem does not assert
such a sandwich. The cutoff geometry interfaces retain these
conditions explicitly where they are used by the global corollaries.

The formulas are elementary real expressions and derivative integrals.
Their appearance is not a certified numerical algorithm for every
constant. The integrated build and complete axiom audit identified in
`logs/verified-checkpoint.json` (archive: `logs/verified-checkpoint.json`) are
the validation evidence for the project. These proof checks do not
instantiate the geometric realization inputs described above.
