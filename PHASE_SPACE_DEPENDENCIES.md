# PhaseSpace: proof dependencies and feasibility

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

The source snapshot and Lean/mathlib versions are fixed. Lean 4.36.0 runs
in the existing Linux environment. The main library gap is mathematical
realization, rather than installation or arithmetic automation.

```mermaid
flowchart TD
  S[Existing surface proofs and their stated inputs] --> H[Holomorphic coefficient moments and central blocks]
  G[Uniform Gamma estimates with real weight shifts: open] --> HF[Holomorphic Fourier and sampled-block closure]
  H --> HF
  HF --> L[Holomorphic weak bound 5/6: not yet closed]
  N[Nelson uniform local period input] --> P[Scalar period deductions]
  L --> P
  S --> P
  P --> LS[Low spectral summation]
  W[Complete spectral count and Plancherel realization: open] --> LS
  W --> HS[High spectral energy]
  C[C4 differential expansion and concrete Wigner identification: open] --> HS
  AW[Proved infinite weighted L2 angular pairing and difference bound] --> C
  O[Whittaker ODE, recurrences and endpoints] --> E[Energy and integral moment deductions]
  E --> M[Positive and negative normalized mass]
  M --> WD[Whittaker pointwise and dyadic estimates: open]
  S --> WP[Weighted shifted periods: open]
  WD --> WP
  V[Actual three-field differential identities] --> A[Compact lift, angular primitive, C4 coefficients: open]
  A --> NZ[Nonzero angular estimate: open]
  WP --> NZ
  LS --> F[Two adjoint ranges at 13/40]
  HS --> F
  NZ --> F
  S --> F
  R[Proved strict parameter inequalities] --> F
  F --> T[Canonical Wigner QUE with saving 1/50: not yet proved]
```

The complete count is three dimensional. Applying its coarse cubic bound
on dyadic shells gives a convergent sum; applying that same coarse bound
independently to every unit-width shell would not justify convergence.
The new measure-theoretic proof uses the convergent dyadic argument.

The old degree-six Fourier theorem cannot be reused verbatim for the
holomorphic input: its allowed real Gamma shifts are restricted to zero
or one. The new conductor calculation retains the real parts explicitly,
but a conductor comparison does not replace the required Gamma analysis.
Mathlib has the actual complex Gamma function and its recurrence. No
suitable actual Whittaker W realization was found in the pinned library.

## Planning ranges

The first direct compiles demonstrate that finite coefficient, integral,
dyadic summation, differential and parameter deductions can be implemented
in the existing environment. They do not determine how quickly the open
special-function and automorphic realizations can be completed.

For planning, an integrated component checkpoint and correspondence review
take hours of work. Closing the remaining new analytic deductions from
precisely stated original inputs is provisionally a **multi-day to
multi-week** task, driven by the holomorphic Gamma estimates, Whittaker
pointwise bounds and geometric Fourier realization. These are not
completion promises. A full construction of the automorphic quotient,
complete spectral theorem, canonical vectors and every cited upstream
result has no reliable time estimate from the current library audit.

Compilation and axiom audits measure proof acceptance. They do not measure
the percentage of the mathematical theorem proved. Progress is reported
by closed obligations and exact retained hypotheses in the coverage table.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
