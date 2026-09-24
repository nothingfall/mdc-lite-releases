# 本地版安装与使用

适用于 `4.1.0-local-rc3` **预览版**。下载入口见[首页](../README.md#下载与版本)。程序包已包含本地后端、构建好的网页、运行环境和媒体工具，无需分别部署前后端，也无需安装 Python、Node.js 或 Docker。

## 选择系统和处理器

| 包名后缀 | 适用环境 | 当前验证边界 |
| --- | --- | --- |
| `windows-x64.zip` | Intel/AMD 64 位 Windows | 在 Windows Server 2022 验证；Windows 10/11 真实桌面仍待验证，无代码签名 |
| `macos-arm64.tar.gz` | Apple Silicon Mac，macOS 14 或更高 | 不适用于 Intel Mac；未做 Developer ID 签名或公证 |
| `linux-arm64.tar.gz` | ARM64 Linux，GLIBC 2.36+ | 在 Debian 12 验证 |
| `linux-x64.tar.gz` | x86-64 Linux，GLIBC 2.38+ | 在 Ubuntu 24.04 验证 |

Linux 包不适用于原生 Alpine/musl。以上是当前构建要求与已验环境，不代表所有满足版本条件的系统都已测试。SMB/NFS/UNC 的实际共享挂载仍待验收。

## 校验与解压

下载所需的**一个完整压缩包**及同一 Release 的 `SHA256SUMS.txt`，不需要分片拼接。

- Windows PowerShell：`Get-FileHash .\mdc-lite-4.1.0-local-rc3-windows-x64.zip -Algorithm SHA256`。
- macOS：`shasum -a 256 mdc-lite-4.1.0-local-rc3-macos-arm64.tar.gz`。
- Linux：`sha256sum mdc-lite-4.1.0-local-rc3-linux-x64.tar.gz`；ARM64 替换文件名。

将计算结果与校验文件中该包的行比较，确认一致后完整解压。各平台解压后统一为 `mdc-lite/`；其中程序和 `_internal/` 必须保持相邻。不要只取出一个可执行文件。

## 启动

Windows：进入解压后的 `mdc-lite` 文件夹，双击 `mdc-lite.exe`，或在 PowerShell 执行：

```powershell
.\mdc-lite.exe start
```

macOS / Linux：在终端进入解压后的 `mdc-lite` 文件夹：

```sh
./mdc-lite start
```

程序会打开本机浏览器。首次设置管理员密码；默认监听 `127.0.0.1:9210`。首次初始化时使用启动器打开的地址，以完成账号设置。macOS 首次加载原生库可能约一分钟。当前没有 `.app`、DMG 或 MSI 安装程序；系统可能提示未签名或未公证，正式签名版仍在规划中。

已存在同一用户数据目录的实例时，重复启动复用该实例。端口被其他程序占用时：

```sh
./mdc-lite start --port 0
```

无桌面的 Linux 可用 `./mdc-lite start --no-browser`，服务仍只监听本机；远程管理时可使用自己配置的 SSH 本地端口转发。

## 日常使用

1. 在“目录”中添加**当前运行程序的电脑能访问到的目录**。
2. 可先在“测试刮削”输入影片代码，检查来源和配置。
3. 扫描入库读取现有文件及 NFO；扫描本身不会下载资料或移动文件。
4. 选择刮削、补全或整理任务，在“任务”页查看进度与明细。

关闭浏览器后后台任务继续。查询与安全停止：

```sh
./mdc-lite status
./mdc-lite stop
```

Windows 对应使用 `.\mdc-lite.exe status` / `.\mdc-lite.exe stop`。如果停止仍在等待文件操作完成，先查询状态和日志。

## 用户数据与升级

| 系统 | 默认数据目录 |
| --- | --- |
| macOS | `~/Library/Application Support/mdc-lite` |
| Linux | `$XDG_DATA_HOME/mdc-lite`，未设置时 `~/.local/share/mdc-lite` |
| Windows | `%LOCALAPPDATA%\mdc-lite` |

配置、账号、数据库与任务历史独立于程序目录。升级前安全停止服务并备份用户数据，再解压新包到新程序目录，使用原用户数据目录启动。`--data-dir` 可以指定独立测试目录；start、status、stop 应使用同一目录。

本地版与 NAS Docker 版是独立实例，不会自动同步配置、任务或数据库。只是想操作 NAS 时，直接用浏览器访问 NAS 的现有服务即可。

[返回首页](../README.md) · [版本状态与已知限制](RELEASE-STATUS.md)
