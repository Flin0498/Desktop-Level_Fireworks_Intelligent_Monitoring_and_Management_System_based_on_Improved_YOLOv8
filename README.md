# VisionScope Fire Guard

基于改进 YOLOv8 的桌面级烟火智能监控管理系统（Desktop-Level Fireworks Intelligent Monitoring and Management System based on Improved YOLOv8）。

系统在普通电脑上运行，同时接入多路 USB 摄像头、网络摄像头（RTSP/HTTP）和本地视频，实时识别火焰（fire）与烟雾（smoke），并完成告警、留证、回放和通知。

---

## 目录

1. [运行环境](#运行环境)
2. [安装与启动](#安装与启动)
3. [首次使用：设置向导](#首次使用设置向导)
4. [界面说明](#界面说明)
5. [接入摄像头](#接入摄像头)
6. [日常监控操作](#日常监控操作)
7. [告警机制](#告警机制)
8. [告警中心](#告警中心)
9. [进阶功能](#进阶功能)
10. [远程通知配置](#远程通知配置)
11. [输出文件](#输出文件)
12. [快捷键](#快捷键)
13. [配置文件说明](#配置文件说明)
14. [模型文件](#模型文件)
15. [无头模式](#无头模式)
16. [打包为独立程序](#打包为独立程序)
17. [常见问题](#常见问题)
18. [项目结构](#项目结构)
19. [测试](#测试)

---

## 运行环境

| 项目 | 要求 |
|------|------|
| 操作系统 | Windows 10/11（64 位）、macOS、Linux |
| Python | 3.9 或更高版本 |
| 硬件 | 普通 CPU 即可运行；有 NVIDIA 独立显卡时推理更快 |
| 依赖 | ultralytics、opencv-python、PyQt6、psutil、requests（见 `requirements.txt`） |
| 可选依赖 | pynvml（显示 NVIDIA GPU 占用）、pyinstaller（打包） |

---

## 安装与启动

### 1. 安装 Python

- 下载地址：https://www.python.org/downloads/
- 版本要求：Python 3.9 或更高
- Windows 安装时务必勾选「Add Python to PATH」

### 2. 获取项目

```bash
git clone https://github.com/Flin0498/Desktop-Level_Fireworks_Intelligent_Monitoring_and_Management_System_based_on_Improved_YOLOv8.git vision-scope-fire-guard
```

### 3. 一键启动

- **Windows：** 双击 `run.bat`
- **macOS / Linux：** 在项目目录执行 `bash run.sh`

启动脚本会检查 Python、在缺少依赖时自动执行 `pip install -r requirements.txt`，并检查 `best.pt` 是否存在。首次安装依赖需要联网，约 2~5 分钟。

### 4. 手动启动

```bash
python -m pip install -r requirements.txt
python main.py
```

推荐使用独立的 Conda 环境：

```bash
conda create -n fireguard python=3.10 -y
conda activate fireguard
python -m pip install -r requirements.txt
python main.py
```

### Windows + Anaconda 说明

Anaconda 自带的 MSVC 运行库可能与 PyQt6 冲突，表现为启动时报 `WinError 127` 或 `DLL load failed while importing QtCore`。`main.py` 在导入 PyQt6 之前会预加载系统 `System32` 下的运行库和 PyQt6 自带的 Qt DLL，直接运行 `python main.py` 即可。

---

## 首次使用：设置向导

`config.json` 中没有任何摄像头时，程序启动后会自动弹出「VisionScope 设置向导」，此时「启动全部」按钮不可用。

1. **欢迎页**：点击「下一步」。
2. **添加摄像头**：在「选择添加方式」中选一种，可多次添加：
   - 本地 USB 摄像头：点击「扫描本地摄像头」，再点击扫描结果按钮添加；
   - 网络摄像头（RTSP / HTTP）：填写名称和地址，点击「添加」；
   - 视频文件：点击「浏览文件...」选择本地视频（mp4 / avi / mkv / mov）。
   页面下方显示「已添加: N 个摄像头」。至少添加一个摄像头才能进入下一步。
3. **完成页**：点击「完成」保存到 `config.json`。

按提示**重启程序**后，新配置生效。

---

## 界面说明

主窗口分为三部分：

**顶部状态栏**：在线路数（如 `在线: 2/3`）、今日告警数、CPU / 内存 / GPU 占用（每 2 秒刷新）、网络状态、当前时间。

**左侧监控网格**：默认 12 个画面格，超过 12 路时自动扩展并可滚动。每格显示摄像头名称、状态灯（ONLINE / RECONNECTING / OFFLINE / EOF）、实时 FPS 和目标数。

- 双击画面：打开「画面放大」窗口，实时同步该路画面；
- 拖动一个画面到另一个画面上：交换位置，顺序自动保存到 `config.json`。

**右侧标签页**：

| 标签页 | 内容 |
|--------|------|
| 控制台 | 启动全部 / 停止全部、导入视频 / 导入图片、暂停全部、摄像头管理、消音；置信度滑块与智能阈值顾问；保存截图、主题切换；热力图、ROI 关注区域、校园火情态势图 |
| 告警中心 | 日期选择、搜索与等级筛选、导出、24 小时时间轴、告警列表、告警统计 |
| 系统状态 | 主画面的状态、推理用时、目标数、最高置信度；检测详情表（序号、类别、置信度、坐标）；火焰蔓延趋势图 |

网格中的第一路称为**主画面**，系统状态页显示的是主画面的数据。

---

## 接入摄像头

入口：右侧「控制台」→「⚙ 摄像头管理」。管理窗口上方有四个添加方式：

| 标签页 | 操作 |
|--------|------|
| 本地摄像头 | 点击「扫描本地摄像头」，对每个结果可「预览」或「添加」。macOS 下会显示设备名称 |
| 网络摄像头 (RTSP) | 分栏填写协议、用户名、密码、IP、端口和路径，自动拼接地址，点击「添加到列表」 |
| 局域网扫描 | 点击「扫描局域网设备」，扫描本机所在 /24 网段的 554、8554（RTSP）和 80、8080、8000（HTTP）端口，发现设备后一键添加 |
| 视频文件 | 点击「选择视频文件」，支持 mp4 / avi / mkv / mov |

下方摄像头列表支持：「预览」「停止」「删除选中」「测试连接」「上移」「下移」。确认后点击「保存并应用」写入 `config.json`，**重启程序后生效**。

**RTSP 密码不想明文写入配置时**，可在地址中使用环境变量占位符，程序启动时自动替换：

```json
{"id": "cam02", "name": "Lab-01", "source": "rtsp://admin:${CAM_PASS}@192.168.1.20:554/stream1"}
```

---

## 日常监控操作

| 操作 | 说明 |
|------|------|
| ▶ 启动全部 | 为每路摄像头启动一个采集+推理线程 |
| ■ 停止全部 | 停止所有线程，画面显示「已停止」 |
| ‖ 暂停全部 / ▶ 继续全部 | 暂停或恢复所有线程（快捷键 `Space`） |
| ▤ 导入视频 | 选择 mp4 / avi 文件，在主画面播放并检测 |
| ▦ 导入图片 | 选择 jpg / png 图片，在主画面做单张检测；最高置信度达到阈值时直接生成一条告警 |
| 置信度滑块 / 数值框 | 范围 0~100，启动时取 `alarm.conf_threshold` 换算的百分数（默认 50）；两者联动，拖动滑块或修改数值框后立即作用于所有运行中的摄像头 |
| ◉ 保存截图 | 保存主画面当前帧（快捷键 `Ctrl+S`） |
| 切换浅色 / 切换深色 | 切换主题，并写回 `config.json` |

本地视频按原始帧率播放，播完后画面显示「播放结束」。网络流断开或超过 5 秒没有新画面时，该路显示 RECONNECTING 并自动重连。

---

## 告警机制

**触发规则：**

- 每路摄像头每隔 `alarm.interval_s`（默认 0.2 秒）推理一次；
- 一次推理中最高置信度达到阈值即记为“命中”，未命中时连续计数清零；
- 连续命中次数达到 `alarm.hit_threshold`（默认 3 次）时触发一次告警；
- 同一摄像头两次告警至少间隔 `alarm.cooldown_seconds`（默认 10 秒）；
- 设置了 ROI 关注区域的摄像头，只有检测框中心点落在区域内才算命中；
- 火焰蔓延趋势判定为 spreading 时，生成等级为 `spreading` 的告警。

**触发后的动作：**

1. 主窗口边框红色闪烁、系统蜂鸣、右下角弹出「火警告警」通知；
2. 对应画面边框高亮 2 秒；
3. 自动切换到「告警中心」并新增一行记录；
4. 保存原图和带检测框的标注图；
5. 录制告警前后各 3 秒的视频片段（`.mp4`）；
6. 写入事件 CSV 和 SQLite 数据库；
7. 已配置时，推送钉钉 / 企业微信 / 邮件通知。

点击「✕ 消音」或按 `ESC` 可停止闪烁和蜂鸣。

---

## 告警中心

| 功能 | 说明 |
|------|------|
| 日期选择 | 点击日期按钮打开日历，有告警记录的日期以橙色高亮；选中某天即显示当天记录，点「返回今日」回到当天 |
| 搜索 | 按摄像头或时间关键字筛选 |
| 等级筛选 | all / confirm / warn |
| 导出 | 将当前筛选结果导出为 CSV（UTF-8 BOM，可直接用 Excel 打开），快捷键 `Ctrl+E` |
| 时间轴 | 24 小时告警分布，点击标记打开对应告警详情 |
| 告警列表 | **单击**任意一行打开「告警详情」：显示时间、摄像头、等级、置信度、原图、标注图；有录像时可点击「▶ 播放告警录像」回放 |
| 告警统计 | 当日总数、告警最多的摄像头、平均置信度 |

告警存储在 SQLite 中，程序重启后自动加载当天记录。

---

## 进阶功能

### 智能阈值顾问

「控制台」→「智能阈值顾问」。根据当前查看日期的告警频率和置信度分布，为每路摄像头给出「上调 / 下调 / 保持」建议，并给出全局推荐阈值。推荐值与当前值不同时，可点击「一键应用」。

### 检测热力图

「开启热力图」后，持续累积各路检测区域，半透明叠加在实时画面上，用于观察高发位置。再次点击关闭。

### ROI 关注区域

「ROI 关注区域」打开编辑窗口：

1. 选择摄像头；
2. 在画面上依次点击，绘制多边形顶点；
3. 「完成当前区域」结束一个多边形，可继续绘制多个；
4. 「撤销 (Ctrl+Z)」删除上一个点，「清除全部」清空；
5. 「保存」写入 `roi_config.json`。

### 校园火情态势图

「校园火情态势图」打开地图窗口：点击「加载地图」导入校园平面图（项目目录下的 `campus_map.png` 会被自动加载），拖动摄像头图标到实际位置，点击「保存布局」。布局和底图路径保存在 `map_layout.json`，下次打开自动恢复。发生告警时对应位置出现红色脉冲光环，点击图标可查看该路实时画面。

### 火焰蔓延趋势

「系统状态」页底部显示主画面的火焰面积变化曲线，趋势分为 stable（稳定）、growing（增长）、spreading（蔓延）三级。

### 低光增强

在 `config.json` 中设置 `"enhance": {"low_light": true}` 后，画面平均亮度低于 60 时自动做 CLAHE 增强再推理。

---

## 远程通知配置

在 `config.json` 中加入 `webhook` 段，留空的项不会发送：

```json
"webhook": {
  "dingtalk_url": "https://oapi.dingtalk.com/robot/send?access_token=xxx",
  "wecom_url": "https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=xxx",
  "email": {
    "smtp_host": "smtp.example.com",
    "smtp_port": 587,
    "from": "sender@example.com",
    "password": "授权码",
    "to": ["admin@example.com"]
  }
}
```

- 钉钉 / 企业微信：在群里添加自定义机器人，复制 Webhook 地址；
- 邮件：使用 SMTP + TLS，`password` 填邮箱的 SMTP 授权码；
- 通知在后台线程发送，HTTP 超时 5 秒；发送失败只写日志，不影响检测。

---

## 输出文件

默认输出目录为 `results/`（由 `output_dir` 配置）：

| 文件 | 内容 |
|------|------|
| `results/alarms/<摄像头>_<时间>_orig.jpg` | 告警原图 |
| `results/alarms/<摄像头>_<时间>_annotated.jpg` | 告警标注图 |
| `results/alarms/<摄像头>_<时间>_clip.mp4` | 告警前后录像 |
| `results/events.csv` | 告警事件流水 |
| `results/alarms.db` | 告警数据库（SQLite） |
| `results/app.log` | 运行日志（单个 1MB，保留 3 个备份） |
| `results/Result_<时间>.jpg` | 手动截图 |
| `results/alarms_<时间>.csv` | 默认的导出文件名 |
| `roi_config.json` | ROI 区域配置 |
| `map_layout.json` | 校园地图布局 |

程序启动时会检查输出目录是否可写，不可写时弹窗提示并退出。

---

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| `F11` | 全屏 / 退出全屏 |
| `Space` | 暂停 / 继续全部 |
| `Ctrl+S` | 保存主画面截图 |
| `Ctrl+E` | 导出告警 CSV |
| `ESC` | 消音（停止蜂鸣和闪烁） |
| 双击画面 | 放大查看 |
| 单击告警行 | 打开告警详情和录像 |

---

## 配置文件说明

`config.json` 缺少的字段自动使用默认值；文件不存在或 JSON 格式错误时整体使用默认配置。

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `model_path` | 模型权重路径 | `best.pt` |
| `output_dir` | 输出目录 | `results` |
| `cameras` | 摄像头列表，每项含 `id`、`name`、`source` | `[]` |
| `alarm.conf_threshold` | 启动时的置信度阈值（0~1），界面滑块与数值框据此初始化；运行中以界面调整后的值为准 | `0.5` |
| `alarm.hit_threshold` | 连续命中次数 | `3` |
| `alarm.cooldown_seconds` | 同一摄像头告警冷却秒数 | `10` |
| `alarm.interval_s` | 每路推理间隔（秒） | `0.2` |
| `grid_cols` | 网格列数（最多 4）；设为 `0` 时按窗口宽度自动计算 | `3` |
| `theme` | 主题：`dark` / `light` | `dark` |
| `perf.max_fps` | 每路推理帧率上限（0 = 不限制） | `0` |
| `perf.infer_size` | 推理前按长边缩放的像素（0 = 不缩放） | `0` |
| `perf.heartbeat_timeout` | 网络流无新画面多少秒后重连 | `5.0` |
| `clip.pre_seconds` / `clip.post_seconds` | 告警录像前 / 后秒数 | `3` / `3` |
| `enhance.low_light` | 低光增强开关 | `false` |
| `logging.level` | 日志级别 | `INFO` |
| `webhook` | 远程通知，见上文 | 空 |

`source` 的写法：USB 摄像头用数字编号（`0`、`1`），网络摄像头用 `rtsp://` 或 `http://` 地址，本地视频用文件路径。

---

## 模型文件

- 默认模型：`best.pt`，YOLOv8n 结构，检测 2 类：`fire`、`smoke`，输入尺寸 640；
- 更换模型：把新的 `.pt` 文件放入项目目录，修改 `config.json` 中的 `model_path`，重启程序；
- 模型文件缺失或无法加载时，程序弹出「模型加载失败」并退出。

---

## 无头模式

不打开界面，只做后台推理、告警截图、事件 CSV 记录和远程通知（不录制告警视频、不写数据库、不使用 ROI），适合长期值守：

```bash
python main.py --headless
```

使用 `config.json` 中的摄像头和告警参数，按 `Ctrl+C` 退出。没有配置摄像头时直接退出。

---

## 打包为独立程序

```bash
bash build.sh
# 或
python -m pip install pyinstaller
python -m PyInstaller build_app.spec --noconfirm
```

输出在 `dist/VisionScope/`：Windows 双击 `VisionScope.exe`，macOS 双击 `VisionScope`。`best.pt` 与 `config.json` 会一并打包。

---

## 常见问题

| 现象 | 处理方法 |
|------|----------|
| 启动报 `No module named ultralytics` 等 | 执行 `python -m pip install -r requirements.txt` |
| 启动报 `WinError 127` / `DLL load failed` | 使用本仓库的 `main.py` 启动；仍失败时新建 Conda 环境重装依赖 |
| 提示「模型加载失败」 | 确认 `best.pt` 存在，或 `model_path` 指向有效的 `.pt` 文件 |
| 提示「输出目录不可写」 | 检查 `results/` 的写权限，或修改 `output_dir` |
| 「启动全部」不可用 | 尚未配置摄像头，完成设置向导或在摄像头管理中添加后重启 |
| 画面显示 OFFLINE | 检查摄像头编号 / 地址，在摄像头管理中用「测试连接」确认 |
| 画面反复 RECONNECTING | 网络流不稳定，检查网络和摄像头供电 |
| 帧率低 | 设置 `perf.infer_size`（如 640）或 `perf.max_fps`，关闭其他占用显卡的程序 |
| 误报多 | 提高置信度阈值或 `alarm.hit_threshold`，或用 ROI 限定检测区域，也可参考智能阈值顾问 |
| 摄像头修改后没变化 | 摄像头管理保存后需要重启程序 |
| 没有收到钉钉 / 企业微信 / 邮件 | 检查 `webhook` 配置，查看 `results/app.log` 中的发送失败记录 |

---

## 项目结构

```
main.py                     入口（主窗口 / 无头模式）
run.bat / run.sh            一键启动脚本
build.sh / build_app.spec   打包脚本与配置
config.json                 运行配置
best.pt                     YOLOv8 模型权重
requirements.txt            依赖清单
core/                       检测与告警核心
  capture_worker.py           采集 + 推理线程、断线重连、告警录像缓冲
  alarm_logic.py              连续命中与冷却判定
  alarm_saver.py              告警截图保存（兼容中文路径）
  alarm_clip.py               告警录像保存（mp4）
  alarm_db.py                 告警 SQLite 持久化
  alarm_exporter.py           告警 CSV 导出
  event_logger.py             事件 CSV 记录
  alert_flash.py / alert_beep.py  闪烁与蜂鸣状态
  notifier.py                 钉钉 / 企业微信 / 邮件通知
  threshold_advisor.py        智能阈值顾问
  spread_analyzer.py          火焰蔓延趋势
  heatmap_accumulator.py      检测热力图
  image_enhance.py            低光增强（CLAHE）
  roi_manager.py              ROI 区域管理
  network_scanner.py          局域网设备扫描
  system_monitor.py           CPU / 内存 / GPU 监控
ui/                         界面组件
  panels.py                   状态栏与三个标签页
  components.py               画面格与网格布局
  camera_manager.py           摄像头管理
  setup_wizard.py             首次设置向导
  roi_editor.py               ROI 编辑器
  campus_map.py               校园火情态势图
  timeline_widget.py          告警时间轴
  trend_chart.py              蔓延趋势图
  clip_player.py              告警录像回放
  theme.py / toast.py / utils.py  主题、通知气泡、工具函数
utils/                      配置与日志
  config_loader.py            配置加载与默认值合并
  camera_config.py            视频源归一化、环境变量替换、配置写回
  logging_setup.py            日志系统
tests/                      单元测试（35 个测试文件，115 项）
```

---

## 测试

```bash
python -m pytest tests/ -v
```

---

## License

For academic use.
