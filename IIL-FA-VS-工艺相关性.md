<html>
<body>
<!--StartFragment--><html><head></head><body><p>IIL（Input Leakage Current Low）失效如果让有 Fab / 工艺背景的人深入挖，其实非常适合，因为：</p><blockquote><p>🔴 IIL 往往不是“逻辑功能问题”，而是“器件/工艺/边界结构退化”的早期指纹（early indicator）</p></blockquote><p>很多时候：</p><pre><code class="language-text">功能PASS
但IIL异常
</code></pre><p>其实已经说明：</p><h1>🔴 PAD / ESD / IO boundary 存在弱退化或潜伤</h1><hr><h1>🥇 一、先统一 IIL 本质（非常关键）</h1><p>IIL 测的是：</p><h1>🔴 输入低电平时 PAD 吸入的漏电流</h1><p>典型：</p><pre><code class="language-text">VIN = 0V
measure current
</code></pre><hr><h1>🧠 本质对应：</h1><pre><code class="language-text">PAD → VDD/VSS
之间是否存在异常导通路径
</code></pre><hr><h1>🚨 二、为什么 Fab背景的人适合做</h1><p>因为：</p><p>IIL 异常很多是：</p>
类型 | 本质
-- | --
junction leakage | 工艺缺陷
STI edge leakage | layout/process
gate oxide weak path | TDDB/ESD
salicide bridge | 局部缺陷
ESD latent damage | 热损伤
contamination | fab issue

<p>输出：</p><pre><code class="language-text">future leakage degradation probability
</code></pre><hr><h1>🥇 七、非常适合研究“老化耦合”</h1><p>很多 IIL：</p><p>初始：</p><pre><code class="language-text">仅轻微超spec
</code></pre><p>后续：</p><pre><code class="language-text">BTI/HCI/ESD interaction
→ leakage rapidly increases
</code></pre><hr><h1>🧠 所以：</h1><h1>🔴 IIL 是 reliability precursor</h1><p>（可靠性前兆）</p><hr><h1>🥈 八、推荐给 Fab背景同事的任务（最有效）</h1><hr><h1>不要：</h1><pre><code class="language-text">debug某个PAD
</code></pre><hr><h1>应该：</h1><h2>✔ 建立：</h2><pre><code class="language-text">IIL vs wafer map
</code></pre><hr><h2>✔ 建立：</h2><pre><code class="language-text">IIL vs PCM correlation
</code></pre><hr><h2>✔ 建立：</h2><pre><code class="language-text">IIL drift after aging
</code></pre><hr><h2>✔ 建立：</h2><pre><code class="language-text">IIL distribution tail evolution
</code></pre><hr><h1>🥇 九、正式一点的技术方向名称（推荐）</h1><hr><h1>🔴 Process-Aware IO Leakage Reliability Analysis</h1><p>或者：</p><h1>🔴 I/O Leakage Variability and Degradation Modeling</h1><hr><h1>🧠 十、最核心的一句话</h1><blockquote><p>IIL 失效研究的重点，不是“当前漏了多少电”，而是研究“哪些工艺/结构/老化尾部更容易形成弱导通路径”；IIL 本质上是 PAD/ESD/IO boundary reliability 的早期统计指纹。</p></blockquote></body></html><!--EndFragment-->
</body>
</html>