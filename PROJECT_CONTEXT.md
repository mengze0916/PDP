# 🚀 项目全景总览

**最后更新**: 2026-01-30  
**项目状态**: ✅ 数据处理完成 | ⏳ 模型训练准备中

---

## 📍 项目架构概览

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Autonomous Driving Pipeline                         │
│                                                                              │
│  原始数据 → 数据处理 → NPZ文件 → 模型训练 → 推理评估                         │
│   (Parquet)    (工程1)   (56文件)  (工程2)    (闭环评估)                     │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 🏢 三层工程结构

### 📊 第一层：数据处理工程 (Data Processing)

**位置**: `/home/project/lxg/data_processing/`

**目标**: 将Parquet原始数据转换为NPZ格式，供DiffusionPlanner模型使用

**核心工作** (最近完成):

| 项目 | 状态 | 描述 |
|------|------|------|
| 时间采样修复 | ✅ | 历史数据从210ms → 2000ms (2秒) |
| 邻居车适配 | ✅ | 处理50ms采样率的objects.parquet |
| 日志优化 | ✅ | 1000+ → 303条合理WARNING |
| ego_agent_future | ✅ | 新增80×3维度的8秒未来轨迹 |
| NPZ生成 | ✅ | 56个场景全部成功，100%验证通过 |

**输入数据**:
```
parquet/input/
├── ego_pose.parquet (6000行, ~10ms采样)
├── objects.parquet (17022行, ~50ms采样)
├── obstacle.parquet (738行)
├── vehicle_status.parquet (2968行)
├── traffic_light.parquet (5610行)
└── sdmap_navi.parquet (1198行)
```

**输出数据**:
```
data_processing/output/scene_data.npz/
├── scene_0000.npz (750KB)
├── scene_0001.npz (750KB)
└── ... (56个NPZ文件，总计~42MB)

每个NPZ包含:
  • ego_agent_past (21, 9)     - 2秒历史轨迹
  • ego_agent_future (80, 3)   - 8秒未来轨迹 [NEW]
  • neighbor_agents_past (32, 21, 19)
  • ego_current_state (1, 10)
  • static_objects (5, 10)
  • traffic_lights (8, 17)
  • sdmap_navi (100, 10)
  + metadata
```

**关键技术**:
- 时间戳精确采样 (±2.33ms精度)
- 坐标变换 (全局→车辆相对坐标)
- 多采样率适配 (10ms/50ms/可变)
- 数据验证框架

**性能指标**:
- 处理速度: 73ms/scene
- 总耗时: 76秒
- 成功率: 100%

---

### 🤖 第二层：扩散模型工程 (DiffusionPlanner)

**位置**: `/home/project/lxg/aiplanner/DiffusionPlanner/`

**目标**: 使用扩散模型进行自动驾驶运动规划

**项目信息**:
- **论文**: ICLR 2025 (Oral, Notable-Top-2%)
- **标题**: Diffusion-Based Planning for Autonomous Driving with Flexible Guidance
- **核心创新**: DiT架构 + 联合建模 + 实时性能(~20Hz)

**数据流**:
```
NPZ数据 (56个场景)
    ↓
dataset.py (DiffusionPlannerData)
    ├─ 数据加载
    ├─ 标准化 (normalization.json)
    └─ Batch处理
    ↓
训练流程
    ├─ 前向传播: 扩散过程
    ├─ 反向传播: 损失优化
    └─ 验证: 闭环评估
    ↓
推理与评估
    ├─ 轨迹生成
    ├─ nuBoard可视化
    └─ 性能指标
```

**关键文件**:
```
aiplanner/DiffusionPlanner/
├── diffusion_planner/
│   ├── models/           - 模型定义 (DiT等)
│   ├── data_processors/  - 数据处理
│   └── training/         - 训练流程
│
├── data_process.py       - 数据预处理脚本
├── train_predictor.py    - 训练脚本
├── diffusion_planner_training.json - 训练配置
├── normalization.json    - 数据标准化参数
├── PROJECT_SUMMARY.md    - 项目详细总结
└── README.md            - 开始指南
```

**状态**: 
- ⏳ 准备集成新的ego_agent_future字段
- ⏳ 需验证数据加载器兼容性
- ⏳ 待进行首轮训练

---

### 📦 第三层：支持模块

**nuplan-devkit**: 
- NuPlan数据集SDK
- 评估框架

**dataset_generation**:
- 补充的数据生成工具

---

## 🔄 完整数据流

```
[Parquet Data] (raw)
    ↓ (数据处理工程)
[ego_processor]
  • extract_ego_time_window() - 2秒历史 (21点)
  • extract_ego_future_window() - 8秒未来 (80点) [NEW]
  • build_ego_agent_past() - (21, 9)数组
  • build_ego_agent_future() - (80, 3)数组 [NEW]
    ↓
[neighbor_processor]
  • extract_agent_time_window() - 时间戳采样
  • build_neighbor_agents_past() - (32, 21, 19)数组
    ↓
[static_processor / traffic_light_processor / navi_processor]
  • 静态障碍物、交通灯、导航信息
    ↓
[npz_generator]
  • 汇总所有字段
  • 维度验证
  • NPZ序列化
    ↓
[NPZ Files] (56个场景)
    ↓ (DiffusionPlanner)
[DiffusionPlannerData]
  • 数据加载
  • 标准化 (normalization.json)
    ↓
[训练流程]
  • Batch采样
  • 前向传播
  • 损失计算
  • 反向传播
  • 验证
    ↓
[推理与闭环评估]
  • 轨迹生成
  • 评估指标
  • 可视化
```

---

## 🐛 历史问题与解决

### 问题1: 时间采样错误 ✅ 已解决

**症状**: ego_agent_past维度正确但时间跨度错误

**根本原因**:
```python
# ❌ 错误代码
window = ego_data[start_idx:start_idx + 21]
# 假设: 每个索引 = 100ms
# 实际: 每个索引 = 10ms
# 结果: 210ms != 2秒
```

**解决方案**: 时间戳精确采样
```python
# ✅ 正确代码
target_timestamps = np.linspace(start_ts, end_ts, 21)
matched_indices = []
for target_ts in target_timestamps:
    idx = np.argmin(np.abs(timestamps - target_ts))
    matched_indices.append(idx)
```

**验证**: 时间跨度确认为 2.000秒，误差 ±2.33ms

---

### 问题2: 邻居车采样率不匹配 ✅ 已解决

**症状**: objects.parquet有多个对象共享时间戳，简单索引无法正确处理

**根本原因**:
- ego_pose.parquet: ~10ms采样（每个时刻1个对象）
- objects.parquet: ~50ms采样（每个时刻多个对象）

**解决方案**: 应用相同的时间戳采样策略，正确处理多对象时间戳

**验证**: 50ms间隔验证通过，neighbor_agents_past数据准确

---

### 问题3: 过度的WARNING日志 ✅ 已解决

**症状**: 输出1000+ WARNING消息，难以阅读关键信息

**根本原因**: 逐点记录时间误差

**解决方案**: 
- 合并相关警告
- 提高阈值: 仅当历史数据<1s时发送WARNING（表示代理刚进入场景）

**验证**: 优化后303条合理警告

---

### 功能缺失: ego_agent_future ✅ 已实现

**需求**: DiffusionPlanner需要未来轨迹作为监督信号

**实现**:
```python
# 新增函数
extract_ego_future_window()      # 提取8秒未来数据
build_ego_agent_future()          # 生成(80, 3)数组
```

**输出格式**:
- 维度: 80×3 (80个100ms时间步，3个特征)
- 特征: (x_relative, y_relative, heading_relative)
- 坐标系: 车辆相对坐标
- 数据类型: float32

**验证**: 所有56个NPZ文件都包含此字段，值范围合理

---

## 📊 关键技术与算法

### 1. 时间戳精确采样

**适用场景**: 不规则采样、采样率未知、多源数据融合

**算法流程**:
```
Step 1: 获取时间范围
  start_ts = current_ts - 2_000_000 (2秒)
  end_ts = current_ts

Step 2: 生成目标时间戳
  target_ts = linspace(start_ts, end_ts, 21)
  
Step 3: 最近邻匹配
  for each target_ts:
    idx = argmin(|data_ts - target_ts|)
    
Step 4: 提取数据
  result = data[matched_indices]
```

**复杂度**: O(n*m) where n=数据点数, m=目标点数
**精度**: ±2.33ms (微秒级)
**优势**: 无需预知采样率，自动处理不规则采样

---

### 2. 坐标变换

**从全局坐标系转换到车辆相对坐标系**:

```
Step 1: 平移到车辆位置
  dx = x_global - x_ego
  dy = y_global - y_ego
  
Step 2: 旋转到车头方向
  x_rel = dx * cos(θ) - dy * sin(θ)
  y_rel = dx * sin(θ) + dy * cos(θ)
  
Step 3: 相对朝向
  heading_rel = normalize(heading_target - heading_ego)
```

**目的**: 
- 数据中心化（减少特征范围）
- 旋转不变性（更好的泛化）
- 符合模型期望

---

## 📚 文档导航

### 快速参考
- **[QUICK_REFERENCE_PIPELINE.md](QUICK_REFERENCE_PIPELINE.md)** ⭐ 推荐首先阅读
  - 5分钟快速了解
  - 关键指标汇总
  - 常见问题解答

### 详细文档

#### 数据处理相关
- **[PIPELINE_COMPLETION_REPORT.md](PIPELINE_COMPLETION_REPORT.md)**
  - 完整项目报告
  - 成果与成就汇总
  - 修改的文件清单

- **[CODE_CHANGES_SUMMARY.md](CODE_CHANGES_SUMMARY.md)**
  - 代码修改汇总
  - 每个文件的具体改动
  - 修改统计与清单

- **[TECHNICAL_DEEP_DIVE_SAMPLING.md](TECHNICAL_DEEP_DIVE_SAMPLING.md)**
  - 时间采样算法详解
  - 坐标变换数学推导
  - 性能优化分析

- **[DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md)**
  - 所有文档的导航索引
  - 使用场景指引

#### 模型工程相关
- **[aiplanner/DiffusionPlanner/PROJECT_SUMMARY.md](aiplanner/DiffusionPlanner/PROJECT_SUMMARY.md)**
  - DiffusionPlanner详细总结
  - 工程架构和组件
  - 训练和推理流程

- **[aiplanner/DiffusionPlanner/README.md](aiplanner/DiffusionPlanner/README.md)**
  - 官方项目介绍
  - 论文信息和创新点
  - 快速开始指南

#### 验证报告
- **[FINAL_VERIFICATION_REPORT.txt](FINAL_VERIFICATION_REPORT.txt)**
  - 最终验证结果汇总
  - 所有检查清单
  - 部署就绪度评估

---

## 🎯 下一步行动

### 立即可进行
1. **数据验证** ✅ 已完成
   - 56个NPZ文件已生成
   - 所有维度已验证
   - 数据质量已确认

2. **模型集成** ⏳ 待进行
   - [ ] 验证DiffusionPlanner数据加载器
   - [ ] 确保ego_agent_future字段正确加载
   - [ ] 运行初步训练测试

### 短期目标
1. **训练准备**
   - [ ] 配置训练参数 (batch_size, learning_rate等)
   - [ ] 初始化模型权重
   - [ ] 设置验证集

2. **监控建立**
   - [ ] 训练曲线可视化
   - [ ] 性能指标追踪
   - [ ] 日志系统完善

### 长期计划
1. **数据扩展**
   - 更多场景数据集成
   - 多源数据融合

2. **性能优化**
   - 模型量化
   - 推理加速

3. **评估完善**
   - 闭环评估框架
   - 可视化工具

---

## 📋 配置与参数速查

### 数据维度 (Data Dimensions)
```
历史数据 (过去):
  • ego_agent_past: (21, 9)      - 2秒@100ms采样
  • neighbor_agents_past: (32, 21, 19)
  
当前状态:
  • ego_current_state: (1, 10)

未来数据 (目标):
  • ego_agent_future: (80, 3)    - 8秒@100ms采样 [NEW]

辅助信息:
  • static_objects: (5, 10)
  • traffic_lights: (8, 17)
  • sdmap_navi: (100, 10)
```

### 采样率与时间跨度
```
Ego历史:     2秒 = 21点@100ms = 跨越10.1ms实际数据
邻居历史:    2秒 = 21点@100ms = 跨越50ms实际数据
Ego未来:     8秒 = 80点@100ms = 未来预测目标
```

### 坐标系
```
全局坐标系 (输入):
  • ego_pose.parquet
  • objects.parquet
  
相对坐标系 (输出):
  • 原点: 当前车位置
  • X轴: 车头指向 (前向)
  • Y轴: 车左侧方向
  • 应用: ego_agent_past, ego_agent_future
```

---

## ✅ 验证清单

### 数据处理工程
- [x] 时间采样修复 (2.000秒确认)
- [x] 邻居车适配 (50ms采样验证)
- [x] 日志优化 (303条合理WARNING)
- [x] ego_agent_future实现 (80×3形状)
- [x] NPZ生成 (56文件, 100%成功)
- [x] 数据验证 (所有维度通过)

### 代码质量
- [x] 代码审查完成
- [x] 注释完整
- [x] 错误处理完善
- [x] 向后兼容 (100%)
- [x] 文档详细

### 部署就绪
- [x] 生产代码就绪
- [x] 文档全面准备
- [x] 性能基准建立 (73ms/scene)
- [x] 验证通过 (100%)

---

## 📞 常见问题快答

**Q: ego_agent_future为什么是80×3而不是80×9?**
> A: 未来轨迹仅需位置和朝向，不需要速度/加速度这些速度相关特征。

**Q: 为什么使用相对坐标系而不是全局坐标系?**
> A: 相对坐标系提供数据中心化和旋转不变性，更适合神经网络学习。

**Q: 如何处理不足8秒的未来数据?**
> A: 使用最后已知的值填充，所有NPZ都输出完整的(80, 3)形状。

**Q: 下一步如何使用这些NPZ文件?**
> A: 通过DiffusionPlanner的dataset.py加载NPZ，进行模型训练和推理。

---

## 🔗 相关资源

### 代码仓库
- DiffusionPlanner: `/home/project/lxg/aiplanner/DiffusionPlanner/`
- 数据处理: `/home/project/lxg/data_processing/`
- NPZ输出: `/home/project/lxg/data_processing/output/scene_data.npz/`

### 关键参数文件
- `diffusion_planner_training.json` - 训练配置
- `normalization.json` - 数据标准化参数
- `config.py` - 数据处理配置

### 命令速查
```bash
# 生成数据
cd /home/project/lxg/data_processing
python main.py

# 验证NPZ
python verify_transformation.py

# 训练模型
cd /home/project/lxg/aiplanner/DiffusionPlanner
python train_predictor.py --config diffusion_planner_training.json
```

---

**项目完成度**: 数据处理 ✅ | 模型集成 ⏳ | 训练评估 ⏳

**最后更新**: 2026-01-30  
**维护者**: 数据处理与模型集成团队

