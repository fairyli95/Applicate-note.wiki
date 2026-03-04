### 9.4.0 上电前提检查（最优先！）

在分析任何Link训练问题之前，必须先确认PHY上电成功。

#### 关键寄存器：RAWLANEAONN_DIG_INIT_PWRUP_DONE (0x3(N*2+0)14)

**RMA黄金法则：**
如果此寄存器 = 0，后续一切诊断都无意义！

**检查流程：**
1. 读取所有Lane的INIT_PWRUP_DONE
2. 如果任一Lane = 0：
   → 这是硬件上电失败，不是配置问题
   → 执行上电失败专项诊断（见9.4.1）
3. 如果全部Lane = 1：
   → PHY内部正常，继续检查Link训练

**上电失败专项诊断：**
[插入前面的诊断流程图和案例]
---
#### 9.4.1.2 RX Power状态机诊断流程

```

当发现RX_VCO_CAL_DONE = 0时，需要系统化追溯为什么RX路径没有启动。

**诊断层级架构：**

Layer 1: Lane使能与配置
  ↓
Layer 2: RX Power状态机 ← 核心
  ↓
Layer 3: Power前提条件
  ↓
Layer 4: 物理层硬件检查

**Layer 2核心寄存器：**

RAWLANEN_DIG_FSM_RX_PWRSM_STATE (0x2(N*2+0)6C)
- 显示RX Power状态机当前状态
- 正常应在P0_ACTIVE (0x02)
- 如果卡在P0_ENTRY或RESET，检查Layer 3

```

```
第1优先级: INIT_PWRUP_DONE
    ↓
第2优先级: RX_PWRSM_STATE
    ↓
第3优先级: RX_VCO_CAL_DONE
    ↓
第4优先级: MPLL/Bandgap/RTUNE
    ↓
第5优先级: CDR_LOCK
    ↓
第6优先级: 均衡参数
    ↓
最后优先级: VDAC Offset ← 特殊场景才需要

```


**完整诊断流程：**
[插入前面的诊断流程图]

**典型案例：**
[插入案例1、2、3]
```

---

## 🎯 总结

### **核心诊断寄存器优先级**

| 优先级 | 寄存器 | 地址 | 为什么重要 |
|--------|--------|------|------------|
| **#1** | **RX_PWRSM_STATE** | **0x2(N*2+0)6C** | **最直接指示RX路径是否启动** |
| **#2** | **MPLL_STATUS** | **0x15B** | **RX时钟源，最常见的失败点** |
| #3 | BG_STATE_STATUS | 0x0075 | 基准电压，系统级依赖 |
| #4 | RTUNE_STATUS | 0x15C | 校准完成标志 |
| #5 | PORT_LINK_CTRL | Port Logic | 软件配置检查 |

### **诊断决策树精简版**

``` text
RX_VCO_CAL_DONE = 0
    ↓
读 RX_PWRSM_STATE
    ↓
┌───────┴───────┐
RESET/P0_ENTRY  P0_ACTIVE
    ↓              ↓
读MPLL_STATUS   VCO电路问题
    ↓
MPLL Lock?
    ↓
┌───┴───┐
No      Yes
↓        ↓
MPLL问题  读Bandgap/RTUNE

```
---

# DPPM测试伪代码
def test_phy_powerup():
    # Step 1: 释放复位
    release_reset()
    
    # Step 2: 等待上电完成（设置timeout）
    timeout = 100  # 100ms
    start_time = get_time()
    
    while get_time() - start_time < timeout:
        # 读取每个Lane的INIT_PWRUP_DONE
        for lane in range(NUM_LANES):
            addr = 0x3000 + (lane * 0x200) + 0x14
            pwrup_done = read_register(addr) & 0x1
            
            if pwrup_done == 1:
                log(f"Lane {lane}: Power-up OK")
            else:
                log(f"Lane {lane}: Power-up pending...")
        
        # 检查是否所有Lane都完成
        if all_lanes_done():
            log("✅ All lanes powered up successfully")
            return PASS
        
        wait(10ms)
    
    # Timeout - 上电失败
    log("❌ FAIL: Power-up timeout!")
    
    # 读取所有Lane状态作为快照
    for lane in range(NUM_LANES):
        addr = 0x3000 + (lane * 0x200) + 0x14
        status = read_register(addr)
        log(f"Lane {lane} INIT_PWRUP_DONE = {status & 0x1}")
    
    return FAIL
```

#### **DPPM判定标准：**

| 监控项 | 正常 | 告警 | Fail | 根因指向 |
|--------|------|------|------|----------|
| **单Lane超时** | <50ms | 50-80ms | >100ms | 该Lane硬件缺陷 |
| **全部Lane超时** | N/A | N/A | 全部timeout | 系统级问题（电源/时钟） |
| **个别Lane=0** | 全部=1 | N/A | 任一=0 | 该Lane故障 |
| **上电时间一致性** | σ<10ms | σ>15ms | σ>30ms | 工艺不均匀/校准异常 |

#### **数据记录要求：**
```
每颗芯片记录：
1. 各Lane上电完成时间（timestamp）
2. 最终INIT_PWRUP_DONE状态（0/1）
3. 如果失败，记录所有相关寄存器快照：
   - PHY_STATUS
   - MPLL Lock状态
   - 校准完成状态（RTUNE/DCC/IQ）
   - Bandgap状态
```

---

## 🔍 RMA分析价值：5/5星（最高！）

### **RMA重要性：最高（必读第一优先级）**

### 🎯 **为什么RMA必须读这个寄存器？**

#### **场景1：卡Detect阶段 - 第一诊断点！**
```
故障现象：
- LTSSM卡在Detect.Quiet
- PHY_STATUS = 0 或 不稳定
- Link完全无法建立

RMA流程：
┌─────────────────────────────────────┐
│ Step 1: 读取INIT_PWRUP_DONE (ALL LANES) │
└─────────────────────────────────────┘
           ↓
    所有Lane都=1？
           ↓
       ┌───┴───┐
       否      是
       ↓       ↓
   上电失败   上电成功
   （硬件问题）（配置/信号问题）
       ↓       ↓
   RMA路径A   RMA路径B
```

**RMA路径A：上电失败分析**
```
INIT_PWRUP_DONE = 0 说明PHY内部初始化卡住

进一步检查：
1. Bandgap状态 (SUP_DIG_BG_CTL_BG_STATE_STATUS)
   → 如果Bandgap未Ready，参考电压有问题
   
2. MPLL Lock状态 (RAWCMN_DIG_AON_CMNCAL_MPLL_STATUS)
   → 如果MPLL未Lock，时钟PLL故障
   
3. 校准状态寄存器
   - RTUNE_STATUS (0x15C)
   - DCC_DONE
   - IQ_CAL_DONE
   → 如果某个校准卡住，定位到该校准电路
   
4. 电源检查
   - 用示波器测量VDD/VDDA
   → 电源纹波/压降问题

根因分类：
- Bandgap问题 → 基准电路缺陷
- PLL问题 → VCO/CP电路缺陷
- 校准卡住 → 校准状态机bug或电路缺陷
- 电源问题 → PCB/电源设计问题
```

**RMA路径B：上电成功但Link失败**
```
INIT_PWRUP_DONE = 1 说明PHY内部OK

继续检查：
1. PHY_STATUS
   → 如果=0，PHY虽然上电但未就绪
   
2. PIPE接口状态
   → PIPE握手是否正常
   
3. TX输出
   → 用示波器测量TX差分信号
   
4. RX输入
   → 是否收到对端的Beacon信号

根因分类：
- PHY配置错误（速率、宽度、模式）
- PCB走线问题（SI/PI）
- 对端设备问题
- 软件配置问题
```

---

#### **场景2：间歇性上电失败**
```
故障现象：
- 10次上电中有1-2次失败
- 冷启动成功率低
- 热启动正常

RMA价值：
通过记录多次上电的INIT_PWRUP_DONE时间戳：

正常芯片：
- 上电时间：45 ± 5 ms
- 成功率：100%

问题芯片：
- 上电时间：40-150ms（大范围波动）
- 成功率：80%
- 失败时某些Lane的INIT_PWRUP_DONE=0

统计分析：
1. 哪些Lane更容易失败？
   → Lane 0和Lane 1失败率高 → 可能是共享资源问题
   
2. 失败时温度/电压是否异常？
   → 冷启动失败 → 低温问题
   
3. 失败时哪个校准卡住？
   → RTUNE失败率高 → 电阻校准电路裕量不足

根因：
- 校准算法收敛裕量不足
- 上电时序不稳定（复位/时钟）
- 温度/电压敏感
```

---

#### **场景3：部分Lane失效**
```
故障现象：
- x16 Link只能建立x8
- 某些Lane无法工作

RMA第一步：读取所有Lane的INIT_PWRUP_DONE

示例结果：
Lane 0: INIT_PWRUP_DONE = 1 ✅
Lane 1: INIT_PWRUP_DONE = 1 ✅
Lane 2: INIT_PWRUP_DONE = 0 ❌ ← 问题Lane
Lane 3: INIT_PWRUP_DONE = 1 ✅
...

立即定位：Lane 2硬件缺陷

进一步分析Lane 2：
1. 读取Lane 2的所有校准状态
2. 检查Lane 2的电源域
3. 用示波器测Lane 2的TX/RX信号
4. 检查Lane 2的PCB走线

快速诊断：
- 如果Lane 2的校准全部失败 → PHY Lane 2数字电路缺陷
- 如果只有某个校准失败 → 该校准电路缺陷
- 如果校准都成功但PWRUP_DONE=0 → 状态机bug
```

---

#### **场景4：批次性上电失败**
```
DPPM发现：
- 某批次芯片上电失败率5%（正常<0.1%）

RMA批次分析：
1. 统计该批次每个Lane的INIT_PWRUP_DONE失败率
   
   结果示例：
   Lane 0-7: 失败率<1%
   Lane 8-15: 失败率8-12% ← 集中在高编号Lane
   
2. 分析Wafer Map
   → 高Lane失败的芯片在Wafer边缘
   
3. 工艺根因：
   - Wafer边缘工艺梯度
   - 高Lane共享的MPLLB有问题
   - 后段金属层刻蚀不均

价值：
- 定位系统性工艺问题
- 指导Fab改进
- 决定是否需要回收整批
```

---

## 📊 与其他寄存器的组合诊断

### **诊断决策树**
```
读取 INIT_PWRUP_DONE
        ↓
    = 0 (失败) ────────────────────┐
        ↓                          ↓
    读取所有Lane状态          单Lane失败 vs 全部失败？
        ↓                          ↓
    全部=0                    单Lane=0
        ↓                          ↓
    系统级问题：              Lane级问题：
    1. 读Bandgap状态          1. 该Lane校准状态
    2. 读MPLL Lock            2. 该Lane电源
    3. 检查电源               3. PCB该Lane走线
    4. 检查时钟               4. 硬件缺陷
        
        
    = 1 (成功) ───────────────────┐
        ↓                          ↓
    读取 PHY_STATUS           Link能否建立？
        ↓                          ↓
    = 0                       否
        ↓                          ↓
    PHY内部问题：              配置/信号问题：
    1. 读PIPE状态             1. 软件配置
    2. 内部状态机             2. TX输出测量
    3. PHY模式配置            3. RX输入检查
                              4. 对端问题
```

### **寄存器组合读取策略**

#### **上电失败时的完整快照（黄金10秒）：**
```
优先级0（立即读取）：
1. INIT_PWRUP_DONE (0x3(N*2+0)14) - 所有Lane
2. PHY_STATUS (Port Logic)

优先级1（5秒内读取）：
3. Bandgap状态 (0x0075)
4. MPLL Lock (0x15B)
5. RTUNE状态 (0x15C)

优先级2（诊断性读取）：
6. DCC_DONE (TX/RX)
7. IQ_CAL_DONE
8. 所有校准状态寄存器
9. Lane FSM状态
```

---

## 💡 实战案例

### **案例1：神秘的间歇性启动失败**
```
客户报告：
- 系统启动成功率约90%
- 失败时需要重启2-3次
- 无规律可循

RMA过程：
Step 1: 增加INIT_PWRUP_DONE监控
- 记录100次冷启动
- 每次记录所有Lane的INIT_PWRUP_DONE + 时间戳

数据分析：
┌──────┬──────────────┬─────────┐
│ 启动次数 │ 失败Lane      │ 失败率   │
├──────┼──────────────┼─────────┤
│ 100  │ Lane 0       │ 8%      │
│      │ Lane 8       │ 12%     │
│      │ 其他Lane      │ <1%     │
└──────┴──────────────┴─────────┘

发现：Lane 0和Lane 8失败率高

进一步分析：
- Lane 0和Lane 8都使用MPLLA
- 读取MPLLA Lock状态
- 发现MPLLA锁定时间不稳定：40-120ms

根因：
- MPLLA VCO校准算法裕量不足
- 某些corner下收敛慢或不收敛

解决：
- 调整MPLLA校准参数
- 增加校准timeout时间
- 或选用更稳定的工艺批次
```

### **案例2：低温上电失败**
```
现象：
- 0°C以下上电成功率<50%
- 室温正常

RMA分析：
温度 vs INIT_PWRUP_DONE成功率：
25°C:  100%
10°C:  98%
0°C:   45% ← 急剧下降
-10°C: 10%

失败时快照：
- INIT_PWRUP_DONE = 0
- Bandgap Ready = 1
- MPLL Lock = 0 ← 关键！
- RTUNE Status = DONE

定位：MPLL在低温下锁定失败

深入：
- MPLL VCO在低温下频率漂移
- 初始粗调值不适合低温
- VCO增益在低温下变化

解决方案：
- 设计改进：VCO温度补偿
- Workaround：低温下使用不同的MPLL配置
```
def measure_vco_calibration_time(lane):
    """测量VCO校准耗时（工艺监控）"""
    
    addr = 0x1000 + (lane * 0x200) + 0x90
    
    # 触发校准（通过复位VCO）
    trigger_vco_recalibration(lane)
    
    start_time = get_time()
    timeout = 100  # 100ms timeout
    
    while get_time() - start_time < timeout:
        vco_stat1 = read_register(addr)
        cal_done = (vco_stat1 >> 7) & 0x1
        
        if cal_done == 1:
            cal_time = get_time() - start_time
            log(f"Lane {lane}: VCO cal time = {cal_time}ms")
            
            # DPPM数据记录
            record_to_database(lane, cal_time)
            
            # 判定
            if cal_time < 30:
                return PASS  # 正常
            elif cal_time < 50:
                return WARN  # 边缘
            else:
                return FAIL  # 过慢
        
        wait(5ms)
    
    log(f"Lane {lane}: VCO calibration TIMEOUT!")
    return FAIL
```

#### **DPPM判定标准**

| 监控项 | 正常 | 告警 | Fail | 根因指向 |
|--------|------|------|------|----------|
| **CAL_DONE位** | =1 | - | =0且timeout | VCO校准失败 |
| **校准时间** | <30ms | 30-50ms | >50ms | VCO工艺corner偏差 |
| **FSM卡死** | 到达DONE状态 | - | 卡在中间状态 | 状态机bug/电路故障 |
| **批次一致性** | σ<10ms | σ>15ms | σ>30ms | 工艺不均匀 |

#### **数据记录要求**
```
每颗芯片记录：
1. 各Lane的VCO_CAL_DONE状态（0/1）
2. 各Lane的校准时间（如果成功）
3. 各Lane的FSM_STATE（如果失败）
4. 温度、电压条件

批次统计：
1. 平均校准时间 ± σ
2. 失败率
3. 温度相关性分析
```

---

## 🔍 RMA分析价值：5/5星（特定场景）

### **RMA重要性：高（CDR问题的核心诊断点）**

### 🎯 **什么时候必须读这个寄存器？**

#### **场景1：CDR锁定失败 - VCO根因定位**
```
故障现象：
- CDR Lock = 0（主要症状）
- Link训练卡在Polling或Recovery
- 频繁进Recovery.RcvrLock

RMA诊断流程：
┌────────────────────────────┐
│ 读取CDR Lock状态           │
│ (LANEN_DIG_RX_CDR_LOCK)    │
└────────────────────────────┘
            ↓
        CDR Lock = 0
            ↓
┌────────────────────────────┐
│ 读取RX_VCO_STAT_1          │ ← 关键步骤！
└────────────────────────────┘
            ↓
    VCO_CAL_DONE = ?
            ↓
    ┌───────┴───────┐
    0               1
    ↓               ↓
 VCO校准失败      VCO校准成功
    ↓               ↓
  根因A           根因B
```

**根因A：VCO校准失败**
```
RX_VCO_CAL_DONE = 0

进一步检查：
1. 读取FSM_STATE（Bit[3:0]）
   → 状态机卡在哪个状态？
   
   FSM状态解码（典型值）：
   0x0: IDLE（空闲）
   0x1: RESET（复位）
   0x2: COARSE_CAL（粗调）
   0x3: FINE_CAL（细调）
   0x4: DONE（完成）
   0x5-0xF: 中间状态或错误状态

2. 如果卡在COARSE_CAL：
   → VCO粗调失败
   → 可能原因：
      - VCO频率范围不够（设计问题）
      - VCO控制电压异常
      - 参考时钟频率错误

3. 如果卡在FINE_CAL：
   → VCO细调失败
   → 可能原因：
      - 校准算法收敛问题
      - VCO增益异常
      
4. 如果在IDLE或RESET：
   → VCO没有启动校准
   → 可能原因：
      - Power状态机问题
      - VCO电源未上电
      - 使能信号未到达

硬件检查：
- 用示波器测VCO控制电压
- 检查VCO电源（VDDA_VCO）
- 测量参考时钟频率
```

**根因B：VCO校准成功但CDR仍失锁**
```
RX_VCO_CAL_DONE = 1

说明VCO本身OK，问题在：
1. VCO频率虽然校准但偏离太多
   → 读取RX_VCO_STAT_2查看VCO频率码
   → 码值饱和或接近边界
   
2. CDR环路增益问题
   → 检查CDR Gain设置
   → PPM容忍度不够
   
3. 输入信号质量太差
   → 检查RX均衡参数
   → 测量输入眼图
   
4. 参考时钟抖动过大
   → 用频谱仪测参考时钟
```

---

#### **场景2：温度敏感的CDR问题**
```
故障现象：
- 室温CDR正常锁定
- 低温（<0°C）或高温（>85°C）CDR失锁
- 温度恢复后CDR自动恢复

RMA价值：VCO是温度最敏感的电路

温度Sweep测试：
温度    VCO_CAL_DONE    校准时间    FSM_STATE
-20°C        0          TIMEOUT      0x2 (卡COARSE_CAL)
0°C          1          85ms         0x4 (DONE)
25°C         1          35ms         0x4 (DONE)
85°C         1          55ms         0x4 (DONE)
100°C        0          TIMEOUT      0x2 (卡COARSE_CAL)

分析：
1. 极端温度下VCO校准超时
2. 卡在COARSE_CAL说明粗调范围不够
3. 温度导致VCO频率偏移超出校准范围

根因：
- VCO温度系数过大
- 校准算法没有温度补偿
- VCO设计裕量不足

解决：
- 设计改进：温度补偿VCO
- Workaround：限制工作温度范围
- 或在极端温度下使用不同的VCO配置
```

---

#### **场景3：频繁重校准（运行中失锁）**
```
故障现象：
- Link建立后运行一段时间
- CDR频繁失锁重锁
- LTSSM频繁进Recovery.RcvrLock

RMA分析：监控VCO连续校准行为

读取寄存器：
1. RX_VCO_CONTCAL_EN (Bit[6])
   → 如果=1，连续校准已启用
   → 如果=0，应该是一次性校准

2. 连续读取VCO_CAL_DONE
   → 如果频繁0→1→0→1跳变
   → 说明VCO在重复校准

3. 读取RX_VCO_STAT_2（频率码寄存器）
   → 观察VCO频率码的变化
   → 如果频率码漂移>10%
   → VCO不稳定

可能根因：
1. VCO自由振荡频率漂移（温度/电压）
2. 参考时钟频率不稳定
3. VCO电源噪声
4. VCO电路老化

验证方法：
- 用频谱仪测VCO输出频率稳定性
- 监控VCO电源纹波
- 长时间记录VCO频率码变化
```

---

#### **场景4：部分Lane VCO失败**
```
故障现象：
- x16 Link降至x8
- 某些Lane无法工作

RMA第一步：读所有Lane的VCO状态

示例结果：
Lane 0: VCO_CAL_DONE=1, FSM=0x4 ✅
Lane 1: VCO_CAL_DONE=1, FSM=0x4 ✅
Lane 2: VCO_CAL_DONE=0, FSM=0x2 ❌ ← 问题Lane
Lane 3: VCO_CAL_DONE=1, FSM=0x4 ✅
...

立即定位：Lane 2 VCO校准失败

Lane 2深度分析：
1. 检查Lane 2的参考时钟
   → 是否与其他Lane共享？
   → 时钟分配网络是否有问题？

2. 检查Lane 2的VCO电源
   → 用示波器测VDDA_VCO
   → 是否有压降或噪声？

3. 检查Lane 2的VCO控制电压
   → 测量Vtune引脚
   → 是否在合理范围（0.3-0.9V）？

4. 硬件缺陷排查
   → VCO电路缺陷
   → 校准DAC故障
   → 状态机bug
```

---

## 📊 与其他寄存器的组合诊断

### **CDR问题完整诊断矩阵**

| CDR Lock | VCO_CAL_DONE | VCO_FSM_STATE | 诊断结论 | 下一步 |
|----------|--------------|---------------|----------|--------|
| 0 | 0 | 0x0-0x1 | VCO未启动 | 检查Power状态机 |
| 0 | 0 | 0x2 | VCO粗调失败 | 检查参考时钟、VCO范围 |
| 0 | 0 | 0x3 | VCO细调失败 | 检查VCO增益、算法 |
| 0 | 1 | 0x4 | VCO OK，CDR问题 | 检查CDR参数、输入信号 |
| 1 | 1 | 0x4 | 正常 | - |
| 1 | 0 | - | 异常状态！ | VCO在运行中重校准 |

### **寄存器读取优先级（CDR失锁时）**
```
CDR Lock = 0 时的诊断顺序：

Priority 1（立即读取）：
1. RX_VCO_STAT_1 (0x1N90) ← 本寄存器
   → 检查VCO_CAL_DONE和FSM_STATE

Priority 2（如果VCO_CAL_DONE=1）：
2. RX_VCO_STAT_2 (0x1N91)
   → 检查VCO频率码
3. CDR相关参数
4. RX均衡参数

Priority 3（如果VCO_CAL_DONE=0）：
5. Power状态机
6. 参考时钟检查
7. VCO电源测量
```

---

## 💡 实战案例

### **案例1：随机CDR失锁**
```
客户报告：
- Link偶尔失锁
- 发生概率约5%
- 重启可恢复

RMA过程：
Step 1: 复现问题并记录
- 反复上电100次
- 记录每次的VCO状态

数据分析：
成功启动（95次）：
- VCO_CAL_DONE = 1
- FSM_STATE = 0x4
- 校准时间 = 35 ± 5ms

失败启动（5次）：
- VCO_CAL_DONE = 0
- FSM_STATE = 0x2（卡在COARSE_CAL）
- 超时 >100ms

关键发现：
失败时温度分布：
- 3次发生在冷启动（芯片温度<30°C）
- 2次发生在热启动后立即冷启动

根因：
- VCO冷启动时频率偏移大
- COARSE_CAL的搜索范围刚好在边界
- 部分corner下搜索不到

解决方案：
- 扩大VCO COARSE_CAL搜索范围
- 或增加校准重试次数
- 或预热VCO（dummy校准）
```

### **案例2：批次性VCO问题**
```
DPPM发现：
- 某批次VCO校准失败率3%（正常<0.1%）

RMA批次分析：
统计该批次所有芯片的VCO校准时间：

正常批次分布：
- 均值：35ms
- σ：5ms
- 范围：25-45ms

问题批次分布：
- 均值：45ms ← 偏高
- σ：15ms ← 过大
- 范围：30-80ms
- 3%超时失败

进一步分析失败样品：
- 全部失败在Lane 8-15（高Lane编号）
- 全部FSM卡在0x2（COARSE_CAL）
- Wafer Map显示失败芯片集中在边缘

工艺根因：
- Wafer边缘VCO电感值偏移
- 导致自由振荡频率超出COARSE_CAL范围
- 建议Fab检查VCO电感刻蚀工艺

价值：
- 定位系统性工艺问题
- 避免整批质量风险