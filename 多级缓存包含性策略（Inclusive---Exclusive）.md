
### —— Intel 与 Apple 架构的实现与考量

---

### 1️⃣ 基础概念对比

| 策略类型 | 含义 | 优点 | 缺点 |
|-----------|-------|------|------|
| **Inclusive** | 上层缓存的数据一定也存在于下层缓存（例如 L3 ⊇ L2 ⊇ L1） | ✅ 一致性协议简单<br>✅ snoop 范围可快速裁剪<br>✅ 可直接判断“L3 无 → 上层无” | ❌ 缓存空间冗余<br>❌ 有效容量较小 |
| **Exclusive** | 各层缓存数据互不重叠（L3 ∩ L2 = ∅） | ✅ 最大化总缓存容量<br>✅ victim 机制减少重复数据 | ❌ 一致性复杂<br>❌ 需更多目录/snoop filter |
| **Non-Inclusive / Victim** | 不强制包含，部分互斥 | ✅ 在容量与一致性之间折中 | ❌ snoop/filter 实现较复杂 |

---

### 2️⃣ Intel 与 Apple 的策略演进

| 厂商 / 架构 | 策略 | 设计目标与考量 |
|--------------|--------|----------------|
| **Intel（Nehalem → Haswell）** | **Inclusive L3** | - 每个核心有独立 L1/L2，L3 共享且包含全部副本<br>- 优点：简化 snoop，一致性消息更少<br>- 适合核心数较少的架构（≤8核） |
| **Intel（Skylake-SP / Xeon Scalable）** | **Non-Inclusive / Victim L3** | - 为应对多核扩展和带宽瓶颈<br>- L3 不再保存所有上层副本，只缓存部分被替换行<br>- 提升容量利用率，减小冗余<br>- 依赖更复杂的目录机制与 snoop filter |
| **AMD（Zen 系列）** | **Mostly Exclusive / Victim L3** | - L2 和 L3 多为互斥<br>- 提升有效容量并降低 miss penalty |
| **Apple（M1/M2/M3 系列）** | **Exclusive SLC（System Level Cache）** | - SLC 服务 CPU、GPU、NPU 等异构单元<br>- 不与 CPU L2 重叠（互斥）<br>- 最大化片上缓存利用率<br>- 依赖 mesh + snoop filter 管理一致性 |
| **ARM / big.LITTLE SoC** | **混合策略（架构依赖）** | - 依据能耗、容量、延迟平衡选择<br>- 有的实现为 inclusive，有的为 exclusive |

---

### 3️⃣ 为什么选择不同策略？

| 设计考量 | Inclusive 的优势 | Exclusive 的优势 |
|-----------|-------------------|-------------------|
| **一致性实现** | 简化 snoop，L3 目录可裁剪广播范围 | 需目录/snoop filter 辅助，但能减少流量 |
| **容量效率** | 重复数据多，有效容量较小 | 无冗余数据，总缓存容量更大 |
| **可扩展性** | 不适合大核数（广播量激增） | 可扩展性强，但需复杂协议 |
| **能耗与带宽** | snoop 简单但广播代价高 | 更少广播，更好能效 |
| **异构系统（CPU+GPU）** | 不适用 | Exclusive 更灵活，可服务多单元共享数据 |

---

### 4️⃣ Apple SLC 的特点（System Level Cache）

- 位于所有 CPU cluster 与 GPU/NPU 之下  
- **Exclusive 策略**：SLC 不保存 L2 的副本，而保存被替换出的行（victim 行）  
- 提供跨 IP 的共享数据通路  
- SLC 通过 **mesh fabric + snoop filter** 维护一致性，而非简单广播  
- 优点：提升系统带宽与片上命中率  
- 缺点：实现复杂，一致性延迟略高  

> 🔍 逆向工程与学术研究（如 Apple M1/M2 拆解报告）均确认 SLC 与 CPU 缓存互斥，用于 GPU/CPU 共享数据缓冲区。

---

### 5️⃣ Intel 的策略变化（以 Skylake 为界）

- **Nehalem–Broadwell**：  
  - L3 inclusive → L3 可快速判断哪些核有副本  
  - 优势：简单 snoop  
  - 缺陷：每核 L2 变大时浪费空间明显  

- **Skylake-SP 以后**：  
  - 改为 **non-inclusive / victim**  
  - 每个 L3 slice 带独立目录，用于追踪缓存行位置  
  - Snoop 精度高、带宽利用率提升  
  - 一致性依赖目录而非包含性  

---
## 私有写回缓存的写失效（Write-Invalidate）一致性协议

### 1. 缓存一致性操作

当总线上出现 **失效（invalidate）** 或 **写未命中（write miss）** 时：  

- 拥有该缓存块副本的其他核心的 **私有缓存** 将其 **置为无效**。  
- 对于 **写回缓存（write-back cache）** 的 **写未命中**：  
  - 如果该块在某个私有缓存中是 **独占（exclusive）** 状态，则该缓存 **写回** 数据。  
  - 否则，数据可从 **共享缓存** 或 **主存** 中读取。  

---

### 2. 单个私有缓存块的状态转换

#### 协议概述

- **缓存状态** 用 **圆圈** 表示：  
  - 本地处理器访问且 **无需状态转换** 时，在圆圈下方用括号标注。  
- **触发状态变化的操作** 标注在 **箭头上**。  
- **总线动作**（bus action）在状态转换箭头上用 **粗体** 标出。  
- 协议假设当缓存中所有副本都 **干净** 时，**内存或共享缓存** 可提供读未命中数据。  

#### 状态类型

| 状态 | 描述 |
|------|------|
| **Invalid（无效）** | 缓存中无有效副本 |
| **Shared（共享，只读）** | 可能存在多个缓存副本，只允许读取 |
| **Exclusive（独占，可读写）** | 只有一个缓存拥有该块，可读写 |

---

#### 2.1 CPU发起的状态转换（图 5.6 左侧）

- **CPU 读命中** → 块有效时，无状态变化  
- **CPU 读未命中** → 在总线上发起读未命中请求，块可能变为 **共享** 或 **独占**  
- **CPU 写命中** →  
  - 若块为 **独占** 状态，可本地写  
  - 若块为 **共享** 状态，则在总线上发起 **失效（invalidate）**  
- **CPU 写未命中** → 在总线上发起写未命中请求，获取独占权限  

---

#### 2.2 总线发起的状态转换（图 5.6 右侧）

- **读未命中（Read miss）** →  
  - 若其他缓存块为 **独占** 状态，则转换为 **共享**  
  - 若块为 **共享** 状态，可继续保持共享  
- **写未命中（Write miss）** →  
  - 若其他缓存块为 **独占** 状态，该缓存 **写回** 并变为 **无效**  
  - 若块为 **共享** 状态，所有其他副本变为 **无效**  

---

### 3. 协议特性

1. **独占性**：  
   - 任意有效缓存块要么：  
     - 在一个或多个私有缓存中 **共享**，或  
     - 在某个缓存中 **独占**  
   - 转为 **独占状态** 需要在总线上发起 **写未命中或失效**  

2. **嗅探（Snooping）**：  
   - 图 5.7 灰色动作处理总线上的读/写未命中，实现 **嗅探机制**  

3. **内存一致性**：  
   - 共享状态的块在 **外层共享缓存（L2/L3）或内存** 中始终 **最新**  

4. **单核与多核区别**：  
   - 单核缓存：只需 **无效（Invalid）**、**有效/干净（Valid/Clean）**、**脏（Dirty）** 状态  
   - 多核缓存：额外需要 **失效操作（invalidate）** 以维护一致性  

---

### 4. 实现注意事项

- **操作原子性**：  
  - 协议假设操作 **原子**，如写未命中检测、总线获取和响应一次完成  
  - 实际上，读/写未命中可能 **非原子**，可能导致协议 **死锁**  
- **共享缓存**：  
  - 私有缓存的上层共享缓存（L2/L3）或内存  
  - 所有核心访问都通过这一层  

---

### 5. 总结

- **写失效协议**保证私有缓存间的一致性  
- **独占/共享状态**保证单写多读语义  
- **总线事务**同步缓存并更新共享内存  
- **原子性与总线仲裁**是多核实现的关键考虑


#### 6️⃣ 实现机制的对比

| 项目 | Inclusive L3 | Exclusive / Non-Inclusive |
|------|----------------|-----------------------------|
| **Snoop 方式** | 简单广播或基于包含信息裁剪 | 依赖目录或 snoop filter |
| **目录结构** | 可选（简单场景） | 必需（追踪行位置） |
| **带宽压力** | 大规模系统容易过高 | 通过过滤降低带宽占用 |
| **Cache 容量利用率** | 较低 | 更高（无冗余数据） |
| **典型应用场景** | 小核数 CPU、高性能单芯片 | 大核数 / 异构多处理器（如 Apple SoC） |

---

#### 7️⃣ 小结：策略选择逻辑

- **Inclusive → 简洁性优先**：当核心数较少、一致性协议希望快速响应时使用（如早期 Intel）
- **Exclusive / Non-Inclusive → 效率优先**：当核心多、缓存大或存在异构单元时使用（如 Apple、AMD、现代 Intel）
- **SLC 之所以可用 exclusive**：系统级缓存不用于简化 snoop，而是服务全系统共享，因此追求容量最大化更重要

---

#### 8️⃣ 参考与来源

- Intel: *Nehalem Architecture Overview*, *Intel® Xeon® Processor Scalable Family Architecture*  
- AMD: *Zen Core Microarchitecture* Whitepaper  
- Apple: *Apple Silicon Reverse Engineering* (M1/M2 SLC Analysis, AnandTech, academic reports)  
- ARM Research: *Cache inclusion properties and side-channel implications*  
- HPC & Microarchitecture textbooks / ISCA papers (2020–2024)

---

> 💡 总结一句话：  
> **L3 要负责一致性 → 倾向 inclusive；SLC 要负责容量与共享 → 倾向 exclusive。**

---
### 基本实现技术（Basic Implementation Techniques）

### 1️⃣ 总览
在多核系统中，实现 **Invalidate 协议（失效协议）** 的关键在于使用 **总线（bus）或广播介质（broadcast medium）** 来分发失效操作。  
该协议确保：当某个核写入共享数据时，其他核的副本必须被失效以维持一致性。

---

#### 2️⃣ 典型总线失效机制

#### ➤ 处理器与总线交互
- 每个处理器（core）通过总线访问共享内存或外层缓存（例如 Intel i7 的 L3）。
- 当某个核心执行写操作时：
  1. 该核心需获得总线访问权；
  2. 将目标地址广播（invalidate）到总线上；
  3. 所有处理器**snoop（监听）**该地址；
  4. 若发现该地址存在于本地缓存中，则**将其对应 cache line 标记为无效（Invalid）**。

---

#### 3️⃣ 并发写入与序列化

- 若多个核心同时尝试写入共享块：
  - 他们会争夺总线访问权；
  - **总线仲裁（bus arbitration）**保证一次仅一个核心成功；
  - 成功者的写操作导致其他核心的副本被失效；
  - 写入同一块的竞争因此被**自动序列化（serialized）**。

📘 **隐含意义**：  
一次写入必须等待获得总线访问权后才算“完成”。

---

#### 4️⃣ 写回缓存（Write-back Cache）与数据查找

##### ➤ Write-through 缓存：
- 每次写都会更新主存；
- 所以主存始终保持最新数据；
- 缺点是带宽消耗大。

##### ➤ Write-back 缓存：
- 写入仅更新缓存，不立即写入主存；
- 最新数据可能在某个私有缓存（L1/L2）中；
- 需通过 **snooping** 查找拥有“最新副本”的核心；
- 如果发现 dirty（脏）副本，则该核心：
  - **提供数据给请求方**；
  - **中止主存（或 L3）的访问请求**。

🧩 优势：降低内存带宽需求 → 支持更多、更快的核心。  
现代所有多核处理器（Intel、AMD、Apple）都在外层缓存（如 L2/L3）使用 **write-back 策略**。

---

#### 5️⃣ snooping 的实现与状态跟踪

- **普通 cache tag** 可用于 snooping；
- **valid bit（有效位）** 用于实现 invalidate；
- **dirty bit（脏位）** 表示该块已修改但未写回；
- 为判断是否共享，可添加 **shared bit（共享标志位）**。

#### 状态机简化版
| 状态 | 描述 | 写入行为 |
|------|-------|-----------|
| Invalid | 无效行 | 需从内存或其他核心读取 |
| Shared | 被多个核心共享 | 写时需广播 invalidate |
| Exclusive / Modified | 唯一副本 | 可直接写，无需广播 |

📗 写共享块 → 发出 invalidate → 转为 Exclusive。  
📘 若另一核后续请求该块 → 转为 Shared。

---

#### 6️⃣ 降低 snooping 干扰的优化

由于 snooping 需要持续检查 cache tag，会影响正常访问性能。  
常见两种优化方案：

| 方法 | 机制 | 优点 |
|------|------|------|
| **Duplicate Tags（标签复制）** | 建立 tag 副本供 snoop 查询 | 减少与正常访问冲突 |
| **Directory-based Coherence（基于目录的一致性）** | 在 L3 建立目录，追踪哪些核拥有副本 | 精确发送 invalidate，减少广播量 |

---

#### 7️⃣ Directory 与 Inclusion 的关系

- 若使用 **目录机制（directory protocol）**，需要知道哪些核心拥有数据副本；
- 为此，L3 必须能够追踪所有 L1/L2 的内容；
- 即：**L3 必须是 Inclusive（包含性缓存）**。

> 📘 含义：  
> 若某块存在于任何 L1/L2 中，则它必定也存在于 L3。  
> 因此，目录信息可直接维护在 L3 中。

---

#### 8️⃣ 小结

| 主题 | Write-through | Write-back |
|------|----------------|-------------|
| **主存是否最新** | 是 | 否 |
| **查找最新数据** | 主存 | snooping 找 dirty 块 |
| **带宽占用** | 高 | 低 |
| **一致性协议复杂度** | 低 | 高 |
| **现代实现** | 很少使用 | 几乎全部采用 |

---

#### 9️⃣ 机制层逻辑总结图（文字版）

<img width="512" height="221" alt="image" src="https://github.com/user-attachments/assets/b27e3f6c-5569-4270-a2fd-22973c176a39" />

---

#### 🔍 关键要点回顾

- **Invalidate 协议依赖广播介质**：所有核心通过总线或互连 snoop。
- **写入共享数据 → 必须先 invalidation → 才能独占写**。
- **Write-back + Snooping** 是现代一致性机制的核心组合。
- **L3 inclusion** 是 directory-based coherence 的实现前提。

---

> 💡一句话总结：
>
> **Snooping 协议依赖广播总线实现失效；当扩展到多核时，为减少广播流量，引入目录机制——此时 L3 必须为 inclusive。**

---
## Cache Coherence Protocols and Implementation Techniques

#### 1. Basic Implementation of Invalidation Protocol

在多核系统中，实现基于**失效（Invalidate）协议**的缓存一致性机制的关键在于：
- 使用 **Bus** 或其他广播介质进行失效操作；
- 各个处理器核心通过**嗅探（Snoop）**总线上的地址变化来检测是否需要失效自身的缓存块。

##### 总线型失效协议流程
1. 当某个核心需要写一个共享块时：
   - 必须先获得总线访问权；
   - 在总线上广播该地址；
   - 所有核心都“嗅探”总线，如果发现该地址在自己的缓存中，则将其**标记为Invalid**；
2. 如果两个核心同时写同一块数据，总线仲裁保证操作被序列化；
3. 当写入共享数据时，只有在获取总线访问权后写入才真正完成。

该机制保证了对同一缓存块的访问被序列化，无论通过总线仲裁还是目录控制。

---

#### 2. Snooping in Write-back Caches

对于 **写回缓存（Write-back Cache）**，一致性维护更为复杂：
- 最新数据可能存在于某个核心的私有缓存中；
- 为此，每个核心的缓存控制器都需**嗅探所有总线地址**；
- 若发现自己拥有该块的脏副本，则：
  - 响应读请求；
  - 向请求方提供数据；
  - 并取消原本从内存或L3的访问。

##### 优势
- 降低内存带宽压力；
- 支持更多、更快的核心；
- 因此所有多核处理器在外层缓存（L3及以上）都采用写回策略。

---

#### 3. Tracking Shared State

为了减少不必要的总线操作（如冗余的Invalidate）：
- 每个缓存块除了 **Valid Bit**、**Dirty Bit** 外，还增加一个 **Shared Bit**；
- 当写入共享块时：
  - 在总线上广播Invalidate；
  - 并将该块标记为Exclusive；
  - 后续写入无需再次广播。

这种拥有唯一副本的核心称为该块的 **Owner**。  
当其他核心请求该块时，Owner 会将状态改回 Shared。

---

#### 4. Snooping vs Directory

所有总线事务都需要检查缓存标签，这可能干扰处理器自身的访问。优化方式包括：

| 方法 | 机制 | 优点 |
|------|------|------|
| **Duplicated Tag Array** | 复制一份缓存标签，snoop 操作访问副本 | 减少主标签访问冲突 |
| **Directory Protocol (在L3)** | L3 中维护目录，记录每个块被哪些核心共享 | 精确定向失效，减少广播 |
| **前提条件** | L3 必须是 **Inclusive Cache** | 保证 L1/L2 中存在的块一定在 L3 中 |

> Inclusion Property:  
> 若某块存在于 L1/L2，则 L3 必须也有该块副本。  
> 这样 L3 的目录就能准确追踪全局状态。

---

#### 5. Example of Snooping Protocol (MSI Model)

一个典型的 **Snooping Cache Coherence Protocol**（如 MSI）通过每个核心内的有限状态机（FSM）实现，核心状态如下：

| 状态 | 含义 |
|------|------|
| **Modified (M)** | 本地已修改，唯一副本 |
| **Shared (S)** | 多核共享，未修改 |
| **Invalid (I)** | 无效副本 |

每个核心的 FSM 同时响应两类事件：
- **来自核心内部的访问请求（Read/Write Hit/Miss）**
- **来自总线上的外部请求（Read Miss, Write Miss, Invalidate）**

| 请求来源 | 当前状态 | 操作类型 | 行为说明 |
|-----------|-----------|------------|-----------|
| **Processor: Read Hit** | S/M | Normal | 从本地读 |
| **Processor: Read Miss** | I | Miss | 向总线发出读请求 |
| **Processor: Write Hit (S)** | S | Coherence | 发出Invalidate，转为Exclusive |
| **Processor: Write Miss (I)** | I | Miss | 发出写请求至总线 |
| **Bus: Read Miss** | M | Coherence | 提供数据并写回主存，转为Shared |
| **Bus: Invalidate / Write Miss** | S/M | Coherence | 失效或写回本地缓存块 |

该协议逻辑可扩展出 **MESI / MOESI / MESIF** 等现代版本。

---

#### 6. Why Inclusion Matters

当使用 Directory 时，**L3 必须是 Inclusive**：
- 这样 L3 能代表整个系统的缓存内容；
- Directory 可以确定“哪些核心有该块”；
- 从而只向必要核心广播失效。

若 L3 为非 Inclusive：
- L1/L2 中可能存在未被 L3 收录的块；
- L3 无法准确维护目录；
- 需引入 **Snoop Filter 或分布式目录机制**。

---

#### 7. Snooping vs Directory vs Snoop Filter

| 机制 | 核心思想 | 优缺点 |
|------|------------|----------|
| **Snooping** | 所有核心嗅探所有总线请求 | 简单但广播成本高，难扩展 |
| **Directory** | L3 或集中结构记录共享状态 | 可扩展，但需更多存储 |
| **Snoop Filter** | 存放哪些块在哪些缓存的过滤表 | 减少不必要的 snoop，提高 mesh 效率 |
| **Hybrid (Mesh)** | 在 NoC 中分布目录 + Filter | 用于 Intel Mesh、AMD Infinity Fabric 等 |

> 在 **Mesh 架构** 中，Directory 和 Snoop Filter 常被结合使用：  
> - Directory 追踪所有者（Owner）与共享者（Sharer）；  
> - Snoop Filter 过滤掉未缓存的块，避免全网广播。

---

#### 8. Modern System Evolution — 改进方向

##### ✅ 1. Directory-based Coherence

为解决广播问题，多核/多簇系统中引入 **Directory 节点**：

- Directory 存储每个 cache block 的共享者列表（Sharer Vector）
- 当某核要读/写时，先查目录，再定向发送失效或数据请求
- 常用于 **NUMA、多 socket、mesh 网络**

📍**典型代表：**
- Intel Xeon（Mesh Interconnect）
- AMD EPYC（Infinity Fabric）
- ARM CMN-600 / Apple M-series（mesh + directory hybrid）

---

##### ✅ 2. Snoop Filter

**Snoop Filter** 是目录的一种轻量化形式，用于减少无效 snoop：

- 保存每个地址在哪些 cache 中存在副本（tag-based filter）；
- 当某个核发出请求时，仅通知相关 cache，而非所有核；
- 可分布在 mesh node 上，而非固定在内存控制器处。

📍**应用示例：**
- Apple M 系列、Intel Mesh、ARM CMN 都采用类似机制。

---

##### ✅ 3. Mesh + Directory + Filter 混合架构

现代多核系统（如 **Apple M3、Intel Golden Cove**）普遍采用：
<img width="787" height="558" alt="image" src="https://github.com/user-attachments/assets/960637e7-3a94-415a-ab2a-2d596decff5c" />

- 每个 Tile 包含：`L2 Cache + Snoop Filter (SF)`
- Home Node (Directory)：决定一致性动作类型
- Mesh 网络：提供点对点路由和广播路径

📍在该结构中：
- “Snoop Filter” 决定是否向其他核发起 snoop；
- “Directory” 记录数据的 Owner / Sharer；
- “Mesh” 提供高效的广播/点播混合通道。

---

#### 9. Implementation Example

| 架构 | Cache 层级策略 | 一致性机制 | 备注 |
|------|----------------|-------------|------|
| **Intel (Skylake / Ice Lake)** | L1/L2: Private, Write-back<br>L3: Inclusive Shared | Directory + Snoop Filter (per Tile) | Mesh 网络传输 Coherence Request |
| **AMD Zen 系列** | L1/L2: Private<br>L3: Non-inclusive (Exclusive tendency) | Directory-based + Probe Filter | 减少重复数据，节省L3空间 |
| **Apple M1/M2/M3** | L1/L2: Private<br>SLC (System Level Cache): Exclusive | Directory + Fabric-level Coherence Manager | 节能导向，SLC 不需包含所有 L1 数据 |

---

#### 10. 设计取舍总结

| 策略 | 优点 | 缺点 | 典型应用 |
|------|------|------|-----------|
| **Inclusive L3** | 快速 snoop, directory 简化 | 冗余数据，占空间 | Intel Core 系列 |
| **Exclusive L3/SLC** | 高空间利用率 | snoop 较复杂，需目录追踪 | AMD / Apple M 系列 |
| **Hybrid (Non-inclusive)** | 灵活调度，共享部分数据 | 实现复杂 | Zen / ARMv9 Mesh |

---

✅ **关键结论**
- Inclusive L3 便于目录实现和 snoop 快速响应，适合高带宽低延迟架构（Intel）；
- Exclusive SLC 适用于高能效设计（Apple、AMD），通过 Fabric 层目录协议维持一致性；
- 在 Mesh 架构中，Directory 与 Snoop Filter 协同工作，以减少广播、优化带宽与能效。

---
## 私有写回缓存的写失效（Write-Invalidate）一致性协议

### 1. 缓存一致性操作

当总线上出现 **失效（invalidate）** 或 **写未命中（write miss）** 时：  

- 拥有该缓存块副本的其他核心的 **私有缓存** 将其 **置为无效**。  
- 对于 **写回缓存（write-back cache）** 的 **写未命中**：  
  - 如果该块在某个私有缓存中是 **独占（exclusive）** 状态，则该缓存 **写回** 数据。  
  - 否则，数据可从 **共享缓存** 或 **主存** 中读取。  

---

### 2. 单个私有缓存块的状态转换

### 协议概述

- **缓存状态** 用 **圆圈** 表示：  
  - 本地处理器访问且 **无需状态转换** 时，在圆圈下方用括号标注。  
- **触发状态变化的操作** 标注在 **箭头上**。  
- **总线动作**（bus action）在状态转换箭头上用 **粗体** 标出。  
- 协议假设当缓存中所有副本都 **干净** 时，**内存或共享缓存** 可提供读未命中数据。  

#### 状态类型

| 状态 | 描述 |
|------|------|
| **Invalid（无效）** | 缓存中无有效副本 |
| **Shared（共享，只读）** | 可能存在多个缓存副本，只允许读取 |
| **Exclusive（独占，可读写）** | 只有一个缓存拥有该块，可读写 |

---

#### 2.1 CPU发起的状态转换（图 5.6 左侧）

- **CPU 读命中** → 块有效时，无状态变化  
- **CPU 读未命中** → 在总线上发起读未命中请求，块可能变为 **共享** 或 **独占**  
- **CPU 写命中** →  
  - 若块为 **独占** 状态，可本地写  
  - 若块为 **共享** 状态，则在总线上发起 **失效（invalidate）**  
- **CPU 写未命中** → 在总线上发起写未命中请求，获取独占权限  

---

#### 2.2 总线发起的状态转换（图 5.6 右侧）

- **读未命中（Read miss）** →  
  - 若其他缓存块为 **独占** 状态，则转换为 **共享**  
  - 若块为 **共享** 状态，可继续保持共享  
- **写未命中（Write miss）** →  
  - 若其他缓存块为 **独占** 状态，该缓存 **写回** 并变为 **无效**  
  - 若块为 **共享** 状态，所有其他副本变为 **无效**  

---

### 3. 协议特性

1. **独占性**：  
   - 任意有效缓存块要么：  
     - 在一个或多个私有缓存中 **共享**，或  
     - 在某个缓存中 **独占**  
   - 转为 **独占状态** 需要在总线上发起 **写未命中或失效**  

2. **嗅探（Snooping）**：  
   - 图 5.7 灰色动作处理总线上的读/写未命中，实现 **嗅探机制**  

3. **内存一致性**：  
   - 共享状态的块在 **外层共享缓存（L2/L3）或内存** 中始终 **最新**  

4. **单核与多核区别**：  
   - 单核缓存：只需 **无效（Invalid）**、**有效/干净（Valid/Clean）**、**脏（Dirty）** 状态  
   - 多核缓存：额外需要 **失效操作（invalidate）** 以维护一致性  

---

### 4. 实现注意事项

- **操作原子性**：  
  - 协议假设操作 **原子**，如写未命中检测、总线获取和响应一次完成  
  - 实际上，读/写未命中可能 **非原子**，可能导致协议 **死锁**  
- **共享缓存**：  
  - 私有缓存的上层共享缓存（L2/L3）或内存  
  - 所有核心访问都通过这一层  

---

### 5. 总结

- **写失效协议**保证私有缓存间的一致性  
- **独占/共享状态**保证单写多读语义  
- **总线事务**同步缓存并更新共享内存  
- **原子性与总线仲裁**是多核实现的关键考虑
