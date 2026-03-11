VCO 校准（Voltage-Controlled Oscillator Calibration，压控振荡器校准）是高速 SerDes / PCIe PHY 中非常关键的一个步骤，主要目的是让接收端（RX）的时钟恢复电路（CDR）和数据采样点与发送端（TX）的时钟频率和相位对齐，从而保证低抖动、高可靠的链路传输。

下面用最清晰的结构，完整解释 VCO 校准的典型流程（以 PCIe PHY 为例，实际不同厂商 IP 细节略有差异，但大框架一致）。

### 1. VCO 校准在整个链路训练中的位置

VCO 校准通常发生在链路训练的**早期到中期阶段**，大致顺序如下：

```
Detect → Polling → Configuration → Recovery → L0（正常工作）
                  ↑
             VCO 校准在这里启动（或在 Recovery 前）
```

- **Detect / Polling**：检测对端是否存在、链路是否可达。
- **Configuration**：协商速率、宽度、预加重等。
- **Recovery**：链路重训练、均衡调整（VCO 校准常在这里跑）。
- **L0**：链路稳定，进入正常数据传输。

VCO 校准失败 → 链路基本无法进入 L0（或反复回退到 Recovery）。

### 2. VCO 校准的典型流程（步步拆解）

大多数 PHY 的 VCO 校准 FSM（状态机）会按以下步骤执行：

#### Step 1：准备阶段（Prerequisite）
- 电源域上电完成（RX_PWR_STATUS = 1）
- 初始上电序列完成（INIT_PWRUP_DONE = 1）
- 带隙参考电压/电流就绪（BG_STATE_STATUS 正常）
- 参考时钟（Refclk）稳定
- MPLL（如果使用）调谐完成（MPLLA/B_TUNE_DONE = 1）

#### Step 2：触发启动
- 软件/固件写寄存器启用 VCO 校准（RX_VCO_CAL_EN = 1 或 FAST_RX_VCO_CAL = 1）
- 或链路训练 FSM 自动触发（进入 Polling/Configuration 后）

#### Step 3：粗调阶段（Coarse Tuning）
- VCO 工作在开环（open-loop）模式
- 固定控制电压（Vctrl），让 VCO 自由振荡
- 用参考时钟（Refclk）作为基准，对 VCO 输出频率进行计数
- 比较 VCO 计数器（VCO_CNTR）和 Refclk 计数器（REF_CNTR）
- 根据频率偏差，逐步调整 VCO 粗调码（coarse code），通常是二分搜索或线性搜索
- 目标：让 VCO 频率接近目标频率（±5–10% 范围内）
- 寄存器体现：RX_VCO_STAT_0 / RX_VCO_STAT_1 中的粗调码变化

#### Step 4：细调阶段（Fine Tuning）
- 切换到闭环（closed-loop）模式
- 用更精细的电压控制（Vctrl DAC）或数字码微调
- 继续比较频率偏差，直到误差小于目标阈值（通常 < 100–500 ppm）
- 寄存器体现：RX_VCO_STAT_2 中的 VCO_CNTR_FINAL（最终计数结果）
  - 如果 VCOCLK_TOO_FAST = 1 → 频率偏高
  - RX_VCO_CORRECT = 1 → 频率正确
  - RX_VCO_UP = 1 → VCO 已准备好

#### Step 5：完成判定
- 满足收敛条件（频率误差 < 阈值）
- 设置 RX_VCO_CAL_DONE = 1（或 FAST_RX_VCO_CAL = 1）
- 进入后续阶段：CDR 锁定、均衡调整、链路进入 L0

#### Step 6：超时保护
- 如果超过最大校准时间（RX_VCO_CAL_TIME_0/1 设置的值）
- FSM 超时复位 → RX_VCO_CAL_DONE = 0，所有状态回 0

### 3. 常见失败场景（为什么 VCO 校准没完成）

结合你之前的情况（PWR/INIT 正常，但 VCO 相关全 0）：

| 失败现象                     | 常见原因                              | 对应寄存器特征                     |
|------------------------------|---------------------------------------|------------------------------------|
| VCO 校准没启动               | 链路没 up / 没检测到对端              | RX_VALID_OVRD = 0, PCS_RX_IN = 0   |
| 校准被软件/固件跳过          | Gen3 模式下 bypass VCO                | FAST_RX_VCO_CAL = 0, SKIP_xxx = 1  |
| MPLL / Refclk 未就绪         | MPLL 调谐失败                         | MPLLA/B_TUNE_DONE = 0              |
| 超时或硬件看门狗复位         | 校准时间超限                          | RX_VCO_CAL_TIME 计数达最大值       |
| PHY 被 disable               | BIOS / 驱动没 enable 该 Lane          | RX_PWR_STATUS = 0 或 INIT_PWRUP_DONE = 0（但你说正常） |

**你的情况**（PWR/INIT 正常，但 VCO 未完成）：  
**最可能的原因是：链路训练没有走到需要 VCO 校准的阶段**（即没有完成 Polling → Configuration 的握手，或者对端没响应）。  
因为 VCO 校准不是无条件自动跑的，它依赖链路 FSM 推进到特定状态。

### 总结一句话

VCO 校准是一个**依赖链路训练状态的子流程**：  
PWR 和 INIT 只是“硬件活着”，但如果链路没 up（no TS1/TS2 handshake, no valid partner），VCO FSM 就不会被触发，所以校准没完成，相关寄存器保持全 0。

**下一步建议**：  
检查这些 PHY 的 **RX_VALID_OVRD**、**PCS_RX_IN**、**CDR_STAT** 是否为 0，以及对应 BDF 的 **LnkSta** 是否为 Width x0 或 Link down。  
如果这些也异常，就基本可以确认：**链路压根没建立**，VCO 自然不跑。

需要我帮你写命令批量查这些寄存器吗？或分析具体某个 PHY 的 BDF？随时说！