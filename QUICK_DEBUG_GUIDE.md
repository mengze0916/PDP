# 🚨 NPZ数据调试快速指南

**状态**: ❌ 数据验证失败 (0/11通过)  
**总问题数**: 143 (33错误, 77警告)  
**数据质量**: ⭐⭐☆☆☆ (19/100) - 不可用

---

## 📋 核心问题（按优先级）

### 🔴 P1: NaN值问题 (最严重)

**问题位置**:
```
ego_agent_past:      42 NaN (22.2%) ← 数据严重缺失
ego_current_state:   2 NaN (20.0%)  ← 位置信息缺失
neighbor_agents_past: 91-184 NaN    ← 邻居数据缺失
```

**根本原因**: 特征计算中存在除以零或无效的数据访问

**调试步骤**:

1️⃣ **检查源parquet数据**
```bash
cd /home/project/lxg/data_processing

# 查看parquet中是否有NaN
python3 << 'EOF'
import pandas as pd
import glob

parquet_files = glob.glob('output/parquet/*.parquet')[:1]
for pf in parquet_files:
    df = pd.read_parquet(pf)
    print(f"文件: {pf}")
    print(f"NaN统计:\n{df.isna().sum()}")
    print(f"总行数: {len(df)}")
    print(f"列: {df.columns.tolist()}\n")
EOF
```

2️⃣ **检查processor中的NaN产生位置**

打开 [processors/ego_processor.py](processors/ego_processor.py#L1) 找这些方法:
- `extract_agent_time_window()` ← 最可能有NaN
- `compute_features()` ← 计算特征时可能产生NaN
- 检查除以零的地方: `/` 或 `/0`

3️⃣ **添加调试日志**

在 [main_label_based.py](main_label_based.py) 中添加:
```python
# 在生成NPZ前添加
for scene in scenes:
    for sample in scene.samples:
        # 打印ego数据的NaN统计
        ego_data = extract_ego_data(sample)
        nan_count = np.isnan(ego_data).sum()
        if nan_count > 0:
            print(f"⚠️ 样本{sample.id}有{nan_count}个NaN")
```

---

### 🟡 P2: 坐标系错误 (次严重)

**问题**:
```
ego_current_state位置 = (299.04, -179.41) m   ❌
期望                  = (0, 0) m               ✅
偏差                  = 348.73 m              ❌
```

**根本原因**: 坐标变换不一致 - ego_agent_past没有被变换到原点

**调试步骤**:

1️⃣ **检查坐标变换逻辑**

打开 [main_label_based.py](main_label_based.py) 或 [processors/label_based_generator.py](processors/label_based_generator.py)

找这样的代码:
```python
# 应该有类似的操作
ego_position_t0 = ego_poses[0][:2]  # 第一个时间步的ego位置

# 所有轨迹应该相对这个位置平移
ego_agent_past = ego_agent_past - ego_position_t0
neighbor_agents_past = neighbor_agents_past - ego_position_t0
```

2️⃣ **验证修复**

添加验证检查:
```python
# 生成NPZ后验证
ego_pos_t0 = ego_agent_past[-1][:2]  # 最后一行(t=-1s)的ego位置
print(f"ego位置在t=-1: {ego_pos_t0}")  # 应该 ≈ (0, 0)

ego_pos_t0_current = ego_current_state[:2]
print(f"ego位置在t=0: {ego_pos_t0_current}")  # 应该 ≈ (0, 0)

diff = np.sqrt((ego_pos_t0 - ego_pos_t0_current).sum()**2)
assert diff < 1.0, f"位置不一致! 差异={diff:.2f}m"
```

---

### 🟡 P3: 特征计算错误 (三角函数)

**问题**:
```
sin²+cos² = 156.36  ❌ (应该 ≈ 1)
sin/cos最大值 = 12.53 ❌ (应该 [-1, 1])
```

**根本原因**: heading角度可能没有正确转换为sin/cos

**调试步骤**:

1️⃣ **查找特征计算代码**

在 [processors/ego_processor.py](processors/ego_processor.py) 中搜索:
```python
sin_heading = np.sin(heading)  # heading应该是弧度
cos_heading = np.cos(heading)
```

检查:
- ❓ heading的单位是否正确? (应该是弧度, 不是角度)
- ❓ heading是否被正确标准化?
- ❓ 有没有意外的数据转换?

2️⃣ **修复示例**

```python
# 错误示例
heading_deg = raw_heading  # 原始数据是角度(0-360)
sin_h = np.sin(heading_deg)  # ❌ 错误! 应该先转弧度
cos_h = np.cos(heading_deg)

# 正确示例
heading_deg = raw_heading
heading_rad = np.deg2rad(heading_deg)  # ✅ 转换为弧度
sin_h = np.sin(heading_rad)  # ✅ 正确
cos_h = np.cos(heading_rad)  # ✅ 正确
assert np.isclose(sin_h**2 + cos_h**2, 1.0), "约束违反!"
```

---

## 🔧 完整修复流程

### 第1步: 源数据检查 (5分钟)
```bash
cd /home/project/lxg/data_processing
python3 << 'EOF'
import pandas as pd
# 检查是否parquet中有NaN
df = pd.read_parquet('output/parquet/00000.parquet')
print("NaN分布:")
print(df.isna().sum())
print("\n数据类型:")
print(df.dtypes)
EOF
```

### 第2步: Processor调试 (15分钟)
- 打开 [processors/ego_processor.py](processors/ego_processor.py)
- 在关键方法添加日志: `print(f"NaN check: {np.isnan(data).sum()}")`
- 运行单个文件生成测试

### 第3步: 坐标系验证 (10分钟)
- 检查 [main_label_based.py](main_label_based.py) 的坐标变换
- 在生成后验证: ego位置应该是(0, 0)

### 第4步: 重新生成 (30分钟)
```bash
cd /home/project/lxg/data_processing
python main_label_based.py  # 或 main.py
```

### 第5步: 重新验证 (1分钟)
```bash
cd /home/project/lxg/data_validation
python main.py ../data_processing/output -v
```

---

## 📊 验证命令速查

### 快速验证 (全部文件)
```bash
cd /home/project/lxg/data_validation
python main.py ../data_processing/output
```

### 详细验证 (有日志)
```bash
python main.py ../data_processing/output -v
```

### HTML报告 (可视化)
```bash
python main.py ../data_processing/output --format html
# 报告在: data_validation/validation_reports/validation_report_*.html
```

### 检查特定文件
```bash
cd /home/project/lxg
python3 << 'EOF'
import numpy as np
data = np.load('data_processing/output/input_RoadClass-HighWay_0000.npz')
for key in data.files:
    arr = data[key]
    nan_count = np.isnan(arr).sum()
    print(f"{key:30s}: shape={arr.shape}, NaN={nan_count}")
EOF
```

---

## 🎯 验证成功的标志

修复完成后应该看到:
```
✅ 通过率:        100% (11/11通过)
✅ 总问题数:      0
✅ 错误:          0
✅ 警告:          0

数据质量评分:
  完整性:  ⭐⭐⭐⭐⭐ (95+/100)
  准确性:  ⭐⭐⭐⭐⭐ (95+/100)
  一致性:  ⭐⭐⭐⭐⭐ (95+/100)
  总体:    ⭐⭐⭐⭐⭐ (95+/100) ✅ 可用
```

---

## 📝 文件参考

| 文件 | 作用 | 优先级调试 |
|------|------|-----------|
| [data_processing/main_label_based.py](data_processing/main_label_based.py) | NPZ生成入口 | ⭐⭐ |
| [data_processing/processors/ego_processor.py](data_processing/processors/ego_processor.py) | ego特征提取 | ⭐⭐⭐ |
| [data_processing/processors/neighbor_processor.py](data_processing/processors/neighbor_processor.py) | 邻居特征提取 | ⭐⭐ |
| [data_processing/processors/label_based_generator.py](data_processing/processors/label_based_generator.py) | 坐标变换 | ⭐⭐⭐ |
| [data_validation/validator.py](data_validation/validator.py) | 验证器 | (无需修改) |

---

## 🆘 如果卡住了

1. **重新检查parquet数据**: 是否源数据有问题?
2. **查看原始代码**: 提交历史中是否有变更?
3. **简化测试**: 用1个文件测试而不是全部
4. **添加更多日志**: 找出NaN在哪一行产生的

---

**最后更新**: 2026-02-05  
**文档位置**: `/home/project/lxg/QUICK_DEBUG_GUIDE.md`
