# 采样步长配置修改

## 修改概述

**日期**: 2025-02-02  
**目的**: 将硬编码的采样步长（100ms）改为可配置参数（1s）

## 修改内容

### 1. config.py - 添加采样步长配置

**位置**: `data_processing/config.py` 中的 DataConfig 类

**修改内容**:
```python
# 采样配置
sampling_interval_s: float = 1.0  # 每秒采样一次
sampling_interval_ms: int = 1000  # 1000ms = 1s
sampling_interval_us: int = 1_000_000  # 1,000,000微秒 = 1秒（用于生成样本的采样步长）
```

**说明**:
- 新增 `sampling_interval_us` 参数，单位为**微秒**
- 默认值: 1,000,000微秒 = 1秒（替代原来的100ms）
- 这与现有的 `sampling_interval_s` 和 `sampling_interval_ms` 保持一致

### 2. label_based_generator.py - 使用配置参数

**位置**: `data_processing/label_based_generator.py` 的 `generate_samples_from_label()` 方法

**修改前**:
```python
# 生成均匀分布的采样点（每隔100ms）
step_us = 100_000  # 100ms
current_timestamps = np.arange(valid_start, valid_end, step_us, dtype=np.int64)
```

**修改后**:
```python
# 生成均匀分布的采样点（采样步长来自配置）
step_us = self.config.sampling_interval_us  # 从配置读取采样步长
current_timestamps = np.arange(valid_start, valid_end, step_us, dtype=np.int64)
```

**说明**:
- 改为从 `self.config.sampling_interval_us` 读取采样步长
- 不再使用硬编码的 100_000 值
- 支持灵活修改采样频率，无需改代码

## 效果对比

| 方面 | 修改前 | 修改后 |
|-----|-------|-------|
| 采样步长 | 100ms（硬编码） | 1s（可配置） |
| 配置位置 | - | config.py |
| 修改方法 | 修改代码 | 修改配置文件 |
| 单位一致性 | 有 100ms 杂糅 | 统一的微秒值 |

## 使用方法

### 默认采样（1秒）
```python
config = DataConfig()
# 默认使用 sampling_interval_us = 1_000_000（1秒）
generator = LabelBasedNPZGenerator(config)
```

### 自定义采样步长
```python
config = DataConfig()

# 修改为 100ms 采样
config.sampling_interval_us = 100_000  # 100毫秒

# 或修改为 500ms 采样
config.sampling_interval_us = 500_000  # 500毫秒

generator = LabelBasedNPZGenerator(config)
```

## 验证结果

✅ 配置参数成功添加到 DataConfig  
✅ label_based_generator.py 正确使用配置参数  
✅ 采样步长从 100ms 改为 1s（1,000,000微秒）  
✅ 代码已验证，无语法错误

## 后续说明

- 采样步长现在与其他采样相关配置保持一致
- 如需调整采样频率，直接修改 `config.sampling_interval_us` 即可
- 单位为微秒，便于精确控制采样间隔

---

*修改完成: 2025-02-02*
