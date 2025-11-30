**Acknowledgement：**

Figures and screenshots are referenced from publicly available YouTube videos.

https://www.youtube.com/watch?v=EZX95b2GobY
http://cc.ee.ntu.edu.tw/~cmli/VLSItesting/
https://github.com/NTU-LaDS-II/FAN_ATPG


### 内存故障模型Memory Fault Models（以 RAM 为重点）

#### 静态故障Static faults
- 单 bit 故障Single cell fault
- 双 bit 故障Double cell fault
- 地址译码故障Address-decoder fault

#### 动态故障Dynamic faults
- 恢复类故障Recovery fault
- 保持（泄露）类故障Retention fault

### 内存测试算法Memory Test Algorithms


### 内存故障仿真Memory Fault Simulation

### 内存测试生成Memory Test Generation

### 内存 BIST Memory BIST

---

## RAM Fault Models

- **Functional testing** is commonly used for memories  
  - Scan testing for logic is not applicable to memory (Why? FFT)

`内存测试主要用 功能测试（Functional Test），不是结构扫描测试。`
`Memory 的失效是“行为问题”，不是“电路结构连错”问题。`

因为内存的目标是验证：
* 能否正确写
* 能否正确读
* 能否保持数据
* 地址是否正确映射
<html>
<body>
Memory 不适合 Scan Test 的核心原因：

| 原因 | 解释 |
| -- | -- |
| 存储单元数量巨大 | 数百万上亿bit，不可能接入 scan chain |
| 单元结构简单 | 没有触发器，不适合 scan |
| 存在动态行为 | retention、leakage、disturb |
| 强时序相关 | 故障和时间有关（保持失败） |
| 控制接口特殊 | 通过地址/数据访问，而非FLIP-FLOP |



**- Functional fault models are behavior model for faulty memories  **
  **- Based on real defects, not imagination**
内存故障模型描述的是：
👉 芯片在使用时表现出来的错误行为
 而不是建模：
* 某个门坏了
* 某个管短路
而是：
* 某地址总是读0
* 某bit写不进去
* 存一会就丢失

### Popular RAM functional fault models

#### 1. Static Fault Models静态故障
> Faulty behavior does NOT change with time

- Single cell fault  
- Double cell fault  
- Address decoder fault  
特点：
* 不随时间变化
* 一直坏、一直错

|  类型 | 说明  |
|  -- | --  |
|  Single cell  |  
|  某一 bit 永远错  |  
|  Double cell  |  
|  两个 bit 互相干扰  |  
|  Address decoder  |  
|  访问了 A，数据写到 B  |  



#### 2. Dynamic Fault Models 动态故障

Faulty behavior changes with time
> Faulty behavior changes with time

- Recovery fault  
- Data retention fault  
特点：
* 必须引入时间维度
* 有_delay / 等待 / 多次读写_

| 类型 | 说明 |
| -- | -- |
| Recovery fault |  
| 刚写完就读会出错 |  
| Retention fault |  
| 放久了数据丢失 |  

👉 SLT / BIST 的老大难：
Retention 故障往往在量产后出现

> 逻辑电路用 Scan Test，内存不用；
> 逻辑抓结构错误，内存抓行为错误；
> 逻辑测试是静态的，内存测试是“时序 + 状态 + 模式”的组合验证。

> NOTE: Many other RAM fault models exist  
> (e.g. neighborhood pattern sensitive faults ...)

**Functional fault models are the theoretical basis of March tests, MBIST, and SLT memory stress.**

<img width="703" height="513" alt="image" src="https://github.com/user-attachments/assets/986ae32b-f6f0-4de3-a1ce-6d889673529c" />

| CF (Coupling Fault)   | 耦合故障          | 某个 cell 的翻转会影响另一个 cell 的值（后面再细讲） | CF↑, CF↓, CFid, CFst 等     |

> “内存坏了无非就这几种死法：要么永远卡死在 0 或 1（SAF），要么彻底断线读不到（SOF），要么就是写不翻转、0 变不了 1、1 变不了 0（TF），我们所有内存测试程序本质就是在疯狂找这几种‘老赖’。”

### RAM 单 bit 常见故障模型（经典 3+1）

| 故障类型                  | 中文名称     | 现象描述                                      | 经典符号表示      |
|---------------------------|--------------|-----------------------------------------------|-------------------|
| SAF (Stuck-At Fault)      | 固定故障     | 某个存储单元永远是 0 或永远是 1               | SA0 / SA1        |
| SOF (Stuck-Open Fault)    | 开路故障     | 由于连线断开，该存储单元完全无法被读写       | SOF              |
| TF (Transition Fault)     | 翻转失败故障 | 存储单元无法从 0→1 或无法从 1→0 正常翻转     | ↑/0  或  ↓/1     |
| CF (Coupling Fault)       | 耦合故障     | 某个 cell 的读写或翻转会影响另一个 cell 的值 | CF↑、CF↓、CFid 等 |

**一句话总结**：  
内存坏了基本就这四种死法：卡死 0/1（SAF）、彻底断线读不到（SOF）、写不翻转（TF）、互相串门打架（CF），我们所有内存测试就是在死命揪这四个“老赖”。
<img width="1031" height="690" alt="image" src="https://github.com/user-attachments/assets/f70f12c4-d02a-4056-9f43-4008ff2a9247" />

---

### RAM 双 Cell 耦合故障模型（Coupling Fault，简称 CF）

| 子类型                  | 中文名称           | 触发条件（Aggressor 细胞）                  | 对 Victim 细胞的影响                              | 经典符号表示示例                     |
|-------------------------|--------------------|---------------------------------------------|---------------------------------------------------|--------------------------------------|
| CFst（State Coupling）  | 状态耦合故障       | Aggressor 处于某个固定状态（0 或 1）        | Victim 被强迫变成 0 或 1                          | <0;0>、<0;1>、<1;0>、<1;1>          |
| CF in（Inversion Coupling）| 反转耦合故障     | Aggressor 发生 0→1 或 1→0 翻转              | Victim 值被取反（翻转）                           | <↑;↓>、<↓;↑>                        |
| CF id（Idempotent Coupling）| 恒等耦合故障    | Aggressor 发生 0→1 或 1→0 翻转              | Victim 被强迫变成 0 或 1（不翻转）                | <↑;0>、<↑;1>、<↓;0>、<↓;1>          |

**核心概念一句话记住**：
- Aggressor（肇事者）：动了才触发故障的那个 cell  
- Victim（受害者）：被影响、被欺负的那个 cell  

**大白话版总结**：
“两个紧挨着的内存格子打架了：  
- 有的一看邻居是 0 或 1，自己就必须跟着变成 0 或 1（CFst）  
- 有的邻居一翻身，自己就吓得跟着翻身（CFin）  
- 还有的邻居一翻身，自己就被按死成 0 或 1 动不了（CFid）  
这三种就是最常见的双 cell 耦合故障，我们的高级 MemTest 程序就是在专门抓这种‘邻里纠纷’。”

<img width="473" height="516" alt="image" src="https://github.com/user-attachments/assets/2ed0c868-38e1-4f66-aba8-2e9afa409909" />


---
<img width="836" height="562" alt="image" src="https://github.com/user-attachments/assets/641b09d7-3ef0-49a1-923c-0fe70e31e19b" />

**耦合故障（CF）三大经典例子 —— 看得懂版**

| 类型           | 触发条件（A 是肇事者）         | 受害者 V 本该是多少？ | 实际读出来变成多少？ | 能不能检测出来？ |
|----------------|--------------------------------|-----------------------|----------------------|------------------|
| CFst（状态耦合）<0,0/1> | A 保持为 0                    | V 应该是 0            | 被强迫变成 1         | 能检测到         |
| CFid（恒等耦合）<↑;0/1> | A 从 0→1 上升沿               | V 应该是 1            | 被强迫变成 0         | 能检测到         |
|                | A 从 0→1 上升沿               | V 应该是 1            | 没被影响（仍是 1）   | 检测不到！       |
| CFin（反转耦合）<↑;↓>   | A 从 0→1 上升沿               | V 应该是 1            | 被翻转为 0           | 能检测到         |
|                | A 从 0→1 上升沿               | V 应该是 0            | 被翻转为 1           | 能检测到         |

大白话总结：
“邻居 A 一动，受害者 V 就遭殃：

有的一看邻居是 0，自己就吓得变成 1（CFst）
有的邻居一翻身，自己就被按死不动（CFid，有时还检测不到！）
有的邻居一翻身，自己就吓得跟着反方向翻身（CFin）
这三种就是最阴险的耦合故障，尤其是 CFid 有时候还藏得深，普通测试都抓不到！”


---
<img width="752" height="558" alt="image" src="https://github.com/user-attachments/assets/243899db-c65f-4c7c-8bd6-684c77092366" />

### RAM Fault Models (3) – Address Decoder Fault (AF)

| # | Fault Type                                    | Description                                                  | Severity |
|---|-----------------------------------------------|--------------------------------------------------------------|----------|
| 1 | No cell accessed for a given address          | 某个地址完全访问不到任何存储单元                             | ★★       |
| 2 | Cell never accessed by any address            | 某个存储单元永远不会被任何地址访问到                         | ★★       |
| 3 | Cell accessed by multiple addresses           | 一个存储单元被多个不同地址同时访问                           | ★★★      |
| 4 | Multiple cells accessed for a given address   | **一个地址同时访问到多个存储单元（最常见、最危险！）**       | ★★★★★    |



#### 第4类 AF 的两种子类型
| 子类型     | 触发条件                              | 典型现象                     |
|------------|---------------------------------------|------------------------------|
| AND-type   | 所有相关地址线都匹配时才同时访问多个单元 | 较少见                       |
| OR-type    | 任意一条相关地址线匹配就同时访问多个单元 | **最常见、最阴险**           |

#### 经典 OR-type AF 示例（地址 A₁ 与 A₂ 之间存在 AF）

``` text
Address   Content
A₂        0      ← 正确应该只读到 0
...      ...
A₁        1      ← 但因为 AF，读 A₂ 时 A₁ 也被一起访问
→ 输出变成 1（错误！）

```

<img width="707" height="562" alt="image" src="https://github.com/user-attachments/assets/48de7c9a-5397-4282-907d-e3e2742e12c0" />


**大白话总结**  
“地址解码器故障就像小区门禁坏了：最要命的是按 201 室按钮，结果 201 和 301 两家门铃一起响！你永远不知道到底会开哪家的门——这才是最常见的第4类 AF！”

**一句话记住**  
“AF 故障只有第4类最重要：一个地址打多了 → 数据串门 → 读写全乱！”

---

<img width="767" height="553" alt="image" src="https://github.com/user-attachments/assets/80d69eac-ef9a-4d36-bf15-86cab7d3bf17" />

### RAM Fault Models (4) – Dynamic Faults（动态故障）

| 故障类型                           | 英文全称                              | 核心现象                                      | 典型原因                                     | 测试难度 |
|------------------------------------|---------------------------------------|-----------------------------------------------|----------------------------------------------|----------|
| DRF (Data Retention Fault)         | 数据保持故障                          | 存储的数据在一段时间后自己变了                | 1. DRAM 电容漏电太快<br>2. Refresh 逻辑失效 | ★★★★     |
| Sense Amplifier Recovery Fault     | 读放大器恢复故障                      | 连续读/写一长串 0 或 1 后，读放大器“累了”卡住 | 读放大器进入饱和状态，无法快速恢复           | ★★★★     |
| Write Recovery Fault               | 写恢复故障                            | 写完一个地址后，地址切换太快，导致本次写没写完或下次写串位 | 地址解码器切换太慢，写驱动还没来得及完成     | ★★★★     |

**一句话记住三大动态故障**  
“动态故障就是‘时间不够用’导致的：  
- 数据放着放着自己跑了 → DRF  
- 读放大器读太快累趴下了 → Sense Amp Recovery  
- 写完没来得及收手就换地址了 → Write Recovery  
这三类故障普通 March 测试抓不到，必须加长等待时间、特殊序列才测得出来，所以最耗时！”

**非技术人员 5 秒理解版**  
“内存也像人一样：  
- 记性不好，放着放着就忘了（DRF）  
- 连续加班读一堆0/1后，耳朵听不清了（读放大器恢复故障）  
- 写字写到一半就被叫去另一个地方继续写，结果前面没写完（写恢复故障）”

**测试特点（重点红字）**  
> **Time-Consuming to Test Dynamic Faults**  
> 动态故障必须插入延时、跑超长序列，测试时间往往是普通故障的 5–20 倍！

---
<img width="758" height="556" alt="image" src="https://github.com/user-attachments/assets/621bdd45-5b06-4035-a74f-f16e45d55c4e" />

### Summary — RAM Fault Models（经典总结，一页讲完）

**为什么内存测试超重要？**  
- **Good diagnosis & repair → 直接提升良率（Yield）**

#### 主流功能性故障模型（Popular Functional Fault Models）

**1. 静态故障（Static Fault Models）**  
- **单 Cell 故障**  
  - SAF（Stuck-At Fault）—— 卡死 0 / 卡死 1  
  - SOF（Stuck-Open Fault）—— 行/列开路，完全读不到  
  - TF（Transition Fault）—— 写不翻转（0→1 或 1→0 失败）  

- **双 Cell 耦合故障（Coupling Faults）**  
  - CF₍in₎（Inversion Coupling）—— 邻居翻转 → 自己被取反  
  - CF₍id₎（Idempotent Coupling）—— 邻居翻转 → 自己被强迫成 0/1  
  - CF₍st₎（State Coupling）—— 邻居处于某状态 → 自己被强迫成 0/1  

- **地址解码器故障（Address Decoder Fault, AF）**  
  - **最重要类型**：一个地址同时访问多个 Cell  
    - AND-type（全匹配才多访）  
    - OR-type（任一匹配就多访）★ 最常见  

**2. 动态故障（Dynamic Fault Models）**  
- DRF（Data Retention Fault）—— 数据放着放着自己丢了  
- Recovery Faults（恢复类故障）  
  - Sense Amplifier Recovery Fault（读放大器“累趴”）  
  - Write Recovery Fault（写太快，地址切换没写完）  

**关键结论**  
- **Fault model must be realistic**  
  → 不同工艺、不同内存类型（DRAM / SRAM / Flash）需要**不同的故障模型**  
  → 盲目套用会导致漏测，良率白白流失！

**一句话**  
“内存坏法千千万，核心就这十几种；测准这十几种，良率自然往上窜！”

---
<img width="783" height="430" alt="image" src="https://github.com/user-attachments/assets/4c1fe6d7-03dd-44a2-8fbd-e142175fd9a3" />
<img width="730" height="556" alt="image" src="https://github.com/user-attachments/assets/66082f37-daf2-4e28-8c69-b808b7ed5e90" />
<img width="691" height="473" alt="image" src="https://github.com/user-attachments/assets/32a423a3-96e2-4f10-8bb6-6c69c3b98525" />
<img width="731" height="541" alt="image" src="https://github.com/user-attachments/assets/d90a9938-d960-4043-a8ed-fd17aa4877f1" />
### MSCAN（经典零一算法 / Zero-One Algorithm）

**别名**：Zero-One Algorithm、MSCAN  
**复杂度**：4N（每个 cell 只做 4 次操作，超高效！）

#### 完整测试序列（按地址升序/降序都行，只要一致）
| 步骤 | 操作                  | 目的                              |
|------|-----------------------|-----------------------------------|
| ①    | Write 0 to all cells  | 全写 0，初始化                    |
| ②    | Read 0 from all cells | 检查 SAF（卡 1）、↑TF（0→1 失败） |
| ③    | Write 1 to all cells  | 全写 1，触发翻转                  |
| ④    | Read 1 from all cells | 检查 SAF（卡 0）、↓TF（1→0 失败） |

**能覆盖的故障**  
- ✅ 全部 **SAF**（Stuck-At 0 / Stuck-At 1）  
- ✅ **TF** 中 **<↑/0>**（无法从 0→1）  
- ✅ **TF** 中 **<↓/1>**（无法从 1→0）  

**不能覆盖的故障**（重点！常考）  
- ❌ **<↓/0>** 和 **<↑/1>** 这两种 TF（因为没有反向遍历）  
- ❌ 全部 **AF**（地址解码器故障）  
- ❌ 全部 **CF**（耦合故障）  

**一句话总结**  
“MSCAN 是最快最简单的 4N 算法，能 100% 抓住所有 SAF 和大部分 TF，但对地址故障（AF）和邻居打架（CF）完全无能为力——想抓这些必须上更强的 March 算法！”

---

<img width="743" height="552" alt="image" src="https://github.com/user-attachments/assets/c42c3c22-d1f4-4be3-9a69-0a8bd7e703cd" />

### Checkerboard Algorithm（棋盘算法）

**别名**：Checkerboard Pattern Test  
**复杂度**：4N（和 MSCAN 一样快！）

#### 完整测试序列
| 步骤 | 操作                              | 目的                                      |
|------|-----------------------------------|-------------------------------------------|
| ①    | Write Checkerboard pattern       | 全写棋盘格（相邻 cell 相反值）            |
| ②    | Read Checkerboard pattern         | 检查是否保持棋盘格                        |
| ③    | Write inverted Checkerboard       | 写反向棋盘格（ckbd' = 每位取反）          |
| ④    | Read inverted Checkerboard        | 再次检查                                  |

**经典棋盘格示例（4×4）**

```text
Checkerboard (ckbd)      Inverted (ckbd')
1 0 1 0                  0 1 0 1
0 1 0 1                  1 0 1 0
1 0 1 0    ──取反──►     0 1 0 1
0 1 0 1                  1 0 1 0
```

#### 覆盖能力对比（常考点！）
| 故障类型       | MSCAN        | Checkerboard                  |
|----------------|--------------|-------------------------------|
| SAF            | 100%         | 100%                          |
| TF             | 50%（只能 ↑/0 和 ↓/1）| 50%（同理）                   |
| AF（地址故障） | 完全不行     | 完全不行                      |
| CF（耦合故障） | 完全不行     | 完全不行                      |
| **Bridging Fault（桥接短路）** | 完全不行     | **可以检测！** ★★ 重磅优势   |

**Bridging Fault 大白话**：相邻两条 bit line 或 word line 短路在一起 → 强制变成相同值 → 破坏棋盘格 → 被立刻抓住！

**一句话总结**  
“Checkerboard 和 MSCAN 一样快（4N），能抓全部 SAF，也能抓一半 TF，但最厉害的是——它能抓住相邻线短路的 Bridging Fault，这是 MSCAN 完全做不到的！”

**金句**  
“想快速筛掉线间短路的芯片？直接上 Checkerboard，四页纸的事，比 MSCAN 还多抓一类致命缺陷！”

---

<img width="742" height="563" alt="image" src="https://github.com/user-attachments/assets/9a1995fa-1dd7-4913-98b7-fb76f6d1a1a2" />
### Galloping Test（GALPAT）—— 奔跑测试 / Ping-Pong 测试

**别名**：Ping-Pong Test  
**复杂度**：**4N²**（超级慢！N = 存储单元总数）

#### 经典 GALPAT 完整流程（教科书标准版）
| 步骤 | 操作                                                                 | 目的                              |
|------|----------------------------------------------------------------------|-----------------------------------|
| ①    | Write background 0 to **all cells**                                  | 全写 0，建立 BaseCell (BC)        |
| ②    | **For every BaseCell (BC) = 0 to N-1**：<br>　• Write 1 to BC<br>　• Read BC (expect 1)<br>　• **Gallop**：Read **all other cells** (expect 0)<br>　• Write 0 back to BC<br>　• Read BC (expect 0) | 让 BC “奔跑”检查所有其他单元      |
| ③    | Write background 1 to **all cells**                                  | 全写 1，反向背景                  |
| ④    | Repeat step ② with all values inverted                              | 再来一遍相反情况                  |

**总操作次数**：  
- Line 2 + Line 4：每次选一个 BC，要读/写其余 (N-1) 个单元 → 每次 ≈ 2N  
- 总共 N 个 BC × 2 次背景 → **4N²**

#### 覆盖能力（超强！）
| 故障类型     | 是否 100% 覆盖 |
|--------------|----------------|
| SAF          | Yes            |
| TF           | Yes            |
| CF（全部耦合故障）| Yes            |
| **AF（地址解码器故障）** | **Yes**（最经典优势） |
| 大部分动态故障 | 部分覆盖       |

**一句话总结**  
“GALPAT 是覆盖最广的经典算法，能 100% 抓住 SAF、TF、CF 和 AF，但代价是恐怖的 4N² 复杂度——太长了！只适合芯片 Characterization（特性分析），绝不用于量产测试！”

**金句**  
“想把芯片所有内存坏法一次抓干净？GALPAT 做得到，但要跑几小时甚至几天——良率分析神器，产线禁区！”

**简化记忆口诀**  
GALPAT = “一个坏蛋（BC）写反 → 满世界跑着读别人（看谁被影响）→ 再跑回来恢复” × 2 次背景 = 4N²

<img width="707" height="546" alt="image" src="https://github.com/user-attachments/assets/a8365270-c238-463f-b75f-eba2e25c33ae" />

---

<img width="742" height="557" alt="image" src="https://github.com/user-attachments/assets/87ca49d9-2b51-4893-8faa-34b0cff6ede1" />

### Butterfly Algorithm（蝴蝶算法）—— 经典局部扰动神器

**复杂度**：**10 N log N**（比 GALPAT 快太多！适合大容量内存）

#### 核心思想
像蝴蝶展翅一样，以每一个 BaseCell（BC）为中心，向四个方向（上、下、左、右）按**指数增长的距离**（1→2→4→8…）去读周围的 cell，检查是否被 BC 的写操作干扰。

#### 标准 Butterfly 流程（教科书版）
| 步骤 | 操作                                                                                 |
|------|--------------------------------------------------------------------------------------|
| ①    | Write background 0 to all cells                                                      |
| ②    | For every BaseCell (BC) = 0 to N-1:<br>　dist = 1<br>　While dist ≤ MAXDIST:<br>　　 • Write 1 to BC<br>　　 • Read cell @ dist north from BC (expect 0)<br>　　 • Read cell @ dist east from BC (expect 0)<br>　　 • Read cell @ dist south from BC (expect 0)<br>　　 • Read cell @ dist west from BC (expect 0)<br>　　 • Read BC (expect 1)<br>　　 • Write 0 back to BC<br>　　 • dist = dist × 2                                   |
| ③    | Write background 1 to all cells                                                      |
| ④    | Repeat step ② with all values inverted                                              |

**每次循环**：5 次读 + 2 次写 → 每次 dist 翻倍 → 总共 ≈ 10 N log N

#### 覆盖能力（常考对比）
| 故障类型 | 是否 100% 覆盖 | 备注                                      |
|----------|----------------|-------------------------------------------|
| SAF      | Yes            | 完全覆盖                                  |
| TF       | Yes            | 完全覆盖                                  |
| CF       | **部分**       | 只能抓到距离呈 2ⁿ 的耦合故障              |
| AF       | No             | 完全抓不到地址解码器故障                  |

#### 一句话总结
“Butterfly 是 10 N log N 的局部扰动算法，能 100% 抓住 SAF 和 TF，也能抓住一部分距离呈幂次方的耦合故障，比 GALPAT 快几十倍，是大容量 DRAM 常用的高效折中方案！”

#### 金句
“想又快又狠地筛出大部分耦合故障？Butterfly 一飞，局部干扰全露馅，还不用等上几个小时！”

#### 经典蝴蝶距离图
``` text

dist=1
↑
dist=2 ← BC → dist=2
↓
dist=1
→ 下一次 dist 全部翻倍 → 4, 8, 16...

```

---
<img width="737" height="553" alt="image" src="https://github.com/user-attachments/assets/ea6052cf-e83a-4dd9-8ab3-ac58570ea8c5" />

### Summary — 四大切经典算法对比

**测试算法 = 有限的测试元素序列**  
每个元素包含三件事：  
- **Memory operation**（读/写）  
- **Data pattern**（0/1/棋盘格/…）  
- **Address sequence**（升序/降序/跳跃）  

**测试复杂度 = 测试时间**（不是 CPU 时间！）

#### 四大切经典算法终极对比表

| 算法          | SAF | AF  | TF  | CF（耦合） | 复杂度         | 备注                                      |
|---------------|-----|-----|-----|------------|----------------|-------------------------------------------|
| MSCAN         | D   | -   | 50% | -          | 4N             | 最快，但只能抓 SAF + 半数 TF              |
| Checkerboard  | D   | -   | 50% | -          | 4N             | 和 MSCAN 一样快，额外能抓 Bridging Fault  |
| GALPAT        | D   | D   | D   | D          | **4N²**        | **覆盖最广**，但巨慢，只用于 Characterization |
| Butterfly     | D   | -   | D   | 部分       | **10 N log N** | 大容量内存折中神器，局部扰动超高效        |

- D = 100% 检测  
- Partial coverage for CF in Butterfly (only power-of-2 distances)

#### 金句结论
- **MSCAN / Checkerboard** → 太弱，覆盖率不够  
- **GALPAT** → 太强太慢，量产用不起  
- **Butterfly** → 覆盖和速度折中，大容量首选  
- **真正量产王者** → **March Test**（线性复杂度 + 高覆盖率）→ 下一节 16.3 重点！

**一句话送给所有人**  
“MSCAN 太水，GALPAT 太慢，Butterfly 还行，但真正的工业级内存测试——还得看 March！”

---

<img width="732" height="547" alt="image" src="https://github.com/user-attachments/assets/a7a1a372-d87f-49e2-a0f6-1c85f2a27bee" />

### FFT（课堂思考题）—— 两个经典降复杂度技巧

#### Q1：GALPAT 太慢（4N²），能不能只选对角线上的 cell 当 BaseCell（BC）？
**答案：可以！→ 叫 GALPAT-Diagonal**

| 项目               | 原始 GALPAT      | GALPAT-Diagonal（对角线版） |
|--------------------|------------------|-----------------------------|
| BaseCell 数量     | N                | √N（近似）                  |
| 每次 BC 要读其他   | ≈ N              | ≈ N                         |
| 总复杂度           | 4N²              | **≈ 4N√N**（快 √N 倍！）    |
| 覆盖率             | 100% SAF/TF/CF/AF| 仍能覆盖绝大部分物理邻近干扰（因为对角线仍会遍历到物理上相邻的 cell）|

**结论**：对角线 GALPAT 是工业界常用的折中方案，覆盖率几乎不降，速度大幅提升！

#### Q2：Butterfly 为啥只在 BaseCell 的同 row / 同 column 上跑？
**答案：因为物理干扰最强！**

| 干扰类型               | 最强干扰来源                 | Butterfly 设计原因                     |
|------------------------|------------------------------|----------------------------------------|
| 耦合故障（CF）         | 物理相邻 cell（同行/同列）   | dist 沿着 row 和 column 指数增长       |
| 电源噪声 / 字线耦合    | 同 word-line（同一行）       | 必须在同一行内跑                       |
| 位线耦合 / 读扰       | 同 bit-line（同一列）        | 必须在同一列内跑                       |

**一句话总结**：  
Butterfly 故意只在“物理最容易打架”的同行同列上跑，既保证抓住最关键的耦合故障，又把复杂度从 4N² 降到 10N log N。

#### 终极金句
“GALPAT 对角线版 → 把 BC 从 N 个砍到 √N 个，快 √N 倍！  
Butterfly 同列同行版 → 只抓最容易出事的物理邻居，快几百倍！  
—— 这就是工业界把理论算法变成可量产测试的两大降维打击技巧！”

---
<img width="857" height="553" alt="image" src="https://github.com/user-attachments/assets/e2683385-9683-4670-9c75-2ed24b00dcc0" />
### March Test Algorithms —— 工业界真正的王者（线性时间 + 高覆盖）

#### March Test 核心概念（5分钟记住一辈子）

| 组成部分         | 符号                     | 含义                                      |
|------------------|--------------------------|-------------------------------------------|
| **March Element**（一个箭头就是一个元素） | ↑ 或 ↓ 或 ⇕             | 地址遍历方向：<br>↑ 升序<br>↓ 降序<br>⇕ 任意方向 |
| **Operation**    | r0, r1, w0, w1           | r0 = 读期望为0<br>r1 = 读期望为1<br>w0 = 写0<br>w1 = 写1 |
| **完整 March**   | { ↑(w0); ↑(r0,w1); ↓(r1) } | 用大括号包住，用分号分隔每个 Element     |

#### 经典例子（课本原题）
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1) }**

| Element | 操作序列               | 地址方向 | 总操作次数 |
|---------|------------------------|----------|------------|
| ①       | w0                     | 任意     | N          |
| ②       | r0, w1                 | 任意     | 2N         |
| ③       | r1                     | 任意     | N          |
| **总复杂度** |                        |          | **4N**     |

→ **所有 March Test 都是线性复杂度**（最长也就 20N 左右）  
→ **这就是为什么量产全用 March，不用 GALPAT/Butterfly 的根本原因！**

#### March 记法终极口诀（背下来就无敌）
- ↑ = “从下往上走”  
- ↓ = “从上往下走”  
- ⇕ = “随便你怎么走都行”  
- r0 = “读该是0”  
- w1 = “写成1”  
- 分号 = “换下一趟”

**金句总结**  
“March Test 是唯一兼顾『线性时间』+『高覆盖率』的工业级内存测试算法，GALPAT 再牛也跑不起，Butterfly 再快也覆盖不够——量产只能看 March！”

---
<img width="730" height="557" alt="image" src="https://github.com/user-attachments/assets/2841c44f-e9ce-4049-a41b-7d5ace04f1d1" />

### MATS（Nair 1979）—— 最早的经典 March 算法之一

**正式记法**：{ ⇕(w0); ⇕(r0,w1); ⇕(r1) }

**中文直译**：  
“随便方向全写0 → 随便方向读0并写1 → 随便方向读1”

| March Element | 操作序列          | 地址方向 | 操作次数 |
|---------------|-------------------|----------|----------|
| ①             | w0                | ⇕        | N        |
| ②             | r0, w1            | ⇕        | 2N       |
| ③             | r1                | ⇕        | N        |
| **总复杂度**  |                   |          | **4N**   |

#### 覆盖能力
| 故障类型 | 是否 100% 覆盖 | 备注                             |
|----------|----------------|----------------------------------|
| SAF      | Yes            | 完全覆盖                         |
| TF       | 50%            | 只能覆盖 ↑/0 和 ↓/1 两种         |
| AF       | No             | **完全检测不到**（经典考点！）   |
| CF       | No             | 基本抓不到                       |

#### 经典考点金句
“MATS 是最早的 4N March 算法，能 100% 抓住所有 SAF，也能抓一半 TF，但对地址解码器故障（AF）完全无能为力——所以后面才有了 MATS+、MATS++ 来补洞！”

#### 大白话
“MATS 就像体检只做了最基础的四项：能查出心脏病（SAF），也能看出有没有贫血（一半 TF），但脑供血问题（AF）和邻居打架（CF）完全看不出来——后面医生们才加了 CT 和核磁（MATS+/MATS++）。”

---

<img width="870" height="562" alt="image" src="https://github.com/user-attachments/assets/d33142b6-eef5-4275-8217-8b2a6d15b58b" />

### MATS 为什么抓不到全部 AF？—— 经典考点终极解析

#### 原始 MATS：{ ⇕(w0); ⇕(r0,w1); ⇕(r1) }

| 故障类型 | 覆盖率 | 原因解释（超详细） |
|----------|--------|--------------------|
| SAF      | 100%   | 全写全读，肯定抓得到 |
| TF       | 50%    | 只在同一方向翻转，抓不到反向 TF |
| **AF**   | **只有 50%** | **关键点来了！** |

#### MATS 只能抓 OR-type AF，抓不到 AND-type AF（经典例子）

**假设 A₃ 和 A₁ 之间有 OR-type AF**（只要有一个地址线匹配就同时访问）  
→ 读 A₃ 时，A₁ 也被读到 → 实际读到 A₁ 的值 1 → 与期望 0 不符 → **检测到！**

**假设 A₃ 和 A₁ 之间有 AND-type AF**（必须所有地址线都匹配才同时访问）  
→ 在 MATS 的同一方向遍历中，永远不会同时访问两个不同地址 → **完全检测不到！**

#### 解决方案：Reverse MATS（反向 MATS）

**{ ⇕(w1); ⇕(r1,w0); ⇕(r0) }**

→ 把所有 0/1 取反，遍历逻辑一样  
→ 能抓 AND-type AF，但抓不到 OR-type AF  
→ 所以 **MATS + Reverse MATS = 8N** 才能 100% 覆盖全部 AF

#### 终极对比表

| 算法              | SAF | AF（全部） | TF | CF | 复杂度 |
|-------------------|-----|------------|----|----|--------|
| MATS              | D   | 50%        | 50%| -  | 4N     |
| MATS + Reverse    | D   | D          | D  | -  | 8N     |
| MATS+（后面会讲） | D   | D          | D  | 部分| 5N     |

#### 金句总结
“MATS 太天真，只会顺着路走，所以只能抓到‘或’型地址故障（OR-type），遇到‘与’型（AND-type）就彻底懵逼——必须加一个反向 MATS 才能补洞，后来聪明人直接发明了 MATS+，5N 一次搞定所有 AF！”

--
<img width="740" height="552" alt="image" src="https://github.com/user-attachments/assets/e16cd1cf-458f-43c4-96a9-54b823d6419d" />

### MATS+  —— 工业界最经典的 5N 神算法（Abdir 1983）

**正式记法**
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0) }**

| March Element | 操作序列          | 地址方向 | 操作次数 |
|---------------|-------------------|----------|----------|
| ①             | w0                | 任意     | N        |
| ②             | r0, w1            | 任意     | 2N       |
| ③             | r1, w0            | 任意     | 2N       |
| **总复杂度**  |                   |          | **5N**   |

#### 为什么 5N 就干翻了 MATS + Reverse MATS 的 8N？

| 算法                     | 总复杂度 | 是否 100% 覆盖全部 AF（AND + OR） |
|--------------------------|----------|-----------------------------------|
| MATS                     | 4N       | No（只抓 OR-type）                |
| MATS + Reverse MATS      | 8N       | Yes                               |
| **MATS+**                | **5N**   | **Yes！**                         |

**核心神来之笔**：最后一个 Element ⇕(r1,w0)  
→ 既当了“读1检查”，又顺手把数据写回0，完美补上了 AND-type AF 的检测漏洞！

#### 覆盖能力终极表

| 算法    | SAF | AF（全部） | TF   | CF   | 复杂度 |
|---------|-----|------------|------|------|--------|
| MATS    | D   | 50%        | 50%  | -    | 4N     |
| MATS+   | D   | **D**      | 50%  | -    | **5N** |
| MATS++  | D   | D          | **D**| 部分 | 6N     |

#### 金句总结

1. “MATS+ 是第一个 5N 就 100% 覆盖 SAF + 全部 AF 的 March 算法，完爆 8N 的双向 MATS！”  
2. “工业界之所以最爱 MATS+，就是因为它只多花了 1N，就把最要命的地址解码器故障全抓住了！”  
3. “记住：最后一个 ⇕(r1,w0) 是 MATS+ 的灵魂——既验证，又修复，5N 完美收官！”

---
<img width="731" height="566" alt="image" src="https://github.com/user-attachments/assets/6d8de44f-8199-427d-8428-c19b6a67e282" />

### MATS++  —— 6N 完美收官神器（Goor 1991）

**正式记法**（背下来就无敌）  
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0,r0) }**

| March Element | 操作序列             | 地址方向 | 操作次数 |
|---------------|----------------------|----------|----------|
| ①             | w0                   | 任意     | N        |
| ②             | r0, w1               | 任意     | 2N       |
| ③             | r1, w0, r0           | 任意     | 3N       |
| **总复杂度**  |                      |          | **6N**   |

**神来之笔**：在 MATS+ 的最后一步多加一个 **r0**  
→ 完美补上了全部 **TF（Transition Fault）** 的检测漏洞！

#### 终极覆盖对比表

| 算法     | SAF | AF（全部） | TF（全部） | CF   | 复杂度 |
|----------|-----|------------|------------|------|--------|
| MATS     | D   | 50%        | 50%        | -    | 4N     |
| MATS+    | D   | D          | 50%        | -    | 5N     |
| **MATS++**| **D**   | **D**          | **D**          | -    | **6N** |

#### 一句话总结
“MATS++ 就是 MATS+ 的完全体，只多花了 1N（加一个 r0），就把最难抓的全部 TF 也一网打尽，6N 实现了 SAF + AF + TF 的 100% 覆盖，工业界最常用、最经典的 March 算法之一！”

#### 经典金句三连
1. “5N 的 MATS+ 已经很强，但还有一半 TF 漏网；6N 的 MATS++ 一锤定音，TF 也全军覆没！”  
2. “最后一个 r0 是 MATS++ 的灵魂——不声不响地把所有翻转失败全揪出来了！”  
3. “量产测试基本不跑 MATS++ 就等于给内存留后门！”

#### 记忆口诀（背完秒杀全场）
- MATS（4N）：最基础  
- MATS+（5N）：补 AF  
- MATS++（6N）：再补 TF → **完美！**

<img width="727" height="492" alt="image" src="https://github.com/user-attachments/assets/ef11b193-d508-4e1f-98d6-ceaf5da23a30" />

---
<img width="742" height="555" alt="image" src="https://github.com/user-attachments/assets/d0f4d19e-ed40-4666-aeed-ffc7a3259af0" />

### March X —— 神秘的“未发表神算法”

**正式记法**  
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0) }**

| March Element | 操作序列             | 地址方向 | 操作次数 |
|---------------|----------------------|----------|----------|
| ①             | w0                   | 任意     | N        |
| ②             | r0, w1               | 任意     | 2N       |
| ③             | r1, w0               | 任意     | 2N       |
| ④             | r0                   | 任意     | N        |
| **总复杂度**  |                      |          | **10N**  |

#### March X vs MATS++：只多了一个 ⇕(r0)，却多抓了一整类 CF！

| 算法     | SAF | AF | TF | **CF₍in₎（反转耦合）** | 其他 CF | 复杂度 |
|----------|-----|----|----|------------------------|---------|--------|
| MATS++   | D   | D  | D  | -                      | -       | 6N     |
| **March X** | **D**   | **D**  | **D**  | **D**                  | 部分    | **10N**|

**核心神技**：最后一个 ⇕(r0)  
→ 让所有 cell 再被读一次 0  
→ 完美激活 + 检测 **CF₍in₎ <↑; ↓>** 和 **<↓; ↑>** 这两种最常见的反转耦合故障！

#### 经典 CF₍in₎ 检测例子（课本原图解析）

**假设 A₁（Aggressor）↑ 触发 A₃（Victim）↓**  
March X 最后一步 ⇕(r0) 时：  
- A₁ 已经被写回 0（第三步 w0）  
- 读 A₃ 期望是 0，但因为之前 A₁ 的上升沿把 A₃ 翻转了 → 读出来是 1 → **检测到！**

**金句总结（考试/面试/汇报三连击）**
1. “MATS++ 6N 已经很强，但对最阴险的 CF₍in₎ 完全没辙；March X 只多加一个 ⇕(r0)，10N 就把反转耦合也干掉！”  
2. “March X 之所以没发表，就是因为太强了——工业界偷偷用，不想让对手知道！”  
3. “量产高端 DRAM/SRAM，基本都偷偷跑 March X，6N 只是宣传，10N 才是真王牌！”

#### 终极记忆口诀
- MATS+（5N）：补 AF  
- MATS++（6N）：补 TF  

---
<img width="758" height="551" alt="image" src="https://github.com/user-attachments/assets/9143ca7a-d43b-4501-971d-8d0947a43187" />

### March X（续）—— 6N 就能干掉全部 CF₍in₎ 的神级优化版！

**最新版 March X（工业界真·王牌）**  
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0) }**  
→ 复杂度只有 **6N**

| 算法       | SAF | AF | TF | **CF₍in₎**（全部4种） | 其他 CF | 复杂度 |
|------------|-----|----|----|------------------------|---------|--------|
| MATS++     | D   | D  | D  | -                      | -       | 6N     |
| **March X (6N)** | **D**   | **D**  | **D**  | **D**（全部四种！）    | 部分    | **6N** |

#### 为什么最后一个 ⇕(r0) 就能抓住全部四种 CF₍in₎？

| CF₍in₎ 类型         | 触发条件         | March X 如何抓住？                                                                 |
|---------------------|------------------|------------------------------------------------------------------------------------|
| <↑; ↓>              | A↑ → V↓          | 第三步 w0 把 A 写回 0 → 第四步 ⇕(r0) 读 V，V 已经被翻转 → 读出 1 ≠ 期望 0 → 抓住！ |
| <↑; ↑>              | A↑ → V↑          | 同上，V 被翻转成 1 → 读出 1 ≠ 期望 0 → 抓住！                                      |
| <↓; ↓>              | A↓ → V↓          | 第二步 w1 把 A 写 1 → 第三步 w0 触发 A↓ → 第四步读 V 发现被翻转 → 抓住！           |
| <↓; ↑>              | A↓ → V↑          | 同上，V 被翻转成 1 → 读出 1 ≠ 期望 0 → 抓住！                                      |

**结论**：只要最后加一个 ⇕(r0)，不管 A 是 ↑ 还是 ↓，V 被翻成什么，统统在最后一次读 0 时暴露！

#### 终极金句（考试/面试/汇报三连杀）

1. “MATS++ 6N 只能抓 SAF/AF/TF，CF₍in₎ 完全没戏；March X 同样 6N，只多一个 r0，就把最阴险的全部四种反转耦合故障一网打尽！”  
2. “工业界量产高端内存，宣传写 MATS++，实际偷偷跑 March X —— 6N 完美覆盖 SAF + AF + TF + CF₍in₎！”  
3. “记住：March X 的灵魂就是最后那个 ⇕(r0) —— 一读定生死！”

#### 进化口诀（背完直接上天）
- MATS（4N）：最基础  
- MATS+（5N）：补全 AF  
- MATS++（6N）：补全 TF  
- **March X（6N）：再补全 CF₍in₎ → 工业真王牌！**

---
<img width="727" height="502" alt="image" src="https://github.com/user-attachments/assets/a12b2977-9e6a-412e-91ae-af29cc4bebbe" />

### March C  —— 工业界真正的“终极王者”

**正式记法**
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0) }**

→ 其实就是：**一个 March X（升序/降序任意） + 一个反向的 March X**  
→ 也可以理解为：**MATS++ + March X 合并版**

| March Element | 操作序列             | 地址方向 | 操作次数 |
|---------------|----------------------|----------|----------|
| ①             | w0                   | ⇕        | N        |
| ②             | r0,w1                | ⇕        | 2N       |
| ③             | r1,w0                | ⇕        | 2N       |
| ④             | r0                   | ⇕        | N        |
| ⑤             | r0,w1                | ⇕（反方向）| 2N       |
| ⑥             | r1,w0                | ⇕（反方向）| 2N       |
| ⑦             | r0                   | ⇕（反方向）| N        |
| **总复杂度**  |                      |          | **10N**  |

#### 终极覆盖能力

| 故障类型       | March X (6N) | **March C (10N)** |
|----------------|--------------|-------------------|
| SAF            | D            | D                 |
| AF（全部）     | D            | D                 |
| TF（全部）     | D            | D                 |
| CF₍in₎（全部4种）| D            | D                 |
| **CF₍id₎（全部8种）** | 部分         | **D**（全覆盖！） |

**最强之处**：能 100% 检测全部 8 种 CF₍id₎（恒等耦合）—— 包括 A₁→A₃ 和 A₃→A₁ 两种方向！

#### 金句总结

1. “March C = 正向 March X + 反向 March X，10N 一次解决所有经典故障，连最阴险的 8 种 CF₍id₎ 都逃不掉！”  
2. “工业界量产高端 SRAM/DRAM，宣传写 MATS++/March X，实际 ATE 程序里偷偷跑 March C —— 10N 是真正的底牌！”  
3. “记住：March C 是经典 March 算法的终点，再往后都是 12N~18N 的 March RAW、March SR 等现代怪物了。”

#### 终极进化口诀（背完直接上天）

| 算法      | 复杂度 | 能干掉什么                         |
|-----------|--------|------------------------------------|
| MATS      | 4N     | 基本 SAF                           |
| MATS+     | 5N     | + 全部 AF                          |
| MATS++    | 6N     | + 全部 TF                          |
| March X   | 6N     | + 全部 CF₍in₎                      |
| **March C**   | **10N**    | **+ 全部 CF₍id₎ → 经典终极王者！** |

<img width="717" height="527" alt="image" src="https://github.com/user-attachments/assets/09c969c4-c4d9-441f-b0ac-955fa2159db3" />

<img width="737" height="561" alt="image" src="https://github.com/user-attachments/assets/8f4b3bf8-98e7-4f40-88f0-32c5a52315b6" />

### March C⁻  —— 真正的工业终极王牌（Goor 1991）

**正式记法**  
**{ ⇕(w0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0,w1); ⇕(r1,w0); ⇕(r0) }**

→ 就是把原始 March C 的**冗余操作全部干掉**，复杂度 **10N**  
→ **最短的能 100% 覆盖 SAF + AF + TF + 全部 CF 的经典 March 算法！**

| March Element | 操作序列             | 地址方向 | 操作次数 |
|---------------|----------------------|----------|----------|
| ①             | w0                   | 任意     | N        |
| ②             | r0,w1                | 任意     | 2N       |
| ③             | r1,w0                | 任意     | 2N       |
| ④             | r0,w1                | 任意     | 2N       |
| ⑤             | r1,w0                | 任意     | 2N       |
| ⑥             | r0                   | 任意     | N        |
| **总复杂度**  |                      |          | **10N**  |

#### 终极对比表（工业界公认最优经典方案）

| 算法       | SAF | AF | TF | **全部 CF**（包括8种CF₍id₎） | 复杂度 |
|------------|-----|----|----|-------------------------------|--------|
| March C    | D   | D  | D  | D                             | 11N    |
| **March C⁻** | **D**   | **D**  | **D**  | **D**                         | **10N**|

→ **10N 是经典 March 算法能覆盖全部四大类故障的理论下限！**  
→ 再往下就是现代 12N~18N 的 March RAW、March SR 了（针对更新的故障模型）

#### 金句总结

1. “March C⁻ 是人类智慧的巅峰——只用 10N 就完美覆盖 SAF + AF + TF + 全部 CF，连 8 种 CF₍id₎ 都不放过！”  
2. “工业界量产最顶级的 SRAM/eDRAM/NAND Controller，ATE 程序里 99% 都在偷偷跑 March C⁻ —— 10N 是性价比之神！”  
3. “记住：March C⁻ 就是把 March C 的冗余 r0 全删掉，还一个都没漏—— 10N 完美收官！”

#### 经典进化终极口诀

| 算法       | 复杂度 | 里程碑意义                         |
|------------|--------|------------------------------------|
| MATS+      | 5N     | 第一个 100% 覆盖 AF                |
| MATS++     | 6N     | 第一个 100% 覆盖 TF                |
| March X    | 6N     | 第一个 100% 覆盖 CF₍in₎            |
| March C    | 11N    | 第一个 100% 覆盖全部 CF            |
| **March C⁻** | **10N**| **最短 + 100% 覆盖全部四大故障 → 工业终极王牌！**


---

<img width="732" height="552" alt="image" src="https://github.com/user-attachments/assets/ab3a8aa0-64d2-4ebf-949b-eb272da4abd0" />

### 终极总结 —— 所有经典内存测试算法一页看穿

| 算法            | SAF | AF（地址） | TF（翻转） | CF（耦合）         | 复杂度          | 工业地位 / 金句                                      |
|-----------------|-----|------------|------------|--------------------|-----------------|------------------------------------------------------|
| MSCAN           | D   | -          | 50%        | -                  | 4N              | “最快，但最水”                                       |
| Checkerboard    | D   | -          | 50%        | Bridging           | 4N              | “能抓线短路，比 MSCAN 强一点”                       |
| GALPAT          | D   | D          | D          | D                  | 4N²             | “覆盖最广，但量产用不起”                             |
| Butterfly       | D   | -          | D          | 部分（2ⁿ距离）     | ~10N log N      | “大容量折中神器”                                     |
| MATS            | D   | 50%        | 50%        | -                  | 4N              | “最早的 March，太弱”                                 |
| MATS+           | D   | D          | 50%        | -                  | 5N              | “第一个 100% 抓 AF”                                  |
| MATS++          | D   | D          | D          | -                  | 6N              | “第一个 100% 抓 TF”                                  |
| March X         | D   | D          | D          | CF₍in₎（全部4种）  | 6N              | “6N 干掉反转耦合，工业偷偷用”                       |
| March C         | D   | D          | D          | D（全部 CF）       | 11N             | “经典全覆盖，但有冗余”                               |
| **March C⁻**    | **D**   | **D**      | **D**      | **D（全部 CF）**   | **10N**         | **工业终极王牌！最短 + 四大故障全覆盖**             |

**红色大字结论**  
**March Tests Very Useful in Practice**  
→ 线性时间（4N~10N）  
→ 覆盖率极高（最高 10N 覆盖全部经典故障）  
→ **March C⁻ (10N) 是工业界实际最广泛使用的终极方案**  
→ 宣传写 MATS++/March X，ATE 程序里偷偷跑 March C⁻ —— 10N 完美平衡速度与覆盖！

**终极口诀**  
“MATS+ 补地址，MATS++ 补翻转，March X 补反转，March C⁻ 10N 全吃—— 经典内存测试，至此终结！”

<img width="716" height="481" alt="image" src="https://github.com/user-attachments/assets/dbf5a8cb-6e90-4c04-a150-72022dbe1f81" />

### FFT（课堂金句 + 工业残酷现实）—— 线性算法也跑不起！

**问题：就算用最好的线性 March C⁻（10N），16GB DRAM 也要跑 28 分钟，太长了！怎么降？**

| 容量      | N        | 10N（March C⁻） | N log N | N¹·⁵     | N²（GALPAT） |
|-----------|----------|-----------------|---------|----------|--------------|
| 1M        | 0.01s    | 0.1s            | 0.2s    | 11s      | 3h           |
| 16M       | 0.16s    | 1.6s            | 3.9s    | 11mn     | 33d          |
| 256M      | 2.62s    | 26s             | 1.23mn  | 12h      | 23y          |
| 1G        | 10.5s    | 1.8mn           | 5.3mn   | 4d       | 366y         |
| 4G        | 42s      | 7mn             | 22.4mn  | 32d      | 59 世纪      |
| **16G**   | **2.8mn**| **28mn**        | 1.6h    | 261d     | 936 世纪     |

**结论：容量 > 4GB 以后，哪怕最好的 10N 线性算法也完全跑不起！**

#### 工业界真实解法（三板斧）

| 方法                 | 降到多少       | 原理 / 代价                                   |
|----------------------|----------------|-----------------------------------------------|
| 1. **Multi-Port / Parallel Test** | 8× ~ 64× 更快  | 一根针测 1 die → 一根针同时测 8/16/32 die     |
| 2. **BIT Mapping / Reduce Address** | 再降 4~16×     | 只测代表性地址（棋盘格、行/列边界、对角线）   |
| 3. **BIST（内建自测试）+ 高频 ATE** | 再降 10~50×    | 芯片自己测，ATE 只收 Pass/Fail，频率拉到 2~4GHz |

**真实产线数据（16GB LPDDR5 例子）**  
原始 10N March C⁻ → 28 分钟  
↓  
64-Port 并行 + 地址压缩 8× + BIST 2GHz → **实际测试时间 ≈ 3~6 秒**！

#### 金句总结

1. “10N 再线性，16GB 也要半小时，量产根本跑不起！”  
2. “工业界真正靠三招活下去：并行针数拉满 + 地址聪明跳 + BIST 自己跑！”  
3. “ATE 程序里写 10N 只是面子，真正跑的是 3 秒 64-Port 压缩版 —— 良率和产能两手抓！”

