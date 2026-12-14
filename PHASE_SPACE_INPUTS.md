# PhaseSpace: inputs and unresolved realizations

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

The PhaseSpace development concerns the fixed manuscript in
[`source/phase_space/`](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15). Its target is **not yet
proved**. A successful component build checks the stated implications; it
does not supply the geometric or automorphic objects mentioned in their
interpretation.

No mathematical axioms are added. Parameters and hypotheses in a Lean
theorem are visible inputs, and the declaration audit permits only
`propext`, `Classical.choice` and `Quot.sound`. These standard foundations
do not certify that a formal statement faithfully represents the paper;
the correspondence review addresses that separate question.

## Reused surface inputs

The surface modules keep their original statements and assumptions.
All 361 Lean files present at the handoff, including auxiliary audit
entries, are frozen by a per-file hash manifest. The surface checkpoint
covers 357 production modules. The two numbers count different things.

The [surface input table](ASSUMPTIONS.md) remains applicable:
Hecke/Satake realizations, analytic continuation and functional equations,
Euler/Hadamard identities, adjoint lower bounds, symmetric-power theory,
large sieve, automorphic spectral theory and geometric realizations are
not made unconditional by importing their conditional consequences.

## Original inputs used by new deductions

| Input | Status and role |
|---|---|
| Deligne bound for the holomorphic prime-power trace | Explicit input to the actual degree-six coefficient construction. The derived fourth block moment is proved, rather than supplied as an input. |
| Raw Rankin-type prime estimates and the surface adjoint local data | Reused with their original ranges and constants in the holomorphic central-block deduction. |
| Analytic continuation, functional equation, original Gamma estimates | Retained original analytic inputs. The old Fourier estimate only covers restricted real Gamma shifts; extending it uniformly to the holomorphic shifts is still work to be done. |
| Nelson's uniform local period bound | Retained as a numerical period input with the angular range and constants visible. The scalar consequence of that input and individual L-value bounds is proved; its realization for canonical automorphic vectors is open. |
| Full cubic spectral count | A measurable dyadic counting bound is the input. Its consequence for the actual infinite spectral integral is proved. The full automorphic count must still include all discrete series, both weight signs and the continuous spectrum. |
| Whittaker ODE and raising/lowering formulas | Original function identities and actual `HasDerivAt` hypotheses. They are used to prove energy and integral recurrences by integration by parts. The energy and mass estimates are not substituted for these inputs. |
| Whittaker endpoint decay and moment convergence | Explicit endpoint limits and integrability hypotheses, preceding the derived energy and moments. The actual special-function realization and its uniformity remain open. |
| Initial weight-zero Whittaker mass | Original Mellin/Bessel normalization input to the iterated mass estimate. It is not a bound for all weights. |
| Canonical vector norms and angular profiles | Actual L² data and twice differentiable periodic profiles in the integral summation module. Their construction on the quotient, canonical phases and angular-coordinate identification remain open. |
| Data for the noncompact angular pairing | A measurable main function bounded in modulus by `B`, unit L² vectors and finite weighted L² energy of the coefficients. The resulting pairing's absolute convergence and difference bound are proved. The source supplies the main-function bound through its stated sup-norm input; its concrete identification remains open. |

## New proof obligations still open

These are parts of the new paper's argument, not a list of results already
accepted as upstream theorems:

1. Extend the analytic Gamma/Fourier estimates to all six holomorphic
   parameters, including the real shifts `(k−1)/2` and `(k+1)/2`, with
   constants uniform for `k ≤ t_phi^(1/4)`. Connect them to the sampled
   block estimates to close `lem:holomorphic` with saving `5/6`.
2. Construct the canonical vectors and the Wigner functional on
   `SL2(Z)\SL2(R)`, with period `pi`, Haar normalization and fixed phases.
   Wigner pairings are not assumed to be positive measures.
3. Realize the complete joint spectral decomposition and count; identify
   the elliptic operator and its square with the paper's ordinary weighted
   `C4` derivatives. Identify the proved bounded infinite angular pairing
   with the canonical Wigner extension and the high spectral projections,
   which need not have compact support. The abstract weighted L² pairing
   and high-energy integral estimates do not make this identification.
4. Complete the small-argument and exponential-tail Whittaker estimates,
   uniform in both signs of the weight, and derive the required dyadic
   integral bound. A normalized full mass bound is one component only.
5. Deduce the weighted Poincaré period from the actual normalized signed
   Fourier expansion and unfolding, shifted-sum ranges, opposite-sign
   counting and tails.
6. Realize the compact quotient lift, angular primitive and the three
   left translations. Prove the horizontal zero-mode cancellation,
   four-derivative coefficient bound and all double-series exchanges.
   The differential identities of the three displayed fields are proved
   on coordinates; their quotient and translation identifications require
   additional arguments.
7. Close the two analytic adjoint ranges, preserve the uniform quantifier
   order for tests in a fixed compact set, and absorb the bounded initial
   range for the actual Wigner functional.

The target is the stated `C4` estimate for arbitrary smooth angular tests.
Neither a larger derivative norm nor finitely many angular weights would
complete it. Explicit real formulas and uniform existence statements also
do not by themselves certify executable algorithms for every effective
constant and starting range.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
