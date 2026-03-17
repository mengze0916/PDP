# 🚀 快速参考 - data_validation 更新

## ⚡ 30秒快速开始

```bash
# 验证最新NPZ文件
python validate_latest_npz.py

# 验证所有NPZ文件
python validate_all_npz.py
```

## 📊 关键指标

| 项目 | 值 | 状态 |
|------|-----|------|
| 邻车数量 | 8.5/32 | ✅ |
| 障碍物数量 | 1.1/16 | ✅ |
| 验证通过率 | 100% | ✅ |
| 错误数 | 0 | ✅ |

## 🔧 核心改进三步

### 1️⃣ base_processor.py (L195-215)
```
单行提取 → 多行提取
影响: 保留完整的多对象数据
```

### 2️⃣ neighbor_processor.py (L155-190)  
```
仅最新时刻 → 整个时间窗口
影响: 邻车数据覆盖范围 4-5倍提升
```

### 3️⃣ static_processor.py
```
单时间戳 → 时间窗口
影响: 能检测多个障碍物
```

## ✅ 验证输出解读

### 成功标志
```
✅ 邻车数量: 13/32 ✓
✅ 静态障碍物数量: 2/16 ✅ 检测到多个障碍物 - 修复有效！
✅ 验证通过 - 数据质量良好！
```

### 常见指标

- **邻车数量** - 该样本的邻车个数
- **数据填充率** - 非零元素比例（10-20%正常）
- **多个障碍物** - ✅ 表示修复生效

## 📝 验证脚本使用

```bash
# 单个文件
python validate_latest_npz.py

# 指定目录
python validate_latest_npz.py /path/to/npz_dir

# 批量验证
python validate_all_npz.py

# 查看报告
ls data_validation/validation_reports/
```

## 🎯 集成到workflow

```python
# 数据生成后自动验证
import subprocess

# 生成数据
subprocess.run([
    "python", "data_processing/main_label_based.py"
])

# 验证数据
result = subprocess.run([
    "python", "validate_latest_npz.py"
])

if result.returncode == 0:
    print("✅ 数据质量良好")
else:
    print("❌ 数据有问题")
```

## 🔍 新增验证器

### DataRichnessValidator
- ✓ 邻车数量检查
- ✓ 障碍物数量检查
- ✓ 填充率检查
- ✓ 修复效果验证

```python
from data_validation.validators import DataRichnessValidator

validator = DataRichnessValidator(config)
# 自动在主验证器中调用
```

## 📊 预期结果

### 邻车数量 (单位: 个)
```
最少: 5
最多: 16
平均: 8.5
```

### 障碍物数量 (单位: 个)
```
最少: 1
最多: 2
平均: 1.1
多个比例: 9.1%
```

### 数据完整度
```
无错误: 11/11 (100%)
警告: 69 (可接受)
通过: ✅
```

## 💡 常见问题

**Q: 数据填充率低是问题吗？**  
A: 不是。(32, 21, 13)的稀疏矩阵中10-20%是正常的。

**Q: 为什么只有1个文件有多个障碍物？**  
A: 数据集的特性。关键是当有多个时能正确提取。

**Q: 警告能忽略吗？**  
A: 是的。除非是ERROR/CRITICAL级别，否则仅供诊断。

## 📚 详细文档

- `data_validation/UPDATE_GUIDE.md` - 完整使用指南
- `REPAIR_AND_VALIDATION_SUMMARY.md` - 修复总结

## 🔗 文件位置

### 验证脚本
- `/validate_latest_npz.py` - 单个验证
- `/validate_all_npz.py` - 批量验证

### 验证器
- `/data_validation/validators/data_richness_validator.py`
- `/data_validation/validator.py` (已集成)

### 修复文件
- `/data_processing/processors/base_processor.py`
- `/data_processing/processors/neighbor_processor.py`
- `/data_processing/processors/static_processor.py`

---

**上次更新**: 2025-02-24  
**状态**: ✅ 完成并验证  
**覆盖**: 11个NPZ文件，100%通过率
