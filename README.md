# BatteryShow

极简、无感的 Windows 无线外设电量托盘工具（纯绿色单文件，仅分发安装包）。

> **[下载最新绿色版 `BatteryShow.exe`](https://github.com/YZK-mini/BatteryShow-Releases/releases/latest)** · 兼容 **Windows 10 / 11 (x64)** · 双击即用

---

## 占用表现

| 指标 | 实测数据 |
| :--- | :--- |
| 程序体积 | **~680 KB**（单文件 `.exe`，零运行库依赖） |
| 后台内存占用 | **< 3 MB** |
| 静默 CPU 占用 | **~0%**（纯事件驱动，无后台空转定时器） |
| 磁盘残留 | **0 文件**（放桌面运行不生成多余文件，配置存于 `%APPDATA%\BatteryShow`） |

---

## 核心功能

- **极简悬停浮窗**：任务栏单色自适应电池图标，鼠标移上即刻弹出纯文字卡片（一行一设备）；充电中显示 `⚡ XX%`，有线充满显示 `有线`，休眠/离线自动变灰保留上次电量。
- **按需添加 & 真实型号识别**：首次启动为空列表，右键图标 → **添加设备** 仅列出本机实际接入的外设；主动向公版 2.4G 接收器查询真实型号（避免笼统显示 `2.4G Wireless Receiver` / `USB Receiver`），品牌名统一为英文。
- **主流外设覆盖**：
  - **2.4G / 有线键鼠**：Logitech、Razer、MCHOSE、AULA、VGN、VXE、ATK、Kysona、Pulsar、Scyrox、Lingbao、HATOR、AJAZZ、GANSS、Glorious、LAMZU、WLmouse 等（支持有线充电无缝切换、拔线去旧缓存及无线瞬态跳电防抖）；
  - **通用蓝牙**：Windows 蓝牙 / BLE 键鼠、手柄与耳机音箱；
  - **TWS 分体三显（左 / 右 / 盒 + 充电）**：Apple AirPods & Beats、Google Fast Pair、Samsung Galaxy Buds、HUAWEI FreeBuds / HONOR、Sony WF / WH、OPPO / OnePlus / realme。
- **轻量实用**：支持 **低电量提醒**（多设备同时低电自动合并为一条通知）、**开机自启** 与右键 **检查更新** 原地绿色升级。

---

## 快速使用

1. 前往 [Releases](https://github.com/YZK-mini/BatteryShow-Releases/releases/latest) 下载 `BatteryShow.exe`，放桌面或任意目录双击运行；
2. 右键任务栏电池图标 → **添加设备**，选择当前已连接的外设；
3. 鼠标悬停图标即可查看电量；有新版时右键 **检查更新** 自动原地更新。
