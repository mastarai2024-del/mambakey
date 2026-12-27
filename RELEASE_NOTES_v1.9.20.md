# MambaKey v1.9.20 · 按锁车和首次解锁的电量估算停车耗电

**v1.9.19 及更早版本请先安装 v1.9.20 完整版**，包括已热更新过的旧版。新版需要在手机上保存锁车和解锁时的电量，这部分功能只能随完整包安装。升级前请备份重要记录。

在「行程」里展开一段停车记录，就能看到起止时间、两次电量和计算过程。例如，90 度的电池从锁车时的 80% 降到首次解锁时的 79%，停车约用 0.9 度。解锁后再用的电不计入这次停车。

应用从首次收到的有效锁车读数开始算，到首次解锁且车辆尚未开动时结束，最长 31 天。多次刷新只记一次。期间有行驶、充电或电量回升等情况，会中断这段估算。

跨夜停车时，有零点读数就按天分开算。缺少零点读数时，整段耗电单列在结束日，不计入当天合计。车辆休眠或手机后台受限时，可能收不到完整读数。只有行车记录时，仍能看到行车耗电和费用。

## 如何升级到 v1.9.20

安卓可直接覆盖安装。iOS 和鸿蒙需沿用原应用标识和签名身份重新签名安装。用过安卓测试包的车友，请确认构建号已到 26122704。

安装后，在「我的 → 应用与设置 → 关于 MambaKey」检查更新，可获取配套热更新 v1.9.20-h1（构建号 26122705）。三端最低原生构建号均为 26122704。应用会自行下载和校验热更新文件。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.20/MambaKey_v1.9.20_b26122704.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.20/MambaKey_v1.9.20_iOS_b26122704_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.20/MambaKey_v1.9.20_HarmonyOS_PuraX_b26122704_unsigned.hap)

## 文件校验值（SHA-256）

```text
24aff92fea44313869ef1335a4a5dfc750849fd3d0cf858d842c1db05d17da53  MambaKey_v1.9.20_b26122704.apk
3433a87e03f100f85fc35cc8b9fad66e9c93504c89ed599f8fa7396e56aff3ee  MambaKey_v1.9.20_iOS_b26122704_unsigned.ipa
23a62c4a2a53a5b1e03e356ad9e9551d7aa62e19b92f4a56a2483dbebacea83c  MambaKey_v1.9.20_HarmonyOS_PuraX_b26122704_unsigned.hap
674cb41e5ae940dc23515cc51da6e5315f5b7ee94ab3700c110dd5b950c50c41  web-bundle.mkota
9d230676e6c603faf4cfc96e0599b59c7c74538a0a112abeac2e07beb0da52f8  web-ota-manifest.json
```
