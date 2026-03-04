**1️⃣ POR 触发窗口问题**

如果 ramp 太慢：

* POR comparator 可能反复进入临界区

* 产生毛刺 reset

power domain state machine 误触发

如果 ramp 太快：

* 某些 bias 未建立完成

* isolation 先释放

* logic 未 fully powered

**2️⃣ retention flop / isolation 时序**
``` text
power switch
↓
isolation enable
↓
reset release
↓
clock enable
```
如果 Vcore 上升斜率异常：

clock tree 提前启动

* 但 retention 还未稳定

* 导致 power domain FSM 错乱

**ARM 官方一般要求**

ARM CPU 一般对 ramp 有明确要求，例如：

* 0.1V/ms ~ 10V/ms

超出这个区间：

* 不保证 reset sequence

* 不保证 retention 正确恢复

**Retention 的本质是什么？**
它是一个特殊结构的触发器（flip-flop）。

普通寄存器结构：
它是一个特殊结构的触发器（flip-flop）。

**普通寄存器结构：**
``` text
D flip-flop
需要 VDD 供电
断电 → 数据消失
```

**Retention flop 结构：**
```text
主逻辑供电 (VDD)
+
小电压保持电源 (VDD_RET)
+
shadow latch
```
当主电源关闭时：

* 主电源断

* 逻辑停止

* 小电源仍供电

* 数据保存在 shadow latch 中

**当 PSO 发生：**

save 信号触发

* 数据存入 shadow

* 主电源断电

* VDD_RET 维持数据

恢复时：

* 主电源上电

* restore

* shadow 数据回写

**Retention 和 PSO 的关系**
PSO 流程一般是：

* 1. isolation enable

* 2. save retention

* 3. power gate off

恢复：
1. power on
2. restore retention
3. de-isolation
4. release reset

**如果 retention 出问题：**

* 状态机错乱

* PHY 参数丢失

* PCIe 训练异常

* 出现 link fail

**Retention 会受 ramp rate 影响吗**

会。

原因：

如果：

VDD_RET 太慢

restore 时主电源未稳定

save 信号 timing 错

可能发生：

* shadow 未成功写入

* restore 失败

* 数据半有效

表现为：

* 上电后某些 domain 行为异常

* 冷启动概率异常

* 低温更明显

---

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/79d4976d-bfc7-45b9-a837-9b3f22eae6c3" />
<img width="482" height="271" alt="image" src="https://github.com/user-attachments/assets/6778b87f-170a-44a5-9287-0864e4217366" />

