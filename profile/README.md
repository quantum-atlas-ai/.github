<div align="center">

# QuantumAtlas

**用 Lean 4 形式化量子计算与量子信息**<br>
*Formalizing quantum computing and quantum information in Lean 4*

[简体中文](#zh) ｜ [English](#en)

[![Qatlib API Docs](https://img.shields.io/badge/docs-Qatlib%20API-blue)](https://quantum-atlas-ai.github.io/qatlib/)

</div>

---

<a id="zh"></a>

## 简介

**QuantumAtlas** 用 [Lean 4](https://lean-lang.org/) 形式化量子计算与量子信息领域的基础数学结构、核心算法原语，以及代表性论文中的定理与复杂度分析。核心库 [Qatlib](https://github.com/quantum-atlas-ai/qatlib) 构建于 [`mathlib4`](https://github.com/leanprover-community/mathlib4) 与 [`Physlib`](https://github.com/leanprover-community/physlib) 之上；此外还有研究元数据、工程工具，以及按研究线分仓维护的形式化。

## 仓库

| 仓库 | 简介 |
| --- | --- |
| [qatlib](https://github.com/quantum-atlas-ai/qatlib) | 核心库：基于 Lean 4 的量子计算与量子信息形式化数学库 · [API 文档](https://quantum-atlas-ai.github.io/qatlib/) |
| [qatlib-metadata](https://github.com/quantum-atlas-ai/qatlib-metadata) | Qatlib 的结构化数学研究索引：论文原文的数学声明、可复用的 Lean 定理与整篇论文的覆盖情况 · [设计与工具文档](https://quantum-atlas-ai.github.io/qatlib-metadata/) |
| [qatlib-tools](https://github.com/quantum-atlas-ai/qatlib-tools) | Qatlib 的工程手册与可复用 Lean 工具（`qatlib-env`、`qatlib-retrieve`、`qatlib-forge`），也可用于其他 Lean 4 项目 · [在线手册](https://quantum-atlas-ai.github.io/qatlib-tools/) |
| [quantum-fluid-advantage](https://github.com/quantum-atlas-ai/quantum-fluid-advantage) | 量子流体优势研究线的 Lean 4 形式化 |
| [quantum-machine-learning](https://github.com/quantum-atlas-ai/quantum-machine-learning) | 量子机器学习研究线的 Lean 4 形式化 |
| [OracqVerify](https://github.com/quantum-atlas-ai/OracqVerify) | Oracq RIR 程序的 Lean 验证，含基于 Qatlib 的正确性与资源定理 |
| [armillary-lean](https://github.com/quantum-atlas-ai/armillary-lean) | Armillary 量子 LDPC 码具体实例的 Lean 形式化 |

## 使用与贡献

- 安装与使用：见 [Qatlib README](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/README.md#installation)。
- 报告问题或提交 Pull Request：见 [Qatlib 贡献指南](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CONTRIBUTING.md) 与 [Qatlib Tools 贡献指南](https://github.com/quantum-atlas-ai/qatlib-tools/blob/HEAD/CONTRIBUTING.md)。
- 引用 Qatlib：见 [CITATION.cff](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CITATION.cff)。
- 许可：以各仓库根目录的 `LICENSE` 文件为准。

---

<a id="en"></a>

## About

**QuantumAtlas** formalizes quantum computing and quantum information in [Lean 4](https://lean-lang.org/): foundational mathematical structures, core algorithmic primitives, and the theorems and complexity analyses of representative papers. The core library, [Qatlib](https://github.com/quantum-atlas-ai/qatlib), is built on [`mathlib4`](https://github.com/leanprover-community/mathlib4) and [`Physlib`](https://github.com/leanprover-community/physlib). Alongside it, the organization hosts research metadata, engineering tooling, and formalizations maintained as separate research-line repositories.

## Repositories

| Repository | Description |
| --- | --- |
| [qatlib](https://github.com/quantum-atlas-ai/qatlib) | The core library: a Lean 4 formal library for quantum computing and quantum information · [API docs](https://quantum-atlas-ai.github.io/qatlib/) |
| [qatlib-metadata](https://github.com/quantum-atlas-ai/qatlib-metadata) | Structured research metadata for Qatlib: mathematical claims from source papers, reusable Lean theorems, and per-paper coverage · [Design & tooling docs](https://quantum-atlas-ai.github.io/qatlib-metadata/) |
| [qatlib-tools](https://github.com/quantum-atlas-ai/qatlib-tools) | Engineering handbook and reusable Lean tooling for Qatlib (`qatlib-env`, `qatlib-retrieve`, `qatlib-forge`); also usable in other Lean 4 projects · [Handbook](https://quantum-atlas-ai.github.io/qatlib-tools/) |
| [quantum-fluid-advantage](https://github.com/quantum-atlas-ai/quantum-fluid-advantage) | Lean 4 formalizations for the quantum fluid advantage research line |
| [quantum-machine-learning](https://github.com/quantum-atlas-ai/quantum-machine-learning) | Lean 4 formalizations for the quantum machine learning research line |
| [OracqVerify](https://github.com/quantum-atlas-ai/OracqVerify) | Lean verification for Oracq RIR programs, with Qatlib correctness and resource theorems |
| [armillary-lean](https://github.com/quantum-atlas-ai/armillary-lean) | Lean formalization of concrete Armillary quantum LDPC code instances |

## Use & contribute

- Installation and usage: see the [Qatlib README](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/README.en.md#installation).
- Issues and pull requests: see the contributing guides for [Qatlib](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CONTRIBUTING.en.md) and [Qatlib Tools](https://github.com/quantum-atlas-ai/qatlib-tools/blob/HEAD/CONTRIBUTING.en.md).
- Citing Qatlib: see [CITATION.cff](https://github.com/quantum-atlas-ai/qatlib/blob/HEAD/CITATION.cff).
- Licensing: see the `LICENSE` file at the root of each repository.
