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
