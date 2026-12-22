# MT798x Native OpenWrt 25.12 Cloud Build (`mt76` + Aether + Argon)

基于 **OpenWrt 官方 `25.12.x`（`mediatek/filogic`，Linux 6.12 内核 + 纯开源 `mt76` / `hostapd` 无线栈）** 的 GitHub Actions 自动云打包仓库，适用于 **CMCC RAX3000M** 与 **Nokia EA0326GMP**。使用官方 ImageBuilder 构建（每次约 **2~3 分钟**），天然免疫闭源 `mt_wifi` 的 SAEnguine 漏洞，且内置 `25.12.7+` 已修复 `uhttpd-mod-ubus` 未授权 RCE（GHSA-788h-w5m4-j5xv）。

- **全功能预装、默认关闭**：常用扩展插件均已预装进 Flash（114MB/118.5MB UBI），首次开机仅运行核心路由与必要服务，避免内存占用与规则冲突；需要时可在 LuCI 后台一键启用。
- **双主题 + 15 国语言**：默认主题 **[luci-theme-aether](https://github.com/mindwolf80/luci-theme-aether)**（含签名源），内置 **[luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)** + `luci-app-argon-config`，语言默认 `auto`（含英/中/日/韩/德/法/意/西/荷/波/俄/乌/葡/越/土）。
- **幂等升级与出厂还原**：通过 `/lib/upgrade/keep.d/custom-defaults`（保护 `/etc/adguardhome.yaml` 与 `/etc/modules.conf`）及 UCI 版本哨兵 `system.custom_defaults.version`，确保 LuCI 保留配置 `sysupgrade` 绝不覆盖用户改好的主题/密码/硬件加速，同时 `firstboot` 恢复出厂可 100% 还原出货默认态。
- **内置 CI 发布前门禁**：每次打包自动执行 `shellcheck`、`sh -n`、GitHub Release API SHA256 校验、`qemu-aarch64-static` 实跑 ARM64 二进制配置校验、`dumpimage` + `unsquashfs` 审计 `/etc/rc.d/S*` 与 UBI 体积上限，并过滤 `emmc` 与重复引导文件防误刷。

---

## CMCC RAX3000M（512MB RAM / 114MB UBI）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1`（用户名 `root`，默认无密码，支持 HTTPS） |
| **主机名** | `RAX3000M` |
| **默认主题 / 语言** | `Aether`（内置 `Argon` 可随时切换）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP 池）/ Wi-Fi 国家码 **`DE`**（支持欧洲 5G DFS 信道） |
| **2.4G / 5G Wi-Fi** | `rax3000m_2.4GHz`（`HE20`）/ `rax3000m_5GHz`（`HE160`），`sae-mixed` |
| **Wi-Fi 默认密码** | `rax3000M-R`（可通过 GitHub Secret `WIFI_PASSWORD_RAX3000M` 覆盖） |
| **硬件加速** | 默认开启 Software + Hardware Flow Offloading（PPE）+ WED + `zram-swap` |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（默认启用，仅绑 LAN 口，DNS 仅绑 `127.0.0.1:5353`，`dnsmasq` `cachesize=0`；`GOMEMLIMIT=128MiB` + `procd respawn` 自启防断网；欧洲 DoH/DoT + NTP 冷启动逃生通道；默认开 `AdGuard DNS` + `HaGeZi Normal`，附带默认关闭的 `CHN: AdRules` 开关） |
| **AdGuardHome 账号 / 密码** | `adguard` / `adguard.AA1`（可通过 GitHub Secret `ADGUARD_PASSWORD` 覆盖） |
| **预装但默认关闭（按需一键启用）** | `sing-box`（最新稳定 `musl` 静态版）+ `kmod-tun`、原生 `WireGuard`、`Tailscale`（`luci-app-tailscale-community`）、`ksmbd`（内核态 SMB3 + USB）、`UPnP`、`MWAN3`、`travelmate`、`Wi-Fi 定时开关`、`Watchcat`（已清理默认 8.8.8.8 重启规则）、`nlbwmon` 流量统计、`WoL`、`ttyd`、`SQM`、`DDNS`（+Cloudflare）、`banIP`、`irqbalance` |

---

## Nokia EA0326GMP（256MB RAM / 118.5MB UBI，无 USB）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1`（用户名 `root`，默认无密码，支持 HTTPS） |
| **主机名** | `EA0326GMP` |
| **默认主题 / 语言** | `Aether`（内置 `Argon` 可随时切换）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP 池）/ Wi-Fi 国家码 **`DE`**（支持扫描德国主路由 5G DFS 100~140 信道） |
| **2.4G / 5G Wi-Fi** | `ea0326gmp_2.4GHz`（`HE20`）/ `ea0326gmp_5GHz`（`HE160`），`sae-mixed` |
| **Wi-Fi 默认密码** | `EA0326GMP-R`（可通过 GitHub Secret `WIFI_PASSWORD_EA0326GMP` 覆盖） |
| **硬件加速** | **默认关闭** Flow Offloading 与 WED（保证无线中继 / `relayd` 最稳不断流），开启 `zram-swap` 保护 256MB 内存 |
| **预装但默认关闭（开机零额外内存占用）** | `travelmate`、`relayd` + `luci-proto-relay`、原生 `WireGuard`、`AdGuardHome`（已预设 `192.168.8.1:3000` + `HaGeZi Light` + `GOMEMLIMIT=48MiB` + 可选中文规则开关）、`sing-box-tiny`、`ZeroTier`、`UPnP`、`MWAN3`、`Wi-Fi 定时开关`、`Watchcat`、`nlbwmon`、`WoL`、`ttyd`、`SQM`、`DDNS`（+Cloudflare）、`banIP`、`irqbalance`、`openssh-sftp-server`、`curl`、`nano`、`tcpdump` |

---

## ⚠️ 首次从 `hanwckf 21.02`（`.bin`）切换到官方 OpenWrt 25.12（`.itb`）说明
官方 OpenWrt 25.12 对 `cmcc_rax3000m` 和 `nokia_ea0326gmp` 使用 **`.itb`（FIT-in-UBI）** 引导格式，**不能直接在旧版 `hanwckf` U-Boot 下网页直刷 `sysupgrade.itb`**，首次切换需要在路由器旁边用网线操作一次（跨大版本**不要保留旧配置**）。Release 中仅附带纯净 NAND 引导文件（已剔除 `emmc-*` 与重复副本）。

### 方案 A（官方最稳）：官方原版 U-Boot（TFTP 不死救砖 + 平时网页一键升级）
1. 在现有系统（或现有网页 U-Boot）刷入对应机型的 `preloader.bin`（`BL2`，RAX3000M NAND 需按实际内存颗粒选 `ddr3` 或 `ddr4`）和 `bl31-uboot.fip`（`FIP`）。
2. 电脑固定 IP `192.168.1.254` 开 TFTP 引导 `initramfs-recovery.itb` 进入临时恢复系统。
3. 在恢复系统 Web 界面上传 **`*-squashfs-sysupgrade.itb`**（不保留旧配置）。

### 方案 B（带网页后台 + 自动 DHCP）：Yuzhii 网页版不死 U-Boot（`VARIANT=ubootmod` / FIT）
工作流 **`Build Yuzhii WebUI U-Boot (ubootmod / FIT)`** 基于 [Yuzhii0718/bl-mt798x-dhcpd](https://github.com/Yuzhii0718/bl-mt798x-dhcpd) 编译：
1. 在现有网页 U-Boot 中，先将 **BL2** 更新为对应机型的官方 `preloader.bin`（去 NMBM）。
2. 再将 **U-Boot（FIP）** 更新为 `uboot-yuzhii-ubootmod` Release 中对应机型的 `fip-*ubootmod*.bin`。
3. 断电按住 Reset 键通电进入新版网页 U-Boot（自动分配 IP，打开 `http://192.168.1.1`），先用 **Flash Editor** 擦除一次 `ubi` 分区，再直接在网页上传 `*-initramfs-recovery.itb` 或 `*-squashfs-sysupgrade.itb`。

> 首次切换完成后，以后所有 OpenWrt 25.12 更新均可直接在 LuCI 一键 `sysupgrade.itb`（支持保留配置，且 `/etc/adguardhome.yaml` 会自动保留）。

## 自动定时与可选 Secrets
- **每周一自动检测**：检测 OpenWrt `25.12.x`、`Aether`、`AdGuardHome`（最新 `v1.x` 稳定版）或 `sing-box`（最新稳定版）任一有更新即自动打包发布，无更新自动跳过。
- **可选 GitHub Secrets**（不配置则自动使用上表默认密码）：`WIFI_PASSWORD_RAX3000M`、`WIFI_PASSWORD_EA0326GMP`、`ADGUARD_PASSWORD`。
