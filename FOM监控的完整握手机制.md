<html>
<body>
<!--StartFragment--><html><head></head><body><p></p>
<h2>🔍 FOM监控的完整握手机制</h2>
<h3>📊 寄存器关系图</h3>
<pre><code>PCS层                PHY层               测量结果
  ↓                   ↓                    ↓
RX_PCS_IN    →    RX_ADAPT_ACK    →    RX_ADAPT_FOM
(0x300F)           (0x301A)            (0x301B)
  ↓                   ↓                    ↓
控制请求           确认响应              FOM值输出
</code></pre>
<hr>
<h2>1️⃣ <strong>RAWLANEN_DIG_PCS_XF_RX_PCS_IN (0x300F)</strong></h2>
<h3>功能说明</h3>
<p>这是<strong>PCS→PHY的控制信号监控寄存器</strong>，显示PCS层当前发给PHY的控制命令。</p>
<h3>关键字段与FOM的关系</h3>

Bit | 字段 | 功能 | 与FOM的关系
-- | -- | -- | --
12 | ADAPT_CONT | 连续自适应使能 | ✅ 控制是否持续测量FOM
11 | ADAPT_REQ | 自适应请求 | ✅ 触发FOM测量的请求信号
13 | OFFCAN_CONT | 偏移消除连续模式 | 间接影响FOM质量
14 | RESET | RX复位 | FOM测量时应为0
15 | RX2TX_PAR_LB_EN | 并行环回使能 | Loopback模式影响


<hr>
<h2>🎯 DPPM最佳实践</h2>
<h3>正确的FOM读取流程</h3>
<pre><code>✅ 推荐方法：
1. 设置 ADAPT_REQ = 1
2. 轮询 ADAPT_ACK，等待=1
3. 读取 FOM值
4. 验证 FOM值合理性（非0，非255）
5. 清除 ADAPT_REQ = 0

❌ 错误方法：
1. 直接读FOM值
   → 可能是旧值
   → 可能是无效值
   → DPPM误判
</code></pre>
<h3>FOM无效值的判断</h3>
<pre><code class="language-python">def is_fom_valid(fom, adapt_ack, adapt_req):
    # 检查1: 握手信号
    if adapt_ack == 0 or adapt_req == 0:
        return False, "Handshake incomplete"
    
    # 检查2: FOM范围
    if fom == 0:
        return False, "FOM is zero (measurement error)"
    
    if fom == 255:
        return False, "FOM is saturated (possible overflow)"
    
    # 检查3: 合理性（根据经验值）
    if fom &lt; 50:
        return False, "FOM too low (likely invalid)"
    
    return True, "Valid"
</code></pre>
<hr>
<h2>✅ 总结</h2>
<p><strong>您的发现完全正确！</strong> 这两个寄存器是FOM监控的<strong>握手机制核心</strong>：</p>
<ol>
<li>
<p><strong>0x300F (RX_PCS_IN)</strong> - 监控测量请求状态</p>
<ul>
<li>Bit[11] ADAPT_REQ - 触发测量</li>
<li>Bit[12] ADAPT_CONT - 连续测量模式</li>
</ul>
</li>
<li>
<p><strong>0x301A (RX_ADAPT_ACK)</strong> - 确认测量完成</p>
<ul>
<li>Bit[0] RX_ADAPT_ACK - FOM值有效指示</li>
</ul>
</li>
</ol>
<p><strong>DPPM监控必须：</strong></p>
<ul>
<li>✅ 检查这两个寄存器的握手状态</li>
<li>✅ 确保FOM值是有效的最新测量结果</li>
<li>✅ 避免读到旧值或无效值导致误判</li>
</ul>
<p>我来更新Excel，添加这两个关键的FOM控制/状态寄存器！</p></body></html><!--EndFragment-->
</body>
</html>

def monitor_fom_continuous(lane_id, duration):
    # 使能连续测量
    write_reg(RX_PCS_IN_OVRD, ADAPT_CONT=1)
    
    fom_history = []
    for t in range(duration):
        # 等待更新完成
        wait_for_adapt_ack()
        
        # 读取当前FOM
        fom = read_reg(RX_ADAPT_FOM)
        fom_history.append((t, fom))
        
        sleep(100ms)
    
    # 关闭连续测量
    write_reg(RX_PCS_IN_OVRD, ADAPT_CONT=0)
    
    return fom_history
```

---

## ⚠️ 这两个寄存器为什么重要？

### 1. **验证FOM有效性**

| 检查项 | 寄存器 | 正常状态 | 异常表现 |
|--------|--------|----------|----------|
| 请求已发起 | RX_PCS_IN[11] | =1 | =0（未请求） |
| 应答已返回 | RX_ADAPT_ACK[0] | =1 | =0（未完成） |
| FOM值有效 | 两者都=1 | 可读取 | 数据无效 |

**DPPM陷阱：**
- ❌ 直接读FOM不检查握手 → 可能读到旧值或无效值
- ✅ 先检查ADAPT_ACK=1 → 确保FOM是最新测量结果

### 2. **诊断FOM测量失败**

| 故障现象 | 可能原因 | 诊断方法 |
|----------|----------|----------|
| ADAPT_ACK长时间=0 | 均衡器不收敛 | 检查RX均衡参数是否饱和 |
| FOM=0或异常值 | 测量电路故障 | 检查ADAPT_REQ是否正确设置 |
| FOM值剧烈跳变 | 链路不稳定 | 查看CDR Lock状态 |

### 3. **区分真实失效 vs 测量错误**
```
情况A：FOM低 + ADAPT_ACK=1
→ 真实的眼图质量差 → Fail

情况B：FOM低 + ADAPT_ACK=0
→ 测量未完成/无效 → 重测

情况C：FOM低 + ADAPT_REQ=0
→ 未发起测量 → 软件错误
```

---

## 📊 更新Excel的建议

### 应该在FOM章节添加这两个寄存器

**建议结构：**

| 序号 | 地址 | 寄存器 | 功能 | DPPM用途 | RMA价值 |
|------|------|--------|------|----------|---------|
| 1 | 0x2(N*2+0)1b | RX_ADAPT_FOM | FOM值输出 | P0，<180 Fail | 最高 |
| 2 | **0x2(N*2+0)0F** | **RX_PCS_IN** | **测量请求状态** | **P0，验证请求** | **高** |
| 3 | **0x2(N*2+0)1A** | **RX_ADAPT_ACK** | **测量完成确认** | **P0，验证有效性** | **最高** |
| 4 | 0x2(N*2+1)0c | RX_ADAPT_MM_FOM | Mission-Mode FOM | P1 | 中 |
| 5 | 0x2(N*2+1)0d | RX_ADAPT_STARTUP_FOM | Startup FOM | P1 | 中 |

---

## 🎯 DPPM最佳实践

### 正确的FOM读取流程
```
✅ 推荐方法：
1. 设置 ADAPT_REQ = 1
2. 轮询 ADAPT_ACK，等待=1
3. 读取 FOM值
4. 验证 FOM值合理性（非0，非255）
5. 清除 ADAPT_REQ = 0

❌ 错误方法：
1. 直接读FOM值
   → 可能是旧值
   → 可能是无效值
   → DPPM误判

