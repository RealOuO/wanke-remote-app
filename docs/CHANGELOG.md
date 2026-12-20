# 更新日志

## v2.1.0 (2026-12-20) · 首个公开 `.deb`

- **发布 Deb 安装包** `wanke-remote_2.1.0-1_armhf.deb`：内置 `sendiq` 发射器与运行所需数据，装完即用，无需 RTL-SDR、无需单独安装 rpitx。
- **支持 Python 3.7–3.15**：安装包按版本携带预编译运行组件，覆盖 Raspberry Pi OS buster / bullseye / bookworm / trixie 与常见 Ubuntu 版本。
- **不再写死路径 / 用户名**：统一安装到 `/opt/wanke-remote`，数据在 `/var/lib/wanke-remote`，由专用系统用户 `wanke` 运行 `wanke-remote.service`；任意用户名的树莓派均可直接安装。
- **安全边界更清晰**：仅授予 `wanke` 运行 `/opt/wanke-remote/bin/sendiq` 的免密 sudo；`switches.json` 权限为 `wanke:wanke 0640`。
- **升级不丢配置**：重装 / 升级保留 `/var/lib/wanke-remote/switches.json`；`apt remove` 保留数据，`apt purge` 才彻底清理。
- **界面同步更新**：侧边栏导航（窄屏抽屉）、隐藏滚动条、内置「接入指南」改为 Deb 安装说明。
- **已知限制**：部分拨码组合及「记忆码」等扩展功能尚无实测验证，当前版本对这类配置会给出提示，请保持默认设置。
