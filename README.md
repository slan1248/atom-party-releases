# 原子派对 · Atom Party

原子派对 macOS 安装包与版本更新说明的公开发布仓库。

## 最新版本：0.2.6

发布时间：2026-12-03 23:01（北京时间）

[下载最新版 DMG](https://github.com/slan1248/atom-party-releases/releases/download/v0.2.6/Atom-Party-0.2.6-arm64.dmg) · [发布详情](https://github.com/slan1248/atom-party-releases/releases/tag/v0.2.6) · [SHA-256 校验文件](https://github.com/slan1248/atom-party-releases/releases/download/v0.2.6/Atom-Party-0.2.6-arm64.dmg.sha256)

当前安装包适用于 Apple Silicon Mac（arm64），最低 macOS 14.0。打开 DMG 后，将 `Atom Party.app` 拖入 `Applications`。

### 本版更新

- 聊天窗口优化：更直观的呈现思考、执行和回复状态
- 标签页优化：改善UI动效，支持恢复最近关闭的标签页
- Bug修复：修复多原子对话时，偶发的消息异常

当前为 0.x 开发版本，部分交互及真实模型场景仍在持续完善。[查看历史版本](https://github.com/slan1248/atom-party-releases/releases)。

## 首次打开

当前应用使用 Apple Development 签名，尚未经过 Apple 公证。首次打开如被系统拦截，请先确认安装包来自本仓库，再前往「系统设置 → 隐私与安全性 → 仍要打开」，按系统提示确认。

下载完成后可将 DMG 与 SHA-256 文件放在同一目录，运行 `shasum -a 256 -c Atom-Party-0.2.6-arm64.dmg.sha256` 核对完整性。

## 关于此仓库

本仓库仅用于发布安装包、更新说明和下载指引。原子派对为闭源软件，本仓库不包含应用源码，也不授予源码或软件的开源许可。
