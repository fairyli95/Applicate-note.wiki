
---

## 一、上电与基础硬件初始化阶段

1. **上电，等待 VDD 稳定**  
   - 确保 VDD / VDDQ / VDDSPD 等电源满足上升斜率与稳定时间要求  
   - 满足 JEDEC 对 RDIMM 上电时序规范  

2. **PLL 初始化配置**  
   - 配置 PHY / Controller / RCD / Clocking 相关 PLL  
   - 等待 PLL Lock 稳定  

3. **PHY 初始化配置**  
   - 初始化 DDR PHY 内部状态机  
   - 复位 RX/TX 通道、FIFO、延迟线等  

4. **使能 ALERT_RX 通路**  
   - 打通 ALERT_n 接收路径  
   - 为后续 RCD / DRAM training 错误与返回信息做准备  

---

## 二、PHY 基础校准与 IO 初始化

5. **初始化 DQ 与 AC 的 Master Delay Line**  
   - 用于周期性校准（Periodic Calibration）  
   - 提供全局时间基准  

6. **初始化 IO，配置 PVT 相关参数**  
   - 根据工艺 / 电压 / 温度（PVT）设置驱动、ODT、偏置  
   - 初始化 RX/TX 模式  

7. **初始化 PTG（Pattern Generator）**  
   - 配置 DFI 相关 delay 值  
   - 准备后续训练与自测试激励  

8. **完成 DFI_PHYUPD_REQ / ACK 握手**  
   - Controller ↔ PHY 同步完成  
   - 标志 PHY 初始化完成  

---

## 三、RCD / I3C 初始化与前期 Training

9. **初始化 I3C**  
   - 建立 Controller 与 RCD 之间的 I3C 管理通道  

10. **PTG 发送 PTG_RESET，拉高 DRST_N**  
    - 释放 RCD / DRAM 复位  
    - 模块进入可配置状态  

11. **配置 ALERT_n 采样**  
    - I3C 配置完成  
    - Sub-channel 通过 ALERT_n 返回采样结果  

---

## 四、RCD 相关 Training（DDR5 RDIMM 核心）

12. **DCS Training（Delay Control Signal）**  
    - I3C 配置 RW02  
    - 进入当前 DCS training 模式  

13. **DCS Vref Training**  
    - I3C 配置 RW[49:48]  
    - 调节 RCD 内部 Vref_CS  

14. **DCA Training（Delay Control Address）**  
    - I3C 配置 RW02[3:0]  
    - 进入当前 DCA training  

15. **DCA Vref Training**  
    - I3C 配置相关寄存器  
    - 优化 Address/Command 接收裕度  

16. **解除 RCD Block**  
    - 完成 RCD 内部 training  
    - 准备进入 DRAM 侧初始化  

---

## 五、DRAM 初始化与 RCD 收尾配置

17. **DRAM 初始化配置**
   - PTG 发送：
     - MR5 命令  
     - NOP 命令  
     - MPC 命令  
   - 完成 DRAM 基本模式设置  

18. **QCS Training（Command/Control Skew）**  
   - 校准 Command/Clock 相关偏移  

19. **QCA Training（Command/Address Alignment）**  
   - 优化 Command 与 Address 的相位关系  

20. **完成 RCD 相关 Training**  
   - 关闭 RCD Pass-Through 模式  
   - RCD 进入正常工作状态  

---

## 六、DRAM PHY 侧精细 Training

21. **DRAM Gate Leveling**  
    - 校准 DQS Gate 打开窗口  

22. **DRAM Write Leveling**  
    - 校准写时序（CK ↔ DQS）  

23. **DRAM Read Leveling**  
    - 校准读数据采样点  

24. **DRAM WDQ Training**  
    - 优化写数据 DQ 相位与幅度  

---

## 七、初始化完成与后续操作

25. **DRAM 初始化完成**  
    - Controller / PHY / RCD / DRAM 全链路就绪  

26. **PTG 产生自测试激励或进入其他操作**  
    - 内建测试（BIST）  
    - 进入系统级内存访问  

---

## 八、流程总结

> DDR5 RDIMM 初始化是一个  
> **PHY → RCD → DRAM → 协议 → 时序 → 电压**  
> 多层耦合、强顺序依赖的复杂流程。  
>  
> 任何一个阶段的 marginal 失效，都可能在  
> **高温 / 低压 / 老化 / 高并发** 场景下被放大，  
> 这也是 SLT 与系统级验证至关重要的原因。

---

# DDR5 RDIMM 初始化流程  
## —— Training Fail 高风险步骤标注与机理说明

> ★★★ = 高风险（量产 / SLT 常见）  
> ★★☆ = 中风险  
> ★☆☆ = 低风险  

---

## 一、上电与基础初始化阶段

1. 上电，等待 VDD 稳定 ★★☆  
   - **风险点**：VDD/VDDQ 上升斜率、时序不满足  
   - **现象**：后续 training 全部 fail、行为不一致  
   - **排查**：示波器确认上电波形、PMIC 时序  

2. PLL 初始化配置 ★★☆  
   - **风险点**：低压/高温下 PLL lock margin 不足  
   - **现象**：training 偶发 fail、频点敏感  
   - **排查**：PLL lock 状态、jitter/供电噪声  

3. PHY 初始化配置 ★☆☆  
   - 通常较稳定，除非 reset / clock 异常  

4. 使能 ALERT_RX 通路 ★★☆  
   - **风险点**：RX sampling point 未就绪  
   - **现象**：RCD training 反馈异常  

---

## 二、PHY / IO 相关高风险阶段

5. 初始化 DQ / AC Master Delay Line ★★★  
   - **高风险原因**：
     - delay line PVT 敏感  
     - 基准偏移将放大后续所有 training 误差  
   - **典型现象**：
     - 不同 channel / dimm 结果差异巨大  
   - **排查重点**：
     - delay code 分布是否贴边  
     - 高温/低压是否明显漂移  

6. 初始化 IO，配置 PVT 参数 ★★★  
   - **高风险原因**：
     - Drive / ODT / bias 初值不合理  
   - **现象**：
     - training window 极窄  
     - read/write leveling 不收敛  
   - **排查**：
     - 初始 Vref / ODT 扫描  

7. 初始化 PTG / DFI delay ★★☆  
   - **风险点**：DFI timing 偏差  
   - **现象**：DFI handshake 后训练异常  

8. DFI_PHYUPD_REQ / ACK ★☆☆  
   - 通常只有状态机 bug 才会失败  

---

## 三、RCD / I3C Training（最易失败区域）

9. 初始化 I3C ★★☆  
   - **风险点**：I3C 频率 / 时序  
   - **现象**：RCD 无响应  

10. PTG_RESET / DRST_N 释放 ★★☆  
    - **风险点**：reset 去使能窗口  
    - **现象**：后续训练全 fail  

11. ALERT_n 采样配置 ★★☆  
    - **风险点**：采样时序边界  
    - **现象**：training 返回结果随机  

---

### ★★★ RCD Training 核心高风险段 ★★★

12. **DCS Training** ★★★  
    - **高风险原因**：
      - Control 信号路径长  
      - 极度 PVT 敏感  
    - **现象**：
      - training 不收敛  
      - 重跑结果差异大  

13. **DCS Vref Training** ★★★  
    - **风险原因**：
      - Vref 窗口极窄  
    - **现象**：
      - 成功点靠边  
      - 温度变化即 fail  

14. **DCA Training** ★★★  
    - **风险原因**：
      - 地址/命令并行扇出大  
    - **现象**：
      - 特定 rank / subch fail  

15. **DCA Vref Training** ★★★  
    - **风险原因**：
      - AC path + noise coupling  
    - **现象**：
      - 高温 fail、常温 pass  

16. 解除 RCD Block ★☆☆  
    - 若前面成功，通常稳定  

---

## 四、DRAM 初始化与命令训练

17. DRAM 初始化配置 ★★☆  
   - **风险点**：MR 配置不匹配  
   - **现象**：后续 DRAM training fail  

18. QCS Training ★★★  
   - **风险原因**：
     - Command ↔ Clock skew  
   - **现象**：
     - 初始化阶段 OK，跑压测 fail  

19. QCA Training ★★★  
   - **风险原因**：
     - Command/Address margin 小  
   - **现象**：
     - 随机 command error  

20. 关闭 RCD Pass-through ★☆☆  

---

## 五、DRAM PHY Training（传统高风险区）

21. **DRAM Gate Leveling** ★★★  
   - **高风险原因**：
     - DQS 窗口随 PVT 漂移大  
   - **现象**：
     - 读不稳定  
     - 训练值贴边  

22. **DRAM Write Leveling** ★★★  
   - **风险原因**：
     - CK ↔ DQS 对齐困难  
   - **现象**：
     - 写数据错误  

23. **DRAM Read Leveling** ★★★  
   - **风险原因**：
     - RX margin 本就最小  
   - **现象**：
     - bit error / rank fail  

24. **DRAM WDQ Training** ★★☆  
   - **风险原因**：
     - 数据眼高度不足  
   - **现象**：
     - 长时间压力后 fail  

---

## 六、经验结论（可直接引用）

> DDR5 RDIMM training fail 高度集中在：  
> **Delay 基准建立 → RCD AC/DCS/DCA → DRAM Gate/Read Leveling**  
>  
> 本质原因是：  
> **PVT 漂移 + 电源噪声 + AC/DQ 路径极度边界化**。  
>  
> 因此这些步骤是：  
> - SLT 高温 / 低压 / 老化最敏感点  
> - Margin Policy 与 DTCO 的关键抓手

---

## DDR5 RDIMM Training Fail 热力图（PVT × 训练步骤）

**图例说明**
- 🔴 极高风险（最常见 fail 点 / SLT 杀手）
- 🟠 高风险
- 🟡 中风险
- 🟢 低风险 / 基本稳定

---

### 1️⃣ 上电 & PHY 基础阶段

| 步骤 | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| VDD 上电稳定 | 🟡 | 🟡 | 🟢 | 🟢 | 供电时序不稳会放大后续问题 |
| PLL 初始化 | 🟠 | 🟠 | 🟡 | 🟡 | 高温低压偶发 lock fail |
| PHY Reset / Init | 🟢 | 🟢 | 🟢 | 🟢 | 除非时钟异常 |

---

### 2️⃣ Delay / IO 基准建立（第一道生死线）

| 步骤 | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| **DQ/AC Master Delay Line 初始化** | 🔴 | 🔴 | 🔴 | 🟠 | 一旦偏，后面训练整体偏移 |
| **IO PVT 参数初始化** | 🔴 | 🔴 | 🟠 | 🟠 | Drive / ODT 初值决定 margin |
| DFI / PTG delay 配置 | 🟠 | 🟡 | 🟡 | 🟡 | 常被误判为根因 |

---

### 3️⃣ RCD / I3C / ALERT（DDR5 特有高风险区）

| 步骤 | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| I3C 初始化 | 🟠 | 🟡 | 🟡 | 🟡 | I3C 时序/上拉敏感 |
| ALERT_RX 采样配置 | 🟠 | 🟠 | 🟡 | 🟡 | 采样点与电平门限 |
| DRST_n 释放 | 🟠 | 🟠 | 🟡 | 🟡 | reset window 较窄 |

---

### 4️⃣ RCD Training（最容易 SLT / HTOL fail）

| RCD Training | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| **DCS Training** | 🔴 | 🔴 | 🔴 | 🟠 | AC 路径最长 |
| **DCS Vref Training** | 🔴 | 🔴 | 🟠 | 🟠 | Vref 窗口极窄 |
| **DCA Training** | 🔴 | 🔴 | 🔴 | 🟠 | 地址并行扇出 |
| **DCA Vref Training** | 🔴 | 🔴 | 🟠 | 🟠 | 高温最致命 |

---

### 5️⃣ DRAM Command / Clock Training

| 步骤 | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| QCS Training | 🔴 | 🟠 | 🟠 | 🟡 | CK–CMD skew |
| QCA Training | 🔴 | 🟠 | 🟠 | 🟡 | CMD/ADDR margin 小 |

---

### 6️⃣ DRAM PHY Training（传统但依旧致命）

| DRAM Training | 低压 | 高温 | 慢角 | 快角 | 量产经验 |
|---|---|---|---|---|---|
| **Gate Leveling** | 🔴 | 🔴 | 🟠 | 🟡 | DQS 漂移 |
| **Write Leveling** | 🔴 | 🟠 | 🟠 | 🟡 | CK–DQS 对齐 |
| **Read Leveling** | 🔴 | 🔴 | 🟠 | 🟡 | RX margin 最小 |
| WDQ Training | 🟠 | 🟠 | 🟡 | 🟡 | 次要影响 |

---

## 总结（工程视角）

> DDR5 RDIMM Training Fail 热点主要集中在：  
> **Delay 基准建立 → RCD DCS / DCA（尤其 Vref） → DRAM Gate / Read Leveling**  
>
> 对 **低压 + 高温 + 慢角** 组合最为敏感，是 **SLT / HTOL / RMA** 的主要杀伤点。
