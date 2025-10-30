<html>
<body>
<!--StartFragment--><h3 data-start="465" data-end="502"><strong data-start="469" data-end="502">第1页：Memory Hierarchy Overview</strong></h3>
<p data-start="503" data-end="529"><strong data-start="503" data-end="510">标题：</strong> 多级存储层次结构<br data-start="519" data-end="522">
<strong data-start="522" data-end="529">内容：</strong></p>
<ul data-start="530" data-end="722">
<li data-start="530" data-end="569">
<p data-start="532" data-end="569">CPU → L1 → L2 → L3 → DRAM → Storage</p>
</li>
<li data-start="570" data-end="627">
<p data-start="572" data-end="582">延迟与带宽趋势：</p>
<ul data-start="585" data-end="627">
<li data-start="585" data-end="604">
<p data-start="587" data-end="604">延迟 ↑：几纳秒 → 几百纳秒</p>
</li>
<li data-start="607" data-end="627">
<p data-start="609" data-end="627">带宽 ↓：TB/s → GB/s</p>
</li>
</ul>
</li>
<li data-start="628" data-end="722">
<p data-start="630" data-end="722"><strong data-start="630" data-end="639">动画顺序：</strong><br>
1️⃣ L1 Cache（绿色，最左）<br data-start="661" data-end="664">
2️⃣ L2/L3 Cache（蓝色）<br data-start="685" data-end="688">
3️⃣ DRAM（浅蓝）<br data-start="702" data-end="705">
4️⃣ 带箭头的时间延伸线</p>
</li>
</ul>
<p data-start="724" data-end="733"><strong data-start="724" data-end="733">图示说明：</strong></p>
<pre class="overflow-visible!" data-start="734" data-end="836"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CPU ─▶ </span><span><span class="hljs-selector-attr">[L1 Cache 1ns]</span></span><span>
       ─▶ </span><span><span class="hljs-selector-attr">[L2 Cache 4ns]</span></span><span>
       ─▶ </span><span><span class="hljs-selector-attr">[L3 Cache 12ns]</span></span><span>
       ─▶ </span><span><span class="hljs-selector-attr">[DRAM 80ns]</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="838" data-end="841">
<h3 data-start="843" data-end="874"><strong data-start="847" data-end="874">第2页：Latency Composition</strong></h3>
<p data-start="875" data-end="904"><strong data-start="875" data-end="882">标题：</strong> DRAM 访问时序构成<br data-start="894" data-end="897">
<strong data-start="897" data-end="904">内容：</strong></p>
<ul data-start="905" data-end="1069">
<li data-start="905" data-end="1037">
<p data-start="907" data-end="922">一次 DRAM 访问典型时序：</p>
<ol data-start="925" data-end="1037">
<li data-start="925" data-end="959">
<p data-start="928" data-end="959"><strong data-start="928" data-end="947">Precharge (tRP)</strong> – 关闭上一次访问的行</p>
</li>
<li data-start="962" data-end="1006">
<p data-start="965" data-end="1006"><strong data-start="965" data-end="984">Activate (tRCD)</strong> – 打开目标行到 Row Buffer</p>
</li>
<li data-start="1009" data-end="1037">
<p data-start="1012" data-end="1037"><strong data-start="1012" data-end="1024">CAS (CL)</strong> – 选择列并输出数据</p>
</li>
</ol>
</li>
<li data-start="1038" data-end="1069">
<p data-start="1040" data-end="1069"><strong data-start="1040" data-end="1069">每阶段延时示例（tRP=tRCD=CL=13ns）</strong></p>
</li>
</ul>
<p data-start="1071" data-end="1081"><strong data-start="1071" data-end="1081">时间轴动画：</strong></p>
<pre class="overflow-visible!" data-start="1082" data-end="1158"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-selector-attr">[Precharge 13ns]</span></span><span> → </span><span><span class="hljs-selector-attr">[Activate 13ns]</span></span><span> → </span><span><span class="hljs-selector-attr">[CAS 13ns + 4ns*4 (data burst)]</span></span><span>
</span></span></code></div></div></pre>
<ul data-start="1160" data-end="1217">
<li data-start="1160" data-end="1179">
<p data-start="1162" data-end="1179"><strong data-start="1162" data-end="1171">总延时约：</strong> ~65ns</p>
</li>
<li data-start="1180" data-end="1217">
<p data-start="1182" data-end="1217"><strong data-start="1182" data-end="1193">Row hit</strong> → 跳过 tRP+tRCD，仅 CL 延时</p>
</li>
</ul>
<hr data-start="1219" data-end="1222">
<h3 data-start="1224" data-end="1258"><strong data-start="1228" data-end="1258">第3页：Command Timing Diagram</strong></h3>
<p data-start="1259" data-end="1292"><strong data-start="1259" data-end="1266">标题：</strong> DRAM 指令与数据输出时间线<br data-start="1282" data-end="1285">
<strong data-start="1285" data-end="1292">图表：</strong></p>
<ul data-start="1293" data-end="1424">
<li data-start="1293" data-end="1307">
<p data-start="1295" data-end="1307">横轴：时间 (ns)</p>
</li>
<li data-start="1308" data-end="1326">
<p data-start="1310" data-end="1326">纵轴：命令信号 + 数据通道</p>
</li>
<li data-start="1327" data-end="1403">
<p data-start="1329" data-end="1334">分层标注：</p>
<ul data-start="1337" data-end="1403">
<li data-start="1337" data-end="1354">
<p data-start="1339" data-end="1354">Precharge (灰色区)</p>
</li>
<li data-start="1357" data-end="1373">
<p data-start="1359" data-end="1373">Activate (蓝色区)</p>
</li>
<li data-start="1376" data-end="1403">
<p data-start="1378" data-end="1403">CAS / Data Transfer (浅蓝区)</p>
</li>
</ul>
</li>
<li data-start="1404" data-end="1424">
<p data-start="1406" data-end="1424">数据传输区标注为“双沿 burst”</p>
</li>
</ul>
<p data-start="1426" data-end="1433"><strong data-start="1426" data-end="1433">注解：</strong></p>
<blockquote data-start="1434" data-end="1479">
<p data-start="1436" data-end="1479">tRP, tRCD, CL 顺序决定单次访问延迟；不同 Bank 并行可隐藏部分延迟。</p>
</blockquote>
<hr data-start="1481" data-end="1484">
<h3 data-start="1486" data-end="1527"><strong data-start="1490" data-end="1527">第4页：Row Hit / Row Miss Comparison</strong></h3>
<p data-start="1528" data-end="1557"><strong data-start="1528" data-end="1535">标题：</strong> 行命中与未命中延迟对比<br data-start="1547" data-end="1550">
<strong data-start="1550" data-end="1557">图表：</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
访问类型 | 时序阶段 | 总延迟(ns)
-- | -- | --
Row Hit | CL + 传输 | ≈ 20 ns
Row Miss | tRP + tRCD + CL + 传输 | ≈ 65 ns

</div></div>
<p data-start="1706" data-end="1713"><strong data-start="1706" data-end="1713">说明：</strong></p>
<ul data-start="1714" data-end="1809">
<li data-start="1714" data-end="1743">
<p data-start="1716" data-end="1743">Row Hit → 数据已在 Row Buffer</p>
</li>
<li data-start="1744" data-end="1809">
<p data-start="1746" data-end="1809">Row Miss → 需重新开行（带来tRP+tRCD延迟）<br data-start="1776" data-end="1779">
<strong data-start="1779" data-end="1786">动画：</strong> 行缓冲区高亮切换，Miss 时闪烁重开新行。</p>
</li>
</ul>
<hr data-start="1811" data-end="1814">
<h3 data-start="1816" data-end="1852"><strong data-start="1820" data-end="1852">第5页：Parallel Bank Scheduling</strong></h3>
<p data-start="1853" data-end="1884"><strong data-start="1853" data-end="1860">标题：</strong> 多 Bank 并行调度机制<br data-start="1874" data-end="1877">
<strong data-start="1877" data-end="1884">内容：</strong></p>
<ul data-start="1885" data-end="2081">
<li data-start="1885" data-end="1968">
<p data-start="1887" data-end="1909">控制器可在不同 Bank 间交错发命令：</p>
<blockquote data-start="1912" data-end="1968">
<p data-start="1914" data-end="1968">“While Bank0 waiting for tRCD, Bank1 can issue CAS.”</p>
</blockquote>
</li>
<li data-start="1969" data-end="1988">
<p data-start="1971" data-end="1988">提升带宽，隐藏单Bank延迟。</p>
</li>
<li data-start="1989" data-end="2060">
<p data-start="1991" data-end="1998"><strong data-start="1991" data-end="1998">图示：</strong></p>
<ul data-start="2001" data-end="2060">
<li data-start="2001" data-end="2031">
<p data-start="2003" data-end="2031">Bank0：Precharge → Activate</p>
</li>
<li data-start="2034" data-end="2060">
<p data-start="2036" data-end="2060">Bank1：CAS → Data Burst</p>
</li>
</ul>
</li>
<li data-start="2061" data-end="2081">
<p data-start="2063" data-end="2081"><strong data-start="2063" data-end="2070">动画：</strong> 多条时间轴并行移动。</p>
</li>
</ul>
<hr data-start="2083" data-end="2086">
<h3 data-start="2088" data-end="2133"><strong data-start="2092" data-end="2133">第6页：Average Memory Access Time (AMAT)</strong></h3>
<p data-start="2134" data-end="2160"><strong data-start="2134" data-end="2141">标题：</strong> 平均内存访问时间<br data-start="2150" data-end="2153">
<strong data-start="2153" data-end="2160">公式：</strong></p>
<blockquote data-start="2161" data-end="2205">
<p data-start="2163" data-end="2205">AMAT = Hit time + Miss rate × Miss penalty</p>
</blockquote>
<p data-start="2207" data-end="2216"><strong data-start="2207" data-end="2216">示例计算：</strong></p>
<pre class="overflow-visible!" data-start="2217" data-end="2373"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Hit </span><span><span class="hljs-title function_">time</span></span><span> </span><span><span class="hljs-params">(L1)</span></span><span>: 1ns
Miss </span><span><span class="hljs-title function_">rate</span></span><span> </span><span><span class="hljs-params">(L1)</span></span><span>: </span><span><span class="hljs-number">5</span></span><span>%
Miss </span><span><span class="hljs-title function_">penalty</span></span><span> </span><span><span class="hljs-params">(L2)</span></span><span>: 4ns
Miss </span><span><span class="hljs-title function_">rate</span></span><span> </span><span><span class="hljs-params">(L2)</span></span><span>: </span><span><span class="hljs-number">10</span></span><span>%
Miss </span><span><span class="hljs-title function_">penalty</span></span><span> </span><span><span class="hljs-params">(DRAM)</span></span><span>: 80ns
→ AMAT ≈ </span><span><span class="hljs-number">1</span></span><span> + </span><span><span class="hljs-number">0.05</span></span><span>×</span><span><span class="hljs-number">4</span></span><span> + </span><span><span class="hljs-number">0.05</span></span><span>×</span><span><span class="hljs-number">0.1</span></span><span>×</span><span><span class="hljs-number">80</span></span><span> = </span><span><span class="hljs-number">1.</span></span><span>9ns
</span></span></code></div></div></pre>
<p data-start="2375" data-end="2382"><strong data-start="2375" data-end="2382">结论：</strong></p>
<ul data-start="2383" data-end="2429">
<li data-start="2383" data-end="2429">
<p data-start="2385" data-end="2429">减少 Miss penalty（通过更大Cache或并行DRAM）比单纯提高频率更有效。</p>
</li>
</ul>
<hr data-start="2431" data-end="2434">
<h3 data-start="2436" data-end="2468"><strong data-start="2440" data-end="2468">第7页：Latency vs Bandwidth</strong></h3>
<p data-start="2469" data-end="2495"><strong data-start="2469" data-end="2476">标题：</strong> 延迟与带宽的平衡<br data-start="2485" data-end="2488">
<strong data-start="2488" data-end="2495">图表：</strong></p>
<ul data-start="2496" data-end="2571">
<li data-start="2496" data-end="2505">
<p data-start="2498" data-end="2505">横轴：时间</p>
</li>
<li data-start="2506" data-end="2519">
<p data-start="2508" data-end="2519">纵轴：数据传输速率</p>
</li>
<li data-start="2520" data-end="2571">
<p data-start="2522" data-end="2527">两条曲线：</p>
<ul data-start="2530" data-end="2571">
<li data-start="2530" data-end="2545">
<p data-start="2532" data-end="2545">延迟受限区（前期启动时间）</p>
</li>
<li data-start="2548" data-end="2571">
<p data-start="2550" data-end="2571">带宽饱和区（burst steady阶段）</p>
</li>
</ul>
</li>
</ul>
<p data-start="2573" data-end="2580"><strong data-start="2573" data-end="2580">要点：</strong></p>
<ul data-start="2581" data-end="2626">
<li data-start="2581" data-end="2606">
<p data-start="2583" data-end="2606">DRAM 吞吐取决于 burst 持续时间</p>
</li>
<li data-start="2607" data-end="2626">
<p data-start="2609" data-end="2626">延迟决定响应速度；带宽决定持续吞吐</p>
</li>
</ul>
<hr data-start="2628" data-end="2631">
<h3 data-start="2633" data-end="2648"><strong data-start="2637" data-end="2648">第8页：总结页</strong></h3>
<p data-start="2649" data-end="2823"><strong data-start="2649" data-end="2656">标题：</strong> Key Takeaways<br data-start="2670" data-end="2673">
✅ DRAM latency = tRP + tRCD + CL + transfer time<br data-start="2721" data-end="2724">
✅ Row hit → 快速访问；Row miss → 大幅延迟<br data-start="2756" data-end="2759">
✅ 多 Bank 调度隐藏延迟<br data-start="2774" data-end="2777">
✅ 提升带宽需考虑命令重叠与总线利用率<br data-start="2796" data-end="2799">
✅ Cache 命中率直接决定有效 AMAT</p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h3 data-start="204" data-end="241"><strong data-start="208" data-end="241">第1页：Memory Hierarchy Overview</strong></h3>
<p data-start="242" data-end="256"><strong data-start="242" data-end="256">图：多级存储层次结构</strong></p>
<pre class="overflow-visible!" data-start="257" data-end="401"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>CPU
 │
 ▼
[</span><span><span class="hljs-meta">L1 Cache</span></span><span>]──</span><span><span class="hljs-number">1</span></span><span>ns──►
[</span><span><span class="hljs-meta">L2 Cache</span></span><span>]────</span><span><span class="hljs-number">4</span></span><span>ns────►
[</span><span><span class="hljs-meta">L3 Cache</span></span><span>]────────</span><span><span class="hljs-number">12</span></span><span>ns────────►
[</span><span><span class="hljs-meta">DRAM</span></span><span>]─────────────────────</span><span><span class="hljs-number">80</span></span><span>ns────────────────────►
</span></span></code></div></div></pre>
<ul data-start="402" data-end="466">
<li data-start="402" data-end="416">
<p data-start="404" data-end="416">箭头长度代表访问延迟</p>
</li>
<li data-start="417" data-end="466">
<p data-start="419" data-end="424">色块：</p>
<ul data-start="427" data-end="466">
<li data-start="427" data-end="437">
<p data-start="429" data-end="437">L1（绿色）</p>
</li>
<li data-start="440" data-end="453">
<p data-start="442" data-end="453">L2/L3（蓝色）</p>
</li>
<li data-start="456" data-end="466">
<p data-start="458" data-end="466">DRAM（浅蓝）</p>
</li>
</ul>
</li>
</ul>
<p data-start="468" data-end="475"><strong data-start="468" data-end="475">要点：</strong></p>
<ul data-start="476" data-end="526">
<li data-start="476" data-end="493">
<p data-start="478" data-end="493">延迟：几纳秒 → 几百纳秒</p>
</li>
<li data-start="494" data-end="512">
<p data-start="496" data-end="512">带宽：TB/s → GB/s</p>
</li>
<li data-start="513" data-end="526">
<p data-start="515" data-end="526">动画：自左向右依次出现</p>
</li>
</ul>
<hr data-start="528" data-end="531">
<h3 data-start="533" data-end="563"><strong data-start="537" data-end="563">第2页：DRAM Access Timing</strong></h3>
<p data-start="564" data-end="582"><strong data-start="564" data-end="582">图：典型 DRAM 时序流程</strong></p>
<pre class="overflow-visible!" data-start="583" data-end="997"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>|&lt;----- tRP ----</span><span><span class="hljs-punctuation">-&gt;</span></span><span>|&lt;----- tRCD ----</span><span><span class="hljs-punctuation">-&gt;</span></span><span>|&lt;----- CL ----</span><span><span class="hljs-punctuation">-&gt;</span></span><span>|&lt;--- </span><span><span class="hljs-title function_ invoke__">Burst</span></span><span> (</span><span><span class="hljs-number">4</span></span><span> cycles) --</span><span><span class="hljs-punctuation">-&gt;</span></span><span>|

Precharge      Activate          </span><span><span class="hljs-title function_ invoke__">CAS</span></span><span>(Read)            Data Transfer
 ────────┬───────────────┬───────────────┬───────────────────────────────▶ 时间
         │               │               │
         │               │               └─► 第</span><span><span class="hljs-number">1</span></span><span>个数据</span><span><span class="hljs-number">64</span></span><span>bit输出
         │               └─► 行缓冲区建立(Row Buffer Active)
         └─► 上一行关闭完成
</span></span></code></div></div></pre>
<ul data-start="999" data-end="1121">
<li data-start="999" data-end="1029">
<p data-start="1001" data-end="1029"><strong data-start="1001" data-end="1027">tRP = tRCD = CL = 13ns</strong></p>
</li>
<li data-start="1030" data-end="1056">
<p data-start="1032" data-end="1056"><strong data-start="1032" data-end="1056">Burst 4ns × 4 = 16ns</strong></p>
</li>
<li data-start="1057" data-end="1091">
<p data-start="1059" data-end="1091">总延迟 ≈ 13 + 13 + 13 + 16 = 55ns</p>
</li>
<li data-start="1092" data-end="1121">
<p data-start="1094" data-end="1121">动画：每阶段逐步高亮，最后burst区闪动表示数据传输</p>
</li>
</ul>
<hr data-start="1123" data-end="1126">
<h3 data-start="1128" data-end="1169"><strong data-start="1132" data-end="1169">第3页：Row Hit / Row Miss Comparison</strong></h3>
<p data-start="1170" data-end="1177"><strong data-start="1170" data-end="1177">表格：</strong></p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
类型 | 步骤 | 访问时序 | 延迟(ns)
-- | -- | -- | --
Row Hit | 仅 CAS + Data | CL + 传输 | ~20
Row Miss | Precharge + Activate + CAS + Data | tRP + tRCD + CL + 传输 | ~65

</div></div>
<p data-start="1377" data-end="1386"><strong data-start="1377" data-end="1386">图示草图：</strong></p>
<pre class="overflow-visible!" data-start="1387" data-end="1484"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-type">Row</span></span><span> Hit:
</span><span><span class="hljs-type">Row</span></span><span> Buffer 已激活 → CAS → Data </span><span><span class="hljs-keyword">Out</span></span><span> (快速)

</span><span><span class="hljs-type">Row</span></span><span> Miss:
关闭旧行 → 激活新行 → CAS → Data </span><span><span class="hljs-keyword">Out</span></span><span> (慢)
</span></span></code></div></div></pre>
<hr data-start="1486" data-end="1489">
<h3 data-start="1491" data-end="1527"><strong data-start="1495" data-end="1527">第4页：Parallel Bank Scheduling</strong></h3>
<p data-start="1528" data-end="1537"><strong data-start="1528" data-end="1537">图示草图：</strong></p>
<pre class="overflow-visible!" data-start="1538" data-end="1794"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>时间 →
┌──────────────────────────────────────────────┐
│ Bank0 │ Precharge | Activate | </span><span><span class="hljs-built_in">CAS</span></span><span> | Data   │
│ Bank1 │            Precharge | Activate | </span><span><span class="hljs-built_in">CAS</span></span><span>│
│ Bank2 │                     Precharge | ...  │
└──────────────────────────────────────────────┘
</span></span></code></div></div></pre>
<p data-start="1795" data-end="1802"><strong data-start="1795" data-end="1802">说明：</strong></p>
<ul data-start="1803" data-end="1843">
<li data-start="1803" data-end="1833">
<p data-start="1805" data-end="1833">多 Bank 交错发命令 → 隐藏单 Bank 延迟</p>
</li>
<li data-start="1834" data-end="1843">
<p data-start="1836" data-end="1843">提升总带宽</p>
</li>
</ul>
<hr data-start="1845" data-end="1848">
<h3 data-start="1850" data-end="1895"><strong data-start="1854" data-end="1895">第5页：Average Memory Access Time (AMAT)</strong></h3>
<p data-start="1896" data-end="1903"><strong data-start="1896" data-end="1903">公式：</strong></p>
<blockquote data-start="1904" data-end="1948">
<p data-start="1906" data-end="1948">AMAT = Hit time + Miss rate × Miss penalty</p>
</blockquote>
<p data-start="1950" data-end="1959"><strong data-start="1950" data-end="1959">计算示例：</strong></p>
<pre class="overflow-visible!" data-start="1960" data-end="2105"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Hit </span><span><span class="hljs-title function_">time</span></span><span><span class="hljs-params">(L1)</span></span><span>=1ns
Miss </span><span><span class="hljs-title function_">rate</span></span><span><span class="hljs-params">(L1)</span></span><span>=</span><span><span class="hljs-number">5</span></span><span>%
Miss </span><span><span class="hljs-title function_">penalty</span></span><span><span class="hljs-params">(L2)</span></span><span>=4ns
Miss </span><span><span class="hljs-title function_">rate</span></span><span><span class="hljs-params">(L2)</span></span><span>=</span><span><span class="hljs-number">10</span></span><span>%
Miss </span><span><span class="hljs-title function_">penalty</span></span><span><span class="hljs-params">(DRAM)</span></span><span>=80</span><span><span class="hljs-type">ns</span></span><span>

</span><span><span class="hljs-variable">AMAT</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-number">1</span></span><span> + </span><span><span class="hljs-number">0.05</span></span><span>×</span><span><span class="hljs-number">4</span></span><span> + </span><span><span class="hljs-number">0.05</span></span><span>×</span><span><span class="hljs-number">0.1</span></span><span>×</span><span><span class="hljs-number">80</span></span><span> = </span><span><span class="hljs-number">1.</span></span><span>9ns
</span></span></code></div></div></pre>
<p data-start="2107" data-end="2116"><strong data-start="2107" data-end="2116">图表草图：</strong></p>
<pre class="overflow-visible!" data-start="2117" data-end="2294"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span><span class="hljs-code">        ┌─────┐
        │L1   │
        └──┬──┘
           ▼
        ┌─────┐
        │L2   │
        └──┬──┘
           ▼
        ┌─────┐
        │DRAM │
        └─────┘
</span></span></span></code></div></div></pre>
<p data-start="2295" data-end="2321">每层箭头标注 Miss rate × Penalty</p>
<hr data-start="2323" data-end="2326">
<h3 data-start="2328" data-end="2360"><strong data-start="2332" data-end="2360">第6页：Latency vs Bandwidth</strong></h3>
<p data-start="2361" data-end="2376"><strong data-start="2361" data-end="2376">图：延迟与带宽关系曲线</strong></p>
<pre class="overflow-visible!" data-start="2377" data-end="2541"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Data Rate ↑
│         ╱￣￣￣￣￣￣￣￣￣ plateau (Bandwidth Saturation)
│       ╱
│     ╱
│   ╱  latency-dominant region
│ ╱
└──────────────────► </span><span><span class="hljs-keyword">Access</span></span><span> Size / </span><span><span class="hljs-type">Time</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2543" data-end="2550"><strong data-start="2543" data-end="2550">要点：</strong></p>
<ul data-start="2551" data-end="2596">
<li data-start="2551" data-end="2565">
<p data-start="2553" data-end="2565">小访问 → 延迟主导</p>
</li>
<li data-start="2566" data-end="2580">
<p data-start="2568" data-end="2580">大访问 → 带宽饱和</p>
</li>
<li data-start="2581" data-end="2596">
<p data-start="2583" data-end="2596">动画：两条曲线动态绘出</p>
</li>
</ul>
<hr data-start="2598" data-end="2601">
<h3 data-start="2603" data-end="2628"><strong data-start="2607" data-end="2628">第7页：Key Takeaways</strong></h3>
<p data-start="2629" data-end="2763">✅ DRAM latency = tRP + tRCD + CL + transfer time<br data-start="2677" data-end="2680">
✅ Row hit 快，Row miss 慢<br data-start="2702" data-end="2705">
✅ 多 Bank 调度提升吞吐<br data-start="2720" data-end="2723">
✅ Cache 命中率直接影响 AMAT<br data-start="2743" data-end="2746">
✅ 延迟 ≠ 带宽；需综合优化</p>
<!--EndFragment-->
</body>
</html>


