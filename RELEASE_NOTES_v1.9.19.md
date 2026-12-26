# MambaKey v1.9.19 · 修复停车耗电漏记，找桩地图下直接看全部站点

**停车后**，在「行程」刷新车况。拿到有效读数后，应用会记下起点。下次收到新的停车电量时，若里程未变、期间没有行驶或充电，就能按电量变化估算停车耗电。车辆休眠后补到的有效读数也可以用。两次读数最多相隔 24 小时。连续刷新得到的短间隔读数会合并显示。

**读数还没到时**，卡片会说明正在等什么。只有行车记录时，先显示行车耗电和费用。缺电池容量时可以先看电量下降了几个百分点，点「设置电池容量」即可补齐。缺少零点读数时，跨夜掉电单独列出。

**找桩时往下滑**，就能在地图下方看到所有匹配的站点。点地图编号看对应站点，点站名展开详情。想回到地图，再点一次已选的「全部站点」或「智己合作站」。站点密集时可以放大地图看更多编号。搜索后能看到当前关键词，没空枪的站点会标明「无空闲」。

**查看费用时**，行程明细标明只算行驶，日汇总里可以看到停车耗电。充电账本按日期排列，同一天的多笔充电合成一根趋势柱。演示模式下切换深浅色后，重新打开应用会保留选择。

## 如何升级到 v1.9.19

- **v1.9.16 至 v1.9.18**（含 v1.9.16-h1）可在「我的」里打开「关于 MambaKey」检查更新。v1.9.18 的入口在「应用与设置」里。三端热更新最低原生构建号均为 26122601。这次的停车和找桩改动都可通过热更新获得，iOS 和鸿蒙无需为此重签。
- **v1.9.15 及更早版本**请先安装 v1.9.19 完整版，以补齐签到和公共充电结果核对功能。安卓如需补齐 v1.9.18 的蓝牙挡位与账单保存修复，或 Pura X 需补齐外屏快控与演示状态同步，也请安装完整版。
- 装好 v1.9.19 完整版后，无需再更新页面。两个热更新文件由应用自动读取和校验，不用手动下载。升级前请备份重要记录。

### 安装完整版

1. Android 可在应用内更新，或下载 APK 核对校验值后直接覆盖安装。
2. iOS 可使用[自签订阅源](https://raw.githubusercontent.com/mastarai2024-del/mambakey/main/apps.json)，也可以下载未签名 IPA。请沿用原应用标识和签名身份重新签名安装。
3. HarmonyOS NEXT 请下载未签名 HAP，沿用原应用标识和个人签名重新签名安装。

## 下载完整版

[安卓 APK](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_b26122702.apk) · [iOS 未签名 IPA](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_iOS_b26122702_unsigned.ipa) · [鸿蒙未签名 HAP](https://github.com/mastarai2024-del/mambakey/releases/download/v1.9.19/MambaKey_v1.9.19_HarmonyOS_PuraX_b26122702_unsigned.hap)

## 文件校验值（SHA-256）

```text
e35ef6c5276e3ee21feea11c117a72984368c4ee5f0d69d724622288e152e2c2  MambaKey_v1.9.19_b26122702.apk
5d2b0e236c0455f39735d303de355e150f5d7150655a36bea2c70d4fa2bbf02f  MambaKey_v1.9.19_iOS_b26122702_unsigned.ipa
403e303fa279d2efd1ca392eadf09283231e20eec8dfba8526ed2191dd7c180b  MambaKey_v1.9.19_HarmonyOS_PuraX_b26122702_unsigned.hap
8fcaa0e775311fc28e10ee6de88cdc275725416a8975704600fa05e9c5f3fef8  web-bundle.mkota
bbc6f8558c1f74145f0f7aacc622d50df1a14bc9340480996c0a6c4f666ab325  web-ota-manifest.json
```
