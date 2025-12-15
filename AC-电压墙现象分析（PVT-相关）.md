
### 现象概述
在 AC 路径上观察到**明显的电压墙（Voltage Wall）**现象，  
且在 **相同电压点（0.84V / 2.5G）** 下，**低温条件下的风险显著高于高温**，尤其在 **FS / FF 角** 表现更为突出。


---

### 通过率对比数据

| 工艺角 | 低温通过率 | 高温通过率 | Δ（高温 - 低温） |
|---|---|---|---|
| **TT** | 89.3% | 92.0% | +2.7% |
| **FS** | **55.9%** | **75.0%** | **+19.1%** |
| **FF** | 81.3% | 86.1% | +4.8% |

---

### 关键结论
- **低温风险 > 高温风险**  
  在相同电压下，低温条件更容易触发 AC 电压墙。
- **FS 角最为敏感**  
  FS + 低温组合下通过率骤降（仅 55.9%），呈现典型的 **margin collapse**。
- **并非单纯热失效问题**  
  该现象不符合传统“高温更危险”的直觉，属于 **速度 / 偏置 / AC 路径耦合型失效**。

---

### 可能机理（工程推断）

1. **低温下器件速度过快**
   - FF / FS 角在低温下驱动增强
   - AC 路径上 **launch / capture skew 被放大**

2. **AC 路径存在隐性 hold-like 约束**
   - 低温 → 延迟压缩
   - 触发 AC 类似 hold violation / window violation

3. **电压墙特征明显**
   - 0.84V 附近为临界点
   - 电压微调无法线性改善通过率

---

### 工程建议
- **AC 路径需引入低温 corner 的 margin policy**
- **FS / FF 角在低温需额外 guard-band**
- SLT / bring-up 中建议：
  - 增加 **低温 + 低压 + 高速** 组合覆盖
  - 避免仅依赖高温筛选

---

### 一句话总结
> **AC 电压墙在低温条件下风险更高，FS 角最脆弱，属于典型的“速度过快导致的 AC margin 崩塌”问题，而非传统热失效。**

---
## AC 电压墙在低温条件下更严重的根因分析

### 1. 低温 ≠ 更安全：器件“过快”是核心矛盾

在先进工艺下，**低温并不是简单的 margin 提升**，而是会引入新的失效模式。

#### 低温对晶体管的直接影响
- 载流子迁移率 μ ↑↑
- 驱动电流 Idsat ↑
- 有效门延迟 ↓

➡ **逻辑路径整体变快，但并非等比例变快**

---

### 2. AC 路径存在非对称收缩（Skew Amplification）

AC 路径通常包含：
- launch FF
- 组合逻辑
- clock tree / local clock buffer
- capture FF

在低温下：
- **data path 延迟下降幅度 > clock path 延迟下降幅度**
- 甚至部分 clock path 延迟变化方向相反（受 PLL / divider / mux 影响）

➡ 导致 **有效采样窗口被压缩**

> 本质是 **skew 被放大**，而不是 timing 变好。

---

### 3. 隐性 Hold-like Violation（最容易被忽略）

虽然表面是 AC 路径，但在低温 + 快角下：

- launch edge 提前
- data 到达过早
- capture edge 相对滞后

➡ 出现 **等效 hold violation / aperture violation**

这类问题：
- **不会通过简单加电压线性改善**
- 一旦进入电压墙，pass rate 会骤降

这正符合你观察到的：
> **0.84V 附近通过率断崖式下降**

---

### 4. FS 角为何最差（55.9%）

FS 角是 **最危险的“非对称角”**：

| 工艺角 | NMOS | PMOS | 风险 |
|---|---|---|---|
| TT | 中 | 中 | 稳定 |
| FF | 快 | 快 | 可预测 |
| **FS** | **快** | **慢** | **最不可控** |

在 AC 路径中：
- 上升沿 / 下降沿不对称
- mux / latch / dynamic logic 易出现 **窗口偏移**
- AC 路径中若存在 **ratioed logic / dynamic node**

➡ **FS + 低温 = 非线性时序崩塌**

这也是 FS 角通过率远低于 TT / FF 的根因。

---

### 5. 电压墙的真正来源：不是 setup，而是窗口类约束

AC 电压墙通常**不是单纯 setup fail**，而是：

- capture window 太窄
- metastability 风险急剧上升
- 亚稳态概率随电压呈非线性变化

因此表现为：
- 电压下降一点 → pass rate 急剧崩塌
- 提高电压 → 改善有限（甚至无改善）

---

### 6. 低温下电源完整性“反直觉”问题

低温时：
- 瞬态电流峰值更陡
- di/dt ↑
- package / PDN 谐振更明显

即便平均 VDD 没下降：
- **局部瞬态 droop 更严重**
- AC 路径对瞬态 droop 极其敏感

➡ 在 0.84V 附近，瞬态噪声直接击穿有效 timing window。

---

### 7. PLL / Clock Path 的隐藏贡献

低温下：
- PLL gain ↑
- jitter spectrum 改变
- duty cycle distortion 放大

AC 路径往往：
- 对 duty-cycle
- 对 edge-to-edge jitter

**高度敏感**

➡ jitter 在低温被放大，进一步压缩采样窗口。

---

### 8. 为什么高温反而“看起来更安全”

高温下：
- 器件变慢
- data / clock 延迟“同步膨胀”
- skew 被部分抵消

➡ **反而扩大了有效采样窗口**

这解释了：
- TT / FF / FS 在高温下通过率均更高
- FS 角在高温下恢复最明显（+19.1%）

---

## 结论归纳（可直接放一页 PPT）

- **AC 电压墙的根因不是电压不足，而是低温下的“过快时序”**
- 本质失效类型是：
  > **窗口型 / hold-like / jitter-sensitive AC failure**
- **FS + 低温是最危险组合**
- 电压墙一旦出现，无法通过简单加压线性修复

---

## 对策方向（为后续分析铺垫）

- AC 路径引入 **low-temp skew guard-band**
- FS corner 强化 signoff（不仅 TT/FF）
- 增加 **low-temp + low-V + high-F** SLT 覆盖
- 加入 on-die clock / droop telemetry

---

### 一句话总结
> **你看到的并不是“低温电压不够”，而是“低温让 AC 路径跑得太快，窗口被压扁了”。**

---

# AC Voltage Wall Root Cause  
## SLT / PVT Review

---

## 1. Executive Summary（结论先行）

### 1.1 问题定义
- 在 AC 路径上观察到 **明显 Voltage Wall**
- 低温风险显著高于高温
- FS corner 通过率最低（最危险）

### 1.2 核心结论
> AC Voltage Wall 并非电压不足问题，  
> 而是 **低温 + 快角导致的时序窗口坍塌（window collapse）**

### 1.3 影响
- SLT pass rate 显著下降
- 电压调节无法线性改善
- 具备潜在 in-field 风险

---

## 2. 测试现象与数据回顾（Symptom）

### 2.3 关键特征
- 电压下降到临界点后 **通过率断崖式下降**
- FS corner 对温度最敏感
- 高温反而更稳定（反直觉）

---

## 3. AC Voltage Wall 的典型特征

### 3.1 与传统 Setup Fail 的区别
- 非线性
- 电压提升收益有限
- 温度相关性异常

### 3.2 失效类型判定
- Window-limited failure
- Hold-like / aperture violation
- Jitter-sensitive path

---

## 4. 低温“更危险”的物理根因

### 4.1 器件层面（Device Level）
- 低温 → 载流子迁移率 ↑
- Idsat ↑，逻辑延迟 ↓
- **路径变快但不等比例**

### 4.2 非对称加速
- Data path 延迟缩短 > Clock path
- Launch / Capture skew 被放大

---

## 5. 时序层面根因（Timing Root Cause）

### 5.1 AC 路径时序模型
- Launch FF
- Combo Logic
- Clock Tree
- Capture FF

### 5.2 低温下的 Skew Amplification
- Launch edge 提前
- Capture edge相对滞后
- 有效采样窗口被压缩

### 5.3 隐性 Hold-like Violation
- 数据过早到达
- 不表现为传统 hold fail
- 电压调节难以修复

---

## 6. 为什么 FS Corner 最脆弱

### 6.1 FS Corner 本质
- NMOS 快
- PMOS 慢
- 上下沿不对称

### 6.2 对 AC 路径的影响
- Edge alignment 漂移
- Mux / latch aperture 偏移
- Dynamic / ratioed logic 风险放大

### 6.3 结果
> FS + Low Temp = 最严重的 window collapse

---

## 7. 电源完整性与噪声放大效应

### 7.1 低温下的 PI 反直觉现象
- di/dt ↑
- 瞬态 droop 更陡
- PDN 谐振增强

### 7.2 对 AC 路径的影响
- 局部瞬态 VDD 下降
- 有效 timing window 被进一步侵蚀

---

## 8. Clock / PLL 的隐藏贡献

### 8.1 低温下 PLL 行为变化
- Loop gain ↑
- Jitter spectrum 改变
- Duty-cycle distortion 增强

### 8.2 AC 路径敏感点
- Edge-to-edge jitter
- 占空比偏移
- Capture aperture 缩小

---

## 9. 为什么高温“看起来更安全”

### 9.1 高温效应
- Data / Clock 同步变慢
- Skew 被部分抵消

### 9.2 结果
- 有效采样窗口反而扩大
- Pass rate 提升

---

## 10. Root Cause 总结（One-Slide）

### 10.1 根因链路
``` text
Low Temp
↓
Device Speed ↑
↓
Data Path Over-Acceleration
↓
Skew + Jitter Amplification
↓
AC Sampling Window Collapse
↓
Voltage Wall

```

### 10.2 定性结论
> **这是一个“速度过快”的 AC 失效，而不是“电压不够”的失效**

---

## 11. 对 SLT / PVT 策略的影响

### 11.1 SLT 覆盖建议
- Low Temp + Low V + High F 必测
- FS corner 单独统计
- Voltage Wall 区域细分扫描

### 11.2 PVT Signoff 改进
- 引入 low-temp AC guard-band
- 不再只依赖 TT / FF

---

## 12. 改善与缓解方向（Next Step）

### 12.1 设计侧
- AC path skew re-balance
- Hold margin 强化
- Clock duty-cycle 修正

### 12.2 架构 / SoC
- AC path 频率限制
- Dynamic derate policy

### 12.3 可观测性
- On-die droop monitor
- Clock / jitter telemetry

---

## 13. 总结页（Takeaway）

- AC Voltage Wall 是 **系统级时序问题**
- 低温是风险放大器，而非保护条件
- FS corner 是最危险 PVT 组合
- SLT 是唯一能稳定捕获此类问题的测试手段

> **这是一个典型“只有 SLT 才能看到”的问题**

