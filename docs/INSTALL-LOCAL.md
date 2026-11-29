# Linux 独立应用与本地预览版安装指南

无需安装 Docker、Python 或 Node.js。程序包内含 Cython 编译的后端核心、Web 前端界面及静态媒体工具（`ffmpeg` / `ffprobe`），解压即可运行。

## 一、支持平台与系统要求

| 包名模式 | 适用环境 | 系统要求与说明 |
| --- | --- | --- |
| `mdc-lite-<tag>-linux-x64.tar.gz` | Linux x86-64（`1.1+` 自动构建） | 要求 **GLIBC 2.38+**（如 Ubuntu 24.04+、Debian 13+ 等）；不适用于 Alpine/musl |
| `mdc-lite-4.1.0-local-rc3-linux-arm64.tar.gz` | Linux ARM64（`4.1.0-local-rc3` 预览） | 要求 **GLIBC 2.36+**（如 Debian 12+）；不适用于 Alpine/musl |
| `mdc-lite-4.1.0-local-rc3-macos-arm64.tar.gz` | macOS Apple Silicon（`4.1.0-local-rc3` 预览） | 要求 macOS 14+（不支持 Intel Mac；未签名/未公证） |
| `mdc-lite-4.1.0-local-rc3-windows-x64.zip` | Windows x64（`4.1.0-local-rc3` 预览） | 未进行代码签名，首次运行可能触发系统安全提示 |

---

## 二、校验与解压（以 Linux x64 为例）

从 [Releases 页面](https://github.com/nothingfall/mdc-lite-releases/releases) 下载对应版本的安装包与 `SHA256SUMS.txt`：

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf mdc-lite-<tag>-linux-x64.tar.gz
cd mdc-lite
```

> 解压后的 `mdc-lite` 可执行文件与同级的 `_internal/` 目录必须保持相邻，**不要单独移动可执行文件**。

---

## 三、启动、状态查询与安全停止

### 桌面环境启动（自动打开浏览器）

```bash
./mdc-lite start
```

### 服务器 / 无桌面 Linux 启动

```bash
./mdc-lite start --no-browser
```

默认仅监听 `127.0.0.1:9210`。若端口被占用，可追加 `--port 0` 自动分配空闲端口（实际地址会在终端输出）；若需远程管理无桌面服务器，推荐通过 SSH 端口转发访问（`ssh -L 9210:127.0.0.1:9210 user@server`）。

### 查询状态与停止

关闭浏览器不会中断后台任务。日常管理请使用启动器命令：

```bash
./mdc-lite status
./mdc-lite stop
```

首次启动时请在终端或打开的页面按提示完成管理员密码初始化。

---

## 四、使用 systemd 作为后台服务运行（Linux 服务器可选）

如果你希望开机自启，可参考如下 unit 配置（按实际解压路径与用户名调整）：

```ini
[Unit]
Description=mdc-lite Standalone Service
After=network-online.target
Wants=network-online.target

[Service]
Type=forking
User=mdc
Group=mdc
WorkingDirectory=/opt/mdc-lite
ExecStart=/opt/mdc-lite/mdc-lite start --no-browser --data-dir /var/lib/mdc-lite
ExecStop=/opt/mdc-lite/mdc-lite stop --data-dir /var/lib/mdc-lite
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

---

## 五、用户数据目录与升级

配置、认证凭据、SQLite 数据库与日志默认保存在用户数据目录，与程序目录完全分离：

| 系统 | 默认数据目录 |
| --- | --- |
| Linux | `$XDG_DATA_HOME/mdc-lite`（默认 `~/.local/share/mdc-lite`） |
| macOS | `~/Library/Application Support/mdc-lite` |
| Windows | `%LOCALAPPDATA%\mdc-lite` |

如需自定义位置，在 `start`、`status`、`stop` 时传入一致的 `--data-dir /path/to/data` 即可。

**升级步骤**：先执行 `./mdc-lite stop` 安全排空任务并停止服务，备份数据目录后，用新版本完整替换 `mdc-lite/` 程序目录，再用原数据目录启动即可。

[返回首页](../README.md) · [版本变更](../CHANGELOG.md) · [发行状态与限制](RELEASE-STATUS.md)
