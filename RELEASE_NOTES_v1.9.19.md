# MambaKey v1.9.19 · 修复停车耗电漏记，找桩地图下直接看全部站点

**停车后**，在「行程」刷新车况。拿到有效读数后，应用会记下起点。下次收到新的停车电量时，若里程未变、期间没有行驶或充电，就能按电量变化估算停车耗电。车辆休眠后补到的有效读数也可以用。两次读数最多相隔 24 小时。

**读数还没到时**，卡片会说明正在等什么。只有行车记录时，先显示行车耗电和费用。缺电池容量时可以先看电量下降了几个百分点，点「设置电池容量」即可补齐。缺少零点读数时，跨夜掉电单独列出。

**找桩时往下滑**，就能在地图下方看到所有匹配的站点。点地图编号看对应站点，点站名展开详情。想回到地图，再点一次已选的「全部站点」或「智己合作站」。站点密集时可以放大地图看更多编号。

## 如何升级到 v1.9.19

- **v1.9.16 至 v1.9.18**（含 v1.9.16-h1）可在「我的」里打开「关于 MambaKey」检查更新。v1.9.18 的入口在「应用与设置」里。三端热更新最低原生构建号均为 26122601。这次的停车和找桩改动都可通过热更新获得，iOS 和鸿蒙无需为此重签。
- **v1.9.15 及更早版本**请先安装 v1.9.19 完整版，以补齐签到和公共充电结果核对功能。安卓如需补齐 v1.9.18 的蓝牙挡位与账单保存修复，或 Pura X 需补齐外屏快控与演示状态同步，也请安装完整版。
- 装好 v1.9.19 完整版后，无需再更新页面。两个热更新文件由应用自动读取和校验，不用手动下载。升级前请备份重要记录。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_b26122701.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_iOS_b26122701_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_HarmonyOS_PuraX_b26122701_unsigned.hap)

## 文件校验值（SHA-256）

```text
dab430bdcb108c2ae2f3f9a56cd4ff2893cc846cbcf70014798a0a9e13ac4217  MambaKey_v1.9.19_b26122701.apk
1fbfc500fdefd0982e9c16a25c9e1c92a76eb21f6fa5cae53795069333bd2204  MambaKey_v1.9.19_iOS_b26122701_unsigned.ipa
e828779e160dea4fd9b9de6cba1d2f3367116cf634f5d7ad90e0978524cc21d3  MambaKey_v1.9.19_HarmonyOS_PuraX_b26122701_unsigned.hap
15aafbffb80dc24ed04d42ea50ea367ae3b623fed222c9a81b8e7c1e280fe838  web-bundle.mkota
3fb6ebde26442748b8809a097a9c8561d60ee8f03a74b120bd94d57470c86961  web-ota-manifest.json
```
