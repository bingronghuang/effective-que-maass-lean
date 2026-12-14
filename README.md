# Effective QUE for Maass: conditional Lean 4 formalization

A reproducible Lean development for Bingrong Huang's *Effective QUE for Maass*, covering the stated conditional proof chains in Sections 2–6 and the appendix.

**The strengthening checkpoint passed its integrated build and complete axiom audit on 15 December 2026. The conclusions about actual Maass forms remain conditional on explicitly listed inputs and concrete family realizations.**

[Fixed strengthening release](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-15) · [Chinese report](VERIFICATION_REPORT_ZH.md) · [Author's website](https://bingronghuang.github.io/)

## What was added

This increment adds 16 proof modules and preserves all 340 non-root production Lean files from the preceding revision byte for byte. The manuscript snapshot is unchanged.

- **Actual cutoff derivatives:** differentiation under the convolution integral, commuting mixed partials, scaling, and identification with the existing normalized smooth cutoff. Its weighted C³ bound follows with a constant independent of the smoothing width and the set being smoothed.
- **Finite patching:** genuine products and finite sums preserve the `h⁻³` rate. Value support implies support of all derivatives; the estimate covers unbounded domains with fixed multiplier data.
- **Actual hyperbolic measure:** quadratic ball-area bounds and an `O(rh)` annulus bound for mathlib's Poincaré metric and invariant measure, uniform in every upper-half-plane center. A new constructor connects these estimates to shrinking balls through explicit quotient assumptions.
- **Explicit parameters and general smoothing:** a closed parameter formula with proved strict margins; exact default saving `660185/32006016 > 1/50`; domain rate `η/4` and relative-ball rate `(η−5β)/4` for `0<β<η/5`, with the same arithmetic data and common starting ranges.

## Verification record

| Check | Result |
|---|---|
| Production Lean sources | 357, integrated build successful |
| Preserved previous sources | 340 non-root files, unchanged by SHA256 |
| Complete declaration audit | 6,313 declarations, including private and generated declarations |
| Permitted axiom dependencies | Only `propext`, `Classical.choice` and `Quot.sound` |
| Production source checks | No `sorry`, `admit`, added mathematical `axiom` or `native_decide` |
| Environment | Lean 4.36.0; mathlib and all dependency revisions locked |

Declaration counts include definitions and generated helpers; they are not counts of independent manuscript theorems. Compatibility and style warnings remain in the successful integrated build log.

The archive contains a statement review checking hypotheses, objects, normalization, parameter ranges and uniformity separately from the kernel audit. Internal reviews found no blocking mismatch in the added statements. These reviews are not endorsements by an external mathematician.

## What remains conditional

Foundational automorphic spectral Parseval and other original analytic/arithmetic results remain named inputs with exact formal types and manuscript literature attributions. The upstream audit links to pinned mathlib results where they apply; Euclidean Plancherel and finite dimensional spectral theory are not substituted for the automorphic spectral decomposition.

The local convolution and finite-patching proofs do not automatically construct the modular atlas, its nonlinear coordinate pullbacks, or the required actual test families. Domain boundary strips and quotient projection/multiplicity still require realization. The new actual hyperbolic-area bounds use coarse uniform constants; the exact radial area formula is not proved here. Per-factor Gamma estimates, some other original inputs and certified algorithms for all effective constants remain explicit. The varying-level remark is outside this level one development.

The new main wrappers take body data at the actual explicit parameter and appendix data for that body's identical arithmetic family. Inputs valid only at the former fixed parameter are not silently reused.

## Download and check

Download the **named proof ZIP** from the [fixed release](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-15):

[maass_que_public_verified_20261215_4f25a1accb07.zip](https://github.com/bingronghuang/effective-que-maass-lean/releases/download/checkpoint-2026-12-15/maass_que_public_verified_20261215_4f25a1accb07.zip)

This Git repository hosts reader pages. Cloning it, or downloading GitHub's automatically generated **Source code (zip/tar.gz)**, retrieves those pages rather than the complete Lean project.

Extract the named attachment. With Git, Python 3 and elan on Linux, macOS or WSL, enter the extracted source directory and run:

```sh
bash scripts/reproduce.sh
```

Readers who prefer explanations to code can begin with these files in the archive:

- `docs/STRENGTHENING_REVIEW_EN.md`: statement and proof-boundary review.
- `docs/STRENGTHENING_CONVOLUTION.md`, `STRENGTHENING_PATCHING.md`, `STRENGTHENING_GEOMETRY.md`, `STRENGTHENING_PARAMETERS.md`: the four added proof chains.
- `docs/PAPER_COVERAGE.md`: manuscript-to-proof correspondence.
- `docs/UPSTREAM_INPUTS.md`: exact retained inputs and library links.
- `logs/verified-checkpoint.json`: checked source hashes and the complete build/axiom records.

The [14 December checkpoint](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-14) is preserved. The 325-source earlier preservation manifest and the 340-source previous-revision manifest protect overlapping sets, not 665 distinct files.

## Fixed source and archive

Manuscript snapshot SHA256:

```text
4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD
```

Proof ZIP SHA256 — 419 files, 1,428,738 bytes:

```text
E599DBD2CAD62F9DC2CDAAAB82C5CA71A4F693886640693DB38D71F1654A3A07
```

Later manuscript edits are outside this fixed checkpoint. All dates above use Asia/Shanghai time. No new copyright license is selected on the author's behalf.
