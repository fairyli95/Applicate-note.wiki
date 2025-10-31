## ⚙️ 当前现象

**外部电路接法**：COMMON  
**内部配置**：SEPARATE  
→ 链路训练正常，未见 LTSSM error、未掉速。

### 这说明：

- 两端 PLL 的抖动/频偏在 PCIe 规范容限内（±300ppm）。
- Training & Recovery 状态机工作正常，链路建立没有错误或速率降级。

---

## 📈 对收发包延时的潜在影响

| 层次           | 影响分析                                                                                  | 延时影响量级           |
| -------------- | ----------------------------------------------------------------------------------------- | ---------------------- |
| **物理层（PHY）**   | 当配置为 SEPARATE，但实际上外部是 COMMON 时，PLL 会多出一步 Clock tolerance compensation，但由于两端频率非常接近，补偿 FIFO 的读写指针几乎静态，无明显时延抖动。 | < ±2ns                 |
| **数据链路层（DLL）** | 影响主要来自 PHY 层传播延迟不对称性（tx_clk/rx_clk 小偏差），可能在 Flow Control 计时中产生微抖动，但 PCIe DLL 自带 Replay Timer 容忍度（>50ns），因此不会体现为明显 RTT 变化。 | 无可感知差异           |
| **事务层（TLP）**    | 不受参考时钟架构直接影响。延迟主要由链路深度、RC→EP DMA buffer、AXI/NoC 时序决定。           | 无直接影响             |

---

## ⚠️ 例外情况

在以下条件下可能放大影响：

- **高频速率（Gen4/Gen5）**：抖动预算更紧，SEPARATE 模式下 jitter tolerance margin 较小。
- **RC/EP 间走线极长**，或外部时钟分布路径非对称。
- **RC 端时钟源低品质**（高周期抖动、频率漂移）。

此时，虽然链路不掉速，但：

- LTSSM Recovery 事件频度上升；
- DLLP ACK/NAK 时间分布略扩展；
- 表现在网络设备中可能为极少数帧（<0.1%）RTT 波动增加 10~20ns。

**RTT 指的是 Round-Trip Time（往返时延）**，也就是一个数据包从发送端发出，到接收端接收并返回确认信号（或响应）所经历的总时间。

在 PCIe 网络设备或 DMA 通道中，RTT 可以理解为：

对于 TLP（Transaction Layer Packet）：从 RC（Root Complex）发送请求，到 EP（Endpoint）返回响应的时间。

对于网络收发：类似于一次数据包从发送方到接收方再回到发送方所需的总延迟。
---

## ✅ 结论

**COMMON 外部时钟 + SEPARATE 内部配置**  
对 PCIe 链路无功能性风险，对收发包延迟影响极小（纳秒级）。  
仅在高代际高速（Gen4/5）或边界抖动情况下，才可能略有体现。

## PCIe 收发延迟公式（影响因素）

对于较长报文和高带宽链路，总延迟可以表示为：

<img width="643" height="66" alt="image" src="https://github.com/user-attachments/assets/3138c8e4-4eeb-4dab-b4b1-13ec8775c8b9" />

其中：

- **Packet Length**：报文长度  
- **Data Rate**：链路传输速率  
- **Clock Skew**：由时钟同步误差引起的延迟  
- **Pipeline Stages**：数据通过每个传输阶段所需的周期数

---

## 一、关键物理量与关系

### 1️⃣ 单位间隔（UI, Unit Interval）

PCIe 的符号速率决定了 1 UI 的时间长度：

| PCIe 代际 | 速率 (GT/s) | 1 UI (ns) |
|------------|--------------|------------|
| Gen3 | 8.0 | 0.125 ns |
| Gen4 | 16.0 | 0.0625 ns |
| Gen5 | 32.0 | 0.03125 ns |

---

### 2️⃣ 相对频偏导致的 UI 漂移速率

若两端时钟存在 **Δppm** 差异（parts per million），则每秒累积的相位差为：

UI_drift_per_sec = symbol_rate × (Δppm × 1e-6)



**示例（Gen3, Δppm = 50）：**

UI_drift_per_sec = 8e9 × 50e-6 = 400000 UI/s


即平均每 1 / 400000 s = 2.5 μs 累积 1 UI 的相位差，需要做一次补偿（插入或删除符号 / slip）。
即平均每 2.5 μs 累积 1 UI 相位差，需要做一次补偿（插入或删除符号）。

---

### 3️⃣ 单次补偿造成的延时
补偿通常由链路端的 elastic buffer / FIFO 或 PHY 层的重对齐机制完成。补偿引起的包级延时与 elastic buffer 能插入/移除的 UI 数量有关：


delay_per_event = depth_UI × UI

把 depth_UI 转换为时间（ns）即可得单次补偿对 TLP/帧的最大延时。

| Elastic Buffer 深度 (UI) | UI (ns) | 单次延时 (ns) |
|---------------------------|----------|----------------|
| 80 | 0.125 | ≈10 |
| 160 | 0.125 | ≈20 |

若 depth_UI = 80 UI，UI = 0.125 ns → delay ≈ 80 × 0.125 ns = 10 ns

若 depth_UI = 160 UI → delay ≈ 160 × 0.125 ns = 20 ns

（因此 10–20 ns 的数字就是基于 UI=125 ps 且 depth 在 80–160 UI 范围的直接乘算结果。）

因此，**10–20 ns 的延时值直接来自于 `UI × depth_UI` 的乘积**。

---

### 4️⃣ 补偿事件频率与受影响帧比例
在 1 秒里总共有 events_per_sec = UI_drift_per_sec 次补偿窗口发生，每次窗口持续 delay_per_event 秒，整个一秒钟内处于“补偿窗口”的总时间为：


每秒“补偿中”的总时间：
total_comp_time_per_sec = events_per_sec × delay_per_event

把它换成百分比（或概率）就是“任意时刻处于补偿窗口”的比例，近似等于被补偿影响到的帧或报文的比例（假设包到达是均匀分布的）：

等价于“受影响帧比例”：
fraction_of_time_under_comp = total_comp_time_per_sec / 1s



**示例（Gen3, Δppm = 50, depth_UI = 160）：**
UI = 0.125 ns
events_per_sec = 400000
delay_per_event = 160 × 0.125 ns = 20 ns
total_comp_time_per_sec = 400000 × 20e-9 = 0.008 s
fraction = 0.8%

结论：在该假设下，每秒有 0.8% 的时间处于补偿窗口，约 0.8% 的报文/帧可能在传输时遇到补偿，从而出现 ~20 ns 的额外延迟。

即：**约 0.8% 的帧可能在补偿事件期间受到额外 20 ns 延时。**

若 Δppm = 5，depth_UI = 80：

events_per_sec = 40k
delay_per_event = 10 ns
total = 40k × 10e-9 = 0.0004 s
fraction = 0.04% < 0.1%

这就说明：**“<0.1% 的帧受影响” **这一结论需要 Δppm 足够小或 elastic buffer 深度足够小。不同假设会得出 0.01%～1% 不同区间。

---

## 二、物理直观解释

- 时钟频偏会造成链路端相位累积差；
- PHY 必须周期性插入/删除符号或依赖 elastic FIFO 做补偿（这就是“补偿事件”）；
- 每次补偿需要一定的 FIFO 对齐时间（和链路速率、elastic depth 直接相关）；
- 补偿是离散且偶发的（跟 ppm 成正比的频率），因此影响的是“时间窗”而不是持续性偏移；
- 把所有补偿时间在 1 秒里加起来，得到被补偿“占据”的时间比例，近似就是被影响帧的比例（包到达均匀分布时成立）。


---

## 三、需要的实参（可代入精算）

要获得精确估值，需确认以下参数：

| 参数 | 说明 |
|------|------|
| PCIe 代际 | Gen1/2/3/4/5（决定符号速率与 UI） |
| Δppm | RC 与 EP 时钟相对偏差 |
| Elastic Buffer 深度 | 以 UI 或字节为单位 |
| 报文长度与速率（可选） | 用于换算成受影响帧数 |

---

## 四、结论与说明

- `10–20 ns` 延时来自 `delay_per_event = depth_UI × UI`。  
  在 Gen3（UI=0.125 ns）下，depth=80~160 UI → delay≈10~20 ns。
- “受影响帧 <0.1%” 需满足 Δppm 较小或 buffer 深度较浅。即“受影响帧 <0.1%” 不是恒定结论，而是取决于 Δppm 与 depth_UI。
- 实际表现为 **极少数帧 RTT 波动 10–20 ns，概率约 0.01–0.1%**。

---

📘 **一句话总结：**

> 在 PCIe 链路使用外部 COMMON 时钟但内部配置为 SEPARATE 的场景下，  
> 由于微小的时钟频偏引起的 elastic buffer 重对齐补偿，  
> 会导致极少数帧（<0.1%）出现约 10–20 ns 的 RTT 波动，  
> 但整体链路性能与误码率均不受影响。

---

### Elasticity Buffer Mode

**Elasticity Buffer** 是用于调节数据流的缓存，旨在应对 **数据速率不匹配** 或 **时钟差异**。例如，在接收端的时钟速度与发送端不完全同步时，数据会在 **FIFO（First In, First Out）缓存** 中暂时存储，直到接收端准备好接收更多数据。

#### **模式解释**

- **Nominal half-full mode**（半满模式）： 
  - 缓存保持中等填充状态，既不会过满也不会过空。 
  - 该模式下的数据流连续且流畅，适用于大多数数据传输场景，能够减少延迟。

- **Nominal empty mode**（空模式）： 
  - 缓存尽可能保持空，数据尽快从缓存中传输到接收端。 
  - 这种模式适用于高流量场景，确保缓存不至于积压过多数据，从而减少延迟。

### **USB Gen1 和 SATA 设置**

在 **USB Gen1** 和 **SATA** 中，`Elasticity Buffer Mode` 有两个选项：
1. **0 = nominal half-full mode**（半满模式）：系统通常保持缓存有一半的数据，平衡流量，减少数据等待时间。
2. **1 = nominal empty mode**（空模式）：缓存尽量保持空，确保数据迅速传输，不会积压。

### **PCIe 和 USB Gen2 设置**

对于 **PCIe** 和 **USB Gen2**，只支持 **nominal half-full mode（半满模式）**：
- **PCIe** 和 **USB Gen2** 的 **Elasticity Buffer** 必须保持一定的填充水平，不能完全空置。
- 这种设置有助于保证数据流的稳定性，并减少因缓冲区空置而导致的数据丢失或**回传延时**。

### **总结**

- **USB Gen1** 和 **SATA** 支持两种模式：半满模式（0）和空模式（1），优化数据传输的缓存区填充。
- **PCIe** 和 **USB Gen2** 只支持 **半满模式**，保证数据流的平稳，避免缓存过空导致的延迟或数据丢失。

---
### 事务层 (TLP) 延迟分析

| 影响因素 | 机理说明 | 延迟表现 |
|----------|----------|----------|
| **链路深度** | PCIe 链路通常采用多级 PIPE/PHY 接口，每一级都有寄存器、FIFO 和 elastic buffer。TLP 从 RC 发送到 EP 时，需要经过整个链路深度，链路深度越大，流水级数越多，延迟累积越明显。 | 增加 1~3 个 PIPE 时钟周期/级，取决于 PIPE 宽度和数据打包方式 |
| **RC→EP DMA buffer** | 大多数 PCIe 设备（尤其是网卡/存储卡）在 RC 或 EP 侧有 DMA buffer。TLP 需要排队等待 DMA engine 发起或完成数据拷贝。Buffer 空闲度、DMA width 与 burst 配置直接影响延迟。 | 当 buffer 空闲，延迟接近理论 PIPE 时钟延迟；Buffer 繁忙时可能增加几十 ns ~ 百余 ns 延迟 |
| **AXI/NoC 时序** | 内部系统总线（如 AXI 或 NoC）处理 PCIe TLP 时会引入额外排队、仲裁和传输延迟。例如，从 L2 cache 到 PCIe TX buffer 可能需要多个 AXI transactions，每个 transaction 会经过仲裁和 pipeline。 | 对应数据路径每级可能增加 1~3 个 AXI 时钟周期；总延迟随报文长度和总线拥塞度增加而增加 |
| **报文长度与拆包** | TLP 按 128/256-bit width 在 PIPE 接口传输，长报文可能被拆分为多个 TLP segment，段间存在 pipeline stall 或 flow control 延迟。 | 对小报文影响小，对大报文（如 4KB、8KB）可能增加额外 1~4 个 PIPE 时钟周期的延迟 |
| **Flow Control / Replay** | PCIe DLL 层维护 credits，当 TLP 超过可用 credit 时会暂停发送；如果出现 error 或 replay，会增加额外延迟。 | RTT 分布可能扩展，极端情况下增加 10~20ns，但通常 <0.1% 帧受到影响 |

**总结角度**：

**事务层延迟**主要是内部系统和数据通路引起，而不是 PHY/PLL 时钟架构直接引起的。

TLP 延迟受报文长度、内部缓冲、NoC/AXI pipeline 和 flow control 协议的累积影响。

短报文 延迟接近 PIPE / PHY 时钟周期延迟，而 长报文 延迟会被 buffer 排队和 pipeline 级数放大。

对于网络设备性能，**事务层延迟的波动**可能导致 RTT 分布轻微扩展，但平均延迟影响远小于链路速率和 PHY jitter 造成的抖动。
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/0858d328-0aba-4931-a197-ca52bf51d031" />


** 收包方向延迟组成（高层分析）**

** TLP 到达 RC/CPU **

- 链路延迟：PCIe SerDes/PHY、链路层协议处理（LTSSM、DLLP/ACK）。

- RC 接收缓冲区：DMA buffer 或上层接收 ring buffer。

** DMA 或内存写入 ** 

- AXI/NoC 传输延迟：RC内部或片上总线传输。

- 内存访问延迟：L1/L2/L3 cache、内存控制器。

** 上层协议处理** 

- 驱动或中间件处理：中断触发、队列处理。

- 应用层读取：CPU cache hit/miss、内存访问。
<img width="861" height="292" alt="image" src="https://github.com/user-attachments/assets/08805409-2dc5-41ad-b047-381342dc71e1" />

[EP发送TLP]
       │
       ▼
  ┌─────────────┐
  │ PCIe PHY/SerDes │
  └─────────────┘
       │
       ▼
  ┌─────────────┐
  │ Link Layer   │
  │(DLLP/ACK)    │
  └─────────────┘
       │
       ▼
  ┌─────────────┐
  │ RC DMA Buffer│
  └─────────────┘
       │
       ▼
  ┌─────────────┐
  │ AXI/NoC     │
  │传输至内存    │
  └─────────────┘
       │
       ▼
  ┌─────────────┐
  │ Memory/Cache│
  │ (L1/L2/L3) │
  └─────────────┘
       │
       ▼
  ┌─────────────┐
  │ Driver/CPU  │
  └─────────────┘
       │
       ▼
   [应用层读取]


** 每一层可标注典型延迟范围**，比如：

- PCIe PHY/SerDes：1~5 ns per lane

- DMA buffer：几十到几百 ns

- AXI/NoC：几十 ns

- Memory：L1 hit 1-2 cycles, DRAM miss 数十~百 ns

- Driver/CPU：几十~几百 ns


**说明：**  
- 每一层的延迟仅为典型值，实际会受报文长度、链路带宽、缓存命中率、NoC负载等影响。  

---


## 收发包瞬间抖动（秒级）可能来源分析

客户反馈：收发包瞬间抖动 delay 达到 **S 级（秒级）**。这个不是普通链路/缓存延迟（ns~μs）能产生的，而是属于**系统级或者软件/调度级**问题。我们可以按层次分析可能原因：


---

## 1️⃣ 硬件链路层（PHY / Link / TLP）
- **组成**：PCIe SerDes、Link Layer、事务层、RC/EP DMA buffer  
- **延迟量级**：ns ~ μs  
- **结论**：不可能引入秒级抖动，硬件本身只有轻微波动。

---

## 2️⃣ SoC 内部互连 / 内存访问
- **组成**：AXI/NoC、缓存访问、内存控制器排队  
- **延迟量级**：几十 ns ~ 数百 μs（极端拥塞下）  
- **可能导致延迟增加的情况**：
  - DMA buffer 被阻塞（内存带宽饱和、缓冲区溢出）  
  - 内存控制器 arbitration 导致长时间等待  

> 注意：一般情况下秒级延迟仍不太可能出现。

---

## 3️⃣ 驱动 / 操作系统 / 软件调度
- **组成**：中断处理、线程调度、锁竞争、retry-loop  
- **延迟量级**：μs ~ 秒级  
- **可能原因**：
  - 中断被延迟或阻塞（高优先级任务占用 CPU）  
  - 收包线程或驱动被阻塞（等待锁或资源）  
  - 内存抖动（cache miss、page fault）  
  - 异常 retry-loop（如收包 ring buffer 溢出，spinlock 等待）

---

## 4️⃣ 系统级 / 外部因素
- 电源管理 / CPU 频率调节（DVFS 或 sleep 模式暂停核心）  
- 任务优先级冲突（实时任务 vs 非实时任务）  
- 外部 I/O 干扰（总线占用、DMA 突发阻塞）

---

## ✅ 初步结论
- 秒级抖动 **绝大概率是软件 / 调度层引入的**  
- 硬件链路或内存访问不可能直接造成秒级延迟  
- 高优先级怀疑点：
  1. 中断延迟 / 丢失  
  2. 收包线程 / 驱动阻塞（锁、mutex、retry-loop）  
  3. DMA buffer 溢出或等待  
  4. 系统频率调节或核心休眠

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/53bc4242-6509-4a50-a2b6-14b1ef5fe18e" />

---
