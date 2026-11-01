<div align="center">

# 老头乐 · OldMan

**免费、无广告、注重隐私的 Android 适老效率工具箱**

自动跳广告 · 视频自动翻页 · 排班写入日历 · B站经验助手 · 应用内一键更新

[![Release](https://img.shields.io/github/v/release/Ryan-xZ/OldMan?style=flat-square&label=release&color=4C8BF5)](https://github.com/Ryan-xZ/OldMan/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Ryan-xZ/OldMan/total?style=flat-square&label=downloads&color=4C8BF5)](https://github.com/Ryan-xZ/OldMan/releases)
[![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)](#-安装)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-Material3-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)

[下载最新版](https://github.com/Ryan-xZ/OldMan/releases/latest) · [功能](#-功能一览) · [安装](#-安装) · [权限](#-权限说明) · [更新](#-应用内更新) · [常见问题](#-常见问题)

</div>

---

> **老头乐永久免费。** 如果你是在任何地方「花钱买到」的，说明你被骗了，请立即退款。
> 任何收费版本均为二次打包，与本项目无关；请只从本仓库 Releases 下载安装包。

> 本仓库为 **发布仓库**，提供签名 APK 下载与使用说明；应用为闭源分发，源码不随仓库公开。

## ✨ 功能一览

- **跳广告** —— 通用规则引擎，开屏 / 弹窗广告自动点跳过；规则可从剪贴板或 txt 文件导入，能直接吃同类工具导出的规则文本，支持关键词 / view-id / 弹窗关闭与手势兜底
- **自动翻页** —— 基于无障碍的悬浮辅助窗，短视频广告自动上滑翻页，适配哔哩哔哩、红果免费短剧等多个应用
- **排班助手** —— 把排班表一键写入系统日历，支持月份快切、实时识别天数、按月删除
- **B站助手** —— 登录后可查看每日经验任务进度、投币 / 观看 / 分享完成情况与升级预估
- **应用内更新** —— 通过 GitHub Releases 检查新版本，支持国内镜像加速下载并一键安装
- **通知栏统计** —— 常驻显示已跳过广告数与自动翻页数，深浅色自适应

界面为适老化的大字号、简洁卡片设计，核心操作尽量一步直达；所有数据均保存在设备本地。

## 📥 安装

1. 打开本仓库的 [Releases](https://github.com/Ryan-xZ/OldMan/releases) 页面；
2. 下载最新版本的 `OldMan-vX.Y.Z.apk`；
3. 安装前请在系统提示中允许「安装未知来源应用」（仅本应用需要，用于应用内自动更新）。

> 若 GitHub 直连下载缓慢，App 内的更新弹窗提供「镜像站加速下载」入口。

## 🔧 权限说明

| 权限 | 用途 |
| --- | --- |
| 悬浮窗显示 | 展示自动工具悬浮辅助窗 |
| 无障碍服务 | 跳广告等自动化点击（需在系统设置手动开启） |
| 通知 | 悬浮窗前台服务常驻通知与统计 |
| 日历读写 | 排班写入 / 删除系统日历 |
| 网络 | B站数据拉取、更新检查与下载 |
| 安装未知应用 | 应用内更新安装新版 APK |

所有数据均保存在设备本地，B站登录凭证仅存于本机，不上传到任何第三方。

## 🔄 应用内更新

应用启动或「设置 → 关于 → 检查更新」时，会通过 GitHub Releases 获取最新版本：

- 发现新版本弹出更新说明，可直接「下载安装」或「镜像加速下载」；
- 支持「忽略本次 / 稍后」，关闭后不再重复提醒该版本；
- 「设置 → 关于 → 版本信息」处提供本仓库 GitHub 入口，可查看说明或提交 Issue 反馈。

## ❓ 常见问题

<details>
<summary><b>跳广告规则从哪里来？</b></summary>

本应用不内置规则。请在「跳广告」页从剪贴板导入，或使用「设置 → 导出 / 导入」加载 txt 规则文件；兼容同类工具导出的规则文本。

</details>

<details>
<summary><b>开启后首页仍显示「未运行」？</b></summary>

自动翻页需要「无障碍服务 + 悬浮窗 + 通知」三项权限齐全，缺任意一项都会显示未运行，请按 App 内引导逐项开启。

</details>

<details>
<summary><b>GitHub 直连下载很慢？</b></summary>

在 App 内更新弹窗点「镜像加速下载」即可走国内镜像；镜像失败会自动回退 GitHub 直链。

</details>

## ⚠️ 免责声明

- 本项目仅供学习与个人效率用途，请遵守相关平台的服务条款；
- 「跳广告」「B站助手」等功能依赖各平台公开接口与无障碍能力，接口可能随平台更新而失效；
- 请通过本仓库 Releases 下载官方 APK，勿使用来路不明的二次打包版本。

## 📄 许可

本项目版权归开发者所有。仓库内的文档与安装包可用于下载与使用目的；如需转载或分发安装包，请注明来源并保持文件完整，勿修改安装包内容。

## 🗒 更新日志

更新日志随每个 Release 发布，完整历史见 [Releases](https://github.com/Ryan-xZ/OldMan/releases)。
