# Surface: Hyperbolic ball and annulus area estimates

[Project homepage](README.md#surface-main-development) · **Surface — main development**

Date: 2026-12-15 (Asia/Shanghai).

The project proves small-ball and annulus area estimates for the actual
metric and invariant measure on the upper half-plane in the pinned
mathlib. The proof uses the density of that measure and the Euclidean
images of metric balls. The quotient map to the modular surface and
its multiplicity are separate realization inputs.

The fixed source is `source/quantitative_maass_que_snapshot.tex`, SHA256
`4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD`.
The relevant source passage is the proof of `cor:shrinking-balls`,
particularly `eq:ball-boundary` and the following ball-area comparison.

## Precise results

Here `B(z,r)` is a ball for mathlib's Poincare metric on the upper
half-plane, and `area` is its invariant measure `dx dy / y^2`.
Every center in the upper half-plane is allowed.

For `0 <= r <= 1`, `volume_ball_quadratic` proves

```math
 \frac{\pi}{\exp(1)^2}r^2
 \leq \operatorname{area}(B(z,r))
 \leq \pi\exp(1)^2\cosh(1)^2 r^2.                 \tag{1}
```

For `0 <= h <= r <= 1`, `volume_annulus_le` proves

```math
 \operatorname{area}\bigl(B(z,r+h)\setminus B(z,r-h)\bigr)
 \leq 4\pi\exp(2)^2\cosh(1)^4 r h.              \tag{2}
```

Both constants are independent of the center, `r`, and `h`. The
manuscript's range `0 < h < r/2` is contained in the range of (2).
Taking `r <= 1` is consistent with its sufficiently small radius range.
The theorem `volume_ball_real_pos` also proves positive actual ball area
for every positive radius, without the restriction `r <= 1`.

These estimates are deliberately stated with explicit constants. The
manuscript uses the sharper radial expression `4*pi*sinh(r)*sinh(h)`
before concluding `O(r*h)`. The proof below establishes the needed
`O(r*h)` conclusion directly; it does not identify that sharper
expression with the actual annulus measure. The
`GeometryHyperbolic` module proves algebra and inequalities for the
explicit radial expression. The actual measure estimates (1) and (2)
are sufficient for the conditional shrinking-ball deduction.

## Proof chain

For a center with imaginary part `y`, mathlib proves that the image of
`B(z,r)` in the complex plane is the Euclidean disk with center
`Re(z) + i*y*cosh(r)` and radius `y*sinh(r)`. It also represents its
hyperbolic measure as the integral of the actual density `1/Im(w)^2`.
The metric inequalities for imaginary parts give, on this ball,

```math
 y\exp(-r)\leq\operatorname{Im}(w)\leq y\exp(r). \tag{3}
```

The two bounds on the density obtained from (3), integrated over the
Euclidean image disk, give

```math
 \frac{\pi}{\exp(r)^2}\sinh(r)^2
 \leq\operatorname{area}(B(z,r))
 \leq\pi\exp(r)^2\sinh(r)^2.                    \tag{4}
```

The inequalities `r <= sinh(r) <= cosh(1)*r` on `[0,1]` yield (1).
No area estimate for the actual hyperbolic ball is supplied as a
hypothesis.

For the annulus, injectivity of the map to the complex plane carries
the set difference to the difference of two nested Euclidean disks.
Their centers differ; nesting follows from the original nested
hyperbolic balls and does not require concentric Euclidean disks.
The Euclidean area of the difference is proved to equal

```math
 \pi y^2\{\sinh(r+h)^2-\sinh(r-h)^2\}
 =4\pi y^2\sinh(r)\cosh(r)\sinh(h)\cosh(h).       \tag{5}
```

The density on the outer ball is at most `exp(r+h)^2/y^2` by (3).
Combining this bound with (5), and bounding `sinh`, `cosh`, and `exp`
on the stated ranges, proves (2). Measure finiteness and measurability
are checked before using differences and real-valued measures.

## Files and theorem correspondence

All declarations below are in `PaperRevision.HyperbolicMeasure`.

| File | Declaration | Role |
|---|---|---|
| `PaperRevision/HyperbolicMeasure.lean` | `volume_le_of_density_bound`, `density_bound_le_volume` | Integrate pointwise density bounds on measurable upper-half-plane sets. |
| same | `im_bounds_of_mem_ball`, `density_bounds_of_mem_ball` | Derive (3) and its density consequences from the actual metric. |
| same | `euclidean_image_ball_volume` | Compute the Euclidean measure of the actual metric ball image. |
| same | `volume_ball_upper_raw`, `volume_ball_lower_raw` | Prove the extended-nonnegative-real versions of (4). |
| same | `volume_ball_real_upper_raw`, `volume_ball_real_lower_raw` | Pass to finite real-valued areas in (4). |
| same | `volume_ball_quadratic`, `volume_ball_real_pos` | Prove (1) and positivity of actual ball area. |
| `PaperRevision/HyperbolicMeasureAnnulus.lean` | `euclidean_image_annulus_volume`, `sinh_sq_add_sub` | Prove (5) as an actual Euclidean set measure. |
| same | `volume_annulus_upper_raw`, `volume_annulus_real_upper_raw` | Integrate the density bound over the actual annulus. |
| same | `volume_annulus_le` | Prove (2). |

The imported upstream theorems include
`UpperHalfPlane.volume_eq_lintegral`,
`UpperHalfPlane.image_coe_ball`,
`UpperHalfPlane.im_le_im_mul_exp_dist`,
`UpperHalfPlane.im_div_exp_dist_le`, and `Complex.volume_ball`.
They are formal proofs in the pinned mathlib dependency.

## Remaining scope and effectiveness

To transfer (1) and (2) to the modular surface, a geometric realization
must still give the actual quotient sets and measure, an annulus
projection estimate, and the compact-set multiplicity bound. A finite
stabilizer does not justify an assumed positive injectivity radius at
an elliptic point. The proof does not assume such a radius.

The actual test space, local coordinate construction, and quotient
realization of the smooth cutoff family remain distinct obligations.
The connector
`UpperHalfPlaneBallData.toBallCutoffData` (archive: `PaperRevision/SmoothingFromUpperHalfPlane.lean`)
constructs `BallCutoffData` from explicit quotient and cutoff data.
It derives the ball lower-area constant
`(pi / exp(1)^2) / multiplicity` from (1), and the boundary-gap constant
in (2) from the annulus projection input. The cutoff functions must
belong to the same test space used by the main theorem, with the
specified convolution identities. This connector does not construct
the modular quotient or instantiate those test-space data.

The constants in (1) and (2) are explicit elementary real expressions.
They fix the dependence in these area comparisons. They do not provide
an algorithmic certificate for every geometric constant or starting
range appearing elsewhere in the paper.

## Validation

Both production modules compiled successfully with the pinned Lean
toolchain. Local development logs record those direct builds; the
recorded validation evidence is the final integrated build and complete
axiom audit identified in `logs/verified-checkpoint.json`.
No `sorry`, `admit`, added mathematical axiom, or native computation
certificate is used in these proofs.

The direct reproduction commands are

```sh
bash scripts/lean-task.sh module-direct PaperRevision.HyperbolicMeasure
bash scripts/lean-task.sh module-direct PaperRevision.HyperbolicMeasureAnnulus
```

The final integrated build and complete declaration audit should be
used for the released checkpoint, rather than interpreting a direct
module build as a full-paper verification claim.
