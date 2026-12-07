[English](README.md) · [Español](README.es.md) · 中文

# Planeweaver

Planeweaver 把 D&D 战斗地图投射到第二块屏幕——电视、投影仪或闲置显示器——而游戏
主持人在地图上保留迷雾、标记和笔记。它是一个离线优先的桌面应用，用 Rust 编写：进行
一场游戏不需要账号、云或网络；玩家视图是已发布的快照，因此投影仪永远不会显示 DM 的
工作文档。

| 仓库 | 作用 |
|---|---|
| [planeweaver-core](https://github.com/planeweaver-app/planeweaver-core) | 共享的 Rust 核心：地图文档、战争迷雾、绘制列表、wgpu 渲染器、存储和扩展边界 |
| [planeweaver-desktop](https://github.com/planeweaver-app/planeweaver-desktop) | 桌面客户端：在该投影之上的 GPUI 窗口，包含平台捕获、投屏与打包 |
| [planeweaver-server](https://github.com/planeweaver-app/planeweaver-server) | 可选、可自托管的后端和 WebAssembly 网页客户端；目前是占位实现，游戏并不需要它 |
| [planeweaver-mobile](https://github.com/planeweaver-app/planeweaver-mobile) | 通过 UniFFI 使用同一核心的 Android 与 iOS 伴侣；早期脚手架 |
| [planeweaver-extensions](https://github.com/planeweaver-app/planeweaver-extensions) | guest SDK 示例、ABI fixture 和扩展目录；目前只有一个条目 |
| [planeweaver-landing](https://github.com/planeweaver-app/planeweaver-landing) | 网站与目录构建；私有，尚未部署 |

网页平台、移动伴侣和扩展目录都还早：第一个是占位实现，第二个尚未在设备上运行，
目录只列出一个示例。桌面客户端是今天真正可用的产品，而且不需要它们中的任何一个。

## 状态

桌面客户端可用，其作者每天都在使用。**目前还没有发布任何东西**：没有发布版本，
没有下载，也没有可安装的包。产品完成之前，仓库保持私有；情况改变时本页会说明。

## 许可

应用仓库使用 AGPL-3.0-or-later；每个仓库都有自己的 `LICENSE`。guest SDK 使用
Apache-2.0
（[其许可证](https://github.com/planeweaver-app/planeweaver-core/blob/main/crates/pw-extension-sdk/LICENSE)），
扩展仓库同样如此，以便第三方扩展保留自己的条款。美术资源为 CC BY 4.0
（[说明](https://github.com/planeweaver-app/planeweaver-desktop/blob/main/assets/branding/README.md)）；
Planeweaver 这一名称及其图标仍是项目的商标。

请直接在各个仓库中关注进展；没有其他渠道。
