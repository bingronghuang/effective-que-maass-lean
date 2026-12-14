# Effective QUE for Maass — conditional Lean 4 formalization

This repository publishes a reproducible Lean 4 proof archive associated with Bingrong Huang's manuscript. **It does not certify that the whole paper, including all automorphic and geometric realizations, has been completely formalized.**

[Download the fixed verification release](https://github.com/bingronghuang/effective-que-maass-lean/releases/tag/checkpoint-2026-12-14) · [Author's website](https://bingronghuang.github.io/)

## 不看代码，先看这里

**本次统一构建和公理依赖检查已通过；验证范围仍是条件性的。** 工程基于此前成果增量更新，原样复用了 325 个旧 Lean 文件，新增 15 个证明模块和 1 个总入口。它保存了第 2–6 节、附录及本次增量的形式化材料、论文对应表、假设复核和剩余缺口。

| 核查项目 | 结果 |
|---|---|
| 生产源文件 | 341 个，统一编译通过 |
| 全环境声明 | 6,080 个，含私有声明和自动生成的辅助声明 |
| 工具链 | Lean 4.36.0，mathlib 等依赖按清单锁定 |
| 公理依赖 | 仅允许标准的 `propext`、`Classical.choice`、`Quot.sound` |
| 证明占位 | 生产源扫描未发现 `sorry`、`admit`、新增 `axiom` 或 `native_decide` |

声明数量不是论文独立命题的数量。编译通过说明形式化证明在所列假设下成立；**不能仅凭编译通过，判断论文的数学对象、假设和量词都已经被完整实现。** 这需要另看论文对应表与语义复核。

本次新增内容包括一般指数公式及参数优化、负 Fourier 系数记号的一致性、固定区域与缩小球的条件性推导，以及平滑和面积估计的辅助证明。

**尚未完成：** 两个新推论在实际模曲面上的完整 cutoff 构造、坐标拼接与导数连接、边界层面积和商投影重数等。此前的实际 Maass forms 与谱理论实现、若干上游文献和特殊函数输入、全部有效常数的可执行算法证书也仍有未完成部分。变水平 remark 不在此 level one 工程范围内。

因此，建议个人网页使用以下链接文字：

> Effective QUE for Maass：Lean 4 条件性形式化工程（验证范围、源码与复现资料）

## Read the evidence

The complete project is distributed as the named ZIP attachment on the release page. **This Git repository is the landing page; cloning it or downloading GitHub's automatically generated “Source code” archive does not retrieve the Lean project.** Download `maass_que_public_verified_20261214_4f25a1accb07.zip` instead.

After extracting it, start with:

- `docs/VERIFICATION_REPORT_ZH.md`: readable Chinese verification report.
- `docs/PAPER_COVERAGE.md`: manuscript-to-Lean correspondence.
- `docs/INDEPENDENT_REVISION_REVIEW.md`: statement, hypothesis and normalization review.
- `docs/CUTOFF_GEOMETRY_REVIEW.md`: completed geometric components and remaining obligations.
- `logs/verified-checkpoint.json`: machine-readable verification evidence.
- `provenance/baseline_docs/`: earlier coverage and input reviews.

The general-saving theorem keeps the body inputs at the chosen parameter explicit. The domain and ball theorems require realized cutoff families; their constituent convolution and geometry lemmas do not yet supply the complete modular-surface realization. The axiom audit checks kernel-proof dependencies, not equivalence between the manuscript and its translation.

## Reproduce

Use Linux, macOS, or WSL with Git, Python 3 and elan. Download and extract the named release attachment, enter the extracted project directory, and run:

```sh
bash scripts/reproduce.sh
```

The project locks the Lean version in `lean-toolchain` and dependency revisions in `lake-manifest.json`. The script fetches the pinned mathlib cache, builds the integrated project and audits all project declarations, including private and generated ones.

## Fixed checkpoint and integrity

Verification date: 2026-12-14 (Asia/Shanghai). This checkpoint refers to a frozen manuscript snapshot, not automatically to later manuscript edits.

Manuscript SHA256:

```text
4F25A1ACCB07E0565F9243571988F674E6AA781F6A8BB607DA2211FB6F01BBCD
```

Release ZIP SHA256 (395 files; 1,206,981 bytes):

```text
C9348E0000A24A704B09D106156002025CAA6B861F73C0AD9E17C280D4620B00
```

The archive contains locked versions, proof sources, manuscript provenance, reproduction scripts, successful build and axiom logs, and scope reviews. It excludes local tool installations, dependency caches and private working files. No new copyright license is selected on the author's behalf.
