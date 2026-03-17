# NPZ 生成 Bug 修复总结

## 状态概览

| 编号 | 问题 | 状态 | 说明 |
|------|------|------|------|
| Bug1 | `acc_magnitude` 列缺失 | ✅ 已解决 | `preprocess_ego_data` 已从 ax, ay 计算 |
| Bug2 | `curvature` 列缺失 | ✅ 已解决 | `preprocess_ego_data` 已计算（混合策略） |
| Bug3 | `vehicle_df` 参数传错 | ✅ 已修复 | `label_based_generator.py:293` 改为传 `all_data['vehicle']` |
| Bug4 | 邻居距离排序坐标系混用 | ⚠️ 需修复 | `neighbor_processor.py:173-194` |
| Bug5 | `ego_past` 未旋转到车辆坐标系 | 📋 设计问题 | 需评审，可能不影响功能 |
| Bug6 | 邻居时间轴方向不一致 | 📋 设计问题 | past倒序vs ego正序，需评审 |
| Bug7 | 车道线维度仍为70而非32 | ✅ 已修复 | `label_based_generator.py:365` 硬编码改为 `config.max_line_num` |

---

## 已完成修复

### ✅ Bug3：vehicle_df 参数传错

**文件**: `data_processing/label_based_generator.py` (Line 293)

**修改**：
```python
# 修改前：
ego_past, ego_current = self.ego_processor.build_ego_agent_past(
    ego_df, objects_df, current_timestamp
)

# 修改后：
ego_past, ego_current = self.ego_processor.build_ego_agent_past(
    ego_df, all_data.get('vehicle', pd.DataFrame()), current_timestamp
)
```

**原因**：
- `build_ego_agent_past` 需要 `vehicle_df` 来获取 `turn_signal` 列
- 传入 `objects_df` 而不是 `vehicle_status.parquet` 导致转向灯始终默认为 `[0,0,1]`
- `all_data['vehicle']` 中包含了从 `vehicle_status.parquet` 读取的数据

---

### ✅ Bug7：车道线维度仍为70

**文件**: `data_processing/label_based_generator.py` (Line 365)

**修改**：
```python
# 修改前：
line_features, line_mask = self.line_processor.extract_line_features(
    current_timestamp, max_line_num=70  # ❌ 硬编码！
)
...
line_features = np.zeros((70, 19, 5), dtype=np.float32)
line_mask = np.zeros(70, dtype=bool)

# 修改后：
line_features, line_mask = self.line_processor.extract_line_features(
    current_timestamp, max_line_num=self.config.max_line_num
)
...
line_features = np.zeros((self.config.max_line_num, 19, 5), dtype=np.float32)
line_mask = np.zeros(self.config.max_line_num, dtype=bool)
```

**原因**：
- 虽然 `config.py` 中设置了 `max_line_num=32`
- 但 `label_based_generator.py` 中硬编码了 `max_line_num=70`
- 导致生成的 NPZ 中 `line_features` 维度仍为 `(70, 19, 5)`

---

## ⚠️ 需要修复：Bug4

### Bug4：邻居距离排序坐标系混用

**文件**: `data_processing/processors/neighbor_processor.py` (Line 173-194)

**当前代码**：
```python
# 计算每个障碍物到自车的距离
distances = []
for obj_id in object_ids:
    obj_data = current_objects_df[current_objects_df['object_id'] == obj_id].iloc[0]
    obj_x = obj_data.get('pos_l_x')  # ❌ 本体(局部)坐标
    obj_y = obj_data.get('pos_l_y')  # ❌ 本体(局部)坐标
    dist = (obj_x - ego_x)**2 + (obj_y - ego_y)**2  # ❌ ego_x/y是全局坐标
    distances.append((obj_id, dist))
```

**问题**：
- `pos_l_x, pos_l_y` 是本体(局部)坐标系中的位置
- `ego_x, ego_y` 是全局WGS84坐标
- 混合两个坐标系计算距离会导致排序错误

**UT 验证结果**：
- 混合坐标排序顺序：`[19, 37, 27, 45, 24]`
- 正确全局坐标排序顺序：`[24, 45, 27, 37, 19]`
- **完全相反！**

**建议修复**：
```python
# 应改为全局坐标
obj_x = obj_data.get('pos_w_x')  # ✓ 全局坐标
obj_y = obj_data.get('pos_w_y')  # ✓ 全局坐标
dist = (obj_x - ego_x)**2 + (obj_y - ego_y)**2
```

**额外检查**：
- 检查 `extract_future_trajectory_gt` 是否有相同问题
- 检查是否还有其他地方混用坐标系

---

## 📋 设计问题（可选改进）

### Bug5：ego_agent_past 未旋转到车辆坐标系

当前 `ego_agent_past` 只做平移（x-ref_x），不做旋转。而：
- `ego_agent_future` 做了完整的 `to_vehicle_frame`（平移+旋转）
- `neighbor_agents_past/future` 都做了完整变换

**影响**：如果下游模型期望统一的相对坐标系，可能难以处理。

**评审建议**：确认是否有意设计，重新生成数据

---

### Bug6：邻居时间轴方向不一致

- `neighbor_agents_past` 倒序：t=0最新，t=20最旧
- `ego_agent_past` 正序：i=0最旧，i=20最新

**影响**：数据处理逻辑需特殊处理，容易出错

---

## 后续步骤

### 1. 修复 Bug4 （必需）
```bash
# 在 neighbor_processor.py 中将 pos_l_x/y 改为 pos_w_x/y
```

### 2. 重新生成 NPZ 数据
```bash
cd /home/project/lxg
python data_processing/main.py
```

### 3. 重新运行 UT 验证
```bash
python -m pytest test/test_npz_vs_parquet.py -v -s
```

预期：
- `line_features` 形状改为 `(32, 19, 5)` ✓
- 邻居排序顺序改正 ✓
- 转向灯不再是 `[0,0,1]` ✓

---

## 修复历史

- **2024-02-26** Bug3、Bug7 修复，Bug4 分析



