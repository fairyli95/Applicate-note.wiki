在 PCIe 标准 ECAM 里：
ECAM_ADDR = BASE
          + (Bus     << 20)
          + (Device  << 15)
          + (Function<< 12)
          + Offset

---
## PCIe 链路均衡中 RC RX 与 EP TX 控制关系说明（LOCAL / REMOTE 寄存器解析）

### 1. 背景概述

在 PCI Express 链路均衡（Equalization）过程中，接收端（RX）负责对信道质量进行判定，而发射端（TX）根据 RX 反馈结果调整发射均衡参数，实现链路最优配置。

对于 RC / EP 架构而言：

- RC RX：作为链路质量判定节点  
- EP TX：作为被控制的发射端  
- **RC RX 通过 PCIe 训练协议，对 EP TX 的均衡参数进行选择和调优**

在 Synopsys DWC PCIe IP 中，上述状态通过 **LOCAL / REMOTE 状态寄存器**进行观测与验证。

---

## 2. LOCAL 与 REMOTE 寄存器的角色定义

| 类别 | 含义 | 对应对象 |
|------|------|-----------|
| LOCAL_* | 当前 RC RX 自身的均衡结果 | 本地接收端 |
| REMOTE_* | 对端 EP TX 实际生效的均衡参数 | 远端发送端 |
| CURSOR | 主游标（Main Tap） | FIR 主系数 |
| PRE | 前游标（Pre-cursor） | 消除前码间串扰 |
| POST | 后游标（Post-cursor） | 消除后码间串扰 |
| FS | 发射摆幅 | TX Swing |
| LF | 低频补偿 | Low Frequency Gain |

> 结论：  
> RC RX 看到的 REMOTE 参数 = EP TX 真正使用的参数。

---

## 3. SD_EQ_STATUS2_REG：RC RX 本地均衡状态（LOCAL）

该寄存器反映 RC RX 在均衡完成后的本地综合评估结果。

### 字段说明：

| 字段 | 含义 |
|------|------|
| EQ_LOCAL_FOM_VALUE | 本地综合质量指标（眼图质量 / Margin） |
| EQ_LOCAL_RX_INIT_OR_EQ | RX 是否完成初始化或均衡 |
| EQ_LOCAL_CURSOR | RX 主游标 |
| EQ_LOCAL_POST_CURSOR | RX 后游标 |
| EQ_LOCAL_PRE_CURSOR | RX 前游标 |

### 作用说明：

RC RX 使用以上指标判断当前链路质量，包括：

- 信号完整性是否满足要求
- DFE 压力是否过大
- 眼图是否收敛
- 是否需要触发重新训练或参数搜索

该寄存器仅用于反映 **本地接收端状态**，与 EP TX 的实际参数无直接关系。

---

## 4. SD_EQ_STATUS3_REG：EP TX 发射均衡结果（REMOTE）

该寄存器反映 RC RX 从训练协议中获取的对端 EP TX 实际使用的均衡设置。

### 字段说明：

| 字段 | 含义 |
|------|------|
| EQ_REMOTE_PRE_CURSOR | EP TX 前游标 |
| EQ_REMOTE_CURSOR | EP TX 主游标 |
| EQ_REMOTE_POST_CURSOR | EP TX 后游标 |
| EQ_REMOTE_FS | EP TX 发射摆幅 |
| EQ_REMOTE_LF | EP TX 低频补偿 |

### 作用说明：

该寄存器用于确认：

> EP TX 当前**真正生效的参数值**

也可用于：

- EQ 结果质量审计
- 训练失败诊断
- 眼图退化根因分析

---

## 5. RC RX → EP TX 均衡控制流程

总体闭环如下：

```text
         RC RX
     (质量判定与决策)
             │
             │  眼图 / BER / DFE / FOM
             ▼
       SD_EQ_STATUS2_REG
           (LOCAL)
             │
             │  PCIe EQ 协议
             ▼
        下发 TX EQ 参数
             │
             ▼
       SD_EQ_STATUS3_REG
           (REMOTE)
         = EP 实际生效值
```

在 PCI Express 链路均衡过程中，RC 侧接收端（RX）作为链路质量判定节点，基于本地均衡状态寄存器 SD_EQ_STATUS2_REG 中反馈的误差信号、均衡系数及 FOM 指标，对接收信号质量进行综合评估，并通过标准 PCIe 均衡协议对 EP 侧发射端（TX）的均衡参数进行调优控制。其最终应用结果由 SD_EQ_STATUS3_REG 中 REMOTE 字段回读确认，从而实现发射端参数的闭环优化与稳定锁定。