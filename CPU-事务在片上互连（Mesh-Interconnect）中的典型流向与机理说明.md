## CPU 事务在片上互连（Mesh Interconnect）中的典型流向与机理说明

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




## Acknowledgements
Thanks to the excellent explanation in [this video](https://www.youtube.com/watch?v=ydjgFatC-l0&t=624s).








