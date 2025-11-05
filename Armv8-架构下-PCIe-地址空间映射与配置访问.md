

## 1️⃣ PCIe 三类地址空间概览

在 PCIe 规范中，每个设备通常有三类可访问地址空间：

1. **配置空间（Configuration Space）**
   - 每个设备都有 256B（PCI）或 4KB（PCIe）标准配置空间。
   - 用于访问设备寄存器、能力寄存器、BAR（Base Address Register）等。
   - **ECAM（Enhanced Configuration Access Mechanism）** 是 PCIe 的标准机制，用内存映射方式访问 4KB 配置空间。

2. **内存空间（Memory Space）**
   - 设备的 BAR 指定了被映射到系统物理地址空间的内存范围。
   - CPU 或 DMA 可以通过普通内存访问读取/写入设备寄存器或缓冲区。
   - 特点：
     - 可缓存或非缓存（Device Memory）。
     - 支持大容量映射，适合 DMA。

3. **I/O 空间（I/O Space）**
   - 传统 x86 I/O 端口方式（IN/OUT 指令）。
   - 在 Arm 平台上通常也被映射到 **全局内存地址**，通过 MMIO（Memory-Mapped I/O）访问。

> 总结：在 Armv8/64 位平台下，PCIe 三类空间最终都被映射到 **全局物理地址空间（Global Memory Map）**，CPU 通过 MMIO 访问即可。

---

## 2️⃣ 配置空间访问（ECAM）

**ECAM（Enhanced Configuration Access Mechanism）** 是 PCIe 定义的标准访问机制：

- 每个 PCIe 端点（Function）分配 **4KB 配置空间**。
- ECAM 将所有 PCIe 设备的配置空间映射到一个 **连续的物理地址段**。

**地址计算公式：**
ECAM_base + (Bus Number << 20) + (Device Number << 15) + (Function Number << 12) + Offset


- **Bus Number**: PCIe 总线号  
- **Device Number**: PCIe 设备号  
- **Function Number**: 多功能设备号  
- **Offset**: 配置空间寄存器偏移（0~0xFFF）

> 通过 ECAM，CPU 只需要普通的内存访问（LDR/STR 指令）即可访问 PCIe 配置空间。

---

## 3️⃣ 内存空间（Memory Space）

- PCIe BAR 会指定设备寄存器或缓冲区映射到系统物理地址空间。
- CPU 可以直接通过 **全局内存地址**访问设备寄存器或缓冲区。
- 配置特点：
  - 通常是 **非缓存（Device memory）** 或 **写合并（Write-Combining）**。
  - 可用于 DMA 或 CPU 直接读写。

---

## 4️⃣ I/O 空间（I/O Space）

- 在 Arm 平台，传统的 I/O 空间被 **映射为 MMIO**，统一成内存访问方式。
- CPU 通过内存读写指令访问 I/O 寄存器即可，无需特殊 I/O 指令。

---

## 5️⃣ 地址映射总结

<img width="447" height="217" alt="image" src="https://github.com/user-attachments/assets/9cf8e637-33a1-4ac2-b240-158f2a46c305" />

> 所有访问最终都是通过 **CPU MMIO** 实现，配置空间访问就是对 **ECAM 映射地址的普通内存访问**。

---

## 6️⃣ 实战要点

1. **配置空间访问（ECAM）**
   - 可以用 LDR/STR 或 mmap 映射访问。
   - 用于读取设备 ID、功能寄存器、BAR 配置。

2. **内存空间访问**
   - BAR 指定的物理地址范围映射到系统内存。
   - CPU 或 DMA 可直接访问设备寄存器或缓冲区。

3. **I/O 空间访问**
   - 在 Armv8 上被统一映射到全局物理地址。
   - 不再需要特殊 I/O 指令。

4. **注意事项**
   - 配置空间必须保证互连可达（Forward Progress），否则 ECAM 访问可能阻塞。
   - 内存/IO 映射区域应标记为 Device Memory，防止 CPU 缓存干扰。
---

### 表 6-1 PCIe 地址空间与 Arm 内存类型配置（FROM 华为 文档）



| PCIe 目标地址空间 | PCIe 请求 | 推荐 Arm 内存类型 | PCIe 控制器转换机制 | 说明 |
|:------------------:|:----------:|:------------------|:--------------------|:----|
| **PCIe 配置空间** | 配置读 / 写 | Device-nGnRnE 型设备内存 | • 系统基内存地址，用于标识 ECAM 访问<br>• PCI 总线范围，用于过滤配置访问 | — |
| **I/O 空间** | I/O 读 / 写 | Device-nGnRnE 型设备内存 | ATU 表项（64-bit 可预取内存地址空间，供寄存器使用） | 寄存器访问 |
| **内存空间（扩展）** | 内存读 / 写 | Device-nGnRE 型设备内存 | ATU 表项 | 内存空间扩展 |
| **32-bit 可预取内存空间** | 内存读 / 写 | Device-nGRE 型设备内存<br>Device-GRE 型设备内存<br>不可缓存型普通内存 | ATU 表项 | 供寄存器使用 |
| **32-bit 地址映射至 >4 GB** | 内存读 / 写 | Device-nRE 型设备内存 | ATU 表项，将 32-bit PCIe 地址映射至 Arm 内存中 >4 GB 地址空间 | 内存空间扩展 |
| **32-bit 不可预取内存空间** | 内存读 / 写 | Device-nGnRE 型设备内存 | ATU 表项 | 特殊寄存器或非预取访问 |

---



