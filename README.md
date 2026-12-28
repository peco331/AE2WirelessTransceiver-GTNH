# AE2 无线收发器 · AE2 Wireless Transceiver (GTNH)

[![Latest Release](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH?label=Release&color=2f81f7)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest)
[![License: LGPL-3.0](https://img.shields.io/badge/License-LGPL--3.0-blue.svg)](LICENSE)

<p align="center">
  <img src="docs/images/hero.webp" alt="AE2 无线收发器" width="720" />
</p>

GT New Horizons（Minecraft 1.7.10）的 ME 无线连接方块。设成同一个**频率名**的收发器会将各自所在的 ME 网络连为一体，不限距离，可跨维度，可多台互连。

[下载](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) · [更新日志](CHANGELOG.md) · [技术文档](docs/TECHNICAL.md) · [反馈问题](https://github.com/peco331/AE2WirelessTransceiver-GTNH/issues) · [English](#english)

## 功能

- **频率配对**：不分主从，无需配对奇点。同一玩家的收发器选中相同频率名后自动互连。
- **32 频道**：每台收发器承载 32 个频道，本身不占频道，默认功耗 10 AE/t，与距离无关。
- **定位**：列出同一频率下的全部收发器，在世界内透视高亮，并在聊天栏输出可点击传送坐标。
- **命名与配色**：每台收发器可单独命名，在列表、定位与 Waila 中显示；外观支持深色与浅色切换。
- **状态显示**：Waila 和界面直接标明未工作原因（如未设频率或网络无电）。AE2 网络可视化工具可显示无线连线。

## 版本支持

| GTNH | 模组版本 | 下载 | 维护 |
| --- | --- | --- | :---: |
| 2.8.4 | `1.2.1-gtnh2.8.4` | [![v1.2.1-gtnh2.8.4](https://img.shields.io/badge/release-v1.2.1--gtnh2.8.4-orange)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/tag/v1.2.1-gtnh2.8.4) | ✔️ |
| 2.9.0-RC1 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |
| 2.9.0 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |
| 2.9.2 | `1.2.1` | [![Latest](https://img.shields.io/github/v/release/peco331/AE2WirelessTransceiver-GTNH)](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) | ✔️ |

GTNH 2.9.1 已完成 AE2 钩子兼容检查。

## 安装

从 [Releases](https://github.com/peco331/AE2WirelessTransceiver-GTNH/releases/latest) 下载对应整合包版本的 `ae2wtx-*.jar`，放入客户端和服务端的 `mods/` 文件夹（更新时移除旧版），重启游戏与服务端。

## 使用

**合成**：8 个 ME 量子环围一圈，中间放置 1 个 ME 量子链接仓。

1. 在两处各放置一台收发器，分别用 ME 线缆接入各自的网络。
2. 右键第一台，输入频率名（例如 `mining`），点击「新建」。
3. 右键第二台，选中 `mining`，点击「设为当前」。

两端的区块需保持加载，网络需有供电。

- **断开**：只让当前收发器退出频率。
- **删除**：删除整个频率，仅所有者或管理员可用，需两次确认。
- **定位**：点击「收发器」切换到当前频率的收发器列表，选中一台或多台（Ctrl 多选）后点击「定位」，高亮 60 秒；不选则高亮全部。聊天栏坐标可点击传送。
- **命名**：点击标题栏铅笔按钮编辑（回车保存，Esc 取消，清空即删除，最多 32 字）。铁砧改名后的收发器放置时直接使用该名字。
- **配色**：点击标题栏按钮，在「跟随默认 / 深色 / 浅色」之间切换。
- **扳手**：右键锁定或解锁，潜行右键拆卸。扳手拆下时保留名字和配色，镐挖掘则不保留。锁定后仅所有者或管理员可改名、换配色或拆卸。

## 频道占用率

8 个光点代表该频率的全部容量，32 频道下每格对应 4 个频道：

- 亮起数量为整个频率已用频道，本机承担的部分亮度更高。
- 颜色：紫色正常，橙色超过 75%，红色已满。
- 离线时光点熄灭。

## 注意事项

- 无线连接遵守 AE2 的频道、供电与安全终端规则。普通线缆为 8 频道，跑满 32 频道需使用致密线缆。
- 本模组不加载区块。
- 不同玩家的同名频率互不相通。关闭跨维连接后，频率按维度隔离。
- 频道数按设备需求统计，缺频道设备同样计入，满载时可能显示红色 `33/32`。
- 相邻的两台收发器不会直接互连。

## 配置

配置文件位于 `config/ae2wtx.cfg`，单人游戏也可在模组列表的 Config 中修改。

**客户端（`client`）**：仅影响本机，在 Config 第一页修改后点击「完成」立即生效。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `defaultTheme` | `dark` | 未单独选择配色的收发器使用深色（`dark`）或浅色（`light`） |
| `panelOpacity` | `100` | 接线面板不透明度，0~100%（按 10% 分档；0 为隐藏） |
| `glassArcs` | `true` | 在线时显示玻璃电弧 |
| `renderEffects` | `true` | 显示内部特效与频道光点 |
| `effectRenderDistance` | `32` | 特效显示距离（格） |
| `simpleBlockModel` | `false` | 改用普通方块外观 |
| `locateSeconds` | `60` | 定位高亮持续秒数（5~600） |
| `locateThroughWalls` | `true` | 定位高亮是否透过方块显示 |

**无线（`wireless`）**：在 Config 的「无线」子页修改，或直接编辑配置文件后重启。管理员可使用 `/ae2wtx reload` 立即应用功耗和数量上限；跨维开关需重启生效。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `wirelessCrossDimEnable` | `true` | 允许跨维度连接 |
| `wirelessTransceiverIdlePower` | `10.0` | 每台收发器的功耗（AE/t） |
| `wirelessMaxBandsPerOwner` | `128` | 每位玩家的频率数量上限（关闭跨维后按维度计算） |
| `wirelessMaxBandsPerWorld` | `4096` | 整个存档的频率总数上限 |
| `pruneMissingTransceivers` | `true` | 自动清除已不存在的收发器记录（仅检查已加载区块） |

数量上限仅限制新建，`0` 为禁止新建；调低上限不会删除已有频率。

## 许可

移植自 [ExtendedAE_Plus](https://github.com/GaLicn/ExtendedAE_Plus)（GaLicn），以 **LGPL-3.0** 许可发布，详见 [LICENSE](LICENSE) 与 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

## English

A wireless ME connector for GT New Horizons (Minecraft 1.7.10). Supports GTNH 2.8.4 (`1.2.1-gtnh2.8.4`), 2.9.0-RC1, 2.9.0 and 2.9.2 (`1.2.1`); hook compatibility has been checked for GTNH 2.9.1.

### Features

Transceivers set to the same **frequency** name join their ME networks with no range limit across dimensions (32 channels each, 10 AE/t). The GUI lists and highlights every transceiver on a frequency, supports per-block naming and dark/light themes, and reports offline causes in Waila and the GUI.

### Usage

Craft one with 8 ME Quantum Rings around 1 ME Quantum Link Chamber. Right-click a transceiver to create a frequency name, then open the other transceivers to select and apply it. Install the matching JAR on both client and server.

### License

LGPL-3.0, ported from [ExtendedAE_Plus](https://github.com/GaLicn/ExtendedAE_Plus) by GaLicn.
