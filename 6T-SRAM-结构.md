
<img width="1248" height="722" alt="image" src="https://github.com/user-attachments/assets/1aab38ff-5810-4c88-9726-77afe908611c" />

<html>
<body>
<!--StartFragment--><html><head></head><body><p>这张图就是<strong>标准6T SRAM cell 的工作原理总览</strong>，我帮你把它从“电路 → 行为 → 失效机理（结合你现在GPU问题）”三层讲清楚👇</p><hr><h1>一、6T SRAM 结构本质（先抓核心）</h1><p>一个6T cell = <strong>2个反相器 + 2个访问管</strong></p><p>👉 组成：</p><ul><li><p><strong>PU（Pull-Up）</strong>：两个PMOS（上拉）</p></li><li><p><strong>PD（Pull-Down）</strong>：两个NMOS（下拉）</p></li><li><p><strong>PG（Pass Gate）</strong>：两个NMOS（访问管）</p></li></ul><p>👉 核心结构：</p><ul><li><p>两个反相器 <strong>交叉耦合（cross-coupled）</strong></p></li><li><p>形成一个<strong>双稳态（bistable）锁存器</strong></p></li></ul><p>👉 存储本质：</p><ul><li><p>Q = 1，Qb = 0<br>或</p></li><li><p>Q = 0，Qb = 1</p></li></ul><p>⚠️ 本质不是“电容存储”，而是<strong>正反馈锁存</strong></p><hr><h1>二、读写过程（重点，和你问题强相关）</h1><h2>1️⃣ Read（读操作）</h2><p>步骤：</p><ol><li><p>Bit / Bit# 先 <strong>预充电（precharge）到 VDD</strong></p></li><li><p>拉高 Wordline（WL）</p></li><li><p>PG 打开 → cell连接到 bitline</p></li><li><p><strong>其中一边会被轻微拉低</strong></p></li><li><p>Sense Amp 放大差分</p></li></ol><p>👉 关键点：</p><p>❗ Read 是“扰动操作”（destructive tendency）</p><p>因为：</p><ul><li><p>bitline = VDD</p></li><li><p>cell 内部节点可能是 0<br>→ 会被<strong>反向拉高</strong></p></li></ul><p>👉 所以设计必须满足：</p><pre><code>PD（下拉） &gt; PG（访问管） &gt; PU（上拉）
</code></pre><p>否则：<br>👉 <strong>read disturb → bit flip</strong></p><hr><h2>2️⃣ Write（写操作）</h2><p>步骤：</p><ol><li><p>外部驱动 Bit / Bit#（一个高一个低）</p></li><li><p>拉高 Wordline</p></li><li><p>强制覆盖 cell 内部状态</p></li></ol><p>👉 关键点：</p><ul><li><p>写入是“强驱动”</p></li><li><p>必须满足：</p></li></ul><pre><code>PG（访问管） + 外部driver &gt; PU（上拉）
</code></pre><p>否则：<br>👉 写不进去（write fail）</p><hr><h1>
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>好，这一块你可以再“往物理层扎一层”，把 **read disturb（读扰动）**讲到设计/FA都没法反驳的程度。我给你按 <strong>电路 → 动态过程 → 失效条件 → 你这个case映射</strong> 四层讲清楚👇</p><hr><h1>一、6T SRAM 的“读为什么会扰动”（本质）</h1><p>先把最核心一句话讲清楚：</p><p>👉 <strong>读操作不是无侵入的，它本质是在“轻微地试图改写cell”，只是设计上保证改不动</strong></p><hr><h2>结构回顾（关键节点）</h2><p><img src="https://images.openai.com/static-rsc-4/0iUR44mz4PVU9patsJUn9gxRPBT6Ztr4MdmAIaMPrgmmmX3xUdre7EQ5kMr70hTFVAcmiWtKNbCJw0wRBPOh6HVRFIbzPAShtkmqXPTZIZgeoaTz41zDsw7pujdZ7fh8UeUJaMh11Yl3TxkMYjsLXmNAtYp8LW-tc9Zygx9nPqS3j_sPlCJuwuNO4mhcuZE6?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/OVNIWuF0cV9QcxDilUN-DtHV0mnlWYAW9WkS-H_yg2ApDpOVuO9di25OT83XfAaKCXBYvB5mkiVMwHAurPlIlt-g6FencQ_1zkr9jeDSyYAudOay2lfG8ANTMuzjvmNcDNQiTQB49P05z-0FtwZBJed15R6OS4hSQSOZNjwsJX_kBM3vlWhMflr9D5yvqDos?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/vAbZ80Ot3LC_X5LELFn_kmgl-iZnUnk2gIRUdZdLNP4KMXRnOcNv6MJX9ytrmOsdUVFQzfFkZk5SAEMqpISmeMAPBwt-NnsGwAn4xolaViKkZ1iuzb23QCYWAQYn9K4rIRSHWGKIVrEkHLz5t4sIs-ipa0XjwWNwSZuhHRlGjvx5VfqE_1RQBmyd-g7cOoPx?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/3JCa7MSK6BWilHau7Lry8pSqu_7QjmVZoMaMqtSaU9tNcpSSGMWYNX4o8P5jTCDv7ian7bOOtsuxLtIZZ_srnAQ6K_6j7PonJCHKvm8mMslffee14JS8f0SiwlX4igljFBTpWOXg0HudZjUYrbUnZWj8LnL-Cp0krbfVqGI-LQrxbmBSgDs_TtQJ_nJwNdDy?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/DNhibW2Nbr_3k-LYlBGlhOkqVf53buhZu1ydhXWJaG9TZ5U0dZHyChHtkRZy-ghOlW7a1cWO2IhjHc8GTFNe0y8avf0ynnSq7Rl7ffafTVMyaRMrxZmyW38zr03kk3ysKxVM6Ot-43_t6tF0qf1vtGOpSJ17MWrlDUw-RYqqfU6ckrCtpSmJW_iE2g3GCkX2?purpose=fullsize" alt="Image"></p><p>关键节点：</p><ul><li><p>Q / Qb：存储节点</p></li><li><p>BL / BLB：bitline</p></li><li><p>WL：wordline</p></li><li><p>PG：access transistor</p></li></ul><hr><h1>二、Read 动态过程（逐拍拆解）</h1><p>假设当前存的是：</p><pre><code>Q = 0
Qb = 1
</code></pre><hr><h2>Step 1：Bitline 预充</h2><pre><code>BL  = VDD
BLB = VDD
</code></pre><p>👉 关键点：</p><p><strong>bitline 比 cell 内部节点“更强”</strong></p><hr><h2>Step 2：拉高 WL（危险开始）</h2><p>PG 打开：</p><pre><code>BL (VDD) ──→ Q (0)
</code></pre><p>👉 发生什么？</p><p>Q 被往上拉：</p><pre><code>Q: 0 → ΔV（被抬高）
</code></pre><hr><h2>Step 3：内部反相器对抗</h2><ul><li><p>PD（下拉）想把 Q 拉回 0</p></li><li><p>BL 通过 PG 想把 Q 拉高</p></li></ul><p>👉 本质变成：</p><pre><code class="language-text">“谁更强”的竞争
</code></pre><hr><h1>三、Read Disturb 的物理本质</h1><h2>1️⃣ 等效电路（关键理解）</h2><p>读的时候：</p><p>👉 Q节点看到的是一个“分压结构”</p><pre><code class="language-text">VDD
 │
 PG
 │
 Q节点
 │
 PD
 │
 GND
</code></pre><p>👉 所以 Q 实际电压是：

</p><p>V_Q = V_{DD} \cdot \frac{R_{PD}}{R_{PG} + R_{PD}}</p><hr><h2>
<img width="212" height="58" alt="image" src="https://github.com/user-attachments/assets/2229ed73-9ee1-4f9c-a88e-f2e880ec99f5" />


2️⃣ 危险点</h2><p>如果：</p><pre><code class="language-text">PG 太强（或 PD 太弱）
</code></pre><p>👉 会导致：</p><pre><code>V_Q 被抬高到接近 inverter trip point
</code></pre><hr><h2>3️⃣ 一旦超过门限（灾难）</h2><p>反相器特性：</p><pre><code>Vin &gt; Vtrip → 输出翻转
</code></pre><p>👉 就会发生：</p><pre><code>Q: 0 → 1
Qb: 1 → 0
</code></pre><p>❗ <strong>bit flip（永久翻转）</strong></p><hr><h1>四、SNM（Static Noise Margin）视角（非常关键）</h1><p>
SRAM稳定性用 SNM 衡量：

</p><p>SNM = \min(V_{trip1} - V_Q,; V_{Qb} - V_{trip2})</p><hr><h2>

<img width="402" height="57" alt="image" src="https://github.com/user-attachments/assets/9828a25e-3216-4d83-8f21-82685405ef51" />


Read disturb 的本质：</h2><p>👉 <strong>读操作在“吃掉 SNM”</strong></p><pre><code>SNM_read = SNM_hold - disturb
</code></pre><hr><h2>如果：</h2><pre><code>disturb &gt; SNM
</code></pre><p>👉 必然翻转</p><hr><h1>五、为什么 Early-Z 特别容易触发（你case核心）</h1><p>你不是普通SRAM访问，而是：</p><h3>Early-Z 特点：</h3>
行为 | 对SRAM影响
-- | --
高频连续 read | SNM持续被压
conditional write | 不一定恢复
bitline频繁翻转 | coupling增强
多lane并发 | IR drop局部下降
stencil+depth混合 | access pattern复杂

<hr><p>👉 关键变化：</p><pre><code>单次read disturb → 不致命
连续read disturb → 累积效应
</code></pre><hr><h1>六、三种典型 Read Disturb Fail 形态</h1><h2>① Hard flip（直接翻）</h2><ul><li><p>单次read就翻</p></li><li><p>很rare（除非严重弱cell）</p></li></ul><hr><h2>② Accumulative disturb（你这个更像）</h2><pre><code>read1 → Q抬高一点
read2 → 再抬一点
read3 → 越来越接近Vtrip
→ 最终翻转
</code></pre><p>👉 特点：</p><p>✔ pattern稳定<br>✔ workload相关<br>✔ Early-Z触发</p><hr><h2>③ Read upset + 写回错误</h2><pre><code>read错误 → 被写回 → 固化错误
</code></pre><p>👉 形成：</p><p>✔ 固定grid pattern<br>✔ deterministic artifact</p><hr><h1>九、结合 aging（非常关键补充）</h1><p>弱cell通常来源：</p><h3>1️⃣ BTI（Vth上升）</h3><ul><li><p>PMOS变弱 → write困难</p></li><li><p>NMOS变弱 → read稳定性下降</p></li></ul><hr><h3>2️⃣ mismatch（工艺）</h3><ul><li><p>PG 偏强 / PD 偏弱</p></li></ul><hr><h3>3️⃣ 局部 IR drop</h3><ul><li><p>只影响某个cluster</p></li></ul><hr><h1>

---
好，这一段你问到了**真正“底层物理”的点**。我不走泛泛描述，直接把 **BTI / mismatch 为什么会让 cell 变弱** 从“器件→电流→SRAM稳定性”一层层拆开讲。

---

# 一、先把“强/弱”定义清楚（关键基础）

在 6T SRAM 里，所谓“强弱”本质是：

```text
谁的驱动电流（Ids）更大
```

MOS 管电流近似：

I_{ds} \propto \mu \cdot (V_{gs}-V_{th})^2

👉 结论：

* **Vth ↑ → 电流 ↓ → 器件变弱**
* μ（迁移率）↓ → 也会变弱

---

# 二、BTI：为什么会让 cell 变弱

## 1️⃣ BTI 是什么（不讲玄学，讲物理）

BTI（Bias Temperature Instability）本质：

👉 **长时间偏置 + 高温 → 在氧化层产生陷阱（trap）**

导致：

```text
有效沟道变差 → Vth 上升
```

---

## 2️⃣ PMOS / NMOS 分别发生什么

### PMOS（PBTI / NBTI）

当 gate 长期为 0（PMOS导通）：

* Si-H 键断裂
* 形成界面陷阱

👉 结果：

```text
Vth ↑ → PMOS 变弱
```

---

### NMOS（NBTI / PBTI）

类似过程（工艺相关）：

👉 结果：

```text
Vth ↑ → NMOS 变弱
```

---

# 三、BTI 对 SRAM 的影响（核心）

SRAM稳定性依赖三个“力量对比”：

```text
PD（下拉） vs PG（访问） vs PU（上拉）
```

---

## 1️⃣ 写入能力（Write ability）

写 0 的时候：

```text
外部 + PG  → 拉低节点
vs
PU（PMOS） → 想保持 1
```

👉 条件：

```text
写成功 ⇔ PG + driver > PU
```

---

### 如果 PMOS（PU）变弱（Vth ↑）：

👉 直觉：

“上拉弱了 → 写更容易”

✔ 这是真的，但问题在下面👇

---

## 2️⃣ Read 稳定性（关键）

读的时候：

```text
BL (VDD) → 通过 PG → 抬高 Q
PD 要把 Q 拉回 0
```

👉 条件：

```text
稳定 ⇔ PD > PG
```

---

### 如果 NMOS（PD）变弱：

👉 发生：

```text
PD 拉不住 → Q 被 BL 拉高
```

→ **read disturb**

---

## 3️⃣ SNM（最关键总结）

SRAM稳定性 = 两个反相器的“抗扰动能力”

BTI 造成：

```text
Vth 上升 → inverter 变“钝”
→ trip point 偏移
→ SNM 下降
```

---

👉 用一句话总结：

**BTI 会同时削弱“保持能力”和“抗扰动能力”，导致 read disturb 更容易发生**

---

# 四、Mismatch（工艺失配）到底在干嘛

这是你第二个关键问题。

---

## 1️⃣ mismatch 的来源（本质）

工艺随机性：

* 掺杂波动（RDF）
* 线宽波动（L variation）
* 应力/应变差异

👉 导致：

```text
同样的晶体管 → Vth 不一样
```

---

## 2️⃣ SRAM 是最怕 mismatch 的结构

因为：

```text
它靠“对称性”稳定
```

---

### 理想情况：

```text
左 inverter == 右 inverter
PG 左右对称
```

---

### 实际情况：

```text
Vth 左 ≠ Vth 右
```

→ 产生“偏置”

---

# 五、PG 偏强 / PD 偏弱 的真正含义

你问的这句，我帮你翻译成“物理语言”：

---

## 1️⃣ PG 偏强（access transistor stronger）

意味着：

```text
PG 电流大（Vth低 / W大）
```

---

### 在 read 时：

```text
BL → Q 的拉升更强
```

👉 等价：

```text
扰动更大
```

---

## 2️⃣ PD 偏弱（pull-down weaker）

意味着：

```text
PD 电流小（Vth高 / μ低）
```

---

### 在 read 时：

```text
拉不住 Q
```

---

## 3️⃣ 两者叠加（最危险）

👉 变成：

```text
PG 强 + PD 弱
```

→ Q 被拉高：

V_Q \uparrow \to V_{trip} \Rightarrow flip

---

# 六、为什么这是“局部问题”（你case关键）

mismatch 是：

```text
随机分布
```

👉 所以：

* 只影响某些 cell
* 只在某个 cluster 出现

---

👉 表现：

✔ cluster0 only
✔ grid pattern
✔ 固定位置

---

# 七、BTI + mismatch 的叠加效应（真正杀手）

这是最关键的 insight：

---

## 初始（出厂）

* 有轻微 mismatch
* 但还能工作（margin够）

---

## 使用一段时间后

BTI：

```text
弱的更弱（Vth继续上升）
强的变化较小
```

👉 mismatch 被放大

---

## 最终：

```text
原本 marginal cell → fail cell
```



---

# 八、用一个直觉类比（帮助你讲给别人听）

把 cell 想成“拔河”：

* PD 在往下拉
* PG 在往上拉

---

### 正常：

👉 PD 赢 → 稳

---

### mismatch：

👉 PD 有点弱

---

### BTI 后：

👉 PD 更弱

---

### Early-Z 高频读：

👉 PG 一直在拉

---

👉 最终：

❗ “被拉翻”（bit flip）

---

# 九、一句话总结（给你汇报用）

**Process mismatch introduces asymmetry between pull-down and access transistors, while BTI-induced Vth degradation further weakens critical devices (especially pull-down NMOS), reducing read stability margin. Under repeated read stress, the internal node is more easily disturbed beyond the inverter trip point, resulting in bit flips.**

---

# 十、帮你压结论（非常关键）

👉 你可以这样说：

**The failure is consistent with marginal SRAM bitcells where process mismatch (PG/PD strength imbalance) combined with BTI-induced Vth shift reduces read stability margin, making them susceptible to read disturb under Early-Z access patterns.**

---

如果你想再往上一个level，我可以帮你补：

👉 **butterfly曲线（SNM）+ read disturb轨迹图（FA报告级）**
👉 或者直接帮你做一页“BTI如何把good cell变成fail cell”的图

这个在review会上杀伤力很强。
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>好，这一页我帮你做成<strong>FA报告级别可以直接用的“图 + 结论”版本</strong>，核心是把<br>👉 <em>“BTI + mismatch → SNM下降 → read disturb → bit flip”</em><br>用<strong>一张图讲清楚</strong>。</p><hr><h1>📊 SRAM Stability Degradation Mechanism（PPT页）</h1><h2>1️⃣ Butterfly Curve（SNM示意）</h2><p><img src="https://images.openai.com/static-rsc-4/0yb4Y8FCvF-eCGc-1o0wbtVlnYfQaiyqOQYoJtJX0HQLvOOJbMpViJkVY5ziKwZ7hJ3HIx8m99MMmlMHEwwiOn-JIWU8WAG2imIQZH-Bm9aDSgeit5osf2JvHs7OwSEL_jbSLVPsVEUtULMP7ijnAS5zm_8O7R77lDJgs9pM9vsR2BwVPsbVuFxD-isXJDO0?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/M-dS_8IPlgIBcwOrY1krHtd5EqCHqlKu2h-nWEKU_v0mfXRZySHK2EBzI6df9N9Wti4LHthpT79xA6qiIwa5DbJfXfeLj-8Z9HPfWUtOBA-nZvki58wQpAklBenneJlY81GJ0ha2I6actL36e8bLIKUDkwm-MjvQYSZreYT21Cu52rOSnMO8gomyqTB9LAkR?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/-Or3Nhs5AwXBuTabNOIr2rYW2SFBlSmaHjcldvMwntCdzv15QTmDzJO_YIBkFfUW3kwlWmmZ-ZkGieWGpSiZpEy8nVLSr3ZcgUrVoY41Gs8dS9R-mImqE_P3t_n9KmpHQFjtDBLpUe0oprnKbwBL-_CRPaL9J-WL1vjwY75ZuW9EMIF7wCgpfzl2gNd81uHR?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/Vy6kalsKTQM2GtFua8rD6becPdlfSt9JjYCfl7pWZ6z-W6F7jwLLdk-AraYiex_g4gWq8o16-1XFPtD7KrRTVROHMVe7YxAIzEBuHQ-WF4_cjgpfq3mHd4aXUQaWcK7sxdeeSjDI7Gr4eBPt_vLskKytkerXXZNdz1o_dV3YwiNc3lqXeGfgbcIRQNxEVbeE?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/Jj-7Tv2QUOMzqae6ETmU8wl81mYPcjbUJ-mvpjCSGhVLeFRh74I6PbzZbt9BFXN57lNI9mSoFs3hyuxhIbdrhjn9tbBwDmFWv41LUDRfohuOy_nFdBciZ70_pJuR3IZiXeL_UM9gP1JZUMFfH0PTcI-vbkRRvwaSW2MnZu9uj7wFaAPYWth1kWykktOWepU5?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/S3kUALbqQ7FXG5v9qvCfXpsCZ-iK9haUMkLcqgC6LfcC8fvF2TNfecQysSkfzdArKPMEjRrVEUu1ST_B1QPMUTS7tOkkQQXM2hmV_EA5hU7oybecZ7QS-73kXHndSj79nE-RM2GgLp9ulAa66CxAsVOjAWZribwmWbfsF2NL-hpzDT2iAYvp5RhmQsbKyJ4v?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/JtkWQjax_tc0dYJIMeIXfGO9GcPRR5cY6rOXkqicTv-TaS9rAMOmg9ol7lxaKwp2Bthx6cZHbKbF-6BguBRMaLrRvgnjmTdQ8mCi9V2CDgDD_nGGb2Qb63iyR9Y1aPFG-PUK5C9u8zMGTO2Wb4DxdfpJ8sqXie1FYXMcyVkXb1V531cuWbG-aL9F_gS4tB80?purpose=fullsize" alt="Image"></p><h3>图怎么讲（重点话术）</h3><ul><li><p>两条曲线 = 两个交叉反相器 VTC</p></li><li><p>中间最大内切正方形 = <strong>SNM（稳定裕量）</strong></p></li></ul><hr><h3>正常情况（Fresh silicon）</h3><pre><code class="language-text">曲线对称
SNM 大
→ cell 稳定
</code></pre><hr><h3>BTI + mismatch 后</h3><pre><code class="language-text">曲线偏移（asymmetry）
SNM 缩小
→ 抗扰动能力下降
</code></pre><hr><p>👉 一句话总结：</p><p><strong>SNM shrinking is the direct indicator of SRAM stability degradation</strong></p><hr><h2>2️⃣ Read Disturb 动态路径（核心图）</h2><p>建议你画一个简图（我帮你写结构，PPT可直接照画）</p><pre><code class="language-text">Before Read:
Q = 0

Read Operation:
BL = VDD
WL ↑

Disturb:
BL → Q (through PG)

Q: 0 → ΔV → approaching Vtrip

If:
V_Q &gt; Vtrip → flip
</code></pre><hr><p>👉 可以配一句公式（简单但有杀伤力）：</p><p>V_Q^{read} = V_{DD} \cdot \frac{R_{PD}}{R_{PG}+R_{PD}}</p><hr><h3>解释一句就够：</h3><ul><li><p>PG 越强 / PD 越弱<br>→ Q 被抬得越高<br>→ 越容易 crossing trip point</p></li></ul><hr><h2>3️⃣ Aging 演化路径（这张图很关键）</h2><p>做一个三阶段流程（建议画箭头）：</p><hr><h3>Stage 1：Fresh</h3><pre><code class="language-text">PD ≈ PG
SNM 充足
→ PASS
</code></pre><hr><h3>Stage 2：Mismatch（出厂就有）</h3><pre><code class="language-text">PD 稍弱 / PG 稍强
SNM 边界
→ marginal cell
</code></pre><hr><h3>Stage 3：BTI after field usage</h3><pre><code class="language-text">PD Vth ↑ → 更弱
SNM ↓↓↓
→ read disturb fail
</code></pre><hr><p>👉 这句话非常关键（建议加粗）：</p><p><strong>Aging amplifies initial mismatch, converting marginal cells into failing cells</strong></p><hr><h2>

---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>这个点你已经抓到“根因级别”了：
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>这个问题本质是：<strong>把 Early-Z + Z-cache（SRAM）这条“读优先 + 高频访问 + 局部反复命中”的路径变成 stress path，从而放大 read disturb / weak cell / retention edge case，并且让 failure 可定位（not just crash）</strong>。</p><p>我帮你拆成三层：<strong>怎么打满 → 怎么放大问题 → 怎么可定位</strong>。</p><hr><h1>1️⃣ 先理解：Early-Z + Z-cache 为什么容易“藏问题”</h1><p>在 tile-based GPU（比如 Mali / TBDR 架构）里，这条链路大致是：</p><blockquote><p>Fragment shader 前<br>→ Early-Z test<br>→ Z-cache（tile-local SRAM）<br>→ depth read-modify-write</p></blockquote><p>关键特征：</p><ul><li><p><strong>读密集（read-heavy）</strong></p></li><li><p><strong>写-读混合（RMW）</strong></p></li><li><p><strong>同一 cache line 高频反复访问</strong></p></li><li><p><strong>tile 内局部热点极集中</strong></p></li><li><p><strong>strong temporal locality + spatial hotspot</strong></p></li></ul><p>👉 这正是 SRAM：</p><ul><li><p>read disturb</p></li><li><p>weak cell</p></li><li><p>Vmin edge</p></li><li><p>retention marginal cell</p></li></ul><p>最容易被“打出来”的场景。</p><hr><h1>2️⃣ 怎么“打满”这条路径（stress pattern design）</h1><p>核心目标只有一个：</p><blockquote><p><strong>让 Z-cache 进入 “极高 read repetition + minimal eviction + high conflict pressure” 状态</strong></p></blockquote><hr><h2>2.1 强制 Early-Z 最大化命中</h2><p>你需要：</p><ul><li><p><strong>开启 Early-Z（禁止 late-z fallback）</strong></p></li><li><p>shader 尽量：</p><ul><li><p>不 kill fragment</p></li><li><p>不改变 depth write pattern</p></li></ul></li><li><p>保证：</p><ul><li><p>overdraw = 1（或极低）</p></li><li><p>depth test = ALWAYS / LESS</p></li></ul></li></ul><p>👉 目标：</p><blockquote><p>所有 fragment 都必须走 Z-cache read</p></blockquote><hr><h2>2.2 构造“Z-buffer 热点震荡”</h2><p>关键不是覆盖全屏，而是：</p><h3>✔ 高频 ping-pong depth pattern</h3><p>例如：</p><ul><li><p>checkerboard tile depth</p></li><li><p>alternating near/far values</p></li><li><p>small block oscillation</p></li></ul><p>👉 目的：</p><ul><li><p>同一 SRAM wordline 被反复 read / update</p></li><li><p>形成 <strong>read disturb accumulation</strong></p></li></ul><hr><h2>2.3 tile size 对齐 + conflict amplification</h2><p>在 TBDR / Mali 类 GPU：</p><ul><li><p>tile 通常 16x16 / 32x32</p></li></ul><p>你要做：</p><h3>✔ align primitive to tile boundary</h3><p>然后：</p><ul><li><p>在 tile 内制造：</p><ul><li><p>hotspot depth region（比如 4x4 block）</p></li><li><p>高频访问集中在少数 cache line</p></li></ul></li></ul><p>👉 结果：</p><ul><li><p>同一 SRAM row decoder / bitline 高频活动</p></li><li><p>local Vmin stress ↑</p></li></ul><hr><h2>2.4 强制 Z-cache hit rate = 100%</h2><p>避免“缓存不命中掩盖问题”：</p><ul><li><p>禁止 framebuffer flush</p></li><li><p>禁止 MSAA cache bypass</p></li><li><p>禁止 partial resolve</p></li><li><p>tile 内 full residency</p></li></ul><hr><h2>2.5 加压模式（让 SRAM 更接近极限）</h2><p>叠加这些条件：</p><ul><li><p>DVFS 降 Vcore（重点！）</p></li><li><p>高温（85–105°C）</p></li><li><p>max GPU frequency</p></li><li><p>long loop render（&gt;30 min）</p></li></ul><hr><h1>3️⃣ 如何“放大 read-disturb / weak cell”</h1><p>你真正要抓的是：</p><blockquote><p>SRAM read disturb ≠ crash immediately，而是：<br>marginal bit flip / timing violation / retry correction</p></blockquote><p>所以要设计“敏感读放大结构”：</p><hr><h2>3.1 反复读同一 Z-cache line（关键）</h2><p>pattern：</p><pre><code>draw pass A → depth read
draw pass B → same tile → same depth read
draw pass C → again same region
</code></pre><p>👉 等价于：</p><blockquote><p>SRAM bitline repeated precharge + discharge stress</p></blockquote><hr><h2>3.2 “最坏 bit pattern”</h2><p>用经典 SRAM stress pattern：</p><ul><li><p>0x00 ↔ 0xFF</p></li><li><p>checkerboard：0xAA / 0x55</p></li><li><p>walking 1 / walking 0</p></li></ul><p>在 depth buffer 中映射：</p><ul><li><p>near = 0.0</p></li><li><p>far = 1.0</p></li><li><p>alternating gradient stripes</p></li></ul><hr><h2>3.3 保留 residency（避免 refresh clean）</h2><p>关键：</p><ul><li><p>tile 不 flush</p></li><li><p>cache line 不 evict</p></li><li><p>keep alive working set</p></li></ul><hr><h1>4️⃣ 如何让问题“可定位”（最关键）</h1><p>很多 test 的失败问题是：</p><blockquote><p>crash but no root cause</p></blockquote><p>你需要加三层 observability：</p><hr><h2>4.1 tile-level logging（必须）</h2><p>记录：</p><ul><li><p>tile ID</p></li><li><p>Z-cache hit/miss ratio</p></li><li><p>early-z accept/reject count</p></li><li><p>depth compare histogram</p></li></ul><p>👉 你要能回答：</p><blockquote><p>“哪一个 tile 的 SRAM 出问题”</p></blockquote><hr><h2>4.2 error signature 分类</h2><p>如果是 weak cell / disturb：</p><p>通常表现为：</p><ul><li><p>sporadic depth fail</p></li><li><p>wrong pixel pass (false accept)</p></li><li><p>frame-dependent corruption</p></li></ul><p>👉 特征：</p>
类型 | 现象
-- | --
read disturb | intermittent pixel pop
weak cell | stable fail in same tile
retention | failure increases with time

<hr><h2>4.3 replay deterministic capture</h2><p>必须支持：</p><ul><li><p>frame capture</p></li><li><p>draw call replay</p></li><li><p>tile workload replay</p></li></ul><p>否则只能“看到死”，不能“定位死在哪里”</p><hr><h2>5️⃣ 最推荐的一套“攻击组合”（总结版）</h2><p>如果你要一套可以直接给 validation 用的 test recipe：</p><hr><h3>🔥 Early-Z stress suite</h3><ol><li><p>fullscreen render（tile-aligned）</p></li><li><p>depth-only pass（no color）</p></li><li><p>checkerboard depth flip pattern</p></li><li><p>repeated 1000 frames loop</p></li><li><p>DVFS min voltage + max freq</p></li><li><p>temperature stress (if possible)</p></li></ol><hr><h3>🔥 tile hotspot variant</h3><ul><li><p>8x8 hotspot in 32x32 tile</p></li><li><p>rest idle background</p></li><li><p>same region repeated 100% frame</p></li></ul><hr><h3>🔥 oscillation variant</h3><ul><li><p>frame N: near depth</p></li><li><p>frame N+1: far depth</p></li><li><p>frame N+2: near depth</p></li></ul><p>→ 强化 read disturb cycling</p><hr><h1>6️⃣ 一句话本质总结</h1><p>你这类问题的核心不是“画面测试”，而是：</p><blockquote><p><strong>把 Z-cache 从“cache”变成“SRAM endurance stress generator”</strong></p></blockquote><hr><p>如果你下一步想做得更工程化，我可以帮你补一版：</p><ul><li><p>✔ Mali-like tile scheduler 下的 workload mapping</p></li><li><p>✔ 哪些 register / driver flag 会 bypass Early-Z</p></li><li><p>✔ 如何从 perf counter 判断“已经打满 Z-cache”</p></li><li><p>✔ read-disturb vs timing fail 的区分方法</p></li></ul><p>直接说你想往哪一层挖就行。</p></body></html><!--EndFragment-->
</body>
</html>

---
<img width="977" height="716" alt="image" src="https://github.com/user-attachments/assets/7c4b3998-a445-42ce-b4c7-67e99eb6bee4" />
这是在讲 **SRAM/DRAM 读操作前为什么要等一段时间**，本质上是为了保证 **位线（bit-line）上的电压变化足够大，感放大器（sense amplifier）才能可靠判决**。

## 图里在说什么

### 1) 先把位线预充电并均衡
上一轮操作结束后，位线 `BL` 和 `BL#` 会被拉到同一个电平，通常接近 `VDD/2`。  
这样下一次读之前，两条位线一开始是“平衡”的。

### 2) 读的时候，存储单元只会让其中一条位线产生很小扰动
当 word line 打开后，cell 里存的电荷会和位线共享电荷，于是：

- 一条位线稍微上升
- 另一条位线稍微下降

这个差分电压一开始很小。

### 3) 需要一个“等待时间”让电压差长出来
图里的 `Δt delay` 就是这个等待时间。  
如果太早就去读，`BL` 和 `BL#` 的差别还不够大，感放大器可能：

- 判错
- 读得不稳
- 速度/噪声裕量不够

所以必须等位线电压“发展”到足够大。

---

## 图中几个关键点

### `BL Equalization & Restore Spec`
表示位线已经完成：
- **均衡**
- **恢复到预充电状态**

### `Design Margin`
这是**设计裕量**。  
意思是：从位线开始被扰动，到真正开始读之前，要留出安全余量，保证后面读操作不会出问题。

### `BL# Degradation Due to Quiet WL(s) + coupling`
意思是：即使不读的那条位线，也可能因为：
- 其他安静字线的耦合
- 寄生耦合
- 噪声

而发生电压退化，所以不能太晚读，也不能太早读。

### `SA Offset Requirement`
感放大器本身有 **失调电压（offset）**，如果位线差分电压小于这个失调，就可能读错。  
所以位线差分必须大于这个要求。

---

## 一句话理解机理

**读操作不是“立刻就能判别”的，而是要先让 cell 通过共享电荷把位线拉出一个足够大的差分电压，再由 sense amplifier 放大。**  
`Δt delay` 就是给这个差分建立留出的时间。

---

## 类比
可以把它想成：

- 两个天平本来是平的
- 你往其中一个轻轻放一点东西
- 不能立刻判断谁重
- 要等指针偏得足够明显，才可靠


