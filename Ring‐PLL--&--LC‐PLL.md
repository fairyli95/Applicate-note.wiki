Acknowledgments：
https://www.delroy.com/PLL_dir/pll.htm

<img width="842" height="543" alt="image" src="https://github.com/user-attachments/assets/9177498a-9e5c-48c3-a329-318858384aca" />
<img width="705" height="195" alt="image" src="https://github.com/user-attachments/assets/08c5be5a-fda4-4389-89b6-e26b60ce3c9e" />

## PVT Variation + Mismatch 导致大带宽（BW）变化的机理分析

### 1. PVT Variation 与器件 Mismatch 的本质影响
在先进制程（7nm / 5nm / 3nm）下，**Process / Voltage / Temperature（PVT）variation** 与 **device mismatch** 对模拟/混合信号模块（PLL、VCO、PHY、DDR）的影响被显著放大，主要体现在：

- MOS 阈值电压（Vt）分布离散  
- gm / ro / Cgs / Cgd 偏差  
- 电阻、电容工艺误差  
- 温度与电压引起的非线性变化  

上述因素直接改变 **环路增益、极点位置与系统稳定性**，使得同一设计在不同芯片上表现差异显著。

---

### 2. VCO Gain 大幅变化的来源（例如 3× 变化）

#### 2.1 VCO Gain（Kvco）定义

<img width="177" height="77" alt="image" src="https://github.com/user-attachments/assets/d784be42-2488-462f-aeb1-187fae3c3fd4" />


在理想设计中，Kvco 处于受控范围；但在实际 silicon 中，受以下因素影响：

- 不同工艺角（SS/TT/FF）  
- 电压与温度漂移  
- 电流镜与 varactor mismatch  

Kvco 可能出现 **2–3× 的变化幅度**。

---

#### 2.2 Kvco 变化对 Loop Bandwidth 的影响
PLL 环路带宽近似满足：

<img width="237" height="47" alt="image" src="https://github.com/user-attachments/assets/8fa2c020-b57d-4f03-a6b2-4acdddf4c7ad" />


因此：

- **Kvco ×3 ⇒ Loop BW ×3**  
- BW 过大：
  - Reference / supply noise 直通  
  - 抖动（RJ / PJ）显著放大  
  - Spur 增强，易出现瞬态 unlock  
- BW 过小：
  - 锁定时间变长  
  - 温漂与 DVFS 跟踪能力下降  
  - 容易产生 drift / unlock  

---

### 3. 噪声运行环境（Noisy Operating Environment）的叠加效应

真实系统运行环境中，PLL / PHY 并非处于理想供电条件：

- IR-drop  
- Ldi/dt 引起的瞬态压降  
- 高频电源纹波  
- substrate / well 噪声耦合  
- 数字逻辑开关噪声回注模拟域  

当 **Loop BW 偏大** 时，上述电源噪声会被直接调制到 VCO 控制端，表现为：

- 随机抖动（Random Jitter）  
- 周期性抖动（Periodic Jitter）  
- 瞬态失锁或频率偏移  

---

### 4. 多核 CPU + GPU + Memory Controller 的系统级放大效应

#### 4.1 并发工作负载带来的电源噪声特征
在真实 workload 或 SLT 场景下：

- 多核 CPU 满载  
- GPU / NPU 高并行计算  
- DDR 控制器高并发访问  
- DMA + PCIe + NOC 仲裁  

会引发：

- 大幅、快速的电流跃迁  
- 宽频谱、高幅值的电源噪声  
- 与 PLL / DDR 工作频率形成拍频（beat frequency）

---

#### 4.2 对 PLL / DDR / PHY 的具体影响
- **PLL**：
  - BW 偏大 → 电源噪声直通  
  - BW 偏小 → DVFS 跟踪失败  
- **DDR**：
  - DQS/DQ 抖动放大  
  - Read / Write margin 急剧缩小  
- **PHY**：
  - Input buffer settling time 被扰动  
  - Read preamble 不充分导致采样失败  

👉 这类系统级问题在 ATE / Scan / MBIST 中几乎无法触发。

---

### 5. 为什么 SLT 特别容易暴露此类问题

SLT 同时具备：

- 真实系统级 workload  
- 真实电源网络与噪声环境  
- 高温 / 低压 corner  
- 长时间运行与老化应力  

因此，SLT 能有效筛选出：

- Kvco corner 未完全覆盖的芯片  
- Loop bandwidth 设计 margin 不足  
- 电源噪声敏感的 PLL / DDR / PHY  
- 系统级 jitter / timing 边界缺陷  

---

### 6. 工程结论（可直接引用）

> **PVT variation 与器件 mismatch 会导致 VCO gain 出现数倍变化，从而引起 PLL loop bandwidth 的显著偏移。在多核高负载与强噪声环境下，该偏移被系统级功耗与电源噪声进一步放大，最终表现为 sporadic timing failure、DDR margin collapse 或 PLL 瞬态失锁。**

> **System Level Test（SLT）是唯一能够在真实噪声与工作条件下有效暴露并筛选此类系统级边界缺陷的测试手段。**

---

<img width="908" height="668" alt="image" src="https://github.com/user-attachments/assets/8ed84a81-0cbd-4c0e-86b3-b2ff4205a63e" />

<img width="918" height="632" alt="image" src="https://github.com/user-attachments/assets/92a20968-5b09-49aa-bd37-a21cc9831994" />

<img width="912" height="577" alt="image" src="https://github.com/user-attachments/assets/27cb602e-81ca-4e25-81f0-410d675f6d81" />
<img width="931" height="605" alt="image" src="https://github.com/user-attachments/assets/079937e8-29a5-4873-8b65-1ef454682a43" />

<img width="913" height="592" alt="image" src="https://github.com/user-attachments/assets/ee89d33a-528c-47dd-83c6-6adbeefa961d" />

<img width="870" height="667" alt="image" src="https://github.com/user-attachments/assets/a0a8b9f8-e296-4ccb-bf36-413d26411a63" />

<img width="896" height="653" alt="image" src="https://github.com/user-attachments/assets/0d442835-ad63-4546-ae3f-014717bfa53c" />

<img width="857" height="647" alt="image" src="https://github.com/user-attachments/assets/85291450-40f3-4a84-8515-639e18361b43" />

<img width="901" height="616" alt="image" src="https://github.com/user-attachments/assets/a7563bf1-fe24-44fd-b142-e3e13c6e44ba" />


在相同频率（2.5 GHz）、相同积分带宽（1 MHz–1.25 GHz）下，
Ring-PLL 的 RMS jitter 不仅均值更大，而且 PVT / mismatch 引起的分布展宽远大于 LC-PLL。

## RMS Jitter 分布对比分析（LC-PLL vs Ring-PLL）

### 1. 测试背景与条件
- 工作频率：**2.5 GHz**
- 抖动指标：**RMS Jitter（fs）**
- 积分带宽：**1 MHz – 1.25 GHz**
- 样本数量：**27 颗芯片**（包含 **Vt 与电阻 skew wafer**）

该结果为跨 wafer / die 的 **silicon 实测统计数据**，用于评估 PVT variation 与器件 mismatch 对 PLL 抖动分布的影响。

---

### 2. LC-PLL 的 RMS Jitter 分布特征
- RMS jitter 范围约为：
  - **~500 fs → ~650 fs**
- 分布特性：
  - 分布集中，中位数稳定
  - 累积分布曲线较陡
  - 尾部（tail）较短

**结论：**  
LC-PLL 对 PVT variation 与器件 mismatch 的敏感度较低，die-to-die jitter 离散度有限。

---

### 3. Ring-PLL 的 RMS Jitter 分布特征
- RMS jitter 范围约为：
  - **~900 fs → ~1100 fs**
- 分布特性：
  - 整体均值明显高于 LC-PLL
  - 累积分布曲线更平缓
  - 尾部显著拉长，离散度大

**结论：**  
Ring-PLL 的 jitter 对 PVT 与 mismatch 极为敏感，不同芯片之间存在明显差异。

---

### 4. 物理机理分析

#### 4.1 VCO 架构差异的本质影响
| 项目 | LC-PLL | Ring-PLL |
|------|--------|----------|
| 振荡机理 | LC tank | Delay cell |
| 主导噪声 | 热噪声 | 延迟噪声 + 电源噪声 |
| Kvco 稳定性 | 高 | 对 PVT 极敏感 |
| 电源抑制（PSRR） | 高 | 低 |

Ring-VCO 的振荡频率由多个 delay cell 累加而成，而 delay 对 Vt、电压与温度呈强非线性关系。

---

#### 4.2 Kvco Variation 引发的 Loop Bandwidth 放大效应
在 Ring-PLL 中，由于：
- delay cell gm 偏差
- bias current 漂移
- 负载电容 mismatch

可导致 **Kvco 出现 2–3× 变化**，进而引起：

- Loop bandwidth 成倍变化
- 抖动积分带宽内噪声放大
- die-to-die RMS jitter 显著拉开

---

#### 4.3 电源噪声直通效应
Ring-VCO 的 delay cell 对 VDD 噪声高度敏感：

- 多核 CPU / GPU / DDR 并发活动
- 引发 Ldi/dt 与 IR-drop
- 电源噪声直接调制相位

相比之下，LC tank 对高频电源噪声具有天然滤波能力。

---

### 5. 系统级影响与 SLT 相关性

在真实系统或 SLT 场景下：

- 多核并行计算
- DDR 高频访问
- GPU / NPU 高负载
- 高温 / 低压运行条件

上述因素会进一步放大 Ring-PLL jitter 的 PVT 分布，可能导致：

- DDR read / write margin 收缩
- SerDes BER 上升
- Sporadic timing failure
- 系统级 hang 或 silent data corruption

该类问题在 ATE / Scan / MBIST 环境中通常无法触发。

---

### 6. 工程结论（可直接引用）

> 在相同工作频率与积分带宽条件下，Ring-PLL 相比 LC-PLL 不仅具有更高的 RMS jitter 均值，其 jitter 分布对 PVT variation 与器件 mismatch 也显著更敏感。  
>  
> 跨 wafer 的 Vt 与电阻偏差可导致 Ring-PLL 出现数百飞秒级的 die-to-die jitter 展宽，在多核高负载与强电源噪声环境下进一步放大，最终表现为系统级时序边界问题。  
>  
> System Level Test（SLT）是当前唯一能够在真实工作条件下有效暴露并筛选此类 PLL jitter 边界缺陷的测试手段。

