<h1 align="center">昊铂轻控（Hyptec Light）</h1>

<p align="center"><strong>面向昊铂 GT / HT 车主的轻量化 Android 车控应用 —— 车况、3D 车模、桌面小组件、蓝牙钥匙、温控充电与车外视频一屏直达。</strong></p>

<p align="center">
  <kbd>Android 1.0.0 正式版</kbd> · <kbd>Carbon v8 / v8.1</kbd> · <kbd>GT &amp; HT 双车型 3D</kbd> · <kbd>Android 8.0+</kbd>
</p>

<p align="center">
  <a href="#hyptec-download">📦&nbsp;下载与进度</a> ·
  <a href="#hyptec-changelog">🆕&nbsp;0.6.21→1.0.0 更新</a> ·
  <a href="#hyptec-vehicle">🚘&nbsp;爱车与 3D</a> ·
  <a href="#hyptec-widgets">🖥️&nbsp;桌面小组件</a> ·
  <a href="#hyptec-keys">🔑&nbsp;蓝牙钥匙</a> ·
  <a href="#hyptec-comfort">🌡️&nbsp;温控</a> ·
  <a href="#hyptec-energy">⚡&nbsp;能源与充电</a> ·
  <a href="#hyptec-trips">📊&nbsp;行程</a> ·
  <a href="#hyptec-guard">🛡️&nbsp;守护</a> ·
  <a href="#hyptec-account">⚙️&nbsp;我的</a>
</p>

昊铂轻控是一个独立开发的第三方 Android 应用，聚焦日常高频用车场景：出门前查看真实续航、预设空调与电池温控、通过桌面小组件免开 App 控车；靠近车辆自动蓝牙无感解锁，停车后查看位置、驻车照片、哨兵与车外四路实时画面；补能时检索附近免费权益电站、扫码直连启停与明细结算。

> **项目声明**
>
> 昊铂轻控为独立开发的第三方项目，与昊铂及广汽无官方隶属或背书关系。品牌及车型名称仅用于说明适配对象，商标与相关素材权利归各自权利人所有。权利人可通过 [GitHub Issues](https://github.com/mk244919070/hyptec-light-control/issues) 联系维护者核实处理。

<a name="hyptec-download"></a>

## 📦 下载安装与能力总览

- **最新正式版安装包**：前往 [GitHub Releases](https://github.com/mk244919070/hyptec-light-control/releases) 下载 `hyptec-light-1.0.0.apk`（44.22 MiB，Android 8.0 / API 26+，16 KB 页对齐）。
- **SHA-256 校验值**：`b0791c871a6368eadee0810814a7f6f1c1b85c373ed21c5be573320a36682787`
- **公开版安全说明**：公开发布包已彻底剥离开发者个人测试车辆蓝牙私钥、证书与车辆 MAC（需用户使用本人账号登录后在「蓝牙钥匙」中签发个人专属数字钥匙）。

| 状态 | 能力范围 |
| :--- | :--- |
| **1.0.0 正式版已完整接入** | 账号登录、**GT（9 色）+ HT（12 色 / 5 内饰）双车型 3D 车模**、**Carbon v8.1 三规格桌面小组件（4×3 / 4×2 / 4×1，免开 App 控车）**、全量远程车控（挂 P 挡放行 / 行驶中拦截）、**电池温控**、空调温度/风量开启前预设、Carbon 滚轮预约（空调/充电/哨兵）、蓝牙数字钥匙（7 跳建钥 / 无感解闭锁 / 校准 / 同 `keyId` 云端重签 / 云端应急钥匙 `0626` / `00 10` 实时帧）、公共权益充电全链路（20km 筛选 / 分时电价 / 扫码 / HTTP+WS 启停结算）、**车外画面面板内嵌直播 + 竖屏全屏**、驻车照片与定位、行程统计（Carbon 三列日期滚轮）、分层存储清理。 |
| **当前边界 / 待后续规划** | ① 纯蓝牙离线按键主动控车（`58 20` 依赖系统 TEE 密钥绑定，蓝牙当前用于无感解闭锁与实时车况读取，主动控车走云端通道与云端应急钥匙）；② 多车同屏日常切换管理与门牌级逆地理编码；③ 蓝牙离车落锁震动反馈与划掉多任务后的进程保活增强；④ 哨兵历史告警事件列表（待补服务端事件接口）。实际功能随车辆配置、网络与账号授权情况生效。 |

> 说明：下方界面截图截取自 Carbon v8 设计评审与桌面小组件 Carbon v8.1 渲染预览，用于展示实际界面布局与交互形态，截图中的数据为演示值。

<a name="hyptec-changelog"></a>

## 🆕 从 0.6.21 到 1.0.0 正式版更新全览

相比上一个公开记录的 `0.6.21` 体验版，历经 `0.6.22` → `0.6.23` → `0.6.24` → `0.6.25` 到 **`1.0.0` 正式版** 的核心演进如下：

| 版本 | 核心更新内容 |
| :--- | :--- |
| **1.0.0 正式版** | • **Carbon v8 视觉与交互**：行程自定义日期升级为 Carbon 三列日期滚轮（年/月/日）与快捷区间胶囊；换装 Apple Hierarchical v3.1 图标。<br>• **桌面小组件 Carbon v8.1**：新增 `4×3「天际大舷窗」`（196dp 垂直居中卡片），共 4×3 / 4×2 / 4×1 三规格；升级全卡无缝昼夜蓝天/星月背景，严格同步系统深浅色对比度；**新增 HT SUV 专属三规格布局**与电池温控状态显示。<br>• **车外画面内嵌直播 + 竖屏全屏**：取消弹窗，直接在「车外画面」面板圆角视口内嵌实时播放（拖拽/切机位无缝追踪），右下角支持一键竖屏全屏及 `1×–3×` 捏合缩放。<br>• **16 项精细修复与安全治理**：修复四门俯视图右门误亮、预约滚轮被轮询冲刷、Android 14–16 蓝牙广播兼容、`WidgetRenderer` 异步防卡顿等；公开版剥离个人测试车辆私钥与证书。 |
| **0.6.25** | • **GT / HT 双车型 3D 接入与优化**：预烘焙 `ht/paint.pmrem.bin` 消除卡顿，驻车自动休眠停帧；支持爱车/设置页/小组件车型匹配与关门态车漆同步。<br>• **电池温控实装**：端到端接入电池温控，置顶爱车「更多功能」并在温控/能源页同步状态。<br>• **车控与驻车修复**：下车 P 挡/驻车制动拉紧允许远控，根治驻车休眠「车况已过期」卡死；支持开启空调前预设目标温度与风量。<br>• **充电与交互升级**：电站新增 `3/5/10/20km` 双源筛选与自动刷新、插枪校验；全 App 预约全面换装 Carbon 双列时间滚轮与小组件 3×3 视觉选键；车控下发与回读全链路提速。 |
| **0.6.24** | • **Carbon 旗舰 v7 全量视觉与暗黑精修**：修复车况胎压贴边裁切，完善守护/温控/充电枪暗黑对比度，行程统计接入字体缩放。<br>• **桌面小组件 Carbon v7.3**：纯图标零遮挡/抗系统大字体防截断重构；打通 9 色官方车漆与小组件同步；新增存储分层占比条与预约空调冷暖滑块。 |
| **0.6.23** | • **桌面小组件初版（Carbon v7.2）**：推出原生 4×2 / 4×1 小组件与后台免开 App 控车（5s 原位轻确认）。<br>• **12-01 充电全量升级**：补全 24h 分时电价弹窗、免停去重、竖排突出尾号 4 位枪位、权益卡「✓ 已选择」、WebSocket `permessage-deflate` 解压与 `STOP_CHARGE`、充电剩余时间/时长实时刷新。<br>• **稳定与清理**：挂 P 挡精准判驻车、修复车外视频能力丢失、启用 HTTP 长连接池与后台自动清理过期日志缓存。 |
| **0.6.22** | • **Carbon v6 完整版与充电闭环**：3D 车控防提前动画与防窗控震荡、免 GMS 原生定位（WGS-84→GCJ-02）、11-29 充电认证/解锁/结算闭环、19 张分层车况俯视图与纯驻车照片展示。 |

<a name="hyptec-vehicle"></a>

## 🚘 爱车 · 双车型 3D 车模、车况与常用车控

<p align="center">
  <img src="screenshots/home.png" width="230" alt="Carbon v8 爱车首页，展示续航、电量、3D 车模与常用车控">
  <img src="screenshots/home-dark.png" width="230" alt="Carbon v8 深色爱车首页">
  <img src="screenshots/vehicle-status.png" width="230" alt="车辆概览，720x960 分层俯视图与四轮胎压胎温">
</p>

- **GT / HT 双车型实时 3D 车模**：支持 2023 款昊铂 GT（9 款原厂车漆、前双旋翼门撑杆与全车联动）与昊铂 HT（12 款外漆、5 款内饰、39 组动画），默认按当前车辆自动匹配，也可在设置中手动切换展示车型。每日 `18:30–06:00` 自动切换星空夜色光照，驻车静止自动停帧零空转。
- **首帧零闪烁与休眠车况保护**：首页续航、电量、锁车、驻车状态与刷新时间首帧内联水合，切 Tab 零 `—` 占位闪烁；精准区分云端最新查询时刻与驻车休眠上报时刻，不再因车辆休眠误报「车况已过期」锁死按钮。
- **车况概览与分层俯视图**：查看总里程、续航、电量、四轮胎压/胎温、车内温度、制动液状态与最近车控回执；720×960 分层俯视图精准高亮四门、门锁、车窗与尾门状态。
- **常用车控与驻车保护**：默认提供车门锁、车窗、后备厢与哨兵模式；挂 P 挡且驻车制动拉紧时下车后仍可正常远控，真实行驶中自动拦截车身控车请求并给出中文提示；支持 HTTP 长连接复用与高频黄金窗口回读提速。

### 🧩 编辑首页、全部功能与 3D 展厅

<p align="center">
  <img src="screenshots/dashboard-edit.png" width="230" alt="编辑首页，支持跨区移动与排序">
  <img src="screenshots/all-controls.png" width="230" alt="全部功能，Apple Hierarchical v3.1 图标与电池温控入口">
  <img src="screenshots/model-gallery.png" width="230" alt="展开 3D 展厅，支持剪刀门、行驶姿态、双闪与 9 色车漆切换">
</p>

- **爱车 → 编辑**：自由调整「常用车控」「主要功能」「更多功能」，支持拖动排序、跨区移动与恢复默认布局。
- **爱车 → 全部功能**：按车身与守护、座舱舒适、能源与出行、车辆钥匙分类集中访问，置顶「电池温控」入口并提供「车机传图」（选图预览并发送至当前绑定车辆）。

<details>
<summary>展开查看 GT 9 色 + HT 12 色原厂漆画廊与车机传图</summary>

<p align="center">
  <img src="screenshots/paints-21-gallery.png" width="680" alt="GT 9 色与 HT 12 色共计 21 款原厂车漆 3D 资产画廊">
</p>

<p align="center">
  <img src="screenshots/photo-transfer.png" width="245" alt="车机传图，选择图片与确认发送车辆">
</p>

</details>

<a name="hyptec-widgets"></a>

## 🖥️ 桌面小组件 · Carbon v8.1 三规格免开 App 控车

无需打开主应用，即可在安卓桌面直接查看电量续航并完成控车：

<p align="center">
  <img src="screenshots/widget-gt-all.png" width="235" alt="Carbon v8.1 GT 浅色昼间三规格（4x3 / 4x2 / 4x1）桌面效果">
  <img src="screenshots/widget-ht-dark-charge.png" width="235" alt="Carbon v8.1 HT 深色星夜快充三规格桌面效果">
  <img src="screenshots/widget-confirm-5s.png" width="250" alt="桌面小组件点击控车时的 5 秒原位轻确认条">
</p>

- **三大规格全覆盖**：新增 **`4×3「天际大舷窗」`**（外层透明格 + 内层 `196dp` 垂直居中卡片）、**`4×2`** 与 **`4×1`** 三种规格，适配不同桌面网格。
- **全卡无缝昼夜天空 & 深浅色同步**：升级 `1032×588` @3x 全卡无缝蓝天淡云 / 深蓝星月背景，严格跟随系统深色模式切换文字与光学玻璃按键对比度，抗系统大字体不裁切。
- **GT / HT 专属适配 & 车漆同步**：按当前有效车型自动选用 GT 或 HT SUV 专属布局（默认同步爱车页车漆，也可单独覆盖）；支持直接展示「电池温控运行中」及快充剩余时间。
- **App 内小组件 Studio 与 3×3 按键选单**：设置页移除原生下拉框，轻点实时预览内的任意按键即可弹出 **Carbon 3×3 视觉图标选择器**自由互换功能槽位；桌面点击控车带 5 秒原位轻确认条与两段式快速车况回读。

<p align="center">
  <img src="screenshots/widget-config.png" width="245" alt="App 内桌面小组件设置页，支持 4x3 / 4x2 / 4x1 实时预览与车型切换">
  <img src="screenshots/widget-slot-picker.png" width="245" alt="Carbon 3x3 视觉图标按键槽位选择弹窗">
</p>

<details>
<summary>展开查看 GT 与 HT 三规格专属尺寸比例全对照</summary>

<p align="center">
  <img src="screenshots/widget-gt-ht-specs.png" width="700" alt="GT 展翼、GT 关门与 HT SUV 专属三规格比例全对照">
</p>

</details>

<a name="hyptec-keys"></a>

## 🔑 蓝牙钥匙 · 7 跳建钥、保活与云端应急

从爱车页蓝牙状态徽标或「全部功能 → 蓝牙钥匙」进入：

<p align="center">
  <img src="screenshots/bluetooth.png" width="230" alt="蓝牙钥匙主页及各管理入口">
  <img src="screenshots/key-health.png" width="230" alt="钥匙体检，核查本机证书、云端授权记录与同 keyId 重签">
  <img src="screenshots/key-emergency.png" width="230" alt="云端应急钥匙 0626，120 秒拉把手免钥匙解锁倒计时">
</p>

| 功能入口 | 说明 |
| :--- | :--- |
| **开通手机钥匙** | 合并权限检查、开启蓝牙、云端 7 跳签发证书（动态适配各账号 `userId`/`tinyId`）、扫描连接与系统 Just Works 配对；公开发布版默认空态引导本人签发。 |
| **走近开锁与走远落锁** | 依托 `VehicleKeyService` 前台保活服务与系统级 `autoConnect=true` 维持长连，由车端测量信号对照校准表自动开/落锁；支持 Android 14–16 蓝牙广播兼容。 |
| **感应距离校准** | 连接后自动解析车端能力表版本（如 `A720`）并从云端拉取匹配校准表下发，实时显示 3 字节车端回执与耗时。 |
| **BLE 实时车况同步** | 握手后通过 `00 10` 帧在 1 秒内实时解码四门、尾门、挡位、空调、座椅与四窗开度，联动主界面、3D 模型与桌面小组件（自动过滤无框门开门微降窗）。 |
| **钥匙体检 & 同 `keyId` 重签** | 分别核查本机证书与云端 `1/1/1` 状态；若官方 App 抢占导致云端被覆盖，支持不换 `keyId` 云端一键重签恢复，无需重新到车旁配对。 |
| **云端应急钥匙（`0626`）** | 没带实体钥匙或蓝牙未连时，通过车联网下发远程免钥匙授权，成功后 **2 分钟内直接拉动主驾门把手即可解锁上电**（带实时倒计时）。 |

<details>
<summary>展开查看配对流程、无感用车、校准、诊断和连接修复</summary>

<p align="center">
  <img src="screenshots/key-pairing.png" width="225" alt="手机钥匙开通流程和权限准备">
  <img src="screenshots/key-paired.png" width="225" alt="完成配对和车辆确认后的钥匙状态">
  <img src="screenshots/key-passive.png" width="225" alt="无感用车与后台保活">
</p>

<p align="center">
  <img src="screenshots/key-calibration.png" width="225" alt="感应距离校准并收到车辆确认">
  <img src="screenshots/key-diagnostics.png" width="225" alt="蓝牙连接诊断，含手机权限、配对和信号">
  <img src="screenshots/key-repair.png" width="225" alt="连接修复与重新搜索">
</p>

</details>

<a name="hyptec-comfort"></a>

## 🌡️ 温控 · 空调预设、座椅、电池温控与滚轮预约

<p align="center">
  <img src="screenshots/climate.png" width="230" alt="Carbon v8 温控首页，支持开启前预设温度与风量、速冷速热与座椅控制">
  <img src="screenshots/battery-thermal.png" width="230" alt="电池温控 12 节电芯透视热管理面板，严格遵循真实回读">
  <img src="screenshots/climate-timer-wheel.png" width="230" alt="Carbon 双列滚轮预约空调与冷暖光谱滑块">
</p>

- **开启前预设目标参数**：空调关闭状态下可先设定目标温度（18–32°C，0.5°C 步进）、风量（1–9 档）或自动风量，点开启即严格按设定值下发并消除滑块回弹。
- **速冷 / 速热 & 座椅舒适**：一键速冷/速热方案，主副驾三档座椅加热与通风（同侧互斥并支持一键全关），以及透气模式、座舱杀菌。
- **电池温控（1.0.0 完整接入）**：爱车「更多功能」首格与温控/能源页均可直达，展示 12 节电芯热管理视图，支持开启/关闭电池预加热并回读真实状态。
- **Carbon 滚轮预约空调**：告别原生弹窗，采用 iOS 风格双列滚轮时间选择器 + 冷暖光谱滑块 + 快捷周期，保存后强制回读服务端真实状态。

<details>
<summary>展开查看座椅舒适调节面板</summary>

<p align="center">
  <img src="screenshots/seat-controls.png" width="245" alt="主驾驶座椅面板，选择加热或通风档位">
</p>

</details>

<a name="hyptec-energy"></a>

## ⚡ 能源 · 免费权益充电全链路与实时启停

<p align="center">
  <img src="screenshots/energy.png" width="230" alt="Carbon v8 能源概览，展示电量圆环、电池温控、行程与补能入口">
  <img src="screenshots/charge-stations.png" width="230" alt="免费权益电站，支持 3/5/10/20km 双源距离筛选与自动刷新">
  <img src="screenshots/charge-station-detail.png" width="230" alt="电站详情，含权益校验、免停去重与分时电价概览">
</p>

- **能源概览与电池温控**：实时电量圆环与分节电量条、续航、最近行驶总耗电与平均电耗、分时段电量走势及驱动/空调/其他用电占比。
- **权益卡包 & 周边 20km 免费权益站**：支持查看剩余免费额度与抵扣记录，关键词搜索电站，提供 `3km / 5km / 10km / 20km` 双源距离筛选并自动刷新；电站详情支持 **24 小时分时电价明细弹窗**、免停规则去重与单列竖排枪位列表（**尾号 4 位加大突出**），权益卡明确显示「✓ 已选择」。
- **Carbon 滚轮预约充电**：单次模式配备横向日期胶囊条与谷电快捷预设，周期模式支持按星期重复。

### 扫码、24h 分时电价、WebSocket 实时监控与结算

<p align="center">
  <img src="screenshots/charge-station-prices.png" width="230" alt="24 小时各时段电价明细，支持全时段自动抵扣提示">
  <img src="screenshots/charge-connector.png" width="230" alt="充电枪详情，查看枪状态、计价、已选择权益卡与启动按钮">
  <img src="screenshots/charge-live.png" width="230" alt="实时充电，展示电量、功率、电压、电流与车端剩余时间">
</p>

1. **离线双引擎扫码**：支持相机取景框、手电筒补光及相册选图，内置 `BarcodeDetector` + `jsQR` 离线双引擎解析。
2. **启动前安全拦截**：核验插枪状态、枪可用性、免费权益卡余额、车辆/车牌条件，未插枪禁止误启动并准确反馈服务端拒控原因；支持识别外部/第三方已启动的充电订单。
3. **实时监控与停止充电**：通过 HTTP + WebSocket（支持 `permessage-deflate` 压缩帧）实时刷新电量、功率、电压、电流、已充电量、已充时长与车端剩余时间，支持全站页面悬浮提醒返回及一键 `STOP_CHARGE`。
4. **账单与过程曲线**：结算后优先展示真实实付 `payFee` 与权益抵扣明细，补能记录支持查看单次充电功率与 SOC 曲线。

<details>
<summary>展开查看权益卡包、扫码、滚轮预约充电、提醒卡片、结算与账单记录</summary>

<p align="center">
  <img src="screenshots/charge-rights.png" width="225" alt="权益卡包，可用额度与抵扣记录">
  <img src="screenshots/charge-scan.png" width="225" alt="扫码取景框和闪光灯、相册入口">
  <img src="screenshots/charge-schedule.png" width="225" alt="预约充电面板，Carbon 滚轮选时与重复周期">
</p>

<p align="center">
  <img src="screenshots/charging-banner.png" width="225" alt="充电进行时的能源页状态卡">
  <img src="screenshots/charging-float.png" width="225" alt="在其他页通过悬浮充电提醒返回实时充电">
  <img src="screenshots/charge-settled.png" width="225" alt="充电结束后的费用与抵扣结算">
</p>

<p align="center">
  <img src="screenshots/charge-bills.png" width="245" alt="当前账号的充电订单与支付状态">
  <img src="screenshots/charge-history.png" width="245" alt="本车充电过程记录及起止电量">
</p>

</details>

<a name="hyptec-trips"></a>

## 📊 行程 · Carbon 三列日期滚轮与能耗统计

<p align="center">
  <img src="screenshots/trips.png" width="230" alt="Carbon v8 行程统计，按全部、日、周、月或自定义日期查看">
  <img src="screenshots/trip-dates-wheel.png" width="230" alt="Carbon 三列日期滚轮（年/月/日）与快捷区间胶囊">
  <img src="screenshots/trip-detail.png" width="230" alt="行程详情，展示起终点、驾驶指标与能耗分项">
</p>

- **爱车 → 最近一次行程**：直览距离、时长、起终点坐标与总里程，点击直入详情。
- **全部 / 日 / 周 / 月 / 自定义日期**：`1.0.0` 全面升级 **Carbon 三列日期滚轮（年 / 月 / 日）** 与快捷区间胶囊（近 7 天 / 近 30 天 / 本月 / 上月），告别原生日期弹窗，支持最长 93 天区间查询。
- **单段行程详情**：展示行驶时间、起终点、速度区间、驾驶行为、能量回收及能耗分项。

<a name="hyptec-guard"></a>

## 🛡️ 守护 · 车外画面面板内嵌直播、哨兵与停车寻车

<p align="center">
  <img src="screenshots/guardian.png" width="230" alt="Carbon v8 守护页，双列 Bento 布局">
  <img src="screenshots/camera-views.png" width="230" alt="车外画面面板内嵌直播视图，前/后/左/右机位一键切换">
  <img src="screenshots/sentry-schedule.png" width="230" alt="哨兵预约，Carbon 双列滚轮与快捷时刻胶囊">
</p>

- **车外画面面板内嵌直播 + 竖屏全屏（1.0.0 重构）**：取消旧版独立弹窗，基于原生 `TextureView` 在「车外画面」面板圆角视口内直接内嵌 TRTC 实时画面；支持拖拽扩窗实时同步视口、无缝切换前/后/左/右机位、关闭或切后台自动释放房间；右下角常驻**竖屏全屏**键，全屏后支持双击与双指捏合 `1×–3×` 缩放及拖动平移。
- **哨兵模式 & Carbon 滚轮预约**：查看哨兵开关状态、支持「30 分钟后 / 1 小时后 / 今晚 22:00 / 明早 08:00」等快捷时刻与滚轮预约，回读车端确认结果。
- **停车位置与驻车照片**：展示车辆最近一次上报定位与时间，支持原位「闪灯寻车 / 鸣笛寻车」以及最多 8 张环视驻车照片查看。

<details>
<summary>展开查看停车位置寻车与守护记录</summary>

<p align="center">
  <img src="screenshots/parking.png" width="245" alt="停车位置面板，提供闪灯、鸣笛和驻车照片区域">
  <img src="screenshots/guard-events.png" width="245" alt="守护记录面板">
</p>

</details>

<a name="hyptec-account"></a>

## ⚙️ 我的 · 视觉偏好、3D 展厅设置、存储清理与版本信息

<p align="center">
  <img src="screenshots/profile.png" width="230" alt="Carbon v8 我的页面，进入账号信息、关联车辆与设置">
  <img src="screenshots/settings.png" width="230" alt="设置页，外观、字号、3D 车辆展示、桌面小组件与存储清理">
  <img src="screenshots/model-settings.png" width="230" alt="3D 车辆展示设置，实时同步当前车漆与车型切换">
</p>

<p align="center">
  <img src="screenshots/storage-manage.png" width="230" alt="存储与缓存清理，多色分层占比条与蓝牙钥匙凭证已保护徽章">
  <img src="screenshots/about-sheet.png" width="230" alt="关于昊铂轻控 v1.0.0 · Carbon v8">
  <img src="screenshots/sign-in.png" width="230" alt="登录页，提供短信验证码或密码登录">
</p>

- **账号与关联车辆**：支持手机号短信验证码与密码登录，冷启动加密本地缓存零闪屏直进爱车页；支持在绑定车辆间切换。
- **外观、字号与 3D 展示**：支持浅色 / 深色 / 跟随系统、多档字体缩放、设置页「3D 车辆展示」实时联动当前车漆与 GT/HT 车型切换（支持关闭 3D 切换紧凑车况卡）、减弱动态效果及充电动态提醒。
- **分层存储统计与一键清理**：设置页实时统计 WebView 缓存、TRTC 视频日志与受保护区域占用（iOS 风格多色分层占比条），一键清理缓存的同时**严格保护登录态、已签发蓝牙数字钥匙材料与用户偏好设置**。
