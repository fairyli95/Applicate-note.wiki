## PCIe 链路均衡阶段远端发射机调整流程与示例
- Remote Transmitter Adjustment Process and Example in PCIe Equalization Phase

### 7.4.5  Remote Transmitter Adjustment

**Remote Transmitter Adjustment**（远端发射机调整）在链路均衡（Equalization）阶段执行：

- 对于 **上行设备（Upstream Devices，如 Endpoints）**，在 **Phase 2** 执行。  
- 对于 **下行设备（Downstream Devices，如 Root Ports）**，在 **Phase 3** 执行。  

在该阶段，**PIPE4–PIE8 模块**会请求链路对端调整其 **TX 预设（Preset）或系数（Coefficients）**，以寻找到最优的发射特性。

> **Note:**  
> - 若 `K_GEN[18] = 0`，则 Core 不会执行 Remote Transmitter Adjustment。  
> - Equalization 的 Phase 2/3 为可选阶段，下行设备可选择跳过。

---

#### 7.4.5.1 Adjustment Process Overview

**PIPE4–PIE8 模块**按如下步骤执行 Remote Transmitter Adjustment：

1. **Preset Selection**
   - 若 `K_PRESET_TO_USE` 中未选择任何预设，则跳至步骤 3。  
   - 若仅选择一个预设，则请求链路对端使用该预设，然后跳至步骤 3。  
   - 若选择了多个预设，则进入 **步骤 2：Preset Scan**。

2. **Preset Scan**
   - 对于 `K_PRESET_TO_USE` 中指定的每个预设：
     1. 请求链路对端使用该预设；
     2. 执行 RX 评估（RX Evaluation）；
     3. 从 PHY 获取 **“Figure of Merit (FOM)”** 反馈。
   - 当所有预设均测试完毕后，请求链路对端使用获得 **最高 FOM 值** 的预设。

3. **Fine Tuning Check**
   - 若 `K_FINETUNE = 1`，则进入步骤 4；  
   - 否则跳至步骤 5。

4. **Fine Tuning Procedure**
   - 若已达到 `K_FINETUNE_MAX` 指定的最大迭代次数，则跳至步骤 5。  
   - 否则：
     1. 执行 RX 评估；
     2. 从 PHY 获取 **方向调整（Direction Change）** 反馈。
     3. 若 PHY 请求“无更改”或 `C–1` 与 `C+1`，则跳至步骤 5。  
     4. 若 PHY 给出的方向更改将导致 **非法系数**，则根据 `K_FINETUNE_ERR` 的配置执行相应处理。  
     5. 否则，重新计算系数值，请求链路对端使用新系数，并重新执行步骤 4。

5. **Adjustment Complete**
   - 当 Fine Tuning 完成或终止后，远端发射机调整过程结束。

---


> **Note:**  
> Although the `K_*` parameters (such as `K_PRESET_TO_USE`, `K_FINETUNE`, etc.) are **common to all lanes**,  
> the **Remote Transmitter Adjustment process** is executed **independently for each lane**.  
> Consequently:
> - The **adjustment result may differ** between lanes.  
> - Adjustment **does not necessarily complete simultaneously** on all lanes.

---

#### 7.4.5.2 Example: Equalization Sequence on x2 Endpoint

下图展示了一个 **x2 Endpoint** 的典型均衡（Equalization）过程，其中各通道（Lane）独立执行调整。  
测试配置参数如下：

| Parameter | Value | Description |
|------------|--------|-------------|
| `K_FINETUNE` | `1` | Fine-tuning is enabled |
| `K_FINETUNE_MAX` | `4` | Maximum of four fine-tuning iterations |
| `K_PRESET_TO_USE` | `00101000010b` | Presets #1, #6, and #8 are selected for testing |

---

##### Lane 0 Behavior

- **Best preset:** Preset #6 is determined to be the most efficient.  
- **Fine-tuning iterations:** 2  
- After two iterations, **no more adjustments** are requested by the PHY.


<img width="983" height="277" alt="image" src="https://github.com/user-attachments/assets/8b1192af-99f3-41df-8eca-161a1cc36029" />

---

##### Lane 1 Behavior

- **Best preset:** Preset #8 is determined to be the most efficient.  
- **Fine-tuning iterations:** 4  
- Adjustment ends when the **maximum iteration limit** (`K_FINETUNE_MAX=4`) is reached.

<img width="967" height="287" alt="image" src="https://github.com/user-attachments/assets/61d6fd8d-4cd3-4b7b-837f-36a534582d75" />

---

#####  Equalization Sequence Summary

| Lane | Best Preset | Fine-Tuning Iterations | Termination Condition |
|:----:|:-------------:|:---------------------:|:----------------------|
| **Lane 0** | #6 | 2 | PHY reports no further change |
| **Lane 1** | #8 | 4 | Reached `K_FINETUNE_MAX` |

---

##### Equalization Phase Illustration

The waveform diagram below summarizes a typical equalization sequence across two lanes:

| Equalization Phase          | 1    | 2   | 3   | 4  | 5 | 6 | 7 | 8 | 9 | 10 |
| --------------------------- | ---- | --- | --- | -- | - | - | - | - | - | -- |
| **Preset Selection**        | Init | #1  | #6  | #8 |   |   |   |   |   |    |
| **Lane 0 FOM**              | 50   | 170 | 165 |    |   |   |   |   |   |    |
| **Lane 0 Direction Change** | +/-  | +/- |     |    |   |   |   |   |   |    |

