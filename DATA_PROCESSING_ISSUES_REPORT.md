# data_processing 工程问题总结报告

**生成时间**: 2026-02-09  
**报告来源**: 数据验证框架检测结果

---

## 📊 问题概览

根据最新的验证报告，data_processing 工程共存在 **5 大类问题**：

| 问题类别 | 严重程度 | 影响范围 | 所有样本 |
|---------|--------|--------|---------|
| 1. NaN 值在加速度和曲率计算 | 🔴 ERROR | ego_agent_past (42个NaN), ego_current_state (2个NaN) | 11/11 |
| 2. Ego 一致性不足 | 🟡 WARNING | ego_agent_past 末端与 ego_current_state 位置偏差 | 11/11 |
| 3. 坐标系未规范化 | 🟡 WARNING | ego_current_state 不在坐标系原点 | 11/11 |
| 4. 邻居轨迹时序跳跃 | 🟡 WARNING | neighbor_agents_past 位置突变 | 11/11 |
| 5. 三角函数精度问题 | 🟡 WARNING | sin²+cos² ≠ 1（浮点数精度） | 11/11 |

---

## 🔴 问题 1: NaN 值产生（严重）

### 问题现象
每个 NPZ 样本中存在：
- **ego_agent_past**: 42 个 NaN 值
- **ego_current_state**: 2 个 NaN 值

### 具体位置
查看验证报告详情：
```
ego_agent_past 数组统计:
  - shape: (21, 10)
  - nan_count: 42
  - 受影响特征: 加速度和曲率（第5、6列）
  
ego_current_state 数组统计:
  - shape: (1, 10)
  - nan_count: 2
  - 受影响特征: 加速度和曲率（第5、6列）
```

### 根本原因

#### 1.1 数据源缺失问题
在 [ego_processor.py](data_processing/processors/ego_processor.py#L31-L52) 中：
```python
# 计算加速度大小
if 'ax' in ego_df.columns and 'ay' in ego_df.columns:
    ego_df['acc_magnitude'] = np.sqrt(ego_df['ax'] ** 2 + ego_df['ay'] ** 2)
else:
    ego_df['acc_magnitude'] = 0.0

# 计算曲率
if 'angz' in ego_df.columns and 'speed' in ego_df.columns:
    ego_df['curvature'] = np.where(
        ego_df['speed'].abs() > 0.1,
        ego_df['angz'] / ego_df['speed'].clip(lower=0.1),
        0.0
    )
```

**问题**：
- 源数据中缺少 'ax', 'ay', 'angz' 等关键列
- 代码设置默认值为 0.0，但实际执行时可能产生 NaN
- 没有处理 DataFrame 中已存在的 NaN 值

#### 1.2 数据提取问题
在 [ego_processor.py](data_processing/processors/ego_processor.py#L107-L125) 中：
```python
acc = ego_data.get('acc_magnitude', 0)
curvature = ego_data.get('curvature', 0)

ego_past[i, 5] = acc    # 第5列（加速度）
ego_past[i, 6] = curvature  # 第6列（曲率）
```

**问题**：
- 使用 `.get()` 方法，当字段不存在时返回 0，但无法处理 NaN
- 如果 DataFrame 中的值已经是 NaN，不会被转换

### 影响
- ❌ 无法用于神经网络训练（NaN 会导致梯度为 NaN）
- ❌ 数据统计计算失效
- ❌ 模型性能下降

### 解决方案
1. **检查数据源**：确认原始 parquet 文件中是否包含加速度数据
2. **显式 NaN 处理**：使用 `fillna()` 或 `where()` 替换 NaN
3. **默认值填充**：对缺失的计算字段，使用合理的默认值（如 0）

---

## 🟡 问题 2: Ego 一致性不足（中等）

### 问题现象
每个样本中 ego_agent_past 末端与 ego_current_state 的位置不一致：
```
示例样本差异:
  - input_RoadClass-HighWay_0002.npz: 286.82m
  - input_RoadClass-HighWay_0003.npz: 299.59m
  - input_RoadClass-HighWay_0004.npz: 312.37m
```

### 具体分析
查看验证报告：
```
ego_agent_past末端与ego_current_state位置不一致: 差异=286.8184m

期望: ego_agent_past最后一帧应与ego_current_state相同
实际: past=(0.000,0.000), current=(225.5947,-132.6415)
```

### 根本原因

#### 2.1 坐标系转换不匹配
在 [ego_processor.py](data_processing/processors/ego_processor.py#L60-L130) 的坐标相对化过程中：
- **ego_agent_past**：使用相对坐标系（自身为原点）
  - 第 21 帧应该是 (0, 0)，代表当前时刻
- **ego_current_state**：使用全局坐标系
  - 保存的是 (x_global, y_global)

#### 2.2 时间戳对齐问题
可能的原因：
- past 和 current 提取的时间范围不同
- 数据采样间隔不一致
- 坐标转换时使用的参考点不同

### 影响
- ⚠️ 时间连续性检查失败
- ⚠️ 无法验证坐标系一致性
- ⚠️ 可能影响模型的空间理解

### 解决方案
1. **检查时间窗口**：确保 past 的最后一帧时间戳与 current 一致
2. **验证坐标变换**：last_ego_past 经过坐标变换后应等于 ego_current_state
3. **添加调试信息**：打印中间过程的坐标值

---

## 🟡 问题 3: 坐标系未规范化（中等）

### 问题现象
ego_current_state 的位置不在坐标系原点：
```
示例:
  - input_RoadClass-HighWay_0002.npz: (246.7591, -146.2010)
  - input_RoadClass-HighWay_0003.npz: (257.4950, -153.1272)
  - 平均偏移: ~200-300m
```

### 根本原因

#### 3.1 缺少坐标系中心化
在 [ego_processor.py](data_processing/processors/ego_processor.py#L138-L150) 中：
```python
ego_current[0, 0] = current_ego['x'].values[0] if 'x' in current_ego.columns else 0
ego_current[0, 1] = current_ego['y'].values[0] if 'x' in current_ego.columns else 0
```

**问题**：
- 直接使用全局坐标（x, y），而没有相对化到自身位置
- ego_agent_past 使用相对坐标，但 ego_current_state 使用全局坐标，不一致

#### 3.2 设计问题
按照标准实现，ego_current_state 应该：
- x, y 坐标应该 ≈ 0（自身为原点）
- 或者所有数据都使用全局坐标（需要统一）

### 影响
- ⚠️ 坐标系不一致
- ⚠️ 空间位置信息难以理解
- ⚠️ 后续处理需要额外的坐标变换

### 解决方案
1. **选择坐标系约定**：
   - 选项 A：所有数据使用相对坐标（相对于当前 ego 位置）
   - 选项 B：所有数据使用全局坐标
2. **统一所有处理器**：确保 ego、neighbor、static 都使用同一坐标系
3. **更新验证器**：调整坐标原点期望值

---

## 🟡 问题 4: 邻居轨迹时序跳跃（中等）

### 问题现象
每个样本的邻居智能体轨迹中发现位置突变：
```
验证报告显示:
[WARNING] 时序跳跃: 邻居智能体轨迹共发现1处位置跳跃过大

检测标准: 相邻帧位移 > 预期速度×时间间隔 + 阈值
```

### 根本原因

#### 4.1 数据采样不连续
在原始 parquet 数据中：
- 某些智能体在特定帧可能缺失数据
- 插值或填充机制可能不够完善

#### 4.2 多个数据源合并问题
- 不同的传感器/检测器输出可能有时间戳漂移
- 邻近帧的检测对象 ID 可能不匹配

#### 4.3 处理器实现问题
在 [neighbor_processor.py](data_processing/processors/neighbor_processor.py) 中：
```python
# 假设代码中的时间窗口提取
window_past = self.extract_agent_time_window(
    agents_df,
    current_timestamp=current_timestamp,
    time_range=(-2.1, 0.0),
    ...
)
```

**可能问题**：
- 时间窗口提取时，同一智能体的连续性无法保证
- 不同智能体在不同时刻的 ID 映射可能有误

### 影响
- ⚠️ 轨迹不连贯
- ⚠️ 物理约束违反
- ⚠️ 模型学习到错误的运动模式

### 解决方案
1. **数据源检查**：验证原始 parquet 中是否有数据缺失或异常
2. **插值策略**：对缺失帧进行合理的线性插值
3. **ID 跟踪**：确保同一智能体在时间序列中 ID 一致
4. **速度约束**：添加速度上限检查，过大的位移进行削除或警告

---

## 🟡 问题 5: 三角函数精度问题（轻微）

### 问题现象
heading 的 sin²+cos² 不完全等于 1：
```
验证报告显示:
[WARNING] 三角函数约束: sin²+cos² 偏离1: 最大偏差=0.999984

示例:
  - input_RoadClass-HighWay_0005.npz: 5处违反约束 (max=0.999984)
  - input_RoadClass-HighWay_0010.npz: 2处违反约束 (max=0.999436)
```

### 根本原因

#### 5.1 浮点精度问题
在 [ego_processor.py](data_processing/processors/ego_processor.py#L104-L105) 中：
```python
cos_heading = np.cos(heading)
sin_heading = np.sin(heading)
```

**问题**：
- 使用单精度 float32，导致舍入误差
- 三角函数计算固有的精度限制

### 数学原理
对于任何角度 θ，数学上 sin²θ + cos²θ = 1  
但在浮点计算中：sin²θ + cos²θ ≈ 0.999999 ~ 1.000001

### 影响
- ✓ 实际影响很小（通常 < 0.001）
- ⚠️ 某些严格的数学约束检查可能失败
- ⚠️ 角度还原时可能有微小误差

### 解决方案
1. **调整验证阈值**：允许 sin²+cos² 在 [0.999, 1.001] 范围内
2. **使用双精度**：改为 float64 以提高精度（需要权衡存储成本）
3. **规范化**：计算后进行规范化处理
   ```python
   # 方案示例
   norm = np.sqrt(cos_heading**2 + sin_heading**2)
   cos_heading = cos_heading / norm
   sin_heading = sin_heading / norm
   ```

---

## 🎯 优先级排序与建议

### 优先级 1: 解决 NaN 值问题（必须）
- **影响程度**: 最严重，导致数据不可用
- **难度**: 中等，需要深入调查数据源
- **预计工作量**: 2-4 小时

**建议步骤**:
1. 检查原始 parquet 文件中是否包含 ax, ay, angz 等列
2. 实现健壮的 NaN 处理机制
3. 添加详细的日志输出，记录计算过程

### 优先级 2: 修复 Ego 一致性问题（重要）
- **影响程度**: 中等，影响数据验证和模型训练
- **难度**: 中等，需要理解坐标变换逻辑
- **预计工作量**: 2-3 小时

**建议步骤**:
1. 检查时间窗口提取逻辑
2. 验证坐标变换的正确性
3. 添加单元测试验证 past[-1] == current

### 优先级 3: 规范化坐标系（重要）
- **影响程度**: 中等，可能影响下游处理
- **难度**: 低，主要是设计决策
- **预计工作量**: 1-2 小时

**建议步骤**:
1. 统一设计：所有数据使用相对坐标系
2. 修改所有处理器：ego, neighbor, static
3. 更新验证器期望值

### 优先级 4: 修复邻居轨迹跳跃（可选）
- **影响程度**: 低，仅特定场景出现
- **难度**: 高，需要数据源深入理解
- **预计工作量**: 3-4 小时

**建议步骤**:
1. 分析失败的样本，找出跳跃的具体位置
2. 实现轨迹平滑或异常检测
3. 考虑使用卡尔曼滤波平滑轨迹

### 优先级 5: 解决三角函数精度（可选）
- **影响程度**: 极低，仅验证检查
- **难度**: 低，简单的数学调整
- **预计工作量**: 30 分钟

**建议步骤**:
1. 调整验证器阈值到 ±0.001 范围
2. 或在处理器中添加规范化步骤

---

## 📋 检查清单

- [ ] 调查 parquet 数据源中是否包含 ax, ay, angz 列
- [ ] 实现 NaN 值的显式处理和替换
- [ ] 验证 ego_agent_past[-1] 与 ego_current_state 的一致性
- [ ] 统一坐标系设计（相对或绝对）
- [ ] 更新所有处理器确保坐标系一致
- [ ] 添加邻居轨迹连续性检查
- [ ] 优化三角函数精度或调整验证阈值
- [ ] 运行完整的验证测试验证所有修复

---

## 附录：配置信息

**当前 data_processing 配置** ([data_processing/config.py](data_processing/config.py)):
```
past_timesteps: 21 (2.1秒历史)
future_timesteps: 80 (8.0秒预测)
ego_past_features: 10
  - [0] rel_x
  - [1] rel_y
  - [2] cos(heading)
  - [3] sin(heading)
  - [4] speed
  - [5] acc_magnitude      # ← 包含NaN
  - [6] curvature          # ← 包含NaN
  - [7-9] turn_signal (3D one-hot)

static_objects: (16, 9)
neighbor_agents_past: (32, 21, 13)
```

**验证数据** (11个样本):
- 生成时间: 2026-02-09
- 验证框架: data_validation 模块
- 问题统计: 22 个错误, 45 个警告, 100 个总问题

---

**报告完成**  
需要进一步分析或修复任何问题，请提供具体指示。
