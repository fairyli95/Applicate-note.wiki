## CPU 事务在片上互连（Mesh Interconnect）中的典型流向与机理说明

<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/aef2238f-b9fa-453f-9326-f8bbdf65f3f2" />


### 🧩 1. 基本事务流程

<img width="700" height="390" alt="image" src="https://github.com/user-attachments/assets/fd9763b0-e14e-47c4-b9bb-75f815b90346" />

当 CPU 发起一次访问事务（如 load/store 或 MMIO 操作）时，其访问路径大致如下：

1. **CPU → Mesh 入口节点**
   - 事务首先从 CPU 核经由 **NI (Network Interface)** 进入片上 Mesh 网络。  
   - 每个 NI 负责将 CPU 的 AXI 或 CHI 事务封装为网络包（packet）。

2. **进入 System Cache 与 Snoop Filter**
   - 请求首先经过 **System Cache** 与 **Snoop Filter**。
   - **System Cache** 是一个片上共享缓存，用于提升跨核访问命中率。  
   - **Snoop Filter** 用于记录哪些核或缓存层拥有该地址的拷贝，以减少不必要的缓存一致性探测。

   > 若命中 System Cache 或 Snoop Filter，即可在片内返回数据；
   > 若未命中，则事务继续往下游转发。

3. **Miss → 转发至 Slave Node（如内存控制器）**
   - 若 cache miss，则事务会沿 Mesh 转发到目标 **Slave Node**（如 DRAM Controller）。

---

### ⚙️ 2. 特殊访问路径：访问外设（PCIe）

<img width="680" height="387" alt="image" src="https://github.com/user-attachments/assets/500a8069-e80f-4399-b8e4-3282a18bec99" />

当 CPU 执行访问 PCIe 设备（例如 Poke/Peek BAR 寄存器）指令时，路径会略有不同：

1. 请求通过 Mesh **绕过 System Cache**，避免被缓存。
2. 转发到目标 **HNI/HPI Node**（Host or Peripheral Interface）以到达 **PCIe Root Complex (RC)**。
3. RC 再将请求转化为 PCIe TLP（Transaction Layer Packet），发往对应的 **Endpoint (EP)**。

---

### 🧠 3. 涉及地址转换与保护机制
<img width="697" height="385" alt="image" src="https://github.com/user-attachments/assets/0bcf0368-c3d5-4681-a943-cfd13db41cbd" />

<img width="690" height="392" alt="image" src="https://github.com/user-attachments/assets/b2f7d5ff-df0b-4bef-bfd5-5b65044b4132" />

在此过程中可能会经过 **System MMU (SMMU)**：

- **功能：**
  - 执行地址转换（VA → PA）
  - 提供 **IO 虚拟化与访问保护**
- **典型应用：**
  - DMA 设备访问虚拟地址空间
  - PCIe 设备直连系统内存时的隔离保护（IOMMU 模式）

> SMMU 允许 peer-to-peer 事务（如 GPU → NIC）在不经 CPU 参与的情况下进行，同时确保地址访问合法性。

---

### 🔄 4. Peer-to-Peer 事务（设备间通信）

<img width="687" height="385" alt="image" src="https://github.com/user-attachments/assets/8509a2c3-5716-46c8-9d95-cf0854536453" />
<img width="692" height="382" alt="image" src="https://github.com/user-attachments/assets/7ef33e26-68d3-429a-b817-3f6bc63f655e" />

某些事务无需经过系统内存，而是设备间直接交互：
- 比如 PCIe 设备间直接通过 **NI-700** 桥接互访；
- 可通过 SMMU 执行地址验证；
- 也可用于 **Vendor-Defined Messaging（厂商自定义报文）**。

---

### 🧰 5. 设计与验证工具支持
在 SoC 设计阶段，Arm 提供的工具生态可帮助：
- **互连架构设计与带宽建模**
- **一致性协议验证（CHI、ACE）**
- **QoS 与拓扑仿真优化**

---

### 🧭 总结
| 模块 | 功能 | 在事务路径中的角色 |
|------|------|------------------|
| **CPU Core** | 发起访问请求（Load/Store 或 MMIO） | 请求源 |
| **Mesh Interconnect (NI-700)** | 负责路由和事务封装 | 数据传输骨干 |
| **System Cache / Snoop Filter** | 片上缓存与一致性加速 | 命中优先级最高 |
| **SMMU** | 地址转换、访问保护 | 在 I/O 与内存间起隔离作用 |
| **PCIe RC / EP** | 负责外设互连与事务转发 | 系统边界 |
| **Peer Device** | 可经 SMMU 或直连通道通信 | 外设级互访 |

---

**Arm 在高性能 SoC 中的两大互连体系：Coherent（一致性互连） 和 Non-Coherent（非一致性互连）**。

<img width="735" height="367" alt="image" src="https://github.com/user-attachments/assets/4d691acb-0605-42a3-bac7-9d3b0adb4f58" />

# Arm Neoverse Interconnect 架构概览

---

## 一、Coherent：一致性互连架构

**模块代表：** CMN（Coherent Mesh Network） / CHI-Mesh

### 🔹 特点

- **最高性能级别**  
  适用于 CPU Cache–Memory 间高频宽访问，提供极低延迟的数据一致性支持。  

- **分布式系统缓存与 Snoop Filter**  
  减少跨核访问延迟，维持全系统 Cache 一致性。  

- **多芯片互连支持**  
  通过 **CCIX / CXL** 协议实现 chip-to-chip 一致性互连。  

- **支持多种高性能接口**  
  DDR5、HBM、PCIe Gen5，以及 AMBA 总线。  

### 🔹 应用场景

- 高性能计算（HPC）  
- 数据中心服务器  
- 网络与存储基础设施  
- 车载计算平台  

### 🧠 核心概念

CMN 使用 **CHI（Coherent Hub Interface）协议**，  
通过 Mesh 拓扑将多个 CPU、缓存和外设互连，  
实现全系统的 **Cache 一致性访问**。

---

## 二、Non-Coherent：非一致性互连架构

**模块代表：** NIC-400 / NIC-450 / NI-700

### 🔹 特点

- **低延迟、高性能/功耗比（Perf/Watt）**  
  优化功耗与带宽效率，适合中高端 SoC。  

- **低面积占用**  
  面向外设互连的轻量化 NoC 设计。  

- **支持上百个设备节点连接**  
  具备高可扩展性与可配置性。  

- **基于 AMBA AXI / ACE-Lite 总线协议**  
  提供标准化的互连方式。  

### 🔹 应用场景

- 通用 SoC 连接（CPU、DMA、外设控制器、视频编解码等）  
- 不需要 Cache 一致性的通信通路。  

### 🧠 核心概念

**NI-700** 是面向非一致性系统的高扩展性 **Network-on-Chip (NoC)**，  
支持 QoS、带宽分配和安全域划分，广泛用于嵌入式与消费级 SoC 平台。

---

## 🧭 三、总结对比

| 特性 | Coherent (CMN) | Non-Coherent (NI/NIC) |
|------|----------------|------------------------|
| 一致性 | ✅ 支持全系统一致性 | ❌ 不保持一致性 |
| 典型协议 | CHI / CCIX / CXL | AXI / ACE-Lite |
| 性能 | 极高（HPC、服务器） | 高效（通用 SoC） |
| 功耗 / 面积 | 较高 | 较低 |
| 代表产品 | CMN-600, CMN-700 | NI-700, NIC-450 |
| 应用领域 | 数据中心 / 服务器 / HPC | 消费级 SoC / 嵌入式平台 |

---

## 📘 延伸理解

- **CHI-Mesh**  
  通过 Mesh 拓扑让 CPU ↔ 外设访问路径最短化，  
  并支持多核、NUMA、多插槽一致性架构。

- **NI-700**  
  采用 **packet-based NoC 架构**，  
  支持可编程拓扑、QoS 优先级管理与安全域隔离。  

---

## 📊 CMN vs NI-700 互连结构示意图

```text
      ┌───────────────┐                      ┌───────────────┐
      │   CMN-700     │                      │    NI-700     │
      │ (Coherent)    │                      │ (Non-Coherent)│
      ├───────────────┤                      ├───────────────┤
      │               │───┐                  │               │───┐
      │  System Cache │   │ Mesh互连结构      │ AXI Master   │    │ AXI互连结构
      │  Snoop Filter │   │                  │  DMA/IO Bridge│   │
      └───────────────┘   ▼                  └───────────────┘   ▼
             ┌──────────────────┐                 ┌──────────────────┐
             │  Memory / I/O    │                 │  Peripheral Bus  │
             │ (DDR, PCIe, etc.)│                 │  (AXI Slaves)    │
             └──────────────────┘                 └──────────────────┘

```
<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/6ee0e72c-6579-44ef-9b82-6d691f016444" />
---

---
## CMN Mesh 网络拓扑设计原则

<img width="717" height="405" alt="image" src="https://github.com/user-attachments/assets/623fc694-eb73-4c70-86cb-e58a2f9ea07e" />


### 1. CPU 集群与系统缓存布局建议

- **小规模 Mesh（例：8 个节点）**
  - 中间 8 个 Box 代表 Mesh Fabric  
  - 四个系统缓存（绿色）和两个 CPU  
  - Dynamic Shared Unit (Layer 3 Cache) 在上下两端  
  - 优点：短跨点信号通道、减少 Mesh Fabric 面积  

- **中等规模 Mesh（16–32 CPU，3x5 或 4x4 Mesh）**
  - 系统缓存和 System Filter Home Node 放置在 Mesh 内部  
  - CPU 集群连接在 Mesh 周边  
  - Memory 和 IO 可通过 CPU 集群间的间隙接入  

- **大规模配置（高核心数）**
  - CPU 与 Home Node 以 Tile 配置放入 Mesh 内部  
  - 支持更高核心数，便于芯片布局  
  - 可复制 Tile 模板，参数化 XY 信号  
  - Memory 与 IO 保持对称，确保缓存、请求分布均衡，减少热点  

---

### 2. 多芯片互连扩展

- **CCIX 与 CXL Gateways**
  - 支持多芯片模块或外部加速器/内存扩展  
  - **CCIX**  
    - 丰富的 Cache Coherency 操作  
    - 更适合分布式 Layer 3 Cache 与 Snoop Filter  
  - **CXL**  
    - Host-based Coherency Policy  
    - 简化设备架构，用于内存扩展或加速器模块  

- **主要差异**
  - **CXL**: CPU 访问 Page Table 来自 Host 的 SMU，Snoop Filter 在 Host  
  - **CCIX**: Memory Home Node、Cache 和 Snoop Filter 靠近共享内存  

---

### 3. CMN 700 支持

- 同时支持 **CCIX 和 CXL**，使用相同 PCIe Lanes  
- 提供 CCIX Cache Transaction 超集，可利用 CXL 数据链路低延迟  
- 单个 Cross Point 可连接：
  - RNI → PCIe  
  - Legacy CCIX Gateway  
  - CXL Gateway  
- 可通过地址哈希和 Mesh 支持，实现多 Gateway 负载均衡  
- 支持客户首选的 Chiplet Fabric（如 UXSR、HMI 等）  
- 通过 EDA 工具实现 CMN 700 架构设计和复制  

---

### 4. NI 700 非一致性网络

- 完全可组合的 Non-Coherent Network on Chip  
- 支持 AXI4/AXI5/AHB/APB 等协议打包传输  
- 面积更小于 Hierarchical NI 450  
- 支持多 Master / Slave，跨不同宽度、频率、电源和时钟域  
- 配套 **Socrates U Creator** 配置工具  
  - 支持手动和自动拓扑创建  

---

### 5. 学习要点总结

- CPU + System Cache 的布局需根据核心数和 Mesh 尺寸优化信号延迟和面积  
- CCIX 与 CXL 的 coherency 模型差异明显，适用场景不同  
- CMN 700 提供多协议、多拓扑支持，可通过模板复制和参数化快速扩展  
- NI 700 提供全新的非一致性互连方案，支持复杂多 Master / Slave 设计







---

## Acknowledgements
Thanks to the excellent explanation in [this video](https://www.youtube.com/watch?v=ydjgFatC-l0&t=624s).








