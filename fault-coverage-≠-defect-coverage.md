https://www.youtube.com/watch?v=RHE6Wohb_ac
（来自国立台湾大学 VLSI Test 课程）

### 关键概念拆解

* **DL = 1 - Y(1-FC) （理论公式，Williams-Brown模型或类似简化形式）**
* DL：Defect Level（逃逸缺陷率，ppm级）。
* Y：Process Yield（良率，通常<1）。
* FC：Fault Coverage（针对stuck-at fault模型的覆盖率）。
* 含义：即使FC=100%，如果Y<1，仍有DL>0，因为stuck-at模型无法覆盖所有真实缺陷（defects ≠ faults）。
* 实际中DL远高于理论，因为真实缺陷多样。

**实验证据（Stanford CRC Murphy实验）**
* 测试了约5.5K chips（5500颗芯片）。
* 发现116颗defective chips（有物理缺陷的芯片）。
* 即使使用多种100% SSF (Single Stuck-at Fault) test sets（单固定故障模型下100%覆盖的测试集），仍有最多6颗defective chips逃逸（escaped）。
* 这说明：100% FC 不保证0 DPM，测试逃逸（test escapes）真实存在。

**逃逸例子：High impedance bridging defect（高阻抗桥接缺陷）**
* 桥接（bridging）发生在两条线间短路，但电阻很高（不是理想0Ω）。
* 导致abnormal static current（静态电流异常升高，可用IDDQ测试检测）。
* 但在Boolean testing（纯逻辑/功能测试，电压域0/1判断）中往往不可检测（may not be detectable），因为电压摆幅仍接近正常逻辑电平，没有明显的逻辑错误。
* 这类缺陷常见于现代/亚微米工艺，尤其桥接电阻在几kΩ~MΩ范围时。

<img width="907" height="417" alt="image" src="https://github.com/user-attachments/assets/3efeaa5b-de6b-4af2-9a57-1ef9f2619f2a" />

**核心图示解读**
* 左圈：Total faults（stuck-at等模型化的故障）→ Detected faults（测试覆盖的部分）。
* Fault Coverage = Detected faults / Total faults。
* 右圈：Total defects（真实物理缺陷，数量未知=?）→ 包括stuck-at能模型的，也包括桥接、开路、延迟、电阻性等无法完美模型的。
* Defect Coverage（真实缺陷覆盖率） << Fault Coverage。
* 因此，即使Fault Coverage=100%，Defect Coverage仍远低于100%，导致DPM>0。


**为什么这对航天芯片很重要？**
航天芯片要求极低DPM（往往<10 ppm，甚至<1 ppm），辐射硬化+极端温度+长期寿命，更不能容忍test escape。

Stuck-at 100% FC 只是baseline，不够。
需要补充：
* IDDQ测试：检测高阻桥接、漏电等静态电流异常（但在深亚微米工艺中IDDQ有效性下降）。
* Delay fault测试（at-speed、path delay）。
* N-detect（每个stuck-at故障被多次检测，提高fortuitous detection）。
* Gate-exhaustive 或 small-delay defect 测试（Stanford CRC后续ELF35/ELF18实验显示更有效）。
* Burn-in + 低温/高温功能测试（结合我们之前讨论的低温chamber）。
* Defect-oriented测试 而非纯fault-model。


学习要点总结

不要迷信“100% FC = 0逃逸”，这是理论简化，现实中defect远比fault模型丰富。
高阻桥接等“analog-like”缺陷是常见逃逸源，需要混合测试策略（logic + current + delay）。
Stanford CRC的Murphy/ELF系列实验是行业经典证据，许多教材/课程（如NTU VLSI Test）都引用它来教育“测试质量 ≠ fault coverage”。
目标：追求高defect coverage 而非仅高fault coverage，最终实现低DPM。

这个slide很适合用来提醒团队：在航天/汽车/医疗级芯片验证中，SLT/RMA分析时，不能只看FC报表，要结合失效物理分析（FA）、电流异常、温度相关失效等来综合判断根因。