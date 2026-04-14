<html>
<body>
<!--StartFragment--><html><head></head><body><p>这个问题问得非常关键 👍<br>很多 GPU 失效分析里，<strong>Z-cache data vs metadata</strong>没分清，就很容易误判 root cause。</p><p>我给你用<strong>工程视角 + 失效定位视角</strong>讲清楚👇</p><hr><h1>🧠 一句话核心区别</h1><blockquote><p><strong>Z-cache SRAM（data）= 存“深度值本身”</strong><br><strong>Metadata SRAM = 存“这些深度值的压缩/摘要/状态信息”</strong></p></blockquote><hr><h1>🏗️ 1️⃣ Z-cache SRAM（Data）是什么？</h1><p>👉 本质就是：</p><blockquote><p><strong>真正的 depth buffer（Z 值）存储</strong></p></blockquote><hr><h2>📦 存的内容</h2><p>每个 pixel / sample 的：</p><ul><li><p>Z value（深度值）</p><ul><li><p>16-bit / 24-bit / 32-bit</p></li></ul></li><li><p>MSAA 情况下：多sample depth</p></li></ul><hr><h2>📍 作用</h2><p>用于：</p><ul><li><p>Early-Z compare（核心）</p></li><li><p>Late-Z compare</p></li><li><p>Depth write-back</p></li></ul><p>👉 这是<strong>真正参与比较的数据</strong></p><hr><h2>🔬 举例</h2><pre><code class="language-text">Pixel A depth = 0.35
Pixel B depth = 0.60
</code></pre><p>Early-Z 做：</p><pre><code class="language-text">0.35 &lt; 0.60 → pass
</code></pre><p>👉 这里用的就是 <strong>data SRAM</strong></p><hr><h2>❗如果它坏了会怎样？</h2><p>👉 直接影响判断：</p><ul><li><p>本该 pass → fail</p></li><li><p>本该 fail → pass</p></li></ul><p>👉 表现：</p><ul><li><p>花屏（最典型）</p></li><li><p>错误遮挡关系</p></li><li><p>tile/block 错误</p></li></ul><hr><h1>🧠 2️⃣ Metadata SRAM 是什么？</h1><p>👉 本质：</p><blockquote><p><strong>对一块 depth 数据的“摘要信息”</strong></p></blockquote><p>用于加速 Early-Z（Hi-Z / Z compression）</p><hr><h2>📦 存的内容（常见）</h2><p>以 tile（比如 8x8 / 16x16）为单位：</p><ul><li><p>min depth（最小值）</p></li><li><p>max depth（最大值）</p></li><li><p>compression tag（压缩模式）</p></li><li><p>clear / fast-clear 标志</p></li><li><p>valid bit</p></li></ul><hr><h2>📍 作用</h2><p>👉 Early-Z 不会每次都读完整 depth data<br>而是：</p><h3>先看 metadata（快）</h3><pre><code class="language-text">Tile minZ = 0.8
incoming Z = 0.3
</code></pre><p>→ 直接 reject（不用读data）</p><hr><h3>再决定是否读 data</h3><p>👉 metadata 是“快速裁决器”</p><hr><h2>🔬 举例</h2><h3>正常情况：</h3><pre><code class="language-text">Tile minZ = 0.2
Tile maxZ = 0.9
</code></pre><p>incoming Z = 0.5<br>→ 需要读 data 再判断</p><hr><h3>metadata 错误：</h3><pre><code class="language-text">Tile minZ = 0.9（错了）
</code></pre><p>incoming Z = 0.5<br>→ 被错误 reject ❌</p><hr><h2>❗如果 metadata 坏了会怎样？</h2><p>👉 特点很鲜明：</p><ul><li><p>大块区域错误（tile级）</p></li><li><p>不是随机pixel</p></li><li><p>跟scene/深度分布相关</p></li></ul><hr><h1>⚔️ 3️⃣ Data vs Metadata —— 本质区别</h1>

维度 | Z-cache Data SRAM | Metadata SRAM
-- | -- | --
存储粒度 | pixel级 | tile/block级
存储内容 | 真正的 depth值 | min/max/压缩信息
是否参与最终判断 | ✅ 直接参与 | ❌ 只做“快速筛选”
出错影响 | 局部pixel错误（花屏） | 大块区域错误
是否被Late-Z使用 | ✅ 是 | ❌ 否
Early-Z依赖程度 | 高 | 非常高

<hr><h2>✅ 方法3：固定深度输入</h2><ul><li><p>constant depth</p></li><li><p>或线性渐变</p></li></ul><p>👉 metadata 错通常更“规律”</p><hr><h1>🧾 6️⃣ 结合你case的判断</h1><p>基于你目前信息：</p><ul><li><p>cluster0 局部</p></li><li><p>花屏（不是整tile）</p></li><li><p>不受频率/电压影响</p></li><li><p>Early-Z 相关</p></li></ul><hr><h2>🎯 我的判断（很明确）</h2><p>👉 更偏：</p><blockquote><p>🟥 <strong>Z-cache Data SRAM（主存）问题</strong></p></blockquote><p>而不是：</p><blockquote><p>🟧 metadata SRAM</p></blockquote><hr><h1>🧠 一句话帮你记住</h1><blockquote><p><strong>Data SRAM 决定“值对不对”</strong><br><strong>Metadata 决定“要不要看这个值”</strong></p></blockquote><hr><h1></p></body></html><!--EndFragment-->
</body>
</html>
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>这一段你如果能讲清楚，基本就是<strong>GPU渲染/失效分析的核心能力</strong>了。<br>我按<strong>数据流（谁先谁后）+ 每一步在干什么 + 出错会怎样</strong>给你串成一条完整链路👇</p><hr><h1>🧠 一句话总览（先建立全局感）</h1><blockquote><p><strong>Depth buffer / Z-cache 提供“深度数据” → Z test 做“可见性判断” → 决定是否进入 color pipe → 最终写回 framebuffer，同时更新 depth</strong></p></blockquote><hr><h1>🏗️ 1️⃣ 整体数据流（Pipeline）</h1><pre><code class="language-text">Geometry
   ↓
Raster（生成fragment）
   ↓
【Early-Z】
   ↓
Fragment Shader（Color pipe）
   ↓
【Late-Z】
   ↓
Color Write（Framebuffer）
</code></pre><p>👉 关键模块插在这里：</p><pre><code class="language-text">         ┌──────────────┐
         │ Z cache SRAM │  ←（Depth buffer局部缓存）
         └─────┬────────┘
               ↓
        Z test compare
               ↓
   pass → Color pipe
   fail → 丢弃
</code></pre><hr><h1>🔍 2️⃣ 模块逐个拆解 + 数据流关系</h1><hr><h2>① Depth Buffer 读写（全局存储）</h2><p>👉 本质：</p><blockquote><p>存“每个pixel当前最前面的深度”</p></blockquote><hr><h3>📥 Read（读取）</h3><p>发生在：</p><ul><li><p>Early-Z</p></li><li><p>Late-Z</p></li></ul><p>来源：</p><ul><li><p>DRAM（慢）</p></li><li><p>或 Z-cache（快）</p></li></ul><hr><h3>📤 Write（写回）</h3><p>发生在：</p><ul><li><p>Late-Z pass 之后</p></li></ul><pre><code class="language-text">新pixel更近 → 更新depth buffer
</code></pre><hr><h3>🔗 与其他模块关系</h3>
模块 | 关系
-- | --
Z cache | depth buffer 的 cache
Z test | 用它做比较
Color pipe | 由 Z test 决定是否执行

<hr><h2>④ Color pipe（Fragment Shader）</h2><p>👉 做什么：</p><ul><li><p>纹理采样</p></li><li><p>光照计算</p></li><li><p>输出颜色</p></li></ul><hr><h3>❗关键点</h3><p>👉 它是否执行，完全由 Z test 决定：</p><pre><code class="language-text">Z test fail → 根本不会执行
</code></pre><hr><h3>🔗 和 Z pipe 的关系</h3><p>👉 并行但受控：</p><ul><li><p>Early-Z：先判断 → 再执行 color</p></li><li><p>Late-Z：先执行 color → 再判断</p></li></ul><hr><h2>⑤ Color pipe 与 Z pipe 同步（最容易出问题的点）</h2><p>👉 这是很多花屏的根因之一</p><hr><h2>🧠 两种模式</h2><hr><h3>🔵 Early-Z（你case关键）</h3><pre><code class="language-text">Z test → pass → 才执行 shader
</code></pre><p>👉 优点：</p><ul><li><p>省算力</p></li></ul><p>👉 风险：</p><ul><li><p><strong>完全依赖 Z-cache 数据正确性</strong></p></li></ul><hr><h3>🟢 Late-Z</h3><pre><code class="language-text">先 shader → 再 Z test
</code></pre><p>👉 更安全（但慢）</p><hr><h2>⚠️ 同步/一致性问题</h2><h3>关键问题：</h3><p>👉 Z pipe 和 Color pipe 是并行的</p><p>可能出现：</p><hr><h3>❗问题1：Z 还没更新</h3><pre><code class="language-text">Z-cache 旧值 → 错误判断
</code></pre><hr><h3>❗问题2：读写冲突（RAW hazard）</h3><pre><code class="language-text">pixel A 写Z
pixel B 读Z（还没更新）
</code></pre><hr><h3>❗问题3：tile切换/flush不完整</h3><pre><code class="language-text">Z-cache 没flush → 用了脏数据
</code></pre><hr><h1>🔗 3️⃣ 把四个模块串起来（完整机理）</h1><hr><h2>✅ 正常流程（Early-Z）</h2><pre><code class="language-text">1️⃣ Raster 生成 fragment（带Z）

2️⃣ 从 Z-cache 读 stored Z

3️⃣ Z test compare
   - pass → 继续
   - fail → 丢弃

4️⃣ pass 的 fragment 进入 Color pipe

5️⃣ 输出 color

6️⃣ Late-Z（或合并）
   → 更新 Z-cache

7️⃣ Z-cache → 写回 depth buffer（DRAM）
</code></pre><hr><h2>❌ 出问题路径（对应你case）</h2><hr><h3>🟥 情况1：Z-cache SRAM 错</h3><pre><code class="language-text">stored Z = 错误值
→ Z test 错
→ 错误pixel被绘制/丢弃
→ 花屏
</code></pre><hr><h3>🟥 情况2：Z / Color 不同步</h3><pre><code class="language-text">Z test 用旧值
Color 用新数据
→ 不一致
→ 花屏
</code></pre><hr><h3>🟥 情况3：metadata 错</h3><pre><code class="language-text">tile 被错误跳过
→ 整块异常
</code></pre><hr><h1>🎯 4️⃣ 用你的case映射（非常关键）</h1><p>你现在：</p><ul><li><p>关闭 Early-Z → 正常</p></li><li><p>cluster0 花屏</p></li></ul><hr><h2>👉 数据流解释</h2><pre><code class="language-text">Early-Z ON：

Z-cache(cluster0) → 错误数据
→ Z test 错
→ color错误
→ 花屏
</code></pre><hr><pre><code class="language-text">Early-Z OFF：

跳过 Early-Z
→ 使用 Late-Z（可能重新读/不同路径）
→ 正常
</code></pre><hr><p>👉 核心结论：</p><blockquote><p>❗问题发生在<br><strong>Z-cache → Z test → Early-Z 这条链路</strong></p></blockquote><hr><h1>🧾 5️⃣ 可以写进报告的“机理描述”（直接可用）</h1><hr><h3>🔥 标准版（推荐）</h3><blockquote><p>The rendering pipeline relies on depth data fetched from the local Z-cache SRAM within each cluster. During Early-Z, the incoming fragment depth is compared against the cached depth value to determine visibility before executing the fragment shader. If the comparison passes, the fragment proceeds to the color pipeline; otherwise, it is discarded.</p><p>The Z-cache is updated upon successful depth tests and later written back to the global depth buffer. Therefore, correctness of Z-cache data and synchronization between Z and color pipelines are critical. Any corruption in Z-cache SRAM or inconsistency between Z and color pipelines can lead to incorrect visibility decisions, resulting in rendering artifacts such as block corruption.</p></blockquote><hr><h3>🔥 针对你case加强版</h3><blockquote><p>In this case, the corruption is isolated to cluster0 and only occurs when Early-Z is enabled, indicating that the issue originates from the Z-cache or its associated data path within that cluster. Since Early-Z relies heavily on accurate depth data from the Z-cache, any defect in the SRAM or read path can directly lead to incorrect depth comparisons and visible rendering artifacts.</p></blockquote><hr><h1>🧠 最后一层总结（帮你建立直觉）</h1><p>👉 记住这个链条：</p><pre><code class="language-text">Z-cache（存数据） 
   ↓
Z test（做判断）
   ↓
Color pipe（执行与否）
   ↓
最终画面
</code></pre><hr><p>👉 所以：</p><blockquote><p><strong>只要 Z-cache 数据错 → 整个可见性判断全错 → 一定花屏</strong></p></blockquote><hr><p>如果你下一步想更狠一点：</p><p>👉 我可以帮你画一张<br><strong>“cluster内部Z-cache / data path / compare logic 的硬件级框图”</strong></p><p>那张图是直接可以拿去跟设计对review的。</p></body></html><!--EndFragment-->
</body>
</html>