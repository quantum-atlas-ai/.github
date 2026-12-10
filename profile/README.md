<div align="center">

# QuantumAtlas

**用 Lean 4 形式化量子计算与量子信息**<br>
*Formalizing quantum computing and quantum information in Lean 4*

[![Qatlib API Docs](https://img.shields.io/badge/docs-Qatlib%20API-blue)](https://quantum-atlas-ai.github.io/qatlib/)

</div>

## 简介 · Overview

**QuantumAtlas** 用 [Lean 4](https://lean-lang.org/) 形式化量子计算与量子信息领域的基础数学结构、核心算法原语，以及代表性论文中的定理与复杂度分析。核心库 [Qatlib](https://github.com/quantum-atlas-ai/qatlib) 构建于 [`mathlib4`](https://github.com/leanprover-community/mathlib4) 与 [`Physlib`](https://github.com/leanprover-community/physlib) 之上；此外还有研究元数据、工程工具，以及按研究线分仓维护的形式化。

**QuantumAtlas** formalizes quantum computing and quantum information in [Lean 4](https://lean-lang.org/): foundational mathematical structures, core algorithmic primitives, and the theorems and complexity analyses of representative papers. The core library, [Qatlib](https://github.com/quantum-atlas-ai/qatlib), is built on [`mathlib4`](https://github.com/leanprover-community/mathlib4) and [`Physlib`](https://github.com/leanprover-community/physlib). Alongside it, the organization hosts research metadata, engineering tooling, and formalizations maintained as separate research-line repositories.

## 基础设施类 · Infrastructure

| 仓库 / Repository | 简介 / Description |
| --- | --- |
| [qatlib](https://github.com/quantum-atlas-ai/qatlib) | 基于 Lean 4 的量子计算与量子信息形式化数学库（核心库）<br>*The core library: a Lean 4 formal library for quantum computing and quantum information*<br>[API 文档](https://quantum-atlas-ai.github.io/qatlib/) · [API docs](https://quantum-atlas-ai.github.io/qatlib/) |
| [qatlib-metadata](https://github.com/quantum-atlas-ai/qatlib-metadata) | Qatlib 的结构化数学研究索引：论文原文的数学声明、可复用的 Lean 定理与整篇论文的覆盖情况<br>*Structured research metadata for Qatlib: mathematical claims from source papers, reusable Lean theorems, and per-paper coverage*<br>[设计与工具文档](https://quantum-atlas-ai.github.io/qatlib-metadata/) · [Design & tooling docs](https://quantum-atlas-ai.github.io/qatlib-metadata/) |
| [qatlib-tools](https://github.com/quantum-atlas-ai/qatlib-tools) | Qatlib 的工程手册与可复用 Lean 工具（`qatlib-env`、`qatlib-retrieve`、`qatlib-forge`），也可用于其他 Lean 4 项目<br>*Engineering handbook and reusable Lean tooling for Qatlib (`qatlib-env`, `qatlib-retrieve`, `qatlib-forge`); also usable in other Lean 4 projects*<br>[在线手册](https://quantum-atlas-ai.github.io/qatlib-tools/) · [Handbook](https://quantum-atlas-ai.github.io/qatlib-tools/) |
| [OracqVerify](https://github.com/quantum-atlas-ai/OracqVerify) | Oracq RIR 程序的 Lean 验证，含基于 Qatlib 的正确性与资源定理<br>*Lean verification for Oracq RIR programs, with Qatlib correctness and resource theorems* |

## 研究类 · Research

| 仓库 / Repository | 简介 / Description |
| --- | --- |
| [quantum-fluid-advantage](https://github.com/quantum-atlas-ai/quantum-fluid-advantage) | 量子流体优势研究线的 Lean 4 形式化<br>*Lean 4 formalizations for the quantum fluid advantage research line* |
| [quantum-machine-learning](https://github.com/quantum-atlas-ai/quantum-machine-learning) | 量子机器学习研究线的 Lean 4 形式化<br>*Lean 4 formalizations for the quantum machine learning research line* |
| [quantum-algorithm-research](https://github.com/quantum-atlas-ai/quantum-algorithm-research) | 通用量子算法研究线的 Lean 4 形式化<br>*Lean 4 formalizations for general quantum algorithms* |
| [quantum-information-structures](https://github.com/quantum-atlas-ai/quantum-information-structures) | 量子信息结构研究线的 Lean 4 形式化：量子纠错、纠缠与可分性证书、测量与保真度检验<br>*Lean 4 formalizations of quantum information structures: quantum error correction, entanglement and separability certificates, measurement, and fidelity testing* |
| [quantum-scientific-computing](https://github.com/quantum-atlas-ai/quantum-scientific-computing) | 量子科学计算研究线的 Lean 4 形式化：偏微分方程与不确定性量化中的量子算法，含 Galerkin 目标证书、高对比度椭圆问题的量子粗空间与干湿交替带上的线性求解<br>*Lean 4 formalizations of quantum scientific computing: quantum algorithms for partial differential equations and uncertainty quantification, including Galerkin goal certificates, a quantum coarse space for a high-contrast elliptic problem, and a linear solve on a wet–dry strip* |
| [quantum-complexity-theory](https://github.com/quantum-atlas-ai/quantum-complexity-theory) | 量子复杂度理论研究线的 Lean 4 形式化：浅层二维线路的边界（截断秩、秩一判据与判定复杂度），以及经典 oracle 分离模型、QMA–QCMA 关系等单元<br>*Lean 4 formalizations of quantum complexity theory: the boundary of shallow two-dimensional circuits (cut rank, rank-one criteria and decision complexity), the classical-oracle separation model, and units on the QMA–QCMA relation* |
| [armillary-lean](https://github.com/quantum-atlas-ai/armillary-lean) | Armillary 量子 LDPC 码具体实例的 Lean 形式化<br>*Lean formalization of concrete Armillary quantum LDPC code instances* |
| [NoFourMUBLean](https://github.com/quantum-atlas-ai/NoFourMUBLean) | 六维互无偏基问题的 Lean 形式化与证书重放。**研究进行中**：尚未完成四组基的排除，已明确最终定理的剩余证书义务与 M1–M3 路线<br>*Lean formalization and certificate replay for the six-dimensional mutually unbiased bases problem. **Work in progress**: the exclusion of four bases is not complete; the remaining certificate obligations and M1–M3 roadmap are documented*<br>[进度与后续义务](https://github.com/quantum-atlas-ai/NoFourMUBLean#并行开发计划) · [Status & next steps](https://github.com/quantum-atlas-ai/NoFourMUBLean#并行开发计划) |

## 使用与贡献 · Use & contribute

- 安装与使用 / Installation & usage：[Qatlib README（中文）](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/README.md#installation) · [English README](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/README.en.md#installation)
- 报告问题或提交 Pull Request / Issues & pull requests：[Qatlib 贡献指南](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CONTRIBUTING.md) · [Qatlib contributing guide](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CONTRIBUTING.en.md) · [Qatlib Tools 贡献指南](https://github.com/quantum-atlas-ai/qatlib-tools/blob/HEAD/CONTRIBUTING.md) · [Qatlib Tools guide](https://github.com/quantum-atlas-ai/qatlib-tools/blob/HEAD/CONTRIBUTING.en.md)
- 引用 / Citing Qatlib：[CITATION.cff](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CITATION.cff)
- 许可 / Licensing：以各仓库根目录的 `LICENSE` 文件为准 / see the `LICENSE` file at the root of each repository.
