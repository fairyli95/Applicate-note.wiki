### 2.20 [12/15] <2.3> 关于 L2 缓存丢失时的 **critical word first** 和 **early restart** 技术的使用

2.20 [12/15] <2.3> Consider the usage of critical word first and early restart on
L2 cache misses. Assume a 1 MB L2 cache with 64-byte blocks and a refill path
that is 16 bytes wide. Assume that the L2 can be written with 16 bytes every 4
processor cycles, the time to receive the first 16 byte block from the memory controller is 120 cycles, each additional 16 byte block from main memory requires 16
cycles, and data can be bypassed directly into the read port of the L2 cache. Ignore
any cycles to transfer the miss request to the L2 cache and the requested data to the
L1 cache.
a. [12] <2.3> How many cycles would it take to service an L2 cache miss with
and without critical word first and early restart?
b. [15] <2.3> Do you think critical word first and early restart would be more
important for L1 caches or L2 caches, and what factors would contribute to their
relative importance?


#### 问题描述

假设有一个 **1 MB L2 缓存**，每个缓存块大小为 **64 字节**，并且 **重填路径** 宽度为 **16 字节**。假设 L2 缓存可以每 **4 个处理器周期** 写入 **16 字节**，从 **内存控制器** 接收第一个 **16 字节块** 需要 **120 个周期**，每接收一个额外的 **16 字节块** 需要 **16 个周期**，并且数据可以直接绕过并进入 L2 缓存的读端口。忽略将未命中请求传输到 L2 缓存，以及请求数据传输到 L1 缓存的周期。

#### (a) 部分：**有无 critical word first 和 early restart 的 L2 缓存未命中服务所需周期数**

**目标**：  
计算在 L2 缓存未命中的情况下，分别采用和不采用 **critical word first** 和 **early restart** 的情况下，所需的周期数。

##### 步骤：

1. **不使用 critical word first 和 early restart 的情况：**
   - L2 缓存未命中时，首先会从主存读取数据，**第一个 16 字节块** 需要 **120 个周期**。
   - 每个后续的 **16 字节块** 需要 **16 个周期**。
   - 在写回 L2 时，写入 **16 字节** 需要 **4 个周期**。

2. **使用 critical word first 和 early restart 的情况：**
   - **Critical Word First**：这意味着缓存会优先将请求的数据块中的 **关键字**（即程序需要的数据）先返回，而不是等到整个数据块都填充完成。这样可以减少数据访问延迟。
   - **Early Restart**：在数据块的 **关键字** 完成之后，缓存会立刻开始提供数据，甚至在整个数据块加载完毕之前。

##### 计算：

- **没有 critical word first 和 early restart：**
  - 第一个 16 字节块：**120 个周期**（从内存控制器接收）
  - 后续每个 16 字节块：**16 个周期**（每个块从主存中接收）
  - 写入 L2 缓存：每个块需要 **4 个周期**
  - 总周期数 = **120 + (n-1) * 16 + n * 4**（其中 n 是数据块数量）

- **使用 critical word first 和 early restart：**
  - 数据一旦接收到，**关键字** 会立即返回，而其余数据会在后续的周期内到达。
  - **Critical Word First** 会减少等待时间，因此总周期数相对较低。
  - **Early Restart** 会在数据加载完成后即刻提供访问。

**答案**：
- **没有使用**：大概需要 **120 + (n-1) * 16 + n * 4** 周期。
- **使用 Critical Word First 和 Early Restart**：大致周期数会减少，具体取决于关键字的优先传输，通常会比不使用时要少一些。

---

#### (b) 部分：**critical word first 和 early restart 对 L1 缓存还是 L2 缓存更重要？以及影响其重要性的因素**

**目标**：  
讨论 **critical word first** 和 **early restart** 在 **L1 缓存** 和 **L2 缓存** 中的相对重要性，以及哪些因素会影响它们的重要性。

##### 讨论：

1. **L1 缓存 vs L2 缓存**：
   - **L1 缓存**：L1 缓存位于 CPU 内部，通常访问速度非常快，但容量较小。由于其容量有限，L1 缓存主要用于存储最频繁访问的数据。
   - **L2 缓存**：L2 缓存容量更大，通常在 CPU 和主存之间起到桥梁作用。L2 缓存的延迟通常比 L1 缓存更高，但它的容量允许更大的数据存储和缓存。

2. **Critical Word First 和 Early Restart 对 L1 缓存的重要性**：
   - 对于 L1 缓存，**Critical Word First** 可能并不显著，因为 L1 缓存的访问速度较快，延迟较短，因此即使数据块的其他部分还在传输，也不会对总体性能产生较大影响。
   - **Early Restart** 可能也不如 L2 缓存那样重要，因为 L1 缓存已经足够小和快速，能尽快提供数据。

3. **Critical Word First 和 Early Restart 对 L2 缓存的重要性**：
   - 对于 L2 缓存，由于其较大的容量和较高的延迟，**Critical Word First** 和 **Early Restart** 能够显著减少未命中的访问延迟，尤其是在从主存读取大量数据时。这对于减少内存访问的总体延迟非常重要。
   - L2 缓存的 **Early Restart** 可以确保一旦关键字就绪，访问可以立即开始，而不必等到完整的数据块加载完毕，从而优化了数据的传输速度。

##### 影响因素：

1. **访问模式**：如果应用程序的内存访问模式非常顺序和局部性强，L1 缓存的命中率会很高，那么 **Critical Word First** 和 **Early Restart** 的优化可能就不那么显著。但对于 L2 缓存，当访问模式较为随机或跨越较大的内存块时，这些优化会显著降低延迟。
2. **缓存容量和延迟**：L2 缓存相较于 L1 缓存，具有更大的容量和更高的访问延迟，因此优化其访问延迟变得更为重要。
3. **数据大小**：当缓存必须从主存加载大量数据时，使用 **Critical Word First** 和 **Early Restart** 可以减少从主存到缓存的数据传输延迟，尤其是当数据块很大时。

**结论**：
- **Critical Word First** 和 **Early Restart** 对 **L2 缓存** 的优化效果更为显著，尤其是在处理大规模数据时，可以显著减少延迟。
- 对于 **L1 缓存**，这两种优化的影响较小，因为 L1 缓存本身的速度已经非常快，缓存命中率较高，不太需要这些优化。
