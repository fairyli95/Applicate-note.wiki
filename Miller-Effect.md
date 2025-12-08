**Acknowledgement: **All figures/screenshots are taken from publicly available YouTube videos.
https://www.youtube.com/watch?v=ZgBgqtdH3lQ
https://www.youtube.com/watch?v=bw_ZIye2j64

<img width="716" height="551" alt="image" src="https://github.com/user-attachments/assets/dbc2dcf4-3515-47a4-bf05-fea7b8cc8d49" />

<img width="663" height="448" alt="image" src="https://github.com/user-attachments/assets/fd28af5e-fd95-47ea-8d60-3f12fac75f26" />


现在假设 MOSFET 正处于关断状态，这个节点当前接地（Source），MOSFET 处于关闭状态。
再假设漏极上方是 100V 直流电压。”

**二、栅源电容 Cgs：MOSFET 启动所需的基本充电**
“MOSFET 内部存在一个 栅极到源极电容（Cgs）。
要想把 MOSFET 打开，我们必须向栅极注入电流，使这个电容被充电到**超过阈值电压**，通常需要达到 10~15 V 才能完全导通。
如果只看 Cgs，那么这就像一个简单的 RC 网络：
门极电压 → 通过电阻 → 给栅源电容充电 → MOSFET 导通。”

**三、问题的关键：还有一个栅漏电容 Cgd（米勒电容）**

“但是问题在于：
MOSFET 还存在一个内部电容 —— 栅极到漏极电容 Cgd（Miller Capacitance）。

当 MOSFET 处于关闭状态时：

* Source 在地电位
* Gate 在地
* Drain 在 +100V
* 因此 Cgd 处于 带电状态（存着 100V）

也就是说：
此时 Cgd 像一个已经被充满电的电容。”

**四、打开 MOSFET 时发生了什么？**

“当我们开始打开 MOSFET 时：

**漏极电压开始下降（从 100V → 0V）**
**等效地说：我们正在把‘接在 100V 的一块电容’强行接到接地端**

这意味着：

* 栅漏电容中原有的‘高电压电荷’
* 需要被反向搬运 + 重新充电
* 才能让门极电压继续上升

结果是：
门极驱动器不仅要给 Cgs 充电，
还要一边“清空”Cgd 中原来的电压，
一边重新为它建立新的极性电压。

这是一项非常重的负担。”

**五、这就是“米勒平台”现象的形成原因**

“在这个阶段：

门极电流被大量分流去处理 Cgd
栅极电压会停在一个固定区间
表现为：Vgs 随时间上升停住一段 —— 形成平台

这就是所谓的：

Miller Plateau（米勒平台）

只有当 Cgd 处理完成，
栅极电压才会继续上升到 10~15V 区间，
MOSFET 才算真正完全导通。”


**六、关断过程正好相反，也会产生米勒平台**

“在 MOSFET 关断过程中：

* 漏极电压从 0V → 上升到高压
* Cgd 再次被充电
* 同样拖慢 Vgs 下降

因此：

👉 开启有米勒平台
👉 关断也有米勒平台”

`MOSFET 开通过程中，米勒电容 Cgd 必须完成从高压态到低压态的电荷翻转，该过程会消耗大量门极驱动电流并导致栅极电压出现平台区（Miller Plateau），从而直接拉长导通时间，并显著增加开关损耗，且漏极电压越高，该效应越严重。`