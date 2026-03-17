# 数据处理问题完整分析 - neighbor_agents 和 static_objects

## 执行总结

PZ日志和源代码的分析，发现了**三个关键问题**影响邻近车辆和静态障碍物的数据提取。

---

## 问题1️⃣: 邻近车辆过去轨迹 (neighbor_agents_past) 严重稀疏

### 症状
```
neighbor_agents_past 形状: (32, 21, 13)
- Zero 比例: 99.9% ❌
- 平均有效数据: ~1个对象 × 1个时间步
- mask: 99.9% False
```

### 根本原因

**当前算法** (neighbor_processor.py, extract_objects_features):

```python
# Step 1: 只选最新时刻的对象
max_timestamp = self._aligned_objects_df['timestamp_us'].max()
current_objects_df = self._aligned_objects_df[timestamp == max_timestamp]
object_ids = current_objects_df['object_id'].unique()  # 最新时刻的对象

# Step 2: 为每个对象回溯历史
for obj_id in selected_object_ids:
    for timestamp in all_timestamps_reversed:  # 从最新到最旧
        obj_at_ts = aligned_df[obj_id == ID & timestamp == ts]
        if obj_at_ts.empty:
            break  # ❌ 对象消失时立即停止！
```

### 问题分析

**问题A: 只能追踪在最新时刻存在的对象**
```
t-2s ---- t-1s ---- t (current)

A: [存在] ---- [存在] ---- [消失] 
B: [消失] ---- [出现] ---- [存在]

.idea .venv .vscode CLEANUP_REPORT_base_processor.md CODE_CHANGES_SUMMARY.md COMPLETE_DIAGNOSIS_REPORT.md DATA_PROCESSING_ISSUES_REPORT.md DETAILED_ANALYSIS.md DIAGNOSIS_INDEX.md DIAGNOSIS_REPORT.md DIAGNOSIS_SUMMARY.md DOCUMENTATION_INDEX.md DOCUMENTATION_STRUCTURE.md Diffusion-Planner-main Diffusion-Planner-main.zip Diffusion-Planner_bk_1205 EXECUTIVE_SUMMARY.txt FINAL_VERIFICATION_REPORT.txt FIX_CODE_CHECKLIST.md IMPLEMENTATION_DELIVERY_SUMMARY.md LABEL_BASED_NPZ_GUIDE.md NEIGHBOR_ANALYSIS.md PATENT_EXECUTIVE_SUMMARY.md PATENT_INNOVATION_ANALYSIS.md PIPELINE_COMPLETION_REPORT.md PROJECT_CONTEXT.md PROJECT_STATUS.md QUICK_DEBUG_GUIDE.md QUICK_FIX_GUIDE.md QUICK_REFERENCE_PIPELINE.md REFACTORING_COMPARISON.md REFACTORING_COMPLETION.md REFACTORING_OVERVIEW.md REFACTORING_SUMMARY.md REFACTORING_VERIFICATION.txt ROOT_CAUSE_QUICK_REFERENCE.md SAMPLING_INTERVAL_CONFIGURATION.md START_HERE.md SYSTEM_VERIFICATION_REPORT.md TECHNICAL_DEEP_DIVE_SAMPLING.md VALIDATION_REPORT.md aiplanner conversion.log data_processing data_validation dataset_generation e2e_model index.html inspect_npz.py labels_example.csv labels_test_quick.csv mnt npz.log npz_utils.py nuplan-devkit output parquet parquet_obscenter parquet_obscenter_test project_python rosbag rosbag_data rosbag_data_test test test_out train_data_nuplan transform_npz_data.py validation_reports verify_transformation.py t时刻存在的对象 → 选不到对象B
: 时间窗口内 (t-2s~t) 的对象B完全被遗漏
```

**问题B: 当对象消失时立即停止搜索**
```
A轨迹:
  t-20:s [0.5, -2.0, 1.2, ...] ✅ 有数据
  t-1.9s [0.4, -1.8, 1.1, ...]  ✅ 有数据
  t-1.8s [不存在] ❌ 代码立即break!
  t-1.7s [2.3, 0.5, ...] ❌ 无法提取 (已break)
```

**问题C: 时间索引反向**
```
all_timestamps = [t_20, t_19, ..., t_1, t_current]  # 从旧到新排序，反向
t_idx = 0
for ts in all_timestamps:  # 从最旧循环到最新
    features[i, t_idx, :] = ...  # t_idx递增 0,1,2,...,20

:
- features[i, 0, :] = t_20数据 (最旧)
- features[i, 20, :] = t_current数据 (最新)

thon
# Step 1: 获取时间窗口内所有时间戳
window_timestamps = sorted([所有timestamp_us in (t-2s, t]])  # 正序

# Step 2: 收集窗口内出现过的所有对象（不仅是最新时刻）
unique_objects = aligned_df[
    timestamp_us in window_timestamps
]['object_id'].unique()

# Step 3: 按最新出现时间排序，选择最近的32个
obj_latest_ts = {obj_id: max timestamp it appears}
selected_ids = sorted by obj_latest_ts (descending)[:32]

# Step 4: 为每个对象填充所有时间步（有则填充，无则为0）
for i, obj_id in enumerate(selected_ids):
    for t_idx, ts in enumerate(window_timestamps):
        data = aligned_df[obj_id == ID & timestamp == ts]
        if data.empty:
            features[i, t_idx, :] = 0  # 没有数据但不break
            mask[i, t_idx] = False
        else:
            features[i, t_idx, :] = extract(data)
            mask[i, t_idx] = True
```

---

## 问题2️⃣: 邻近车辆未来轨迹 (neighbor_agents_future) 稀疏

### 症状
```
neighbor_agents_future 形状: (32, 80, 4)
- 数据稀疏 ❌
```

### 根本原因

`extract_future_trajectory_gt()` 方法采用相同的有缺陷逻辑。

### 修复

ll1️⃣相同的窗口方法，但改为未来时间窗口 (t, t+8s)。

---

## 问题3️⃣: 静态障碍物 (static_objects) 仅使用当前时刻

### 症状
```
static_objects 形状: (16, 9)
- 仅包含最新时刻的障碍物
- 无时间维度
```

### 根本原因

current_obstacles = get_closest_timestamp_data(processed_df, current_timestamp)

#cd Diffusion-Planner/


### 问题分析

cd Diffusion-Planner/: (16, 9) - 无时间维度
- 意图: 存储最新时刻的静态障碍物

**但可能应该考虑**:
- 是否应该包含时间历史
- 现有format是否足够

**建议**: 
- 保持当前设计（单时刻）
- 或改为 (16, T, 9) 包含时间窗口

---

## 数据对比

### 修复前 (现状)

```
neighbor_agents_past 统计:
  - 形状: (32, 21, 13)
  - Zero比例: 99.9%
  - 有效数据: 极少
  - 掩码True: <0.1%

: 只有1-2个对象有数据，只在1-2个时间步

 objects.parquet 对比:
  - 平均时间戳对象数: 16.5个
  - 窗口内总对象数: 可能 >32个
  - 时间窗口: 21个时间戳 (2秒 @ 10Hz)
  
ll: ~20-30个对象 × 15-20个时间步 = 300-600个有效数据点
ls -alF: <10个有效数据点 ❌
```

### 修复后 (预期)

```
neighbor_agents_past 预期:
  - 形状: (32, 21, 13) (不变)
  - Zero比例: 30-40% (合理)
  - 有效数据: 2000-3000个
  - 掩码True: 60-70%

.idea .venv .vscode CLEANUP_REPORT_base_processor.md CODE_CHANGES_SUMMARY.md COMPLETE_DIAGNOSIS_REPORT.md DATA_PROCESSING_ISSUES_REPORT.md DETAILED_ANALYSIS.md DIAGNOSIS_INDEX.md DIAGNOSIS_REPORT.md DIAGNOSIS_SUMMARY.md DOCUMENTATION_INDEX.md DOCUMENTATION_STRUCTURE.md Diffusion-Planner-main Diffusion-Planner-main.zip Diffusion-Planner_bk_1205 EXECUTIVE_SUMMARY.txt FINAL_VERIFICATION_REPORT.txt FIX_CODE_CHECKLIST.md IMPLEMENTATION_DELIVERY_SUMMARY.md LABEL_BASED_NPZ_GUIDE.md NEIGHBOR_ANALYSIS.md PATENT_EXECUTIVE_SUMMARY.md PATENT_INNOVATION_ANALYSIS.md PIPELINE_COMPLETION_REPORT.md PROJECT_CONTEXT.md PROJECT_STATUS.md QUICK_DEBUG_GUIDE.md QUICK_FIX_GUIDE.md QUICK_REFERENCE_PIPELINE.md REFACTORING_COMPARISON.md REFACTORING_COMPLETION.md REFACTORING_OVERVIEW.md REFACTORING_SUMMARY.md REFACTORING_VERIFICATION.txt ROOT_CAUSE_QUICK_REFERENCE.md SAMPLING_INTERVAL_CONFIGURATION.md START_HERE.md SYSTEM_VERIFICATION_REPORT.md TECHNICAL_DEEP_DIVE_SAMPLING.md VALIDATION_REPORT.md aiplanner conversion.log data_processing data_validation dataset_generation e2e_model index.html inspect_npz.py labels_example.csv labels_test_quick.csv mnt npz.log npz_utils.py nuplan-devkit output parquet parquet_obscenter parquet_obscenter_test project_python rosbag rosbag_data rosbag_data_test test test_out train_data_nuplan transform_npz_data.py validation_reports verify_transformation.py :
  - 对象数: 25-32个 (几乎满)
  - 时间步覆盖: 15-21个 (大部分)
```

---

## 影响评估

### 对模型的影响 🔴 严重

1. **信息损失**: 99.9%的邻近车辆数据被丢弃
2. **训练不足**: 模型无法学习多对象交互
3. **泛化能力差**: 只有单对象场景的数据
4. **预测精度低**: 无法学习周边车辆的影响

### 对数据质量的影响 🔴 严重

- 数据不代表真实场景
- mask 掩码失效 (全是False)
- 数据验证框架无法检查

---

## 修复优先级

| 优先级 | 问题 | 工作量 | 影响 |
|-------|------|--------|------|
| 🔴 P1 | neighbor_agents_past 稀疏 | 中 | 训练质量 |
| 🔴 P2 | neighbor_agents_future 稀疏 | 中 | 验证质量 |
| 🟡 P3 | static_objects 设计 | 小 | 数据结构 |

---

## 建议修复步骤

1. **修改 neighbor_processor.py**
   - 重写 `extract_objects_features()`
   - 重写 `extract_future_trajectory_gt()`
   - 实现窗口内所有对象的提取

2. **验证 static_processor.py**
   - 评估当前设计是否合适
   - 如需改进，修改 `build_static_objects()`

3. **重新生成数据**
   ```bash
   rm -rf data_processing/output
   python -m data_processing.main_label_based
   ```

4. **验证**
   ```bash
   python npz_utils.py data_processing/output/input_RoadClass-HighWay_0000.npz --verbose
   # 预期: Zero比例 30-40%, 掩码True > 50%
   ```

