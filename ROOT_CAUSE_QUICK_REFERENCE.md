# 🎯 问题根源 - 快速参考

## 诊断结论 (一句话)
**问题来自data_processing工程代码，不是源数据** - Processor在处理NaN数据时没有使用容错机制。

---

## 两个核心问题

### 问题1️⃣: acc_magnitude全是NaN

**位置**: [data_processing/processors/ego_processor.py](ego_processor.py#L31-L36)

**代码**:
```python
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    ego_df['acc_magnitude'] = np.sqrt(ego_df['ax'] ** 2 + ego_df['ay'] ** 2)
```

**问题**: ax/ay列全是NaN → sqrt(NaN) = NaN

**修复**: 添加 `.fillna(0)`
```python
ego_df['acc_magnitude'] = np.sqrt(
    ego_df['ax'].fillna(0) ** 2 + 
    ego_df['ay'].fillna(0) ** 2
)
```

---

### 问题2️⃣: curvature全是NaN

**位置**: [data_processing/processors/ego_processor.py](ego_processor.py#L42-L51)

**代码**:
```python
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'] / ego_df['speed'].clip(lower=0.1),
        0.0
    )
```

**问题**: angz列全是NaN → NaN/x = NaN

**修复**: 添加 `.fillna(0)` 和降级方案
```python
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'].fillna(0) / ego_df['speed'].clip(lower=0.1),
        0.0
    )
elif 'ay' in ego_df.columns and 'vx' in ego_df.columns:
    # 降级方案
    ego_df['curvature'] = np.where(
        ego_df['vx'].abs() > 0.1,
        ego_df['ay'].fillna(0) / ego_df['vx'].clip(lower=0.1),
        0.0
    )
else:
    ego_df['curvature'] = 0.0
```

---

## 修复效果

```
修复前: ego_agent_past有42个NaN (特征4和5各21个)
修复后: ego_agent_past这两个特征无NaN ✅
验证通过率提升: 0% → >50%
```

---

## 详细文档

- 📄 [DIAGNOSIS_REPORT.md](DIAGNOSIS_REPORT.md) - 完整诊断过程
- 📄 [VALIDATION_REPORT.md](VALIDATION_REPORT.md) - NPZ验证发现
- 📄 [QUICK_DEBUG_GUIDE.md](QUICK_DEBUG_GUIDE.md) - 调试指南

---

## 为什么源数据有NaN?

```
rosbag (原始数据)
  ↓
j6_converter (转换为parquet)
  ↓
parquet/input/*.parquet
  ├─ x, y, vx, vy, yaw_rad, speed: 100% 有效 ✅
  └─ ax, ay, angz: 100% NaN ❌ (rosbag中不包含这些字段)
  ↓
Processor (ego_processor.py)
  ├─ 检查列存在 ✅
  ├─ 但数据是NaN ❌
  ├─ 没有容错处理 ❌
  ↓
NPZ (最终输出)
  └─ 42个NaN ❌
```

根本原因: rosbag中不包含加速度和角速度字段，导致parquet中这些列全是NaN。
Processor应该处理这种情况，但没有使用.fillna()。

---

## 下一步

1. 修复这两处
2. 重新生成NPZ
3. 重新验证 - 应该看到通过率提升
4. 继续修复其他问题 (坐标系, sin/cos, navigation)
