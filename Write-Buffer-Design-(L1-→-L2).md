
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

[12/12] <2.3> You are designing a write buffer between a write-through L1 cache
and a write-back L2 cache. The L2 cache write data bus is 16 B wide and can perform a write to an independent cache address every four processor cycles.
a. [12] <2.3> How many bytes wide should each write buffer entry be?
b. [15] <2.3> What speedup could be expected in the steady state by using a
merging write buffer instead of a nonmerging buffer when zeroing memory
by the execution of 64-bit stores if all other instructions could be issued in
parallel with the stores and the blocks are present in the L2 cache?
c. [15] <2.3> What would the effect of possible L1 misses be on the number of
required write buffer entries for systems with blocking and nonblocking
caches?

---

### 题目背景
设计一个写缓冲区，它位于 **写直达的L1缓存** 和 **写回的L2缓存** 之间。L2缓存的写数据总线宽度为 **16字节**，每4个处理器周期就可以向独立的缓存地址写入数据。

---

### 问题分析

#### **a. 每个写缓冲区条目的宽度应该是多少字节？**

**分析**：  
在这个设计中，L2缓存的写数据总线宽度为 **16字节**，这意味着每次可以通过数据总线一次性写入 **16字节** 数据。因此，为了使得写缓冲区能有效地与L2缓存交互，写缓冲区的条目宽度应当与L2缓存的写数据总线宽度一致，即每个写缓冲区条目应包含 **16字节**。

**答案**：
- 每个写缓冲区条目的宽度应该是 **16字节**。

---

#### **b. 使用合并写缓冲区而非非合并写缓冲区时，执行64位存储操作（零化内存）时，在稳定状态下可以期望的加速比是多少？**

**分析**：  
- **零化内存操作**：零化内存是通过将内存的每个64位字（8字节）设置为零来完成的。
- **合并写缓冲区**：合并写缓冲区可以将多个写操作合并成一个条目，从而减少写缓冲区中的冗余条目并提高写入效率。在这种情况下，当多个64位存储指令顺序执行时，如果没有合并，它们将分别占据多个缓冲区条目。而在合并写缓冲区中，这些64位写操作可以被合并成一个条目，从而减少了缓存的占用和总的写入延迟。

**加速比计算**：
1. **非合并缓冲区**：每个64位写操作会独占一个缓冲区条目，每个条目存储8字节。对于64位的操作，我们可能需要多个条目（每个条目只能存储一个写操作）。
2. **合并缓冲区**：多个连续的64位写操作将会合并为一个缓冲区条目，提升了数据的传输效率，减少了写入冲突和延迟。

通过合并写缓冲区，操作的吞吐量增加，因此在稳定状态下，可以期望获得加速。

**答案**：  
合并写缓冲区可能会带来 **2倍** 的加速（具体加速比取决于操作的具体情况，如多个写操作的合并效果），因为合并能够减少缓存占用并提高数据的传输效率。

---

#### **c. 对于有阻塞和无阻塞缓存的系统，L1缓存未命中的情况会如何影响所需的写缓冲区条目数？**

**分析**：
- **有阻塞缓存**：如果L1缓存未命中，处理器将被阻塞，直到数据加载完成。在此期间，写缓冲区可能需要保存更多的写操作，因为写操作会在L1缓存未命中时积压。
- **无阻塞缓存**：如果L1缓存未命中，处理器不会被阻塞，仍然可以继续发出其他写操作。在这种情况下，写缓冲区条目数的需求会相对较少，因为不会因为L1缓存未命中而导致长时间的阻塞。

**影响分析**：
- 对于 **有阻塞缓存**，L1缓存未命中时，所有待写操作都可能堆积在写缓冲区中，这会增加写缓冲区所需的条目数。随着L1缓存未命中的次数增加，写缓冲区需要容纳更多的写入数据，以免在等待期间丢失数据。
- 对于 **无阻塞缓存**，虽然L1缓存未命中，但由于处理器可以继续发出其他操作，写缓冲区的需求可能会减少一些，因为缓存未命中不会阻止数据流动。

**答案**：
- 对于 **有阻塞缓存**，L1未命中将增加写缓冲区条目数。
- 对于 **无阻塞缓存**，L1未命中对写缓冲区条目数的需求影响较小，因为处理器能够继续进行其他操作。

---

### 总结

- **a.** 每个写缓冲区条目宽度应为 **16字节**。
- **b.** 使用合并写缓冲区可能会带来 **2倍** 的加速（具体值依赖于写操作的合并效果）。
- **c.** 对于有阻塞缓存，L1未命中将增加写缓冲区条目数；对于无阻塞缓存，L1未命中对写缓冲区的影响较小。


