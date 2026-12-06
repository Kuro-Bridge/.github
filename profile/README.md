<!-- GitHub 组织主页读取本文件（.github/profile/README.md）。 -->

**KuroBridge** 是一套协议驱动、前后端解耦的 Minecraft 群服互通生态：MC 服务端作为 WebSocket 服务端被动监听，聊天对端作为客户端主动连入，两侧仅通过统一协议 `kurobridge-ws` 通信。

## 仓库导航

| 仓库 | 说明 |
| :--- | :--- |
| **[Protocol](https://github.com/Kuro-Bridge/Protocol)** | **协议契约** · `kurobridge-ws` 唯一事实来源：Zod Schema、接入规格书与金样本（`@kuro-bridge/protocol`） |
| **[Omni](https://github.com/Kuro-Bridge/Omni)** | **全量跨平台服务端** · TS 核心 + JE / BE 多平台薄壳，支持外接对端或内置聊天端 |
| **[PureJE](https://github.com/Kuro-Bridge/PureJE)** | **纯 Java 服务端** · 零外部运行时，覆盖 JE 插件端（Bukkit / Paper / Folia / BungeeCord / Velocity）与模组端（Fabric / NeoForge） |
| **[PureBE](https://github.com/Kuro-Bridge/PureBE)** | **纯基岩版服务端** · 基岩版原生服务端实现（C++ / TypeScript，规划中） |
| **[Adapter&#8209;Koishi](https://github.com/Kuro-Bridge/Adapter-Koishi)** | **官方聊天对端** · Koishi v4 插件 `koishi-plugin-kurobridge`（WS 客户端），接入 QQ / Telegram / Discord 等平台 |
