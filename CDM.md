https://www.esdunlimited.com/cdm.html


<img width="1457" height="787" alt="image" src="https://github.com/user-attachments/assets/1e5a9c80-b3b6-4fa9-b06e-2434f7aba7e5" />

### 为什么CDM ESD诱发的薄栅氧击穿通常集中在漏极侧（gate-drain overlap）？
你提到的这句话是ESD失效分析中的经典现象，我来一步步详细解释原因（从物理结构、电场分布、电流路径三个角度），让你彻底明白。
1. 先了解MOSFET的基本结构（以NMOS为例）
mdpi.comkynix.comventronchip.com
<img width="3101" height="1925" alt="image" src="https://github.com/user-attachments/assets/9cafd0c2-1a61-4a95-bf60-a575d2e1b25c" />
<img width="425" height="311" alt="image" src="https://github.com/user-attachments/assets/57bfe14f-1f0a-4c19-a864-b5f50387245e" />
<img width="542" height="363" alt="image" src="https://github.com/user-attachments/assets/bcd8e9ee-3091-40fc-8b8f-0e188b527045" />

栅极（Gate）：多晶硅或金属层，上面覆盖很薄的栅氧（gate oxide）（先进工艺中只有1-3nm厚）。
源极（Source）和漏极（Drain）：重掺杂的n+区。
栅-漏重叠区（gate-drain overlap）：栅极边缘故意延伸覆盖一部分漏极区域（overlap ~几十nm），这是工艺设计需要的（确保通道形成和性能）。
栅氧在这整个区域（通道 + overlap）下都是连续的超薄层。

输出晶体管（output driver，如I/O缓冲器中的大nMOS）面积很大（宽长比W/L很大），所以栅极总长度很长，寄生电容（尤其是栅-漏电容Cgd）也很大。
2. 为什么电场最强在漏极侧？
mdpi.comlink.springer.com
<img width="1902" height="1234" alt="image" src="https://github.com/user-attachments/assets/85a3c940-26dc-4c26-842d-86f432c61955" />
<img width="685" height="507" alt="image" src="https://github.com/user-attachments/assets/d3c57f42-31cd-4d54-8adb-a7257f0bd55f" />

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
<img width="1800" height="1433" alt="image" src="https://github.com/user-attachments/assets/dc1f9375-a2f2-46f8-a38e-2e802c230b25" />
<img width="1800" height="1376" alt="image" src="https://github.com/user-attachments/assets/02552aa2-41df-40ca-89a3-4108348b87ad" />
<img width="737" height="522" alt="image" src="https://github.com/user-attachments/assets/7f5a1a73-ac1e-4186-86d7-647f0c7e5c96" />
<img width="706" height="387" alt="image" src="https://github.com/user-attachments/assets/e49c43ff-2dd0-46fd-946a-640067acaef9" />



失效分析（SEM或光学照片）常看到：

熔融坑、穿孔或导电丝（filament）正好在栅极边缘的漏极overlap区。
有时多个点状损伤沿栅极宽度分布，但几乎都在漏极侧（很少在源极侧或通道中央）。

总结：漏极侧是“完美风暴”区——电场最集中 + 寄生电容最大 + 瞬态电流最易路径，导致薄栅氧在这里最脆弱。这也是为什么先进节点CDM保护设计常针对输出驱动器加局部clamp或优化overlap结构。

---
**内部电荷随机分布 + 局部寄生路径优先**
    ◦ CDM的核心问题是芯片内部随机积累的电荷（非pad处）。
    ◦ 当某个内部节点（核心电路、浮动金属、via堆叠）带电到一定程度，放电时会优先走最近、最低阻抗的寄生路径（Cgd、衬底寄生、内部金属电容）。
    ◦ 这些路径的阻抗往往比走到远处pad的ESD保护低 → 初始台阶能量直接在内部释放，主ESD clamp来不及完全分流。