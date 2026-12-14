# PhaseSpace: verification plan

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

## Status and organization

This extension uses an independent `PhaseSpace` namespace and build target
in the existing repository. The source snapshot and surface proof baseline
are fixed in `source/phase_space/`. The [coverage table](PHASE_SPACE_COVERAGE.md)
distinguishes implemented component proofs from open manuscript claims.
The canonical Wigner QUE theorem remains incomplete.

The separate `lakefile-phase-space.toml` configuration builds both roots.
`AuditPhaseSpace.lean` enumerates declarations from both developments by
source module; `scripts/phase_space/verify.py` checks coverage and exact
hashes. The original surface statements and checkpoint evidence are
retained. A successful old audit alone says nothing about the new files.

## Proof obligations

| Source | Required work |
|---|---|
| Sections 1–2 | Correct quotient, angular period, Haar normalization, weighted ordinary `C4` norm, canonical raising/lowering phases, unit norms, absolute Wigner summation and the surface zero mode |
| Section 3, `lem:holomorphic` | Derive the holomorphic weak bound with saving `5/6` from the stated original inputs; include real Gamma parameters in the conductor, uniformity for `k <= t_phi^(1/4)`, fourth block moment, central blocks and all Fourier ranges |
| Section 4, `prop:spectral` | Use the explicit Nelson period input with uniform angular weights; cover Maass, holomorphic, antiholomorphic and continuous spectra; prove spectral summation, the fourth derivative bound and the high-spectrum error |
| Section 5, `lem:whittaker` | Treat positive and negative integer weights, the Gamma normalization, recurrence and energy deductions, small and large arguments, and the uniform dyadic bound |
| Section 6, `lem:weighted-period` | Deduce mixed periods from the shared shifted sums; handle same-sign and opposite-sign Fourier terms, allowed lengths and shifts, and the tails |
| Section 6, `prop:nonzero-angles` | Verify the covering-group coordinate identities, compact lift, angular primitive, disappearance of horizontal zero modes, four-derivative count and infinite angular/horizontal summation |
| Section 7, `thm:phase` | Assemble both adjoint ranges at `13/40`, prove the strict inequalities giving `1/50`, and include the bounded initial range with the stated uniformity |

Key labels are stable under the recent prose-only revision. Follow the
snapshot labels rather than page numbers.

## Mathematical boundaries

1. Reuse the actual hypotheses of existing surface modules; do not treat
   their conditional statements as unconditional concrete realizations.
2. Distinguish reused proved results, cited original inputs, newly proved
   deductions, and remaining implementation obligations. In particular,
   do not assume the new holomorphic weak bound, Whittaker estimates,
   nonzero-angular estimate or phase-space spectral estimate and describe
   them as verified.
3. Preserve the order of uniform quantifiers. Constants may depend on the
   fixed compact set and specified lift/cutoff data, but not secretly on
   the test function, angular weight or main spectral parameter.
4. General Wigner pairings are not positive measures. Surface mass
   monotonicity and probability arguments cannot be reused without a
   proved comparison to an appropriate positive lift.
5. High spectral projections need not have compact support. Establish the
   continuous extension of the pairing before applying it to such a
   projection. Include continuous-spectrum and infinite-weight exchanges.
6. Keep `C4` in the final statement; a larger derivative norm or a theorem
   only for finite angular sums is a partial result, not the target.
7. Separate uniform existence of constants from executable algorithms for
   all effective constants. Report any remaining realization explicitly.

## Evidence and delivery

Use the existing pinned Lean/mathlib environment. No `sorry`, `admit`,
new mathematical axioms, `native_decide` or equivalent proof bypasses.
Audit all project declarations, including private/generated declarations,
and check that every production module is imported by the audited roots.
Permitted axiom dependencies are only `propext`, `Classical.choice` and
`Quot.sound`.

Keep an item-by-item source correspondence table and a separate retained
inputs/remaining obligations table. Save successful build logs, the full
axiom audit, exact source hashes and reproduction commands. Mark partial
results as partial and do not recycle the surface verification status.

The project can contain distinct Surface and PhaseSpace sections
with their own scope reports and checkpoints. Reuse the existing repository
and publication workflow; do not overwrite the fixed surface release or
publish an unverified phase-space claim. Public reader pages should remain
English, with a separate Chinese report, as in the existing project.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
