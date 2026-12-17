# Mingzhe Zhang (张明哲)

**AI Compiler / Compute Architecture / Kernel Optimization Engineer**  
📫 Contact: [simbazhang96@foxmail.com](mailto:simbazhang96@foxmail.com) · GitHub: [@mingzhe-compiler](https://github.com/mingzhe-compiler)

> Passionate about bridging deep learning models and heterogeneous silicon through **MLIR-based compiler infrastructure**, **hardware-aware graph & tile-level optimizations**, and **high-performance NPU kernel design**.

---

## 🎯 Core Competencies

- **End-to-End AI Compiler Toolchains**: Hands-on experience building production `ONNX / PyTorch → MLIR / IREE → NPU Backend` compilation pipelines, spanning graph-level optimizations down to tile-level hardware code generation.
- **Graph Optimization, Lowering & Kernel Fusion**: Deep expertise in operator lowering, `GraphOpt`, legalization, tiling, multi-operator fusion (`GEMM/GEMV + Epilogue/LUT`, `FlashAttention`, `MoE`), and quantized inference (`W8A8`, `W4A16`, `QDQ`) with systematic numerical debugging.
- **Hardware-Software Co-Design**: Strong command of tensor layout, on-chip memory hierarchy, tiling strategies, data types (`FP16/BF16/INT8/INT4`), double-buffering, multi-DMA prefetching, and multi-core synchronization across heterogeneous CPU-NPU architectures.
- **Systems Engineering & Open Source**: Solid C++/Python compiler engineering skills, pass-pipeline bisection & E2E accuracy triage, performance profiling tooling, and upstream contributions to **LLVM / MLIR / CIRCT / torch-mlir**.

---

## 💼 Work Experience

- **CIX Technology** · *AI Compiler & Kernel Optimization Engineer* (`2026.07 – Present`)
  - Developing an MLIR-based tile-level NPU compiler dialect, lowering pipeline, and multi-core execution infrastructure for **LLM & VLM** workloads.
  - Designing high-performance fused matrix/attention operator families (`FP16/BF16/W8A8/W4A16`), double-buffered multi-DMA pipelines, cross-core synchronization primitives, and hardware-trace profiling workflows.

- **Terapines Technology** · *AI Compiler Engineer (Edge AI Infra)* (`2024.04 – 2026.07`)
  - Built an end-to-end edge AI chip compilation toolchain (`ONNX / PyTorch → MLIR / IREE → Backend`), implementing custom NPU & `LinalgExt` operator dialects and lowering passes across pooling, reduction, normalization, activation, and quantization ops.
  - Developed and maintained `GraphOpt`, legalization, dialect conversion, and tiling passes addressing dynamic shapes, broadcasting, layout transformations, and constant folding; diagnosed deployment-side `QDQ` / scale / axis and `INT8` accuracy issues.
  - Enabled **100+ models** for end-to-end compilation and deployment across MVP and multi-model milestones while leading code reviews and cross-team issue resolution.

- **Confidential Research Institute** · *System Infrastructure Engineer (Smart Marine Infra)* (`2022.08 – 2024.04`)
  - Architected modular energy-management and PLC software frameworks decoupling control logic, dataflows, and configuration management.
  - Built remote O&M monitoring and log-diagnostics frameworks to improve observability, stability, and maintainability of complex edge systems.

- **Xiaomi** · *Camera Infrastructure Engineer (Camera Infra)* (`2021.03 – 2022.07`)
  - Developed Android Camera infrastructure and third-party adaptation frameworks, reducing multi-app customization costs by **~80%**.
  - Optimized third-party autofocus and QR-code scanning pipelines and built automated log-analysis tooling to accelerate root-cause triage.

---

## 🔬 Key Projects & Open-Source Contributions

### 1. Tile-Level NPU Compiler for LLM & VLM Workloads *(Ongoing)*
*93+ commits (90,395++ / 24,688--)*
- **Dialect & Multi-Core Lowering**: Extended tile-level MLIR dialect ops, TableGen definitions, and lowering passes (multi-core block scheduling, cross-block synchronization primitives, cross-block reduction folding, and multi-core build/test orchestration) across `FP16`, `BF16`, `INT8/UINT8` (`W8A8`), `INT4/UINT4` (`W4A16`), and vector-engine (`RVV`) targets.
- **Operator Fusion & Async Pipelines**: Engineered fused GEMM/GEMV and quantized MatMul operator families (`MatMul + Add/Mul/SiLU/GELU/LUT`, `MatMul + SiLU + RowMul`, grouped MatMul/MLP, MoE gating, and ViT `FlashAttention` / `PatchEmbed`), featuring Double-Buffering, Split-K, Dual-DMA prefetching, redundant barrier elimination, and fusion-aware on-chip buffer sizing.
- **Workload Enablement & Performance Tooling**: Delivered multi-core tile-level execution blocks for LLM prefill/decode, Mixture-of-Experts (MoE), and Vision Transformer (ViT) workloads; accelerated parallel verification suites and streaming hardware-trace-to-Perfetto conversion tools.

### 2. IREE-Based Edge AI Compilation & Deployment Toolchain
*185 commits (115,577++ / 46,839--) · 100+ Models Enabled*
- **Pluggable Compiler Architecture**: Built an extensible IREE plugin backend lowering high-level model IR progressively to target hardware executables, covering HAL extensions, custom tensor type refactoring, and target NPU dialect infrastructure.
- **Operator Lowering & Tiling**: Implemented comprehensive operator verification, decomposition, generalization, dialect conversion, and `TilingInterface` passes to improve real-world model compilation pass rates and system robustness.
- **Systematic E2E Debugging**: Established end-to-end triage workflows using IR dumps, pass-pipeline bisection, and single-op / layer-by-layer numerical alignment to pinpoint compilation failures and quantization accuracy regressions.

### 3. MAGIC — Heterogeneous Graph Algorithm Compiler
*23 commits (4,278++ / 807--)*
- Participated in building a graph-algorithm compiler framework from scratch, developing the CLI driver (`magic-compile`), dynamic frontend adaptation mechanism, analytical cost model, and multiple operator lowering passes.
- Completed backend adaptation and end-to-end compilation pipeline bring-up for heterogeneous accelerators including **Tenstorrent**.

### 4. Upstream Open-Source Contributions (`CIRCT` / `torch-mlir` / `LLVM-MLIR`)
- **CIRCT** *(7 commits, 1,429++ / 126--)*: Contributed `Struct`/`Union` complex aggregate type support and pass enhancements (`Mem2Reg`, `SROA`, `Canonicalizer`, `Dedup`) for SystemVerilog synthesis/simulation, enabling Verilator verification for RISC-V (`E203`).
- **torch-mlir & LLVM/MLIR**: Contributed upstream patches fixing `MaxUnpool` and `BatchMatMul` lowering as well as constant-folding edge cases.

---

## 🛠️ Technical Stack

| Category | Core Technologies |
| :--- | :--- |
| **Languages & Engineering** | `C++` · `Python` · `CMake` · `Git` · `LLDB` · `FileCheck` · `Lit` · `Perfetto` |
| **Compiler Infrastructure** | `MLIR` · `LLVM` · `IREE` · `CIRCT` · `TableGen` · `Dialect Design` · `Pattern Rewrite` · `Dialect Conversion` · `Pass Pipeline` |
| **AI Toolchain & Kernel Opt** | `ONNX / PyTorch Deployment` · `LLM / VLM / MoE / ViT` · `Operator Fusion` · `Quantization (W8A8 / W4A16 / QDQ)` · `GraphOpt` · `Lowering` · `Tiling` · `E2E Accuracy Debug` |
| **HW/SW Co-Design** | `Memory Hierarchy & Layout` · `Double-Buffering & Multi-DMA` · `Split-K` · `Multi-Core Sync` · `RVV` · `CPU-NPU Heterogeneous Execution` |

---

## 🎓 Education

- **[Northeastern University](https://www.northeastern.edu/)**, Boston, USA — **M.S. in Electrical Engineering** (`2019 – 2020`, *Early Graduation*)
- **[Beijing University of Posts and Telecommunications](https://www.bupt.edu.cn/)**, Beijing, China — **B.Eng. in Internet of Things Engineering** (`2015 – 2019`)

---

<details>
<summary><b>🇨🇳 中文版简介（点击展开 / Click to expand）</b></summary>

<br>

### 张明哲 — AI编译器 / Compute Architecture / 算子优化工程师
📫 邮箱：[simbazhang96@foxmail.com](mailto:simbazhang96@foxmail.com)

#### 🎯 核心优势
- **AI编译器与深度学习工具链工程经验**：基于 MLIR / IREE 打通从前端模型（`ONNX / PyTorch`）到高层图优化、再到后端 Tile 级硬件代码生成的端到端（E2E）编译部署链路。
- **算子开发、图优化与高性能融合经验**：覆盖 Operator Lowering、`GraphOpt`、Legalize、Tiling、多算子融合（`GEMM/GEMV + Epilogue/LUT`、`FlashAttention`、`MoE`）及量化模型支持（`W8A8` / `W4A16` / `QDQ`）与端到端精度调试。
- **软硬件协同设计视角**：深入理解 Layout、片上存储层次（Memory Hierarchy）、Tiling 策略、数据类型（`FP16/BF16/INT8/INT4`）、Double-Buffering、多通道 DMA 预取与多核同步机制对异构 NPU 部署性能与稳定性的影响。
- **扎实工程功底与开源贡献**：熟练掌握 C++/Python 编译器 Pass 开发、复杂 Pipeline 二分定位与逐层对齐调试、性能 Trace 分析工具链建设，以及 `CIRCT` / `torch-mlir` / `LLVM-MLIR` 开源社区贡献。

#### 💼 工作经历
- **CIX Technology（此芯科技）** ｜ *AI编译器 & 算子优化工程师* ｜ `2026.07 – 至今`
  - 负责面向 **LLM / VLM** 大模型场景的 MLIR Tile 级 NPU 编译方言、Lowering Pass 与多核并行执行链路研发。
  - 设计与优化多精度/量化融合矩阵乘及注意力算子族（`FP16/BF16/W8A8/W4A16`）、双缓冲与多通道 DMA 异步流水线、跨核硬件同步机制及性能 Trace 分析工具。
- **Terapines Technology** ｜ *AI编译器工程师（Edge AI Infra）* ｜ `2024.04 – 2026.07`
  - 负责边缘 AI 芯片编译工具链开发，构建 `ONNX / PyTorch → MLIR / IREE → Backend` 的模型编译部署链路；实现后端自定义 NPU 方言与 `LinalgExt` 算子体系及 Lowering 能力（覆盖 Pooling、Reduce、Norm、Activation、Quant 等高频算子）。
  - 开发与维护 `GraphOpt`、Legalize、Conversion、Tiling 等核心 Pass，处理 Dynamic Shape、Broadcast、Layout 转换、Transpose Constant 等复杂边界问题；参与量化模型支持与精度分析（`QDQ`/scale/axis、激活精度、`INT8` 路径正确性）。
  - 支撑 **100+ 模型** E2E 编译与部署，推进 MVP 与多模型交付节点，承担代码评审、跨团队同步与问题闭环。
- **某重点科研院所（保密单位）** ｜ *系统基础设施工程师（智能船舶 Infra）* ｜ `2022.08 – 2024.04`
  - 设计智能船舶能量管理系统与 PLC 模块化软件框架，实现控制逻辑、数据流与配置管理解耦。
  - 搭建远程运维监控平台与日志诊断框架，提升复杂边缘系统的可观测性、稳定性与维护效率。
- **小米** ｜ *相机基础架构工程师（Camera Infra）* ｜ `2021.03 – 2022.07`
  - 负责 Android Camera Infra 开发与三方应用适配，构建相机客制化框架，降低多 APP 适配成本约 **80%**。
  - 优化三方 APP 对焦与扫码链路，开发自动化日志分析工具，显著提升问题定位效率与用户体验。

#### 🔬 核心项目与开源贡献
- **面向 LLM / VLM 的 Tile 级 NPU 编译器** *（进行中 · 93+ commits, 90,395++ / 24,688--）*
  - **方言与多核基础设施**：设计与扩展 Tile 级 MLIR Dialect、TableGen 定义及 Lowering Pass（多核调度、跨块同步原语、跨块归约折叠及多核构建验证体系），支持 `FP16`、`BF16`、`INT8/UINT8 (W8A8)`、`INT4/UINT4 (W4A16)` 多精度量化算子及 `RVV` 向量引擎协同。
  - **算子融合与异步流水线**：构建融合 GEMM/GEMV 与量化 MatMul 算子族（`MatMul + Add/Mul/SiLU/GELU/LUT`、Grouped MatMul/MLP、MoE Gating、ViT `FlashAttention` / `PatchEmbed`），实现 Double-Buffering、Split-K、双通道 DMA 预取、冗余同步屏障消除与片上缓存自适应分配。
  - **大模型使能与性能工具**：交付面向 LLM Prefill/Decode、MoE 与 ViT 的多核 Tile 级核心模块；优化并行测试编译速度与流式硬件 Trace 转 Perfetto JSON 性能分析工具。
- **基于 IREE 的边缘 AI 编译与部署工具链** *（185 commits, 115,577++ / 46,839-- · 支撑 100+ 模型）*
  - 构建插件化 AI 编译后端框架，支持模型从高层 IR 逐步 Lower 到硬件可执行表示，覆盖 HAL 层扩展、自定义张量类型重构与后端算子框架建设。
  - 实现多类算子 Lowering、Verify、Decompose、Generalize、Conversion 与 `TilingInterface`，大幅提升真实模型编译通过率与系统稳定性。
  - 负责端到端 Debug 体系：通过 IR Dump、Pass Pipeline 二分定位、单算子/逐层数值对齐高效解决模型编译失败与量化精度问题。
- **MAGIC 异构图算法编译器** *（23 commits, 4,278++ / 807--）*
  - 参与从 0 到 1 构建图算法编译器框架，开发驱动工具（`magic-compile`）、动态前端适配机制、Cost Model 核心算法及多个算子 Lowering Pass，完成 **Tenstorrent** 等异构后端基础链路适配。
- **CIRCT / MLIR 开源社区贡献**
  - **CIRCT** *（7 commits, 1,429++ / 126--）*：贡献 `Struct`/`Union` 复杂类型支持及 `Mem2Reg`、`SROA`、`Canonicalizer`、`Dedup` 等 Pass 优化，支持 RISC-V `E203` 的 Verilator 仿真验证。
  - **torch-mlir / LLVM**：参与上游社区 PR，修复 `MaxUnpool`、`BatchMatMul` Lowering 及常量折叠等问题。

#### 🎓 教育背景
- **美国东北大学（Northeastern University）** ｜ 电气工程 ｜ 硕士 ｜ `2019 – 2020`（提前毕业）
- **北京邮电大学** ｜ 物联网工程 ｜ 本科 ｜ `2015 – 2019`

</details>
