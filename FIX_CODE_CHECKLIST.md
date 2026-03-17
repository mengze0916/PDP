# ego_processor.py 修复代码清单

## 问题概览

原始ego_processor.py中发现4个关键bug：

1. **行31-36**：acc_magnitude计算未处理NaN
2. **行42-51**：curvature计算未处理NaN  
3. **行139-140**：ego_current使用绝对坐标而非相对坐标
4. **行142-143**：sin/cos计算正确，但前面的NaN传播影响

---

## 修复步骤详解

### 修复1：处理acc_magnitude的NaN (第31-36行)

**当前代码：**
```python
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)
```

**修复后代码：**
```python
# 在计算前填充NaN
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)
```

**说明：**
- ax/ay在源parquet中100%是NaN（传感器不提供）
- 不填充会导致sqrt(NaN) = NaN
- 填充为0表示无加速度

---

### 修复2：处理curvature的NaN (第42-51行)

**当前代码：**
```python
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

**修复后代码：**
```python
# 在计算前填充NaN
ego_df['angz'] = ego_df['angz'].fillna(0)
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

**说明：**
- angz在源parquet中100%是NaN（传感器不提供）
- 不填充会导致NaN / speed = NaN
- 填充为0表示无角速度

---

### 修复3：坐标系一致性 (第139-140行)

**当前代码：**
```python
# deal with ego_current 
ego_current[0, 0] = current_ego['x'].values[0] if 'x' in current_ego.columns else 0
ego_current[0, 1] = current_ego['y'].values[0] if 'x' in current_ego.columns else 0
```

**问题：**
- 这是绝对坐标（地球坐标系）
- 但模型期望ego-centric坐标（ego在原点）
- ego_agent_past的最后一点是(0,0)，ego_current也应该是(0,0)

**修复后代码 (方案A - 推荐)：**
```python
# deal with ego_current
# ego始终相对于自身，所以位置是(0, 0)
ego_current[0, 0] = 0  # ego相对坐标：x = 0
ego_current[0, 1] = 0  # ego相对坐标：y = 0
```

**修复后代码 (方案B - 替代)：**
```python
# deal with ego_current
# 使用轨迹末尾作为当前位置（也是0,0）
ego_current[0, 0:2] = ego_past[-1, 0:2]
```

**选择建议：**
- 方案A更简洁清晰
- 方案B更显式地关联两个数组
- 功能等价（ego_past[-1] = [0, 0]）

---

## 完整修复文件模板

将以下内容应用到 `data_processing/processors/ego_processor.py`：

```python
# 在build_ego_agent_past方法中

# ... 前面的代码 ...

# 【修复1】第31-36行周围
ego_df['ax'] = ego_df['ax'].fillna(0)  # ← 新增
ego_df['ay'] = ego_df['ay'].fillna(0)  # ← 新增
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)

# ... 中间代码 ...

# 【修复2】第42-51行周围
ego_df['angz'] = ego_df['angz'].fillna(0)  # ← 新增
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)

# ... 中间代码 ...

# 【修复3】第139-140行周围
# deal with ego_current 
ego_current[0, 0] = 0  # ← 改动：改为0而非current_ego['x']
ego_current[0, 1] = 0  # ← 改动：改为0而非current_ego['y']
ego_current[0, 2] = np.cos(current_ego['yaw_rad'].values[0]) if 'yaw_rad' in current_ego.columns else 0
ego_current[0, 3] = np.sin(current_ego['yaw_rad'].values[0]) if 'yaw_rad' in current_ego.columns else 0

# ... 后面的代码 ...
```

---

## 验证修复有效性

### 修复前检查

```python
import numpy as np
from pathlib import Path

# 检查修复前的状态
npz_file = Path("data_processing/output/input_RoadClass-HighWay_0000.npz")
data = np.load(npz_file)

ego_agent_past = data['ego_agent_past']
ego_current = data['ego_current_state']

print("修复前:")
print(f"  ego_agent_past[-1]: {ego_agent_past[-1, 0:2]}")  # 应该[0, 0]
print(f"  ego_current[0]: {ego_current[0, 0:2]}")          # 现在是[225.59, -132.64]
print(f"  acc_magnitude: {ego_current[0, 5]}")              # 现在是NaN
print(f"  curvature: {ego_current[0, 6]}")                  # 现在是NaN
print(f"  cos_heading: {ego_current[0, 2]}")                # 正确

data.close()
```

**修复前输出：**
```
修复前:
  ego_agent_past[-1]: [0. 0.]
  ego_current[0]: [225.59465027 -132.64154053]
  acc_magnitude: nan
  curvature: nan
  cos_heading: 0.8418055176734924
```

### 修复后检查

```python
# 应用修复后重新生成NPZ，然后验证

print("修复后:")
print(f"  ego_agent_past[-1]: {ego_agent_past[-1, 0:2]}")  # 仍然[0, 0] ✓
print(f"  ego_current[0]: {ego_current[0, 0:2]}")          # 现在[0, 0] ✓
print(f"  acc_magnitude: {ego_current[0, 5]}")              # 现在有值，如0.0
print(f"  curvature: {ego_current[0, 6]}")                  # 现在有值，如0.0
print(f"  cos_heading: {ego_current[0, 2]}")                # 仍然正确
```

**修复后预期输出：**
```
修复后:
  ego_agent_past[-1]: [0. 0.]
  ego_current[0]: [0. 0.]
  acc_magnitude: 0.0
  curvature: 0.0
  cos_heading: 0.8418055176734924
```

---

## 修复对验证指标的影响

| 指标 | 修复前 | 修复后 | 改进 |
|-----|--------|--------|------|
| NaN数量 | 42 | 0 | ✅ 100% |
| ego_current x坐标 | 225.59 | 0 | ✅ |
| ego_current y坐标 | -132.64 | 0 | ✅ |
| acc_magnitude | NaN | 0.0 | ✅ |
| curvature | NaN | 0.0 | ✅ |
| ego自洽性 | ❌ | ✅ | ✅ |

---

## 实施清单

- [ ] 打开 `data_processing/processors/ego_processor.py`
- [ ] 定位第31-36行，在计算前添加两行fillna
- [ ] 定位第42-51行，在计算前添加一行fillna
- [ ] 定位第139-140行，将x/y值改为0
- [ ] 保存文件
- [ ] 删除旧的NPZ文件：`rm data_processing/output/*.npz`
- [ ] 重新生成NPZ：`python data_processing/main.py`
- [ ] 验证修复：运行上述验证脚本
- [ ] 运行完整数据验证：`python data_validation/validator.py`
- [ ] 检查验证通过率提升

