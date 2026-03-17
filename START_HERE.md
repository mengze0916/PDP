# 📖 项目导航地图

**欢迎来到自动驾驶AI规划项目！**

这是一个三层工程架构。打开VS Code时，请先阅读本文件了解整体结构。

---

## ⚡ 30秒快速开始

### 你是谁?
- **数据工程师** → 去 `data_processing/` 目录，使用标签驱动系统
- **模型工程师** → 去 `aiplanner/DiffusionPlanner/` 目录  
- **项目经理** → 阅读 `PROJECT_CONTEXT.md`

### 你需要什么?
- **快速了解标签系统** (5分钟) → [LABEL_BASED_NPZ_GUIDE.md](LABEL_BASED_NPZ_GUIDE.md)
- **数据处理快速参考** (5分钟) → [QUICK_REFERENCE_PIPELINE.md](QUICK_REFERENCE_PIPELINE.md)
- **完整背景** (20分钟) → [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)
- **当前进度** (15分钟) → [PROJECT_STATUS.md](PROJECT_STATUS.md)
- **技术细节** (深潜) → [TECHNICAL_DEEP_DIVE_SAMPLING.md](TECHNICAL_DEEP_DIVE_SAMPLING.md)
- **文档导航** → [DOCUMENTATION_STRUCTURE.md](DOCUMENTATION_STRUCTURE.md)

---

## 🏗️ 项目三层结构

```
┌──────────────────────────────────────────────────────────────┐
│  Layer 1: 数据处理工程                                        │
│  data_processing/ ......................... [✅ 完成]        │
│  + 标签驱动NPZ生成 (2026-02-02 新增)                         │
│  生成任意数量的NPZ，支持灵活的标签时间范围                   │
├──────────────────────────────────────────────────────────────┤
│  Layer 2: 扩散模型工程                                        │
│  aiplanner/DiffusionPlanner/ ............ [⏳ 集成中]        │
│  使用NPZ数据进行模型训练和推理                               │
├──────────────────────────────────────────────────────────────┤
│  Layer 3: 支持模块                                           │
│  nuplan-devkit, dataset_generation ... [📦 就绪]           │
│  提供数据集SDK和辅助工具                                     │
└──────────────────────────────────────────────────────────────┘
```

---

## 📊 最近完成的工作

### 标签驱动NPZ生成系统 (2026-02-02 完成) ✨

| 项目 | 状态 | 说明 |
|------|------|------|
| 公共函数库 (BaseProcessor) | ✅ | 统一的时间采样、坐标变换、数据验证 |
| 标签驱动生成器 | ✅ | 支持任意时间范围的标签，自动计算样本数 |
| 系统验证脚本 | ✅ | 完整性检查和依赖验证 |
| 完整文档 | ✅ | 4个详细指南+2个综合文档 |

**核心特性**:
- ⚡ 100ms精细采样 (vs 旧系统1000ms)
- 📋 灵活的标签时间范围 (无固定大小限制)
- 🏷️ 每个样本保留行为标签
- 📊 33秒标签生成230个NPZ文件
- 🔧 公共函数库避免代码重复

### 数据处理工程 (2026-01-30 完成)
| 邻居车适配 | ✅ | 正确处理50ms采样的objects.parquet |
| 日志优化 | ✅ | 1000+ → 303条合理WARNING |
| **ego_agent_future** | ✅ | **新增80×3的8秒未来轨迹** ⭐ |
| NPZ生成 | ✅ | **56个场景，100%成功率** ✅ |

**关键指标**:
- 处理速度: 73ms/scene
- 总耗时: 76秒
- 输出大小: ~42MB (56文件)
- 验证通过: 100% ✅

---

## 📁 文件结构速览

```
/home/project/lxg/
│
├── 📄 PROJECT_CONTEXT.md ..................... ⭐ 阅读这个！
│   └─ 完整项目背景和历史对话总结
│
├── 📄 QUICK_REFERENCE_PIPELINE.md ............ (5分钟快速参考)
├── 📄 PIPELINE_COMPLETION_REPORT.md ......... (完整工程报告)
├── 📄 CODE_CHANGES_SUMMARY.md ............... (代码改动汇总)
├── 📄 TECHNICAL_DEEP_DIVE_SAMPLING.md ....... (技术深潜)
├── 📄 DOCUMENTATION_INDEX.md ................ (文档导航)
└── 📄 FINAL_VERIFICATION_REPORT.txt ........ (最终验证)
│
├── data_processing/ ........................... ✅ 数据处理工程
│   ├── main.py ............................ 工程入口
│   ├── config.py .......................... 配置文件
│   ├── processors/
│   │   ├── ego_processor.py .............. [修改] 时间采样+未来轨迹
│   │   ├── neighbor_processor.py ......... [修改] 50ms适配
│   │   ├── static_processor.py
│   │   ├── traffic_light_processor.py
│   │   └── sdmap_navi_processor.py
│   ├── generators/
│   │   └── npz_generator.py ............. [修改] 集成ego_agent_future
│   ├── utils/
│   │   └── data_loader.py
│   ├── output/scene_data.npz/ ............ 56个NPZ文件
│   ├── parquet/input/ .................... 输入Parquet文件
│   └── README.md
│
├── aiplanner/DiffusionPlanner/ ............... ⏳ 模型工程
│   ├── PROJECT_SUMMARY.md .................. 项目详细总结
│   ├── README.md .......................... 快速开始
│   ├── MODIFICATIONS_LOG.md ............... 修改日志
│   ├── diffusion_planner/ ................. 模型实现
│   ├── data_process.py .................... 数据预处理
│   ├── train_predictor.py ................. 训练脚本
│   ├── diffusion_planner_training.json .... 训练配置
│   ├── normalization.json ................. 数据标准化参数
│   └── nuboard/ ........................... 可视化工具
│
├── nuplan-devkit/ ........................... 数据集SDK
└── dataset_generation/ ...................... 补充数据生成

```

---

## 🔄 数据流向图

```
Parquet数据 (raw)
    ↓
┌─────────────────────────────────┐
│   data_processing/ (工程1)      │
│                                 │
│ • ego_processor                 │
│   - extract_ego_time_window()   │
│   - extract_ego_future_window() │ [NEW]
│   - build_ego_agent_past()      │
│   - build_ego_agent_future()    │ [NEW]
│                                 │
│ • neighbor_processor            │
│   - extract_agent_time_window() │
│   - build_neighbor_agents_past()│
│                                 │
│ • static_processor              │
│ • traffic_light_processor       │
│ • sdmap_navi_processor          │
│                                 │
│ • npz_generator                 │
│   - 汇总所有字段                 │
│   - 维度验证                     │
│   - NPZ序列化                    │
└─────────────────────────────────┘
    ↓
NPZ文件 (56个)
    ↓
┌──────────────────────────────────┐
│ aiplanner/DiffusionPlanner/      │
│ (工程2) 模型训练                  │
│                                  │
│ • dataset.py (数据加载)          │
│ • train_predictor.py (训练)      │
│ • normalizer.py (标准化)         │
│ • diffusion_planner/ (模型)      │
└──────────────────────────────────┘
    ↓
轨迹预测 + 规划评估
```

---

## 🎯 当前项目状态

### ✅ 完成 (数据处理)

| 模块 | 完成度 | 备注 |
|------|--------|------|
| 时间采样 | 100% | 2秒精确采样, ±2.33ms误差 |
| 坐标变换 | 100% | 全局→相对坐标 |
| 邻居车处理 | 100% | 50ms采样率适配 |
| 日志优化 | 100% | 303条合理WARNING |
| NPZ生成 | 100% | 56个文件, 所有维度验证通过 |
| 文档 | 100% | 5个详细文档 |

### ⏳ 进行中 (模型集成)

| 模块 | 进度 | 下一步 |
|------|------|--------|
| 数据加载 | 待验证 | 确保ego_agent_future正确加载 |
| 模型配置 | 待准备 | 设置训练参数 |
| 训练流程 | 待启动 | 首轮训练测试 |

---

## 🎓 必读文档清单

### 🔴 紧急 (必读)
1. **[PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)** - 完整项目背景
   - 10分钟了解整个项目
   - 历史问题和解决方案
   - 技术核心要点

### 🟡 重要 (推荐)
2. **[QUICK_REFERENCE_PIPELINE.md](QUICK_REFERENCE_PIPELINE.md)** - 快速参考
   - 5分钟快速查询
   - 关键参数和维度
   - 常见问题解答

3. **aiplanner/DiffusionPlanner/PROJECT_SUMMARY.md** - 模型工程详解
   - 架构和组件
   - 训练和推理
   - 性能指标

### 🟢 补充 (按需)
4. **[TECHNICAL_DEEP_DIVE_SAMPLING.md](TECHNICAL_DEEP_DIVE_SAMPLING.md)** - 技术深潜
   - 时间采样算法
   - 坐标变换数学
   - 性能优化

5. **[CODE_CHANGES_SUMMARY.md](CODE_CHANGES_SUMMARY.md)** - 代码改动
   - 修改的文件清单
   - 具体代码变更
   - 验证检查清单

---

## 💡 核心技术概念

### 时间戳精确采样
- **问题**: 原始代码假设100ms采样，实际10ms
- **方案**: 使用np.linspace()生成目标时间戳，最近邻匹配
- **精度**: ±2.33ms
- **适用**: 任何不规则采样的数据

### 坐标变换
- **输入**: 全局坐标系 (ego_pose.parquet)
- **过程**: 平移 + 旋转 + 角度正规化
- **输出**: 车辆相对坐标系
- **目的**: 中心化数据，提供旋转不变性

### ego_agent_future (新增)
- **维度**: 80×3 (80个100ms时间步，3个特征)
- **特征**: (x_relative, y_relative, heading_relative)
- **用途**: DiffusionPlanner的监督信号
- **状态**: 已实现并验证 ✅

---

## 🚀 快速命令

### 数据处理
```bash
# 生成NPZ文件
cd /home/project/lxg/data_processing
python main.py

# 验证输出
python verify_transformation.py
```

### 模型训练
```bash
# 准备工作
cd /home/project/lxg/aiplanner/DiffusionPlanner
# 配置diffusion_planner_training.json

# 开始训练
python train_predictor.py --config diffusion_planner_training.json
```

### 数据检查
```python
import numpy as np

# 检查单个NPZ
data = np.load('output/scene_data.npz/scene_0000.npz', allow_pickle=True)
print("ego_agent_future shape:", data['ego_agent_future'].shape)  # (80, 3)
```

---

## ❓ 常见问题速答

**Q: 项目是做什么的?**
> A: 使用扩散模型进行自动驾驶规划。数据处理工程生成训练数据，模型工程进行训练和推理。

**Q: ego_agent_future是什么?**
> A: 新增的8秒未来轨迹预测目标，维度80×3，用于监督学习。

**Q: 下一步做什么?**
> A: 1) 验证DiffusionPlanner能正确加载NPZ数据 2) 配置训练参数 3) 启动首轮训练

**Q: 如何处理不足8秒的数据?**
> A: 使用最后已知值填充，保证所有NPZ都输出(80, 3)形状。

**Q: 为什么使用相对坐标系?**
> A: 提供数据中心化和旋转不变性，更适合神经网络学习。

---

## 📞 获取帮助

### 遇到问题?
1. 先检查 [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) 的问题解决章节
2. 查看 [FINAL_VERIFICATION_REPORT.txt](FINAL_VERIFICATION_REPORT.txt) 的验证清单
3. 查阅相关模块的README文件

### 需要技术细节?
- 时间采样: [TECHNICAL_DEEP_DIVE_SAMPLING.md](TECHNICAL_DEEP_DIVE_SAMPLING.md)
- 代码改动: [CODE_CHANGES_SUMMARY.md](CODE_CHANGES_SUMMARY.md)
- 模型架构: aiplanner/DiffusionPlanner/PROJECT_SUMMARY.md

### 需要配置参数?
- 数据维度: [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) 的"配置与参数速查"
- 训练参数: diffusion_planner_training.json
- 数据标准化: normalization.json

---

## 🗓️ 项目时间线

```
2025年早期
└─ DiffusionPlanner模型论文 (ICLR 2025, Oral)

2026-01-30
├─ ✅ 数据处理工程完成
│   ├─ 修复时间采样错误
│   ├─ 适配多采样率
│   ├─ 优化日志输出
│   ├─ 新增ego_agent_future
│   └─ 生成56个NPZ文件
│
├─ ✅ 项目文档完成
│   └─ 5个详细文档 + 2个导航
│
└─ ⏳ 模型集成中
    ├─ 待验证数据加载
    ├─ 待配置训练参数
    └─ 待启动首轮训练

预期
└─ 2026-02月 完成模型训练和评估
```

---

**🎉 欢迎加入项目！**

**最后更新**: 2026-01-30  
**维护者**: AI规划团队  
**下一步**: 阅读 [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md)

