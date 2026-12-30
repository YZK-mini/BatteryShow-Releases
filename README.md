# BatteryShow

极简、无感的 Windows 10 / 11 原生任务栏无线外设电量监控工具。纯 Rust + Win32 原生实现，绿色单文件即开即用，无需安装任何运行库。

## 性能与体积

- **单文件体积**：`~870 KB`（零 Electron / WebView2 / .NET 依赖，桌面零残留）
- **后台内存**：`< 3 MB`（内嵌 Windows SegmentHeap、禁 IME 注入、检查更新在独立短命子进程运行，主进程零网络 DLL 驻留）
- **静默 CPU**：`~0%`（零打开 HID 拓扑缓存 + 全屏游戏分级降频 + 2.4G 键盘防写唤醒）

## 核心功能

- **极简任务栏体验**：支持「动态电量 / 纯简静态 / 极简数字」三种克制单色托盘图标（自动追踪最低电量或钉选主显）；鼠标悬停即显纯文字圆角卡片（带低电/充电微语义色与活跃时长续航预估 `约 XXh`），右键菜单适配 Win11 原生深浅色。
- **无焦点常驻低电量卡片**：低于阈值时在右下角显示极简圆角提示卡片（绝不抢占游戏/输入焦点），手动点 `×` 或插线充电后自动收起。
- **广泛原生协议覆盖（~95% 主流外设）**：
  - **2.4G / 有线键鼠与一拖多接收器**：Logitech（Bolt / Unifying / Lightspeed 一拖多槽位拆分与实时型号识别）、Razer、SteelSeries、Corsair（Bragi SLIPSTREAM 多槽）、ASUS ROG（含 Omni 一拖二）、MCHOSE、AULA、VXE、ATK（含星闪 NearLink）、VGN、WOBKEY、Glorious、LAMZU、WLmouse、Pulsar、Rapoo、Attack Shark、AJAZZ、Apple Magic 键鼠触控板等；
  - **无线耳机 & TWS 分体三显（`L / R / 盒`）**：Apple AirPods / Beats、Nothing / CMF、Sennheiser、Bose、Sony、Samsung Galaxy Buds、HUAWEI / HONOR、OPPO / OnePlus / realme、Google Fast Pair，以及 SteelSeries / Corsair / HyperX / Logitech G / ROG 游戏耳机；
  - **游戏手柄**：PlayStation DualSense / DS4、Switch Pro / Joy-Con、Xbox Wireless Controller；
  - **外置规则扩展**：支持 `rules.toml` 声明式扩展与右键「一键复制脱敏诊断报告」。
- **安全原地更新**：支持开机自启（同步任务管理器启动状态）与一键检查更新（HTTPS 白名单 + 原生 SHA-256 校验 + 预检原地替换）。

## 下载与安装

### 方式一：直接下载绿色单文件（推荐）
前往 [Releases 最新版本](https://github.com/YZK-mini/BatteryShow-Releases/releases/latest) 下载 **`BatteryShow.exe`**，双击运行后右键任务栏电池图标 → **「添加设备」** 即可。

### 方式二：通过 Scoop 安装
```powershell
scoop bucket add batteryshow https://github.com/YZK-mini/BatteryShow-Releases
scoop install batteryshow
```
