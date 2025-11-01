

---

## 🧩 一、SMP 内部一致性与 PCIe 外设访问的根本区别

### 1. SMP 系统中的 cache coherence

在 **SMP（Symmetric Multi-Processing）** 体系中，各 CPU 之间通过 **一致性协议（如 MESI、MOESI、CHI）** 协调缓存状态：  
- 每个 cacheline 有一致性状态（Modified、Exclusive、Shared、Invalid）；  
- 通过 snoop 总线互相监测其他核的 cache 操作；  
- 一旦某核写入数据，其它核可被动无效化或更新相应 cacheline。  

> 因此在 SMP 内部，「System Memory」始终保持 **Coherent**。

### 2. PCIe 设备访问（GPU 等）

PCIe 是 **事务层协议（TLP-based Transaction Layer）**，不参与 CPU 的 cache 一致性：  
- CPU 看不到 GPU 内部 cache；
- GPU 无法 snoop CPU 的 cacheline；
- 访问 GPU 内存必须通过 **MMIO 或 DMA** 形式。

> 因此显存从 CPU 视角是 **Non-coherent memory**。

---

## 🧠 二、Memory Type 决定访问语义与 CPU 行为

| Memory Type | Cache 行为 | Out-of-Order 行为 | 应用场景 |
|--------------|-------------|-------------------|------------|
| **WB (Write Back)** | 可缓存，可读写合并 | 支持乱序执行 | 普通系统内存 |
| **UC (Uncacheable)** | 不缓存，严格顺序 | 禁止乱序 | 寄存器类 MMIO |
| **WC (Write Combining)** | 不缓存，但写可合并 | 允许重排序 | Framebuffer / 显存 |

> 💡 “WC” 本质是：**允许 write buffer 聚合到同一 cacheline 的多个写操作，再批量通过 PCIe 发出 TLP**，以减少带宽浪费。

---

## 🔬 三、CPU 写 GPU 内存的内部路径机理（WB → WC）

1. **CPU 内部 write buffer 机制**  
   - WB 区域：可缓存且可乱序 → 写操作先进入 L1/L2 缓存；  
   - WC 区域：不可缓存，但可合并 → 写操作进入 WC buffer 聚合后发出。  

2. **TLP 打包与发送**  
   - 当 WC buffer 聚满或遇到内存屏障时，CPU 将聚合写操作转化为 **PCIe Memory Write TLP**；  
   - 写操作通常是连续线性地址，因此 **Write Combining** 能极大提高 PCIe 吞吐。  

3. **GPU 端接收**  
   - GPU 作为 PCIe EP 端，在 BAR 中映射显存地址；  
   - PCIe 接口层解析 TLP 后写入 GPU 内部显存控制器；  
   - 该路径无 coherency，若 GPU 同时访问该区域，需软件同步（Fence / Flush）。  

---

## ⚙️ 四、Memory Type 对 Out-of-Order 的影响

“Cache” 与 “Out-of-Order” 并非独立概念：

| 类型 | 顺序特性 | 乱序执行允许度 |
|------|-----------|----------------|
| **WB** | 弱顺序（可乱序） | ✅ 完全允许 |
| **UC** | 强顺序 | ❌ 禁止 |
| **WC** | 弱顺序（仅写可乱序） | ⚙️ 部分允许 |

> Memory Type 实际定义了 CPU 在访存上的 **可乱序级别与缓存策略**。

---

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/61258b99-685f-4e54-bba6-28cd6f7791d5" />

---
