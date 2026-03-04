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
