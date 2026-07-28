<strong>桥接（Bridge）和介质击穿（Dielectric Breakdown）是两种不同的失效机理</strong>。虽然最终都可能表现为短路或漏电增加，但形成原因、演变过程和物理特征都不同。</p><p>下面做一个对比。</p>
项目 | Bridge（桥接） | Dielectric Breakdown（介质击穿）
-- | -- | --
本质 | 导体之间出现意外导电连接 | 绝缘层失去绝缘能力
导电介质 | 金属、铜、钨、污染物等 | 原本绝缘的氧化层、ILD等
形成原因 | 制造缺陷、金属残留、铜迁移、Hillock | 电场过高、长期老化、TDDB、EOS、ESD
是否属于制造缺陷 | 大多数是 | 不一定，很多属于可靠性退化
电学表现 | 短路、高阻短路、桥接 | 漏电增加，最终可能短路
FA方法 | FIB+SEM容易观察 | TEM、电性分析更重要

<hr><h2>1. Bridge（桥接）</h2><p>例如两条Metal之间：</p><pre><code class="language-text">Metal1      Metal2

─────      ─────
</code></pre><p>正常：</p><p>中间由介质（SiO₂）隔开。</p><p>如果制造时留下：</p><pre><code class="language-text">Metal1 ███ Metal2
</code></pre><p>或者：</p><pre><code class="language-text">Metal1──Cu Stringer──Metal2
</code></pre><p>那么就是Bridge。</p><p>这里真正导电的是：</p><ul><li><p>铜</p></li><li><p>铝</p></li><li><p>钨</p></li><li><p>金属残留</p></li></ul><p><strong>不是绝缘层坏了。</strong></p><hr><h2>2. Dielectric Breakdown（介质击穿）</h2><p>例如：</p><p>Metal1</p><p>↓</p><p>SiO₂（绝缘层）</p><p>↓</p><p>Metal2</p><p>正常：</p><pre><code class="language-text">Metal

──────

SiO₂
██████

Metal
──────
</code></pre><p>长期高电压：</p><p>氧化层内部产生陷阱（Trap）</p><p>↓</p><p>Trap越来越多</p><p>↓</p><p>形成导电通道</p><p>↓</p><p>最终：</p><pre><code class="language-text">Metal

──────

SiO₂
██▒██
 ↑
 Conductive Path

Metal
──────
</code></pre><p>这里：</p><p><strong>没有金属桥。</strong></p><p>而是：</p><p>绝缘层内部形成导电路径。</p><p>这就是：</p><p>TDDB（Time Dependent Dielectric Breakdown）。</p><hr><h2>3. 两者有什么联系？</h2><p>有时候最终表现都可能是：</p><p>两条Metal之间导通。</p><p>但是：</p><h3>Bridge</h3><p>导通路径：</p><pre><code class="language-text">Metal

↓

Metal Residue

↓

Metal
</code></pre><p>真正导电的是金属。</p><hr><h3>Dielectric Breakdown</h3><p>导通路径：</p><pre><code class="language-text">Metal

↓

Damaged Oxide

↓

Metal
</code></pre><p>真正导电的是：</p><p><strong>被击穿后的氧化层。</strong></p><hr><h2>4. 在先进工艺（12 nm、7 nm）中</h2><p>如果是BEOL（后端金属互连）：</p><p>你们RMA报告里提到的：</p><ul><li><p>Metal Bridge</p></li><li><p>Via Short</p></li><li><p>Contact Bridge</p></li></ul><p>一般都属于：</p><p><strong>Bridge类制造缺陷。</strong></p><p>如果是：</p><ul><li><p>Gate Oxide Breakdown</p></li><li><p>TDDB</p></li><li><p>STI Leakage</p></li></ul><p>这些属于：</p><p><strong>介质击穿。</strong></p><hr><h2>5. FIB能区分吗？</h2><p>通常可以初步区分。</p><p>如果FIB截面看到：</p><pre><code class="language-text">Metal ███ Metal
</code></pre><p>说明：</p><p>Bridge。</p><p>如果：</p><p>结构完全正常：</p><pre><code class="language-text">Metal

SiO₂

Metal
</code></pre><p>但是：</p><p>电学已经短路。</p><p>这时：</p><p>更可能：</p><ul><li><p>Oxide Breakdown</p></li><li><p>TDDB</p></li></ul><p>需要：</p><ul><li><p>TEM</p></li><li><p>EELS</p></li><li><p>电性分析</p></li></ul><p>进一步确认。</p><hr><h2>