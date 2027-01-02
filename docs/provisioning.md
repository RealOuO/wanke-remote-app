# 可邻（Kelin）开关 无线开关发射台 · WiFi 配网方案

> 整理：2026-12-31 · 更新：2027-01-02（v3.1.4 断网自愈）· 对应版本：**v3.1.4**（armhf / arm64）
> 本文是线上版本的最终方案说明（取代早期设计稿 `WiFi配网方案-树莓派热点配网设计.md`）。

## 1. 目标与结论

**目标**：设备开箱、送人、换路由器 / 改密码后都不用上门——连不上 WiFi 就自己开热点，对方手机连热点、在配网页里选家里的 WiFi、输密码，设备就连回去。

**三条主路径**
1. **没有已存 WiFi**（新设备 / 首次开机）：等无线网卡就绪后直接开配网热点（Pi4 约 2 秒；A+ 网卡出现慢，约 20–60 秒）。
2. **有已存 WiFi 但连不上**（换了路由器、改了密码、不在覆盖范围）：先等 40 秒宽限期（NetworkManager 仍在连接时最多再延 30 秒，共 70 秒）；v3.1.4 起随后走恢复阶梯——重连 → 开关射频 → 重载无线驱动 → 仍不行才开配网热点（见 §4.1）。
3. **热点 600 秒无人配网**：自动尝试切回原 WiFi；切回成功恢复正常，失败则重新开热点，循环往复，不会死锁。

**怎么做的**：配网守护、门户页、状态机全部自研（约 1600 行），只借用现成基础设施——NetworkManager 的 AP + shared 模式、dnsmasq、systemd，以及 A+ 专用 RTL8188EU 内核 AP 补丁。没有用现成配网方案（如 `wifi-connect`、RaspAP 等）。

**验证结论**：Pi4 与 A+ 两台真机都完成了「删配置 → 自动开热点 → 门户配网 → 连回网络」「已存 WiFi 连不上 → 自动开热点 → 配网恢复」，以及用户用真手机走完一次完整配网（含第一次超时、第二次成功）。

---

## 2. 组件与文件位置

| 组件 | 路径（设备上） | 说明 |
| --- | --- | --- |
| 配网守护进程 | `/opt/kelin-provision/kelin_provision.py` | 以 root 运行：状态机、nmcli 调用、HTTP 门户、控制 socket、状态文件、看门狗心跳 |
| 配网页 | `/opt/kelin-provision/portal.html` | 单文件前端：扫描列表、手动输入、密码、连接中/失败提示、轮询 `/api/status` |
| 命令行 | `/usr/local/sbin/kelin-provision` | `enter-ap` / `exit-ap` / `status`，输出一行 JSON，给 root 与设置页调用 |
| 服务单元 | `/usr/lib/systemd/system/kelin-provision.service` | `Restart=always`、`RestartSec=5`、`WatchdogSec=180`、`NotifyAccess=main`、`WantedBy=multi-user.target` |
| 配置文件 | `/etc/kelin-provision.conf` | conffile；热点名前缀、密码、信道、超时等（见 §5） |
| 门户 DNS 配置 | `/etc/NetworkManager/dnsmasq-shared.d/kelin-portal.conf` | `address=/#/192.168.4.1` + `dhcp-option=114,"http://192.168.4.1/"` |
| NM 重启策略 | `/etc/systemd/system/NetworkManager.service.d/10-kelin-restart.conf` | drop-in：`Restart=always`（v2.8.7） |
| 内核补丁 | `/opt/kelin-remote/kmod/`（仅 armhf 包） | A+ 的 RTL8188EU 增加 AP 支持；postinst 里由 `install-kmod` 按内核版本安装/校验并锁定内核 |
| 运行状态 | `/var/lib/kelin-provision/state.json` | 供主程序 `kelin-remote` 的 `/api/network` 与设置页读取 |
| 控制 socket | `/run/kelin-provision/ctl.sock` | CLI 与守护进程通信 |

**依赖**：NetworkManager（`nmcli` 1.42）、`dnsmasq-base`、Python 3（≥3.7）、systemd（≥252）；A+ 另需内置的 RTL8188EU AP 补丁模块。

---

## 3. 流程图

```mermaid
flowchart TD
  A["没有网络<br/>开机 / 运行中掉线"] --> B{"有可自动连接的已存 WiFi？"}
  B -- "无" --> D["开配网热点 Kelin-XXXX<br/>门户 http://192.168.4.1 · 密码 kelin1234<br/>WPA2 · 2.4G 信道 6 · 600 秒后尝试切回"]
  B -- "有" --> W["等待 40 秒<br/>NM 仍在连最多再延 30 秒"]
  W -- "连上" --> T["正常联网 normal<br/>关闭热点与门户<br/>只留新 WiFi 自动连接"]
  W -- "仍连不上" --> D
  D --> E["手机连热点 → 门户选 WiFi 输密码<br/>POST /api/connect"]
  E --> F{"连接成功？<br/>45 秒内"}
  F -- "是" --> T
  F -- "否" --> G["回到热点 · 门户提示失败原因<br/>密码错 / 找不到 / 超时 / 没拿到 IP"]
  G -- "重新提交" --> E
  D -. "600 秒无人配网，切回原 WiFi 成功" .-> T
```

> 图示同步保存在工作区：`可邻Kelin-WiFi配网流程图.svg`（独立文件，可单独打开/嵌入），以及对话中的流程图画布。

### 3.1 状态机（三态）

| 状态 | 含义 | 轮询频率 | 主要动作 |
| --- | --- | --- | --- |
| `normal` | 有网络（WiFi 或网线），或正常等待已存 WiFi / 断网恢复中 | 每 15 秒（宽限期内精确到到期时刻） | 检测无网络（`connected` 时再 ping 网关）→ 总开关检查 → 宽限 → 恢复阶梯（重连/射频/重载驱动/热点） |
| `ap` | 配网热点 + 门户运行中 | 每 4 秒 | 确认热点还在（不在则 8 秒后重开）、检测有线网络、判断 600 秒超时 |
| `connecting` | 门户已提交、后台正在连 WiFi | tick 直接返回（由工作线程负责） | 成功 → `normal`；失败 → 清理后回 `ap` 并记错误原因 |

---

## 4. 关键流程细节

### 4.1 无网络判定

- `_network_ok()`：解析 `nmcli -t -f DEVICE,TYPE,STATE device status`，只要有任一非 `loopback` / `wifi-p2p` 设备状态为 `connected`（或以 `connected ` 开头）就算有网络。
- **链路活性探测（v3.1.4）**：WiFi 显示 `connected` 时，再从 `/proc/net/route` 取 `wlan0` 的默认网关并 `ping -n -c 1 -W 2 -I wlan0 <网关>`。连续 2 次失败才判为断网（结果缓存 10 秒），抓「NM 显示已连上但实际不通」的假死；无默认路由 / 没有 ping 命令时不误报。
- **不测能否访问外网**；有网线（如 Pi4 的 `eth0`）也算有网络，不开热点；AP 模式下检测到有线网络会退出热点 / 尝试切回原 WiFi。
- 有可自动连接的已存 WiFi（`kelin-wifi` 优先，其次其它 `autoconnect=yes` 的 WiFi）：
  - 无网络时记 `grace_until = now + BOOT_WAIT(40 秒)`；
  - 到期时若 `wlan0` 仍为 `connecting*`，每次再延 10 秒、最多 3 次（合计最多 70 秒）；
  - 超时仍无网络 → v3.1.4 起进入**恢复阶梯**（每 15 秒一步，见下），全部失败才进入配网热点，`prev_conn` 记下原连接用于超时切回。
- **恢复阶梯（v3.1.4，`_recover_step_locked`）**：① `nmcli -w 20 connection up <prev_conn>` 主动重连 → ② `nmcli radio wifi off` 再 `on` 重启射频 → ③ 重载无线驱动（`modprobe -r <驱动>` → 等 1 秒 → `modprobe <驱动>`，A+ 为 `rtl8xxxu`）后留 20 秒给 NM 自动重连 → ④ 仍没网才 `_enter_ap_locked()` 开热点。任一步网络恢复（`_network_ok()` 为真）立刻重置回 `normal`。
- **网卡消失 / 未就绪（v3.1.4，`_heal_wlan_missing_locked`）**：`wlan0` 不在 NetworkManager 设备列表或 `unavailable` 时不再无限重计宽限（旧版会永远等下去、热点也不开）；开机 2 分钟内（`/proc/uptime`）视为驱动加载期不动它，之后每 45 秒重载一次驱动，90 秒仍没有网卡再重启 NetworkManager（冷却 120 秒）。
- 没有任何可自动连接的已存 WiFi → 直接进入配网热点（`prev_conn` 为空，因此不会超时切回）。
- 查询 `nmcli connection show` 失败返回 `None`（**不能**把“查不到”当成“没有已存 WiFi”），下一轮重试。

### 4.2 热点（AP）

- **名称**：`AP_SSID_PREFIX`（默认 `Kelin-`）+ 无线网卡 MAC 后 4 位大写十六进制：
  - A+（USB 网卡 `28:f3:66:37:93:49`）→ `Kelin-9349`
  - Pi4（板载 `d8:3a:dd:4c:20:17`）→ `Kelin-2017`
  - 读不到 MAC 时回退为主机名 SHA-1 前 4 位；仅换网卡或 MAC 随机化时才会变。
- **每次开热点前才刷新热点名**（`_refresh_ap_ssid()`）；A+ 开机约 60 秒后 `wlan0` 才出现，网卡未就绪时先不建热点，每 8 秒重试，避免用主机名哈希开成 `Kelin-B02E`。
- **NM 连接参数**（`kelin-ap`，`autoconnect=no`）：`802-11-wireless.mode=ap`、`band=bg`、`channel=6`、`key-mgmt=wpa-psk`、`psk=AP_PASS`（默认 `kelin1234`）、`ipv4.method=shared`、`ipv4.addresses=192.168.4.1/24`、`ipv6.method=disabled`。
- 已有 `kelin-ap` 配置时直接 `nmcli connection up`（A+ 上省 6–10 秒）；失败再删除重建、再 up。
- 热点起来后启动门户 HTTP（`:80`）；记录 `ap_since` 作为 600 秒窗口起点；AP 状态下每 4 秒确认热点仍在。
- **热点起不来时的自愈（v3.1.4）**：连续 3 次启动失败 → 重载无线驱动；连续 6 次 → 重启 NetworkManager（冷却 120 秒）；`REBOOT_AFTER` 秒（默认 0=关闭）仍起不来 → `systemctl reboot --no-block` 重启设备。
- **已连回原 WiFi 自动退出热点（v3.1.4）**：AP 状态下若当前连接变成 `kelin-wifi` 且网络探测通过，直接切回 `normal` 并停门户，不再强拉热点把刚恢复的网络踢掉。
- 配网成功新建的 `kelin-wifi` 关闭网卡省电（`802-11-wireless.powersave=2`），减少 A+ 空闲时因省电掉线。
- 重开热点时尽量保留 `dnsmasq` 通配配置（由 NetworkManager shared 模式读取 `/etc/NetworkManager/dnsmasq-shared.d/`）。

### 4.3 强制门户

- 守护进程内的 Python `ThreadingHTTPServer`（仅热点期间监听 `192.168.4.1:80`）；离开热点即关闭。
- 路径：
  - `GET /` → `portal.html`
  - `GET /api/status` → 状态（state、ap_ssid、error、error_code、tried_ssid、ap_since、timeout、now）
  - `GET /api/scan` → 2.4G/5G 扫描列表（同 SSID 优先 2.4G；热点期间也能扫，失败用缓存）
  - `POST /api/connect`（JSON）→ 提交配网
  - `/favicon.ico` → 204
  - **其它任意路径 → 302 到 `http://192.168.4.1/`**（覆盖 Android `/generate_204`、iOS `/hotspot-detect.html`、Windows `/connecttest.txt` 等探测路径）
- `dnsmasq-kelin-portal.conf`：`address=/#/192.168.4.1`（全部域名解析到网关）+ `dhcp-option=114,"http://192.168.4.1/"`（Android 强制门户提示）。
- 手机连热点后一般自动弹门户；不弹就浏览器打开 `http://192.168.4.1`。

### 4.4 门户提交与连接（`connecting`）

1. `POST /api/connect`：校验 `Content-Type: application/json`；SSID 1–32 字节；密码为空（开放网络）或 8–63 位 / 64 位十六进制；`state != ap` 或正在 `connecting` 时返回 409。
2. 置 `state=connecting`，起后台线程 `_connect_worker`：
   - 删除旧 `kelin-wifi`；
   - `nmcli connection add type wifi con-name kelin-wifi autoconnect yes 802-11-wireless.ssid <SSID> ipv4.method auto ipv6.method disabled`（有密码加 `wifi-sec.key-mgmt wpa-psk` + `wifi-sec.psk`；隐藏网络加 `hidden yes`）；
   - `nmcli -w CONNECT_WAIT(45) connection up kelin-wifi`（进程超时 60 秒）。
3. **成功**：把其它 WiFi 配置全部设为 `autoconnect=no` → `state=normal`，清空错误，停掉门户（NM 切到 `kelin-wifi` 后热点随之结束），保存状态。日志：`已连上 WiFi: 'SSID'`。
4. **失败**：删除 `kelin-wifi`，错误写入状态（`error` / `error_code` / `tried_ssid`），重新开热点，门户提示原因；用户可继续重试。
5. **异常兜底**：工作线程里任何未预期异常都回到热点并置 `error_code=internal`，保证不失去入口。
6. 门户每几秒轮询 `/api/status`：`connecting` 期间显示“正在连接”；失败后显示原因；手机发现自己从热点断开即说明已连回路由器（可换回自家 WiFi 打开主页面）。

**失败原因分类（`classify_connect_error`）**

| error_code | 门户文案 | 触发条件（nmcli 输出关键字） |
| --- | --- | --- |
| `auth` | 密码错误，或该 WiFi 需要网页认证 | secrets / password / 4-way handshake / psk required |
| `notfound` | 找不到这个 WiFi，请确认名称并靠近路由器后重试 | no network with ssid / ssid + not found |
| `dhcp` | 已连上路由器，但没拿到 IP 地址（请检查路由器 DHCP） | ip configuration / dhcp + timeout/failed |
| `timeout` | 连接超时，可能是信号弱或密码不对 | timed out / timeout / nmcli 超时(rc=124) |
| `perm` | 没有修改网络设置的权限（请检查 NetworkManager） | not authorized / insufficient privileges |
| `unknown` | 连接失败：（nmcli 最后一行截断） | 其它 |
| `save_failed` / `internal` / `ap_failed` | 对应提示 | 保存配置失败 / 内部异常 / 热点启动失败 |

### 4.5 超时切回与手动入口

- AP 状态下若 `prev_conn` 非空且 `now - ap_since >= AP_TIMEOUT`（默认 600 秒）且无人完成配网 → `_restore_prev_locked()`：`nmcli -w 30 connection up <prev_conn>`。
  - 成功 → `normal`（热点、门户自动结束）；
  - 失败 → 重新开热点，状态带 `error=自动切回原 WiFi 失败，已重新开启热点`、`error_code=restore_failed`。
- 首次使用（没有 `prev_conn`）不会超时，一直等配网。
- **手动入口**：
  - 网页 设置 → 网络 →「切换 WiFi」→ 调用 `kelin-provision enter-ap`；
  - 命令行：`sudo kelin-provision enter-ap` / `exit-ap` / `status`；
  - `enter-ap` 会先记下当前连接（`prev_conn`）、趁客户端模式扫一次缓存网络，然后开热点；`exit-ap` 尝试切回原 WiFi。

---

## 5. 配置项（`/etc/kelin-provision.conf`）

| 键 | 默认值 | 说明 |
| --- | --- | --- |
| `AP_SSID_PREFIX` | `Kelin-` | 热点名前缀，实际热点名 = 前缀 + 网卡 MAC 后 4 位（大写十六进制） |
| `AP_PASS` | `kelin1234` | 热点 WPA2 密码（8–63 位）；**公开默认值，送人前建议改** |
| `AP_CHANNEL` | `6` | 2.4G 信道（1 / 6 / 11 互不干扰） |
| `AP_TIMEOUT` | `600` | 有原连接时，进入热点后多久无人配网自动切回（秒） |
| `BOOT_WAIT` | `40` | 有已存 WiFi 时开机等待连接的最长秒数（NM 仍在连时最多 +30） |
| `CONNECT_WAIT` | `45` | 提交配网时 `nmcli connection up` 最长等待秒数 |
| `PORTAL_HOST` | `192.168.4.1` | 热点网关 / 配网页地址 |
| `PORTAL_PORT` | `80` | 配网页端口 |
| `WIFI_IFACE` | （空） | 无线网卡名；留空自动探测第一个 WiFi 网卡 |
| `REBOOT_AFTER` | `0` | 热点连续启动失败超过多少秒后自动重启设备（0=不重启）；v3.1.4 |

改了任何配置都要 `sudo systemctl restart kelin-provision` 生效。例如改热点密码：

```bash
sudo sed -i 's/^#*AP_PASS=.*/AP_PASS=MyHome1234/' /etc/kelin-provision.conf
sudo systemctl restart kelin-provision
```

---

## 6. 可靠性兜底（v2.8.2 → v2.8.7）

| 版本 | 问题 / 场景 | 处理 |
| --- | --- | --- |
| v2.8.2 | 开机自动配网偶发不进热点 | `_pick_autoconnect_wifi` 查询失败返回 `None` 不误判；NM 仍在 `connecting` 时宽限每次 +10 秒（最多 3 次）；`_wait_wifi_iface` / `next_ap_try` 等网卡就绪 |
| v2.8.3 | 一键升级 `dpkg` 参数错误（`-o Dpkg::Options::=` 是 apt 写法） | `kelin-update` 改为 `dpkg -i --force-confdef --force-confold`（升级通道） |
| v2.8.4 | A+ 开机网卡晚出现，热点名变成 `Kelin-B02E` | 改为开热点前才按网卡 MAC 刷新热点名；网卡未就绪每 8 秒重试 |
| v2.8.6 | `nmcli radio wifi off` 后（持久化、重启不恢复）既没网也没热点 | `_ensure_radio_on()`：启动时、无网络 tick、开热点前检查 `nmcli radio wifi`，`disabled` → `rfkill unblock wifi` + `nmcli radio wifi on` |
| v2.8.7 ① | NetworkManager 卡死 / 被手动 stop（`Restart=on-failure` 不拉起） | 守护每 15 秒探测 `nmcli -t -f RUNNING general status`；连续 45 秒无响应 → `systemctl restart --no-block NetworkManager`，两次重启至少间隔 120 秒 |
| v2.8.7 ② | NM 以退出码 0 退出时 `on-failure` 不重启 | 随包安装 drop-in `/etc/systemd/system/NetworkManager.service.d/10-kelin-restart.conf`：`Restart=always`（只影响下次退出，不打断当前网络） |
| v3.1.4 ① | WiFi 断了之后既不连回、也搜不到配网热点（网卡/固件假死，或 NM 显示 connected 但实际不通） | 链路活性探测（ping 网关，连续 2 次失败才判死）；宽限后恢复阶梯：重连 → 开关射频 → 重载驱动 → 热点；网卡消失不再无限重计宽限（周期重载驱动 / 重启 NM）；热点连续失败 3 次重载驱动、6 次重启 NM（可选 `REBOOT_AFTER` 自动重启）；AP 下已连回 `kelin-wifi` 自动退回 normal |
| v3.1.4 ② | A+ 空闲时偶发掉线 | 新建 `kelin-wifi` 关闭 `802-11-wireless.powersave`（=2） |
| v2.8.7 ③ | 配网守护自己假死（活着但不干活） | `WatchdogSec=180` + `NotifyAccess=main`；主循环每 0.5 秒向 systemd 发 `WATCHDOG=1` 心跳（`_sd_notify`），假死超过 180 秒被杀掉并由 `Restart=always` 拉起；180 秒覆盖单次最长 `nmcli` 阻塞（开热点失败重建约 2 分钟） |

此外服务本身自 v2.8.0 起就有：开机自启（`WantedBy=multi-user.target`）、`Restart=always` + `RestartSec=5`、主循环 `try/except` 不崩、状态持久化到 `state.json`（守护重启后能识别热点仍在运行并恢复配网状态）。

---

## 7. 真机实测记录（2026-12-31）

### 7.1 真机场景

| 时间 | 设备 / 版本 | 场景 | 关键结果 |
| --- | --- | --- | --- |
| 11:21–11:23 | A+ v2.8.4 | 真实重启，无已存 WiFi（新设备） | boot 11:21:56 → 服务 11:22:14 → 热点 `Kelin-9349` + 门户 11:23:10（约 1 分钟，网卡出现慢）；两次重启验证 |
| 12:21 | A+ v2.8.5 | 删配置端到端 | 12:21:05 删 `preconfigured` → 12:21:27 热点 `Kelin-9349`（约 20 秒）；`/generate_204` 302、首页 200；扫到 23 个网络含 `RealAnna`（3 秒）；错密码 21 秒回热点 `error_code=auth`；正确密码 10 秒连上 `kelin-wifi`，IP 恢复 `192.168.31.215` |
| 12:44–12:45 | A+ v2.8.5 | 已存 WiFi 连不上（改错密码并 down） | 12:44:34 断开 → 12:44:40 发现无网络（40 秒宽限） → 12:45:21 进热点（约 46 秒） → 12:45:25 热点+门户就绪 → 提交正确密码 → 8 秒后连回，IP 恢复 |
| 13:04 | Pi4 v2.8.5 | 删配置端到端 | 13:04:14 删配置 → 13:04:16 热点 `Kelin-2017`（2 秒）；扫到 7 个网络；错密码 28 秒回热点 `auth`；正确密码 12 秒连上，IP 恢复 `192.168.31.59` |
| 13:05–13:06 | Pi4 v2.8.5 | 已存 WiFi 连不上 | 13:05:24 断开 → 13:06:09 热点（43 秒） → 提交正确密码 → 4 秒连回 |
| 15:57 | A+ v2.8.6 | 插 USB 存储设备导致 USB 总线复位、`wlan0` 短暂消失 | 15:57:04 开热点失败（`device lo not available ...`），15:57:23 自动恢复热点（19 秒），非代码问题 |
| 16:02–16:07 | A+ v2.8.6 | 手机连热点打开门户但**未提交** | 16:03:04 扫网；无 `POST /api/connect`；16:07:24 热点 600 秒超时 → 16:07:31 成功切回 `kelin-wifi` |
| 16:15–16:19 | A+ v2.8.6 | 用户真手机实测：改错已存 WiFi 密码触发 + 门户配网 | 16:15 改错 psk 并 down → 约 52 秒热点 `Kelin-9349`；16:15:56 首次提交 → 45 秒超时（提示“连接超时，可能是信号弱或密码不对”）→ 回热点；16:18:59 第二次提交正确密码 → 16:19:06 已连上 `RealAnna`（7 秒），IP 恢复，热点关闭 |
| 16:53–16:57 | 两台 v2.8.7 | 升级后核对 | 两台 `VERSION=2.8.7`；`WatchdogUSec=3min`、`NotifyAccess=main`；NM `Restart=always` + drop-in 文件在位；`nmcli … general status` = running；服务 active、`NRestarts=0`（Pi4 启动已超 3 分钟未被看门狗杀，说明心跳正常） |

> 测试期间临时脚本与含密码备份均已删除；`kelin-wifi` 的原密码已由用户手机配网重新写回正确值。

### 7.2 模拟测试

- `/tmp/wp_test/`（fake nmcli 状态机测试，覆盖：新设备直接进热点、无网络宽限超时、门户提交成功/失败、重复提交 409、密码校验、热点保持、超时切回原 WiFi、WiFi 总开关被关自动打开（T4a/T4b）等）：**ALL TESTS PASSED**。
- `/tmp/test_nm_health.py`（v2.8.7 新增）：NM 无响应 60 秒后重启一次 → 冷却期内不重复重启 → 恢复清零 → 再次挂掉且冷却结束后可再重启：**通过**。
- 页面检查：portal 桌面 / 手机宽（390 / 320）无横向溢出、强制门户 302、`/api/status` 轮询正常（mock 门户 + Playwright）。

---

## 8. 已知边界与盲区

1. **v3.1.4 起探测到默认网关是否可达（只到路由器），不检测外网**：手机热点能关联、路由器也在，但路由器上不了外网时，设备仍认为网络正常，不开配网热点。
2. **有线网络优先**：网线插着（如 Pi4 的 `eth0` connected）时不开热点；AP 状态下检测到有线会退出热点或切回原 WiFi。
3. **A+ 仅 2.4GHz**（RTL8188EU）：对方路由器只开 5G 或关掉 2.4G 时，门户里扫不到 / 连不上，需要改路由器。
4. **A+ 首次开热点约 20–60 秒**（USB 网卡出现慢、单核 nmcli 慢）；Pi4 约 2 秒。
5. **特殊网络**：需要网页认证 / 企业认证、AP 隔离、MAC 过滤的 WiFi 可能配网失败（失败后回热点并显示原因）。
6. **默认热点密码公开**（`kelin1234`）：送人前建议改 `AP_PASS` 并告知对方，同时附一页手机版说明。
7. **USB 网卡物理问题**（松动、总线复位）期间热点会短暂消失，恢复后自动重建。
8. **v2.8.7 的 NM 兜底没在真机上“杀 NetworkManager”实测**（会真实断网）：由单元测试 + 模拟测试验证；NM 自身仍需 `systemctl enable NetworkManager`（系统默认已启用）。
9. 热点开 10 分钟无人提交会切回原 WiFi（有原连接时）；若原 WiFi 也连不上，会再开热点循环。

---

## 9. 文件索引

**源码仓库内**
- `packaging/provision/kelin_provision.py` — 配网守护（状态机、门户、nmcli、自愈、看门狗心跳）
- `packaging/provision/portal.html` — 配网页
- `packaging/provision/kelin-provision` — CLI 包装
- `packaging/provision/kelin-provision.service` — systemd 单元（看门狗）
- `packaging/provision/kelin-provision.conf` — 配置默认值与注释
- `packaging/provision/dnsmasq-kelin-portal.conf` — 强制门户 DNS 配置
- `packaging/debian/networkmanager-restart.conf` — NM `Restart=always` drop-in
- `packaging/debian/postinst` / `prerm` / `postrm` — 安装/卸载钩子（启用服务、kmod、清理）
- `packaging/build.sh` — 打包（含 drop-in 安装）
- `packaging/kmod/` — A+ RTL8188EU AP 补丁（`patch/`、`build-kmod.sh`、`install-kmod`、`README.md`）
- `public/docs/CHANGELOG.md`、`public/docs/release-notes.md`、`public/docs/guide.md` §5.5 — 文档/更新日志
- 发布：公开仓库 `RealOuO/wanke-remote-app`（Release v2.8.7：`kelin-remote_2.8.7-1_armhf.deb` / `_arm64.deb`）

**工作区**
- `树莓派A+-RTL8188EU-AP模式内核补丁记录.md` / `树莓派A+-RTL8188EU-AP模式内核补丁介绍.html`（浅色 / 深色）— AP 内核补丁文档
- `无线开关发射台-完整使用说明.html/.pdf`、`无线开关发射台-手机版说明.html`、`wechat-article/wifi-setup/` — 用户侧说明（含配网图示）
- `可邻Kelin-WiFi配网方案-v2.8.7.md` — 本文（含流程图）
- `可邻Kelin-WiFi配网流程图.svg` — 独立流程图文件

---

## 附录 · 常用排查命令

```bash
# 配网守护状态（JSON）
sudo kelin-provision status

# 守护日志（最近 100 行；关键日志：热点已开启 / 提交配网 / 已连上 WiFi / 等待超时 / 切回原 WiFi 失败）
journalctl -u kelin-provision -n 100 --no-pager -o cat

# 持久化日志与体积上限（v3.1.4 起两台设备已写入 /etc/systemd/journald.conf.d/99-kelin-persistent.conf）
# Storage=persistent / SystemMaxUse=200M / SystemKeepFree=1G / RuntimeMaxUse=64M / MaxRetentionSec=30day
journalctl --disk-usage
journalctl --vacuum-size=200M

# 当前 WiFi 连接
nmcli -t -f DEVICE,STATE,CONNECTION device | grep wlan0
nmcli -t -f NAME,TYPE,AUTOCONNECT,ACTIVE connection show

# 服务与看门狗
systemctl is-enabled kelin-provision; systemctl is-active kelin-provision
systemctl show kelin-provision -p WatchdogUSec -p NotifyAccess -p NRestarts
systemctl show NetworkManager -p Restart

# 手动进入 / 退出配网热点
sudo kelin-provision enter-ap
sudo kelin-provision exit-ap

# 主程序网络信息（看到 wifi.ssid / wifi.ip / provision.state）
curl -s http://127.0.0.1:8080/api/network
```

**日志速查（`/var/log` 方向：`journalctl -u kelin-provision`）**

| 日志 | 含义 |
| --- | --- |
| `没有可用网络，也没有已存 WiFi，直接进入配网热点` | 新设备 / 无已存配置，直接开热点 |
| `没有网络，等待已存 WiFi 连接（最多 40 秒）` | 进入宽限期 |
| `等待超时仍未联网，进入配网热点` | 宽限结束仍无网络，开热点 |
| `热点已开启: Kelin-XXXX` | AP 就绪 |
| `提交配网: ssid='xxx' security=wpa-psk` | 手机已提交 |
| `已连上 WiFi: 'xxx'` | 配网成功，进入 normal |
| `连接 'xxx' 失败: … | …` | 配网失败并回热点 |
| `配网热点超时（600s 无人配置），尝试切回 …` / `已切回原 WiFi 连接: …` | 超时切回成功 |
| `检测到 WiFi 总开关被关闭，自动打开` | v2.8.6 总开关兜底生效 |
| `NetworkManager 无响应` / `持续无响应 45 秒，尝试重启` | v2.8.7 NM 自愈 |
| `网关 x.x.x.x 探测失败（连续 N 次）` / `网关探测恢复正常` | v3.1.4 链路活性探测 |
| `等待超时仍未联网，尝试重新连接 …` / `重新连接成功，网络已恢复` | v3.1.4 恢复阶梯第 1 步 |
| `重启无线射频（nmcli radio wifi off/on）` | 恢复阶梯第 2 步 |
| `重载无线驱动 rtl8xxxu（…）` / `驱动 rtl8xxxu 已重载` | 恢复阶梯第 3 步 / 网卡消失 / 热点连续失败 |
| `恢复阶梯（重连/射频/驱动）都失败，进入配网热点` | 恢复阶梯结束，开热点 |
| `无线网卡 wlan0 未就绪（或已消失），开始计时` | v3.1.4 网卡消失兜底 |
| `已连回 kelin-wifi，退出配网热点模式` | v3.1.4 AP 状态自动退出 |
