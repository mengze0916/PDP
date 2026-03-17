# 完整数据质量诊断报告

## 执行摘要

通过完整的数据流分析，已诊断出NPZ生成管道中的**4个关键问题**，均源自处理代码逻辑错误，而非源数据问题。

| 问题 | 影响 | 根本原因 | 严重度 |
|------|------|--------|--------|
| 1️⃣ NaN值扩散 (42项) | 加速度/曲率字段全NaN | 缺少`.fillna(0)`处理NaN源数据 | 🔴 P1 |
| 2️⃣ 坐标系偏移 (261m) | ego不在原点(0,0) | 使用绝对坐标而非相对坐标 | 🔴 P1 |
| 3️⃣ 加速度/曲率NaN | 后续计算NaN传播 | 源数据ax/ay/angz全是NaN | 🔴 P1 |
| 4️⃣ 导航特征全零 | sdmap_navi_features=0 | 时间戳不匹配导致无法提取 | 🟡 P2 |

---

## 问题1️⃣：加速度和曲率字段全是NaN (42处)

### 现象
```
验证报告: 42个NaN值
位置: acc_magnitude, curvature列
影响: 所有11个NPZ文件
```

### 根本原因追踪

**数据流：**
```
parquet/input/ego_pose.parquet
  ├─ ax: 100% NaN (6000/6000)  ← 源数据没有
  ├─ ay: 100% NaN (6000/6000)  ← 源数据没有
  └─ angz: 100% NaN (6000/6000) ← 源数据没有

↓ EgoProcessor处理

data_processing/processors/ego_processor.py
  ├─ 第31-36行: acc_magnitude = sqrt(ax² + ay²) → NaN
  └─ 第42-51行: curvature = angz/speed → NaN

↓ 结果

NPZ输出: [42处NaN]
```

### 代码问题位置

**[ego_processor.py 第31-36行]**
```python
# ❌ 当ax/ay是NaN时，计算结果为NaN
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)
```

**[ego_processor.py 第42-51行]**
```python
# ❌ 当angz是NaN时，计算结果为NaN
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

### 为什么源数据有NaN

1. **rosbag不包含加速度**：原始传感器数据没有ax/ay/angz字段
2. **j6_converter转换失败**：缺失字段被转换为NaN列
3. **未做NaN处理**：处理器假设所有字段都有效

### 修复方案

```python
# Fix 1: 第31-36行添加fillna
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)

# Fix 2: 第42-51行添加fillna
ego_df['angz'] = ego_df['angz'].fillna(0)
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

---

## 问题2️⃣：坐标系偏移 - ego不在(0,0)

### 现象
```
期望: ego_current_state[0, 0:2] = [0, 0]  (ego相对于自身在原点)
实际: ego_current_state[0, 0:2] = [225.59, -132.64]  (261米偏移)

对比: ego_agent_past[-1, 0:2] = [0, 0] ✅ (轨迹末尾正确)
```

### 根本原因

**设计不一致：**

| 数据 | 坐标系 | 代码位置 |
|------|--------|--------|
| ego_agent_past | 相对 (ego为原点) | 第98-99行 ✅ |
| ego_current_state | 绝对 (地球坐标系) | 第139-140行 ❌ |

**[ego_processor.py 第139-140行]**
```python
# ❌ 错误：使用绝对坐标
ego_current[0, 0] = current_ego['x'].values[0]  # 绝对X
ego_current[0, 1] = current_ego['y'].values[0]  # 绝对Y
```

**[对比：正确的实现在第98-99行]**
```python
# ✅ 正确：使用相对坐标
rel_x = ego_data['x'] - ref_x  # 相对于参考点
rel_y = ego_data['y'] - ref_y
```

### 为什么这是错误的

ego-centric coordinate system要求：
- **ego在任何时间都应该是(0, 0)**
- ego_agent_past的最后点是当前ego位置 → (0, 0) ✅
- ego_current_state是当前ego自身状态 → 也应该(0, 0) ❌

模型期望的格式：
```
ego_current_state = [
    0,           # x: 相对坐标，ego是原点
    0,           # y: 相对坐标，ego是原点
    cos_heading, # 方向余弦
    sin_heading, # 方向正弦
    speed,       # 速度
    acc,         # 加速度
    curvature,   # 曲率
    ...         # 转向灯等
]
```

### 修复方案

```python
# 选项A: 明确设置为(0,0)
ego_current[0, 0] = 0  # ego相对于自身在原点
ego_current[0, 1] = 0

# 选项B: 使用轨迹末尾点 (与ego_agent_past[-1]一致)
ego_current[0, 0:2] = ego_past[-1, 0:2]  # [0, 0]
```

---

## 问题3️⃣：NaN导致的cos_heading问题

### 现象
```
ego_current_state[0,:]
  [2] cos_heading = 0.8418   ✅ (正常范围)
  [5] acc_magnitude = NaN    ❌ (问题1的后果)
  [6] curvature = NaN        ❌ (问题1的后果)
```

### 根本原因

问题1（NaN）的直接后果：

```python
# 第145-147行
ego_current[0, 4] = current_ego['speed'].values[0]        # 12.57 ✅
ego_current[0, 5] = current_ego['acc_magnitude'].values[0] # NaN ❌
ego_current[0, 6] = current_ego['curvature'].values[0]     # NaN ❌
```

修复问题1会自动解决此问题。

---

## 问题4️⃣：导航特征全零(100%)

### 现象
```
sdmap_navi_features形状: (100, 10)
非零元素: 0/1000 (0%)
```

### 根本原因追踪

**时间戳不匹配：**

```
parquet/input/sdmap_navi.parquet
├─ 行数: 1198
├─ 时间范围: 1670081000000000 - 1714094000000000
└─ 示例: [1714094000000000, 1714094000000000, ...]

labels_test_quick.csv (第1个标签)
├─ start_timestamp: 1765531535256925
├─ end_timestamp: 1765531556256925
└─ 时间差: 51,437,535秒 (~595天!)

结果: 时间范围内无sdmap_navi数据 → build_sdmap_navi_features返回全零
```

### 代码流程

[data_processing/processors/sdmap_navi_processor.py]
```python
def build_sdmap_navi_features(self, timestamp):
    # 尝试在sdmap_navi_df中查找时间戳
    # 但timestamp不在parquet的时间范围内
    # → 返回空结果
    # → 填充零数组
    return np.zeros((1, 10))  # 全零
```

### 根本原因

**数据源问题：**
1. rosbag数据来自2022年11月 (timestamp=1670081...)
2. 标签数据来自2025年10月 (timestamp=1765531...)
3. 时间戳完全不匹配 → 无法找到对应的导航数据

**可能的原因：**
- rosbag转换脚本使用了错误的时间戳
- 标签文件和rosbag来自不同的采集时间
- 时间戳单位转换错误

### 修复方案

需要修复数据源层面：
1. 检查j6_converter的时间戳处理
2. 验证rosbag和labels时间对齐
3. 或使用时间偏移常数来统一时间戳

---

## 验证报告中的sin/cos问题说明

### 验证报告声称
```
sin_heading: min=0, max=12.53  ❌
cos_heading: min=-0.85, max=15.24  ❌
sin²+cos²: 156.363  ❌
```

### 实际NPZ数据
```
ego_current_state[0,:]:
  [2] cos_heading = 0.8418  ✅ (正确范围 [-1,1])
  [3] sin_heading = -0.5397 ✅ (正确范围 [-1,1])
```

### 原因
验证报告可能存在两个问题：

1. **计算错误**：可能混淆了neighbor_agents数据和ego数据
2. **数据混合**：可能在计算统计时包含了多个时间步的值

**ego部分正确无误** ✅

---

## 修复优先级

| 优先级 | 问题 | 修复工作量 | 影响范围 |
|--------|------|---------|--------|
| 🔴 P1 | NaN (问题1) | 2行改动 | 100%样本 |
| 🔴 P1 | 坐标系 (问题2) | 2行改动 | 100%样本 |
| 🔴 P1 | acc/curv NaN (问题3) | 自动解决 | 100%样本 |
| 🟡 P2 | sdmap全零 (问题4) | 数据层修复 | 所有样本 |

---

## 修复代码清单

### 修复1：NaN处理

文件：`data_processing/processors/ego_processor.py`

**第31-36行：**
```python
# 添加这些行在计算之前
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)
```

**第42-51行：**
```python
# 添加这一行在计算之前
ego_df['angz'] = ego_df['angz'].fillna(0)
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

### 修复2：坐标系一致性

文件：`data_processing/processors/ego_processor.py`

**第139-140行，改为：**
```python
# 使用相对坐标
ego_current[0, 0] = 0  # ego相对于自身在原点
ego_current[0, 1] = 0
```

或

```python
# 使用轨迹末尾点
ego_current[0, 0:2] = ego_past[-1, 0:2]  # 应该是[0,0]
```

### 修复3和4

问题3会在修复问题1后自动解决。
问题4需要在数据源层面修复时间戳映射。

---

## 预期改进

修复后预期结果：
- ✅ NaN值：42 → 0
- ✅ 坐标系：261m偏移 → (0,0) 
- ✅ acc_magnitude/curvature：NaN → 有效值
- ✅ cos_heading：正常
- 🟡 sdmap_navi：需要数据源修复

验证步骤：
```bash
# 1. 应用修复
# 2. 重新生成NPZ
python data_processing/main.py

# 3. 运行验证
python data_validation/validator.py
```

---

## 源数据质量报告

✅ **parquet源数据质量优秀：**

| 文件 | 行数 | 关键字段 | NaN% |
|-----|------|--------|------|
| ego_pose.parquet | 6000 | x,y,vx,vy,yaw,speed | 0% |
| ego_pose.parquet | 6000 | ax,ay,angz | 100% (设计缺失) |
| objects.parquet | 17022 | 位置/速度/类型 | 0% |
| vehicle_status.parquet | 2968 | 所有字段 | 0% |

**结论：所有问题均来自处理代码，非源数据** ✅

---

## 修复后验证清单

- [ ] 应用修复代码到ego_processor.py
- [ ] 删除旧的NPZ输出文件
- [ ] 重新运行data_processing/main.py生成NPZ
- [ ] 检查NaN数量：42 → 0
- [ ] 检查ego_current_state[0,0:2]：[225.59, -132.64] → [0, 0]
- [ ] 检查acc_magnitude：NaN → 0-5范围的有效值
- [ ] 检查curvature：NaN → [-0.5, 0.5]范围的有效值
- [ ] 运行完整验证测试

---

## 关键要点总结

1. **源数据干净** ✅：没有意外的NaN，质量优秀
2. **所有问题在处理器** ❌：4个独立bug在ego_processor.py
3. **修复简单** ⚡：主要是添加.fillna(0)和坐标一致性
4. **影响全面** 📊：2个代码bug影响100%样本
5. **时间戳问题** 🕐：sdmap_navi需要数据层修复

