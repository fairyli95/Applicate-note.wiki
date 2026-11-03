CDM Protection Test Structure for I/O Cells in a Submicronic Technology
<img width="1000" height="201" alt="image" src="https://github.com/user-attachments/assets/948b595b-6173-4374-9361-7b0107dc75ac" />
CDM ESD current is most likely to flow through the capacitive structures of devices in ICs, such as gate oxides of MOS transistors (Figure 1b), so the gate oxide is most likely to be damaged under CDM ESD events
<img width="1167" height="487" alt="image" src="https://github.com/user-attachments/assets/8a3f0830-83db-483e-94d9-19654a9fb21b" />

<img width="652" height="470" alt="image" src="https://github.com/user-attachments/assets/d32baf03-76de-47af-9d9e-3945b59d1111" />
1. 黑点整体在白点上面
→ 同样测 CDM，ESDA 打出来的峰值电流更大（大概高 1～2A）。
2. 不是每个脚都一样高
→ 有的脚 7A，有的脚快到 10A，和脚的位置、封装寄生有关。
3. 数字都是好几安培
→ CDM 不是小电流，是 很短时间内的大电流脉冲（纳秒级），所以容易伤芯片内部。

JEDEC 和 ESDA 是两套不同的标准化组织；在芯片 CDM 静电测试上，以前各有一套方法，测出来的峰值电流、波形不完全一样。现在行业主流已合并成 **联合标准 JS-002**。

<img width="572" height="552" alt="image" src="https://github.com/user-attachments/assets/edefa626-ca2d-40ec-9fbf-72fbca6e240a" />

这张图讲的是：**CDM 放电时，跨电源域的信号线为什么会把接收端栅氧“撑破”**——不是外部直接打到栅极，而是 **大地块电容通过衬底/二极管/地总线泄放时，在小地块上形成很高的地弹电压差**。

---

### 1. 图里有什么

两个电源域：

| 符号 | 含义 |
|------|------|
| **数字大块（D）** | 面积大 → 对 CDM 场板电容 **CcdmD 大**（存的电荷多） |
| **模拟小块（A，如 PLL）** | 面积小 → **CcdmA 小** |
| **InvD / InvA** | 两端反相器，中间一根 **Signal Line** |
| **Ds** | InvD 里 NFET 的漏–衬底寄生二极管，可把信号线耦到 VssD |
| **D1、D2** | 衬底/阱接触、guard ring 一类，把两域衬底/地网络连起来 |
| **V1～V4** | 放电过程中各地/信号节点的电位 |

假设：芯片整体相对 CDM 场板带 **正电**；最严情况是 **模拟电源脚（VssA 侧）对场板放电**。

---

### 2. 放电怎么走（按时间顺序）

**① 小域先被拉到地**

- 放电点在模拟侧（VssA pad → 场板/地）
- CcdmA 很小 → **VssA、V4 很快被拉到接近 0V**
- 相当于：接收端反相器 InvA 的“地”已经先着地了

**② 大域还“撑着”高电位**

- 数字大块 CcdmD 电荷多，不能瞬间放完
- 电荷必须从数字域 **绕道** 泄到已经接地的模拟域，再进场板

**③ 泄放路径（图中红箭头）**

```text
CcdmD（数字块对场板的电荷）
  → VssD 总线电阻
  → 衬底/二极管网络（D1 等）
  → VssA
  → 放电 pad → CDM 场板（地）
```

同时，信号线可通过 **Ds** 等寄生和数字地耦合，成为另一条“拉电压”的路径。

**④ 结果：两端“地”电位差巨大**

- V4（模拟地 / InvA 源端一侧）≈ 0  
- V1（数字侧节点）仍很高  
- 信号线两端逻辑的 **栅源/栅氧承受的是跨域电压差**，而不是正常的 0/1 电平

---

### 3. 文中 12.1V 怎么算出来的

给定（集总近似）：

- 放电峰值电流 **5A**
- V1→V2 等效电阻 **1Ω**（CcdmD 侧）
- D1 导通电阻 **0.2Ω**
- V3→VssA pad **1Ω**
- 二极管导通压降 **1.1V**

电压降近似：

\[
\begin{align*}
I\cdot R_{V1V2} &= 5 \times 1 = 5\text{ V}\\
I\cdot R_{D1} &= 5 \times 0.2 = 1\text{ V}\\
I\cdot R_{V3A} &= 5 \times 1 = 5\text{ V}\\
V_{diode} &= 1.1\text{ V}
\end{align*}
\]

\[
V(V1)-V(V4) \approx 5 + 1 + 5 + 1.1 = 12.1\text{ V}
\]

对 **20Å 栅氧** 来说，12V 量级远超可承受电场 → **介质击穿（rupture）**。

要点：**不是 5A 直接灌进栅氧，而是 5A 在地总线和二极管电阻上形成 IR 压降，叠在跨域信号两端。**

---

### 4. 为什么是“最坏情况”

| 条件 | 为何更严 |
|------|----------|
| **大电容域 → 小电容域放电** | 大块电荷多、电流大；小块地先到 0，电压差全加在交界 |
| **跨域信号线** | 把两个“地”电位差直接送到对方晶体管栅/漏 |
| **接收端在已接地的小域** | InvA 地已是 0，信号线被大域抬高 → 栅氧最容易被打穿 |
| **地总线/衬底电阻不可忽略** | 片上 Vss 不是理想 0Ω，安级电流 → 数伏～十几伏弹地 |

反过来，若两大块对称、或没有跨域信号，应力会小很多。

---

### 5. 和失效现象的对应

这种机理常导致：

- **接收端输入栅氧击穿**（跨域 IO/接口逻辑）
- 局部漏电、IIH/IIL 异常
- 严重时电源域之间低阻/短路，再引发更大规模功能失效（Scan、MBIST 等）

与“CDM 峰值电流很大、但路径在电源/地网络里”的认识一致：**危险的是片上 IR drop 形成的内部电压差**。

---

### 6. 设计上如何缓解（背景）

- 跨域信号加 **合适的电平转换 / 隔离**，避免裸栅直接跨大电压差  
- 加强 **地/衬底连接、guard ring**，减小 D1 路径电阻  
- 控制域面积差、CDM 电流回流路径  
- 接口电路按 CDM 电流做 **电压预算**（按几安 × 电阻估跨域电压）

---

**一句话：**  
大数字块在 CDM 时像一个大电容，经地和衬底二极管往已放完电的小模拟块泄放；安级电流在电阻上打出十几伏的地电位差，经跨域信号线加到小域晶体管上，从而 **打穿薄栅氧**。图中 12.1V 就是这条路径上的 IR + 二极管压降之和。