
<img width="1248" height="722" alt="image" src="https://github.com/user-attachments/assets/1aab38ff-5810-4c88-9726-77afe908611c" />

<html>
<body>
<!--StartFragment--><html><head></head><body><p>这张图就是<strong>标准6T SRAM cell 的工作原理总览</strong>，我帮你把它从“电路 → 行为 → 失效机理（结合你现在GPU问题）”三层讲清楚👇</p><hr><h1>一、6T SRAM 结构本质（先抓核心）</h1><p>一个6T cell = <strong>2个反相器 + 2个访问管</strong></p><p>👉 组成：</p><ul><li><p><strong>PU（Pull-Up）</strong>：两个PMOS（上拉）</p></li><li><p><strong>PD（Pull-Down）</strong>：两个NMOS（下拉）</p></li><li><p><strong>PG（Pass Gate）</strong>：两个NMOS（访问管）</p></li></ul><p>👉 核心结构：</p><ul><li><p>两个反相器 <strong>交叉耦合（cross-coupled）</strong></p></li><li><p>形成一个<strong>双稳态（bistable）锁存器</strong></p></li></ul><p>👉 存储本质：</p><ul><li><p>Q = 1，Qb = 0<br>或</p></li><li><p>Q = 0，Qb = 1</p></li></ul><p>⚠️ 本质不是“电容存储”，而是<strong>正反馈锁存</strong></p><hr><h1>二、读写过程（重点，和你问题强相关）</h1><h2>1️⃣ Read（读操作）</h2><p>步骤：</p><ol><li><p>Bit / Bit# 先 <strong>预充电（precharge）到 VDD</strong></p></li><li><p>拉高 Wordline（WL）</p></li><li><p>PG 打开 → cell连接到 bitline</p></li><li><p><strong>其中一边会被轻微拉低</strong></p></li><li><p>Sense Amp 放大差分</p></li></ol><p>👉 关键点：</p><p>❗ Read 是“扰动操作”（destructive tendency）</p><p>因为：</p><ul><li><p>bitline = VDD</p></li><li><p>cell 内部节点可能是 0<br>→ 会被<strong>反向拉高</strong></p></li></ul><p>👉 所以设计必须满足：</p><pre><code>PD（下拉） &gt; PG（访问管） &gt; PU（上拉）
</code></pre><p>否则：<br>👉 <strong>read disturb → bit flip</strong></p><hr><h2>2️⃣ Write（写操作）</h2><p>步骤：</p><ol><li><p>外部驱动 Bit / Bit#（一个高一个低）</p></li><li><p>拉高 Wordline</p></li><li><p>强制覆盖 cell 内部状态</p></li></ol><p>👉 关键点：</p><ul><li><p>写入是“强驱动”</p></li><li><p>必须满足：</p></li></ul><pre><code>PG（访问管） + 外部driver &gt; PU（上拉）
</code></pre><p>否则：<br>👉 写不进去（write fail）</p><hr><h1>三、把它和你GPU问题直接关联（重点）</h1><p>你现在的现象：</p><p>✔ 规则网格<br>✔ 固定pattern<br>✔ Early-Z 才出现<br>✔ cluster0 局部</p><p>👉 这和6T SRAM失效是<strong>高度吻合的</strong></p><hr><h2>1️⃣ 最可能的失效模式</h2><h3>① Read disturb（读扰动）</h3><p>Early-Z 特点：</p><ul><li><p><strong>大量 read + conditional write</strong></p></li><li><p>并发高</p></li><li><p>bitline切换频繁</p></li></ul><p>👉 如果 cell 弱：</p><pre><code>读 → 节点被拉偏 → 翻转 or 读错
</code></pre><p>表现：</p><p>✔ 固定pattern<br>✔ tile/grid<br>✔ 局部cache</p><hr><h3>② Write failure（写失败）</h3><p>Early-Z：</p><ul><li><p>不是每次都写（conditional write）</p></li><li><p>write mask复杂</p></li></ul><p>👉 如果 write margin 不够：</p><pre><code>写0 → 实际还是1（stuck-like）
</code></pre><p>表现：</p><p>✔ 固定bit错误<br>✔ 图案规则<br>✔ 不随频率变化（你验证过）</p><hr><h3>③ Half-select disturb（非常关键）</h3><p>SRAM array里：</p><ul><li><p>同一行/列未选中的cell会被“半选中”</p></li></ul><p>Early-Z：</p><ul><li><p>access pattern 更复杂</p></li><li><p>更容易触发 half-select stress</p></li></ul><p>👉 结果：</p><p>✔ 局部bit随机错<br>✔ cluster-local问题</p><hr><h2>2️⃣ 为什么“对频率/电压不敏感”</h2><p>你已经验证：</p><ul><li><p>降频 ❌</p></li><li><p>升压 ❌</p></li></ul><p>👉 说明不是 timing violation</p><p>👉 更像：</p><p>✔ cell-level margin问题<br>✔ mismatch / aging / 局部缺陷</p><p>也就是：</p><p>👉 <strong>SRAM stability issue（而不是逻辑路径）</strong></p><hr><h1>四、结合6T模型给你一个“工程判断公式”</h1><p>你可以用这三条快速判断：</p><hr><h3>✔ 如果是 timing 问题：</h3><ul><li><p>降频 → 好转</p></li><li><p>升压 → 好转</p></li></ul><hr><h3>✔ 如果是 SRAM cell 问题：</h3><ul><li><p>pattern 固定 ✔</p></li><li><p>局部cluster ✔</p></li><li><p>与Early-Z相关 ✔</p></li><li><p>对频率不敏感 ✔</p></li></ul><p>👉 <strong>你现在完全符合这一类</strong></p><hr><h1>五、为什么 Early-Z 更容易触发</h1><p>回到6T本质：</p><p>Early-Z 会导致：</p>
行为 | 对SRAM的影响
-- | --
高频 read | read disturb ↑
conditional write | write margin ↓
stencil + depth | access pattern复杂
多pixel并发 | bitline IR drop ↑

<p>👉 本质：</p><p>❗ Early-Z = SRAM stress test</p><hr><h1>六、一句话帮你总结（可以直接写PPT）</h1><p>👉 推荐你用这一句：</p><p><strong>Early-Z path introduces high-frequency read/conditional-write access patterns to Z-cache SRAM, which significantly reduces cell stability margin and exposes latent SRAM bitcell defects (read disturb / write failure), leading to deterministic grid-like artifacts localized to specific shader clusters.</strong></p><hr><h1>七、如果你要继续深挖（建议）</h1><p>我建议你下一步做这几个验证：</p><h3>1️⃣ pattern test（非常关键）</h3><ul><li><p>0xAA / 0x55</p></li><li><p>checkerboard</p></li></ul><p>👉 看是否更容易复现</p><hr><h3>2️⃣ 降低并发（不是降频）</h3><ul><li><p>降低fragment数量</p></li><li><p>降低tile size</p></li></ul><p>👉 如果改善 → SRAM access stress</p><hr><h3>3️⃣ cluster disable</h3><ul><li><p>关 cluster0 → 是否完全恢复</p></li></ul><p>👉 坐实 local SRAM</p><hr><h3>4️⃣ 温度扫描</h3><ul><li><p>高温更容易fail？</p></li></ul><p>👉 判断是否 aging / BTI</p><hr><p>如果你愿意，我可以帮你再画一张：</p><p>👉 <strong>“SRAM read disturb / write fail / half-select”三种失效对比图（专门针对你这个case）</strong></p><p>或者帮你把这个内容整理成<strong>一页PPT（带图+结论）</strong>，可以直接去review用。</p></body></html><!--EndFragment-->
</body>
</html>

---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>给你一版可以直接塞进汇报里的 <strong>单页PPT结构</strong>。核心目标不是讲SRAM课，而是把你这个 GPU 花屏 case 收敛成一个让设计/管理都能快速接受的定位结论。</p><hr><h1>GPU Early-Z 花屏 Root Cause Analysis</h1><h2>1. Failure Phenomenon</h2><p><strong>Observed artifact</strong></p><p>✔ Fixed grid-like corruption<br>✔ Uniform spacing<br>✔ Deterministic spatial distribution<br>✔ Localized to cluster0</p><p>可配一张现象图（花屏截图）</p><p>旁边写：</p><p><strong>Characteristics indicate deterministic data corruption rather than random rendering instability</strong></p><hr><h2>2. Experimental Observations</h2><p>做成表格：</p>

Test Item | Result | Implication
-- | -- | --
Early-Z Enabled | FAIL | Error path activated
Early-Z Disabled | PASS | Fault bypassed
GPU Frequency ↓ | No improvement | Not timing-critical path
Vcore ↑ | No improvement | Not IR-drop dominant
Cluster0 only | FAIL | Localized hardware resource issue

<p>下面红字总结：</p><p><strong>Failure is strongly correlated with Early-Z dedicated local storage path</strong></p><hr><h2>3. Early-Z Data Path</h2><p>建议画这个（最关键）</p><pre><code class="language-text">Rasterizer
   ↓
Early-Z / Stencil Logic
   ↓
Z-cache SRAM
   ↓
Depth Compare
   ↓
Pass / Reject
   ↓
Shader Execution
</code></pre><p>标红：</p><p><strong>Suspected failure location: Z-cache SRAM (cluster0)</strong></p><p>旁边一句：</p><p>When Early-Z is disabled, traffic is redirected to late-Z path, bypassing the faulty local cache access.</p><hr><h2>4. 6T SRAM Failure Mechanism</h2><p>可画简版（不用太复杂）</p><h3>Read Disturb</h3><p>V_{read\ disturb} &gt; SNM_{cell}</p><p>Meaning:</p><p>Bitline coupling perturbs internal storage node</p><hr><h3>Write Failure</h3><p>I_{write} &lt; I_{PU}</p><p>Meaning:</p><p>Access transistor cannot override pull-up device</p><hr><h3>Half-select Instability</h3><p>Unselected neighboring cells experience partial disturb</p><hr><p>底部总结：</p><p><strong>These failures produce deterministic bit corruption patterns, matching observed grid artifacts</strong></p><hr><h2>5. Root Cause Inference</h2><p>建议放成“排除法”</p><h3>Excluded</h3><p>❌ Global logic bug<br>❌ Driver issue<br>❌ Timing violation<br>❌ System-level voltage instability</p><hr><h3>Supported</h3><p>✔ Cluster-local SRAM marginality<br>✔ Z-cache bitcell stability degradation<br>✔ Read disturb / conditional-write failure</p><hr><h2>6. Final Conclusion（直接念都行）</h2><p><strong>The deterministic grid corruption is most consistent with a cluster0-localized Z-cache SRAM marginality issue exposed under Early-Z read/conditional-write access patterns.</strong></p><p>小字补：</p><p>Likely mechanisms:</p><ul><li><p>Bitcell mismatch</p></li><li><p>Aging-induced stability degradation</p></li><li><p>Local SRAM array weak cell</p></li></ul><hr><h1>汇报时怎么讲（推荐话术）</h1><p>别说：</p><blockquote><p>“怀疑是SRAM坏了”</p></blockquote><p>这个太绝对。</p><p>说：</p><p><strong>Failure signature strongly indicates a localized Z-cache SRAM stability marginality, with Early-Z access pattern acting as the trigger condition.</strong></p><p>这句话比较专业，也给设计留余地。</p><hr><p>如果你要更像正式FA报告标题，可以直接用：</p><h3>Option A</h3><p><strong>Cluster0 Early-Z Z-cache Stability Marginality Analysis</strong></p><h3>Option B</h3><p><strong>Root Cause Assessment of Deterministic GPU Grid Artifact</strong></p><h3>Option C（我最推荐）</h3><p><strong>Early-Z Local Cache Marginality Induced Rendering Corruption</strong></p><p>这个放PPT第一页就挺像回事。</p></body></html><!--EndFragment-->
</body>
</html>