# 攒劲阴阳柳师·桌宠版

**把柳师请到你的桌面上，攒劲得很！**  ·  v1.6.6  ·  免费  ·  Windows / Android / macOS / Linux

点一下肚子，柳师拿起油饼边吃边说。连点三下，他就笑起来了。放着不管，他还会喝茶、翻老黄历，困了就打个盹。

![原版和戴石头眼镜的柳师坐在炕桌前](media/kang.png)

## 下载 v1.6.6

按设备选 **一个** 文件。也可以打开 [Releases 下载页](https://github.com/JokerAlger/LiuShi-Pet/releases/tag/v1.6.6)，展开 **Assets**。GitHub 自动提供的 Source code 压缩包只包含本仓库的说明和预览。

| 系统 | 下载文件 | 大小 | 使用条件 |
| --- | --- | ---: | --- |
| Windows 7 SP1 | [LiuShi-Pet-1.6.6-Win7.exe](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-Win7.exe) | 21.3 MiB | 兼容测试版，建议 .NET Framework 4.8 |
| 其他 Windows | [LiuShi-Pet-1.6.6-Windows.exe](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-Windows.exe) | 21.3 MiB | 需要 .NET Framework 4.8，双击运行 |
| Android | [LiuShi-Pet-1.6.6-Android.apk](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-Android.apk) | 162.1 MiB | Android 8.0 及以上 |
| macOS | [LiuShi-Pet-1.6.6-macOS.zip](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-macOS.zip) | 232.6 MiB | Intel 和 Apple Silicon 共用 |
| Debian / Ubuntu / Mint | [LiuShi-Pet-1.6.6-all.deb](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-all.deb) | 232.2 MiB | 系统软件包管理器 |
| Fedora / RHEL / Rocky | [LiuShi-Pet-1.6.6-noarch.rpm](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-noarch.rpm) | 232.2 MiB | 系统软件包管理器 |
| Arch / Manjaro | [LiuShi-Pet-1.6.6-1-any.pkg.tar.zst](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-1-any.pkg.tar.zst) | 232.2 MiB | 系统软件包管理器 |
| 其他 Linux 桌面 | [LiuShi-Pet-1.6.6-Linux-portable.zip](https://github.com/JokerAlger/LiuShi-Pet/releases/download/v1.6.6/LiuShi-Pet-1.6.6-Linux-portable.zip) | 232.4 MiB | 解压后运行 sh ./liushi |

[文件校验值](SHA256SUMS.txt) · [分平台安装说明](INSTALL.txt) · [Agent 下载清单](downloads.json) · [反馈问题或建议](https://www.wenjuan.com/s/UZBZJvOMxQZ/)

### 让豆包电脑版帮你下载

打开豆包电脑版，选择「工作任务」，发送下面的提示词。若当前环境无法下载文件，可让豆包指出上表中对应的文件名，再自行点击下载。Windows 版免安装。

> 请打开 https://github.com/JokerAlger/LiuShi-Pet 这个 GitHub 仓库，先识别我正在使用的操作系统，Linux 还要确认发行版。读取根目录的 downloads.json，只从这个仓库 v1.6.6 的 Releases 下载适合本机的一个安装包。下载到我的下载目录，核对文件大小和 SHA-256，告诉我文件位置和结果。核对失败就停止。检查运行环境，等我确认后再安装或打开。遇到安全提示或权限请求请暂停让我处理。

只想手动下载，直接点上表对应的文件名即可。更多细节见 [Agent 操作说明](AGENTS.md)。

## 第一次使用

- **Windows 7 SP1** 选择 Win7.exe。此版使用软件渲染并降低刷新频率，尚未在 Win7 实机验证。运行失败时查看 %LOCALAPPDATA%\Sovane\Liushi\win7-error.log，分享前请遮盖用户名和路径。
- **Windows** 将 EXE 保存到固定文件夹，双击运行。需要 .NET Framework 4.8。可用滚轮旋转视角，右键菜单中可选开机自启。EXE 未使用商业代码签名。
- **Android** 安装 APK 后可先在应用内体验。需要桌面显示时，点「开启桌面悬浮」，按系统提示授权，返回应用再点一次。部分系统会限制后台运行。
- **macOS** 安装与芯片架构匹配的 Java，解压后打开「攒劲阴阳柳师.app」。未使用 Apple Developer ID 签名或公证，系统可能阻止启动。
- **Linux** 用系统软件包管理器安装对应包。通用版解压后，在包含 liu.jar 的目录运行 `sh ./liushi`。部分 Wayland 环境可能限制置顶或透明显示。

macOS 和 Linux 需要支持图形界面的 Java 11 或更高版本及中文字体，推荐 Java 17 或 21。两端使用预渲染动画，尚未完成实机兼容性验证。如系统提示风险，请先核实来源和文件校验值。

## 和柳师互动

<img src="media/tea.gif" alt="柳师吃油饼、端碗喝茶的动作演示" width="280" align="right">

首次手动启动时，可以选择简洁版或炕上版，两种都可以戴石头眼镜。选好后会自动记住。

| 操作 | 柳师的反应 |
| --- | --- |
| 点头部 | 随机语录或动作 |
| 点肚子 | 吃油饼，说两句 |
| 快速连点三下 | 大笑 |
| 拖动 | 换个位置 |
| 电脑右键、安卓长按 | 切换形象、选动作、查看关于页 |

炕上版常摆着热茶、油饼和老黄历。简洁版只在吃喝、上炕时显示炕。待机时没有对白。想看柳师上炕，记得留意鞋掉下去以后，两只脚碰了几次。

<br clear="right">

## 作者与反馈

软件作者 **Sovane**，抖音号 `42859116501`。人物形象取自抖音 **柳老丝**，抖音号 `Lxf961112`。在应用「关于」页可以前往两位的抖音主页。

[填写反馈问卷](https://www.wenjuan.com/s/UZBZJvOMxQZ/) 时，请尽量写明系统、版本、操作步骤和出现的问题，截图请遮挡个人信息。

软件永久免费，仅供个人非商业娱乐，禁止收费转卖。软件原创部分 © 2026 Sovane。人物形象和原声等素材的权利归各自权利人。本仓库用于发布安装包、说明与预览，不包含桌宠程序源代码。
