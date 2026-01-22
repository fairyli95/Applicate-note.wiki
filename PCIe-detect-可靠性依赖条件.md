``` text
[Start]
   |
   v
[1. 平台与场景定义]
   |
   |-- PCIe Gen (Gen1/2/3/4?)
   |-- 最大 Lane 数 (x1/x4/x8/x16)
   |-- RC / EP 角色
   |-- 是否支持 Lane Downshift
   v
[2. 上电 & PERST# 行为确认]
   |
   |-- PERST# 时序是否满足 Spec
   |-- RX Term 是否在 PERST# deassert 前后开启？
   |-- Term enable 是否依赖 bandgap / bias ready
   v
[3. Lane 数协商阶段风险评估]
   |
   |-- TS1 / TS2 期间：
   |     - RX Term 是否已 enable？
   |     - 是否所有 Lane 都有效？
   |
   |-- 是否出现：
   |     - 从 x8 → x4 / x1
   |     - Lane reversal / polarity 问题
   |
   |-- 量产风险判断：
   |     - 边际板 / 边际芯片是否容易降 Lane
   v
[4. 速率协商阶段风险评估]
   |
   |-- Gen1 → Gen2 → Gen3 切换时：
   |     - RX Term 是否随速率动态调整？
   |     - 是否存在 Term code 切换毛刺？
   |
   |-- Gen3/4：
   |     - CTLE / EQ 与 RX Term 的耦合
   |     - RX Term 偏差是否放大抖动
   v
[5. PVT / 量产离散性分析]
   |
   |-- Process：
   |     - R variation (±15~25%)
   |-- Voltage：
   |     - Vcore / AVDD corner
   |-- Temperature：
   |     - Cold boot / Hot reset
   |
   |-- 是否存在：
   |     - Cold fail / Hot pass
   |     - Power cycle 才复现
   v
[6. 系统级放大路径评估]
   |
   |-- Board：
   |     - 长走线 / Stub / Connector
   |
   |-- 对端：
   |     - EP RX Term 偏强/偏弱
   |
   |-- 并发因素：
   |     - 多 Lane 同时 enable → SSO / PDN bounce
   v
[7. 量产测试与覆盖度检查]
   |
   |-- 是否有：
   |     - Lane margin scan
   |     - Gen speed sweep
   |     - PERST# 多次循环
   |
   |-- SLT / FT 是否能覆盖该风险？
   v
[8. 风险分级与对策输出]
   |
   |-- Low：
   |     - Spec 内，量产稳定
   |
   |-- Medium：
   |     - 需要 BIOS / FW workaround
   |
   |-- High：
   |     - 需要 RX Term code / enable 时序修改
   |
   v
[End]

```
---
``` text
RX Term 偏差
   ↓
阻抗失配（Γ ≠ 0）
   ↓
反射 / 波形畸变
   ↓
ISI ↑  + 抖动 ↑
   ↓
EQ 训练统计量被污染
   ↓
EQ 误收敛 / 亚稳收敛
   ↓
Gen3/4 retrain / link down / lane drop
```

---
``` text
RX Term 偏大
  → 反射减弱但幅度下降
  → CTLE boost 拉高
  → 高频噪声也被放大
  → DFE tap 权重异常

RX Term 偏小
  → 反射增强
  → DFE 试图“消反射”
  → Tap 超限
  → 亚稳收敛

```
---
``` text
RX Term 偏差
  ↓
反射 / 阻抗失配
  ↓
ISI（跨 bit 记忆）
  ↓
阈值交叉时间漂移
  ↓
抖动分布拉长
  ↓
EQ 训练统计被污染
  ↓
误收敛 / 亚稳收敛
  ↓
量产概率性 fail

```

---

``` text
CP:
  ├─ Bias / Iref 分布
  ├─ RX DC proxy
  └─ σ-based guardband
        ↓
FT:
  ├─ 冷/热 corner
  └─ leakage skew check
        ↓
SLT:
  ├─ 多次 retrain
  ├─ Pattern stress
  └─ T/V 交叉点
        ↓
System:
  ├─ EQ 收敛保护
  ├─ RX Term trim 兜底
  └─ 降阶策略
```