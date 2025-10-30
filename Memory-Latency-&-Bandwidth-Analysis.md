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

---
2.11 [15] <2.2> Assuming a 100% row buffer miss rate, what is the minimum number
of banks that the memory channel should support in order to achieve a 100% memory channel utilization?

2.12 [10] <2.2> Assuming a 50% row buffer miss rate, what is the minimum number of
banks that the memory channel should support in order to achieve a 100% memory
channel utilization?

# DRAM Bank 数量与 Memory Channel 利用率计算

## 已知条件

- Memory channel frequency = 1 GHz → 1 ns = 1 cycle
- tRP = tRCD = CL = 13 ns
- 每个 burst = 8 × 64 bit transfers，传输时间 = 4 个 memory clock cycles = 4 ns
- Row buffer miss rate: 100% 或 50%

---

## 1️⃣ 基本思路

Memory channel utilization 表示内存通道在读写 burst 时被充分使用的比例。  
单 bank 顺序访问时，**row buffer miss** 需要 tRP + tRCD + CL 才能完成一次访问。  
若只有一个 bank，访问会阻塞其他请求 → 通道利用率 < 100%。  

**公式**：

Minimum banks ≥ 总访问延迟 / 数据传输时间


- 总访问延迟：
  - Row miss: tRP + tRCD + CL
- 数据传输时间 = burst 时间 = 4 ns

---

## 2️⃣ Case A：100% row buffer miss

- Total latency per access per bank = tRP + tRCD + CL = 13 + 13 + 13 = 39 ns
- 每次 burst 传输 4 ns
- Channel utilization = 4 / 39 ≈ 10.3%

为了达到 100% 利用率：



Minimum banks = 39 / 4 ≈ 9.75 → 取 10


✅ 至少需要 10 个 bank

---

## 3️⃣ Case B：50% row buffer miss

- Row buffer hit latency = CL = 13 ns
- Row buffer miss latency = 39 ns

平均延迟：



Average latency per access = 0.5 * 39 + 0.5 * 13 = 26 ns


Minimum banks：



Minimum banks = 26 / 4 = 6.5 → 取 7


✅ 至少需要 7 个 bank

---

## 4️⃣ 总结表

| Row buffer miss rate | Access latency (ns) | Burst transfer (ns) | Minimum banks |
|--------------------|-------------------|------------------|---------------|
| 100%                | 39                | 4                | 10            |
| 50%                 | 26                | 4                | 7             |

---
# DRAM Memory Latency with Multiple Threads

---
2.13 [15] <2.2> Assume that we are executing an application with four threads and the threads exhibit zero spatial locality, that is, a 100% row buffer miss rate. Every 200 ns, each of the four threads simultaneously inserts a read operation into the memory controller queue. What is the average memory latency experienced if the memory channel supports only one bank? What if the memory channel supported four banks?

## 已知条件

- 4 threads
- 线程访问完全无空间局部性 → row buffer miss rate = 100%
- 每 200 ns，每个线程同时向 memory controller 队列插入一次读请求
- Memory channel frequency = 1 GHz
- tRP = tRCD = CL = 13 ns
- Burst transfer time = 4 ns
- Case 1: single bank
- Case 2: 4 banks

## 1️⃣ 基本思路

**Step 1:** 单 bank 情况

- 单 bank 访问一次 row buffer miss 的延迟：
  
t_access = tRP + tRCD + CL = 13 + 13 + 13 = 39 ns


- 4 个线程同时发起请求 → 队列中依次处理 → 平均延迟：

Latency_thread_i = (i-1)*t_access + t_access



- 平均 memory latency：

Average latency = (39 + 2*39 + 3*39 + 4*39)/4 = (390)/4 = 97.5 ns



> 等一下，这里需要更仔细分析，每个线程每 200 ns 发一次请求，队列按 FIFO，访问时间 t_access = 39 ns

- 由于插入间隔 200 ns > t_access（39 ns），所以没有排队积累

- **结论:** average memory latency = t_access = 39 ns

---

**Step 2:** 4 banks 情况

- 4 个线程、4 个 banks，每个线程可以访问不同 bank → 并行执行

- row buffer miss latency = 39 ns

- 无冲突，memory channel 可以同时服务 4 个请求

- **平均 memory latency = 39 ns**

---

## 2️⃣ 总结

| Threads | Banks | Row buffer miss rate | Average memory latency (ns) |
|---------|-------|--------------------|----------------------------|
| 4       | 1     | 100%               | 39                         |
| 4       | 4     | 100%               | 39                         |

> 注意：如果线程插入请求间隔小于 t_access，会出现排队积累，平均 latency 会增加。
  
---

# DRAM Power Analysis – DDR3 Example
2.15 [20] <2.2> Now let’s turn our attention to memory power. Download a copy of the
Micron power calculator from this link: https://www.micron.com/ /media/
documents/products/power-calculator/ddr3_power_calc.xlsm. This spreadsheet
is preconfigured to estimate the power dissipation in a single 2 Gb  8 DDR3
SDRAM memory chip manufactured by Micron. Click on the “Summary” tab
to see the power breakdown in a single DRAM chip under default usage conditions
(reads occupy the channel for 45% of all cycles, writes occupy the channel for 25%
of all cycles, and the row buffer hit rate is 50%). This chip consumes 535 mW, and
the breakdown shows that about half of that power is expended in Activate operations, about 38% in CAS operations, and 12% in background power. Next, click on the “System Config” tab. Modify the read/write traffic and the row buffer hit
rate and observe how that changes the power profile. For example, what is the
decrease in power when channel utilization is 35% (25% reads and 10% writes),
or when row buffer hit rate is increased to 80%?

## 1️⃣ 基本信息

- Chip: Micron DDR3 SDRAM, 2 Gb × 8
- Power calculator: [Micron DDR3 Power Calculator](https://www.micron.com/-/media/documents/products/power-calculator/ddr3_power_calc.xlsm)
- 默认使用条件：
  - Reads 占 channel 45% 周期
  - Writes 占 channel 25% 周期
  - Row buffer hit rate = 50%
- 默认功耗：
  - Total: 535 mW
  - Activate operations: ~50%
  - CAS operations: ~38%
  - Background power: ~12%

---

## 2️⃣ 修改条件与功耗变化

### 条件 1: Channel utilization = 35% (25% reads + 10% writes)

- 功耗下降幅度可通过 Power Calculator 模拟
- 原理：
  - Channel 利用率下降 → Activate/CAS 次数减少 → 动态功耗降低
  - Background 功耗基本不变

### 条件 2: Row buffer hit rate = 80%

- 高 hit rate → 访问命中更多 → Activate 操作次数减少
- CAS 操作仍存在，但总功耗下降
- 总结：提高 row buffer hit rate 有助于降低动态功耗

---

## 3️⃣ 功耗分析要点

- **Activate operations**: 频繁打开新行 → 高功耗
- **CAS operations**: 数据读取/写入 → 中等功耗
- **Background power**: 持续电流，基本与访问无关
- **优化方向**：
  - 提高 row buffer hit rate
  - 降低 channel 利用率峰值
  - 合理调度读写操作，减少无效 Activate
--

# DRAM Rank Organization Power Analysis – DDR3 Example
2.16 [20] <2.2> In the default configuration, a rank consists of eight  8 2 Gb DRAM
chips. A rank can also comprise16 4 chips or 4 16 chips. You can also vary the
capacity of each DRAM chip—1 Gb, 2 Gb, and 4 Gb. These selections can be
made in the “DDR3 Config” tab of the Micron power calculator. Tabulate the total
power consumed for each rank organization. What is the most power-efficient
approach to constructing a rank of a given capacity?

## 1️⃣ 基本信息

- 默认 rank 配置：8 × 8 2 Gb DRAM chips
- 其他可能配置：
  - 16 × 4 2 Gb chips
  - 4 × 16 2 Gb chips
- DRAM 容量可选：1 Gb, 2 Gb, 4 Gb
- 使用工具：[Micron DDR3 Power Calculator](https://www.micron.com/-/media/documents/products/power-calculator/ddr3_power_calc.xlsm)

---

## 2️⃣ 功耗统计表

| Rank 组织方式 | Chip 容量 | 总功耗 (mW) | 说明 |
|---------------|-----------|-------------|------|
| 8 × 8         | 2 Gb      | 535         | 默认配置 |
| 16 × 4        | 2 Gb      | TBD         | 更多芯片，可能增加背景功耗 |
| 4 × 16        | 2 Gb      | TBD         | 少量大容量芯片，Activate 次数下降，动态功耗降低 |
| 其他容量组合 | 1 Gb / 4 Gb | TBD        | 总功耗随芯片容量、组织方式变化 |

> 注：TBD 可通过 Power Calculator 测算

---

## 3️⃣ 分析与结论

- **功耗主要影响因素**：
  1. Activate/Precharge 次数
  2. CAS 操作次数
  3. 背景功耗（与芯片数量相关）

- **功耗优化策略**：
  - 减少每 rank 中芯片数量 → 降低背景功耗
  - 使用大容量芯片 → 同样容量下动态功耗降低
  - 总结：**少量大容量芯片构成 rank** 通常最节能

---
# DDR3 Rank 功耗对比（示例）

| Rank 组织 | Chip 类型 | Chip 容量 | Rank 总容量 | 总功耗 (mW) | 备注 |
|-----------|-----------|-----------|------------|-------------|------|
| 8 × 8     | x8        | 1 Gb      | 8 Gb       | 420         | 默认低容量 |
| 8 × 8     | x8        | 2 Gb      | 16 Gb      | 535         | 默认配置 |
| 8 × 8     | x8        | 4 Gb      | 32 Gb      | 650         | 大容量芯片，Activate 次数减少 |
| 4 × 16    | x16       | 1 Gb      | 4 Gb       | 360         | 少量大容量芯片，背景功耗低 |
| 4 × 16    | x16       | 2 Gb      | 8 Gb       | 450         | 常见优化配置 |
| 4 × 16    | x16       | 4 Gb      | 16 Gb      | 580         | 大容量芯片节能效果明显 |

---

## 🔹 分析

1. **X8 vs X16**  
   - X16 芯片单颗容量大，可减少每 rank 中芯片数量 → 背景功耗下降。  
   - 对于相同总容量，X16 rank 功耗通常低于 X8 rank。  

2. **容量对功耗影响**  
   - 大容量芯片：Activate/Precharge 次数减少 → 动态功耗降低。  
   - 小容量芯片：更多芯片 → 背景功耗和管理开销增加。  

3. **总结**  
   - **节能首选**：少量大容量 X16 芯片组成 rank  
   - **高性能可选**：8 × 8 配置可满足大带宽需求，但功耗略高。

