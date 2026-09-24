# Docker 稳定版安装

适用于 `4.0.0`，支持 `linux/amd64`（Intel/AMD 64 位）及 `linux/arm64`。服务器或 NAS 需要先安装 Docker 与 Compose。网页与后端随镜像一起运行，无需再部署前端。

## 选择安装方式

- 已获得私有 GHCR 权限：从 `ghcr.io/nothingfall/mdc-lite:4.0.0` 拉取，Docker 自动选择架构。
- 离线安装：从 [v4.0.0 Release](https://github.com/nothingfall/mdc-lite-releases/releases/tag/v4.0.0) 下载对应架构的一个完整镜像包、`SHA256SUMS.txt`、`docker-compose.yml` 和本指南。**无需拼接分片。**

发行仓库目前私有，GHCR 也仍为私有；发行仓库访问权不等于 GHCR 包访问权。没有 GHCR 权限时使用已获准下载的离线包。

| 宿主架构 | 完整离线包 | `docker load` 后的镜像标签 |
| --- | --- | --- |
| x86-64 / amd64 | `mdc-lite-4.0.0-docker-linux-x64.tar.gz` | `mdc-lite:4.0.0-amd64` |
| ARM64 | `mdc-lite-4.0.0-docker-linux-arm64.tar.gz` | `mdc-lite:4.0.0-arm64` |

## 全新安装

联网方式：

```sh
docker login ghcr.io
docker pull ghcr.io/nothingfall/mdc-lite:4.0.0
export MDC_IMAGE=ghcr.io/nothingfall/mdc-lite:4.0.0
```

离线方式：先用 `sha256sum 文件名`（macOS 为 `shasum -a 256 文件名`）与 `SHA256SUMS.txt` 中对应行核对；以下以 x64 为例：

```sh
docker load -i mdc-lite-4.0.0-docker-linux-x64.tar.gz
export MDC_IMAGE=mdc-lite:4.0.0-amd64
```

ARM64 使用对应文件与 `mdc-lite:4.0.0-arm64` 标签。镜像包内容沿用已验收版本，本次只调整下载名称。

将下载的 `docker-compose.yml` 放到一个独立安装目录，在该目录创建 `.env`（密码自行替换，不要分享此文件）：

```dotenv
MDC_MEDIA_DIR=/absolute/path/to/your/media
MDC_ADMIN_USER=admin
MDC_ADMIN_PASS=replace-with-your-own-strong-password
MDC_UID=1000
MDC_GID=1000
MDC_BIND=127.0.0.1
MDC_PORT=9210
TZ=Asia/Shanghai
```

`MDC_MEDIA_DIR` 必须是宿主机已存在且容器运行用户能读写的媒体目录。容器内统一为 `/media`，网页配置使用 `/media` 下的路径。按实际宿主机账号设置 UID/GID。

如需从另一台电脑访问 NAS，将 `MDC_BIND` 改为 NAS 的局域网地址，或 `0.0.0.0` 以监听全部接口。默认 `127.0.0.1` 只允许宿主机访问。

```sh
docker compose up -d
```

浏览器打开 `http://宿主机地址:9210`，使用上面的账号密码登录。空密码和旧默认密码会被拒绝。配置、数据库、日志和输出写入独立持久卷；媒体使用指定的宿主目录。

初始化后若要通过网页管理账号密码，移除 `.env` 中的 `MDC_ADMIN_USER`、`MDC_ADMIN_PASS` 并重建容器；继续提供环境变量会覆盖网页账号设置。用于持久部署时也可将 `MDC_IMAGE` 保存到 `.env`，值与上面选择的安装方式一致。

独立人物资料库为可选配置，本包不附带生产人物数据或头像缓存。

## 已有实例升级与回退

沿用原 Compose、挂载、用户权限、配置、认证和数据库路径，**不要直接用全新安装模板覆盖已有配置**。

1. 停止提交新任务，等待文件操作完成；备份配置、认证和一致的 SQLite 数据库，记录原镜像。
2. 优先用数据副本测试新镜像，确认历史、登录、路径与媒体工具。
3. 只更新镜像引用并重建容器，核对历史数据与小范围实际任务。
4. 回退恢复原镜像及必要配置，保留用户数据；不要直接以旧数据库覆盖运行后产生的新历史。

停止和移除容器时保留持久卷，不使用 `docker compose down -v`。

## 已知限制

4.0.0 使用含冒号的自定义来源 ID 时，生成的 NFO 可能含未绑定的 XML 前缀，无法被标准 XML 解析。本次交付保持原稳定镜像，未包含本地预览版中的修复。普通来源验收未触发该路径；需要该功能时请等待 Docker 修复版。

[版本与验证范围](RELEASE-STATUS.md) · [第三方声明](../notices/THIRD_PARTY_NOTICES-DOCKER.md) · [首页](../README.md)
