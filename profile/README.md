<!-- GitHub 组织主页读取本文件（.github/profile/README.md）。 -->
<div align="center">

<img src="assets/wordmark.svg" alt="KuroBridge" width="380">

**Minecraft 服务器 ↔ 社交平台群服互通**

<p>
  <a href="https://www.npmjs.com/package/@kuro-bridge/protocol"><img src="https://img.shields.io/npm/v/@kuro-bridge/protocol?label=protocol&style=flat" alt="@kuro-bridge/protocol"></a>&emsp;
  <a href="https://www.npmjs.com/package/koishi-plugin-kurobridge"><img src="https://img.shields.io/npm/v/koishi-plugin-kurobridge?label=koishi&style=flat" alt="koishi-plugin-kurobridge"></a>&emsp;
  <img src="https://img.shields.io/badge/license-MIT-6E7781?style=flat" alt="MIT License">
</p>

</div>

---

**KuroBridge** 是一套协议驱动、前后端解耦的 Minecraft 群服互通生态：MC 服务端作为 WebSocket 服务端被动监听，聊天对端作为客户端主动连入，两侧仅通过统一协议 `kurobridge-ws` 通信。

## 仓库导航

| 仓库 | 定位 | 说明 |
| :--- | :--- | :--- |
| **[Protocol](https://github.com/Kuro-Bridge/Protocol)** | 协议契约 | `kurobridge-ws` 唯一事实来源：Zod Schema、接入规格书与金样本（`@kuro-bridge/protocol`） |
| **[Omni](https://github.com/Kuro-Bridge/Omni)** | 全量跨平台服务端 | TS 核心 + JE / BE 多平台薄壳，支持外接对端或内置聊天端 |
| **[PureJE](https://github.com/Kuro-Bridge/PureJE)** | 纯 Java 服务端 | 零外部运行时，覆盖 JE 插件端（Bukkit / Paper / Folia / BungeeCord / Velocity）与模组端（Fabric / NeoForge） |
| **[PureBE](https://github.com/Kuro-Bridge/PureBE)** | 纯基岩版服务端 | 基岩版原生服务端实现（C++ / TypeScript，规划中） |
| **[Adapter-Koishi](https://github.com/Kuro-Bridge/Adapter-Koishi)** | 官方聊天对端 | Koishi v4 插件 `koishi-plugin-kurobridge`（WS 客户端），接入 QQ / Telegram / Discord 等平台 |

## 快速入口

- **部署与使用**：按服务端形态进入 [Omni](https://github.com/Kuro-Bridge/Omni)、[PureJE](https://github.com/Kuro-Bridge/PureJE) 或 [PureBE](https://github.com/Kuro-Bridge/PureBE)，外接聊天平台配合 [Adapter-Koishi](https://github.com/Kuro-Bridge/Adapter-Koishi) 使用。
- **开发自定义对端**：从 [Protocol 文档](https://github.com/Kuro-Bridge/Protocol/blob/main/docs/README.md) 开始。
- **参与贡献**：各仓库的架构说明与开发门禁见对应仓库的 `README.md` 与 `AGENTS.md`。

---

<details>
<summary>English</summary>

**KuroBridge** is an open-source, protocol-driven bridge between Minecraft servers and chat platforms. All components communicate over `kurobridge-ws` ([Protocol](https://github.com/Kuro-Bridge/Protocol)): server implementations ([Omni](https://github.com/Kuro-Bridge/Omni), [PureJE](https://github.com/Kuro-Bridge/PureJE), [PureBE](https://github.com/Kuro-Bridge/PureBE)) act as passive WebSocket servers, while chat peers such as [Adapter-Koishi](https://github.com/Kuro-Bridge/Adapter-Koishi) connect as clients. All repositories are MIT-licensed.

</details>
