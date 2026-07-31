</strong> 对于SLT尤其是<strong>Burn-in后的SLT</strong>，行业通常不是简单地把Timeout无限延长，而是根据老化后的性能变化和测试目的重新设定合理阈值。</p><p>可以从几个方面考虑。</p><h3>1. 为什么老化后可能出现Overtime？</h3><p>Burn-in后，器件可能出现一些正常的性能变化，例如：</p><ul><li><p>晶体管老化（NBTI/PBTI、HCI）导致驱动能力轻微下降；</p></li><li><p>漏电增加，静态功耗上升；</p></li><li><p>在相同电压下，临界路径裕量略有减小；</p></li><li><p>如果系统有温控或DVFS，可能更容易触发降频。</p></li></ul><p>这些变化通常会带来<strong>很小的性能下降</strong>，而不是数量级的变化。</p><p>例如：</p><ul><li><p>老化前 Linpack：300 s</p></li><li><p>老化后 Linpack：310～320 s</p></li></ul><p>这种5%左右的变化是可以接受的。</p><p>如果：</p><ul><li><p>老化前：300 s</p></li><li><p>老化后：600 s</p></li></ul><p>那一般就不能简单认为是"老化正常"，而应进一步分析是否存在异常。</p><hr><h3>2. Timeout建议如何设置？</h3><p>不要采用固定值：</p><pre><code class="language-text">Timeout = 600 s
</code></pre><p>更建议采用裕量方式，例如：</p><pre><code class="language-text">Timeout = 基准时间 × (1 + 裕量)
</code></pre><p>例如：</p><ul><li><p>平均运行时间：300 s</p></li><li><p>允许波动：20%</p></li></ul><p>则：</p><pre><code class="language-text">Timeout = 360 s
</code></pre><p>而不是直接放宽到600 s或900 s。</p><hr><h3>3. Burn-in后的Timeout可以单独设置</h3><p>例如：</p>
测试阶段 | Timeout
-- | --
老化前SLT | 360 s
老化后SLT | 420 s

<p>这样既考虑了老化带来的轻微性能变化，又不会因为阈值过宽而掩盖真正的异常。</p><hr><h3>4. 对于不同测试项，策略应不同</h3><p>不同测试项对Timeout的敏感性不同：</p><ul><li><p><strong>Linpack</strong>：可适当放宽，因为性能波动会影响运行时间。</p></li><li><p><strong>SPEC2006</strong>：如果作为性能测试，可适当增加裕量。</p></li><li><p><strong>Memtester</strong>：通常不建议因老化而大幅放宽。如果Memtester明显变慢，应排查是否存在频繁重试、ECC纠错、内存训练异常等问题。</p></li><li><p><strong>Stressapptest</strong>：更关注是否出现数据错误、ECC错误、Crash等，而不是单纯运行时间。</p></li></ul><hr><h3>5. 从质量控制角度</h3><p>如果RMA或客户审核时看到：</p><blockquote><p>"老化后大量Overtime，因此统一把Timeout从600 s改为1200 s"</p></blockquote><p>客户通常会追问：</p><ul><li><p>为什么需要翻倍？</p></li><li><p>是否掩盖了老化导致的性能下降？</p></li><li><p>是否影响缺陷筛选能力？</p></li></ul><p>因此，更合理的做法是：</p><ol><li><p>统计大量正常器件老化前后的运行时间分布；</p></li><li><p>根据统计结果（如均值+3σ或95%/99%分位）重新确定Timeout；</p></li><li><p>验证新的阈值不会降低对异常器件的识别能力。</p></li></ol><p>这样既有数据支撑，也更容易通过客户审核。</p><hr><h3>结合你们目前的SLT</h3><p>你们目前运行的是 <strong>Linpack、Memtester、SPEC2006、Stressapptest</strong>。如果<strong>老化后偶尔出现Overtime</strong>，我建议先做一项分析：</p><ul><li><p>统计老化前、老化后各测试项的运行时间（至少几十到上百颗正常样品）；</p></li><li><p>计算平均值、标准差以及最大值；</p></li><li><p>再决定Timeout是否需要从例如<strong>平均值+20%<strong>调整到</strong>平均值+30%</strong>，而不是直接大幅放宽。</p></li></ul><p>这样既能避免误判正常器件，又不会因为Timeout过宽而降低SLT对性能异常和潜在失效器件的筛选能力。</p></body></html><!--EndFragment-->
</body>
</html>

---

