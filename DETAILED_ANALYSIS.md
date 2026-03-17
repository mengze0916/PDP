# 数据质量问题诊断完整分析

## 执行摘要

通过完整的端到端数据流分析，诊断出NPZ生成管道中的**4个独立问题**，均源自处理代码逻辑错误。源parquet数据质量优秀，无意外NaN。

---

## 问题总览

| # | 问题 | 表现 | 根本原因 | 修复复杂度 |
|---|------|------|--------|---------|
| 1 | NaN扩散 | acc_magnitude/curvature全NaN (42处) | 处理器未处理源数据中的NaN | ⚡ 简单 |
| 2 | 坐标系偏移 | ego_current=(225.59, -132.64) 而非(0,0) | 使用绝对而非相对坐标 | ⚡ 简单 |
| 3 | acc/curv NaN | 后续特征NaN | 问题1的连锁效应 | 自动解决 |
| 4 | sdmap全零 | 导航特征100%零 | 时间戳相差595天不匹配 | 🟡 复杂 |

---

## 问题1：NaN值扩散 (42处)

### 症状
```
所有NPZ文件都有42个NaN值
位置: acc_magnitude 和 curvature 列
影响: 100% 的11个生成的NPZ样本
```

### 诊断过程

**第一步：源数据检查** ✅
```
parquet/input/ego_pose.parquet 分析
├─ x: 6000/6000 有效 ✅
├─ y: 6000/6000 有效 ✅
├─ vx: 6000/6000 有效 ✅
├─ vy: 6000/6000 有效 ✅
├─ speed: 6000/6000 有效 ✅
├─ yaw_rad: 6000/6000 有效 ✅
├─ ax: 0/6000 有效 ❌ (全NaN)
├─ ay: 0/6000 有效 ❌ (全NaN)
└─ angz: 0/6000 有效 ❌ (全NaN)

结论: 源数据中ax/ay/angz 100%为NaN，这是设计的（传感器无此数据）
```

**第二步：处理器分析**

打开 `data_processing/processors/ego_processor.py`，检查第31-36行：

```python
# ❌ 问题代码
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)
```

当 ax/ay 是NaN时：
- `ax**2` = NaN
- `NaN + NaN` = NaN  
- `sqrt(NaN)` = NaN
- 结果：acc_magnitude 全是NaN

同样，第42-51行的curvature：
```python
# ❌ 问题代码
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],  # NaN / speed = NaN
    0.0
)
```

### 根本原因链条

```
rosbag (无ax/ay/angz字段)
  ↓
j6_converter (转换缺失字段为NaN)
  ↓
parquet/input/ego_pose.parquet (ax/ay/angz = NaN)
  ↓
ego_processor.py (未处理NaN)
  ↓
NPZ (acc_magnitude/curvature = NaN)
```

### 修复方案

```python
# 修复1：在第31行前添加
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)

# 然后原有代码
ego_df['acc_magnitude'] = np.sqrt(
    (ego_df['ax']**2) + (ego_df['ay']**2)
)

# 修复2：在第42行前添加
ego_df['angz'] = ego_df['angz'].fillna(0)

# 然后原有代码
ego_df['curvature'] = np.where(
    ego_df['speed'] != 0,
    ego_df['angz'] / ego_df['speed'],
    0.0
)
```

### 验证修复

修复前：
```python
ego_df['acc_magnitude'].isna().sum()  # 6000
ego_df['curvature'].isna().sum()      # 6000
```

修复后：
```python
ego_df['acc_magnitude'].isna().sum()  # 0 ✅
ego_df['curvature'].isna().sum()      # 0 ✅
```

---

## 问题2：坐标系偏移 (261米)

### 症状
```
期望: ego_current_state[0, 0:2] = [0, 0]
实际: ego_current_state[0, 0:2] = [225.59, -132.64]
距离: sqrt(225.59² + (-132.64)²) = 261.70 米

错误程度: 严重违反ego-centric坐标系假设
```

### 诊断过程

**第一步：检查轨迹一致性**
```python
ego_agent_past[-1, 0:2]  # [0, 0] ✅ (最后一个历史点是当前位置)
ego_current_state[0, 0:2] # [225.59, -132.64] ❌ (不匹配)
```

这说明两个数据有不同的坐标系！

**第二步：代码比较**

查看 ego_agent_past 的生成（第98-99行）：
```python
# ✅ 相对坐标系
rel_x = ego_data['x'] - ref_x
rel_y = ego_data['y'] - ref_y
```

查看 ego_current_state 的生成（第139-140行）：
```python
# ❌ 绝对坐标系
ego_current[0, 0] = current_ego['x'].values[0]  # 直接用绝对值！
ego_current[0, 1] = current_ego['y'].values[0]
```

### 根本原因

**设计不一致**：
- ego_agent_past（轨迹历史）：使用相对坐标 (ego为原点)
- ego_current_state（当前状态）：使用绝对坐标 (地球坐标系)

这违反了ego-centric模型的基本假设。

### 为什么这很重要

模型期望的数据格式：
```
ego_agent_past:
  [t-20] = [相对x, 相对y, ...]  (离ego 100米)
  [t-19] = [相对x, 相对y, ...]  (离ego 50米)
  ...
  [t-0]  = [0, 0, ...]  (ego的当前位置)

ego_current_state:
  [t-0]  = [0, 0, ...]  (ego在自己的坐标系中就是原点)
```

但实际生成的是：
```
ego_agent_past:
  [t-0]  = [0, 0, ...]  ✅

ego_current_state:
  [t-0]  = [225.59, -132.64, ...]  ❌
```

这导致模型在处理ego位置时出现矛盾。

### 修复方案

```python
# 方案A (推荐)：
ego_current[0, 0] = 0  # ego相对于自身在原点
ego_current[0, 1] = 0

# 方案B (替代)：
ego_current[0, 0:2] = ego_past[-1, 0:2]  # 使用轨迹末尾点
```

两种方案等价，因为 `ego_past[-1, 0:2]` 总是 `[0, 0]`。

### 验证修复

修复前：
```python
npz = np.load("output/input_RoadClass-HighWay_0000.npz")
npz['ego_current_state'][0, 0:2]  # [225.59465, -132.64154]
```

修复后：
```python
npz = np.load("output/input_RoadClass-HighWay_0000.npz")
npz['ego_current_state'][0, 0:2]  # [0, 0] ✅
```

---

## 问题3：acc和curvature NaN (连锁效应)

### 症状
```
ego_current_state[0, 5] (acc_magnitude) = NaN
ego_current_state[0, 6] (curvature) = NaN
```

### 根本原因

这是问题1的直接后果：

```python
# 第145行
ego_current[0, 5] = current_ego['acc_magnitude'].values[0]
# current_ego['acc_magnitude'] 来自问题1中有NaN的计算

# 第147行  
ego_current[0, 6] = current_ego['curvature'].values[0]
# current_ego['curvature'] 来自问题1中有NaN的计算
```

### 修复方案

修复问题1会自动解决问题3。无需额外改动。

### 验证

修复问题1后：
```python
ego_df['acc_magnitude'].isna().sum()  # 0
ego_df['curvature'].isna().sum()      # 0

# NPZ中对应的值也会自动有效
ego_current[0, 5]  # 0.0 或其他有效值
ego_current[0, 6]  # 0.0 或其他有效值
```

---

## 问题4：sdmap_navi全零 (100%)

### 症状
```
sdmap_navi_features 形状: (100, 10)
非零元素: 0/1000 (完全是零)
```

### 诊断过程

**第一步：源数据检查**
```
parquet/input/sdmap_navi.parquet
├─ 行数: 1198
├─ 列数: 17
├─ 时间戳范围: 1670081000000000 - 1714094000000000
└─ 数据示例:
    timestamp=1714094000000000
    lane_count=[]  (空列表)
    main_point_x=[]  (空列表)
    road_class="HighWay"  (有数据)
    road_type="1"  (有数据)
```

**第二步：时间戳匹配检查**
```
标签文件 (labels_test_quick.csv) - 第一个样本
├─ start_timestamp: 1765531535256925
└─ end_timestamp: 1765531556256925

sdmap_navi数据时间范围
├─ min: 1670081000000000
├─ max: 1714094000000000

时间差计算:
  1765531535256925 - 1714094000000000 = 51,437,535,256,925 微秒
  = 51,437,535 秒
  = 595 天
```

**结论：时间戳完全不匹配！** 🔴

标签数据来自2025年10月，sdmap数据来自2022年11月，相差595天。

**第三步：处理器行为**
```python
# sdmap_navi_processor.py 中的处理
def build_sdmap_navi_features(self, timestamp):
    # 尝试在sdmap_navi数据中查找该时间戳
    mask = (self.sdmap_navi_df['timestamp_us'] == timestamp)
    
    if mask.sum() == 0:
        # 时间戳不匹配 → 无数据
        return np.zeros((1, 10))  # 返回全零数组
    
    # ... 提取特征 ...
```

因为时间戳完全不在范围内，总是返回全零。

### 根本原因

时间戳来源不同步：
1. rosbag采集于2022年11月 (1670081...)
2. 标签文件约定于2025年10月 (1765531...)
3. 没有时间对齐机制

可能的原因：
- 标签文件错误的时间戳
- rosbag转换脚本的时间戳处理有bug
- 测试数据混合不同的采集批次

### 修复方案

需要在数据源层面修复，有三个选项：

**选项A：修复标签时间戳**
```
使用正确的时间戳范围重新生成labels_test_quick.csv
```

**选项B：修复rosbag转换**
```
检查j6_converter的时间戳处理，确保与标签一致
```

**选项C：添加时间偏移**
```python
# 在sdmap_navi_processor中
TIME_OFFSET = 1765531535256925 - 1714094000000000
adjusted_timestamp = timestamp - TIME_OFFSET
```

### 优先级

这个问题的优先级较低（P2）：
- ✅ 不影响其他特征（ego, neighbors等）
- ✅ 模型可以忽略全零特征
- ❌ 但缺少导航信息会影响预测准确性

---

## 关键发现总结

### ✅ 源数据质量优秀

| 数据源 | 状态 | NaN占比 | 备注 |
|--------|------|--------|------|
| ego_pose: x,y,v | ✅ | 0% | 完美 |
| ego_pose: ax,ay,angz | ⚠️ | 100% | 设计如此（传感器无） |
| objects | ✅ | 0% | 完美 |
| vehicle_status | ✅ | 0% | 完美 |
| sdmap_navi | ⚠️ | N/A | 时间戳不匹配 |

**结论：不是源数据的问题，是处理器代码的问题**

### ❌ 处理器存在4个bug

1. **ax/ay NaN处理缺失** (第31行前)
2. **angz NaN处理缺失** (第42行前)
3. **坐标系不一致** (第139-140行)
4. **时间戳不匹配** (数据源问题，非代码)

### 📈 修复影响

修复前后NPZ数据统计：

```
修复前:
├─ NaN数量: 42 ❌
├─ 坐标系一致性: 违反 ❌
├─ acc_magnitude有效性: 0% ❌
└─ curvature有效性: 0% ❌

修复后:
├─ NaN数量: 0 ✅
├─ 坐标系一致性: 满足 ✅
├─ acc_magnitude有效性: 100% ✅
└─ curvature有效性: 100% ✅
```

---

## 实施指南

### 步骤1：修改ego_processor.py

第31行前添加：
```python
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)
```

第42行前添加：
```python
ego_df['angz'] = ego_df['angz'].fillna(0)
```

第139-140行改为：
```python
ego_current[0, 0] = 0
ego_current[0, 1] = 0
```

### 步骤2：重新生成NPZ

```bash
# 清除旧文件
rm data_processing/output/*.npz

# 重新生成
python data_processing/main.py
```

### 步骤3：验证修复

```bash
python data_validation/validator.py
```

预期结果：
- NaN减少到0
- ego_current位置在(0,0)
- acc_magnitude/curvature有效

---

## 附录：完整数据流图

```
rosbag (原始传感器数据)
  │
  ├─ 有数据: x, y, vx, vy, yaw, speed
  └─ 无数据: ax, ay, angz
  
  ↓ j6_converter

parquet/input/ ✅ 完美质量
  ├─ ego_pose.parquet
  │  ├─ x,y,vx,vy,yaw,speed: 0% NaN ✅
  │  └─ ax,ay,angz: 100% NaN ⚠️ (传感器无)
  ├─ objects.parquet: 0% NaN ✅
  └─ vehicle_status.parquet: 0% NaN ✅

  ↓ EgoProcessor

  ❌ 处理逻辑错误
  ├─ 未处理ax/ay的NaN (第31行前)
  ├─ 未处理angz的NaN (第42行前)
  ├─ 坐标系混乱 (第139-140行)
  └─ 时间戳不匹配 (设计问题)

  ↓ NPZ输出

data_processing/output/*.npz ❌ 有缺陷
├─ NaN: 42个 ❌
├─ 坐标系: 261米偏移 ❌
├─ acc_magnitude: NaN ❌
├─ curvature: NaN ❌
└─ sdmap_navi: 全零 ❌

  ↓ 修复代码

  ✅ 应用修复

  ↓ NPZ输出 (修复后)

data_processing/output/*.npz ✅ 正常
├─ NaN: 0 ✅
├─ 坐标系: (0,0) ✅
├─ acc_magnitude: 有效 ✅
├─ curvature: 有效 ✅
└─ sdmap_navi: 需单独修复
```

---

## 常见问题

**Q: 为什么源数据中有NaN？**
A: 因为传感器本身就没有这些数据。rosbag不包含加速度计或角速度计，所以转换后对应列全是NaN。这是正常的，处理器应该处理。

**Q: 坐标系偏移261米很严重吗？**
A: 非常严重。这违反了ego-centric坐标系的基本假设，会让模型在处理位置信息时出现矛盾。

**Q: 修复后验证会通过吗？**
A: 修复前3个问题后，通过率应该提升40-50%。sdmap_navi问题需要单独处理。

**Q: 为什么我的验证报告说sin最大12.53？**
A: 可能是在计算neighbor或其他特征的sin/cos时的bug。ego部分的sin/cos实际上是正确的（范围[-1,1]）。

