# Many Jumps Are Stretched-Exponentially Rare in Bounded Bilinear Ergodic Averages of Two Commuting Maps

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2026-12-30)  
**Permanent record:** https://mathpreprints.org/ZSHMH.GLCDR  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25789776  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25789775

## Abstract

Let S and Q be commuting measure-preserving maps of a probability space, not necessarily invertible. We bound how often the averages B_N(x) = N⁻¹ ∑_{n=1}^N f(Sⁿx)g(Qⁿx) can change by more than ε as N grows, where the endpoints of the changes may depend on the starting point x. For |f|, |g| ≤ 1 the largest number of disjoint changes exceeding ε has L^q norm at most C ε⁻² log²(2/ε) q⁶ for all 0 < ε ≤ 1 and 1 ≤ q < ∞, with an absolute constant C. Consequently the pointwise ρ-variation has a stretched exponential tail for every ρ > 2. For f, g ∈ L³ we prove that the pointwise ρ-variation is bounded in L^{3/2} by C_ρ ‖f‖₃ ‖g‖₃ for every ρ > 2, and that the sum of the absolute changes on at most m disjoint intervals satisfies the same estimate with the factor O(√m log(2+m)). For any fixed number k ≥ 2 of commuting invertible maps and bounded observations, we reduce uniform jump and variation bounds to a countable family of stationary binary fields on ℤ^k. We do not prove such uniform bounds for k ≥ 3.

## Contents

- `paper/jump_counts_bilinear_ergodic_averages_v1.pdf`: the paper (v1, 26 pages).
- `paper/jump_counts_bilinear_ergodic_averages_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2026-12-30 11:40:32 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982302** (`2026-12-30 11:55:49 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
