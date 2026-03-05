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

---
在 **Transition → 1st step** 这一阶段，核心任务是将 CPU 从“活跃/空闲”状态彻底剥离，确保在掉电后数据不丢失且系统不会挂死。

以下是这一步中发生的详细硬件逻辑和微架构操作：

### 1. 现场保护 (Architectural State Saving)

当 `pwrdwn_pending` 置位时，硬件或底层固件（如 ARM 的 SCP 或 ATF）必须确保处理器的“灵魂”被保存：

* **通用寄存器 (GPRs):** 将 R0-R15（或 X0-X30）等当前运行数据压入特定的堆栈或专用的电源管理存储区。
* **状态寄存器:** 保存堆栈指针 (SP)、程序计数器 (PC) 和状态寄存器 (CPSR/SPSR)，以便唤醒时能从断点处“复活”。
* **系统控制寄存器:** 备份 MMU 配置、异常向量表地址等关键控制位。

### 2. 高速缓存清理 (Cache Flushing/Cleaning)

这是最耗时的一步。由于 CPU 内部的 L1/L2 Cache 通常是易失性的（VLD 掉电即失），必须确保脏数据（Dirty Data）回到内存：

* **Dirty Line Write-back:** 遍历 Cache，将所有修改过但尚未写入 DDR 的数据强制刷回。
* **Cache Coherency:** 如果是多核系统，该核需要退出“一致性域”（Cluster Coherency Domain）。它会发送信号给 **Snoop Control Unit (SCU)**，告知：“我不再接收其他核的缓存侦听请求了。”

### 3. 总线事务结清 (Bus Transaction Quiescing)

在进入 `1st step` 后，硬件会启动“静默”机制：

* **禁止新请求:** 阻止 CPU 发起任何新的读取或写入总线事务（如 AXI/ACE 事务）。
* **等待 ACK:** 等待所有已经发出的请求完成。如果此时有一个写请求还没收到内存控制器的确认（ACK），状态机会停在 `1st step` 等待，防止电源切断时总线上还有残留的残余电荷或未完成的逻辑。

### 4. 中断屏蔽与重定向

* **Masking:** 屏蔽非唤醒源的中断。
* **GIC (Generic Interrupt Controller) 交互:** 告诉中断控制器，该核心即将不可用。如果有新的中断进来，中断控制器应将其路由到其他活跃的核心，或者标记为“待处理”直到该核唤醒。

---

### 硬件信号视角

在这一步，你通常能在仿真波形中看到：

1. `standbywfi` 为高（CPU 已进入空闲）。
2. **`pwrdwn_pending`** 跃迁为高。
3. 随后触发一系列 **`Cache_Flush_Done`** 或 **`Bus_Idle`** 内部确认信号。

> **提示：** 如果系统在这一步卡住（Hang），通常是因为总线上有挂起的请求未返回 ACK，或者是缓存清理逻辑陷入了死循环。

**您是想了解这些操作是由硬件自动完成（Hardware-managed）还是需要软件参与（Software-managed）的配置过程？**
