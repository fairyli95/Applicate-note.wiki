
在 **PCIe Root Complex (RC)** 与 **系统互连（如 CMN-600）** 集成时，必须遵守 **PCIe 的读写依赖顺序（dependency rules）**。

---

🔹1️⃣ 背景：PCIe 的顺序依赖规则

PCIe 规范定义了严格的访问顺序约束：

> **Rule:** 对同一目标地址空间的访问中，**读操作必须在先前的 posted write 完成后才能执行**。

也就是说：
- RC 端口发出的写（posted write）必须在内存侧“真正完成”后，
- 才允许 RC 端口发出的读（read request）访问返回结果。

这可以确保设备看到的内存状态一致，不会读到未完成的写入数据。

✅ **例子：**

```text
write [0x1000] = 0x55
read  [0x1000]
```
系统必须保证这两个请求在内存一致性上是有序的。

🔹2️⃣ read responses on a PCIe Root Complex slave port must be ordered...

“read responses on a PCIe Root Complex slave port must be ordered against completion of posted writes on a Root Complex master port.”

📘 含义：

当 PCIe RC 有一个 slave port（即 RC 接收来自 PCIe EP 的读请求）时，
它的 读响应（read response） 必须与 RC master port 上的已提交写（posted write）完成状态保持有序。

换句话说：

PCIe RC Slave Port 的读响应不能在 master port 上的写事务未完成之前被返回。

这是跨端口（master/slave）的依赖性顺序约束。

🔹3️⃣ If the connected interconnect does not guarantee free-flowing accesses...

“If the connected interconnect does not guarantee free-flowing accesses of reads to memory under all circumstances, then you must not use the configuration shown...”

📘 含义：

如果系统互连（如 CMN-600）不能保证：

读访问总是可以自由穿过（free-flowing），

不被 QoS、仲裁、死锁或流控机制阻塞，

那么不能使用文中提到的 ITS 与 PCIe RC 直连配置。

因为这种配置假设互连中的读路径不会被写流量阻塞，
否则可能违反 PCIe 的顺序要求。

🔹4️⃣ This also applies to the CoreLink CMN-600 Coherent Mesh Network...

“This also applies to the CoreLink CMN-600 Coherent Mesh Network if the I/O coherent Requesting Node (RN-I) is able to access the same I/O Home Node (HN-I)...”

📘 含义：

该规则同样适用于 CMN-600，如果：

I/O coherent 请求节点（RN-I）能访问到提供 PCIe RC slave port 的同一个 I/O home node（HN-I）。

💡 换句话说：

在 CMN-600 中，RN-I（如 PCIe master port）和 HN-I（如 PCIe slave port）通过同一个 home node 访问内存。
若系统没有额外的顺序隔离机制，可能会违反 PCIe 的依赖要求。

🔹5️⃣ If the ITS is configured without a bypass switch...

“If the ITS is configured without a bypass switch, then a bypass switch can still be used to provide ITS access to memory through a different interconnect port...”

📘 含义：

该段描述 ITS（Interrupt Translation Service） 模块访问内存的路径。

ITS 通常通过系统互连（CMN）访问内存（如 LPI tables、Device tables）。

如果 ITS 未配置 bypass switch，可在互连层添加外部 bypass 通路，
让 ITS 通过另一个端口访问内存，而不与 PCIe RC master port 合并。

✅ 这样做的好处：

避免 ITS 访问路径与 PCIe RC 主端口共享一条顺序依赖路径。

防止因读写依赖约束造成的死锁或顺序冲突。

🔹6️⃣ 小结：ARM 强调的核心要点

ARM 提醒 系统架构师 / SoC 集成工程师：

在设计 PCIe RC + CMN-600 + ITS 互连结构时，必须确保：

✅ PCIe RC slave port 的 read response 与 RC master port 的 posted write completion 有序。

⚠️ 若互连（如 CMN-600）可能阻塞读请求，就不能直接合并通道。

🧩 通过 bypass switch 或 独立 HN/RN 通路 确保顺序性与死锁安全。