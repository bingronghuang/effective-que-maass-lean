# PhaseSpace: reproduce the component proofs

[Project homepage](README.md) · [PhaseSpace overview](PHASE_SPACE.md) · **Secondary extension**

The project uses Lean 4.36.0, commit
`611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9`, and mathlib revision
`fc4f59e577feb1a4956671bc04ac18aaaf8cd842`. The complete dependency lock is
[`lake-manifest.json`](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).

Use the complete release attachment, not GitHub's automatically generated
archive of the reader pages. Extract it into a new directory. With
the pinned Lean toolchain available on `PATH` (for example through elan),
obtain the pinned dependency cache and run:

```bash
lake exe cache get
bash scripts/phase_space/check.sh
```

Python 3 and bash are required. On Windows these commands can run in WSL.
The optional local tool paths in `scripts/enter-environment.sh` are only
environment conveniences; no local absolute user path is required by the
proofs. No binaries or dependency caches are bundled in the source archive.

The script uses a separate Lake configuration,
`lakefile-phase-space.toml`, to build both `PaperRevision` and `PhaseSpace`.
The original surface `lakefile.toml`, audit entry, scripts and fixed
checkpoint remain available.

The independent verifier:

1. Checks the fixed phase-space snapshot and all 361 baseline surface Lean
   files against their SHA256 manifests, as well as the surface source
   snapshot and inherited fixed-source manifests.
2. Enumerates the import closure of the two roots and rejects production
   files omitted from that closure.
3. Records the exact source, configuration and audit-script hashes before
   the build, and checks that they remain unchanged afterward.
4. Verifies the exact toolchain and each locked dependency revision,
   including cleanliness of the tracked dependency tree.
5. Runs the actual Lake build with `--rehash` and an environment audit by
   source module, including private definitions and generated declarations.
6. Rejects any nonstandard axiom dependency, proof placeholder, build
   error, missing declaration audit or import-coverage mismatch.

The results are written to `logs/phase_space/build.log`, `axioms.log` and
`verified-checkpoint.json`. The checkpoint stores hashes of both logs and
every audited declaration's axiom dependencies. Only `propext`,
`Classical.choice` and `Quot.sound` are permitted. Declaration counts
include generated helpers; they are not counts of manuscript theorems.

The audit is an aid to reproducibility, not an independent implementation
of Lean's kernel. Compilation checks terms using the pinned Lean kernel.
Neither a successful build nor a standard-axiom list resolves a mismatch
between a formal statement and its intended mathematical interpretation;
consult [COVERAGE.md](PHASE_SPACE_COVERAGE.md) and [REVIEW.md](PHASE_SPACE_REVIEW.md) for that scope.

Full Lean sources, fixed snapshots and audit logs are in the [complete release attachment](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/phase-space-components-2026-12-15).
