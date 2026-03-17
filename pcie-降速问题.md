```
#!/bin/bash
# PCIe网卡降速问题一键修复脚本

BDF="00:07.0"  # 替换为您的网卡BDF地址

echo "=== PCIe网卡降速修复 ==="
echo "设备: $BDF"

# 读取当前配置
current=$(setpci -s $BDF 0x8a8.l)
echo "当前GEN3_EQ_CONTROL: $current"

# 计算优化值
# Bit 30: SUPPORT_FINITE_EQ = 1
# Bit 29:27: EQ_REQ_NUM = 7
# Bit 24: FOM_INC_INITIAL = 1  
# Bit 23:8: PSET_REQ_VEC = 0x7FF (评估所有Preset)
# Bit 4: PHASE23_EXIT_MODE = 1 (超时不降速)
# Bit 3:0: FB_MODE = 1 (FOM模式)
# = 0x4E7FFF11

optimized="4E7FFF11"

echo "写入优化配置: $optimized"
setpci -s $BDF 0x8a8.l=$optimized

# 验证写入
verify=$(setpci -s $BDF 0x8a8.l)
echo "验证写入结果: $verify"

# 重训练Link
echo "触发Link重训练..."
echo 1 > /sys/bus/pci/devices/0000:$BDF/remove
sleep 1
echo 1 > /sys/bus/pci/rescan
sleep 2

# 检查结果
echo "=== 修复结果 ==="
lspci -s $BDF -vv | grep -E 'LnkCap|LnkSta'

echo ""
echo "如果看到 'Speed 8GT/s' 或更高，且不再有'downgraded'，则修复成功！"
```

### **解码说明：0x4E7FFF11**
```
0x4E7FFF11 = 0100 1110 0111 1111 1111 1111 0001 0001
             │││  │││  │                       │   │
             │││  │││  │                       │   └── Bit[3:0]=0x1 (FOM模式)
             │││  │││  │                       └────── Bit[4]=1 (超时进Phase3)
             │││  │││  └───────────────────────────── Bit[23:8]=0x7FF (所有Preset)
             │││  ││└──────────────────────────────── Bit[24]=1 (含初始评估)
             │││  │└───────────────────────────────── Bit[27]=1
             │││  └────────────────────────────────── Bit[28]=1
             ││└───────────────────────────────────── Bit[29]=1  ─┐
             │└────────────────────────────────────── Bit[30]=1   ├─ EQ_REQ_NUM=7
             └─────────────────────────────────────── Bit[31]=0  ─┘

### **一键配置命令**

# 读取当前值
current=$(setpci -s 00:07.0 0x8a8.l)

# 写入优化值
setpci -s 00:07.0 0x8a8.l=4E7FFF11

# 重训练Link
echo 1 > /sys/bus/pci/devices/0000\:00\:07.0/reset

# 验证
lspci -s 00:07.0 -vv | grep LnkSta
```
---
