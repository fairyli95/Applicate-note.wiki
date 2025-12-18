https://www.esdunlimited.com/cdm.html


<img width="620" height="300" alt="image" src="https://github.com/user-attachments/assets/1e5a9c80-b3b6-4fa9-b06e-2434f7aba7e5" />

### 为什么CDM ESD诱发的薄栅氧击穿通常集中在漏极侧（gate-drain overlap）？
你提到的这句话是ESD失效分析中的经典现象，我来一步步详细解释原因（从物理结构、电场分布、电流路径三个角度），让你彻底明白。
1. 先了解MOSFET的基本结构（以NMOS为例）
mdpi.comkynix.comventronchip.com
<img width="420" height="220" alt="image" src="https://github.com/user-attachments/assets/9cafd0c2-1a61-4a95-bf60-a575d2e1b25c" />
<img width="225" height="111" alt="image" src="https://github.com/user-attachments/assets/57bfe14f-1f0a-4c19-a864-b5f50387245e" />
<img width="242" height="163" alt="image" src="https://github.com/user-attachments/assets/bcd8e9ee-3091-40fc-8b8f-0e188b527045" />

栅极（Gate）：多晶硅或金属层，上面覆盖很薄的栅氧（gate oxide）（先进工艺中只有1-3nm厚）。
源极（Source）和漏极（Drain）：重掺杂的n+区。
栅-漏重叠区（gate-drain overlap）：栅极边缘故意延伸覆盖一部分漏极区域（overlap ~几十nm），这是工艺设计需要的（确保通道形成和性能）。
栅氧在这整个区域（通道 + overlap）下都是连续的超薄层。

输出晶体管（output driver，如I/O缓冲器中的大nMOS）面积很大（宽长比W/L很大），所以栅极总长度很长，寄生电容（尤其是栅-漏电容Cgd）也很大。
2. 为什么电场最强在漏极侧？

mdpi.comlink.springer.com

<img width="400" height="254" alt="image" src="https://github.com/user-attachments/assets/85a3c940-26dc-4c26-842d-86f432c61955" />
<img width="385" height="247" alt="image" src="https://github.com/user-attachments/assets/d3c57f42-31cd-4d54-8adb-a7257f0bd55f" />

在ESD事件（尤其是CDM快速瞬态）中：

当高电压瞬态加在栅极与漏极之间时（Vgd高），漏极侧的栅氧承受的电场强度E = V / tox（tox是栅氧厚度）最高。
原因：栅极边缘（尤其是漏极侧）有尖角效应（curvature effect） 和掺杂梯度（漏极n+高掺杂 vs. 通道轻掺杂），导致电场线在这里拥挤集中（类似尖端放电）。
通道中央（gate-channel）电场相对均匀，而源极侧通常对称但电压差小。
结果：漏极overlap区的局部电场可比平均值高2-5倍，最容易先达到栅氧的击穿场强（~10-15 MV/cm）。

3. 为什么输出晶体管寄生电容高，更易积累/放电电流？
输出级MOSFET设计成大尺寸（宽几百μm到mm级），目的是驱动大负载电流。

这导致总栅极电容Cg很大（包括Cgs + Cgd + Cgb）。
其中Cgd（栅-漏电容）特别显著，因为overlap面积大。
在CDM事件中（芯片带电 → 引脚快速接地）：
快速电压变化（dV/dt极高，CDM脉冲上升时间<200ps）会通过寄生电容产生位移电流 I = C × dV/dt。
大Cgd意味着即使小dV/dt也会产生大电流，直接流过栅氧（尤其是overlap区）。
这些电流进一步加热栅氧，加速击穿，形成恶性循环。


4. 实际失效表现：击穿后损伤集中在漏极侧
ietresearch.onlinelibrary.wiley.comietresearch.onlinelibrary.wiley.comresearchgate.netresearchgate.net

<img width="400" height="233" alt="image" src="https://github.com/user-attachments/assets/dc1f9375-a2f2-46f8-a38e-2e802c230b25" />
<img width="400" height="276" alt="image" src="https://github.com/user-attachments/assets/02552aa2-41df-40ca-89a3-4108348b87ad" />
<img width="337" height="202" alt="image" src="https://github.com/user-attachments/assets/7f5a1a73-ac1e-4186-86d7-647f0c7e5c96" />
<img width="306" height="187" alt="image" src="https://github.com/user-attachments/assets/e49c43ff-2dd0-46fd-946a-640067acaef9" />



失效分析（SEM或光学照片）常看到：

熔融坑、穿孔或导电丝（filament）正好在栅极边缘的漏极overlap区。
有时多个点状损伤沿栅极宽度分布，但几乎都在漏极侧（很少在源极侧或通道中央）。

总结：漏极侧是“完美风暴”区——电场最集中 + 寄生电容最大 + 瞬态电流最易路径，导致薄栅氧在这里最脆弱。这也是为什么先进节点CDM保护设计常针对输出驱动器加局部clamp或优化overlap结构。

---
**内部电荷随机分布 + 局部寄生路径优先**
    ◦ CDM的核心问题是芯片内部随机积累的电荷（非pad处）。
    ◦ 当某个内部节点（核心电路、浮动金属、via堆叠）带电到一定程度，放电时会优先走最近、最低阻抗的寄生路径（Cgd、衬底寄生、内部金属电容）。
    ◦ 这些路径的阻抗往往比走到远处pad的ESD保护低 → 初始台阶能量直接在内部释放，主ESD clamp来不及完全分流。

---
进一步分析这个crack的具体位置，尤其是区分源极侧（source side）还是漏极侧（drain side），甚至具体到gate-drain overlap区。这对判断损伤机制、风险评估和改进方向都有关键价值。
为什么必须区分源极侧 vs. 漏极侧？

*** 失效机制高度不对称
在CDM（尤其是正极性）瞬态下，漏极侧（gate-drain overlap）是电场拥挤和击穿热点（如之前大量TCAD和FA证实）。
源极侧（gate-source overlap）电场相对均匀，击穿概率低得多（通常<10%）。
**如果crack出现在漏极侧 → 高度符合CDM瞬态高Vgd诱发栅氧击穿 + 热迁移机制。**
如果在源极侧 → 可能更偏向制造缺陷、机械应力或负极性CDM（较少见）。

*** 风险评估不同
漏极侧crack：更危险，常伴栅-漏短路/漏电路径，易恶化成硬击穿（即使当前SLT正常）。
源极侧crack：影响较小（Vgs偏置时应力低），漏电风险低，可能长期稳定。

*** 改进方向不同
漏极侧 → 重点优化ESD瞬态保护（局部快速clamp、减Cgd、优化overlap掺杂）。
源极侧 → 更可能工艺问题（CPI应力、ILD填充）。


*** 如何进一步分析位置？
您的FIB横截面图已经很接近了，但还需要：

**确认切片方向：**
当前切片是否垂直于栅极方向（cross-section along channel length）？只有这样才能区分源/漏。
如果是沿fin方向切，需要补沿channel方向的切片（平行栅极，垂直源-漏）。

**标记源/漏：**
通过GDS叠加或接触位置判断：CA1接触在左侧还是右侧。
漏极侧通常靠近输出pad或大驱动器一端（布局可查）。

**EDS辅助：**
扫描crack附近Ti/Cu/W分布：如果Ti从MG向一侧明显扩散 → 那侧很可能就是高温击穿点（漏极侧概率高）。

**多点切片：**
V30热点簇多，建议在2-3个不同热点再FIB，统计crack偏向哪侧。


初步判断（基于您图）

当前横截面显示crack在ILD与金属界面，伴金属变形。
如果crack靠近fin顶部MG边缘且偏向一侧，很大概率是漏极侧（CDM典型）。
但需补切片/GDS确认。

结论
绝对有必要分析crack在源极侧还是漏极侧——这能直接区分是“典型CDM瞬态损伤”（漏极侧，高风险）还是“其他应力”（源极侧，低风险）。您的FA已很深入，补一个沿channel方向的FIB切片 + GDS叠加，就能给出明确答案。