
## 一、摘要

本报告用于描述 High‑Reliability Grade 芯片在出货前的 RAS（Reliability, Availability, Serviceability）质量控制策略和验证流程，旨在确保芯片在高负载、高带宽、恶劣环境（如高低温、湿度、机械振动及空间辐射等）下长期稳定运行。

核心策略包括：  
1. **FT（Final Test）阶段**：通过寄存器读写和错误注入，验证 ECC、Patrol Scrubbing、AXI/NOC、PCIe AER 等关键 RAS 模块功能及异常处理逻辑。  
2. **SLT（System Level Test）阶段**：通过系统级压力测试和环境验证，确认芯片在高负载及恶劣条件下长期稳定性。  

该策略可有效降低客户现场风险，保证出货芯片符合高可靠性等级要求。  

## 一、报告目的

- 描述 High‑Reliability Grade 芯片在出货前的 **RAS 质量控制与验证流程**。  
- 明确 FT 与 SLT 阶段的验证重点及覆盖模块。  
- 为出货芯片提供长期稳定性和高可靠性保证，降低客户现场风险。 

---


## 二、适用范围

- **芯片平台**：XX 系列 High‑Reliability Grade 芯片  
- **测试阶段**：  
  - FT（Final Test）——寄存器级逻辑验证、错误注入  
  - SLT（System Level Test）——系统级压力、环境验证  

- **覆盖模块**：  
  - CPU Cluster（L3/L2/L1D ECC）  
  - DDR Controller / 内存通道 PHY  
  - NOC / AXI 事务  
  - SLC  
  - PCIe 子系统（AER）  
---

## 三、RAS 质量控制目标
| 目标类别 | 详细说明 | 判定门槛 |
|-----------|-----------|------------|
| ECC 错误控制 | L1D/L2/L3/SLC/DDR ECC 无可纠正/不可纠错误 | UE/CE = 0 |
| AXI / NOC  | 总线访问错误为零（SLVERR / DECERR） | SLVERR = 0, DECERR = 0 |
| PCIe 错误 | AER 错误计数为零 | CORR = 0, UNCORR = 0 |
| Memory 健康 | Patrol Scrubbing 无异常 | Fail = 0 |
| 内存 PHY 训练 | PHY leveling / DQS/Vref 调整正确 | Fail = 0 |
| 系统稳定性 | 24h 高带宽复制 / memcpy / stressapptest 无死机 | PASS |

💡 注意：

Scrubbing 功能本身的运行状态也是 RAS 指标的一部分。即使 ECC 没有异常，也建议纳入出货前质量控制表中，以确保内存长期健康。

---

## 四、质量控制流程

### 4.1 验证方式
1. **High‑Reliability Grade**：满足所有 RAS 指标，并通过高负载验证。
2. **Bin 判定**：
   - 根据寄存器监控数据、ECC/AXI/NOC 错误统计进行分级。

> ⚠️ 注意：本文件仅针对 High‑Reliability Grade 等级芯片，不涉及其他等级或 Bin 判定策略。

### 4.2 测试阶段策略

High‑Reliability Grade 芯片出货前的 RAS 验证策略分为 FT（Final Test）和 SLT（System Level Test）两个阶段，覆盖寄存器级逻辑验证、错误注入、系统级压力、高低温验证，确保芯片在高负载、高带宽运行及恶劣环境下长期可靠性。



#### FT 阶段

FT 阶段主要针对芯片内部寄存器和 ECC/AER 异常处理逻辑进行验证，包括 L1D/L2/L3 ECC、DDR Controller、AXI/NOC、PCIe AER 以及可翻转寄存器等模块。通过 **错误注入**（单比特/多比特 ECC 错误、SLVERR/DECERR、PCIe CORR/UNCORR、寄存器翻转）测试，验证寄存器读写逻辑正常、异常状态计数正确、Patrol Scrubbing 功能可用，以及寄存器在注入错误后状态可正确更新。FT 阶段主要目的是确认寄存器及相关逻辑在基础异常条件下正常工作，为系统级验证打下基础。

| 模块                  | 测试类型                 | 注入方式                     | 验证点                                                      |
|-----------------------|--------------------------|------------------------------|------------------------------------------------------------|
| L3 / L2 / L1D ECC     | 单比特错误注入           | 写寄存器触发 CE              | CE 计数累加，UE=0，寄存器状态正确                         |
| DDR Controller      | ECC 注入 | DMC 寄存器写入模拟 UE / CE    | 确认错误状态寄存器触发；Patrol Scrubbing 状态更新        |
| AXI / NOC              | SLVERR / DECERR 注入      | 触发非法或越界访问           | 寄存器状态正确                               |
| PCIe                   | AER CORR / UNCORR 注入   | PCIe AER 测试寄存器          | 错误寄存器更新正确                                 |
| 寄存器翻转             | Bit Flip                 | 寄存器读写-翻转操作           | 确认逻辑无 stuck / hang                                     |

#### SLT 阶段

SLT 阶段重点验证芯片在系统级压力下的 RAS 可靠性，包括多核、多通道内存访问、Cache 一致性、NOC/AXI 事务流控以及 PCIe AER 状态。测试通过运行系统压力程序（如 stressapptest、memtest等），持续监控 ECC、Patrol Scrubbing、SLVERR/DECERR、AER 寄存器等异常状态。在高低温循环下，验证芯片各模块寄存器状态正常、异常计数合理、无 hang机，确保内部 RAS 功能有效，为出货提供最终质量保证。

| 模块                  | 测试类型                   | 方法 / 注入方式                         | 验证点                                                      |
|-----------------------|---------------------------|----------------------------------------|------------------------------------------------------------|
| L3 / L2 / L1D ECC    | 单比特/多比特 ECC监控     | 在系统压力运行期间读取 ECC 寄存器       | CE/UE 累计计数为0；寄存器状态正确           |
| DDR Controller        | Patrol Scrubbing | 系统压力运行，观察 DMC 寄存器状态      | Patrol Scrubbing 执行正常，状态寄存器更新正确 |
| AXI / NOC             | SLVERR / DECERR 监控       | 系统级压力运行，开启总线错误上报           | 寄存器状态正确，无内核hang       |
| PCIe                  | AER CORR / UNCORR 监控    | 系统压力运行，观察 PCIe AER 寄存器     | 错误寄存器正确，无 hang；CORR/UNCORR 计数为0         |




### 4.3 关键 RAS 寄存器监控
寄存器说明：

| 模块 | 寄存器名称 | 地址 (示例) | Bit域 / 描述 | 判定门槛 |
|------|------------|-------------|--------------|----------|
| CPU Cluster ECC | CPU_L2_ECC_STATUS | 0xXXXX_XXXX | [0]: UE, [7:1]: CE‑count | UE=0, CE≤1 |
| DMC DDR ECC | DMC0_ECC_UE_CNT | 0xYYYY_YYYY | 32-bit uncorrectable error counter | UE=0 |
| PCIe AER | PCIe0_AER_CORR_ERR_CNT | 0xAAAA_AAAA | Correctable error count | =0 |

### 4.4 异常处理
- RAS 指标未达标 → 判定降级



---

## 五、数据采集与分析
1. **寄存器数据 dump**：
   - FT / SLT  阶段均采集 DMC、NOC、CPU ECC、PCIe AER 等寄存器快照。
3. **统计分析**：
   - CE/UE 错误累计
   - 系统 hang / stall 次数

---

## 六、质量控制流程图（示意）

```mermaid
flowchart TD
    A[Chip Receive] --> B[FT:RAS 寄存器可读写，逻辑正确]
    B --> C{指标达标?}
    C -- YES --> D[SLT Test]
    C -- NO --> E[降级]
    D --> F{RAS指标通过?}
    F -- YES --> H[High‑Reliability Grade 出货]
    F -- NO --> I[ Bin降级]
   
```