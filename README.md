# BatteryShow

极简、无感的 Windows 10 / 11 原生任务栏无线外设电量监控工具。纯 Rust + Win32 原生实现，绿色单文件即开即用，零第三方运行时依赖。

## 性能与体积（v0.5.0）

- **单文件体积**：**`~646 KB`**（零 Electron / WebView2 / .NET 依赖，内嵌 PE 版本信息与 `SegmentHeap` 清单，桌面零残留）
- **后台内存**：任务管理器常驻 **`< 1 MB`**（总提交 **`< 3 MB`**；仅 `19` 个基础静态 DLL，WinRT/OLE/蓝牙 GATT/XInput/更新网络全部按需延迟或短命子进程加载，禁 IME 注入）
- **静默 CPU**：**`~0%`**（静默态 **0 活跃定时器** + 零打开 `cfgmgr32` HID 拓扑缓存 + 全屏游戏分级降频 + 2.4G 键盘防写唤醒）

## 核心体验

- **初见即显 · 原位点选纳管**：首次启动检测到在线外设时，静默浮现 1 次无焦点点选卡，单击外设或「全部添加」即原位消融为正式卡，无需繁琐向导。
- **博朗（Braun）极简托盘与浮窗**：
  - 支持「动态电量 / 纯简静态 / 极简数字」三种克制单色图标；后台任意在线未充设备低电或收敛续航 `< 1h` 时，主图标右上角亮起带 `1px` 挖空隔离环的 2.5px 珊瑚红微点；
  - 浮窗采用瑞士双轨垂直右对齐，支持**单击行即时钉选**、**托盘中键即时刷新**、**跨重启断电余温**（`离线 42% · 3天前`）、粗粒度设备诚实 `<10%` 标注与 TWS `L / R / 盒` 逐段微着色。
- **`<1ms` 零阻塞右键与无焦点低电卡**：右键菜单零主线程 I/O 瞬弹（支持低电量总开关与 `10/15/20/30%` 阈值）；低电量常驻卡片按需懒创建、真全屏游戏自动暂避、光标在卡片任意处**右击或中键**即可无焦点拂去；插线充满后浮窗静默显示单色 `已满`。
- **广泛原生协议支持**：
  - **2.4G / 有线键鼠与一拖多接收器**：MCHOSE、AULA、Logitech（Bolt / Unifying / Lightspeed 一拖多拆分）、Razer、SteelSeries、Corsair（Bragi SLIPSTREAM 多槽）、ASUS ROG（含 Omni 一拖二）、VXE、ATK（含星闪 NearLink）、VGN、WOBKEY、Glorious、LAMZU、WLmouse、Pulsar、Rapoo、Attack Shark、AJAZZ、Apple Magic 键鼠触控板等；
  - **无线耳机 & TWS 分体（`L / R / 盒`）**：Apple AirPods / Beats、Nothing / CMF、Sennheiser、Bose、Sony、Samsung Galaxy Buds、HUAWEI / HONOR、OPPO / OnePlus / realme、Google Fast Pair，以及 SteelSeries / Corsair / HyperX / Logitech G / ROG 游戏耳机；
  - **游戏手柄**：PlayStation DualSense / DS4、Switch Pro / Joy-Con、Xbox Wireless Controller；
  - **自定义扩展**：支持同目录 `rules.toml` 声明式扩展（热重载 + `--test-rule` 实机试读）、右键「一键复制脱敏诊断报告」与 `--json` 输出。
- **安全原地更新**：HTTPS 白名单 + 原生 CNG **SHA-256 Fail-Closed** 校验 + 下载进度窗 + 预检原地替换。

## 下载与安装

### 方式一：直接下载绿色单文件（推荐）
前往 [Releases 最新版本](https://github.com/YZK-mini/BatteryShow-Releases/releases/latest) 下载 **`BatteryShow.exe`**，双击运行即可（检测到在线外设时自动浮现一次点选卡，或右键任务栏图标 → **「添加设备」**）。

### 方式二：通过 Scoop 安装
```powershell
scoop bucket add batteryshow https://github.com/YZK-mini/BatteryShow-Releases
scoop install batteryshow
```
