# 小猪打板公开更新通道

Windows 稳定版 **0.3.22** 和 Android 预览版 **0.3.21** 都支持在热点列表中点击题材，选择「加入排除题材列表」。下轮扫描生效，重启后保留。Windows 版也已支持扫描中移出自选、备用行情与可选的自动扫描省电模式。[下载 Windows 完整包](https://github.com/ShaXiaozhu/api/releases/download/xiaozhu-daban-v0.3.22/XiaoZhu.Daban-0.3.22-win-x64.zip) · [下载 Android APK](https://github.com/ShaXiaozhu/api/releases/download/xiaozhu-daban-v0.3.21/XiaoZhu.Daban.apk)

| 平台 | 更新方式 | 客户端使用的清单 |
| --- | --- | --- |
| Windows | 0.3.16 点击「检查更新」可安装差异包。更早版本可在更新窗口点击「打开下载页面」取得完整 ZIP。 | [Windows 稳定版](stable.json) |
| Android 预览版 | 0.3.13 起可在「设置 → 检查更新」下载 APK，由系统确认安装。如果旧版停在「正在准备并验证安装包」，请取消后从公开发布页下载同签名 APK，打开文件覆盖安装。0.3.12 首次升级也可使用这个方式。 | [Android 预览版](android/preview.json) |

Windows 安装包保存在 `releases/<版本>/`。Windows 客户端校验 HTTPS 地址、下载大小、压缩包与包内文件的 SHA-256。清单中的 `minimumAutoUpdateVersion` 指定差异包支持的最低版本。

Android APK 保存在 `android/preview/<versionCode>/XiaoZhu.Daban.apk`。手机客户端先核对大小和 SHA-256，安装前核对包名、签名与版本号。

发布时先上传已通过验收的版本化安装包并核对公开下载，再切换对应清单。发布后使用实际旧客户端验证检查、下载和安装，记录验收结果。若公开包校验或安装失败，恢复受影响通道上一份通过验证的清单。
