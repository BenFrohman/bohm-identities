# Bohm identities

[![Lean certificate](https://github.com/BenFrohman/bohm-identities/actions/workflows/certify.yml/badge.svg?branch=main)](https://github.com/BenFrohman/bohm-identities/actions/workflows/certify.yml)
[![Lean 4](https://github.com/BenFrohman/bohm-identities/actions/workflows/lean.yml/badge.svg?branch=main)](https://github.com/BenFrohman/bohm-identities/actions/workflows/lean.yml)


<!-- ZENODO-PROVENANCE-HEADER -->
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23629497.svg)](https://doi.org/10.5281/zenodo.23629497)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--7068--3718-brightgreen.svg)](https://orcid.org/0009-0006-7068-3718)

## Current official CI kernel certificate

[certificates/kernel-certificate-run48286910049-7624c316/](certificates/kernel-certificate-run48286910049-7624c316/) holds the unmodified CI artifact from [run 48286910049](https://github.com/BenFrohman/bohm-identities/actions/runs/48286910049) on commit `7624c316` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.22.0`
- `Build completed successfully.`
- `RESULT: 0 hits`
- `AUDIT PASS: 5 theorems in 1 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 1 of 1 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 41794833590, run 43954468736) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `532370c`, `leanprover/lean4:v4.22.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **5 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 1 of 1 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/bohm-identities/actions/runs/43937988468)).

> **Author:** Benjamin Stanley Frohman ([ORCID: 0009-0006-7068-3718](https://orcid.org/0009-0006-7068-3718))  
> **Origin Provenance:** `2026-10-06 08:18:54 CDT (Git Initial Commit)`  
> **Zenodo Archive & DOI:** [`10.5281/zenodo.23629497`](https://doi.org/10.5281/zenodo.23629497) ([Zenodo Record `23629497`](https://zenodo.org/records/23629497))  
> **Primary Manuscript PDF:** [`Frohman_Bohm_Madelung_Identities_Lean4_2026.pdf`](./Frohman_Bohm_Madelung_Identities_Lean4_2026.pdf)  
> **Copyright & License:** Copyright (c) 2026 Benjamin Stanley Frohman. Licensed under the Apache License, Version 2.0 ([`LICENSE`](./LICENSE), [`NOTICE`](./NOTICE)).
<!-- /ZENODO-PROVENANCE-HEADER -->


Core Lean 4 proof of the cleared Bohmian guidance identity. No Mathlib.

Checked with Lean 4.22.0: `lean BohmIdentities.lean` exits 0.

The product rule for `ψ = R · (c, s)` is the hypothesis. The theorem is the cleared form of `Im(dψ / ψ) = dS`:

```
Im(dψ · conj ψ) = dS · |ψ|²
```

`quantumPotential_cleared` is the prefactor identity `−½ (ΔR) / R = −ΔR / (2R)`, also cleared of division.

Not in this file: the winding `∮ ∇S · dl = 2π` around a simple zero, the oscillator ground-state eigenvalue, and the split-step integrator. Those are analysis or numerics.

## License

Copyright (c) 2026 Benjamin Stanley Frohman.

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
The Lean module carries `SPDX-License-Identifier: Apache-2.0`.

The canonical repository is this one. [BenFrohman/BohmIdentities](https://github.com/BenFrohman/BohmIdentities) is an empty name collision and does not contain the proof.


Any use, reproduction, or redistribution, in whole or in part, must retain the [NOTICE](NOTICE) file and credit Benjamin Stanley Frohman as the author. If you use this work in a publication, please cite it (see [CITATION.cff](CITATION.cff) / the Zenodo DOI).
## Zenodo archive

- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23629496.svg)](https://doi.org/10.5281/zenodo.23629496) Exact Madelung and Bohm Quantum Potential Identities in Core Lean 4 (Zero Mathlib Dependencies) — all versions: [10.5281/zenodo.23629496](https://doi.org/10.5281/zenodo.23629496); latest version: [10.5281/zenodo.23629497](https://doi.org/10.5281/zenodo.23629497)
- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23867565.svg)](https://doi.org/10.5281/zenodo.23867565) Exact Madelung and Bohm Quantum Potential Identities in Core Lean 4 (Zero Mathlib Dependencies) — all versions: [10.5281/zenodo.23867565](https://doi.org/10.5281/zenodo.23867565); latest version: [10.5281/zenodo.23867566](https://doi.org/10.5281/zenodo.23867566)

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). Zenodo DOI: [10.5281/zenodo.23629497](https://doi.org/10.5281/zenodo.23629497).
