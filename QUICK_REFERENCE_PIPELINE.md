# 快速参考：数据处理工程

## 📊 核心成就

| 项目 | 状态 | 详情 |
|------|------|------|
| 时间采样修复 | ✅ | 2秒历史数据，21个点，10Hz采样 |
| 邻居车适配 | ✅ | 处理50ms采样间隔的objects.parquet |
| 日志优化 | ✅ | 1000+ 警告 → 303条合法警告 |
| ego_agent_future | ✅ | 80×3数组，8秒未来轨迹 |
| 生成完成 | ✅ | 56个NPZ文件，全部验证通过 |

---

## 🗂️ 关键文件位置

| 文件 | 功能 |
|------|------|
| `data_processing/main.py` | 工程入口 |
| `data_processing/processors/ego_processor.py` | Ego轨迹处理（新增：未来轨迹） |
| `data_processing/processors/neighbor_processor.py` | 邻居车处理 |
| `data_processing/config.py` | 配置文件 |
| `data_processing/generators/npz_generator.py` | NPZ生成和验证 |
| `output/scene_data.npz/` | 输出目录（56个NPZ文件） |

---

## 📈 数据维度

```
ego_agent_past:           (21, 9)   ← 2秒历史
ego_agent_future:         (80, 3)   ← 8秒未来（新）
ego_current_state:        (1, 10)
neighbor_agents_past:     (32, 21, 19)
static_objects:           (5, 10)
traffic_lights:           (8, 17)
sdmap_navi:              (100, 10)
```

---

## 🔧 运行方法

### 完整管道运行
```bash
cd /home/project/lxg/data_processing
python main.py
```

**预期输出**: 56个NPZ文件保存到 `./output/scene_data.npz/`

### 验证单个NPZ文件
```python
import numpy as np

data = np.load('./output/scene_data.npz/scene_0000.npz', allow_pickle=True)
ego_future = data['ego_agent_future']  # 形状: (80, 3)
print(ego_future.shape)  # 输出: (80, 3)
```

---

## 📋 ego_agent_future 字段说明

**维度**: (80, 3)

**列详情**:
| 列 | 含义 | 范围 | 单位 |
|----|------|------|------|
| 0 | X坐标（前向） | 0.01~39.95 | 米 |
| 1 | Y坐标（侧向） | -17.02~0.48 | 米 |
| 2 | 车头朝向 | -0.55~0.13 | 弧度 |

**坐标系统**:
- 原点: 当前车辆位置
- X轴: 车头指向方向
- Y轴: 车左侧方向
- 相对坐标系（非绝对坐标）

**时间维度**:
- 行数: 80个时间步
- 间隔: 100ms
- 总长: 8秒（0.1s ~ 8.0s）

---

## ⚙️ 采样率对应

| 数据源 | 采样率 | 处理器 | 状态 |
|--------|--------|--------|------|
| ego_pose.parquet | ~10ms | EgoProcessor | ✅ 已修复 |
| objects.parquet | ~50ms | NeighborProcessor | ✅ 已修复 |
| obstacle.parquet | 可变 | StaticProcessor | ✅ |
| vehicle_status.parquet | 可变 | (已处理) | ✅ |
| traffic_light.parquet | 可变 | TrafficLightProcessor | ✅ |
| sdmap_navi.parquet | 可变 | NaviProcessor | ✅ |

---

## 🔍 数据检查清单

```python
# 1. 检查NPZ文件格式
import numpy as np
data = np.load('scene_0000.npz', allow_pickle=True)
print(data.files)  # 列出所有字段

# 2. 验证ego_agent_future
assert data['ego_agent_future'].shape == (80, 3)
print("✅ ego_agent_future 形状正确")

# 3. 检查数据范围
ef = data['ego_agent_future']
print(f"X: [{ef[:, 0].min():.2f}, {ef[:, 0].max():.2f}]")
print(f"Y: [{ef[:, 1].min():.2f}, {ef[:, 1].max():.2f}]")
print(f"Heading: [{ef[:, 2].min():.4f}, {ef[:, 2].max():.4f}]")

# 4. 检查所有必需字段
required = ['ego_agent_past', 'ego_agent_future', 
            'neighbor_agents_past', 'ego_current_state']
for field in required:
    assert field in data, f"缺失字段: {field}"
print("✅ 所有必需字段存在")
```

---

## 🚀 下一步集成

### DiffusionPlanner 模型加载

```python
# 在模型数据加载器中
def load_npz_data(npz_path):
    data = np.load(npz_path, allow_pickle=True)
    
    # 历史轨迹
    ego_past = data['ego_agent_past']  # (21, 9)
    neighbor_past = data['neighbor_agents_past']  # (32, 21, 19)
    
    # 未来轨迹（目标值）
    ego_future = data['ego_agent_future']  # (80, 3) ← 新增
    
    return {
        'ego_history': ego_past,
        'neighbor_history': neighbor_past,
        'ego_future_gt': ego_future,  # Ground truth
    }
```

---

## 📊 性能指标

- **处理速度**: ~73ms per scene
- **总耗时**: ~77秒 (56 scenes)
- **输出大小**: 每个NPZ ~750KB
- **总输出**: ~42MB

---

## 🐛 常见问题

**Q: ego_agent_future 为什么是80×3而不是80×9?**
```
A: 未来轨迹只需要位置和朝向，不需要速度/加速度
   - 历史: (21, 9) ← 包含速度、加速度等状态
   - 未来: (80, 3) ← 仅包含轨迹 (x, y, heading)
```

**Q: 为什么使用车辆相对坐标系而不是全局坐标系?**
```
A: 相对坐标系的优势:
   - 数据中心化（减少特征值范围）
   - 旋转不变性（模型更好地推广）
   - 符合DiffusionPlanner预期的输入格式
```

**Q: 如何处理不足8秒的场景?**
```
A: 使用最后已知的点填充剩余部分:
   - 如果未来数据少于8秒，用最后的值填充
   - 所有场景都输出完整的 (80, 3) 形状
   - 模型可根据需要过滤或标记这些样本
```

---

## 📚 相关文档

- [完整报告](PIPELINE_COMPLETION_REPORT.md)
- [README](data_processing/README.md)
- [处理器文档](data_processing/processors/)

---

**最后更新**: 2026-01-30  
**工程状态**: ✅ 完成并验证  
**下一步**: 集成到DiffusionPlanner训练管道

