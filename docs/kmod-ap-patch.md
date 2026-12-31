# 树莓派 A+（RTL8188EU）无线网卡 AP 模式 · 内核补丁完整记录

> 整理日期：2026-12-31
> 适用设备：树莓派 1 Model A+（armv6l，Raspbian 12 bookworm，内核 `6.12.119+rpt-rpi-v6`）

## 0. 现有文档在哪里

| 文件 | 内容 |
| --- | --- |
| `packaging/kmod/README.md` | 操作手册：补丁说明、模块校验值、`install-kmod` 行为、打包集成、换内核重编步骤 |
| `backups/rpi-kmod/README.md` | 最初手工验证与编译过程（Pi4 交叉编译命令、当次安装/回滚记录） |
| `packaging/kmod/patch/0001-rtl8xxxu-8188eu-enable-ap.patch` | 唯一的源码补丁（2 行） |
| `packaging/kmod/build-kmod.sh` | 一键为新内核版本重编模块的脚本 |
| `packaging/kmod/install-kmod` | 设备端安装/卸载/状态检查脚本 |
| `packaging/kmod/rtl8xxxu/6.12.119+rpt-rpi-v6/` | 随包分发的补丁模块 `rtl8xxxu.ko.xz` 与同版本原版 `stock.ko.xz` |
| `README.md` 第 24 行、`public/docs/guide.md` 第 349 行 | 对用户的一行说明 |

本文把散在上面的“为什么、怎么做、怎么验证、怎么维护”汇总成一份，便于日后回看。

## 1. 问题：A+ 原装驱动开不了热点

- A+ 用的是 RTL8188EU USB 无线网卡（USB ID `0bda:8179`），系统自带 `rtl8xxxu` 驱动。
- 该驱动在这个内核版本下对 RTL8188EU 只暴露 `managed` / `monitor` 模式，**没有 `AP` 模式**，`hostapd` 无法开启热点。
- 没有 AP 模式，配网热点（`Kelin-xxxx` + 强制门户）就无从谈起，手机上也就没办法给 A+ 配网。

## 2. 解决思路：给 `rtl8xxxu` 补 2 行

`rtl8188eu_fops` 结构体没有声明支持 AP。移植 linux-wireless 2026-10-30 的补丁
“wifi: rtl8xxxu: Enable AP mode for RTL8188EU”，在
`drivers/net/wireless/realtek/rtl8xxxu/8188e.c` 的 `rtl8188eu_fops` 里加：

```c
.supports_ap = 1,
.max_macid_num = 32,
```

只改这一个文件，不动内核其它部分，也无需更换驱动。

## 3. 编译（在 Pi 4 上交叉编译，不编整个内核）

- 源码：`raspberrypi/linux`，提交 `8f5f2e15840330091c7116b2ef9454108d4bc423`（`rpi-6.12.y`，Makefile 版本 6.12.119）
- 交叉编译器：`arm-linux-gnueabihf-gcc` 12.2.0-14
- 从 A+ 取三个文件：
  - `/boot/config-6.12.119+rpt-rpi-v6` → `.config`
  - `/lib/modules/6.12.119+rpt-rpi-v6/build/Module.symvers`
  - `/lib/modules/6.12.119+rpt-rpi-v6/kernel/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.ko.xz`（原版，留作回退）

手工步骤（`build-kmod.sh` 已自动完成这些）：

```bash
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- LOCALVERSION="+rpt-rpi-v6" olddefconfig
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- LOCALVERSION="+rpt-rpi-v6" modules_prepare
cp Module.symvers <源码树根>/Module.symvers      # 必须用 A+ 的，CONFIG_MODVERSIONS=y
make ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf- LOCALVERSION="+rpt-rpi-v6" \
     M=drivers/net/wireless/realtek/rtl8xxxu modules
```

两个关键点：

1. `LOCALVERSION="+rpt-rpi-v6"` 必须带，否则 `vermagic` 的版本号对不上。
2. 符号 CRC 必须来自 A+ 的 `Module.symvers`，不能用来源码树自带的。

产物校验：

- vermagic：`6.12.119+rpt-rpi-v6 mod_unload modversions ARMv6 p2v8`
- 解压后 sha256：补丁版 `21f20b00a2ce64f6dc1ff97acdeffbfaf13ac44b237c3fb89db0c47c7e1c5002`，原版 `acf3a684a67cc8f517303d5741a03264991a9856a260bc52d03cbf202a5d99fb`

## 4. 验证（A+ 首次实测）

- 装机后 `iw list` 的模式里出现 `AP`、`AP/VLAN`，`wlan0` 仍正常连接家里的 `RealAnna`。
- 用 `hostapd` 临时起 `KelinTestAP`（WPA2，信道 6），日志出现 `wlan0: AP-ENABLED`，Pi 4 扫描能看到该 SSID（约 -48 dBm）。
- 测试结束停掉 hostapd，NetworkManager 自动恢复原 WiFi 连接。
- 当次备份与回滚：A+ 上 `/home/pi/kelin-kmod/rtl8xxxu.ko.stock.xz`；已 `apt-mark hold` 5 个内核包。
  （仅验证了“AP 广播 + 能扫到”，客户端关联 / DHCP / 配网页是后续配网服务再做并测的。）

## 5. 固化进安装包（v2.7.6 → v2.7.9）

为了不要求用户手工编译，补丁模块与安装脚本随 armhf 安装包分发：

- `packaging/kmod/`：`install-kmod`、`build-kmod.sh`、`patch/`、`rtl8xxxu/<release>/{rtl8xxxu.ko.xz,stock.ko.xz}`
- `packaging/build.sh`：只在 **armhf** 包放入 `/opt/kelin-remote/kmod/`，arm64 包不含
- `postinst` 安装时调用 `install-kmod install`（失败只告警，不阻断服务）；`prerm remove` 调用 `remove`

`install-kmod` 的行为：

- **只当** `uname -r` 等于 `rtl8xxxu/<release>` 目录名时才装；其它内核（如 Pi 4）原样跳过，返回 0。
- 按**解压后模块内容的 sha256** 判断是否已装（同一内容不同压缩参数不算不同版本），支持原模块是 `.ko.xz` 或未压缩 `.ko`。
- 安装前把原模块备份到 `/var/lib/kelin-remote/kmod/<release>/`，再覆盖
  `/lib/modules/<release>/kernel/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.ko.xz`，执行 `depmod -a`。
- **不卸载正在用的无线模块**，所以安装过程中网络不断，重启后生效。
- 成功后 `apt-mark hold` 锁定内核相关包，防止 apt 升级内核后模块 vermagic 不匹配而失效；
  在 dpkg 锁占用期间 `apt-mark` 会失败，则写 `/var/lib/kelin-remote/kmod/hold-pending.sh`，
  由 `systemd-run --on-active=3` 定时单元在 dpkg 退出后补做；实际锁定的包记录在 `/var/lib/kelin-remote/kmod/held.list`
  （5 个：`linux-image-rpi-v6`、`linux-headers-rpi-v6`、`linux-image-6.12.119+rpt-rpi-v6`、`linux-headers-6.12.119+rpt-rpi-v6`、`linux-headers-6.12.119+rpt-common-rpi`）。
- `prerm remove` 时恢复原模块、`depmod`、解除上述 hold。
- 可手工执行：`/opt/kelin-remote/kmod/install-kmod status|install|remove`。

2.7.6 → 2.7.9 之间修掉的三个问题：

1. 压缩参数不同导致按文件字节数判断误判 → 改为按解压后内容 sha256 判重。
2. postinst 运行在 dpkg 锁内，`apt-mark hold` 失败 → 改为 `hold-pending.sh` 延迟补做。
3. 延迟单元里 `systemd-run` 参数转义问题。

验证：A+ 从 2.6.0 升到 2.7.9 成功；模拟全新设备（先恢复原版模块，再 `dpkg -i` 重装）→ 自动装补丁、备份原版、5 个内核包 hold（约 9–30 秒完成），重启后 `iw list` 有 `AP`/`AP-VLAN`、`wlan0` 仍连 `RealAnna`、服务正常。Pi 4 网页一键升级正常，且 arm64 包不含 kmod。

## 6. 维护：何时需要重编

随包模块只匹配 `6.12.119+rpt-rpi-v6` 一个内核版本。如果以后系统升级或换新镜像带来**不同的内核**（如 `6.12.121+rpt-rpi-v6`）：

1. 在目标设备取三个文件：
   - `/boot/config-<release>`
   - `/lib/modules/<release>/build/Module.symvers`
   - `/lib/modules/<release>/kernel/drivers/net/wireless/realtek/rtl8xxxu/rtl8xxxu.ko.xz`
2. 在 Pi 4（需装 `gcc-arm-linux-gnueabihf bison flex bc libssl-dev libelf-dev xz-utils`）运行：

   ```bash
   packaging/kmod/build-kmod.sh \
     --release 6.12.121+rpt-rpi-v6 \
     --commit <raspberrypi/linux rpi-6.12.y 上对应该内核版本的提交> \
     --config /tmp/config-6.12.121+rpt-rpi-v6 \
     --symvers /tmp/Module.symvers \
     --stock /tmp/rtl8xxxu.ko.xz
   ```

   `--commit` 取法：在 raspberrypi/linux `rpi-6.12.y` 上找 `Makefile` 的 `SUBLEVEL` 等于目标版本的提交。
3. 新产物放进 `packaging/kmod/rtl8xxxu/<release>/`，提交并发版。旧内核目录可保留，多目录共存，安装时按 `uname -r` 选择。

其它注意：

- 内核包已被 `apt-mark hold`，正常 `apt upgrade` 不会悄悄换内核；要换内核须先 `sudo apt-mark unhold` 对应包，再按上面步骤重编。
- 刷 SD 卡：先装/升级到 `kelin-remote` armhf 包并重启一次，再确认 `install-kmod status` 显示已安装补丁模块、`iw list` 里有 `AP`。
- 如果刷的是更旧内核的镜像，需先 `sudo apt full-upgrade` 到 6.12.119 再装 deb。
- 检查命令：`/opt/kelin-remote/kmod/install-kmod status`、`iw list | grep -A8 "Supported interface modes"`、`cat /var/lib/kelin-remote/kmod/held.list`。

## 7. 时间线速览

- 2026-12-31 上午：定位 A+ 无 AP 模式 → 确认 2 行补丁 → Pi 4 交叉编译出模块 → A+ 装机验证（`iw list` 有 AP，hostapd 起热点成功，Pi 4 扫到 SSID）。
- 随后：写入 `packaging/kmod/`，postinst/prerm 集成，发布 v2.7.6–2.7.9（边测边修 3 个打包问题）。
- 之后：基于 AP 能力完成配网热点 + 强制门户（`kelin-provision`），v2.8.2–v2.8.4 加固开机自动配网，并完成真机端到端验证。
