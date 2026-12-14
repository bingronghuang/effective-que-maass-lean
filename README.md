# Effective QUE for Maass: conditional Lean 4 formalization

This project provides a reproducible Lean 4 development for Bingrong Huang's *Effective QUE for Maass* manuscript, with proof sources, verification records and a review of the correspondence with the paper.

**The integrated build and axiom audit passed on 14 December 2026. The formalization is conditional on explicitly stated inputs; complete realizations of the actual Maass forms and some geometric constructions remain open.**

[Fixed verification release](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-14) · [Chinese report](VERIFICATION_REPORT_ZH.md) · [Author's website](https://bingronghuang.github.io/)

## Verification results

| Check | Result |
|---|---|
| Production source files | 341, all successfully built |
| Reused sources | 325 earlier Lean files, unchanged byte for byte |
| New sources | 15 proof modules and one integrated entry point |
| Environment audit | 6,080 declarations, including private and generated declarations |
| Permitted axiom dependencies | Only `propext`, `Classical.choice` and `Quot.sound` |
| Source checks | No `sorry`, `admit`, added mathematical `axiom` or `native_decide` in production sources |
| Toolchain | Lean 4.36.0, with dependency revisions locked |

Declaration counts include definitions and generated helpers; they are not counts of independent manuscript theorems. The recorded build succeeded with some compatibility and unused-parameter warnings.

## Mathematical scope

The archive brings together the existing developments for Sections 2–6 and the appendix, together with the latest additions:

- The general saving formula and parameter optimization, retaining the full stated parameter ranges and the required strict margins. At the default parameters, the saving is proved to exceed `1/50`.
- Equivalence of the old and new conventions for negative Fourier coefficients, including the corresponding series and shifted products.
- Conditional deductions for fixed domains and shrinking balls, using positive measures and mass integrals, with the exponents, uniform constants and starting ranges made explicit.
- Auxiliary results for smooth convolution cutoffs, finite group averaging, derivative-kernel scaling, weighted derivative bounds, and hyperbolic area estimates.

The earlier main theorem derives the rate `1/50` from explicitly specified arithmetic, analytic and geometric data, including the appendix weak bounds proved within the development. The general-saving theorem requires body inputs at its selected parameter; inputs available only at the earlier fixed parameter cannot be substituted silently.

The domain and ball theorems require realized cutoff families. The supporting lemmas do not yet construct all required charts, test functions, weighted derivative identities, boundary-layer area estimates and quotient-projection multiplicities on the actual modular surface. The two new corollaries therefore remain conditional at this geometric interface.

Other remaining obligations include the actual Maass forms and their spectral realization, some cited upstream inputs, uniform Gamma Stirling estimates for individual factors, and executable certificates for all effective constants. The varying-level remark is outside this level one development.

The kernel checks that the formal conclusions follow from their stated hypotheses. The separate coverage and statement reviews assess how those hypotheses, objects and quantifiers correspond to the manuscript. Together these provide evidence for the covered proof chains; they do not constitute a complete formalization of every argument in the paper.

## Download and reproduce

The complete Lean project is the **named ZIP attachment** on the [fixed release page](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-14):

`maass_que_public_verified_20261214_4f25a1accb07.zip`

This Git repository hosts the project overview and reader reports. Cloning it, or downloading GitHub's automatically generated **Source code (zip/tar.gz)**, retrieves those pages rather than the Lean project.

Download and extract the named attachment. With Git, Python 3 and elan installed on Linux, macOS or WSL, enter the extracted project directory and run:

```sh
bash scripts/reproduce.sh
```

The script fetches the pinned mathlib cache, captures source hashes, builds the integrated project, and audits the axiom dependencies of all project declarations. The Lean version is fixed in `lean-toolchain`; library revisions are fixed in `lake-manifest.json`.

For the detailed evidence, consult these files inside the archive:

- `docs/PAPER_COVERAGE.md`: correspondence between manuscript results and Lean modules.
- `docs/INDEPENDENT_REVISION_REVIEW.md`: review of statements, hypotheses, normalization and quantifiers.
- `docs/CUTOFF_GEOMETRY_REVIEW.md`: proved geometric components and remaining construction obligations.
- `logs/verified-checkpoint.json`: machine-readable verification record.
- `provenance/baseline_docs/`: coverage and input reviews from earlier stages.

## Fixed checkpoint

This release refers to the manuscript snapshot identified below. Subsequent manuscript edits are outside this checkpoint. The presentation update of 15 December 2026 changes the reader pages only; the verified ZIP remains unchanged.

Manuscript SHA256:

```text
4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD
```

ZIP SHA256 — 395 files, 1,206,981 bytes:

```text
C9348E0000A24A704B09D106156002025CAA6B861F73C0AD9E17C280D4620B00
```

All dates above use Asia/Shanghai time. The archive contains the frozen sources and documentation, locked versions, reproduction scripts and successful verification logs.
