# 安装与版本渠道

## 1.7 候选下载

当前候选版本为 **Android 1.7.0 build 15** 与 **Windows 1.7.1 x64**。Android 已完成隔离模拟器验收，ARM64 手机覆盖安装仍待核对。Windows 候选使用自包含 ZIP，完整解压后运行 `LifeNotes.exe`。见 [1.7 更新说明](updates/v1.7.md)。

| 平台 | 候选下载 |
| --- | --- |
| Android ARM64 | [Android 1.7.0 build 15 ARM64 APK](https://github.com/yezw909-source/life-notes-android/releases/download/v1.7-preview/LifeNotes-1.7.0-build15-arm64.apk) |
| Android x86_64 | [Android 1.7.0 build 15 x86_64 APK](https://github.com/yezw909-source/life-notes-android/releases/download/v1.7-preview/LifeNotes-1.7.0-build15-x86_64.apk) |
| Windows 11 x64 | [Windows 1.7.1 完整 ZIP](https://github.com/yezw909-source/life-notes-android/releases/download/v1.7-preview/LifeNotes-Windows-1.7.1-win-x64.zip) |

[候选发布页](https://github.com/yezw909-source/life-notes-android/releases/tag/v1.7-preview) · [SHA-256 校验文件](https://github.com/yezw909-source/life-notes-android/releases/download/v1.7-preview/SHA256SUMS-1.7-preview.txt)

## 现有历史 V1.0 下载

Android 1.0.0 正式分发仍可从 [官方 v1.0.0 Release](https://github.com/yezw909-source/life-notes-android/releases/tag/v1.0.0) 下载。

[下载 ARM64 APK](https://github.com/yezw909-source/life-notes-android/releases/download/v1.0.0/LifeNotes-1.0.0-arm64.apk) · [下载 SHA-256 校验文件](https://github.com/yezw909-source/life-notes-android/releases/download/v1.0.0/SHA256SUMS.txt)

正式分发文件：`LifeNotes-1.0.0-arm64.apk`（与已验收 RC1 字节相同）；Android 8.0 / API 26+，设备需支持 ARM64-v8a；包名 `com.localfirst.archive`，版本 `1.0.0`、versionCode `2`。

SHA-256 见 [发布说明](RELEASE_NOTES.md)。既有 Alpha Release 签名证书 SHA-256：

```text
abb9d24eacbfd770b2b470f5178d95f8e3dc520d0c88c245056bd2ed4a9756b5
```

## 首次安装

先核对文件 SHA-256 与官方随附说明；有 Android SDK 的用户还可用 `apksigner verify --print-certs` 核对证书。只对你选择的可信文件来源临时允许安装未知应用，安装后可关闭该来源权限；不要为安装而关闭设备保护机制。

首次启动阅读本地数据与 AI 边界说明，先使用普通演示记录。录音、通知及精确提醒按需要单独授权；拒绝这些权限不应阻止基本本地记录使用。

## 历史 V1.0 的原位升级条件

1. 先用旧应用导出加密备份，保管备份及密码，并核对现有重要记录、附件与会话。
2. 核对旧包名相同、签名证书相同、旧 versionCode 小于 2。
3. 在现有安装上直接安装新 APK。**不要先卸载，也不要清除数据。**
4. 核对旧记录、文件解密、收藏/回收站、提醒、聊天历史与来源；重启后再次检查。

如提示签名冲突、无法更新或旧 versionCode ≥ 2，请停止并联系分发者。Debug 使用不同测试证书，不能直接升级为本 Alpha 签名 Release；清数据/卸载不是解决方案。不同签名的数据迁移需要用户主动备份及独立验收，本轮不替用户执行。

V1.4 升级应核对原签名且旧 code < 7；上述 code 2 限制只描述历史 V1.0。已经使用较新候选的用户不要下载 V1.0 降级，遇到签名/版本冲突应停止，不卸载、不清数据。

## 安全使用

- 日常数据主要保存在本机。定期主动导出密码保护的便携备份；系统备份不能替代它。
- 备份不携带服务商 Key。恢复后在「我的 → AI 服务」重新配置；密码与 Key 不要放入记录或公开反馈。
- AI 是可选联网服务。只有你配置并主动请求的模型接收必要输入，档案还受权限与发送范围确认限制；服务商可能计费。
- 录音开始后可后台/锁屏继续；通过应用或系统通知停止并等待加密保存完成。强杀不保证保存未封尾片段。
- 提醒渠道、勿扰、静音、电池策略与精确权限影响投递，查看页面状态而不是假设必有横幅。

更多：[隐私说明](PRIVACY.md)、[真机验收](UAT.md)、[已知限制](KNOWN_LIMITATIONS.md)。
