# Docker 安装、升级与回退指南

本镜像支持 `linux/amd64`（Intel / AMD 64 位）与 `linux/arm64`（ARM NAS / Apple Silicon Linux VM）。镜像已内置编译后的后端服务、前端界面与 `ffmpeg`/`ffprobe`，运行前宿主机只需安装 Docker 与 Docker Compose。

## 一、获取镜像

### 方式 A：在线从 GHCR 拉取（推荐）

支持自动匹配宿主机 CPU 架构：

```bash
docker pull ghcr.io/nothingfall/mdc-lite-releases:latest
# 或拉取指定版本，例如：
# docker pull ghcr.io/nothingfall/mdc-lite-releases:1.1
```

> 若提示权限不足，说明该版本包尚未切换为 Public，可联系维护者开放包可见性，或改用下方的离线包安装。

### 方式 B：离线导入 Release 压缩包

前往 [Releases 页面](https://github.com/nothingfall/mdc-lite-releases/releases) 下载对应版本与架构的 `.tar.gz` 压缩包、`SHA256SUMS.txt` 和 `docker-compose.yml`：

1. 校验 SHA-256（可选但推荐）：

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

2. 导入镜像（以 `amd64` 为例，ARM64 替换为对应文件名）：

```bash
gunzip -c mdc-lite-<tag>-docker-linux-amd64.tar.gz | docker load
```

> 历史 `v4.0.0` 离线包导入后的镜像标签为 `mdc-lite:4.0.0-amd64` 或 `mdc-lite:4.0.0-arm64`；`1.1+` 离线包导入后的标签为 `ghcr.io/nothingfall/mdc-lite-releases:<tag>`（实际标签以 `docker load` 输出为准）。

---

## 二、全新部署

1. 创建一个空目录存放 [`docker-compose.yml`](../docker-compose.yml)，并在同目录新建 `.env` 文件（**不要将 `.env` 提交或分享给他人**）：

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

2. 注意事项：
   - **管理员密码**：首次初始化禁止空密码与旧默认密码 `mdc-admin`，否则容器将拒绝启动。初始化完成后，若希望改为在 Web 设置页修改密码，请从 `.env` 删除 `MDC_ADMIN_USER` 与 `MDC_ADMIN_PASS` 后再重建容器。
   - **目录权限**：容器默认以非 root 用户 `1000:1000` 运行，请确保 `MDC_MEDIA_DIR` 及宿主机挂载卷允许该 UID/GID 读写（或调整 `MDC_UID`/`MDC_GID`）。
   - **局域网访问**：默认仅绑定 `127.0.0.1:9210`；需要局域网其他设备访问时，将 `MDC_BIND` 设为 NAS 局域网 IP 或 `0.0.0.0`。
   - **SSD 存储建议**：千部以上媒体库建议将 `mdc-state`（`/app/state`）与 `mdc-logs`（`/app/logs`）放到 SSD / NVMe 卷上，避免 SQLite 写入与机械盘媒体写盘争抢随机 I/O。
   - **硬链接整理挂载**：若启用 `hardlink` 模式，源目录与目标目录必须处于同一个宿主机文件系统且位于**同一个 Docker bind mount**（例如都位于 `/media` 下）。`/media` 与 `/app/output` 之间无法硬链接。

3. 启动服务：

```bash
docker compose up -d
```

打开浏览器访问 `http://宿主机地址:9210` 即可登录使用。

---

## 三、已有实例升级与回退

已有部署请保留原 `docker-compose.yml`、挂载路径及持久卷，**不要执行 `docker compose down -v`**。

1. 确认没有正在运行或排队的刮削/整理任务。
2. 备份持久卷中的 `config.yaml`、`auth.json` 与 `mdc.db`，并记录当前运行中的镜像版本/digest。
3. 建议先用配置和数据库的**副本**在测试容器里验证新镜像，再升级正式实例。
4. 更新 `.env` 中的 `MDC_IMAGE` 为新版本标签，然后重建容器：

```bash
docker compose pull   # 若使用离线导入则跳过此步
docker compose up -d --force-recreate
```

5. 如需回退，仅将 `MDC_IMAGE` 改回上一版本标签并 `--force-recreate` 即可，保留现有数据卷，不要用旧数据库覆盖已升级后的新任务历史。

[返回首页](../README.md) · [版本变更](../CHANGELOG.md) · [发行状态与限制](RELEASE-STATUS.md)
