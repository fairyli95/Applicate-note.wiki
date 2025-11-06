# 🧩 Arm Neoverse N1 DSU（DynamIQ Shared Unit）集群系统架构分析

---

## 1️⃣ 概述

<img width="495" height="442" alt="image" src="https://github.com/user-attachments/assets/e1d4c044-764a-47dd-8ab4-a9d90d6c99a8" />


**DSU（DynamIQ Shared Unit）** 是 Neoverse N1 架构中的 **多核互联与共享缓存子系统**，位于每个集群（Cluster）的中心位置，负责：
- 各核心 L2 Cache 的互联与一致性维护；
- Cluster 级共享 L3 Cache 管理；
- 与系统级互联（CMN、CCN、CCI 等）对接；
- 电源、时钟、调度与 QoS 控制。

> ✅ DSU 是连接 **多核 + 系统互联 + 内存层级** 的核心控制枢纽。

---

## 2️⃣ DSU 主要组成模块
    +---------------------------------------------+
    |                 DSU (per cluster)           |
    |---------------------------------------------|
    |   L3 Cache (Non-inclusive, shared)          |
    |   Snoop Filter (per-line coherence tracking)|
    |   Coherence Manager                         |
    |   Interconnect Crossbar (Core <-> L3 <-> NI)|
    |   Power/Clock Controller                    |
    +---------------------------------------------+
              ↑         ↑         ↑
            Core0     Core1     Core2 ... (up to 8)

| 模块 | 功能 |
|------|------|
| **L3 Cache** | Cluster 级共享缓存，非包容式（non-inclusive）设计；容量 0~4MB 可配置 |
| **Snoop Filter** | 跟踪各 L2 缓存行的拥有状态，用于精准 snoop 过滤 |
| **Coherence Manager** | 管理 cacheline 的共享、修改、失效状态，确保 MESI 协议一致性 |
| **Interconnect Crossbar** | 提供核心间与系统互联间的低延迟高带宽访问路径 |
| **Power/Clock 控制器** | 支持核心、L3 的独立电源域与时钟门控 |

---

## 3️⃣ 缓存层次关系

### 🧠 各级缓存结构

| 层级 | 所属模块 | 作用域 | 容量范围 | 一致性特征 |
|------|-----------|----------|------------|--------------|
| L1-I / L1-D | 各 Core 内部 | 私有 | 32KB / 32KB | 与 L2 保持本地一致性 |
| L2 | 各 Core 内部 | 私有 | 256KB~1MB | 与 DSU 交互保持 MESI |
| L3 | DSU 内部 | 共享 | 0~4MB（per cluster） | Non-inclusive + Snoop Filter |
| Memory | 系统级 | 全局 | DRAM | 由外部互联统一访问 |

---

## 4️⃣ L3 Cache 特性

### (1) 类型
> ✅ **Non-inclusive（非包容式）**

- L3 不强制包含所有 L2 中的数据；
- 提升有效容量与缓存利用率；
- 一致性依赖 snoop filter 精确追踪。

### (2) 容量与配置
- 最大支持 4MB（按 1MB slice 分布式实现）；
- 每个 slice 可独立关闭；
- 支持 ECC 校验。

### (3) 访问路径
<img width="552" height="133" alt="image" src="https://github.com/user-attachments/assets/6e0608fb-583a-49bc-966c-10c4b7534f5f" />


---

## 5️⃣ Snoop Filter 工作机制

### 功能
- 记录每条 Cache line 的状态：  
  哪个核心的 L2 缓存中拥有该行、是否共享或独占。
- 用于**精准筛选 snoop 目标核**，避免广播探测。

### 优势
| 项目 | Non-inclusive + Snoop Filter 方案优势 |
|------|---------------------------------------|
| **带宽** | 降低 L2 间无谓 snoop 流量 |
| **功耗** | 只探测必要的目标 L2 |
| **性能** | 加快 miss 处理与一致性响应 |

### 状态信息示例（简化）
| 地址 Tag | Owner Core | 状态 | L3 Copy |
|-----------|-------------|--------|----------|
| 0x1000    | Core2 | M | ✅ |
| 0x2000    | Core0, Core1 | S | ❌ |
| 0x3000    | 无 | Invalid | ❌ |

---

## 6️⃣ Cache Coherency 流程示例

以下展示当一个核心 L2 Miss 时的协作过程：

<img width="427" height="226" alt="image" src="https://github.com/user-attachments/assets/b71b4fd6-28f8-45af-a81f-6e12a1a3ad99" />


✅ 该路径保证：
- 精确一致性；
- 最小化无效探测；
- 低延迟访问。

---

## 7️⃣ DSU 与系统互联接口

| 接口 | 对接对象 | 说明 |
|------|------------|------|
| **CPI (Coherent Port Interface)** | CMN/CCI | 用于访问外部内存系统 |
| **ACE / ACE-Lite** | 外设或 SoC 互联 | 用于 coherent I/O |
| **PMU 接口** | 系统监控模块 | 提供 cluster 层级性能统计 |

---

## 8️⃣ 电源与频率控制

- DSU 支持核心独立 **Power Domain（Core Power Gating）**；
- L3 可单独 **Clock Gating / Power Down**；
- 动态频率与电源调节由 **System Control Processor (SCP)** 管理；
- DSU 支持 **per-core DVFS（Dynamic Voltage & Frequency Scaling）**。

---

## 9️⃣ 小结表格

| 特性类别 | DSU（Neoverse N1）说明 |
|-----------|--------------------------|
| 支持核心数 | 最多 8 个 |
| 共享缓存 | L3（Non-inclusive） |
| L3 容量 | 0~4MB，可配置 |
| 一致性机制 | Snoop Filter + MESI |
| 对外接口 | CPI / ACE / ACE-Lite |
| 功耗管理 | 核心/缓存独立电源域 |
| 互联作用 | 连接 Core ↔ L3 ↔ System Interconnect |
| 优化目标 | 高能效、高带宽、低 snoop 流量 |

---

## 10️⃣ 总结

> Arm Neoverse N1 的 DSU 是高效能多核互联的核心组件，  
> 通过 **Non-inclusive L3 Cache + 精确 Snoop Filter** 架构：
>
> - 有效提升缓存利用率与系统带宽；
> - 降低一致性流量与功耗；
> - 保障多核间数据一致性；
> - 构成 Neoverse 系列高效能可扩展体系结构的基础。

---

# 🧩 CMN（Coherent Mesh Network）中的 SLC（System Level Cache）架构分析

---

## 1️⃣ 总体层级关系
   
<img width="397" height="556" alt="image" src="https://github.com/user-attachments/assets/413ee91c-d9b6-4923-8999-a9644e34d79c" />


---


## 2️⃣ SLC（System Level Cache）特性

| 属性 | 说明 |
|------|------|
| **层级位置** | 位于 CMN（Coherent Mesh Network）内，全 SoC 共享 |
| **功能** | 充当 DSU（Cluster L3） 与 DRAM 之间的系统缓存层 |
| **一致性协议** | 参与全系统 MESI 协议，通过 Home Node (HNF) 管理 |
| **缓存类型** | ✅ **Non-Inclusive（非包容式）** |
| **主要作用** | 缓解 DRAM 压力、降低跨集群访问延迟、提高系统共享性能 |
| **容量范围** | 数 MB ~ 数十 MB，可分片（Slice）分布式实现 |

---

## 3️⃣ 为什么 SLC 是 Non-Inclusive（非包容式）

ARM 在 CMN-600、CMN-650、CMN-700 架构中选择 Non-Inclusive SLC，原因如下：

| 设计目标 | 设计选择与原因 |
|-----------|----------------|
| **可扩展性** | Inclusive 结构要求 SLC 保存所有下层缓存副本，核数上升会导致元数据和带宽膨胀。 |
| **能效优化** | Non-inclusive 允许数据仅存在于部分 L2/L3，减少写回与更新流量。 |
| **一致性效率** | SLC 通过 Home Node Directory 精确追踪每条缓存行的位置，无需冗余副本。 |
| **灵活配置** | 允许在 SoC 中关闭 SLC 而不破坏 coherency；exclusive 会产生依赖链。 |

---

## 4️⃣ 包含关系总结

| 层级 | 模块 | Cache 类型 | 作用域 |
|------|------|-------------|----------|
| L1/L2 | 各核心内部 | Inclusive（L1 ⊂ L2） | Core 内部 |
| L3（DSU） | Cluster 级 | **Non-inclusive** | Cluster 内共享 |
| SLC（CMN） | 系统级 | **Non-inclusive** | 全 SoC 共享 |

> ✅ 可以看出：从 L2 → L3 → SLC，Arm 设计趋势是层层去包容化（Non-inclusive），  
> 并依靠目录结构（Directory）与 Snoop Filter 来保障一致性与扩展性。

---

## 5️⃣ CMN SLC 的一致性管理机制

### 📘 Home Node (HNF)

- 每个地址块由一个 **HNF（Home Node Function）** 管理；
- HNF 维护该地址在各个 DSU/L3 中的共享状态；
- 若 SLC 命中，则直接返回；
- 若 miss，则由 HNF 访问外部 DRAM；
- HNF 负责：
  - 目录项（Directory Entry）维护；
  - Snoop 发起与确认；
  - 一致性响应收集。

---

### 🔄 SLC 工作流程（简化）

<img width="383" height="252" alt="image" src="https://github.com/user-attachments/assets/ef7987e1-14cd-4551-80c2-5bbb63c30044" />


---

## 6️⃣ 与 Intel 架构的对比

| 架构 | L3 / SLC 类型 | 一致性机制 | 优缺点 |
|------|----------------|-------------|---------|
| **Intel Xeon** | Inclusive L3（全核共享） | 广播 snoop | 低延迟但扩展性受限 |
| **Arm Neoverse (CMN)** | Non-inclusive L3 + Non-inclusive SLC | 目录式一致性 (HNF + RNF) | 高扩展性、低功耗 |

---

## 7️⃣ 🧭 小结

- ✅ **SLC 是 Non-inclusive（非包容式）**，不强制保存 L3 的数据副本；
- 📗 通过 **Home Node Directory** 精确跟踪缓存行位置；
- 🚀 优势：
  - 减少冗余与广播；
  - 降低总线带宽与功耗；
  - 提升多集群可扩展性；
- ⚠️ 可选配置：SLC 可被禁用（bypass 模式），由 HNF 直接访问 DRAM；
- 🌐 DSU L3 与 CMN SLC 一同构建出层次分明、可扩展的 coherency fabric。

---

> 💡 **一句话总结：**
>  
> ARM CMN 中的 SLC 采用 **Non-inclusive + Directory-based** 架构，  
> 以更高能效实现多集群间的一致性扩展能力，  
> 是 Neoverse 服务器 SoC 架构的关键性能基础。

---

---

## 8️⃣ DSU L3 ↔ CMN SLC ↔ DRAM 一致性交互时序图

### 📊 典型场景：Core 读取一条缓存行（最终命中 SLC）

<img width="747" height="492" alt="image" src="https://github.com/user-attachments/assets/2b2315f9-faae-4512-97a7-387369649a18" />


**过程解析：**

1. **L1 / L2 Miss**  
   - Core 发出 load 请求，未命中私有缓存。

2. **DSU L3 Miss**  
   - Cluster 级共享缓存无命中，转发请求到 CMN（RNF 节点）。

3. **CMN HNF 查询 Directory**  
   - 目录未命中，表明全系统无该行副本；
   - 发起 DRAM 请求。

4. **DRAM 返回数据**  
   - 数据写入 SLC（非包容，不强制同步至 L3）；
   - 同时返回至请求核心所在的 L3/核心。

5. **后续相同地址访问**  
   - 若其他 Cluster 请求相同地址，SLC 可直接命中返回；
   - 若行状态在其他 L3 中被修改，HNF 会发定向 snoop 请求更新。

---

### 📊 写入场景（Write-hit on L3 → 需更新 SLC）

<img width="592" height="372" alt="image" src="https://github.com/user-attachments/assets/669eb076-2ce4-44ba-8fce-d14a42dfee9f" />


**关键特征：**

- SLC 不强制包含 L3 副本；
- Directory 标记行状态；
- 当 L3 写回时，SLC 可暂存（write combine）再回写 DRAM；
- HNF 负责追踪哪些 Cluster 拥有最新数据。

---

### ⚙️ 状态转移（示意）

| 状态 | 描述 | 行为 |
|------|------|------|
| **Invalid** | Directory 中无该地址项 | 访问触发 DRAM 读入 |
| **Shared** | 多 Cluster 拥有副本 | 定向 snoop 确保一致性 |
| **Dirty / Owned** | 某 Cluster 拥有修改版本 | HNF 路由写回或发 snoop invalidate |
| **Clean in SLC** | SLC 拥有最新 DRAM 拷贝 | 可直接服务读请求 |

---

## 9️⃣ 📘 整体总结

| 层级 | 组件 | 缓存策略 | 一致性机制 |
|------|------|------------|-------------|
| Core | L1/L2 | Inclusive | 本地 |
| DSU Cluster | L3 | Non-inclusive | DSU snoop |
| CMN Fabric | SLC | Non-inclusive | Directory-based |
| System | DRAM | 无缓存 | Home Node 管理 |

> 🧠 **一句话记忆：**
>  
> SLC 是 **Non-inclusive**，与 DSU L3 并列组成层次一致性体系。  
> 一切由 **Directory + HNF** 精确控制，无需强制包容副本，  
> 达成 **可扩展、低功耗、高带宽** 的系统缓存架构。

---

