**Cluster（或 Shader Cluster / Shader Processor / Shader Core）** 是现代移动 GPU（尤其是 Qualcomm Adreno 和 ARM Mali）中**最核心的并行处理单元**。

它不是一个单独的“核心”，而是 GPU 内部**高度独立、可并行工作的子模块**，专门负责执行着色器（Shader）代码。

### 1. 基本定义与层级关系

在移动 GPU 架构中，GPU 的层级通常是这样的（从大到小）：

- **GPU 整体**（整个 Adreno X1 / Mali-G78 等）
- **Shader Cluster / Shader Processor / Shader Core**（这就是你说的 Cluster）
- **内部执行单元**（ALU、Texture Unit、Scheduler 等）

**Shader Cluster / Shader Processor（SP） / Shader Core** 的本质是：
- 一个**半独立的小 GPU**，里面有自己的指令缓存、寄存器文件、执行单元、本地内存（Tile Buffer / GMEM）、纹理单元等。
- 它可以**独立接收、执行、完成一个或多个 Tile** 的渲染任务。
- 多个 Cluster 并行工作，从而实现高吞吐量。

### 2. Qualcomm Adreno 中的 Shader Processor（SP）

Adreno GPU 是以 **Shader Processor (SP)** 为基本构建单元的：

- 一个完整的 Adreno GPU 由 **多个 SP** 组成（例如 Adreno X1 有 6 个 SP）。
- 每个 SP 又包含 **2 个 uSPTP（Micro Shader Processor Texture Processor）**。
- 每个 uSPTP 里面有：
  - 128 个 FP32 ALU（或更多）
  - 独立的 Texture Unit + L1 Texture Cache
  - Scheduler Partition（指令调度器）
  - Local Buffer / GMEM（这就是 Tile Buffer！）

**关键点**：每个 SP 都有自己独立的 **Local Buffer / GMEM**（片上高速内存），专门用来存放当前正在处理的 Tile 的颜色、深度、MSAA 等数据。

<img width="2521" height="1387" alt="image" src="https://github.com/user-attachments/assets/131f8b8c-606f-41f0-be20-bb0d07fd4d85" />


<img width="806" height="540" alt="image" src="https://github.com/user-attachments/assets/13dac8a5-f8cf-46f1-94d2-83f9df06ecf8" />





（上图是 Adreno X1 的完整架构图，清晰看到 6 个 SP，每个 SP 里面又有多个 uSPTP 和 Local Buffer）

### 3. ARM Mali 中的 Shader Core

Mali GPU 直接把这个单元叫做 **Shader Core**（有时也称为 Shader Cluster）。

- 一个 Mali GPU 可以有 **多个 Shader Core**（从 1 个到 32 个不等）。
- 每个 Shader Core 包含：
  - Execution Engine（执行引擎）
  - Texture Unit
  - Tile Buffers（片上 Tile 内存）
  - 独立的线程调度和消息传递系统

在 Tile-Based Rendering 中，**每个 Shader Core 一次只处理一个 16×16 或 32×32 的 Tile**，处理完后再切换下一个 Tile。


<img width="299" height="168" alt="image" src="https://github.com/user-attachments/assets/f3a78b09-5e0b-4136-ad42-f8805d06c82b" />
<img width="1027" height="633" alt="image" src="https://github.com/user-attachments/assets/446a584d-135c-43b9-83f2-d3db3856a7b3" />




（上图是 Mali Shader Core 的典型内部结构和多 Shader Core 布局）

### 4. 为什么“某个 Cluster 出问题”会导致局部 Tile 异常？

因为在 **Tile-Based Rendering** 流程中：

1. GPU 先把屏幕切成很多小 Tile。
2. 驱动/硬件把这些 Tile **分配给不同的 Shader Cluster** 并行处理。
3. 每个 Cluster 只负责自己分配到的 Tile，使用自己内部的 Local Buffer / GMEM 进行渲染。

如果**某个 Cluster** 出现问题（比如 Setup/Hold Violation、Tile Buffer 压力过大、电源 droop、温度不均、硬件老化等），就会出现以下现象：

- **只有该 Cluster 负责的 Tile 区域** 出现 artifact（规则点阵扭曲、波纹、揉皱）。
- 其他 Cluster 负责的区域完全正常。
- 不同 Tile 的扭曲程度可能略有差异（因为分配给同一个 Cluster 的不同 Tile 仍有轻微的访问时机差异）。

这和你观察到的“**规则结构还在，但被系统性扭曲，且每个 Tile 不完全一样**”的特征高度吻合。

**总结**：
- **Shader Cluster / Shader Processor / Shader Core** 是移动 GPU 中**真正干活的最小独立单元**。
- 它既有自己的计算能力，也有自己专属的 **Tile Buffer**（GMEM）。
- 一旦某个 Cluster 的时序（Setup/Hold）、电源、或 Buffer 出现问题，就会只影响它负责的 Tile 区域，形成你看到的**局部但规则的扭曲 artifact**。

这也是为什么我们在排查时特别强调“**某个 Cluster 的 Tile 出问题**”的可能性远高于全局 SRAM margin。

如果你能告诉我具体的 GPU 型号（例如 Adreno 740 / X1、Mali-G78、G77 等），我可以给你更精确的该型号 Cluster 数量、每个 Cluster 的 ALU 数、GMEM 大小等参数，以及针对性的排查建议。需要吗？