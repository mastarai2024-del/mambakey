# MambaKey v1.9.14 · 切车后暂停旧预约，离车提醒和控车结果更准确

## 如何升级到 v1.9.14

三端都更新了控车和预约功能，旧版无法只靠热更新完成升级。**v1.9.14 之前的版本（含 v1.9.13）须先安装 v1.9.14 完整版**，构建号 `26122508`。升级前请备份重要记录。

1. **Android** 可在「我的 → 关于 MambaKey」点「立即更新」，也可以下载 APK，核对校验值后直接覆盖安装，无需卸载或重签。
2. **iOS** 可通过[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)或下载未签名 IPA，沿用原应用标识和签名身份重新签名安装。
3. **HarmonyOS NEXT** 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

装好完整版后，在「我的 → 关于 MambaKey」检查并获取配套热更新 `v1.9.14-h1`（构建号 `26122509`）。热更新文件由应用校验和加载，无需手动安装。

## 本版更新

- **多车切换**。预约空调会显示对应车辆。换车或切换账号后，原车预约暂停。旧版保存或从备份导入的预约，请核对车辆后重新保存。安卓充电上限、慢充预约和自动哨兵也会核对车辆。
- **安卓离车提醒**。车况不全时先刷新，仍不能确认安全就只提醒。车已锁但尾门没关时，提醒会保留。通知里的「一键锁车」继续核对提醒对应的车。桌面和通知也会检查最新挡位。
- **桌面控车**。鸿蒙卡片锁态不明或过期时，第一次点击只刷新。收到新车况后才显示锁车结果。iOS 卡片和蓝牙连接的车辆不一致时会停止操作。
- **空调和哨兵**。空调按车型显示 90 或 150 分钟上限。部分车型分两步启动和调温，调温结果不明确时会提醒你确认。哨兵状态查不到时也会提示待确认。
- **登录和钥匙**。重新登录后，之前的后台续期请求不会覆盖这次登录。iOS 用短信重新登录导入的账号时会选中本次登录的账号。删账号或换车后，安卓和鸿蒙会拦下旧的钥匙签发结果。安卓会区分重新签发和沿用旧钥匙。
- **电费账本和更新**。手工补记失败时保留输入。鸿蒙批量重算电费会保留手工填写的实付金额。安卓的附近充电站和官方充电站使用相同的历史电价算法。热更新保存失败时，安卓会继续使用原版本。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.14/MambaKey_v1.9.14_b26122508.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.14/MambaKey_v1.9.14_iOS_b26122508_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.14/MambaKey_v1.9.14_HarmonyOS_PuraX_b26122508_unsigned.hap)

## 文件校验值（SHA-256）

```text
3e864a46aa37f30067d11de0b53b66364f49caffb0d7884097c2c5f7e595dde8  MambaKey_v1.9.14_b26122508.apk
78d16a98fe88bcd883555228f6c3207dcea6e91b4460c1e7027f9291928bd6c6  MambaKey_v1.9.14_iOS_b26122508_unsigned.ipa
9d108e4c296170b124957f8f8e6f63ad370282e7c4aa6af22fd8710064d1009a  MambaKey_v1.9.14_HarmonyOS_PuraX_b26122508_unsigned.hap
97f58ae4b1036f2c10a05712b1f7150221ef6b680464e807e048dbc88ffdb0bf  web-bundle.mkota
229105999d44a3eeb864e6d6fdd6e8684610ebd6f41deafc1e69c47e4bea5792  web-ota-manifest.json
```
