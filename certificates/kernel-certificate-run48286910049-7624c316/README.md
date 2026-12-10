# Official CI kernel certificate: run 48286910049 on commit 7624c316

`kernel-certificate-run48286910049.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 16274419023) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/bohm-identities/actions/runs/48286910049 (conclusion: success)
- Commit: 7624c316fe87aa7dc2eba5bed360b17bc695d8fa (main, "Merge pull request #7: fix stale Lean version statement (4.16.0 -> pinned 4.22.0)")
- Run date: 2026-12-09 05:00 CT (11:00 UTC)
- Artifact expires on GitHub: 2027-03-09
- Zip SHA-256: 7243966c2e31ba9ebfb020fbb6dbece60a5df35ca0dc18d1c4e66a6fb80845c9

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 7624c316 are identical to those on `main` when this file was added.

Contents (8 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.22.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 5 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 41794833590, run 43954468736) are unchanged and kept as history.
