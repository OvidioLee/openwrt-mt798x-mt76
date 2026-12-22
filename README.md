# MT798x Native OpenWrt 25.12 Cloud Build (`mt76` + WED + Aether + Argon)

基于 **OpenWrt 官方 `25.12.x`（`mediatek/filogic`，Linux 6.12 内核 + 纯开源 `mt76` / `hostapd` 无线栈）** 的 GitHub Actions 自动云打包仓库，适用于 **CMCC RAX3000M** 与 **Nokia EA0326GMP**。使用官方 ImageBuilder 构建，每次云打包仅需 **2~3 分钟**，天然免疫闭源 `mt_wifi` 的 SAEnguine 漏洞。

- **双主题内置**：默认主题为 **[luci-theme-aether](https://github.com/mindwolf80/luci-theme-aether)**（已预置签名源便于后续 `apk upgrade`），同时内置 **[luci-theme-argon](https://github.com/jerrykuku/luci-theme-argon)** + `luci-app-argon-config`，后台随时一键切换。
- **多语言自动识别**：默认 `auto`（跟随浏览器语言），内置英文及欧亚多国语言包（`zh-cn`、`zh-tw`、`ja`、`ko`、`vi`、`de`、`fr`、`it`、`es`、`pt`、`nl`、`pl`、`ru`、`uk`、`tr`）。
- **默认开启硬件加速**：防火墙默认开启 **Software + Hardware Flow Offloading（MediaTek PPE）**，无线默认开启 **WED（`options mt7915e wed_enable=Y`）**。

---

## CMCC RAX3000M 默认配置（全新刷机 / 恢复出厂后生效）

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1`（用户名 `root`，默认无密码） |
| **主机名** | `RAX3000M` |
| **默认主题** | `Aether`（同时内置 `Argon` 可随时切换） |
| **系统语言** | 自动（`auto`，含英/中/日/韩/德/法/意/西/荷/波/俄/乌/葡/越/土） |
| **系统时区** | 德国（`Europe/Berlin`，`CET-1CEST,M3.5.0,M10.5.0/3`） |
| **2.4G Wi-Fi** | SSID：`rax3000m_2.4GHz`（`HE40`，WPA2/WPA3 混合 `sae-mixed`） |
| **5G Wi-Fi** | SSID：`rax3000m_5GHz`（`HE160`，WPA2/WPA3 混合 `sae-mixed`） |
| **Wi-Fi 默认密码** | `rax3000M-R` |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（默认启用，DNS `5353`，`dnsmasq` 自动转发） |
| **AdGuardHome 默认账号 / 密码** | `adguard` / `adguard.AA1` |
| **内置组件** | 原生 WireGuard、AdGuardHome `v0.107.78`、sing-box `1.13.14` + `kmod-tun`、`travelmate`、`UPnP`、`Samba4 + USB`、`MWAN3`、`openssh-sftp-server`、`curl`、`nano`、`tcpdump` |

---

## Nokia EA0326GMP 极简中继版默认配置（全新刷机 / 恢复出厂后生效）

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1`（用户名 `root`，默认无密码） |
| **主机名** | `EA0326GMP` |
| **默认主题** | `Aether`（同时内置 `Argon` 可随时切换） |
| **系统语言** | 自动（`auto`，含英/中/日/韩/德/法/意/西/荷/波/俄/乌/葡/越/土） |
| **系统时区** | 德国（`Europe/Berlin`，`CET-1CEST,M3.5.0,M10.5.0/3`） |
| **2.4G Wi-Fi** | SSID：`ea0326gmp_2.4GHz`（`HE40`，WPA2/WPA3 混合 `sae-mixed`） |
| **5G Wi-Fi** | SSID：`ea0326gmp_5GHz`（`HE160`，WPA2/WPA3 混合 `sae-mixed`） |
| **Wi-Fi 默认密码** | `EA0326GMP-R` |
| **内置组件** | `travelmate`（防同频中继掉 AP）、`relayd` + `luci-proto-relay`、`openssh-sftp-server` |

---

## ⚠️ 首次从 `hanwckf 21.02`（`.bin`）切换到官方 OpenWrt 25.12（`.itb`）说明
官方 OpenWrt 25.12 对 `cmcc_rax3000m` 和 `nokia_ea0326gmp` 使用 **`.itb`（FIT-in-UBI）** 引导格式，**不能直接在旧版 `hanwckf` U-Boot 下网页直刷 `sysupgrade.itb`**，首次切换需要在路由器旁边用网线操作一次（跨大版本**不要保留旧配置**）。本仓库同时提供两种不死 U-Boot 方案：

### 方案 A（官方最稳）：官方原版 U-Boot（TFTP 不死救砖 + 平时网页一键升级）
1. 每个 Release 中已随包附带官方配套的 `preloader.bin`、`bl31-uboot.fip` 与 `initramfs-recovery.itb`（RAX3000M NAND 需按实际内存颗粒选 `ddr3` 或 `ddr4`）。
2. 在现有系统（或现有网页 U-Boot）刷入官方 `preloader`（`BL2`）和 `bl31-uboot.fip`（`FIP`）。
3. 电脑固定 IP `192.168.1.254` 开 TFTP 引导 `initramfs-recovery.itb` 进入临时恢复系统。
4. 在恢复系统 Web 界面上传本仓库打包好的 **`*-squashfs-sysupgrade.itb`**（不保留旧配置）。

### 方案 B（带网页后台 + 自动 DHCP）：Yuzhii 网页版不死 U-Boot（`VARIANT=ubootmod` / FIT）
工作流 **`Build Yuzhii WebUI U-Boot (ubootmod / FIT)`** 基于 [Yuzhii0718/bl-mt798x-dhcpd](https://github.com/Yuzhii0718/bl-mt798x-dhcpd) 编译，支持**自动 DHCP、现代中英文网页后台、备份、Flash 擦除及官方 `.itb`（FIT）引导**：
1. 在现有网页 U-Boot 中，先将 **BL2** 更新为对应机型的官方 `preloader.bin`（去 NMBM）。
2. 再将 **U-Boot（FIP）** 更新为 `uboot-yuzhii-ubootmod` Release 中对应机型的 `fip-*ubootmod*.bin`。
3. 断电按住 Reset 键通电进入新版网页 U-Boot（自动分配 IP，浏览器打开 `http://192.168.1.1`），先用 **Flash Editor** 擦除一次 `ubi` 分区，再直接在网页上传 `*-initramfs-recovery.itb` 或 `*-squashfs-sysupgrade.itb`。

> 首次切换完成后，以后所有 OpenWrt 25.12 更新均可直接在 LuCI 一键 `sysupgrade.itb`（支持保留配置）。

## 自动定时与手动打包
- **每周一自动检测**：`Build RAX3000M`（`02:00 UTC`）与 `Build EA0326GMP`（`02:15 UTC`）自动检测 OpenWrt `25.12.x` 或 `Aether` 新版本，有更新才自动打包发 Release，无更新跳过。
- **手动触发**：随时在 **Actions** 页面点击 **Run workflow** 立即打包（固件约 2~3 分钟；Yuzhii 网页 U-Boot 约 3~5 分钟）。
