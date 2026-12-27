<div align="center">

# AE2 无线收发器 · AE2 Wireless Transceiver (GTNH)

**GT New Horizons（Minecraft 1.7.10）的 ME 无线连接方块：同频率名不限距离、跨维度连通 ME 网络**

[![Latest Release](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH?label=Release&color=2f81f7)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest)
[![Build](https://github.com/peco331/AE2WirelessTransceiver-GTNH/actions/workflows/build.yml/badge.svg)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/actions/workflows/build.yml)
[![Secret Scan](https://github.com/peco331/AE2WirelessTransceiver-GTNH/actions/workflows/secret-scan.yml/badge.svg)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/actions/workflows/secret-scan.yml)
[![License: LGPL-3.0](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)
[![Minecraft](https://img.shields.io/badge/Minecraft-1.7.10%20%7C%20GTNH-orange)](#版本支持)

[下载安装](#安装) · [版本支持](#版本支持) · [功能与使用](#使用) · [频道占用率](#频道占用率) · [配置](#配置) · [更新日志](CHANGELOG.md) · [English](#english)

<br />

<img src="docs/images/hero.webp" alt="AE2 无线收发器（深色与浅色外观）" width="760" />

</div>

---

## 功能

设成同一个**频率名**的收发器会将各自所在的 ME 网络连为一体，不限距离、可跨维度、可多台互连。

| 特性 | 说明 |
| --- | --- |
| **频率配对** | 不分主从，无需配对奇点；同一玩家的收发器选择相同频率名自动互连 |
| **32 频道容量** | 每台收发器承载 32 个频道，本身不占频道；默认功耗 10 AE/t，与距离无关 |
| **世界内定位** | 列出同频率全部收发器，支持在世界内透视高亮并在聊天栏输出可点击传送坐标 |
| **独立命名与配色** | 每台收发器可单独命名并在列表/Waila 中展示；支持深色 / 浅色外观切换 |
| **离线状态诊断** | Waila 与界面直接标明未工作原因（未设频率、被安全终端拒绝、控制器冲突、无电等），AE2 网络可视化工具可显示无线连线 |

---

## 版本支持

| GTNH | 模组版本 | 下载 | 维护 |
| --- | --- | --- | :---: |
| 2.8.4 | `1.2.1-gtnh2.8.4` | [![v1.2.1-gtnh2.8.4](https://img.shields.io/badge/release-v1.2.1--gtnh2.8.4-orange)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/tag/v1.2.1-gtnh2.8.4) | ✔️ |
| 2.9.0-RC1 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |
| 2.9.0 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |
| 2.9.2 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |

GTNH 2.9.1 已完成 AE2 钩子兼容检查。

---

## 安装

1. 从 [Releases](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) 下载对应整合包版本的 `ae2wtx-*.jar`。
2. 放入客户端与服务端的 `mods/` 文件夹（更新时移走旧版 JAR），重启游戏与服务端。

---

## 使用

**合成配方**：8 个 ME 量子环围一圈，中间放置 1 个 ME 量子链接仓。

```mermaid
flowchart LR
    A["两端放置收发器并接入 ME 线缆"] --> B["右键第一台：输入频率名并新建"]
    B --> C["右键其余收发器：选中频率并设为当前"]
    C --> D["多端 ME 网络跨维互连（32 频道）"]
```

两端的区块需保持加载，网络需有供电。

- **断开**：仅让当前收发器退出频率。
- **删除**：删除整个频率，仅所有者或管理员可用，需两次确认。
- **定位**：点击「收发器」切至当前频率列表，选中一台或多台（Ctrl 多选）后点击「定位」高亮 60 秒；不选则高亮全部。聊天栏坐标可点击传送。
- **命名**：点击标题栏铅笔按钮编辑（回车保存，Esc 取消，清空即删除，最多 32 字）；铁砧改名的收发器放置时直接使用该名字。
- **配色**：点击标题栏按钮在「跟随默认 / 深色 / 浅色」之间切换。
- **扳手**：右键锁定 / 解锁，潜行右键拆卸。扳手拆下保留名字与配色，镐挖掘不保留；锁定后仅所有者或管理员可改名、换配色或拆卸。

---

## 频道占用率

8 个光点代表该频率的全部容量，32 频道下每格对应 4 个频道：

- **亮起数量**：整个频率已用频道，本机承担的部分亮度更高。
- **指示颜色**：紫色正常，橙色超过 75%，红色已满；离线时熄灭。

> [!NOTE]
> - 无线连接遵守 AE2 的频道、供电与安全终端规则；普通线缆为 8 频道，跑满 32 频道需连接致密线缆。
> - 本模组不提供区块加载；不同玩家的同名频率互不相通；关闭跨维开关后频率按维度隔离。
> - 频道数按设备需求统计，缺频道设备同样计入，满载时可能显示红色 `33/32`；相邻两台收发器不会直接互连。

---

## 配置

配置文件位于 `config/ae2wtx.cfg`，单人游戏可在模组列表的 Config 界面修改。

### 客户端（`client`）

仅影响本机，在 Config 第一页修改后点击「完成」生效。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `defaultTheme` | `dark` | 未单独选配色的收发器默认主题（`dark` / `light`） |
| `panelOpacity` | `100` | 接线面板不透明度，0~100%（按 10% 分档；0 为隐藏） |
| `glassArcs` | `true` | 在线时显示玻璃电弧 |
| `renderEffects` | `true` | 显示内部特效与频道光点 |
| `effectRenderDistance` | `32` | 特效显示距离（格） |
| `simpleBlockModel` | `false` | 改用普通方块外观 |
| `locateSeconds` | `60` | 定位高亮持续秒数（5~600） |
| `locateThroughWalls` | `true` | 定位高亮是否透过方块显示 |

### 无线（`wireless`）

在 Config「无线」子页或编辑配置文件后重启；管理员可使用 `/ae2wtx reload` 热应用功耗与数量上限，跨维开关需重启生效。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `wirelessCrossDimEnable` | `true` | 允许跨维度连接 |
| `wirelessTransceiverIdlePower` | `10.0` | 每台收发器功耗（AE/t） |
| `wirelessMaxBandsPerOwner` | `128` | 每位玩家频率数量上限（关闭跨维后按维度计算） |
| `wirelessMaxBandsPerWorld` | `4096` | 整个存档频率总数上限 |
| `pruneMissingTransceivers` | `true` | 自动清除已不存在的收发器记录（仅检查已加载区块） |

数量上限仅限制新建，`0` 为禁止新建；调低上限不会删除已有频率。

---

## 技术文档与许可

- 实现细节与更新历史见 [技术文档](docs/TECHNICAL.md) 与 [CHANGELOG.md](CHANGELOG.md)。
- 移植自 [ExtendedAE_Plus](https://github.com/GaLicn/ExtendedAE_Plus)（GaLicn），采用 **LGPL-3.0** 许可发布，详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## English

A wireless ME connector for GT New Horizons (Minecraft 1.7.10). Supports GTNH 2.8.4 (`1.2.1-gtnh2.8.4`), 2.9.0-RC1, 2.9.0 and 2.9.2 (`1.2.1`); hook compatibility verified for GTNH 2.9.1.

- **Features**: Transceivers sharing a **frequency** name link their ME networks across any distance and dimension (32 channels each, 10 AE/t). Includes in-world transceiver locator with clickable coordinates, per-block naming, dark/light themes, and Waila/GUI diagnostics.
- **Usage**: Craft with 8 ME Quantum Rings surrounding 1 ME Quantum Link Chamber. Right-click to create a frequency name on one transceiver and apply it on the others. Install the same JAR on both client and server.
- **License**: LGPL-3.0, ported from [ExtendedAE_Plus](https://github.com/GaLicn/ExtendedAE_Plus) by GaLicn.
