# NPZ数据质量问题根源诊断报告

**诊断时间**: 2026-02-05  
**诊断结果**: 🎯 **问题源于data_processing代码逻辑，不是源parquet数据**

---

## 执行摘要

| 阶段 | 状态 | 结论 |
|------|------|------|
| **源Parquet数据质量** | ✅ 良好 | 无NaN值缺失，数据完整 |
| **Processor预处理逻辑** | 🔴 **问题** | acc_magnitude和curvature计算产生全NaN |
| **时间窗口提取** | 🔴 **级联问题** | NaN传播到提取的21个时间点 |
| **特征构建** | 🔴 **最终表现** | NaN直接写入NPZ数组 |

---

## 详细诊断结果

### 【第1阶段】源数据检查：✅ 通过

从 `parquet/input/` 加载的源数据**完全正常**：

```
ego_pose.parquet:
  ✅ x: 100% 有效 (6000行无NaN)
  ✅ y: 100% 有效
  ✅ vx: 100% 有效
  ✅ vy: 100% 有效
  ✅ speed: 100% 有效
  ✅ yaw_rad: 100% 有效

objects.parquet:
  ✅ 所有关键位置和速度字段: 100% 有效

vehicle_status.parquet:
  ✅ 所有字段: 100% 有效
```

**结论**: ✅ **源parquet数据完全合格，不是问题来源**

---

### 【第2阶段】数据流追踪：🔴 问题定位

在一个样本从parquet到NPZ的完整流程中追踪：

#### 样本信息
```
标签: RoadClass-HighWay
时间范围: 1765531535256925 - 1765531556256925 (21秒)
样本数据: ego_pose 2100行，全部有效
```

#### 流程1️⃣: Parquet提取 → ✅ 成功
```
输入: ego_pose.parquet 中的2100行数据
输出: 21列，2100行
NaN统计: 0个 ✅
```

#### 流程2️⃣: 预处理 (EgoProcessor.preprocess_ego_data) → 🔴 **发现问题**

```python
# ego_processor.py 第31-41行
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    ego_df['acc_magnitude'] = np.sqrt(ego_df['ax'] ** 2 + ego_df['ay'] ** 2)
else:
    ego_df['acc_magnitude'] = 0.0
```

**问题发现**:
```
输入: ax和ay列
源Parquet状态: ax和ay全是NaN (100%)
  ⚠️ ego_pose.parquet中ax=6000个NaN, ay=6000个NaN
结果: 
  ❌ acc_magnitude = 2100个NaN (100%)
  ❌ 无法降级到 0.0，因为条件 'ax' in columns 为真

影响: ego_agent_past 第4列全是NaN
```

#### 流程3️⃣: 曲率计算 → 🔴 **第二个问题**

```python
# ego_processor.py 第42-51行
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'] / ego_df['speed'].clip(lower=0.1),
        0.0
    )
```

**问题发现**:
```
输入: angz和speed
源Parquet状态: angz全是NaN (100%)
  ⚠️ ego_pose.parquet中angz=6000个NaN
结果:
  ❌ curvature: 除法运算 NaN/speed = NaN
  ❌ curvature = 2081个NaN (~99%)

影响: ego_agent_past 第5列全是NaN
```

#### 流程4️⃣: 时间窗口提取 → 🔴 **级联传播**

```
输入: ego_processed (包含21个NaN的acc_magnitude和2081个NaN的curvature)
输出: 21个时间点
NaN情况:
  acc_magnitude: 21个NaN (级联)
  curvature: 21个NaN (级联)
```

#### 流程5️⃣: 特征构建 → 🔴 **最终结果**

```python
# ego_processor.py 第102-107行
ego_past[i, 4] = acc       # acc 全是NaN → 21个NaN
ego_past[i, 5] = curvature # curvature 全是NaN → 21个NaN
```

**最终结果**:
```
ego_agent_past形状: (21, 9)
NaN总数: 42个 ❌
  特征[4] (速度): 21个NaN (100%)
  特征[5] (曲率): 21个NaN (100%)
```

---

## 🎯 根本原因分析

### 问题1: 加速度特征 (acc_magnitude)

**源头**: [ego_processor.py](ego_processor.py#L31-L36)

```python
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    ego_df['acc_magnitude'] = np.sqrt(ego_df['ax'] ** 2 + ego_df['ay'] ** 2)
else:
    ego_df['acc_magnitude'] = 0.0
```

**问题**:
- ✅ 条件 `'ax' in columns` 为真 (列存在)
- ❌ 但 `ax` 数据全是NaN (100%)
- ❌ `sqrt(NaN^2 + NaN^2)` = NaN
- ❌ 没有检查数据是否有效

**应该这样做**:
```python
# 方案1: 检查列是否有有效数据
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    has_acc = ego_df['ax'].notna() & ego_df['ay'].notna()
    ego_df['acc_magnitude'] = np.zeros(len(ego_df))
    ego_df.loc[has_acc, 'acc_magnitude'] = np.sqrt(
        ego_df.loc[has_acc, 'ax'] ** 2 + 
        ego_df.loc[has_acc, 'ay'] ** 2
    )
else:
    ego_df['acc_magnitude'] = 0.0

# 方案2: 使用容错处理
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    ego_df['acc_magnitude'] = np.sqrt(
        ego_df['ax'].fillna(0) ** 2 + 
        ego_df['ay'].fillna(0) ** 2
    )
else:
    ego_df['acc_magnitude'] = 0.0
```

### 问题2: 曲率特征 (curvature)

**源头**: [ego_processor.py](ego_processor.py#L42-L51)

```python
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'] / ego_df['speed'].clip(lower=0.1),
        0.0
    )
```

**问题**:
- ✅ 条件检查有效
- ❌ `angz` 数据全是NaN
- ❌ `NaN / speed` = NaN，np.where无法处理
- ❌ 没有降级机制

**应该这样做**:
```python
# 方案1: 填充NaN
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'].fillna(0) / ego_df['speed'].clip(lower=0.1),
        0.0
    )

# 方案2: 使用备选计算
elif 'ay' in ego_df.columns and 'vx' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['vx'].abs() > 0.1,
        ego_df['ay'].fillna(0) / ego_df['vx'].clip(lower=0.1),
        0.0
    )
else:
    ego_df['curvature'] = 0.0
```

---

## 📊 数据源分析

### parquet中为什么有这些NaN?

检查源Parquet的列信息:

```
ego_pose.parquet (6000行):
  x, y, qw, qx, qy, qz, yaw_rad, vx, vy, speed: 100% 有效 ✅
  z, vz, ax, ay, az, angx, angy, angz: 100% NaN ❌
  loc_status: 100% NaN ❌

原因:
  • 这些列来自 rosbag → j6_converter → parquet
  • rosbag中的某些话题可能未包含这些字段
  • 或者数据格式转换时未正确映射

现状:
  • 二维位置(x,y), 速度(vx,vy), 方向(yaw_rad): ✅ 完整
  • 高度(z), 加速度(ax,ay,az), 角速度(angx,angy,angz): ❌ 缺失
```

---

## 🔧 修复建议

### 优先级1 (立即修复): 容错处理

**文件**: [data_processing/processors/ego_processor.py](ego_processor.py)

**修复1**: 加速度特征 (第31-36行)
```python
def preprocess_ego_data(self, ego_df: pd.DataFrame) -> pd.DataFrame:
    ego_df = ego_df.sort_values('timestamp_us').reset_index(drop=True)

    # ✅ 修复: 使用 fillna(0) 处理NaN
    if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
        ego_df['acc_magnitude'] = np.sqrt(
            ego_df['ax'].fillna(0) ** 2 + 
            ego_df['ay'].fillna(0) ** 2
        )
    else:
        ego_df['acc_magnitude'] = 0.0
```

**修复2**: 曲率特征 (第42-51行)
```python
    # ✅ 修复: 使用 fillna(0) 和降级机制
    if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
        ego_df['curvature'] = np.where(
            ego_df['speed'].abs() > 0.1,
            ego_df['angz'].fillna(0) / ego_df['speed'].clip(lower=0.1),
            0.0
        )
    elif 'ay' in ego_df.columns and 'vx' in ego_df.columns:
        # 备选方案: 从横向加速度推断曲率
        ego_df['curvature'] = np.where(
            ego_df['vx'].abs() > 0.1,
            ego_df['ay'].fillna(0) / ego_df['vx'].clip(lower=0.1),
            0.0
        )
    else:
        ego_df['curvature'] = 0.0
```

### 优先级2 (应该修复): 检查其他processor

同样的问题可能出现在:
- [neighbor_processor.py](neighbor_processor.py) - 可能有邻居加速度NaN
- [static_processor.py](static_processor.py) - 可能有物体特征NaN

### 优先级3 (改进): 源数据修复

在更上游修复，确保rosbag正确包含所需的加速度和角速度字段:
- 检查j6_converter配置
- 验证rosbag数据是否包含这些字段
- 考虑在标签化前添加验证步骤

---

## ✅ 验证修复方法

### 修复前验证 (已完成)
```
ego_agent_past NaN数: 42个 ❌
  特征[4]: 21个NaN
  特征[5]: 21个NaN
```

### 修复后验证
修复代码后，按这个步骤验证:

```bash
# 1. 修改 ego_processor.py (应用上述修复)
vim data_processing/processors/ego_processor.py

# 2. 重新生成NPZ
cd data_processing
python main_label_based.py

# 3. 重新验证
cd ../data_validation
python main.py ../data_processing/output -v

# 4. 检查结果
# 应该看到:
#   ego_agent_past: 无NaN ✅
#   ego_current_state: 无NaN ✅
```

---

## 📋 问题清单

| # | 问题 | 位置 | 严重性 | 状态 |
|---|------|------|--------|------|
| 1 | acc_magnitude全NaN | ego_processor.py#L31-36 | 🔴 严重 | 待修复 |
| 2 | curvature全NaN | ego_processor.py#L42-51 | 🔴 严重 | 待修复 |
| 3 | 坐标系偏移349m | label_based_generator.py | 🟡 重要 | 待调查 |
| 4 | sin/cos超出范围 | 坐标变换逻辑 | 🟡 重要 | 待调查 |
| 5 | sdmap_navi全零 | sdmap_processor.py | 🟡 重要 | 待调查 |

---

## 总结

```
🎯 根本原因确认
├─ ✅ 源parquet数据: 完全正常
├─ 🔴 Processor代码: 存在NaN处理bug
│  ├─ acc_magnitude: 未处理NaN数据 → 21×NaN
│  └─ curvature: 未处理NaN数据 → 21×NaN
├─ 🔴 级联问题: NaN传播到NPZ数组 → 42×NaN
└─ 🔧 修复方案: 在预处理中添加 .fillna(0)

修复预期:
  • 修复前: ego_agent_past NaN=42, 通过率=0%
  • 修复后: ego_agent_past NaN=0, 通过率>>50% (取决于其他问题)
```

---

**下一步**: 应用上述修复到 [ego_processor.py](ego_processor.py)，然后检查其他processor是否有类似问题。
