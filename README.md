# 造梦西游 · 高清重制版

**[游戏 0.13.0 正式版](https://github.com/kalanyang/zmxy-remake-releases/releases/tag/v0.13.0)**　·　[更新记录](https://github.com/kalanyang/zmxy-remake-releases/releases)

按 **F10 → 玩法** 可在简单、普通、困难和地狱之间切换。存档扩至 20 个，联机房主可开启双倍小怪和队友协作。

新增六款动态头衔。通关后在 **任务 → 活动任务** 领取，旧档已有的通关记录也算。第一页为广寒宫、挑战后羿的传说头衔，第二页为四款「造梦重启」头衔。

已有玩家请保存进度、退出游戏，用启动器增量更新。**联机双方及独立服务器需一起更新到 0.13.0。**

## 下载启动器 1.0.2

从 1.0.2 起，启动时发现新版会倒计时 3 秒，然后自动下载、校验并重启。倒计时或下载期间可点「稍后更新」继续检查游戏。

Windows 旧版若提示「请先将启动器恢复原名」，可直接下载 1.0.2 替换旧启动器，或将旧文件改回 `ZMXY-Launcher-Windows.exe` 再点「更新启动器」。新版会保留中文名和浏览器添加的 `(1)`，无需重装游戏。如果用的是游戏 0.12.6 附带的旧启动器，也请从下表下载并替换一次。

| 系统 | 下载 | 首次使用 |
| --- | --- | --- |
| Windows x64 | [Windows 启动器](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.2/ZMXY-Launcher-Windows.exe) | 双击运行，选择游戏专用目录，点「保存并检查」后安装。 |
| macOS 12 及以上，Intel 和 Apple 芯片 | [Mac 通用启动器（DMG）](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.2/ZMXY-Launcher-macOS.dmg) | 打开 DMG，把左侧启动器拖到右侧「应用程序」，复制完成后推出磁盘映像，再从「应用程序」打开启动器。 |

[更新日志和历史版本](https://github.com/kalanyang/zmxy-remake-releases/releases) · [启动器 SHA-256](https://github.com/kalanyang/zmxy-remake-releases/releases/download/launcher-v1.0.2/SHA256SUMS.txt)

首次安装建议预留 20 GB 空间。请下载上表中的启动器。Release 下的 `.bin` 分块由启动器自动组装，GitHub 的 Source code 压缩包不含游戏。Mac 启动器和游戏尚未通过 Apple 公证。如系统阻止打开，请保留系统安全设置。

### Mac 安装示意

![将左侧启动器拖到右侧应用程序文件夹](mac-install.png)

启动器自更新会自动获取并核验 ZIP，无需手动解压。若当前账户对系统「应用程序」没有写权限，可将启动器放入个人的 `~/Applications`。游戏可保留在原处。

## 已经装过游戏

1. 保存进度并完全退出游戏。Windows 选择包含 `ZMXYRemake.exe` 的文件夹，也可先把启动器放入该文件夹。macOS 可直接选择「应用程序」里的「造梦西游·高清重制版.app」或旧名 `ZMXY-HD.app`，无需移动游戏。如果系统需要授权，请核对访达提示中的游戏名称。
2. 检查完成后核对预计下载量。启动器会复用内容一致的本地文件和图包分块，可以跨版本更新。若下载中断，下次在同一目录继续即可。
3. 启动器按清单检查损坏或缺失的文件。修复或更新完成后点「启动游戏」。网络不可用时仍可启动已经安装的游戏。升级后可以在「下载设置」里回滚一次。请保留专用游戏目录内的 `.zmxy` 文件夹。Mac 的「应用程序」安装会将备份保存在 `~/Library/Application Support/ZMXY-Launcher/Installations/`。

回滚仅恢复游戏程序和资源，无法恢复已经覆盖的游戏进度。存档与联机身份保存在游戏目录之外。Windows 用户可备份 `%USERPROFILE%\AppData\LocalLow\ZMXYRemake\ZMXY-HD` 下的 `Saves` 和 `ServerProfiles`，不要转发身份文件。

## 下载设置

默认先走第三方 GitHub 加速服务 `https://gh-proxy.com/`，失败时尝试 GitHub 直连。第三方服务可看到下载请求和 IP 地址。可改用其他 HTTPS 前缀，例如 `https://ghproxy.net/`，或留空直连。在「下载设置」中修改，点「保存并检查」生效。无需 GitHub 账号，请勿在代理地址中填入令牌或密码。

请从此仓库获取启动器。启动器用内置公钥验证更新清单签名，再校验分块和完整文件的 SHA-256。[查看签名公钥](release.pub)

## 独立服务器 0.13.0

[Windows x64](https://github.com/kalanyang/zmxy-remake-releases/releases/download/v0.13.0/ZMXY-HD-Server-0.13.0-win-x64.zip)　·　[Linux x64](https://github.com/kalanyang/zmxy-remake-releases/releases/download/v0.13.0/ZMXY-HD-Server-0.13.0-linux-x64.tar.gz)　·　[校验文件](https://github.com/kalanyang/zmxy-remake-releases/releases/download/v0.13.0/SHA256SUMS.txt)

仅自行开服时需要下载。更新前请备份存档和配置。

## 使用范围

自有原创程序采用 [PolyForm Noncommercial 1.0.1](LICENSE)，仅供非商业用途。请勿付费倒卖或经营收费服。原作素材及第三方组件的权利归各自权利人所有，详见[第三方声明](THIRD_PARTY_NOTICES.md)与 [Go 运行时许可](GO-LICENSE.txt)。
