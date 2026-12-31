# 造梦西游 · 高清重制版

Windows 和 macOS 的免费下载、更新与修复。使用启动器可沿用旧版存档和已有高清图包。

## 下载启动器 1.0.0

如果你用的是游戏 0.12.6 附带的旧启动器，请退出后从下表下载新版，替换旧启动器即可。以后有新版时可在启动器内确认更新并重启。

| 系统 | 下载 | 首次使用 |
| --- | --- | --- |
| Windows x64 | [Windows 启动器](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.0/ZMXY-Launcher-Windows.exe) | 双击运行，选择游戏专用目录，点「保存并检查」后安装。 |
| macOS 12 及以上，Intel 和 Apple 芯片 | [Mac 通用启动器](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.0/ZMXY-Launcher-macOS.zip) | 解压后将 `ZMXY-Launcher.app` 放入可写的目录，例如 `~/Applications`。打开启动器，在「下载设置」中选择游戏。 |

[更新日志和历史版本](https://github.com/kalanyang/zmxy-remake-releases/releases) · [启动器 SHA-256](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.0/SHA256SUMS.txt)

首次安装建议预留 20 GB 空间。请下载上表中的启动器。Release 下的 `.bin` 分块由启动器自动组装，GitHub 的 Source code 压缩包不含游戏。Mac 启动器和游戏尚未通过 Apple 公证。如系统阻止打开，请保留系统安全设置。

## 已经装过游戏

1. 保存进度并完全退出游戏。Windows 选择包含 `ZMXYRemake.exe` 的文件夹，也可先把启动器放入该文件夹。macOS 可直接选择「应用程序」里的「造梦西游·高清重制版.app」或旧名 `ZMXY-HD.app`，无需移动游戏。如果系统需要授权，请核对访达提示中的游戏名称。
2. 检查完成后核对预计下载量。启动器会复用内容一致的本地文件和图包分块，可以跨版本更新。若下载中断，下次在同一目录继续即可。
3. 启动器按清单检查损坏或缺失的文件。修复或更新完成后点「启动游戏」。网络不可用时仍可启动已经安装的游戏。升级后可以在「下载设置」里回滚一次。请保留专用游戏目录内的 `.zmxy` 文件夹。Mac 的「应用程序」安装会将备份保存在 `~/Library/Application Support/ZMXY-Launcher/Installations/`。

回滚仅恢复游戏程序和资源，无法恢复已经覆盖的游戏进度。存档与联机身份保存在游戏目录之外。Windows 用户可备份 `%USERPROFILE%\AppData\LocalLow\ZMXYRemake\ZMXY-HD` 下的 `Saves` 和 `ServerProfiles`，不要转发身份文件。

## 下载设置

默认先走第三方 GitHub 加速服务 `https://gh-proxy.com/`，失败时尝试 GitHub 直连。第三方服务可看到下载请求和 IP 地址。可改用其他 HTTPS 前缀，例如 `https://ghproxy.net/`，或留空直连。在「下载设置」中修改，点「保存并检查」生效。无需 GitHub 账号，请勿在代理地址中填入令牌或密码。

请从此仓库获取启动器。启动器用内置公钥验证更新清单签名，再校验分块和完整文件的 SHA-256。[查看签名公钥](release.pub)

## 使用范围

自有原创程序采用 [PolyForm Noncommercial 1.0.0](LICENSE)，仅供非商业用途。请勿付费倒卖或经营收费服。原作素材及第三方组件的权利归各自权利人所有，详见[第三方声明](THIRD_PARTY_NOTICES.md)与 [Go 运行时许可](GO-LICENSE.txt)。
