`DFT 覆盖的是“结构缺陷”`
`SLT 覆盖的是“系统失效”`

``` text
**DFT边界认知**
 └─ Bushnell《Essentials of Electronic Testing》
        ↓
**系统级测试理论**
 └─ Lala《System-Level Test and Diagnosis》
        ↓
**高速接口 & 边际失效**
 ├─ Howard Johnson《High-Speed Digital Design》
 └─ Bogatin《Signal Integrity Simplified》
        ↓
**SoC / 多核系统行为**
 └─ Hennessy & Patterson

```
---
**5️⃣ High-Speed Digital Design: A Handbook of Black Magic**

作者：Howard Johnson
⭐️⭐️⭐️⭐️⭐️（强烈推荐）

为什么 SLT 必读
* SLT fail 70% 不是逻辑错，是信号边际
* DDR / PCIe / SerDes / PHY 问题的根源书
对应 SLT 场景
* DDR training fail
* PCIe link flapping
温度 / 电压变化导致的 marginal fail
👉 这是 SLT 失效分析工程师的“底层物理直觉”来源

---

• 初始化类
• 时序边际类
• 并发/仲裁类
• 电源/温度耦合类
• 统计性 fail

---
``` text
**推荐专用书单**
1️⃣ System-Level Test and Diagnosis of ICs
2️⃣ High-Speed Digital Design
3️⃣ Signal Integrity Simplified
4️⃣ Essentials of Electronic Testing
5️⃣ Computer Architecture: A Quantitative Approach

```

# Workload Generator 简明指南

**一句话硬定义（先立锚）**  
**Workload Generator =** 把“人脑想到的极端场景”，转化为“可参数化、可组合、可扫描的负载空间”的工程系统  

⚠️ 重点不是“生成程序”，而是生成“行为”。

---

## 一、为什么“写程序”≠ Workload Generator

| 手写程序       | Workload Generator |
|----------------|------------------|
| 固定流程       | 参数空间         |
| 跑一次         | 扫描一片         |
| 人工想         | 模型驱动         |
| 复现难         | 可复现           |
| 只能抓一个 bug | 能覆盖一类 bug   |

> Intel 早就发现：  
> 99% 的系统级 bug 不在“某一个程序”，而在“某一类时序组合”

---

## 二、Intel 心中的 Workload Generator 是“分层的”

你可以把它理解成 4 层抽象（核心）：

### Layer 0：Failure Model（失败模型）  
- **不是 generator 的一部分，但决定它存在的意义**  
- 例子：
  - forward progress 失效  
  - credit 用尽  
  - cacheline bouncing  
  - timing margin 崩塌  
- 👉 Generator 的使命：系统性触发这些模型

### Layer 1：Stress Pattern（行为原子）  
- **最重要的一层**  
- Stress Pattern = 最小“病理行为单元”  
- 例子（抽象行为，不是代码）：

| Pattern                | 行为描述                       |
|------------------------|--------------------------------|
| Atomic storm           | 所有核对同一 cacheline 做原子 |
| Split transaction flood| 发请求但不回 completion       |
| Row hammer-ish         | 高频跨 row 访问               |
| Credit starvation      | 永远不释放 credit             |
| False sharing          | 不同核改同一 line             |

- 👉 Pattern 是“可组合”的

### Layer 2：Parameter Space（参数空间）  
⚠️ 这是 generator 和“普通 stress test”的分水岭  

同一个 pattern 示例参数：

| 参数       | 示例                  |
|------------|---------------------|
| 并发度     | 2 / 4 / 8 / 32 核   |
| 粒度       | 4B / 64B / 4KB       |
| 时间       | 连续 / burst / 周期  |
| 延迟       | 0 ~ N cycles         |
| 顺序       | in-order / random    |
| 绑定       | core / NUMA / channel|

- 👉 每一个维度都是潜在 bug 放大器

### Layer 3：Composition（组合器）  
- Intel 很少单 pattern 跑  
- 通常组合多个 pattern：

例子：

- 原子 storm + DMA  
- PIO 小写 + cache thrash  
- DDR row stress + refresh 抖动  

- 👉 很多 bug 只有在“干扰存在时”才出现

---

## 三、Workload Generator “长什么样”？（直觉版）

通常是一个**框架**，而不是单个程序：

```yaml
generator:
  pattern: cache_pingpong
  cores: [0,1,2,3]
  addr: same_cacheline
  op: atomic_inc
  delay: random(0,50)
  duration: 10h
```
这比写 100 个 stress 程序更强大

##  四、Intel 实际使用场景（现实版）

1️⃣ Pre-silicon

RTL / emu / FPGA
pattern 驱动
coverage 导向

2️⃣ Post-silicon / SLT

generator 固定
参数 sweep
Soak + PVT

3️⃣ RMA / 客户复现

缩参数
精准复现
反推 failure class

## 五、认知跃迁

Workload Generator 是“系统建模工具”，不是测试工具

它回答的不是：
❌ “这个芯片能不能跑这个程序？”
而是：
✅ “在什么行为空间里，这个芯片会失效？”

## 六、简化落地版本（MVP）

* 定义 10 个 Stress Pattern：原子 / cache / DMA / PIO / 随机访问
* 每个 pattern 5~8 个参数
* YAML / JSON 描述
* 底层用 C / asm / 驱动执行



