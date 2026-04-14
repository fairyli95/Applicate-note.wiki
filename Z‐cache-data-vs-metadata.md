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
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>好，这一步我给你做一版**“可以直接拿去跟设计/架构对review的硬件级框图 + 讲解”**。<br>重点是把 <strong>Z-cache / data path / compare / 同步关系</strong>一次性讲透。</p><hr><h1>🧠 Cluster 内部 Z Path 硬件级框图（核心）</h1><p><img src="https://images.openai.com/static-rsc-4/Sa92WExwYUu70u6j3uqhvcWZNjl7L4-zd3VzfCswWVlkXSYfwbZJSDoR78BbfB2fbozABlMZad90B40WwTiWPapzqVW_ChuuOuzwp-bbAmCNYb5VY5sgrTeItxnJq-1JtY3WQta0LFMX1J0Py5s1q36nCsMgh2R7mVAo--r4SPBnKo1YpQMYHtzeOjBJmqdg?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/dfIyC6Ent2J-zBxF3DKacZlVc8CydQ6Mzqrxi5PpebJgmN4lza5NUEepbwNh-MMKwxjB7aZhU2klsc6yIGSHwtuKdpEvAtXcrwp84nImAmT3UKlmFEQnfUYs-V9FfJhyXfsLLLp973d-9eKPHg8kg6cNjDjcoWZY8OImDnBTXGmDxJ9iXxKDfA6kwqgAXuq0?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/sS7JxlKAviHJ34rO1PJxJ9Ms9xQDrl2YRolvARCgEywb1nn82Ko8uvYlDDi_zT0dkKITXlNg6_9lVULs4190s0lcKORiy9JYYBzPvR1vTAAE4KYLQhiVVprwrmxwDxEl5HZ0PsO3NlgpssjnOOkLZPYN9cc6J9S-1GrpoKKzj2dSkO0V8dvVBuJoNjhpSusQ?purpose=fullsize" alt="Image"></p><p><img src="https://images.openai.com/static-rsc-4/Sa92WExwYUu70u6j3uqhvcWZNjl7L4-zd3VzfCswWVlkXSYfwbZJSDoR78BbfB2fbozABlMZad90B40WwTiWPapzqVW_ChuuOuzwp-bbAmCNYb5VY5sgrTeItxnJq-1JtY3WQta0LFMX1J0Py5s1q36nCsMgh2R7mVAo--r4SPBnKo1YpQMYHtzeOjBJmqdg?purpose=fullsize" alt="Image"></p><hr><h1>🏗️ 1️⃣ 精简版硬件框图（文字版，可直接贴PPT）</h1><pre><code class="language-text">                ┌──────────────────────────┐
                │        Rasterizer        │
                │ (生成 fragment + Z_in)   │
                └──────────┬───────────────┘
                           │
                           ▼
                ┌──────────────────────────┐
                │     Z Read Path          │
                │  (Cluster Local)         │
                │                          │
                │   ┌───────────────┐      │
                │   │ Z-Cache SRAM  │◄─────┼───┐
                │   │ (Depth Data)  │      │   │ refill
                │   └──────┬────────┘      │   │
                │          │               │   │
                │   ┌──────▼────────┐      │   │
                │   │ Metadata SRAM │      │   │
                │   │ (Hi-Z / Tag)  │      │   │
                │   └──────┬────────┘      │   │
                └──────────┼───────────────┘   │
                           ▼                   │
                  ┌────────────────┐           │
                  │  Z Compare     │           │
                  │ (Early-Z Unit) │           │
                  └──────┬─────────┘           │
                         │ pass/fail           │
            ┌────────────┴────────────┐        │
            │                         │        │
            ▼                         ▼        │
   ┌────────────────┐        (discard fragment)│
   │  Color Pipe     │                         │
   │ (Shader/Texture)│                         │
   └──────┬─────────┘                         │
          ▼                                   │
   ┌────────────────┐                         │
   │   Late-Z Unit   │◄───────────────────────┘
   │ (final check)   │
   └──────┬─────────┘
          ▼
   ┌────────────────┐
   │ Z Write Path    │
   │ (update cache)  │
   └──────┬─────────┘
          ▼
   ┌────────────────┐
   │ Depth Buffer    │ (DRAM)
   └────────────────┘
</code></pre><hr><h1>🔍 2️⃣ 关键数据流（一步一步走）</h1><hr><h2>🟢 Step 1：生成输入</h2><pre><code class="language-text">Raster → fragment：
(Z_in, pixel coord, attributes)
</code></pre><hr><h2>🟢 Step 2：Z Read Path（关键入口）</h2><pre><code class="language-text">先查 Metadata SRAM（Hi-Z）
   ↓
决定：
   是否需要读 Z-cache data
</code></pre><p>👉 两级结构：</p>
层级 | 作用
-- | --
Metadata SRAM | 快速判断（tile级）
Z-cache SRAM | 精确depth值（pixel级）

<hr><h2>🟢 Step 3：Z Compare（Early-Z核心）</h2><pre><code class="language-text">Z_in vs Z_cache_data
</code></pre><p>输出：</p><pre><code class="language-text">pass → 进入 color pipe
fail → 丢弃
</code></pre><hr><h2>🟢 Step 4：Color Pipe（被动执行）</h2><p>👉 注意：</p><pre><code class="language-text">是否执行 = 完全由 Z test 决定
</code></pre><hr><h2>🟢 Step 5：Late-Z（最终一致性保障）</h2><pre><code class="language-text">再次做 Z test（防止 hazard）
</code></pre><p>👉 有些架构：</p><ul><li><p>Early-Z + Late-Z 双保险</p></li></ul><hr><h2>🟢 Step 6：Z Write Path</h2><pre><code class="language-text">pass → 更新：
   Z-cache SRAM
   ↓
   写回 DRAM（depth buffer）
</code></pre><hr><h1>⚠️ 3️⃣ 最关键的“同步 / hazard 点”</h1><p>这部分是你case的核心👇</p><hr><h2>❗Hazard 1：Read-After-Write（RAW）</h2><pre><code class="language-text">pixel A 写Z
pixel B 马上读Z
</code></pre><p>👉 如果：</p><ul><li><p>Z-cache 没及时更新<br>→ 用旧值 ❌</p></li></ul><hr><h2>❗Hazard 2：Metadata vs Data 不一致</h2><pre><code class="language-text">metadata：tile是空的
data：其实已经有内容
</code></pre><p>👉 Early-Z：</p><ul><li><p>做错判断 → 整块错误</p></li></ul><hr><h2>❗Hazard 3：Cluster local cache 独立性</h2><pre><code class="language-text">cluster0 用自己的 Z-cache
cluster1 用自己的
</code></pre><p>👉 所以：</p><blockquote><p>❗cluster0坏 ≠ 全局坏</p></blockquote><hr><h2>❗Hazard 4：Z / Color Pipe 不同步</h2><pre><code class="language-text">Z test 用旧数据
Color pipe 用新结果
</code></pre><p>👉 直接花屏</p><hr><h1>🎯 4️⃣ 把你的case精准映射进去</h1><hr><h2>🟥 你的路径（高度还原）</h2><pre><code class="language-text">cluster0：

Z-cache SRAM（异常）
   ↓
Z compare（Early-Z）
   ↓
错误 pass/fail
   ↓
Color pipe执行错误
   ↓
花屏
</code></pre><hr><h2>🟩 关闭 Early-Z 后</h2><pre><code class="language-text">跳过 Early-Z
   ↓
进入 Color pipe
   ↓
Late-Z（可能走不同路径 / 更晚读取）
   ↓
正常
</code></pre><hr><h1>🧠 5️⃣ 为什么“Z-cache SRAM”最可疑（从结构看）</h1><p>看这个关键点：</p><pre><code class="language-text">只有 Early-Z 依赖：
   ✔ Z-cache SRAM（强依赖）
   ✔ Metadata SRAM（强依赖）
</code></pre><p>而：</p><pre><code class="language-text">Late-Z：
   ✔ 可能重新读
   ✔ 或走不同路径
</code></pre><hr><p>👉 所以：</p><blockquote><p><strong>只要 Z-cache SRAM 有问题 → Early-Z 一定先炸</strong></p></blockquote><hr><h1>🧾 6️⃣ 可以直接用的“硬件机理描述”（报告级）</h1><hr><h3>🔥 标准硬件描述</h3><blockquote><p>Within each cluster, the depth processing pipeline consists of a local Z-cache SRAM storing depth data, a metadata SRAM storing hierarchical Z information, and a Z compare unit performing depth tests. During Early-Z, incoming fragment depth is first evaluated using metadata to determine whether a full depth read is required. If needed, the depth value is fetched from the Z-cache SRAM and compared against the incoming depth.</p><p>The result of this comparison determines whether the fragment proceeds to the color pipeline. After shading, a Late-Z stage ensures correctness before updating the Z-cache and eventually writing back to the global depth buffer.</p></blockquote><hr><h3>🔥 针对你case（强定位版）</h3><blockquote><p>Since the observed corruption only occurs when Early-Z is enabled and is localized to cluster0, the failure strongly indicates a defect in the local Z-cache SRAM or its read path. Any corruption in this SRAM directly affects depth comparison results, leading to incorrect visibility decisions and rendering artifacts.</p></blockquote><hr><h1>🧠 最后一层（帮你形成“设计级直觉”）</h1><p>记住这个最本质关系：</p><pre><code class="language-text">Z-cache = “数据源”
Z compare = “裁判”
Color pipe = “执行者”
</code></pre><hr><p>👉 所以：</p><blockquote><p><strong>裁判用错数据（Z-cache错） → 判错 → 执行再正确也没用 → 一定花屏</strong></p></blockquote><hr><p>如果你下一步要更深入（非常关键一步）👇</p><p>👉 我可以帮你画一版：</p><ul><li><p><strong>“Z-cache SRAM bitcell / sense amp / ESD影响路径图”</strong></p></li><li><p>或</p></li><li><p><strong>“如何用ATE/IDDQ把cluster0 SRAM defect打实”</strong></p></li></ul><p>这一步就是从“架构定位” → “物理失效闭环”的关键。</p></body></html><!--EndFragment-->
</body>
</html>
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>很好，这一步就是把“现象分析”升级为<strong>可量产闭环的硬证据（silicon proof）</strong>。<br>目标很明确👇</p><blockquote><p>🎯 <strong>用 ATE + IDDQ + pattern，把“怀疑 Z-cache SRAM（cluster0）” → 变成“被数据证明的物理缺陷”</strong></p></blockquote><p>我按**实战FA流程（可直接执行）**给你一套方案。</p><hr><h1>🧠 一句话策略</h1><blockquote><p><strong>用“可控激励 + 电流指纹 + 空间关联”三件套，证明 cluster0 的 SRAM 存在异常导通/弱bitcell</strong></p></blockquote><hr><h1>🏗️ 1️⃣ 总体思路（FA闭环框架）</h1><pre><code class="language-text">ATE Pattern 控制访问路径
        ↓
激活/关闭 cluster0 / Z-cache
        ↓
测量 IDDQ / IDD delta
        ↓
做 A/B 对比（good vs bad / cluster0 vs others）
        ↓
建立“电流异常 ↔ cluster0 SRAM”因果关系
</code></pre><hr><h1>🔬 2️⃣ Step-by-step 实战方法</h1><hr><h2>✅ Step 1：做“功能激活隔离”（最关键前提）</h2><p>👉 目的：让电流变化<strong>只来自 cluster0</strong></p><hr><h3>方法A：限制 cluster 使用</h3><ul><li><p>只启用 cluster0</p></li><li><p>或：</p></li><li><p>只禁用 cluster0（对照组）</p></li></ul><p>👉 结果分组：</p>
模式 | cluster0 | 其他cluster
-- | -- | --
A | ON | OFF
B | OFF | ON

<hr><h2>🎯 关键对比2：cluster0 vs others</h2><pre><code class="language-text">ΔI = IDDQ(cluster0 ON) - IDDQ(cluster1 ON)
</code></pre><p>👉 如果：</p><ul><li><p>cluster0 明显更大<br>👉 <strong>直接锁定 cluster0 局部问题</strong></p></li></ul><hr><h2>🎯 关键对比3：good vs bad die</h2><pre><code class="language-text">ΔI = IDDQ(bad) - IDDQ(good)
</code></pre><p>👉 如果：</p><ul><li><p>只有 bad die 在 Early-Z pattern 下电流异常<br>👉 <strong>SRAM defect 基本坐实</strong></p></li></ul><hr><h1>⚠️ 3️⃣ SRAM defect 在 IDDQ 上的“特征信号”</h1><hr><h2>🟥 弱bitcell / leakage</h2><p>👉 表现：</p><ul><li><p>IDDQ 偏高（μA ~ mA级）</p></li><li><p>对 pattern 敏感（翻转越多越高）</p></li></ul><hr><h2>🟥 ESD 导致局部漏电</h2><p>👉 表现：</p><ul><li><p>cluster相关 pattern 才触发</p></li><li><p>静态ID就偏高</p></li></ul><hr><h2>🟥 read disturb</h2><p>👉 表现：</p><ul><li><p>多次读写后 IDDQ 上升</p></li><li><p>或随时间变化</p></li></ul><hr><h1>🧪 4️⃣ 强化验证（让结论更“硬”）</h1><hr><h2>✅ 方法1：March Test（如果有MBIST/DFT）</h2><p>经典SRAM测试：</p><pre><code class="language-text">March C- / March SS
</code></pre><p>👉 看：</p><ul><li><p>cluster0 fail bitmap</p></li></ul><hr><h2>✅ 方法2：电压扫描（Vmin）</h2><p>👉 对 SRAM 特别敏感：</p><ul><li><p>降V：</p><ul><li><p>bad die 更早fail</p></li><li><p>IDDQ异常更明显</p></li></ul></li></ul><hr><h2>✅ 方法3：温度扫描</h2><p>👉 SRAM/漏电：</p><ul><li><p>高温 → leakage ↑</p></li><li><p>问题更明显</p></li></ul><hr><h1>🔗 5️⃣ 和你之前“ESD怀疑”的闭环</h1><p>你之前提到：</p><ul><li><p>TS_VDDA / EFUSE 异常</p></li><li><p>低阻路径</p></li></ul><hr><h2>👉 现在可以这样闭环：</h2><pre><code class="language-text">ESD →
局部电源/模拟域受损 →
影响 cluster0 SRAM（Z-cache） →
读写异常 →
Early-Z 误判 →
花屏
</code></pre><hr><h2>👉 如果再加一条证据：</h2><ul><li><p>cluster0 IDDQ异常</p></li><li><p>且和 TS_VDDA leakage 有相关性</p></li></ul><p>👉 就可以写：</p><blockquote><p><strong>ESD-induced localized SRAM degradation</strong></p></blockquote><hr><h1>🧾 6️⃣ 报告里可以直接用的“打实结论”</h1><hr><h3>🔥 标准版</h3><blockquote><p>IDDQ measurements under Early-Z stress patterns show a significant current increase in failing dies compared to passing units. The increase is only observed when cluster0 is active, indicating a localized defect. Since the stress pattern specifically exercises the Z-cache read/write path, the results strongly support the presence of a defect in the Z-cache SRAM within cluster0.</p></blockquote><hr><h3>🔥 加ESD版本（更高级）</h3><blockquote><p>The abnormal IDDQ signature, combined with prior evidence of power domain anomalies, suggests a localized leakage path likely induced by ESD. This degradation impacts the stability of SRAM cells within cluster0’s Z-cache, leading to incorrect depth comparisons during Early-Z and resulting in rendering corruption.</p></blockquote><hr><h1>🧠 最后一段（最关键认知）</h1><p>👉 为什么 IDDQ 能“打实”？</p><p>因为：</p><blockquote><p><strong>逻辑错误 ≠ 电流异常</strong><br><strong>只有物理损伤（SRAM/漏电） → 才会在IDDQ体现</strong></p></blockquote><hr><h1>🚀 如果你要更进一步（强烈建议）</h1><p>我可以帮你做一版：</p><p>👉 <strong>“ATE测试程序模板（pattern + IDDQ采样点 + bin判定）”</strong><br>👉 或<br>👉 <strong>“如何把这个case变成量产 screening test（筛坏die）”</strong></p><p>这一步就从 FA → 量产质量控制了。</p></body></html><!--EndFragment-->
</body>
</html>
---
<html>
<body>
<!--StartFragment--><html><head></head><body><p>下面给你一套<strong>可直接落地的 ATE 测试程序模板</strong>，把你这个“Early-Z / cluster0 / Z-cache SRAM”问题转成<strong>可量产筛选（screening）</strong>。我按：<strong>Pattern → IDDQ采样 → 判定/分bin → 数据结构</strong>给你一整包。</p><hr><h1>🧠 一句话目标</h1><blockquote><p>用<strong>可控激励（Early-Z + cluster0）<strong>拉高缺陷SRAM的泄漏/翻转电流，再用</strong>ΔIDDQ</strong>做判定，把坏die稳定筛出来。</p></blockquote><hr><h1>🏗️ 1️⃣ 测试流程总览（ATE Flow）</h1><pre><code class="language-text">Init → 进入Test Mode
   ↓
关闭DVFS / 固定电压温度
   ↓
Case A：Early-Z OFF（baseline）
   ↓
采样 IDDQ_base
   ↓
Case B：Early-Z ON + 激活cluster0（stress）
   ↓
采样 IDDQ_stress
   ↓
计算 ΔIDDQ = stress - base
   ↓
判定 &amp; 分bin
</code></pre><hr><h1>🔬 2️⃣ Pattern 模板（可编程/可脚本化）</h1><blockquote><p>目标：<strong>高命中地激活 Z-cache SRAM 的读/写/翻转</strong></p></blockquote><hr><h2>🟢 Pattern 0：Baseline（无Z压力）</h2><pre><code class="language-text">- Early-Z：OFF
- cluster：全开（或默认）
- 渲染：低负载/固定画面（常数Z）
- 持续：T_base = 1~2 ms
</code></pre><p>👉 用来测 <strong>IDDQ_base</strong></p><hr><h2>🔴 Pattern 1：Z-Stress（主判定用）</h2><pre><code class="language-text">- Early-Z：ON
- cluster：仅 cluster0（若可控），否则保证其被优先调度
- Geometry：满屏 tile（高覆盖率）
- Depth：sweep（0 → 1）逐帧变化
- Loop：N = 200~1000 次（保证充分读写）
- 持续：T_stress = 2~5 ms
</code></pre><p>👉 强制：</p><ul><li><p>Z-cache 频繁读/写</p></li><li><p>compare 高频触发</p></li></ul><hr><h2>🟠 Pattern 2：Bit Toggle（加严）</h2><pre><code class="language-text">- Early-Z：ON
- Depth：checkerboard（0 / 1 交替）
- Loop：N = 500+
</code></pre><p>👉 强制：</p><ul><li><p>bitline 高频翻转（对弱bitcell很敏感）</p></li></ul><hr><h2>🔵 Pattern 3：Overwrite/Retention（选做）</h2><pre><code class="language-text">- Early-Z：ON
- 固定tile反复写同一Z
- 插入 idle（几十~几百µs）再读
</code></pre><p>👉 用于：</p><ul><li><p>read disturb / retention fail</p></li></ul><hr><h1>📏 3️⃣ IDDQ 采样点设计（Timing 很关键）</h1><hr><h2>⏱️ 采样时序（建议）</h2><pre><code class="language-text">[Pattern开始]
    ↓ (settle 50~100 µs)
[采样窗口打开]
    ↓ (integration 100~500 µs)
[记录IDDQ]
</code></pre><p>👉 每个Pattern<strong>至少采2~3次取均值</strong>（抗抖动）</p><hr><h2>📍 采样节点</h2><p>优先级从高到低：</p><ol><li><p><strong>Core IDDQ（必选）</strong></p></li><li><p><strong>Cluster/Shader Domain（若可分域，强烈推荐）</strong></p></li><li><p><strong>Analog/VDDA（用于和你ESD假设做相关性）</strong></p></li></ol><hr><h2>📊 关键指标</h2><pre><code class="language-text">IDDQ_base
IDDQ_stress
ΔIDDQ = IDDQ_stress - IDDQ_base
Ratio = IDDQ_stress / IDDQ_base
</code></pre><hr><h1>🎯 4️⃣ 判定逻辑（Golden Rule）</h1><hr><h2>🧪 单die判定（主规则）</h2><pre><code class="language-text">if (ΔIDDQ &gt; Th_abs) OR (Ratio &gt; Th_ratio):
    FAIL (疑似SRAM defect)
else:
    PASS
</code></pre><hr><h2>📐 阈值建议（需要用good样本标定）</h2>
指标 | 建议初值
-- | --
Th_abs | +10 ~ +50 µA（看工艺/规模）
Th_ratio | 1.2 ~ 1.5

<hr><h1>🗂️ 6️⃣ 数据记录模板（建议直接用）</h1><pre><code class="language-text">DieID
LotID
WaferID
X/Y

IDDQ_base
IDDQ_stress
ΔIDDQ
Ratio

PatternID
EarlyZ_mode
Cluster_mode

Result (Pass/Fail/Bin)
</code></pre><hr><h1>🔗 7️⃣ 和你这个case的“闭环证据链”</h1><p>当你跑完后，可以这样写结论👇</p><hr><h3>🔥 FA结论模板（强推荐）</h3><blockquote><p>Under Early-Z stress patterns, failing dies exhibit a significant increase in IDDQ compared to baseline conditions, while passing dies remain stable. The current increase is only observed when the Z-cache intensive path is activated, indicating a defect in the depth cache SRAM. Additional cluster-level isolation shows that the anomaly is localized to cluster0, confirming a localized SRAM-related defect.</p></blockquote><hr><h1>🧠 最后一条关键经验</h1><blockquote><p><strong>一定要用 ΔIDDQ，而不是绝对IDDQ</strong></p></blockquote><p>因为：</p><ul><li><p>工艺/温度/机台漂移会影响绝对值</p></li><li><p>但<strong>差值（ON vs OFF）是最干净的“结构激励响应”</strong></p></li></ul><hr><h1>🚀 如果你还想再往上一个level</h1><p>我可以帮你补两块（很值）：</p><ol><li><p>👉 <strong>如何把这个pattern嵌进现有ATE test flow（不影响UPH）</strong></p></li><li><p>👉 <strong>如何用这些数据反推“bitcell vs bitline vs sense amp”失效类型</strong></p></li></ol><p>这两步就是从“能筛坏” → “能解释为什么坏”的关键。</p></body></html><!--EndFragment-->
</body>
</html>