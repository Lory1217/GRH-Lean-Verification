# GRH Lean Verification

Independent build-from-source verification and axiom dependency checks of the publicly released Lean 4 proof of the Riemann Hypothesis (RH) and the Generalized Riemann Hypothesis (GRH) for Dirichlet L-functions.

**Verification date:** 28 November 2026  
**Result:** Successful source build; all five final theorems passed the axiom dependency check.

This repository records a reproduction of the formal proof, not a new proof of RH or GRH. The original proof is due to Levent Alpöge, with Claude; the shorter Lean development is available in the [upstream repository](https://github.com/lsernau/grh-lean).

## 1. Verification scope

The logs published here correspond to the **readable edition (`grh/`)**, built in a fresh directory with the build cache disabled. The build covers the project's default targets (`Lib`, `New`, and `Main`) and their required dependencies, including Mathlib. This is distinct from a build using downloaded Mathlib compilation artifacts.

An earlier run of the compact edition (`grh-compact/`) used the Mathlib cache. The source-build log published here is for the readable edition only.

## 2. Environment and source version

| Item | Configuration |
| --- | --- |
| Operating environment | Linux server |
| Available logical CPUs (reported) | 112 |
| Total memory (reported) | 251 GiB |
| Lean version | `v4.35.0` |
| Lean thread setting in the reproduction procedure | `LEAN_NUM_THREADS=16` |
| Upstream source snapshot | [`72fead102f663d5c7a407964a13dc0cf9d977207`](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207) |
| Mathlib revision | [`56a005855ea17e0b0958f73ec801ae140b0a1679`](https://github.com/leanprover-community/mathlib4/tree/56a005855ea17e0b0958f73ec801ae140b0a1679) |
| Project | `grh/` (readable edition) |

The upstream commit is recorded in the ZIP archive metadata. The Mathlib revision is confirmed by both the project configuration and the build log. CPU and memory figures describe the resources reported by the server before building, not necessarily resources dedicated to the run. The build log does not independently record the thread setting or total wall-clock time.

## 3. Build results

| Check | Result |
| --- | ---: |
| Lake build jobs | 9,852 (successful completion) |
| Build exit code | 0 |
| GRH project source modules present in the build log | 803 / 803 |
| Background mathematics (`Lib`) | 495 |
| Main argument (`New`) | 306 |
| Target statements and final proof (`Statements`, `Main`) | 2 |
| Mathlib modules recorded as built | 8,625 |
| Explicit `error:` messages | 0 |
| Warning messages | 10 |
| Final theorem axiom checks | 5 / 5 |

The 803 project modules were checked by matching the `.lean` files under `grh/src/` in the source archive against the module names in the build log. The 9,852 jobs include dependencies and auxiliary build tasks; they are not a count of mathematical proof steps.

The last part of the build log reads:

```text
✔ [9846/9852] Built New.Determinant.Twist.LongForms (9.6s)
✔ [9847/9852] Built New.Reduction.MainInequality (10s)
✔ [9848/9852] Built New.Reduction.OneSidedBound (7.4s)
✔ [9849/9852] Built New.Main (5.3s)
✔ [9851/9852] Built Main (4.6s)
Build completed successfully (9852 jobs).

编译退出码：0
```

The final Chinese line records the build exit code. Nine warnings concern imports from modules using Lean's module system, and one concerns an unused tactic combinator. All are retained in the original log; none prevented successful compilation.

## 4. Axiom dependency checks

The following five theorems in [`grh/src/Main.lean`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Main.lean) were checked using `scripts/PrintAxioms.lean`:

| Lean theorem | Statement |
| --- | --- |
| `riemannHypothesis` | RH as defined in Mathlib |
| `riemannZeta_eq_zero_re` | Every zero of the Riemann zeta function other than the trivial zeros (excluding the pole at 1) has real part 1/2 |
| `LFunction_ne_zero_of_half_lt_re` | Dirichlet L-functions do not vanish to the right of the critical line, except that the principal-character pole at 1 is excluded from the statement |
| `LFunction_eq_zero_re` | Every zero of a Dirichlet L-function in the open critical strip has real part 1/2, for all positive moduli and all Dirichlet characters |
| `LFunction_eq_zero_re_of_isPrimitive` | The corresponding result for primitive Dirichlet characters |

The complete axiom output is:

```text
'riemannHypothesis' depends on axioms: [propext, Classical.choice, Quot.sound]
'riemannZeta_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_ne_zero_of_half_lt_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re' depends on axioms: [propext, Classical.choice, Quot.sound]
'LFunction_eq_zero_re_of_isPrimitive' depends on axioms: [propext, Classical.choice, Quot.sound]
```

Each theorem depends only on three standard Lean axioms: propositional extensionality (`propext`), classical choice (`Classical.choice`), and quotient soundness (`Quot.sound`). Neither `sorryAx` nor any additional number-theoretic axiom appears in the reported transitive dependencies of these five theorems.

## 5. Reproduction instructions

Use a fresh checkout of the same upstream snapshot. Install Git and the [elan](https://github.com/leanprover/elan) toolchain manager beforehand. The following commands reproduce the documented source-build procedure:

```bash
git clone https://github.com/lsernau/grh-lean.git
cd grh-lean
git checkout --detach 72fead102f663d5c7a407964a13dc0cf9d977207
cd grh

source "$HOME/.elan/env"
elan toolchain install leanprover/lean4:v4.35.0
lean --version
lake --version

mkdir -p logs
export LEAN_NUM_THREADS=16
export MATHLIB_NO_CACHE_ON_UPDATE=1
export LAKE_NO_CACHE=1

lake --no-cache build > logs/build-from-source.log 2>&1
build_rc=$?
printf '\n编译退出码：%s\n' "$build_rc" >> logs/build-from-source.log
tail -n 25 logs/build-from-source.log
if [ "$build_rc" -ne 0 ]; then exit "$build_rc"; fi

lake env lean scripts/PrintAxioms.lean > logs/axioms.log 2>&1
axioms_rc=$?
cat logs/axioms.log
printf 'Axiom check exit code: %s\n' "$axioms_rc"
```

For a source build, do not run `lake exe cache get` or copy an existing `.lake` directory into the fresh checkout. Keep the upstream `lean-toolchain` and `lake-manifest.json` unchanged. Adjust the thread setting according to available resources.

## 6. Verification logs

| File | Contents |
| --- | --- |
| [`build-from-source.log`](./build-from-source.log) | Complete source-build output (9,897 lines; includes the recorded exit code) |
| [`axioms.log`](./axioms.log) | Complete axiom dependency output for the five final theorems |

The logs can be viewed on GitHub or downloaded via the file's **Raw** / **Download raw file** option. To download both together, use **Code → Download ZIP** on the repository page.

### SHA-256 checksums

The following hashes identify the exact source archive used for the module comparison and the two published log files (before any line-ending conversion):

```text
e6743c8068c1bfaf426f459a5b1e5468e09f23da82c5792421b014b1f0513ea3  grh-lean-main.zip
71343f3b03f32d36ce78d3141dc32f6531f6c01f22ade94e0217a74e34e557d3  build-from-source.log
2c7b168860c39a4b4afd417a327bbbd8a2a0615372655c5d4bd329fb06e7f3d5  axioms.log
```

## 7. Interpretation and limitations

The successful source build and axiom dependency output provide evidence that Lean 4.35.0 accepts the five stated theorems with the reported standard axioms. This is a formal proof check, not a numerical test of finitely many zeta zeros.

The verification does not claim to rebuild the Lean compiler itself, to replay all declarations using a separate checker, or to complete an independent mathematical review of every argument. The `Challenge.lean` comparison file is intentionally excluded from the upstream default build; it is not a dependency of the five final proofs. Comparator and alternative-kernel checks are reported by the upstream project, but were not performed in this reproduction. The published axiom log contains all five expected outputs, although it does not separately record the axiom command's exit code.

The target statements and their use of Mathlib can be inspected in [`Statements.lean`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Statements.lean) and [`Main.lean`](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/src/Main.lean). A fuller human-readable account of the mathematical ideas, the novelty of the intermediate results, and possible extensions remains a separate research task.

## References

- [Original Lean proof repository (pinned snapshot)](https://github.com/lsernau/grh-lean/tree/72fead102f663d5c7a407964a13dc0cf9d977207)
- [Upstream readable-edition README](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh/README.md)
- [Levent Alpöge's remarks on the proof](https://alpo.ge/remark.pdf)

---

## 中文说明

2026 年 11 月 28 日，本人对公开的 RH 和 Dirichlet GRH Lean 证明完成了独立源码构建及五个最终定理的公理依赖检查。本次公开日志对应可读版 `grh/`，包含 Mathlib 等依赖的源码构建记录，共 9,852 项构建任务，退出码为 0；803 个项目源码模块均在构建日志中出现。五个最终定理均仅依赖 `propext`、`Classical.choice`、`Quot.sound`，未报告 `sorryAx` 或额外数论公理。

本仓库用于公开复现记录，不主张原创证明，也不代表已完成全部数学论证的人工审阅或本人执行的独立内核复核。完整日志可通过上方链接查看和下载。
