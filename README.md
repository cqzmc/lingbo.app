# 领博 App

Android 安装包发布仓库。手机端请打开 **[Releases](https://github.com/cqzmc/lingbo.app/releases/latest)** 下载最新 APK 覆盖安装。

- 包名：`com.lingbo.notes`
- 当前 Latest：**0.4.33 (433)**，2026-12-01
- 覆盖安装可保留账号与本地笔记

## 版本记录

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| [0.4.33](https://github.com/cqzmc/lingbo.app/releases/tag/v0.4.33) | 2026-12-01 | 阅读菜单收敛为「摘要／版本／整理／问答」，文件长按菜单，快传入口，兼容缺少 `Array.at` 的 Android 运行时 |
| [0.4.28](https://github.com/cqzmc/lingbo.app/releases/tag/v0.4.28) | 2026-11-03 | 修复 Android 本机 Office 资源加载与 XLSX 范围误判 |

> 0.4.25—0.4.27、0.4.30—0.4.32 为排查候选版，未发布至 Releases。

## 校验安装包

下载后核对 SHA-256，确保安装包完整：

```powershell
Get-FileHash .\Lingbo-0.4.33-release.apk -Algorithm SHA256
```

| 版本 | 大小（字节） | SHA-256 |
| --- | --- | --- |
| 0.4.33 | 120455435 | `c7d10cccddd309181b2d8b53dd6fa7b00f0d16df77e0803756ec54fb39e9132e` |
| 0.4.28 | 164092247 | `a82d382136e25c9a1fdac605cae7e950b35ace3d317900aa7fb99552b2d004ba` |

签名：沿用同一发布证书，`v1` / `v2` / `v3` 签名校验通过，覆盖安装不会丢失数据。

源码仓库：<https://github.com/cqzmc/lingbo>（私有）
