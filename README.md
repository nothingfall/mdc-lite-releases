# mdc-lite

**mdc-lite** 是面向个人媒体库的影片资料刮削、文件整理与可视化管理服务。识别影片番号，自动获取元数据、封面、剧照与字幕，生成 Emby / Jellyfin 兼容的 NFO 与图片资产，并通过现代化的 Web 界面管理影片库、女优资料与刮削任务。

> **发行说明**
>
> - 本仓库为 **mdc-lite 闭源发行仓库**，仅提供使用文档、部署配置、版本变更记录与编译后的发行产物（不含源代码）。
> - 所有发行产物均由构建流水线将核心后端模块编译为原生二进制扩展（`.so`），并通过镜像逐层无源码残留审计与运行时冒烟验证。
> - **Docker 双架构镜像（`linux/amd64` + `linux/arm64`）** 与 **Linux x64 独立应用（免容器 / 免 Python）** 均发布在本仓库的 [Releases](https://github.com/nothingfall/mdc-lite-releases/releases) 与 GHCR。

## 目录

- [下载与镜像地址](#下载与镜像地址)
- [核心功能](#核心功能)
- [快速开始](#快速开始)
- [存储与整理重要说明](#存储与整理重要说明)
- [使用指南与发行文档](#使用指南与发行文档)
- [版本变更](#版本变更)

---

## 下载与镜像地址

### 1. Docker 镜像（推荐，支持 `linux/amd64` 与 `linux/arm64`）

- **GHCR 镜像**：`ghcr.io/nothingfall/mdc-lite-releases:latest`（或指定版本标签，如 `:1.1`）
- **离线压缩包**：前往 [Releases 页面](https://github.com/nothingfall/mdc-lite-releases/releases) 下载对应版本与架构的 `.tar.gz` 文件及 `SHA256SUMS.txt`、`docker-compose.yml`。

### 2. Linux 独立应用（免 Docker / 免安装 Python）

- 自 `1.1` 起随发行流程自动构建 `mdc-lite-<tag>-linux-x64.tar.gz`，内置编译后端、Web 界面及静态编译验证的 FFmpeg/ffprobe，解压即可运行（要求 GLIBC 2.38+）。
- 前往 [Releases 页面](https://github.com/nothingfall/mdc-lite-releases/releases) 获取最新版。

### 3. 历史基线版本（可直接下载）

| 版本 | 形态 | 适用平台 | 下载入口 |
| --- | --- | --- | --- |
| `v4.0.0` | Docker 稳定版 | Linux x64 (`amd64`) / ARM64 | [v4.0.0 Release](https://github.com/nothingfall/mdc-lite-releases/releases/tag/v4.0.0) |
| `v4.1.0-local-rc3` | 跨平台本地预览版 | Linux x64 / ARM64、macOS ARM64、Windows x64 | [v4.1.0-local-rc3 Release](https://github.com/nothingfall/mdc-lite-releases/releases/tag/v4.1.0-local-rc3) |

> 提示：GitHub Release 页面自动生成的 `Source code (zip/tar.gz)` 仅包含本仓库的文档与 Compose 模板，并非程序安装包。下载安装包后请务必对照 `SHA256SUMS.txt` 校验。

---

## 核心功能

| 模块 | 主要能力 |
| --- | --- |
| **影院质感海报墙** | 支持竖版海报、横版卡片、列表三种视图与骨架屏加载；内置 Emby 风格 6 项排序（加入日期、发行日期、名称、番号、评分、随机）与升降序；支持按本地文件标签（`4K`、`字幕`、`破解`、`无码`）与 NFO 内容分类独立筛选；封面自动叠加评分徽章与版本角标。 |
| **沉浸式详情页** | 采用 `fanart → thumb → poster` 柔和模糊头图布局，展示多版本/CD 文件、视频探针信息与高清剧照灯箱（支持键盘快捷键 `/` 搜索、`Esc` 逐层关闭）。 |
| **多源刮削与单一权威评分** | 支持多数据源聚合与自定义 JSON API / 网页解析规则（支持先测试再启用）；评分严格以 DMM 为首选，无有效评分时回退已启用且有效配置 Cookie 的 JavDB；支持不依赖本地视频的「测试刮削」。 |
| **独立女优库 v1 与艺名归并** | 内置只读版本化人物数据库（352 位常见女优、1,704 条多语种别名映射与简介证据），结合本地手工锁定资料（`name_locked`），自动合并曾用名与异体字卡片；支持头像上传裁剪、来源刷新与资料锁定。 |
| **Jellyfin / Emby 女优同步** | 支持保存前连接与鉴权探测，通过独立异步后台通道将已入库女优的头像（Base64 + MIME 适配，支持代理下载）与简介同步至 Jellyfin / Emby。 |
| **LLM 翻译与传统翻译** | 支持 OpenAI 兼容接口的 LLM 翻译引擎管理（内置可扩展模板、行内连通性测试、设为当前）与 MyMemory 传统引擎。 |
| **文件整理、硬链接与隔离恢复** | 支持原地整理、移动、复制和硬链接模式，生成 NFO、海报（含 YuNet 人脸识别 2:3 竖版裁切与左上角版本角标）、背景图、缩略图、字幕与剧照；支持先预览影响范围再隔离文件，并可按记录恢复或确认清理。 |
| **隐私安全浏览模式** | 一键模糊遮罩影片封面、背景、剧照、女优头像及测试图片，并可隐藏标题与简介仅保留番号；安全模式下背景原图不进入页面 DOM。 |

---

## 快速开始

### 方式一：Docker Compose（NAS / Linux 服务器推荐）

1. 下载本仓库根目录的 [`docker-compose.yml`](docker-compose.yml)，放入独立部署目录并创建 `.env`：

```dotenv
MDC_IMAGE=ghcr.io/nothingfall/mdc-lite-releases:latest
MDC_MEDIA_DIR=/absolute/path/to/your/media
MDC_ADMIN_USER=admin
MDC_ADMIN_PASS=replace-with-your-own-strong-password
MDC_UID=1000
MDC_GID=1000
MDC_BIND=127.0.0.1
MDC_PORT=9210
TZ=Asia/Shanghai
```

2. 启动容器：

```bash
docker compose up -d
```

3. 浏览器打开 `http://127.0.0.1:9210`（如需局域网访问请将 `MDC_BIND` 改为宿主机 IP 或 `0.0.0.0`），使用 `.env` 中设置的管理员账号登录。详细步骤与离线导入见 [Docker 安装与升级指南](docs/INSTALL-DOCKER.md)。

### 方式二：Linux 独立应用（免 Docker）

1. 从 [Releases](https://github.com/nothingfall/mdc-lite-releases/releases) 下载 `mdc-lite-<tag>-linux-x64.tar.gz` 与 `SHA256SUMS.txt` 并校验解压：

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xzf mdc-lite-<tag>-linux-x64.tar.gz
cd mdc-lite
```

2. 启动服务（无桌面服务器加 `--no-browser`）：

```bash
./mdc-lite start --no-browser
./mdc-lite status
./mdc-lite stop
```

详细参数、用户数据目录及 `systemd` 服务配置见 [Linux 与本地应用安装指南](docs/INSTALL-LOCAL.md)。

---

## 存储与整理重要说明

1. **NAS / 千部以上媒体库存储建议**：
   建议将 Docker 持久卷 `mdc-state`（`/app/state`，含 `mdc.db` 数据库、配置与认证信息）与 `mdc-logs`（`/app/logs`）放到 **SSD / NVMe** 存储池，媒体目录 `/media` 保留在机械盘（HDD）。千部以上影片并发刮削时，若数据库与视频写盘争抢机械盘随机 I/O，可能导致界面卡顿或前端状态探测短暂提示“连接失败”。
2. **硬链接模式（`hardlink`）挂载要求**：
   硬链接仅在**同一文件系统且同一个 Docker bind mount** 下有效（例如将共同父目录挂载为 `/media`，源目录使用 `/media/incoming`、目标目录使用 `/media/organized`）。分开挂载的 `/media` 与 `/app/output` 之间无法创建硬链接（触发 `EXDEV`），失败时不会回退复制。
3. **首次密码与安全**：
   首次启动禁止留空密码或使用旧默认密码 `mdc-admin`。初始化成功后，可从 `.env` 移除 `MDC_ADMIN_USER` / `MDC_ADMIN_PASS` 并重建容器，之后即可在 Web 页面修改密码；若环境变量继续保留，则始终以环境变量为准。

---

## 使用指南与发行文档

- [版本变更说明 (CHANGELOG)](CHANGELOG.md)
- [Docker 安装、离线导入、升级与回退指南](docs/INSTALL-DOCKER.md)
- [Linux 独立应用与本地预览版安装指南](docs/INSTALL-LOCAL.md)
- [发行状态、验证范围与已知限制](docs/RELEASE-STATUS.md)
- [第三方组件声明与许可说明](notices/THIRD_PARTY_NOTICES-DOCKER.md)

## 版本变更

完整更新历史请查看 [CHANGELOG.md](CHANGELOG.md)。
