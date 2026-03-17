# NPZ数据验证报告

**验证时间**: 2026-02-05  
**验证工程**: `/home/project/lxg/data_validation`  
**验证对象**: `/home/project/lxg/data_processing/output` (11个NPZ文件)

## 验证结果总结

| 指标 | 结果 |
|------|------|
| **通过率** | ❌ **0.0%** (0/11文件通过) |
| **总问题数** | 143 |
| **错误数** | 33 |
| **警告数** | 77 |
| **验证耗时** | 0.08秒 |

## 问题分类统计

| 问题类别 | 数量 | 严重性 |
|---------|------|--------|
| NaN检查 | 33 | 🔴 ERROR |
| 数据统计 | 33 | 📊 INFO |
| 数值范围 | 22 | 🟡 WARNING |
| Ego一致性 | 11 | 🟡 WARNING |
| 三角函数约束 | 11 | 🟡 WARNING |
| 坐标原点 | 11 | 🟡 WARNING |
| 时序跳跃 | 11 | 🟡 WARNING |
| One-Hot编码 | 11 | 🟡 WARNING |

## 主要问题分析

### 1. 🔴 **NaN值问题** (最严重)

**问题**: 所有11个文件中都有大量NaN值

**具体情况**:
- **ego_agent_past**: 42 NaN (22.2%) ❌
- **ego_current_state**: 2 NaN (20.0%) ❌
- **neighbor_agents_past**: 91-184 NaN (0.7%-1.4%) ❌

**原因分析**:
export DISPLAY=:1NaN出现在以下特征:
- ego_current_state: 位置(x,y)和尺寸(width/length)有NaN
- neighbor_agents_past: 邻居1-4的所有时间步都是NaN，邻居0的vy特征(索引5)有NaN

**影响**: 数据缺失，不能用于模型训练

---

### 2. 🟡 **Ego位置不在原点** (次重要)

**问题**: ego_current_state的位置不是(0,0)，而是相对原点偏移349米

```
#
 ego位置 = (299.04, -179.41) m
: ego位置 ≈ (0, 0) m
j6_converter: 348.73 m ❌
```

**原因**: 坐标系转换可能有问题，邻居和自车位置计算不一致

**影响**: 违反相对坐标系假设

---

### 3. 🟡 **三角函数约束违反**

**问题**: sin²+cos² ≠ 1

- **偏差**: 最大 156.36 (应该 ≈ 1)
- **原因**: sin/cos 值异常大 (最大12.53，应该[-1,1])
- **出现**: ego_agent_past和neighbor_agents_past都有

**原因**: 可能的坐标转换或特征计算错误

---

### 4. 🟡 **速度/位置数值范围异常**

**检测到的异常**:
- sin_heading 有值 > 1.0 (最大12.53)
- yaw_rate (角速度) 有值 > 2.0 rad/s (最大4.93)
- 位置跳跃 > 5m/100ms (最大位移可能达到几十米)

---

### 5. 🟡 **sdmap_navi_features全为零**

**问题**: 100个导航点全是零

```
grep: 0
grep: 100 (100%) ❌
```

**可能原因**: 
- 导航信息提取失败
- 没有有效的导航点数据

---

## NPZ数据质量评分

```

        NPZ数据质量评分          │

 数据完整性:  ⭐⭐☆☆☆ (22/100)  │
 数据准确性:  ⭐☆☆☆☆ (10/100)  │
 数据一致性:  ⭐⭐☆☆☆ (25/100)  │

 总体评分:    ⭐⭐☆☆☆ (19/100)  │
 状态:        ❌ 不可用          │

```

---

## 需要修复的项目

### 优先级 1 (严重) - 必须修复

- [ ] **修复NaN值**: 
  - ego_agent_past中的NaN (特别是速度和加速度特征)
  - ego_current_state中的位置NaN
  - neighbor_agents_past中的邻居1-4数据

- [ ] **修复坐标系**:
  - 确保ego位置总是在原点 (0, 0)
  - 调整邻居坐标的相对位置计算

- [ ] **修复特征计算**:
  - sin/cos heading的计算 (应满足sin²+cos²=1)
  - 确保sin/cos值在[-1, 1]范围内

### 优先级 2 (重要) - 应该修复

- [ ] **导航特征**: 
  - 修复sdmap_navi_features全零的问题
  - 检查导航点提取逻辑

- [ ] **邻居数据**:
  - 检查邻居提取逻辑
  - 避免邻居数据完全缺失

### 优先级 3 (改进) - 可以改进

- [ ] **优化时序连续性**: 
  - 减少位置跳跃
  - 确保速度与位置变化一致

- [ ] **数据统计分析**: 
  - 分析数值范围是否合理
  - 检查是否有离群值

---

## 建议的修复步骤

### Step 1: 检查源数据
```python
# 检查输入的parquet文件是否有NaN
import pandas as pd
df = pd.read_parquet("parquet_dir/ego_pose.parquet")
print(f"缺失值:\n{df.isnull().sum()}")
```

### Step 2: 调试processor
- 在 `data_processing/processors/ego_processor.py` 检查:
  - `extract_agent_time_window()` 的NaN处理
  - 坐标转换逻辑
  - sin/cos计算

### Step 3: 验证转换逻辑
- 在 `label_based_generator.py` 中添加调试输出
- 跟踪NaN值的产生位置

### Step 4: 重新生成并验证
```bash
cd /home/project/lxg/data_processing
python main_label_based.py --input parquet_dir --output output

# 验证新生成的数据
cd /home/project/lxg/data_validation
python main.py ../data_processing/output
```

---

## 验证工程位置

**验证工程目录**: `/home/project/lxg/data_validation`

**快速验证命令**:
```bash
# 验证整个输出目录
python main.py ../data_processing/output

# 生成详细报告
python main.py ../data_processing/output -v

# 只生成HTML报告
python main.py ../data_processing/output --format html
```

**报告位置**: `./validation_reports/validation_report_*.{json,html,txt}`

---

## 结论

**当前状态**: ❌ **NPZ数据不可用**

11个生成的NPZ文件都存在严重问题，特别是:
1. **数据完整性差** (22.2% NaN率)
2. **坐标系错误** (self位置不在原点)
3. **特征计算有误** (sin/cos约束违反)

**建议**: 在修复上述问题之前，不应将这些NPZ文件用于模型训练。

---

**生成时间**: 2026-02-05 13:19:10 UTC  
**验证版本**: data_validation v1.0.0

