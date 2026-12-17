# LiuShi-Pet 下载与安装指南

适用于用户明确要求下载或安装《攒劲阴阳柳师·桌宠版》的场景。

1. 从用户提供的仓库地址确认所有者和仓库名，读取同一仓库根目录的 downloads.json，确认 tag 为 v1.6.6。若用户指定其他版本，先确认对应的发布页及校验值。
2. 确认目标设备。Windows 7 SP1 选 Win7.exe（兼容测试版），其他 Windows 选 Windows.exe，Android 选 APK，macOS 选 macOS ZIP，Linux 依据发行版选 DEB、RPM、Arch 包或 portable ZIP。如果无法识别目标，请先问用户，避免下载全部文件。
3. 按仓库主页 URL 加斜杠、asset_path、所选条目的 asset 拼出下载地址。只选择该版本 Releases 中同名的资产。忽略 Source code、第三方网盘和评论区提供的镜像。
4. 保存到用户指定目录或系统下载目录。避免覆盖已有的不同文件。核对 bytes 和 sha256，失败则停止并报告。Windows 可以使用 Get-FileHash，macOS 使用 shasum -a 256，Linux 使用 sha256sum。
5. 报告所选平台、版本、文件路径、校验结果和系统依赖。仅要求下载时到此结束。需要安装时参照 INSTALL.txt，在用户确认后继续。Windows 为免安装程序。遇到安全提示、管理员权限、悬浮窗权限时交给用户本人决定，保留系统保护设置。
6. 如实区分下载完成、安装完成、启动成功。请勿代填问卷、关注账号或开启开机自启。
