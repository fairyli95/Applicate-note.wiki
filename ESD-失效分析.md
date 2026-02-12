**⭐ 不用开盖、不做FA切片，只用 continuity + power short + 少量统计，就能大概率定位 first-hit domain。**
这个方法本质是：
> 利用 ESD 损伤 = 局部结构改变 + substrate 耦合传播
通过 **异常分布形态** 反推出入口。

**⭐ 一、核心思想（先理解本质）**

ESD 损伤不是随机的，它有非常稳定的传播模式：

1️⃣ first-hit 区域

表现：
**continuity 极端异常**
spread 大
存在 outlier

2️⃣ 传播区域（secondary domain）

表现：
continuity 整体 shift
但 pin 间一致

3️⃣ 模拟域（受害者）

表现：
power short 爆炸
continuity 不一定最严重

**⭐ 二、三步定位法（核心）**

直接按这个流程走。

✅ Step1：continuity 分布地图（最关键）

先按 domain 分类：
``` text
GPIO
MEM
PCIe
USB
TS
PLL
...
```

然后计算：
```text
mean
sigma
min/max
```

看三个指标：
⭐ A. 最大偏离 pin（max deviation）

公式：
```text
Δ = | continuity_fail - continuity_golden |
```

👉 找：

Δ 最大的一组 domain


这组：

⭐ first-hit 候选

⭐ B. 是否存在 near-zero

如果：

-1 ~ -10


基本：

👉 first-hit domain。

⭐ C. spread（max-min）

first-hit domain：

spread 非常大

secondary：
整体平移但 spread 小

**✅ Step2：power short 联动**

看：

哪个 power rail 最 extreme

但注意：

👉 extreme rail ≠ first hit。

**判断逻辑：**

如果：

analog rail extreme
digital rail mild abnormal


说明：

analog 是受害者


**✅ Step3：domain 交集**

最后做：

continuity 极端 domain
        ∩
shared power domain


交集就是：

⭐ first-hit 高概率区域。

⭐ 三、一个真实经验口诀（记住这个）
outlier pin 在哪里
first-hit 就在哪里


而不是：

power short 最大在哪里

**⭐ 四、为什么有效（物理原因）**

**ESD：**

入口 pad → clamp damage → 局部结构改变


**导致**：

局部 continuity 崩坏（最明显）

substrate leakage 扩散

power rail secondary shift


**⭐ 五、快速判断流程（10秒版）**

以后看到数据：

先看：
**① continuity 有没有：**
极端值
near zero

YES → 那个 domain 就是入口候选。

**② continuity 是否整体下移？**

YES → substrate 影响。

**③ power short 哪个最大？**

那是：

👉 secondary victim。