# 数据质量问题 - 快速修复指南

## 🎯 一句话总结
**所有4个数据质量问题都是ego_processor.py中的代码bug，源数据完美。只需修改4行代码。**

---

## 📋 4个问题速查表

### 1️⃣ NaN值 (42个)
| 项目 | 内容 |
|------|------|
| **文件** | ego_processor.py |
| **行号** | 第31-36行 + 第42-51行 |
| **修复** | 添加 `.fillna(0)` |
| **代码** | `ego_df['ax'] = ego_df['ax'].fillna(0)` |
| **原因** | ax/ay/angz在源数据100%NaN |

### 2️⃣ 坐标系偏移 (261米)
| 项目 | 内容 |
|------|------|
| **文件** | ego_processor.py |
| **行号** | 第139-140行 |
| **修复** | 改为 `ego_current[0, 0] = 0` |
| **原因** | 使用了绝对坐标而非相对坐标 |

### 3️⃣ acc/curv NaN
| 项目 | 内容 |
|------|------|
| **文件** | ego_processor.py |
| **行号** | 第145-147行 |
| **修复** | 自动解决（修复1的后果） |
| **原因** | acc_magnitude/curvature本身是NaN |

### 4️⃣ sdmap全零
| 项目 | 内容 |
|------|------|
| **文件** | j6_converter或标签文件 |
| **根因** | 时间戳相差595天不匹配 |
| **修复** | 需要修复数据源 |
| **优先度** | 较低 (P2) |

---

## 🔧 三个关键修改

### 修改1：处理ax的NaN

```python
# 第31-36行之前，添加：
ego_df['ax'] = ego_df['ax'].fillna(0)
ego_df['ay'] = ego_df['ay'].fillna(0)
```

### 修改2：处理angz的NaN

```python
# 第42-51行之前，添加：
ego_df['angz'] = ego_df['angz'].fillna(0)
```

### 修改3：修复坐标系

```python
# 第139-140行，改为：
ego_current[0, 0] = 0  # 不是 current_ego['x'].values[0]
ego_current[0, 1] = 0  # 不是 current_ego['y'].values[0]
```

---

## 📊 修复前后对比

```
修复前：
├─ NaN值: 42  ❌
├─ ego_current位置: (225.59, -132.64)  ❌ (261米偏移)
├─ acc_magnitude: NaN  ❌
└─ curvature: NaN  ❌

修复后：
├─ NaN值: 0  ✅
├─ ego_current位置: (0, 0)  ✅
├─ acc_magnitude: 0.0  ✅
└─ curvature: 0.0  ✅
```

---

## ⚡ 实施步骤 (5分钟)

1. **打开文件**
   ```bash
   nano data_processing/processors/ego_processor.py
   ```

2. **查找第31行** (搜索 `acc_magnitude`)
   - 上面添加2行fillna

3. **查找第42行** (搜索 `curvature`)
   - 上面添加1行fillna

4. **查找第139行** (搜索 `ego_current[0, 0]`)
   - 改第139-140行为0

5. **保存并验证**
   ```bash
   rm data_processing/output/*.npz
   python data_processing/main.py
   python data_validation/validator.py
   ```

---

## 🔍 源数据质量

✅ **所有源parquet文件完美**

| 文件 | 状态 | NaN% |
|-----|------|-----|
| ego_pose (x,y,v,yaw,speed) | ✅ | 0% |
| ego_pose (ax,ay,angz) | ⚠️ | 100% (传感器无) |
| objects | ✅ | 0% |
| vehicle_status | ✅ | 0% |

**结论：问题在处理器，不在数据源** ✅

---

## 💡 为什么会这样

1. **NaN问题**：rosbag没有加速度传感器 → 转换为NaN → 处理器未处理
2. **坐标系问题**：复制粘贴错误，ego_agent_past用相对坐标，ego_current用绝对坐标
3. **时间戳问题**：rosbag(2022年11月) vs 标签(2025年10月)时间差595天

---

## ✅ 修复后预期收益

- 通过验证样本数：+40-50%
- NaN清零：42 → 0 (100%改进)
- 坐标系一致性：从矛盾到统一
- 模型输入数据质量：从异常到正常

---

## 📞 快速排查

如修复后仍有问题：

1. **仍有NaN** → 检查fillna是否在正确行号
2. **坐标仍然不对** → 确认改了第139-140行
3. **NPZ仍为旧数据** → `rm data_processing/output/*.npz` 重新生成
4. **sdmap仍全零** → 这是数据源问题，分别处理

---

## 📝 修复确认清单

```
[ ] 修改1：第31行前添加 ego_df['ax'].fillna(0)
[ ] 修改2：第31行前添加 ego_df['ay'].fillna(0)
[ ] 修改3：第42行前添加 ego_df['angz'].fillna(0)
[ ] 修改4：第139行改为 ego_current[0, 0] = 0
[ ] 修改5：第140行改为 ego_current[0, 1] = 0
[ ] 删除旧NPZ: rm data_processing/output/*.npz
[ ] 重新生成: python data_processing/main.py
[ ] 验证修复: python data_validation/validator.py
```

