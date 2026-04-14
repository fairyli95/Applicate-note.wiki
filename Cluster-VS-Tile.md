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

---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>是的，你理解方向是对的，但我帮你把**边界讲精确一点（这点在FA里很关键）**👇</p><hr><h1>🧠 一句话结论</h1><blockquote><p>✔ <strong>Tile处理路径主要是在GPU cluster内部完成的</strong><br>❗但<strong>不是“完全封闭”在cluster里</strong>，后面还会走到共享资源（L2 / NoC / DDR）</p></blockquote><hr><h1>🔥 一、Cluster 内部 vs 外部路径划分（重点）</h1><h2>🥇 Cluster 内部（你说的“功能路径”）</h2><p><img src="https://images.openai.com/static-rsc-4/Ow6QOlvIxmHV2K8BcdlWGTozFVqBVvlyi1BdVwY5rEtTKrSt4cfiMG7ZHT4kK-mPxpcGy48r_fjdQrmekLNHtWeUVFdXta7Qo96VMpZMNHdZXvB_gy_lQhh8GAyl3M9Uf5MOJBelQJC7uz440-TcexydzjiuNOAkpm_sqfCS80lhpmxqY44SruuPbibbP0YL?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/nwcT63hQ_KIDjL9sLtCM9XN8HONRbbY2EzE3j6Enux0LaW1viaNVyPVyteZ-JMml_LnjzKEDOULuyxmaClocRRaES0dAPmWlHQXTnHbkNeTGrZUErlxXzRmAukvCIncPBlFqv9tWwpNSL8Bsg7aa2av9-mpRmIae__Vx1RC394sYiyekWwnYGEZSALU6D63x?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/evST1rTjWxCNtbjqVm3WQN5KoMV5GZq7yXuxrLNYzz9IE6RPOsHq7s2zZJu3-2Z3HOAzD4uo9ZEGucwVFc42dt8tKcw5eJnlARxvqzM6ltqkhS_v5Yb9wxvzrm6lbk92wGzw41vhhQpySwSTq8BnbAbSmCHAgqD6iNYSG_bqOT3aEpS7YIMLjTGf058YGeKn?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/8KIkqmp9O51xC9hc8mppQaTXnO5IoRVu22b_F9-9DaLshKJ2CgIeY5S9nj9t7X8vQFl1-m9M1eRpr5Xa_NMQKqYiEFcT02Ym0ymCegF9fkCf_wB0Egz5jEAwZuL-lHJmXNhDkGIYwWQsLQEDptF6DBuszhLMChk_xPdFJOocw_BznI2qRsOWK0SFif539rDk?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/o6pZQO25RQnU-P1EylydskcW4CdzMgitZEAuKZzxI7KMBvZEeK5zF6KIqWvKO5w8fXS69AWc8UjigzfD5Ed-XYXoH2KIeHDU3fX6xy0m3dVMaeW7_9sqPJplEhRrArV8WZnychhKyYyx8zYqqS1t0Mk7Unt2v5DWl3sY0kj7nSbcOA3oUkQw4_L_ZKNeC_me?purpose=fullsize" alt="Image"></p><h3>✔ 完全在 cluster 内的模块：</h3><pre><code class="language-text">Shader Core（算像素）
↓
Tile Buffer（SRAM，本地）
↓
Local Interconnect（cluster内部互连）
↓
Render Backend（ROP/Blend）
</code></pre><p>👉 ✔ <strong>这里就是你说的“tile处理功能路径”</strong></p><hr><h1>🥈 Cluster 边界之后（共享路径）</h1><h3>一旦 tile 要“落地”（写 framebuffer）：</h3><pre><code class="language-text">Cluster
  ↓
L2 Cache（共享）
  ↓
NoC（片内互连）
  ↓
DDR Controller
  ↓
DDR（framebuffer）
</code></pre><hr><h1>🎯 二、关键理解（非常重要）</h1><hr><h2>✔ Tile“生成”在 cluster 内</h2><p>👉 包括：</p><ul><li><p>shader计算</p></li><li><p>tile buffer写入</p></li><li><p>blending</p></li></ul><hr><h2>❗ Tile“最终数据”会离开 cluster</h2><p>👉 去：</p><ul><li><p>L2</p></li><li><p>DDR</p></li></ul><hr><h1>🔥 三、为什么这个划分对你case很关键</h1><p>你现在的问题是：</p><blockquote><p><strong>tile内部数据已经“长歪了”</strong></p></blockquote><hr><h2>👉 那说明什么？</h2><pre><code class="language-text">错误发生在：
cluster内部（tile buffer阶段）
</code></pre><p>而不是：</p><pre><code class="language-text">L2 / DDR / display
</code></pre><hr><h1>🎯 四、用你的现象反推路径位置</h1><p>你观察到：</p><ul><li><p>✔ tile边界清晰</p></li><li><p>✔ tile内部图案被破坏</p></li><li><p>✔ 每个tile都有问题</p></li></ul><hr><h2>👉 推断：</h2><h3>✔ Shader是对的</h3><p>因为：</p><ul><li><p>还有“图案”</p></li></ul><hr><h3>✔ 错误发生在：</h3><blockquote><p>🔥 <strong>Tile Buffer / Cluster内部数据路径</strong></p></blockquote><hr><h2>❌ 不太可能是：</h2>
模块 | 原因
-- | --
L2 cache | 不会tile对齐
DDR | 更随机
Display | 不会改变内容结构

<hr><h1>🧠 五、Cluster内部再细分（高级定位）</h1><hr><h2>Cluster内部路径拆开👇</h2><pre><code class="language-text">Shader Output
   ↓
Crossbar / Interconnect
   ↓
Tile Buffer SRAM
   ↓
Read Back
   ↓
Blend / ROP
</code></pre><hr><h2>🎯 哪些地方会导致你这种现象？</h2><h3>🥇 Tile Buffer SRAM（最可疑）</h3><ul><li><p>读写时序</p></li><li><p>电源margin</p></li><li><p>ESD轻损伤</p></li></ul><hr><h3>🥈 Cluster内部互连（crossbar）</h3><ul><li><p>数据搬运错位</p></li></ul><hr><h3>🥉 ROP / Blend</h3><ul><li><p>数据组合错误</p></li></ul><hr><h1>🔥 六、你这个case的“最精确定位”</h1><p>结合你所有信息：</p><ul><li><p>单颗CPU</p></li><li><p>GPU才触发</p></li><li><p>tile结构</p></li><li><p>图案扭曲</p></li></ul><hr><p>👉 我给你一个工程级定位：</p><blockquote><p>🥇 <strong>Cluster内部 Tile Buffer + 其读写路径（SRAM marginal）</strong></p></blockquote><hr><h1>🧾 七、FA报告可以这么写（专业版）</h1><hr><blockquote><p>GPU采用cluster-based tile rendering架构，其中tile的生成与处理主要在cluster内部完成，包括shader计算、tile buffer存储及本地数据处理。本次失效表现为tile内部结构性失真，且边界与tile对齐，表明错误发生在cluster内部tile处理路径，而非后续的L2、NoC或DDR写回阶段。</p></blockquote><hr><h1>🔥 八、一句话帮你压轴</h1><blockquote><p><strong>Tile问题如果“带结构”，基本可以判定发生在cluster内部，而不是外部存储路径。</strong></p></blockquote><hr><h1>🚀 如果你要再往下（我可以帮你继续收敛）</h1><p>我可以帮你进一步做到：</p><p>👉 <strong>在cluster内部再区分：是SRAM cell、读路径、还是crossbar</strong></p><p>这个可以直接给设计团队“具体模块级怀疑点”。</p></body></html><!--EndFragment-->
</body>
</html>
