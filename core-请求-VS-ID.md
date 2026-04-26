这个现象通常**不是 core“随机变 ID”**，而是 **AXI/NoC 路径里有多源事务或桥接/仲裁机制在重标记 ID**。不同ID交替，往往说明：

- **同一个 core 相关的读请求**
- 经过了 **不同的内部通道/端口/属性路径**
- 最终在总线侧被赋了 **不同的 ID 前缀或来源标识**

---

# 先说结论
你理解的“启动默认以 NC 属性发，ID 固定为**只适用于某一条固定路径**，但实际 core 读请求可能会因为下面原因切换到另一条路径：

## 1) 有多个请求源/端口
比如：
- I-side 取指
- D-side 读
- prefetch / linefill
- 系统侧 snoop / maintenance 访问

这些通道可能共用同一个 core 上下文，但**AXI ID 前缀不同**。

---

## 2) ID 不是“core自己拍脑袋决定”的
很多 SoC 里：
- core 发的是 **内部 request**
- 经过 **L1/L2/CCN/NoC bridge**
- 最后才映射成 AXI ID

所以你看到的很可能是：
- **bridge 分配的 ID namespace**
- 或者 **不同 master port 的固定编码**

---

## 3) 交替出现通常意味着“并行流”或“bank/属性切换”
常见触发条件：
- **cacheable / non-cacheable 切换**
- **secure / non-secure 切换**
- **normal / device 属性切换**
- **不同虚拟地址映射到不同路径**
- **L1 miss 后 linefill 和普通 load 走不同口**

---

# 为什么不是固定id？

因为“固定 ID”一般只在以下情况成立：
- 单一 master
- 单一 outstanding 流
- 没有 bridge 重映射
- 没有多端口/多属性路径

但真实 core 里通常存在：
- 多 outstanding
- 多级缓存
- 内核内部重排序
- 互联层 ID 扩展/拼接

所以 **ID 变化不等于 core 本身变化**，而是**路径或事务类型变化**。

---

# `10_0000` 和 `11_0000` 可能代表什么？
如果按位看，前两位很像：
- `10`：某类通道/属性/端口
- `11`：另一类通道/属性/端口

后面 `0000` 保持不变，说明：
- **低位可能是 core instance / thread / context**
- **高位是路径类别或 master port 标识**

也就是说，它更像是：
> “同一个 core，经过不同逻辑模块后被打上不同 ID 前缀”

---

# 怎么确认机理？

建议你按这几个点查：

## 1) 看 ID 生成点
确认 ID 是在哪一层出现变化的：
- core 内部？
- L1/L2？
- AXI bridge？
- NoC ingress？

如果是在 core 外变化，那就不是 core 真的变了。

---

## 2) 对比请求属性
同时抓这些信号：
- `ARADDR`
- `ARCACHE`
- `ARPROT`
- `ARUSER`
- `ARSIZE`
- `ARLEN`
- `ARID`

看 `10_0000` 和 `11_0000` 时：
- 地址是否不同
- cache 属性是否不同
- secure 属性是否不同
- 是否一个是 linefill，一个是普通读

---

## 3) 看是否有 outstanding 重叠
如果有多个未完成读请求：
- ID 可能交替分配
- 为了保持返回匹配，互联会切换不同 ID

---

# 简单结论
你观察到的交替现象，大概率是：

> **core 相关的读请求经过了不同的内部通路/属性分类，导致 AXI ID 被桥接层或互联层分配为 `6'b10_0000` 和 `6'b11_0000` 两类。**

不是“启动后 core 只能固定发一个 ID”。

---

下一步可以画一个：
**“core → cache/bridge → NoC → AXI ID 映射”的路径图**  
这样一眼看懂为什么会有两个 ID。
