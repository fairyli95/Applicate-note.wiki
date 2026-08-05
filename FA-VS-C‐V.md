在半导体 Failure Analysis (FA) 与 ESD/EOS 物理失效领域，**针对 High-Speed SerDes（如 PCIe TX/RX PAD）、ESD 保护电路以及 C-V 特性分析的学术论文和工业界技术文献是非常丰富的**。

针对你之前测到的 **C-V 塌陷（向下扎 / 负电容）** 以及 **CDM 静电打穿演进**，以下是相关的文献方向、学术界/工业界核心论文研究重点及检索关键字指南：

---

## 1. 核心文献领域与代表性研究方向

如果你需要在 IEEE Xplore、Google Scholar 或 CNKI 查找相关论文，主要集中在以下三个经典方向：

### ① CDM/ESD 击穿后 C-V 及阻抗特性异常研究

* **研究焦点**：在对高速 SerDes I/O（如 PCIe, HDMI, USB PHY）施加 CDM（组件充放电模型）或 HBM 冲击后，氧化层（Gate Oxide）产生微观损伤或软击穿（Soft Breakdown）。学术界大量使用 **C-V 偏置扫描** 和 **AC 阻抗频谱** 来捕捉这种早期的漏电与结构退化。
* **代表学者/机构**：
* **柯明道教授团队 (Prof. Ming-Dou Ker, 台湾阳明交通大学 IEEE Fellow)**：ESD Protection Design & FA 领域权威。其团队发表过大量关于 *High-Speed I/O ESD Protection*, *CDM Damage on Gate Oxide*, 以及利用 LCR/C-V 仪表表征 I/O 节点受损特性的论文。
* **EOS/ESD Symposium (电气过载/静电放电研讨会)**：每年都会发表大量关于 High-Speed TX/RX Driver 在 CDM 后的 C-V、I-V 和 OBIRCH 定位对比文章。



### ② 漏电引起的“虚假负电容 (Apparent Negative Capacitance)”理论论文

* **研究焦点**：解释了为什么在 C-V 扫描时，受损的 PCIe TX/ESD 节点在偏置电压下会急剧跌入负数（负电容）。
* **物理机制**：当 PN 结或 MOS 栅氧存在漏电（Leakage Current）时，LCR 仪器的交流测绘模型（$C_p - D$ 或 $C_s - Q$）受到并联电导 $G$ 的严重干扰，使得电抗虚部 $\text{Im}(Z)$ 发生相角反转。
* **经典文献类型**：IEEE Transactions on Electron Devices (TED) 关于 *“Negative Capacitance in Leaky MOS Devices”* 或 *“Impedance spectroscopy of damaged MOS/ESD structures”* 的理论文章。

### ③ 高速 TX Driver 寄生电容与 T-Coil 网络 Modeling

* **研究焦点**：PCIe Gen4/Gen5/Gen6 等高速 TX 节点为了拓宽带宽，会在 TX Driver 输出端接入 T-Coil（T型电感）和 ESD 保护二极管。论文研究不同 DC 偏置电压下，$C_{\text{pad}}(V)$ 的变容特性（Varactor Effect）对信号完整性（SI）和眼图质量的影响。

---

## 2. 推荐搜索关键字 (IEEE Xplore / Google Scholar)

如果你想在 IEEE 或文献库中精准搜索对应论文，可以使用以下**英文组合关键字**：

1. **关于 ESD/CDM 击穿与 C-V 测量**：
* `"SerDes"` AND `"C-V measurement"` AND `"ESD failure"`
* `"CDM failure"` AND `"Capacitance-Voltage"` AND `"TX Driver"`
* `"Gate oxide soft breakdown"` AND `"C-V characteristics"` AND `"I/O pad"`


2. **关于 C-V 跌落/负电容现象**：
* `"Apparent negative capacitance"` AND `"leakage current"` AND `"MOS device"`
* `"Impedance phase reversal"` AND `"LCR measurement"` AND `"damaged PN junction"`


3. **关于 Failure Analysis 案例**：
* `"ESD protection"` AND `"High-speed TX"` AND `"OBIRCH"` AND `"C-V curve"`



---

## 3. 经典工业界 Application Notes（实操指导）

除了学术论文，测量仪器和半导体大厂也有非常详尽的技术白皮书（App Notes），详细解释了这套测量逻辑：

* **Keysight (安捷伦/视捷)**:
* *Application Note 5992-0153*: 《Capacitance Measurement Basics for Device/Material Characterization》（解释了 LCR 表在有漏电时的相位测量与负电容误判物理）。


* **Tektronix / Keithley (吉时利)**:
* *Keithley Application Guide*: 《C-V Testing for Semiconductor Components and Devices》（针对 MOS 结构/ESD 结构在 DC 扫描下的 C-V 特性分析）。



如果你需要针对某个特定拓扑（如 CML Driver 或 Voltage-Mode Driver 挂结构）的 C-V 仿真方法，或者具体某些论文的 PDF 查找，也可以告诉我具体的技术细节！