# NPZ BEV 可视化工具 — 使用教程

一个高质量的鸟瞰图（Bird's Eye View, BEV）可视化工具，用于查看和分析自动驾驶数据集。

## 📋 目录

- [快速开始](#快速开始)
- [安装](#安装)
- [三种使用方式](#三种使用方式)
- [常见命令](#常见命令)
- [Web 界面指南](#web-界面指南)
- [与他人分享](#与他人分享)
- [可视化元素说明](#可视化元素说明)
- [故障排除](#故障排除)

---

## 快速开始

### 最简单的方式（Web 模式，推荐）

```bash
cd /home/project/lxg
python npz_visualizer.py --npz-dir data_processing/output/ --web
```

然后在浏览器打开显示的 URL（如 `http://localhost:8888`），就能看到动画了！

用键盘或按钮控制：
- **← / →** 上一帧 / 下一帧
- **Space** 播放 / 暂停
- **Home / End** 首帧 / 末帧
- **滑块** 跳转到任意帧

---

## 安装

### 依赖项
- Python 3.10+
- numpy, pandas, pyarrow
- matplotlib 3.10.7+
- Pillow, imageio（用于 GIF 动画）

### 检查依赖
```bash
conda activate project
python -c "import numpy, pandas, matplotlib, imageio; print('✓ All dependencies OK')"
```

如果缺少包，运行：
```bash
pip install imageio pillow
```

---

## 三种使用方式

### 1️⃣ Web 交互模式（最佳体验）

**启动 Web 服务器**：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --web
```

**输出示例**：
```
  ╔════════════════════════════════════════════════════════╗
  ║         NPZ BEV Viewer  —  Web Mode Active             ║
  ╠════════════════════════════════════════════════════════╣
  ║  本机访问:   http://localhost:8888                  ║
  ║  网络分享:   http://192.168.1.100:8888              ║
  ║  Frames:     11                                      ║
  ║  按 Ctrl+C 关闭服务器                                ║
  ╚════════════════════════════════════════════════════════╝
```

在浏览器打开 `http://localhost:8888` 即可。

**参数**：
- `--port 8888` — 改变端口（默认：8888）
- `--dpi 100` — 图像分辨率（默认：120，DPI越高越清晰，生成越慢）

---

### 2️⃣ GIF 动画模式

**生成 GIF 文件**：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 1
```

**参数**：
- `--fps 1` — 每秒帧数（默认：1，fps 2 = 快2倍，fps 0.5 = 慢2倍）
- `--dpi 100` — 图像分辨率（默认：120）
- `--output anim.gif` — 输出文件名

**输出**：
- `anim.gif` — 可以用任何图片查看器、邮件客户端或网页打开

---

### 3️⃣ PNG 序列模式

**生成单帧 PNG**：
```bash
python npz_visualizer.py --npz data_processing/output/input_RoadClass-HighWay_0000.npz
```
输出：`bev_input_RoadClass-HighWay_0000.png`

**生成批量 PNG 序列**：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --output frames/ --dpi 150
```
输出：`frames/frame_0000_*.png`, `frame_0001_*.png`, ...（每个 NPZ 一张图）

**参数**：
- `--dpi 150` — 分辨率（默认：120）

---

## 常见命令

| 需求 | 命令 |
|------|------|
| 用浏览器查看动画 | `python npz_visualizer.py --npz-dir data_processing/output/ --web` |
| 生成 GIF（1秒/帧） | `python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 1` |
| 生成 GIF（快速） | `python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 2` |
| 生成 GIF（超慢） | `python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 0.5` |
| 生成单帧 PNG | `python npz_visualizer.py --npz data_processing/output/input_RoadClass-HighWay_0000.npz` |
| 生成 PNG 序列 | `python npz_visualizer.py --npz-dir data_processing/output/ --output frames/` |
| 高分辨率输出 | `... --dpi 200` |
| 改变端口 | `python npz_visualizer.py --npz-dir data_processing/output/ --web --port 9999` |

---

## Web 界面指南

### 🎮 控制方式

#### 按钮
- **◀** — 上一帧
- **▶** — 播放 / 暂停（绿色 = 播放中）
- **▶** — 下一帧
- **进度条** — 拖拽跳转到任意帧
- **Speed 下拉框** — 改变播放速度（0.5x / 1x / 2x / 4x）

#### 键盘快捷键
| 按键 | 功能 |
|------|------|
| `←` / `→` | 上一帧 / 下一帧 |
| `Space` | 播放 / 暂停 |
| `Home` | 跳到首帧 |
| `End` | 跳到末帧 |

### 📊 底部信息栏

显示当前帧的详细信息：
- **File** — NPZ 文件名
- **Behavior** — 行为标签（如：straight, lane_change）
- **Speed** — ego 车辆当前速度（km/h）

---

## 与他人分享

### 方案 A：Web 服务器分享（适合实时协作）

在你的电脑运行服务器：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --web
```

他人在同一网络的任何电脑，用浏览器打开显示的 **网络 URL**（如 `http://192.168.1.100:8888`）。

**优点**：
- 实时同步
- 无需文件传输
- 支持多人同时查看

**缺点**：
- 需要服务器一直运行
- 仅限同一网络

---

### 方案 B：HTML 文件分享（推荐，无需服务器）

Web 模式会自动生成 `npz_viewer.html`（1.4MB）。

**分享方式**：
1. 📧 邮件发送 HTML 文件
2. 📁 拷到 U 盘 / 移动硬盘
3. ☁️ 上传到云盘（百度网盘、阿里云盘等）
4. 💾 放在网站上供下载

他人收到文件后，**直接在浏览器双击打开即可**，无需安装任何软件、无需 Python、无需网络连接。

**优点**：
- 完全独立，无依赖
- 可离线使用
- 单个文件，易于分享

---

### 方案 C：GIF 文件分享

```bash
python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 1
```

生成的 `anim.gif` 文件可以：
- 📧 邮件发送
- 💬 微信、QQ 分享
- 🌐 发到网页

**缺点**：
- 不可交互（无法暂停、拖拽）
- 文件较大（>300KB）

---

## 可视化元素说明

### Ego 车辆（主角车）
- **红色矩形** — ego 车身（当前位置，中心为原点）
- **蓝色线** — ego 过去轨迹（历史路径，渐变透明）
- **绿色线** — ego 未来轨迹（预测路径，带 2s/4s/6s 时间标记）
- **速度标签** — 当前速度，黑底红字

### Neighbor 车辆（其他车）
- **橙色矩形** — 普通车辆
- **红色矩形** — 大型车（卡车）
- **黄色矩形** — 行人（Ped）
- **蓝色矩形** — 自行车（Bike）
- **灰色矩形** — 静止车辆（速度 < 0.5 m/s）
- **黄色线 + 黄色圆点** — neighbor 过去轨迹
- **绿色虚线** — neighbor 未来轨迹

### 交通设施
| 元素 | 样式 | 说明 |
|------|------|------|
| **车道线** | 灰色虚线 | 道路车道边界，距离远会变淡 |
| **路沿** | 粉红色线 | 道路边界 |
| **停止线** | 红色粗线 | 红绿灯口、路口停止线 |
| **人行横道** | 黄色条纹 | 斑马线 |
| **交通灯** | 🔴 红/🟢 绿/🟡 黄 | 带标签 TL-R / TL-G / TL-Y |
| **路标** | 蓝色五角星 + 🔼🔽🔽 | 转向指示：↑直行 ←左转 →右转 ↑↓ 掉头 |
| **静态障碍** | 紫色 | 圆锥、护栏等 |

### 其他元素
- **黑色小点** — 导航路点（sdmap navi）

---

## 故障排除

### Q: 网页打不开？

**A**: 检查服务器是否运行：
```bash
# 确保在正确目录
cd /home/project/lxg

# 启动服务器
python npz_visualizer.py --npz-dir data_processing/output/ --web
```

然后在浏览器输入 URL（复制脚本输出的 URL 地址）。

---

### Q: 图片加载很慢？

**A**: 降低 DPI：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --web --dpi 80
```

DPI 越低越快，但图片会模糊。建议：
- 网络分享：`--dpi 80-100`
- 本地查看：`--dpi 120-150`
- 高质量输出：`--dpi 200+`

---

### Q: GIF 动画太快/太慢？

**A**: 调整 FPS：
```bash
# 太快 - 改为 0.5 fps（2秒/帧）
python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 0.5

# 太慢 - 改为 2 fps（0.5秒/帧）
python npz_visualizer.py --npz-dir data_processing/output/ --output anim.gif --fps 2
```

---

### Q: 服务器无法启动？

**A**: 端口被占用，改为其他端口：
```bash
python npz_visualizer.py --npz-dir data_processing/output/ --web --port 9999
```

然后访问 `http://localhost:9999`。

---

### Q: 生成的 HTML 文件很大（1.4MB）？

**A**: 这是正常的。HTML 文件内嵌了所有 11 张 PNG 图片（base64 编码）。

如果想减小，可以：
1. 降低 DPI：`--web --dpi 80`
2. 只可视化部分帧（编辑脚本的 NPZ 加载部分）

---

### Q: 在 Mac/Linux/Windows 上都能用吗？

**A**: 可以！所有系统都支持。唯一需要安装的是 Python 3.10+ 和依赖包。

---

## 常见问题

### Q: N0, N1, N2... 是什么意思？

**A**: 这是 neighbor 在数据中的 **索引号**，不是真实 ID。用来区分不同的其他车辆。

---

### Q: TL-R / TL-G / TL-Y 是什么？

**A**: 交通灯的颜色：
- **TL-R** — Red（红灯）
- **TL-G** — Green（绿灯）
- **TL-Y** — Yellow（黄灯）

---

### Q: 为什么有些 neighbor 没有标签？

**A**: 因为它们速度 > 1 km/h，才会显示速度。静止或慢速车辆只显示类型。

---

## 🚀 进阶用法

### 自定义端口和分辨率
```bash
python npz_visualizer.py \
  --npz-dir data_processing/output/ \
  --web \
  --port 7777 \
  --dpi 100
```

### 生成高质量静图（用于报告）
```bash
python npz_visualizer.py \
  --npz data_processing/output/input_RoadClass-HighWay_0005.npz \
  --dpi 300  # 高分辨率
```

### 生成演示 GIF（4 倍速）
```bash
python npz_visualizer.py \
  --npz-dir data_processing/output/ \
  --output demo_fast.gif \
  --fps 4 \
  --dpi 100
```

---

## 📝 总结

| 场景 | 推荐方式 | 命令 |
|------|---------|------|
| 自己快速查看 | Web 模式 | `... --web` |
| 展示给领导 | HTML 文件 | `... --web` 后发送 HTML |
| 制作报告 / PPT | PNG 单帧 | `... --npz <单个文件>` |
| 发送演示视频 | GIF 动画 | `... --output anim.gif` |
| 实时协作 | Web 服务器 | `... --web`，分享网络 URL |

---

## 📞 需要帮助？

如有问题，检查以下几点：
1. ✓ Python 版本 >= 3.10
2. ✓ NPZ 文件路径正确
3. ✓ 依赖包已安装（`pip install imageio pillow`）
4. ✓ 端口未被占用

---

**祝使用愉快！🎉**
