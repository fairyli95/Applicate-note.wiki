<html>
<body>
<!--StartFragment--><html><head></head><body><p>PAD ESD 失效如果往“工艺相关性”方向深入，其实是一个非常成熟但又很容易被低估的方向。</p><p>很多团队停留在：</p><pre><code class="language-text">ESD打坏了
</code></pre><p>但真正高价值研究是：</p><h1>🔴 “为什么某些die / 某些wafer / 某些lot 更容易 ESD weak”</h1><p>这就进入：</p><h1>🔴 ESD Robustness Variability Research</h1><p>（ESD鲁棒性离散性研究）</p><hr><h1>🥇 一、PAD ESD 失效本质是什么</h1><p>本质不是：</p><pre><code class="language-text">单纯大电流烧毁
</code></pre><p>而是：</p><h1>🔴 局部电流密度 + 热失控 + 工艺弱点耦合</h1><hr><h1>🧠 真正决定 ESD robustness 的：</h1>

因素 | 影响
-- | --
trigger uniformity | 是否均匀导通
ballast resistance | 电流均流
contact resistance | hotspot
salicide variation | 局部发热
guard ring | 电流扩散
STI corner | 电场集中

<hr><h1>🧠 目标：</h1><p>找到：</p><h1>🔴 ESD weakness proxy</h1><hr><h1>🥉 3️⃣ Aging + ESD interaction（很高级）</h1><p>很多人忽略。</p><hr><h1>实际：</h1><p>BTI / HCI 后：</p><pre><code class="language-text">trigger voltage drift
series resistance drift
</code></pre><p>会导致：</p><h1>🔴 ESD robustness下降</h1><hr><h1>🥇 六、RMA里真正常见的 ESD 情况</h1><p>很多不是：</p><pre><code class="language-text">一次大ESD直接死
</code></pre><p>而是：</p><h1>🔴 latent ESD damage（潜伤）</h1><hr><h1>特征：</h1><ul><li><p>初期PASS</p></li><li><p>leakage轻微增加</p></li><li><p>数月后 fail</p></li><li><p>aging后恶化</p></li></ul><hr><h1>🧠 本质：</h1><p>ESD造成：</p><pre><code class="language-text">partial filament
oxide damage
junction leakage
</code></pre><p>后续再老化。</p><hr><h1>🥈 七、如果做“Predictive Screening”（很有价值）</h1><p>可以建立：</p><h1>🔴 ESD Risk Scoring</h1><p>输入：</p><ul><li><p>wafer location</p></li><li><p>contact chain resistance</p></li><li><p>leakage</p></li><li><p>IO IDDQ</p></li><li><p>diode IV</p></li><li><p>aging sensor</p></li></ul><p>输出：</p><pre><code class="language-text">future ESD weakness probability
</code></pre><hr><h1>🥇 八、非常适合 Fab背景同事做的部分</h1><p>因为：</p><p>Fab人非常擅长：</p><ul><li><p>spatial pattern</p></li><li><p>PCM correlation</p></li><li><p>process drift</p></li><li><p>variability analysis</p></li></ul><hr><h1>🚨 九、真正成熟团队不会只看：</h1><pre><code class="language-text">fail sample
</code></pre><p>而是：</p><h1>🔴 fail population distribution</h1><hr><h1>🧠 十、这个方向的正式术语（推荐）</h1><p>你可以定义成：</p><h1>🔴 ESD Robustness Variability Modeling</h1><p>或者：</p><h1>🔴 Process-Aware ESD Reliability Analysis</h1><hr><h1>⚡ 十一、一句话总结</h1><blockquote><p>PAD ESD 工艺相关研究的核心，不是“ESD打坏了什么”，而是研究“为什么某些工艺尾部die更容易发生局部热点/触发异常/潜伤”，本质属于 ESD robustness variability 与 tail-risk reliability modeling。</p></blockquote></body></html><!--EndFragment-->
</body>
</html>