<div align="center">

<img src="https://github.com/user-attachments/assets/e8a3df6b-6e67-485a-ae1c-018ac24e87d4" width="120" height="120" style="border-radius: 24px;" alt="HyperDrop Icon"/>

# HyperDrop

**为 HyperOS 设备提供系统级 MOONDROP 水月雨 + OPPO 耳机控制**

[![Platform](https://img.shields.io/badge/Platform-Android-green?style=flat-square&logo=android)](https://android.com)
[![LSPosed](https://img.shields.io/badge/Framework-LSPosed-blueviolet?style=flat-square)](https://github.com/LSPosed/LSPosed)
[![HyperOS](https://img.shields.io/badge/ROM-HyperOS%203+-orange?style=flat-square)](https://hyperos.mi.com)
[![DSH](https://img.shields.io/badge/powered_by-dsh-4D6BFE?style=flat-square&logo=deepseek&logoColor=white)](https://github.com/deepseek-ai/deepseek-harness)

**[English](docs/readme/README_en.md)** | **简体中文** | **[繁體中文](docs/readme/README_zh-TW.md)**

</div>

为小米 HyperOS 设备提供系统级耳机控制的 Xposed 模块，一个模块同时驱动两个生态：

- **MOONDROP / 水月雨** —— 内置 **45 款机型**档案，走高通 **GAIA** 协议（RFCOMM/SPP 或 BLE GATT）。
- **OPPO / OnePlus / realme Enco** —— 走 **OPOv1** 私有协议（RFCOMM）。

两个协议族在传输层之上完全隔离：会话按设备档案的 `vendor` 选一套编解码器，而 UI、超级岛和系统集成读取同一份状态模型，所以两家耳机在系统里的表现一致。

### 双协议架构

```
                    ┌──────────────────────────────┐
   HyperOS 系统集成  │  超级岛 / 融合设备中心 / 设置页  │
                    └──────────────┬───────────────┘
                                   │ 统一状态模型（电量 / ANC / 编码…）
                    ┌──────────────▼───────────────┐
                    │        DeviceSession         │
                    │  vendor 分流 + 重连 + 让出控制  │
                    └───────┬──────────────┬───────┘
              GAIA 编解码    │              │   OPOv1 编解码
                    ┌───────▼──────┐ ┌─────▼────────┐
                    │ GaiaCommand  │ │ OppoPackets  │
                    │ Table        │ │ OppoFramer   │
                    └───────┬──────┘ └─────┬────────┘
                    ┌───────▼──────────────▼───────┐
                    │      PodTransportLink        │
                    │  RFCOMM (SPP)  │  GATT (LE)  │
                    └──────────────────────────────┘
```

**传输层**按档案声明的顺序尝试，全部失败后回落 SPP。一次连接只用一个 `PodTransportLink` 实例，断开即废弃。

### 耳机功能

> 具体显示的控制项以当前机型的适配能力为准；未验证机型仅显示其支持的保守能力。

- **降噪控制** — 支持关闭 / 通透 / 基础降噪 / 自适应降噪 / 抗风噪（按机型能力显示）。
- **三路电量** — 直接读取左耳、右耳和充电盒的电量；头戴式机型只有单路电量。
- **耳机端模式同步** — 耳机长按切换 ANC 后，通过主动回报或状态轮询同步模式，并一并刷新三路电量。
- **增益控制** — 支持低 / 中 / 高三档输出增益（MOONDROP）。
- **指示灯控制** — 支持耳机指示灯开关（MOONDROP）。
- **提示音** — 支持提示音开关与音量调节（松手后上报，右侧显示百分比）。
- **LHDC** — 支持 LHDC 编码开关（开启时可能短暂断开并自动重连）。
- **双设备连接** — 支持双设备连接开关；与 LHDC 互斥，切换时会弹出确认提示。
- **状态刷新** — 控制页右上角刷新按钮，立即向设备查询并回显真实状态。
- **参数均衡** — 5 段 PEQ 读写（当前 EDGE 2 已验证，其他机型按芯片族逐步开放）。
- **OPPO 专属** — 游戏模式（低延迟）、Hi-Res、空间音频、透明度人声增强。

### HyperOS 集成

- **超级岛** — 通过 HyperOS Focus Notification 显示耳机状态，点击进入耳机控制弹窗。
- **融合设备中心** — 支持 HyperOS 设备中心耳机卡片入口。
- **系统设置集成** — 接入 HyperOS 高级耳机页面与系统蓝牙设备设置。
- **型号兼容** — 内部固定使用兼容 Device ID `01010607`，无需用户手动设置伪装型号。

### 模块功能

- **快捷弹窗** — 点击超级岛或耳机入口，显示电量、降噪和快捷控制。
- **独立详情页** — 提供已适配机型的产品图、电量、ANC、增益、指示灯、提示音、LHDC、双连、头部追踪和应用设置。
- **内置机型素材** — 45 款机型的整机 / 左右耳图片内置于安装包，未匹配的机型回退到默认素材；同时保留自定义图片覆盖能力（设置页可上传自己的整机 / 左右耳图）。
- **适配情况页** — 在设置中查看全部已适配机型，按「实机验证」和「协议推断」分组。
- **多语言** — 支持繁體中文、简体中文、English 和跟随系统；首次安装默认跟随系统，未命中受支持语言时回退 English。

### 设备支持

**MOONDROP（45 款）**：其中 **17 款实机验证**，其余按协议推断。最新加入实机验证的是 **羽翼 EDGE 2（MD-HP-033）**：

| 项 | EDGE 2 实测结论 |
|---|---|
| 形态 | 头戴式耳机，**不是 TWS**；只有一路电量，无充电盒 |
| 传输 | Classic **RFCOMM / SPP** channel 1（**没有** GAIA BLE service） |
| 芯片 | Bluetrum BT8931H + 高通 GAIA v3 |
| 降噪 | **ANC_V2**，模式字节 0 关 / 1 基础 / 2 通透 / 3 抗风 / 4 自适应 |
| 充电状态 | **蓝牙不上报**，官方 App 也不显示 |
| 编码 | LDAC 可用；LHDC 报 0（规格书称支持，待确认）；LC3 无 |
| 提示音 / 双连 | 支持 |
| **参数均衡** | **5 段 PEQ 读写已实测**（GAIA feature 0x05，GET 0x0A05 / SET 0x0A06）；写入经可证伪实验验证生效且可逆 |

> EDGE 2 的固件对任意 0–5 的值都回读成功，所以"能读回"不等于"该模式存在"；模块只暴露实测存在的四档。

**OPPO / OnePlus / realme**：按零售产品线名称识别（Enco Air/Free/X/Clip、OnePlus Buds/Nord、realme Buds/TechLife），连上后可用产品 ID 进一步确认机型。OPPO 侧能力以保守集为起点，由设备回报逐步开放。

### 协议

HyperDrop 直接通过 Classic Bluetooth RFCOMM / SPP 或 BLE GATT 与耳机通信，不依赖官方 App 常驻。

- MOONDROP 使用 Qualcomm **GAIA v3/v4**；协议、命令、电量解析和 HyperOS 映射见 [PUDDING_ADAPTATION.md](PUDDING_ADAPTATION.md) 与 [docs/](docs/)。
- OPPO 使用 **OPOv1**；帧格式与命令表见 `app/src/main/java/cythen/hyperdrop/pods/oppo/`。

### 系统要求

- 小米设备，运行 **HyperOS**（Android 15+；超级岛相关功能以 HyperOS 3+ 为主要适配目标）。
- **LSPosed** API 版本 >= 101。

### 使用

1. 安装 APK。
2. 在 LSPosed 中启用模块并勾选推荐作用域。
3. 重启所需作用域或直接重启手机。
4. 通过蓝牙连接受支持的耳机 —— 设备列表会标注该设备走 `MOONDROP · GAIA` 还是 `OPPO · OPOv1`。

### 与官方 App 共存

水月雨官方 App 与 HyperDrop 会争用同一 SPP / GAIA 控制通道。若希望官方 App 运行时由 HyperDrop 主动让出控制通道，可在「应用设置」中开启 **官方 App 运行时退避**：

1. 在 HyperDrop 设置中开启该开关。
2. 在 LSPosed 中将官方 App `com.moondroplab.moondrop.moondrop_app` 加入本模块作用域。
3. 重启手机使新作用域生效。

开启后：官方 App 进程存活且耳机已连接时，HyperDrop 会释放 RFCOMM 通道、停止下发控制命令并隐藏本模块的状态卡片；强制停止官方 App 后约 12 秒自动恢复控制。

### 致谢

- [HyperPods](https://github.com/Art-Chen/HyperPods) — 原始项目基础。
- [OppoPods](https://github.com/1812z/OppoPods) — OPOv1 协议栈、HyperOS 耳机集成与实现参考；`pods/oppo/` 由其 GPL-3.0 代码移植而来。
- [HyperOriG](https://github.com/KiriChen-Wind/HyperOriG) — HyperOS 多进程接入、Focus Island 与设备卡路线参考。
- [PuddingPods](https://github.com/lingbai-rong/PuddingPods) — 本项目基础。
- [Miuix](https://github.com/YuKongA/miuix) — HyperOS 风格 Compose UI 组件。
- [MiuixMoondrop](https://github.com/huime180/MiuixMoondrop) — 多设备适配资料、能力定义与互斥逻辑参考。
- [Edge2Pods](https://github.com/Konakonai/Edge2Pods) — 羽翼 EDGE 2 真机协议实测（MIT），EDGE 2 档案依据其数据。

### 支持

如果这个项目对你有帮助请考虑支持，这会帮助我更好更快地开发，感激不尽
<img width="3026" height="2160" alt="fbe8b85f-33cd-45c3-8e8f-af21bfeea7f7" src="https://github.com/user-attachments/assets/ac10ea9f-9173-4f14-9fe2-40762ba41877" />

### 许可证

[GPL-3.0](LICENSE)
