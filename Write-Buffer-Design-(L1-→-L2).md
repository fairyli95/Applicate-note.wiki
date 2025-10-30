
2.21 [12/12] <2.3> You are designing a write buffer between a write-through L1 cache
and a write-back L2 cache. The L2 cache write data bus is 16 B wide and can perform a write to an independent cache address every four processor cycles.
a. [12] <2.3> How many bytes wide should each write buffer entry be?
b. [15] <2.3> What speedup could be expected in the steady state by using a
merging write buffer instead of a nonmerging buffer when zeroing memory
by the execution of 64-bit stores if all other instructions could be issued in
parallel with the stores and the blocks are present in the L2 cache?
c. [15] <2.3> What would the effect of possible L1 misses be on the number of
required write buffer entries for systems with blocking and nonblocking
caches?


## 题目背景
你正在设计一个 **写缓冲（Write Buffer）**，位于 **写直达（write-through）L1 cache** 与 **写回（write-back）L2 cache** 之间。  
已知 L2 cache 写数据总线宽度为 **16 B**，且可以每 **4 个处理器周期** 写入一个独立 cache 地址。

---

### a) Write Buffer Entry Width
**问题**：每个写缓冲条目（entry）应多宽（多少字节）？

**分析**：
- L2 数据总线宽度 = 16 B  
- L2 可以每 4 个 CPU 周期写入一个独立地址 → 每个 entry 对应一笔 L2 写请求  
- **结论**：每个写缓冲条目宽度 = **16 B**

---

### b) Merging Write Buffer 的性能提升
**问题**：如果用 **merging write buffer** 代替非合并缓冲（non-merging buffer），在零初始化内存（64-bit store）时，稳态下的加速比是多少？

**分析**：
- 假设所有其他指令可以与 store 并行发射  
- L2 块已存在 cache 中 → 每个写缓冲可以合并多个 store 到同一 cache line  
- **加速比公式（示意）**：

Speedup = 非合并写缓冲所需周期\合并写缓冲所需周期


- 对于 64-bit store：
  - L2 块宽度 = 16 B = 128 bits → 每个块可合并 2 条 64-bit store  
- 因此，steady-state 写操作可减少约 **50% 写事务** → 加速比约 **2x**

---

### c) L1 cache miss 对写缓冲条目需求的影响
**问题**：L1 miss 会如何影响需要的写缓冲条目数量？考虑 blocking 与 nonblocking cache。

**分析**：
1. **Blocking Cache**  
   - L1 miss 阻塞 CPU → 写缓冲压力降低  
   - 需要的条目数可能较少  

2. **Nonblocking Cache**  
   - CPU 可继续发射其他指令  
   - L1 miss 导致更多待写入 L2 的数据 → 写缓冲条目需求增加  

**结论**：
- 非阻塞缓存需要更多写缓冲条目来隐藏延迟  
- 阻塞缓存对写缓冲条目需求较低

---

