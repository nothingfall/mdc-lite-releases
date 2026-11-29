# 发行状态、验证门禁与已知限制

本仓库为 **mdc-lite** 的公开闭源发行仓库，仅保存面向使用者的文档、部署模板、版本变更记录与经审计的二进制编译发行产物，不包含后端源码与内部测试数据。

## 发行线说明

| 发行线 | 目标平台 | 构建与验证方式 |
| --- | --- | --- |
| **Docker 编译版** | `linux/amd64` + `linux/arm64` | 通过 GitHub Actions 多阶段 Cython 编译为 `.so` 原生扩展并 strip 调试符号；推送前对镜像每一层执行 `audit_release_image.py` 无源码残留审计，并在 `amd64` 容器内执行断网双阶段冒烟测试（含升级重启保留认证与任务历史验证）。 |
| **Linux x64 独立应用** | `linux-x86_64`（GLIBC 2.38+） | 基于同一 Cython 编译产物使用 PyInstaller 打包并内置从官方固定版本源码编译的 FFmpeg 9.0.2（附带完整构建溯源与 Debian 动态依赖版权声明），并在纯净 `ubuntu:24.04`（无 Python）断网只读容器中验证启停与音视频处理。 |
| **跨平台历史预览版 (`4.1.0-local-rc3`)** | Windows x64 / macOS arm64 / Linux x64 & arm64 | 保留历史预览包供按需试用；Windows 与 macOS 桌面包未做代码签名或公证。 |

## 闭源与隐私保护边界

1. **后端保护**：核心 Python 模块均编译为原生 `.so` 扩展；最终 Docker 镜像与独立应用包排除 `.py`、`.pyc`、`.c` 中间文件与调试符号。需要客观说明的是，编译只能大幅提高逆向与提取成本，无法在他人拥有 root 权限的宿主机上提供绝对保密；前端 HTML/CSS/JS 需由浏览器加载执行，本身可读。
2. **数据隔离**：发行产物不包含任何个人配置文件、Cookie、API Key、媒体路径清单、测试记录或用户数据库；仅内置公开的 YuNet 人脸模型（MIT）与只读版本化女优基础目录 v1（`persons.sqlite`）。

## 已知限制与兼容性说明

- **Linux 独立应用**：当前自动构建面向 `linux-x86_64`（Ubuntu 24.04 构建，要求 GLIBC 2.38+），不支持原生 Alpine/musl。ARM64 Linux、macOS 与 Windows 本地包目前最新停留在 `4.1.0-local-rc3` 预览版。
- **跨实例数据独立**：Docker 版与本地独立版互不同步数据；若在 NAS 上部署了 Docker 版，局域网设备直接浏览器访问 NAS 地址即可。
- **外部来源与网络**：影片刮削、剧照与字幕获取依赖外部网站及用户的代理/Cookie 配置，不保证所有数据源长期可用或所有番号都能匹配成功。
- **第三方许可**：所有打包的第三方库、YuNet 模型、Vue 前端与 FFmpeg 组件均遵循各自原始许可，详见 [notices/THIRD_PARTY_NOTICES-DOCKER.md](../notices/THIRD_PARTY_NOTICES-DOCKER.md) 及安装包随附的 `notices/` 目录。

[返回首页](../README.md) · [版本变更](../CHANGELOG.md)
