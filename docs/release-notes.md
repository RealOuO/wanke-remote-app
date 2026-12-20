## 万科里享家 无线开关发射台 v2.1.0

首个公开的 Debian 安装包版本：一块树莓派 + 一根 868MHz 天线，装完即用。

### 安装

```bash
sudo apt update
sudo apt install ./wanke-remote_2.1.0-1_armhf.deb
```

装好后在浏览器打开 `http://<树莓派IP>:8080/`。

### 本版要点

- **一个包搞定**：内置发射器 `sendiq` 与运行所需数据，**不需要 RTL-SDR、不需要单独装 rpitx**，也不需要先录制遥控信号。
- **任意用户名可用**：程序在 `/opt/wanke-remote`，开关库在 `/var/lib/wanke-remote/switches.json`，专用系统用户 `wanke` 运行服务，不依赖 `pi` 用户或 `/home/pi` 目录。
- **兼容面广**：内置 Python 3.7 / 3.8 / 3.9 / 3.10 / 3.11 / 3.12 / 3.13 / 3.14 / 3.15 运行组件；支持 Raspberry Pi OS（buster / bullseye / bookworm / trixie）及 64 位 Raspberry Pi OS（armhf 兼容）。
- **依赖自动安装**：`apt` 会自动装好 `python3-flask`、`python3-numpy`。
- **升级方便**：直接安装新版 `.deb` 覆盖即可，已有开关库不会被覆盖。
- **服务托管**：开机自启服务 `wanke-remote.service`，监听 8080 端口。

### 注意事项

- 天线接 **GPIO4（物理引脚 7）**，可用约 8.6cm 导线。
- 部分尚未验证的拨码组合与「记忆码」一键全关功能暂未支持，页面会给出提示，请保持默认设置。
- 首次安装自带 10 组样例开关库（含「洗手台灯」），可在网页中修改或删除。
- 安装包为 `armhf`（32 位 ARM）；Pi 5 未验证，推荐 Pi 3 / Pi 4。

### 文件

- `wanke-remote_2.1.0-1_armhf.deb` — 安装包
- `SHA256SUMS` — 校验值

详细说明见仓库 [README](https://github.com/RealOuO/wanke-remote-app#readme) 与 [使用说明](https://github.com/RealOuO/wanke-remote-app/blob/main/docs/guide.md)。遇到问题请到 [Issues](https://github.com/RealOuO/wanke-remote-app/issues) 反馈。
