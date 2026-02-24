
## 🔹 ①

> The PHY runs continuous calibration in mission-mode.

意思：

👉 PHY 在 **正常运行阶段（mission mode）** 会持续进行校准。

也就是说：

* 链路已经 up（例如 PCIe L0）
* 正在传真实数据
* 但模拟前端仍在后台微调

⚠ 这不是启动阶段校准，是运行时后台维护。

---

## 🔹 ②

> The continuous calibration routine adjusts the offsets of each stage of the AFE (CTLE, VGA, and summer) in sequence.

拆解：

### AFE = Analog Front-End

通常包括：

1. **CTLE**（连续时间线性均衡器）
2. **VGA**（可变增益放大器）
3. **Summer**（加法器，通常是 DFE 前端求和节点）

---

### “adjusts the offsets”

这里的 offset 指：

👉 模拟电路的直流偏置误差（DC offset）

来源包括：

* 器件失配
* 温度漂移
* 电源噪声
* 老化

---

### “in sequence”

意思是：

👉 按顺序逐级校准
而不是同时全部调

可能流程类似：

```
CTLE offset cal
↓
VGA offset cal
↓
Summer offset cal
↓
循环
```

这样可以避免互相干扰。

---

## 🔹 ③

> Continuous calibration runs in tandem with continuous adaptation when the latter is supported.

关键点来了。

---

### Continuous Calibration

调的是：

👉 模拟偏置误差（offset）

是电路层面的修正。

---

### Continuous Adaptation

调的是：

👉 EQ 参数（DFE tap / CTLE gain / VGA gain）

是信号质量优化。

---

### in tandem

意思：

👉 两个机制可以同时运行

但：

* 一个调偏置
* 一个调均衡

互不冲突。

---

# ⭐ 工程本质

你可以理解为：

---

## 校准（Calibration）

解决的是：

👉 模拟电路“自身不准”的问题

例如：

* comparator threshold 偏
* summer 有 DC 偏差
* CTLE 输出不居中

不解决会导致：

* BER 上升
* Eye 中心偏移
* slicer decision 错误

---

## 自适应（Adaptation）

解决的是：

👉 信道引起的 ISI / 衰减问题

例如：

* 高频损耗
* 反射
* 串扰

---

# ⭐ 举个现实场景（工程上很常见）

例如：

* 温度从 25°C → 85°C
* AFE 偏置漂移
* slicer threshold 偏移 10mV

如果没有 continuous calibration：

👉 BER 会慢慢上升
👉 margin 变差
👉 可能 random link drop

---

# ⭐ 为什么必须 Mission Mode 也跑？

因为：

* 启动时校准只能解决“当时”的误差
* 但温漂、电压波动是动态的

所以：

必须后台循环校准。

---

# ⭐ 和你调试相关的重点

如果你在 debug：

* L0 后 BER 慢慢变差
* 长时间运行后 link drop
* 温度敏感

优先检查：

1. Continuous calibration 是否 enable
2. 是否被 disable bit 关掉
3. offset status register 是否异常

---

# ⭐ 一句话总结

这段话的核心意思是：

> 在正常运行阶段，PHY 会后台循环校准 AFE 各级的直流偏置误差，并且可以和均衡自适应算法同时运行。

---

如果你愿意，我可以给你画一张：

🔥 AFE 结构 + calibration + adaptation 分工图

让你从电路级理解它们如何配合。

你现在是在分析 BER 漂移还是 training fail？
