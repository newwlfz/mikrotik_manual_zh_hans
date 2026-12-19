---
sidebar_key: "getting-started/installation-and-upgrade/packages"
sidebar_position: 4
title: "软件包"
description: "RouterOS 功能以软件包（.npk 文件）形式提供：routeros 软件包和可选的额外软件包，例如 container、wifi-qcom 或 user-manager。可从路由器或上传的文件安装、禁用、卸载和降级软件包，并查看各架构支持哪些软件包。"
tags:
  - 'packages'
  - 'system-packages'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/packages
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "软件包"
---

RouterOS 的功能以软件包的形式提供，即扩展名为 `.npk` 的文件。大多数功能都包含在 `routeros` 软件包中。部分功能作为额外软件包提供，例如 Container、The Dude 或 Wi-Fi 硬件的驱动程序。软件包仅由 MikroTik 制作。可从 [MikroTik 下载页面](https://mikrotik.com/download) 下载，或直接在路由器上安装。

## 路由器需要哪些软件包 {#which-packages-a-router-needs}

路由器需要 `routeros` 软件包以及其硬件的驱动程序软件包，例如 CRS8xx 交换机上的 `switch-marvell`，或非 MikroTik 生产的 arm64 板卡上的 `extra-nic`。在带 Wi-Fi 的设备上，Wi-Fi 驱动程序位于单独的软件包中：

- 802.11ax 和 802.11be（Wi-Fi 6 和 7）设备需要驱动程序软件包，例如 `wifi-qcom`、`wifi-qcom-be` 或 `wifi-mediatek`（软件包 `wifi-qcom` 之前称为 `wifiwave2`）。
- 较早的 Wi-Fi 设备（最高至 802.11ac）和 60 GHz 设备使用 `wireless` 软件包，或者在某些 802.11ac 设备上使用 `wifi-qcom-ac`。

有关设备使用哪个软件包，请参阅 [Wireless 手册](/docs/getting-started/installation-and-upgrade/docs/wireless)。其他软件包为可选项：仅在需要其提供的功能时安装。

## 从路由器安装软件包 {#install-a-package-from-the-router}

路由器可以从 MikroTik 下载服务器下载并安装额外的软件包。路由器本身需要能够访问该服务器（默认使用 HTTPS，请参阅 [Upgrade](/docs/getting-started/installation-and-upgrade/upgrade) 中的 `mode` 设置）。

1. 检查更新。适用于路由器架构和版本的软件包会出现在列表中，并带有 `X`（已禁用）和 `A`（可用）标志。
2. 启用该软件包。
3. 应用更改。路由器会下载软件包并重启以完成安装。

软件包是针对特定架构制作的。`/system/resource/print` 显示路由器的 `architecture-name`，例如 hAP ax² 上的 `arm64`；路由器只列出适用于自身架构的软件包。

```routeros
/system/package/update/check-for-updates
/system/package/print
```

```text
Flags: X - DISABLED; A - AVAILABLE
Columns: NAME, VERSION, BUILD-TIME, SIZE
 #    NAME          VERSION  BUILD-TIME           SIZE
 0    routeros      7.25.2   2026-11-20 11:11:10  20.0MiB
 1 XA calea                                       24.1KiB
 2 XA container                                   1116.1KiB
 3 XA dude                                        1388.1KiB
 4 XA gps                                         24.1KiB
 5 XA iot                                         576.1KiB
 6 XA netinstall                                  76.1KiB
 7 XA openflow                                    80.1KiB
 8 XA rose-storage                                5.2MiB
 9 XA tr069-client                                156.1KiB
10 XA ups                                         36.1KiB
11 XA user-manager                                408.1KiB
12 XA wireless                                    1112.1KiB
```

启用 `iot` 软件包（`enable` 也接受多个名称，例如 `enable iot,gps`）：

```routeros
/system/package/enable iot
/system/package/print where name=iot or name=routeros
```

```text
Flags: X - DISABLED; A - AVAILABLE
Columns: NAME, VERSION, SCHEDULED
#    NAME      VERSION  SCHEDULED
0    routeros  7.25.2
5 XA iot                Use "apply-changes" to proceed with install
```

```routeros
/system/package/apply-changes
```

在交互式会话中，路由器会询问 `Apply scheduled changes and reboot device? [y/N]:`。重启后，该软件包会出现在列表中，日志会显示安装过程：

```routeros
/system/package/print
/log/print where message~"install"
```

```text
Columns: NAME, VERSION, BUILD-TIME, SIZE
# NAME      VERSION  BUILD-TIME           SIZE
0 iot       7.25.2   2026-11-20 11:11:10  576.1KiB
1 routeros  7.25.2   2026-11-20 11:11:10  20.0MiB

 2026-11-23 10:29:53 system,info installed iot-7.25.2
```

在 WinBox 中，相同的步骤位于 **System → Packages**：**Check for Updates**，选择软件包，**Enable**，**Apply Changes**。

| Package list | After loading the list with "Check for updates" | Enabling a package | Selecting "Apply Changes" |
| :--- | :--- | :--- | :--- |
| [![WinBox Packages window with only the routeros package installed](/img/b95da4ed5d88ccd8.webp)](/img/b95da4ed5d88ccd8.webp) | [![WinBox Packages window listing the available packages with the X and A flags](/img/4db09ef87bfae2e4.webp)](/img/4db09ef87bfae2e4.webp) | [![WinBox Packages window with the iot package scheduled for install](/img/bb2e978c2e27f7aa.webp)](/img/bb2e978c2e27f7aa.webp) | [![WinBox asking Apply scheduled changes and reboot device?](/img/ef164cb468901d5e.webp)](/img/ef164cb468901d5e.webp) |

## 从文件安装软件包 {#install-a-package-from-a-file}

1. 从 [MikroTik 下载页面](https://mikrotik.com/download) 下载适用于路由器架构和 RouterOS 版本的软件包（`/system/resource/print` 显示 `architecture-name`）。附加软件包位于“Extra packages”压缩包中：解压该压缩包，然后仅上传所需的 `.npk` 文件。
2. 将 `.npk` 文件上传到路由器，例如使用 WinBox（将其拖放到 **Files**）、SFTP 或 FTP。
3. 重启路由器。路由器会在启动过程中安装该软件包。

使用与已安装 RouterOS 版本相同的附加软件包。将文件上传到文件系统的根目录，而不是文件夹中。

文件名以 `.auto.npk` 结尾的软件包文件一经通过 FTP 或 SFTP 上传便会立即安装：路由器会自动重启并安装该软件包。请在上传前重命名该文件，例如改为 `iot-7.25.1.auto.npk`。

## 检查安装 {#check-the-installation}

重启后，日志会显示已安装的内容，以及某个软件包未能安装的原因。`routeros` 软件包显示为 `system`：

```text
 2026-11-23 09:56:17 system,info installed system-7.25.1
 2026-11-23 09:56:17 system,info installed iot-7.25.1
```

```text
 2026-11-23 09:57:41 system,warning omitting package system-7.24.7: newer package system-7.25.1 is already installed
```

上传的软件包文件会在重启后被移除。

## 禁用、卸载和降级 {#disable-uninstall-and-downgrade}

禁用的软件包仍保留在路由器上但不运行；`enable` 会将其重新启用。已卸载的软件包会被移除。更改在 `apply-changes` 后生效；计划禁用的更改也会在下次重启时生效：

```routeros
/system/package/disable iot
/system/package/print
```

```text
Flags: X - DISABLED; A - AVAILABLE
Columns: NAME, VERSION, SCHEDULED, BUILD-TIME
 #    NAME          VERSION  SCHEDULED              BUILD-TIME
 0    iot           7.25.2   scheduled for disable  2026-11-20 11:11:10
 1    routeros      7.25.2                          2026-11-20 11:11:10
 2 XA calea
 3 XA container
 4 XA dude
 5 XA gps
 6 XA netinstall
 7 XA openflow
 8 XA rose-storage
 9 XA tr069-client
10 XA ups
11 XA user-manager
12 XA wireless
```

`/system/package/unschedule iot` 会取消计划更改。

```routeros
/system/package/uninstall iot
/system/package/apply-changes
```

要安装较旧的 RouterOS 版本，请上传较旧的 `routeros` 软件包以及与所有已安装的额外软件包（例如 `wifi-qcom`）版本相匹配的软件包，然后运行 `/system/package/downgrade`。如果缺少某个已安装的额外软件包，路由器会重启、记录日志 `missing package`，并保留当前已安装的版本。在 device-mode 限制可安装版本的路由器上，无法安装允许列表之外的版本，详情请参阅 [Device-mode](/docs/system-information-and-utilities/device-mode)。路由器会询问 `Router will be rebooted. Continue? [y/N]:`，并在重启过程中安装较旧的软件包。普通重启不会安装较旧的软件包：日志会显示 `omitting package ... newer package ... is already installed`。如果无法通过文件从路由器执行降级，请参阅 [Upgrade](/docs/getting-started/installation-and-upgrade/upgrade)。

## 系统软件包 {#system-packages}

`routeros` 软件包适用于所有架构。在 RouterOS 内部，它称为 `routeros`；文件名说明架构：

| Architecture | File name |
| :--- | :--- |
| x86, CHR | `routeros-<version>.npk` |
| arm | `routeros-<version>-arm.npk` |
| arm64 | `routeros-<version>-arm64.npk` |
| mipsbe | `routeros-<version>-mipsbe.npk` |
| mmips | `routeros-<version>-mmips.npk` |
| smips | `routeros-<version>-smips.npk` |
| tile | `routeros-<version>-tile.npk` |
| ppc | `routeros-<version>-ppc.npk` |

## 额外软件包 {#extra-packages}

x86 软件包也用于 CHR。

| Package (architectures) | Description |
| :--- | :--- |
| **calea** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | Data gathering tool for specific use due to "Communications Assistance for Law Enforcement Act" in the USA. |
| **cmr** (*arm, arm64, x86*) | [CMR](/docs/management-tools/cmr) is a centralized monitoring platform for fleets of RouterOS devices. |
| **container** (*arm, arm64, x86*) | [Container](/docs/containers) implementation of Linux containers, allowing users to run containerized environments in RouterOS. Containers also need to be enabled in device-mode. |
| **dude** (*arm, arm64, mmips, tile, x86*) | [Dude](/docs/management-tools/dude) tool that allows monitoring of the network environment. |
| **extra-nic** (*arm64*) | ARM64 CPU architecture Network Interface Card (NIC) support, recommended for UEFI installation on non-MikroTik boards. |
| **gps** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | [Global Positioning System](/docs/mobile-networking/gps) device support. |
| **hotspot** (*smips*) | [HotSpot](/docs/authentication-authorization-accounting/hotspot-captive-portal) for smips devices. |
| **iot** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | Enables [MQTT](/docs/internet-of-things/mqtt), [LoRa](/docs/internet-of-things/lora/general-properties) (for devices with LR8/9/2 miniPCIe cards), [Bluetooth](/docs/internet-of-things/bluetooth) (for devices with a Bluetooth chip), [GPIO](/docs/internet-of-things/gpio) (for devices with GPIO pins) and [Modbus](/docs/internet-of-things/modbus) (for devices with an RS485 port). |
| **iot-bt-extra** (*arm, arm64*) | USB Bluetooth adapter support (LE 4.0 or newer). Not every adapter is tested. |
| **netinstall** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | [Netinstall package](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package): reinstalls RouterOS on other MikroTik devices from this router. |
| **openflow** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | [OpenFlow](/docs/network-management/openflow) support. |
| **rose-storage** (*arm, arm64, tile, x86*) | Additional [enterprise data center functionality](/docs/storage) in RouterOS, supporting disk monitoring, improved formatting, RAIDs, rsync, iSCSI, NVMe over TCP, NFS, and improved SMB. |
| **switch-marvell** (*arm64*) | Required driver package for CRS8xx series switches. |
| **tr069-client** (*arm, arm64, mipsbe, mmips, smips, tile, ppc, x86*) | [TR-069](/docs/management-tools/tr-069) client. |
| **ups** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | [APC UPS management](/docs/system-information-and-utilities/ups) interface. |
| **user-manager** (*arm, arm64, mipsbe, mmips, tile, ppc, x86*) | [MikroTik User Manager](/docs/authentication-authorization-accounting/user-manager) server for controlling HotSpot and other service users. |
| **wifi-halow-mm** (*arm*) | Wi-Fi HaLow (802.11ah) driver for supported hardware. |
| **wifi-mediatek** (*arm*) | Required MediaTek Wi-Fi driver for supported MediaTek wireless hardware. |
| **wifi-qcom** (*arm, arm64*) | Required driver package for 802.11ax interfaces. [WiFi CAPsMAN](/docs/wireless/wifi#wifi-capsman) support comes with the system package. |
| **wifi-qcom-ac** (*arm*) | Optional [WiFi](/docs/wireless/wifi) driver package for compatible 802.11ac interfaces. |
| **wifi-qcom-be** (*arm64*) | Required driver package for Wi-Fi 7 802.11be hardware. |
| **wireless** (*arm, arm64, mipsbe, mmips, smips, tile, ppc, x86*) | Utilities and drivers for managing Wi-Fi (up to 802.11ac) and 60 GHz wireless interfaces. The **wireless** package conflicts with the **wifi-qcom** and **wifi-qcom-ac** packages: they cannot be active at the same time. |
| **zerotier** (*arm, arm64*) | Enables [ZeroTier](/docs/virtual-private-networks/zerotier) functionality. |

有关所有 `/system/package` 命令，请参阅 [CLI 参考](/docs/cli-reference/system/package)。
