# 原子派对 · Atom Party

原子派对 macOS 安装包与版本更新说明的公开发布仓库。

## 最新版本：0.4.0

发布时间：2026-12-10 01:06（北京时间）

[下载最新版 DMG](https://atom-party-downloads.slan124.chatgpt.site/download/v0.4.0/Atom-Party-0.4.0-arm64.dmg?source=website&placement=readme) · [发布详情](https://github.com/slan1248/atom-party-releases/releases/tag/v0.4.0) · [SHA-256 校验文件](https://github.com/slan1248/atom-party-releases/releases/download/v0.4.0/Atom-Party-0.4.0-arm64.dmg.sha256)

当前安装包适用于 Apple Silicon Mac（arm64），最低 macOS 14.0。打开 DMG 后，将 `Atom Party.app` 拖入 `Applications`。

### 本版更新

- 图片对话：支持发送图片与原子讨论。
- 任务体验：重新梳理任务详情，更清晰地查看进度、待处理事项与协作关系。
- 成果管理：支持任务成果列表、预览、导出和保存到空间，完善验收与交付流程。
- 文档与导航：优化重命名后的链接修复和路径跳转，修复标签页恢复等问题。
- 对话与界面：优化字体排版和工具栏，修复部分消息与引用显示问题。

当前为 0.x 开发版本，部分交互及真实模型场景仍在持续完善。[查看历史版本](https://github.com/slan1248/atom-party-releases/releases)。

## 应用内更新

已安装0.3.0或更新版本的用户，可在设置「关于」中检查更新并确认升级。应用也会在启动及约每12小时检查新版。0.2.6及更早的公开安装包不含更新器，需要先手动安装一次新版。

## 首次打开

当前应用使用 Apple Development 签名，尚未经过 Apple 公证。首次打开如被系统拦截，请先确认安装包来自本仓库，再前往「系统设置 → 隐私与安全性 → 仍要打开」，按系统提示确认。

下载完成后可将 DMG 与 SHA-256 文件放在同一目录，运行 `shasum -a 256 -c Atom-Party-0.4.0-arm64.dmg.sha256` 核对完整性。

## 关于此仓库

本仓库仅用于发布安装包、更新说明和下载指引。原子派对为闭源软件，本仓库不包含应用源码，也不授予源码或软件的开源许可。

下载入口记录请求时间、版本、IP和来源；首次记录启动的范围见[统计说明](https://atom-party-downloads.slan124.chatgpt.site/privacy)。自0.3.4起，App首次正常安装启动会上报一次；已有用户首次升级到支持统计的版本也会记录一次，不追溯历史首次安装。
