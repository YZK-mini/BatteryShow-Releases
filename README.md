# BatteryShow

极简、无感的 Windows 10 / 11 原生任务栏无线外设电量监控工具。纯 Rust + Win32 实现，绿色单文件即开即用，零第三方运行时依赖。

## 性能与体积（v0.5）

- **单文件体积**：**`~636 KB`**（即开即用，磁盘仅保留 `.exe` 与 1 份 `config.toml`，桌面零残留）
- **后台内存**：日常常驻 **`~1–2 MB`**（单 2.4G 外设实测低至 **`< 1 MB`**，因系统环境与蓝牙开启情况略有差异）
- **静默占用**：CPU 接近 **`0%`**，不注入任务栏、不修改外设硬件设置、全屏游戏自动降频与避让

## 核心功能

- **极简托盘与浮窗**：支持「动态电量 / 纯简静态 / 极简数字」三种单色图标，休眠时原样定格变灰、动鼠/按键约 0.5 秒自动唤醒亮起；悬停一行展示一台设备型号与百分比，支持**单击行快速钉选**主显、**中键点托盘立即刷新**；后台其他设备低电时主图标右上角亮起珊瑚红微点提示。
- **克制、诚实的电量体验**：
  - 首次启动检测到在线外设时原位点选添加（绝不擅自塞入无关旧设备）；
  - 离线外设保留本次会话最后电量与时效（如 `离线 42% · 3h前`），粗粒度设备诚实标注 `<10%`；
  - 低电量提供不抢焦点的右下角常驻卡片（任意处右键/中键即可关闭，全屏游戏自动暂避，插线充电自动收起）；插线充满静默显示 `已满`，绝不弹窗打扰。
- **主流外设原生支持**：
  - **2.4G / 有线键鼠**：MCHOSE、AULA、Logitech（含一拖多接收器）、Razer、SteelSeries、Corsair、ASUS ROG、VXE、ATK（含星闪）、VGN、WOBKEY、Rapoo、Attack Shark、AJAZZ、Apple Magic 等；
  - **无线耳机 & TWS 分体（`L / R / 盒`）**：Apple AirPods / Beats、Sony、Samsung、HUAWEI / HONOR、OPPO / OnePlus / realme、Nothing / CMF、Sennheiser、Bose，以及 HyperX / SteelSeries / Corsair / Logitech G / ROG 游戏耳机；
  - **游戏手柄 & 通用蓝牙**：DualSense / DS4、Switch Pro / Joy-Con、Xbox 手柄，以及 Windows 通用蓝牙 / BLE 设备；
  - **轻量扩展**：支持同目录 `rules.toml` 声明式扩展新 HID 设备、右键一键复制脱敏诊断报告，以及内置 SHA-256 校验的一键检查更新。

## 下载与安装

### 方式一：直接下载绿色单文件（推荐）
前往 [Releases 最新版本](https://github.com/YZK-mini/BatteryShow-Releases/releases/latest) 下载 **`BatteryShow.exe`**，双击运行即可（检测到在线外设时自动浮现一次点选卡，或右键任务栏图标 → **「添加设备」**）。

### 方式二：通过 Scoop 安装
```powershell
scoop bucket add batteryshow https://github.com/YZK-mini/BatteryShow-Releases
scoop install batteryshow
```
