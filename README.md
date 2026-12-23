<h1 align="center">昊铂轻控（Hyptec Light）</h1>

<p align="center"><strong>面向昊铂 GT / HT 车主的轻量化 Android 车控应用 —— 车况、3D 车模、桌面小组件、蓝牙钥匙、温控充电与车外视频一屏直达。</strong></p>

<p align="center">
  <kbd>Android 2.0.1 正式版</kbd> · <kbd>Carbon v8 / v8.1</kbd> · <kbd>GT &amp; HT 双车型 3D</kbd> · <kbd>Android 8.0+</kbd>
</p>

<p align="center">
  <a href="#hyptec-download">📦&nbsp;下载与进度</a> ·
  <a href="#hyptec-changelog">🆕&nbsp;0.6.21→2.0.1 更新</a> ·
  <a href="#hyptec-vehicle">🚘&nbsp;爱车与 3D</a> ·
  <a href="#hyptec-widgets">🖥️&nbsp;桌面小组件</a> ·
  <a href="#hyptec-keys">🔑&nbsp;蓝牙钥匙</a> ·
  <a href="#hyptec-comfort">🌡️&nbsp;温控</a> ·
  <a href="#hyptec-energy">⚡&nbsp;能源与充电</a> ·
  <a href="#hyptec-trips">📊&nbsp;行程</a> ·
  <a href="#hyptec-guard">🛡️&nbsp;守护</a> ·
  <a href="#hyptec-account">⚙️&nbsp;我的</a>
</p>

昊铂轻控是一个独立开发的第三方 Android 应用，聚焦日常高频用车场景：出门前查看真实续航、预设空调与电池温控、通过桌面小组件免开 App 控车或一键直达扫码充电；靠近车辆自动蓝牙无感解锁、全周期自动抢回云端钥匙，停车后查看位置、驻车照片、哨兵与车外四路实时画面；补能时支持广汽自营及特来电/国网/小桔/蔚来等互联互通桩扫码启停与官方在途订单认领。

> **项目声明**
>
> 昊铂轻控为独立开发的第三方项目，与昊铂及广汽无官方隶属或背书关系。品牌及车型名称仅用于说明适配对象，商标与相关素材权利归各自权利人所有。权利人可通过 [GitHub Issues](https://github.com/mk244919070/hyptec-light-control/issues) 联系维护者核实处理。

<a name="hyptec-download"></a>

## 📦 下载安装与能力总览

- **最新正式版安装包**：前往 [GitHub Releases](https://github.com/mk244919070/hyptec-light-control/releases) 下载 `hyptec-light-2.0.1.apk`（43.98 MiB / `46,116,586` 字节，Android 8.0 / API 26+，16 KB 页对齐）。
- **SHA-256 校验值**：`e36eba929b94c5817ad5a52f50606c5757c6bb3707803e9f4e8a9bb4196061a3`
- **公开版安全说明**：公开发布包已彻底剥离开发者个人测试车辆蓝牙私钥、证书与车辆 MAC（需用户使用本人账号登录后在「蓝牙钥匙」中签发个人专属数字钥匙）。沿用一致签名，旧版用户可直接覆盖升级并保留登录态与已签发证书。

| 状态 | 能力范围 |
| :--- | :--- |
| **2.0.1 正式版已完整接入** | 账号登录、**GT（9 色）+ HT（12 色 / 5 内饰）双车型 3D 车模（含 HT 充电流动光效与驻车/演示状态严控互斥）**、**Carbon v8.1 三规格桌面小组件（4×3 / 4×2 / 4×1，11 项可选功能含电池温控与扫码直达，支持行驶离车锁车秒刷与自适应定时）**、全量远程车控（挂 P 挡放行 / 行驶中拦截 / 全量安全中文错误码透传）、**车况「制动液」真实告警检测**、**电池温控（爱车页与小组件专属直达）**、空调温度/风量开启前预设、Carbon 滚轮预约（空调/充电/哨兵）、**蓝牙数字钥匙（7 跳建钥 / 先解锁后配对 / 10 秒防抖全周期自动抢回 / 首页磁贴联动高亮 / `00 10` 蓝牙优先车窗去跳变 / 云端应急钥匙 `0626`）**、**公共充电全链路（自营+第三方互联互通桩 `START_CHARGE` / 7 类枪位细分状态 / 扫码直启去中间页 / 因人而异权益匹配 / 官方订单认领与未通电账单清晰提示）**、**车外画面面板内嵌直播 + 竖屏全屏（含敏感区域精确提示）**、驻车照片与定位、行程统计（Carbon 三列日期滚轮）、**「我的」扁平化直出设置**与分层存储清理。 |
| **当前边界 / 待后续规划** | ① 纯蓝牙离线按键主动控车（`58 20` 依赖系统 TEE 密钥绑定，蓝牙当前用于无感解闭锁与实时车况读取，主动控车走云端通道与云端应急钥匙）；② 多车同屏日常切换管理与门牌级逆地理编码；③ 蓝牙离车落锁震动反馈与划掉多任务后的进程保活增强；④ 哨兵历史告警事件列表（待补服务端事件接口）。实际功能随车辆配置、网络与账号授权情况生效。 |

> 说明：下方界面截图截取自 Carbon v8 设计评审与桌面小组件 Carbon v8.1 渲染预览，用于展示界面布局与交互形态，截图中的数据为演示值。

<a name="hyptec-changelog"></a>

## 🆕 从 0.6.21 到 2.0.1 正式版更新全览

相比历史公开记录，历经 `0.6.22` → `0.6.25` → `1.0.0` → `2.0.0` 到 **`2.0.1` 正式版** 的核心演进如下：

| 版本 | 核心更新内容 |
| :--- | :--- |
| **2.0.1 正式版** | • **GT / HT 双 3D 车控联动与充电动画全修复**：彻底根治驻车误显行驶、退出 360° 演示弹窗后车门/行驶/双闪状态残留，补齐 **HT 3D 充电线/地面光环流动与呼吸动画**及退出行驶隐藏行车线。<br>• **车况「制动液」真实告警接入**：对接 `brakeAccessors[].alarms` 实时判定，正常显示「正常（无告警）」，存在告警提示「请检查」。<br>• **充电账单详情完善 + 枪位 7 状态细分**：账单详情补全车牌、优惠抵扣、占位费与分时明细，对「枪未连接」等未通电失败单顶部蓝条清晰提示停止原因与 `¥0.00`；电站枪位细分为 **空闲 / 充电中 X% / 已插枪 / 占用中 / 已预约 / 故障 / 离线** 7 类颜色徽章并精确统计空闲枪数。<br>• **首页编辑流畅拖拽 + 蓝牙磁贴联动**：移除 3 项冗余磁贴；重构边缘 96px 快速滚屏与按把手即拖；首页「蓝牙钥匙」磁贴与左上角蓝牙状态同步点亮高亮。<br>• **服务端错误码与安全中文文案透传**：精准透传车外画面「敏感区域无法开启」、OTA 升级中、摄像头占用、车机隐私未开及 1.9.2 车控拒控码，并严格拦截 VIN/手机号/Token 泄露。 |
| **2.0.0 正式版** | • **蓝牙钥匙全周期自动抢回与先解锁后配对**：10 秒防抖巡检 + 蓝牙关闭先 `resign` 落盘；对齐官方先证书握手解锁再非阻塞补系统配对。<br>• **车窗蓝牙优先重构 & 互联互通充电**：锁定车窗蓝牙优先去跳变；支持特来电/国网/小桔/蔚来等第三方桩完整 `connectorCode` 启动与官方在途订单认领；扫码直启相机去中间页。<br>• **小组件 11 项功能 + 离车锁车秒刷 +「我的」扁平化**：新增电池温控与扫一扫充电、离车锁车立即刷新及 30/15/60 分钟定时；`我的` 一级页直出全部设置；360° 3D 展示专注纯展示动效演示。 |
| **1.0.0 正式版** | • **Carbon v8 & 桌面小组件 Carbon v8.1**：行程三列日期滚轮；Apple Hierarchical v3.1 图标；新增 `4×3「天际大舷窗」` 与全卡无缝昼夜蓝天/星月背景，新增 **HT SUV 专属三规格布局**；**车外画面面板内嵌直播 + 竖屏全屏（1×–3× 缩放）**；公开版首次剥离个人测试车辆私钥。 |
| **0.6.22 ~ 0.6.25** | • **GT / HT 双 3D 与桌面小组件奠基**：预烘焙 `ht/paint.pmrem.bin`；实装**电池温控**；修复下车 P 挡远控与休眠车况过期；电站 20km 筛选、24h 分时电价、WebSocket 充电控制及 Carbon 滚轮时间选择器。 |

<a name="hyptec-vehicle"></a>

## 🚘 爱车 · 双车型 3D 车模、车况与常用车控

<p align="center">
  <img src="screenshots/home.png" width="230" alt="Carbon v8 爱车首页，展示续航、电量、3D 车模、常用车控与电池温控入口">
  <img src="screenshots/home-dark.png" width="230" alt="Carbon v8 深色爱车首页">
  <img src="screenshots/vehicle-status.png" width="230" alt="车辆概览，720x960 分层俯视图、四轮胎压胎温与制动液状态">
</p>

- **GT / HT 双车型实时 3D 车模**：支持 2023 款昊铂 GT（9 款原厂车漆、前双旋翼门撑杆与全车联动）与昊铂 HT（12 款外漆、5 款内饰、39 组动画及充电光环流动动效），`2.0.1` 严控驻车/充电与行驶状态互斥并在退出 360° 演示后自动还原真实车况与视角；每日 `18:30–06:00` 自动切换星空夜色光照，驻车静止自动停帧零空转。
- **首帧零闪烁与休眠车况保护**：首页续航、电量、锁车、驻车状态与刷新时间首帧内联水合，切 Tab 零 `—` 占位闪烁；精准区分云端最新查询时刻与驻车休眠上报时刻，不再因车辆休眠误报「车况已过期」锁死按钮。
- **车况概览、制动液检测与车窗单源同步**：查看总里程、续航、电量、四轮胎压/胎温、车内温度与真实 **制动液告警状态**；车窗蓝牙优先解码与 2 帧防抖，彻底消除顶部车况文案与车窗磁贴状态撕裂。
- **常用车控与驻车保护**：默认提供车门锁、车窗、后备厢与哨兵模式；挂 P 挡且驻车制动拉紧时下车后仍可正常远控，真实行驶中自动拦截车身控车请求并给出安全中文提示。

### 🧩 编辑首页、全部功能与 3D 展厅

<p align="center">
  <img src="screenshots/dashboard-edit.png" width="230" alt="2.0.1 编辑首页，精简冗余入口并支持 96px 边缘流畅加速拖拽">
  <img src="screenshots/all-controls.png" width="230" alt="全部功能，Apple Hierarchical v3.1 图标与电池温控入口">
  <img src="screenshots/model-gallery.png" width="230" alt="展开 3D 展厅，支持剪刀门、行驶姿态、双闪与 9 色车漆展示">
</p>

- **爱车 → 编辑（2.0.1 流畅重构）**：精简 3 项冗余功能入口，保留并高亮联动「蓝牙钥匙」磁贴；重写拖动交互（支持按把手即拖与 96px 上下边缘加速滚屏），自由调整「常用车控」「主要功能」「更多功能」。
- **爱车 → 全部功能**：按车身与守护、座舱舒适、能源与出行、车辆钥匙分类集中访问，**电池温控**置顶爱车「更多功能」，同时提供「车机传图」。
- **360° 纯展示动效演示**：放大展厅弹窗专注于车身 360° 拖动旋转、双指缩放与 3D 动效演示（剪刀门/全车门/行驶姿态/双闪及一键演示与复位），退出后零状态残留。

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

## 🖥️ 桌面小组件 · Carbon v8.1 三规格与 11 项免开 App 控车

无需打开主应用，即可在安卓桌面直接查看电量续航、发起控车或一键拉起扫码充电：

<p align="center">
  <img src="screenshots/widget-gt-all.png" width="235" alt="Carbon v8.1 GT 浅色昼间三规格（4x3 / 4x2 / 4x1）桌面效果">
  <img src="screenshots/widget-ht-dark-charge.png" width="235" alt="Carbon v8.1 HT 深色星夜快充三规格桌面效果">
  <img src="screenshots/widget-confirm-5s.png" width="250" alt="桌面小组件点击控车时的 5 秒原位轻确认条">
</p>

- **三大规格全覆盖**：支持 **`4×3「天际大舷窗」`**（外层透明格 + 内层 `196dp` 垂直居中卡片）、**`4×2`** 与 **`4×1`** 三种规格，按 GT / HT 车型自动适配专属比例与车漆同步。
- **全卡无缝昼夜天空 & 深浅色同步**：`1032×588` @3x 全卡无缝蓝天淡云 / 深蓝星月背景，严格跟随系统深色模式切换对比度，抗系统大字体不裁切。
- **11 项高定功能槽位**：App 内设置页轻点预览按键可呼出 **Carbon 11 项视觉宫格选单**，在原有 9 项控车基础上新增 **「电池温控」**（支持运行态高亮展示）与 **「扫一扫充电」**（冷/热启动直达相机扫码）。
- **行驶离车锁车秒刷 + 自适应省电定时**：日间 30 分钟 / 充电中 15 分钟 / 夜间 60 分钟 `AlarmManager` 自适应刷新；结合 BLE 状态、车载蓝牙断开与 App 锁车三通道互补，在行驶后离车锁车 8–10 秒立即同步最新续航与电量。

<p align="center">
  <img src="screenshots/widget-config.png" width="245" alt="App 内桌面小组件设置页，支持 4x3 / 4x2 / 4x1 实时预览与车型切换">
  <img src="screenshots/widget-slot-picker.png" width="245" alt="11 项功能槽位视觉选择器（含电池温控与扫一扫充电）">
</p>

<details>
<summary>展开查看 GT 与 HT 三规格专属尺寸比例全对照</summary>

<p align="center">
  <img src="screenshots/widget-gt-ht-specs.png" width="700" alt="GT 展翼、GT 关门与 HT SUV 专属三规格比例全对照">
</p>

</details>

<a name="hyptec-keys"></a>

## 🔑 蓝牙钥匙 · 7 跳建钥、自动抢回与先解锁后配对

从爱车页蓝牙状态徽标或「全部功能 / 首页磁贴 → 蓝牙钥匙」进入：

<p align="center">
  <img src="screenshots/bluetooth.png" width="230" alt="蓝牙钥匙主页及各管理入口">
  <img src="screenshots/key-health.png" width="230" alt="钥匙体检，核查本机证书、云端授权记录与同 keyId 重签">
  <img src="screenshots/key-emergency.png" width="230" alt="云端应急钥匙 0626，120 秒拉把手免钥匙解锁倒计时">
</p>

| 功能入口 | 说明 |
| :--- | :--- |
| **开通手机钥匙 & 先解锁后配对** | 合并权限检查、云端 7 跳签发证书（动态适配各账号 `userId`/`tinyId`）与扫描连接；连上后**先完成 `02 01` 证书上传与 `FE01–FE04` 握手解锁**，再非阻塞补系统配对（并支持手动「补充系统蓝牙配对」），避免未配对卡死。 |
| **全周期自动抢回** | 云端巡检冷却缩至 10 秒（+ 前台 3 分钟定期巡检 + 车端拒认即刻触发，10 分钟最多 3 次防互抢）；即使手机关闭蓝牙，也可纯 HTTPS 完成云端 `resign` 并落盘待连接，开启蓝牙后静默回连或 12 秒轻量扫描衔接。 |
| **走近开锁与走远落锁** | 依托 `VehicleKeyService` 前台保活服务与系统级 `autoConnect=true` 维持长连，由车端测量信号对照校准表自动开/落锁；支持 Android 14–16 蓝牙广播兼容，并与首页「蓝牙钥匙」磁贴实时同步高亮。 |
| **感应距离校准** | 连接后自动解析车端能力表版本（如 `A720`）并从云端拉取匹配校准表下发，实时显示 3 字节车端回执与耗时。 |
| **BLE 实时车况同步** | 握手后通过 `00 10` 帧在 1 秒内实时解码四门、尾门、挡位、空调、座椅与四窗开度（蓝牙认证期锁定车窗蓝牙优先去跳变），同步驱动主界面、3D 模型与桌面小组件。 |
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

## 🌡️ 温控 · 空调预设、座椅与滚轮预约

<p align="center">
  <img src="screenshots/climate.png" width="230" alt="温控首页，支持开启前预设温度与风量、速冷速热与座椅控制">
  <img src="screenshots/climate-timer-wheel.png" width="230" alt="Carbon 双列滚轮预约空调与冷暖光谱滑块">
  <img src="screenshots/battery-thermal.png" width="230" alt="电池温控 12 节电芯透视热管理面板（位于爱车页与小组件）">
</p>

- **开启前预设目标参数**：空调关闭状态下可先设定目标温度（18–32°C，0.5°C 步进）、风量（1–9 档）或自动风量，点开启即严格按设定值下发并消除滑块回弹。
- **速冷 / 速热 & 座椅舒适**：一键速冷/速热方案，主副驾三档座椅加热与通风（同侧互斥并支持一键全关），以及透气模式、座舱杀菌。
- **电池温控专属归位**：电池温控集中收敛至**爱车页「更多功能」**与**桌面小组件**，展示 12 节电芯热管理视图并严格等待车端回读确认。
- **Carbon 滚轮预约空调**：采用 iOS 风格双列滚轮时间选择器 + 冷暖光谱滑块 + 快捷周期，保存后强制回读服务端真实状态。

<details>
<summary>展开查看座椅舒适调节面板</summary>

<p align="center">
  <img src="screenshots/seat-controls.png" width="245" alt="主驾驶座椅面板，选择加热或通风档位">
</p>

</details>

<a name="hyptec-energy"></a>

## ⚡ 能源 · 互联互通充电、7 状态枪位与账单详情

<p align="center">
  <img src="screenshots/energy.png" width="230" alt="能源概览，扫码充电一键直启相机，展示电量圆环、补能记录与行程能耗">
  <img src="screenshots/charge-stations.png" width="230" alt="免费权益电站，支持 3/5/10/20km 双源距离筛选与自动刷新">
  <img src="screenshots/charge-station-detail.png" width="230" alt="电站详情，含权益校验、免停去重、分时电价概览与 7 类枪位状态">
</p>

- **扫码充电直启相机**：能源页与桌面小组件点击「扫码充电」直接拉起全屏相机扫码框；内置 `BarcodeDetector` + `jsQR` 离线双引擎与相册识图。
- **自营 + 第三方互联互通桩全兼容**：支持广汽自营及**特来电、国家电网、小桔、蔚来**等第三方互联互通桩；直连 `wss://appdata.gacne.com.cn/` `START_CHARGE` 传入完整 `connectorCode`，遇枪号格式不匹配自动反查站点枪列表重试。
- **7 类枪位精准细分 & 因人而异权益（2.0.1 强化）**：电站列表与详情按当前账号有效权益卡交集精确标注；枪位细分为 **空闲 / 充电中 X% / 占用 · 已插枪 / 占用中 / 已预约 / 设备故障 / 设备离线** 7 种状态色条与徽章，真实统计空闲枪数并修正「仅看空闲」筛选。
- **官方在途订单认领 & 账单详情全字段补齐（2.0.1 强化）**：自动认领在途订单实时显示官方已充电量、预估金额与时长；已结算账单详情完整展示车牌、电费/服务费/权益抵扣与分时明细，对「枪未连接」等未实际通电失败单明确提示停止原因与 `¥0.00`，告别空白占位。

### 24h 分时电价、充电枪详情与实时监控

<p align="center">
  <img src="screenshots/charge-station-prices.png" width="230" alt="24 小时各时段电价明细，支持全时段自动抵扣提示">
  <img src="screenshots/charge-connector.png" width="230" alt="充电枪详情，查看枪状态、计价、已选择权益卡与启动按钮">
  <img src="screenshots/charge-live.png" width="230" alt="实时充电，展示电量、功率、电压、电流、官方已充电量与剩余时间">
</p>

<details>
<summary>展开查看权益卡包、滚轮预约充电、提醒卡片、结算与账单记录</summary>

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
- **全部 / 日 / 周 / 月 / 自定义日期**：配备 **Carbon 三列日期滚轮（年 / 月 / 日）** 与快捷区间胶囊（近 7 天 / 近 30 天 / 本月 / 上月），支持最长 93 天区间查询。
- **单段行程详情**：展示行驶时间、起终点、速度区间、驾驶行为、能量回收及能耗分项。

<a name="hyptec-guard"></a>

## 🛡️ 守护 · 车外画面面板内嵌直播、哨兵与停车寻车

<p align="center">
  <img src="screenshots/guardian.png" width="230" alt="Carbon v8 守护页，双列 Bento 布局">
  <img src="screenshots/camera-views.png" width="230" alt="车外画面面板内嵌直播视图，前/后/左/右机位一键切换">
  <img src="screenshots/sentry-schedule.png" width="230" alt="哨兵预约，Carbon 双列滚轮与快捷时刻胶囊">
</p>

- **车外画面面板内嵌直播 + 竖屏全屏 + 精确错误透传**：基于原生 `TextureView` 在「车外画面」面板圆角视口内直接内嵌 TRTC 实时画面；支持拖拽扩窗、无缝切换前/后/左/右机位与竖屏全屏 `1×–3×` 捏合缩放；`2.0.1` 补全「敏感区域无法开启」、摄像头占用、OTA 升级中与车机隐私未开等服务端安全中文错误透传。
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

## ⚙️ 我的 · 扁平化设置、3D 展厅偏好、存储清理与版本信息

<p align="center">
  <img src="screenshots/profile.png" width="230" alt="扁平化「我的」首页，直接集成外观、字号、3D 展示、桌面小组件与存储清理">
  <img src="screenshots/model-settings.png" width="230" alt="3D 车辆展示设置，实时同步当前车漆与车型切换">
  <img src="screenshots/storage-manage.png" width="230" alt="存储与缓存清理，多色分层占比条与蓝牙钥匙凭证已保护徽章">
</p>

<p align="center">
  <img src="screenshots/about-sheet.png" width="230" alt="关于昊铂轻控 v2.0.1 · Carbon v8">
  <img src="screenshots/sign-in.png" width="230" alt="登录页，提供短信验证码或密码登录">
</p>

- **「我的」扁平化直出设置**：在「我的」一级页直接展示外观与显示、字体大小、3D 车辆展示、动态效果、桌面小组件、存储与缓存清理及关于入口，根治设置子页跳转循环栈。
- **账号与关联车辆**：支持手机号短信验证码与密码登录，冷启动加密本地缓存零闪屏直进爱车页；支持在绑定车辆间切换。
- **分层存储统计与一键清理**：实时统计 WebView 缓存、TRTC 视频日志与受保护区域占用（iOS 风格多色分层占比条），一键清理缓存的同时**严格保护登录态、已签发蓝牙数字钥匙材料与用户偏好设置**。
