---
sidebar_key: "getting-started/installation-and-upgrade/netinstall/netinstall-package"
sidebar_position: 3
title: "Netinstall 软件包"
description: "netinstall 软件包可将 RouterOS 路由器变为其他设备的 Netinstall 服务器：安装该软件包后，添加带有软件包、版本和配置选项的 Netinstall 接口，监控设备和软件包缓存，并使用它通过 Preboot Etherboot 进行远程恢复，或用于 FlashFig。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/getting-started/installation-and-upgrade/netinstall/netinstall-package
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T06:16:33.278Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "Netinstall 软件包"
---

`netinstall` 软件包是一个额外的 RouterOS 软件包，用于将路由器变为 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall) 服务器：路由器会在同一 Layer 2 网络中的其他设备上重新安装 RouterOS。除 SMIPS 外，所有架构均提供该软件包。

与 Windows 和 Linux 版本不同，netinstall 软件包会从 MikroTik 下载服务器下载其安装的软件包，因此路由器需要具备 Internet 访问能力。

## 前提条件 {#prerequisites}

- 路由器上已安装 `netinstall` 软件包（请参阅 [Packages](/docs/getting-started/installation-and-upgrade/packages)）。
- 路由器可访问互联网，且 DNS 正常工作，以便下载软件包。
- 待安装设备通过直连或交换机连接到路由器的某个接口。

## 安装设备 {#install-a-device}

1. 为面向该设备的接口分配 IP 地址，并为该接口添加 Netinstall 条目。将 `ip-range` 设置为同一子网中的空闲地址：Netinstall 会从该范围中为设备分配地址。若未设置 `ip-range`，设备将获得链路本地地址（169.254.0.0/16）。

   ```ros
   /ip/address/add address=192.168.99.1/24 interface=ether2
   /tool/netinstall/add interface=ether2 \
       ip-range=192.168.99.10-192.168.99.20 install-once=yes
   ```

2. 以 Etherboot 模式启动设备（请参阅 [Netinstall](/docs/getting-started/installation-and-upgrade/netinstall)）。
3. Netinstall 会将设备架构所需的软件包下载到其缓存中，安装这些软件包并重启设备。

在未指定 `version` 的情况下，Netinstall 会安装 Netinstall 路由器上所选的更新通道（`/system/package/update`）中最新的 RouterOS 版本。Netinstall 始终安装 `routeros` 包；其他包可通过 `extra-packages` 添加。

在设备列表中查看进度：

```text
[admin@MikroTik] > /tool/netinstall/devices/print
Flags: N - NETINSTALL
Columns: MAC-ADDRESS, INTERFACE, STATE, LAST-STATE-UPDATE, VERSION, ARCH
#   MAC-ADDRESS        INTERFACE  STATE                  LA  VERSION  ARCH
0 N 02:00:00:00:00:AA  ether2     done, won't reinstall  5s  7.25.2   i386
```

当 `install-once=yes` 时，已安装设备的状态为 `done, won't reinstall`，Netinstall 会忽略其后续的 BOOTP 请求。当 `install-once=no`（默认值）时，再次以 Etherboot 模式启动的设备会被重新安装。

## Netinstall 条目 {#netinstall-entries}

`/tool/netinstall` 中的每个条目指定 Netinstall 在哪个接口上响应 Etherboot 请求。
`/tool/netinstall/print` 显示已设置的选项。该条目应用默认配置，而不是保留原有配置：

```text
[admin@MikroTik] > /tool/netinstall/print
0  interface=ether2 extra-packages="" branding-and-custom-packages=""
   keep-old-configuration=no apply-default-configuration=yes install-once=yes
   remove-branding=no auto-reboot=reboot ip-range=192.168.99.10-192.168.99.20
```

| 参数 | 说明 |
| :-- | :-- |
| **allow-etherboot** (yes / no; Default: **yes**) | 在该接口上响应处于 Etherboot 模式的设备的 BOOTP 请求。设为 `no` 时，Netinstall 忽略这些请求。 |
| **allow-flashfig** (yes / no; Default: **yes**) | 在该接口上启用 [FlashFig](/docs/management-tools/flashfig) 功能。 |
| **apply-default-configuration** (yes / no; Default: **no**) | 安装后应用默认配置脚本。参见 `/system/default-configuration/script/print`。 |
| **auto-reboot** (none / reboot / shutdown; Default: **reboot**) | 安装成功后设备执行的操作。 |
| **branding-and-custom-packages** (file) | Netinstall 路由器上要安装到设备上的文件，例如 branding 软件包。 |
| **extra-packages** | 随 `routeros` 软件包一起安装的额外软件包，例如 `container,wifi-qcom`。 |
| **install-once** (yes / no; Default: **no**) | 每台设备只安装一次。Netinstall 会记住已安装设备的 MAC 地址，并忽略其后续的 BOOTP 请求。 |
| **interface** | Netinstall 路由器用于响应的接口。 |
| **ip-range** | Netinstall 分配给设备的 IP 地址范围，例如 `192.168.99.10-192.168.99.20`。不设置时，设备获取链路本地地址。 |
| **keep-old-configuration** (yes / no; Default: **yes**) | 安装前读取设备配置，并在安装后恢复。此选项不保留用户文件、Container 或类似数据。 |
| **mac-address** | 仅安装具有该 MAC 地址的设备，忽略所有其他 BOOTP 请求。 |
| **mode-file** (file) | 一个脚本，在安装后首次启动时运行一次，运行于自定义或默认配置脚本之前。可用它在部署期间设置 device-mode、受保护的 RouterBOOT 和其他设置。脚本运行后 RouterOS 会将其删除。如果脚本更改了 device-mode，设备会在脚本运行后立即重启。 |
| **remove-branding** (yes / no; Default: **no**) | 移除设备上已安装的 branding 软件包。出厂时安装的 branding 软件包无法移除。 |
| **script-file** (file) | 要安装到设备上的自定义默认配置脚本。它会替换 RouterOS 的默认配置脚本（参见 `/system/default-configuration/custom-script/print`）。该脚本在 RouterOS 升级后仍保留在设备上，并在每次重置配置后使用，直到设备使用另一个脚本或不使用脚本重新安装为止。 |
| **version** | 要安装的 RouterOS 版本。不设置时，Netinstall 安装 Netinstall 路由器上所选出更新通道的最新版本。 |
| **wait** (yes / no; Default: **no**) | 让设备保持在 Etherboot 模式，并等待设备列表中的 `install` 命令，然后再进行安装。 |

`place-before`、`comment`、`disabled` 和 `copy-from` 的用法与其他 RouterOS 列表相同。

## 设备 {#devices}

`/tool/netinstall/devices` 列出已发送 BOOTP 请求的设备，并显示其状态、要安装的版本和额外软件包、架构和型号。

- `clear` 清空列表。
- `install` 安装选定的设备（`numbers`）。指定 `auto-reboot`、`extra-packages` 或 `version` 时，这些值会覆盖 Netinstall 条目的值。未指定 `version` 时，使用该条目的版本，或使用更新通道的最新版本。

在 Netinstall 条目上设置 `wait=yes` 时，设备启动安装程序后会停留在 `waiting for user` 状态。从设备列表中启动安装：

```ros
/tool/netinstall/devices/install numbers=0
```

## Cache

Netinstall 会将下载的软件包和网络启动镜像保存在缓存中，默认缓存目录为 `NetinstallCache/`。在具有 `flash` 目录的设备上，缓存位于 RAM 中；在没有该目录的设备上，缓存位于设备的存储中。确保 Netinstall 路由器有足够的可用 RAM 或存储空间来存放所安装的所有架构的软件包，或将目录设置为其他位置，例如外部磁盘上的目录：

```ros
/tool/netinstall/settings/set cache-directory=usb1/NetinstallCache/
```

`/tool/netinstall/cache` 列出缓存文件及其下载 URL 和状态。Netinstall 在需要文件时填充缓存。要预先下载，请添加对应架构的文件（`arch` 为必填项；未指定 `version` 时使用更新通道的最新版本）：

```ros
/tool/netinstall/cache/add arch=arm64 packages=container
```

```text
[admin@MikroTik] > /tool/netinstall/cache/print
Columns: PATH
#  PATH
0  NetinstallCache/container-7.25.2-arm64.npk
1  NetinstallCache/linux.arm64
2  NetinstallCache/linux.arm64-uefi
3  NetinstallCache/linux.x86_64
```

要删除缓存文件，请将其从 `/tool/netinstall/cache` 中移除。仅在 `/file` 中删除的文件，只要仍列在缓存中，就会再次被下载。

在 Cloud Hosted Router（没有 `flash` 目录）上，重启后缓存列表为空，但已下载的文件仍保留在缓存目录中。如需释放空间，请在 `/file` 中删除这些文件。

## 使用 Preboot Etherboot 进行远程恢复 {#remote-recovery-with-preboot-etherboot}

装有 netinstall 软件包的路由器可作为恢复服务器，为其他支持 [Preboot Etherboot](/docs/hardware/routerboard#preboot-etherboot) 的设备提供服务。在设备上，将 `preboot-etherboot-server` 设置为 Netinstall 路由器的 IP 地址。当设备出现问题时，在服务器上启用 Netinstall 条目并重启设备，以远程重新安装 RouterOS。在 Netinstall 服务器上为这些 Etherboot 请求配置 `ip-range`。

:::danger
恢复完成后，禁用 Netinstall 条目，或使用 `mac-address` 和 `install-once` 对其进行限制。否则，设备每次重启时都会重新安装。
:::

## 使用 netinstall 软件包中的 FlashFig {#flashfig-with-the-netinstall-package}

netinstall 软件包包含 [FlashFig](/docs/management-tools/flashfig) 功能，可简化多台设备的配置。常见配置使用带桥接端口的 PoE 交换机：

- 将 Netinstall 路由器（例如其 `ether2`）连接到 PoE 交换机的某个端口。
- 将目标设备连接到同一交换机的另一个端口。

:::warning
如果该交换机是 RouterOS 设备上的网桥，请将网桥设置为 `protocol-mode=none`，或将网桥端口设置为 `edge=yes`。
:::

使用 FlashFig 配置的设备在设备列表中带有 `F` 标记：

```text
[admin@MikroTik] /tool/netinstall/devices/print
Flags: F - FLASHFIG
Columns: MAC-ADDRESS, INTERFACE, STATE, LAST-STATE-UPDATE, MODEL, AUTO-REBOOT
#   MAC-ADDRESS        INTERFACE  STATE                  LAST-STATE-UPDATE  MODEL   AUTO-REBOOT
0 F 01:23:45:67:89:BB  ether2     done, won't reinstall  21s                952-hb  reboot
```

:::tip
如需其他安装方法，请参阅 [Netinstall for Windows](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows) 或 [Netinstall for Linux](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux)。
:::
