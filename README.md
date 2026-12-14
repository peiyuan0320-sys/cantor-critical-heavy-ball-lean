# Cantor Critical Heavy-Ball: Lean verification archive

This repository hosts the publicly downloadable Lean 4.28.0 archive for Peiyuan Ma’s *A Cantor Family of Critical Heavy-Ball Tunings: Spectral Rigidity and the Quintic Dimension Law*.

**v3.2.1:** [Release](https://github.com/peiyuan0320-sys/cantor-critical-heavy-ball-lean/releases/tag/v3.2.1) · [Download ZIP](https://github.com/peiyuan0320-sys/cantor-critical-heavy-ball-lean/releases/download/v3.2.1/CantorLean-v3.2.1.zip) · [Download SHA-256](https://github.com/peiyuan0320-sys/cantor-critical-heavy-ball-lean/releases/download/v3.2.1/CantorLean-v3.2.1.zip.sha256)

## What is formalized

The two terminal declarations are `M2Quintic.Family.cfOriginal_cantor_matching_quintic` and `M2Quintic.Family.cfOriginal_cantor_matching_published`. The latter covers Theorem A: the Cantor family and exact golden member, strict Schur stability on quadratics, a countably supported positive-mean probability satisfying the spectral inequalities, and exclusion of finitely supported probabilities satisfying those inequalities **with positive mean**. It also gives bounded peak gain, a rate below one in each fixed finite dimension, and unit rate when dimension is unrestricted.

At each fixed tuning, the half-time is $\Theta((d+3)^5)$ and the fixed-dimensional rate gap is $\Theta((d+3)^{-5})$. As $\varepsilon\downarrow0$, the least positive physical dimension with rate at least $1-\varepsilon$ is $\Theta(\varepsilon^{-1/5})$. Constants may depend on the tuning. In sufficiently large dimensions, the permanent-orbit lower bound uses one static objective and one nonzero complete initial state for all iterations.

The golden-tuning declarations `flagship_T1` and `flagship_T2` are included. The current paper’s Theorem 3 follows by specializing the published family theorem at the exact golden seed; the historical `flagship_T3` is not the quintic theorem. The general state-space criterion (Theorem 3.1), Appendix G’s finite-interpolation test, and the full paper are outside the formalized scope. See `CLAIM_MAP.md` in the archive.

## Verify the download

From the directory containing the ZIP and the sidecar, use one of the following:

```sh
sha256sum -c CantorLean-v3.2.1.zip.sha256      # Linux
shasum -a 256 -c CantorLean-v3.2.1.zip.sha256  # macOS
```

Expected ZIP SHA-256: `d8b5c99c87fa72171f4beaabdf4a552434d87d42916a8b5beff53ebccf8d5022`.

The public release asset and all 1,397 internal manifest entries were checked, including the 1,382 project source hashes. This was an integrity check; it did not run Lean.

## Build and audit notes

v3.2.1 updates documentation and checksums without changing the V3.2 proof core, driver, or dependency pins. Its verification record reports 1,382 successful project modules on both Apple Silicon macOS and x86-64 Linux for the unchanged core. The Linux record includes a resumed build. It reports separate axiom audits of the two terminal declarations using `Classical.choice`, `Quot.sound`, and `propext`, with the expected positive and negative type controls. These are historical results, not a new end-to-end rebuild or axiom audit of the v3.2.1 ZIP.

For a fresh replay, follow the packaged `README.md` and `VERIFICATION_STATUS.md`. Use `leanprover/lean4:v4.28.0` (commit `7e01a1bf5c70fc6167d49c345d3bf80596e9a79b`) and the nine dependency revisions pinned in `lake-manifest.json`. After verifying the package and its dependencies, run `python3 -IB rebuild.py --build "$PWD/out"` with a fresh output path. Check exit status, `out/SUCCESS`, the 1,382 object digests, and the controls before reporting success. Do not run `lake update`. The packaged README’s reference to a private candidate predates public distribution.

## License

No project license has been granted for the archive. Public download does not itself grant an open-source license. External dependencies retain their own licenses. The paper’s distribution terms are separate.

## 中文简述

公开归档含 Cantor 族主定理及其精确黄金成员。五次匹配律的常数可依赖调参。v3.2.1 保留 V3.2 的证明核心；本次已核实下载包及内部清单，未重新编译或重新审计公理。归档尚未授予开源许可证。
