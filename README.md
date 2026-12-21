# Mira OTA 通道

Mira（WhatsApp iOS 26.46 风格安卓客户端，个人自用）的 GitHub 在线升级通道。

- 清单：`latest.json`（规范字段 `version` / `versionCode` / `packageName` / `downloadUrl` / `size` / `sha256` / `releaseNotes`；保留 `versionName` / `apkUrl` / `sizeBytes` 以兼容旧客户端）
- 当前版本：v0.3.0（versionCode 4），资产 `mira-0.3.0.apk`
- 发布签名证书 SHA-256：`cb4356d54128cf922dac1dfd4e7d56071b1d0047f8c349b9f05de13e9bc7f44f`
- App 启动时读取 `https://raw.githubusercontent.com/ctomall/mira-updates/main/latest.json`，校验包名、版本码、大小、SHA-256 与签名后调起系统安装器。
- 发布新版本：构建签名 release APK（版本号递增）→ 创建/更新 GitHub Release 并上传 `mira-<version>.apk` → 更新 `latest.json`。
