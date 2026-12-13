---
title: "Netinstall 安装包"
description: "本页介绍 RouterOS Netinstall 软件包：该软件包支持从运行 RouterOS 7.24beta1 或更高版本的另一个路由器，远程在 MikroTik 设备上重新安装 RouterOS；内容涵盖前提条件、`/tool/netinstall` 菜单和参数、缓存，以及 Preboot Etherboot 恢复用例。"
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/7.24/getting-started/installation-and-upgrade/netinstall/netinstall-package
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "Netinstall 安装包"
translated_at: "2026-12-13T09:10:41.076Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**Netinstall 软件包**是一个额外的软件包，适用于所有运行 RouterOS 7.24beta1 及更高版本的设备，并且适用于除 SMIPS 以外的所有架构。

该软件包允许从另一台运行 RouterOS 的 MikroTik 设备远程重新安装 RouterOS。

## 前提条件 {#prerequisites}

- RouterOS 版本 7.24beta1 及更高版本。
- 已启用 Netinstall 软件包。
- 目标 MikroTik 硬件路由器已连接到与待重装设备相同的 L2 网段。

:::warning
默认情况下，**Netinstall 软件包**会在根目录下创建 `NetinstallCache` 目录。在有 `flash` 目录的设备上，Netinstall 相关文件存储在 RAM 中。在没有 `flash` 目录的设备上，这些文件存储在设备的持久化存储中。

请确保 **Netinstall** 服务器设备有足够的可用存储空间或 RAM。

也可以在 **Netinstall → Settings** 中将外部存储设备配置为 `NetinstallCache/` 目录。
:::

> 从 `Files` 菜单中实际删除的文件，如果当前已被缓存，将自动重新下载。要删除已缓存的文件，请从 `Netinstall Cache` 菜单中将其删除。
> 如果文件是在设备重启之前下载的，则会被删除。

## 安装流程 {#installation-workflow}

1. 安装并启用 Netinstall 软件包。**Netinstall 软件包** 适用于 WinBox、WebFig GUI 和 CLI，位于 **Tools** 菜单下，或位于 CLI 中的 `/tools/netinstall`。

2. 配置 Netinstall 接口。添加一个新的 **Netinstall** 接口，设置所需参数，并使连接到该接口的设备以 BOOTP 模式启动。

3. 下载或选择所需的 RouterOS 软件包。**Netinstall 软件包** 会自动为目标设备的架构安装合适的 **System** 软件包。

4. 使目标设备以 Etherboot 模式启动。

5. 安装 RouterOS。

:::tip
如果未设置 **Version** 参数，则 **Netinstall package** 会安装 **Netinstall server** 上当前所选 `Check for Updates` 渠道中可用的最新 RouterOS 版本。
:::

必须显式选择附加软件包。

## 常规配置选项 {#general-configuration-options}

| 参数 | 说明 |
| :-- | :-- |
| **Settings** | 用于设置 `NetinstallCache/` 目录路径。详情请参阅[先决条件警告信息](#prerequisites)。示例：`/tool/netinstall/settings/set cache-directory=...` |

## Netinstall 参数 {#netinstall-parameters}

| 参数 | 说明 |
| :-- | :-- |
| **allow-etherboot**（yes / no；默认：**yes**） | 允许在所选接口上接收 BOOTP 请求。若设置为 no，将忽略该设备。 |
| **allow-flashfig**（yes / no；默认：**yes**） | 启用 [FlashFig](/docs/management-tools/flashfig) 功能。 |
| **apply-default-configuration**（yes / no；默认：**no**） | 若启用，设备将在安装并重启后应用默认配置脚本。请参阅 `/system/default-configuration/script/print`。 |
| **auto-reboot**（none / reboot / shutdown；默认：**reboot**） | 定义设备成功完成安装后执行的操作。 |
| **etherboot-image** | 用于选择先前缓存的待安装软件包。 |
| **etherboot-image-arch** | 指定 etherboot 镜像所需的 CPU 架构。其他所有架构请求都将被忽略。若未指定，将使用检测到的架构。 |
| **extra-packages** | 允许添加要与 `system` 软件包一同安装的额外软件包。默认将安装 `routeros` 软件包。 |
| **install-once**（yes / no；默认：**yes**） | 将安装限制为每次 Netinstall 运行仅一次。该工具会跟踪成功安装设备的 **MAC 地址**，并在当前会话期间忽略来自同一 **MAC 地址**的后续 **BOOTP** 请求。 |
| **interface** | 指定 **Netinstall 服务器**的网络接口。 |
| **ip-range** | 自定义用于 Netinstall 过程的 **BOOTP** ip-range。 |
| **keep-old-configuration**（yes / no；默认：**yes**） | 指示 Netinstall 在安装后读取并恢复设备核心配置（/export; /users）。该选项不会保留用户文件、Container 或类似数据。 |
| **mac-address** | 指定允许安装的 MAC 地址。提供后，将忽略所有其他 BOOTP 请求。 |
| **mode-file** | 与 `Mode script` 类似。指定在设备安装后首次启动时运行的一次性自定义脚本。使用此脚本可在设备部署期间配置 device-mode、protected-routerboot 及其他设置。mode script 会在任何自定义或默认配置脚本之前执行。完成后，该脚本会自动从设备中删除。如果该脚本修改了 device-mode，设备将在执行后立即重启。 |
| **place-before** | 在现有规则之前插入规则。 |
| **remove-branding**（yes / no；默认：**no**） | 丢弃设备当前安装的 branding 软件包。若未指定，则保留 branding 软件包。出厂预装的 branding 软件包无法丢弃，将始终保留。 |
| **script-file** | 允许在安装期间将自定义默认配置脚本安装到设备上。这会替换 RouterOS 提供的默认配置脚本。请参阅 `/system/default-configuration/custom-script/print`。该脚本在 RouterOS 更新期间会保留，并在后续配置重置后使用，直到设备使用新脚本重新安装或该脚本被删除。 |
| **version** | 指定要安装的 RouterOS 版本。若未设置 **Version** 参数，**Netinstall** 将安装 **Netinstall 服务器**上当前所选 `Check for Updates` 通道中可用的最新 RouterOS 版本。 |
| **wait**（yes / no；默认：**no**） | 使设备保持 etherboot 状态，并等待用户命令开始安装。 |

## Cache

可用操作：GUI 和 CLI 中均为 `Add`。

| Parameter | Description |
| :-- | :-- |
| **arch** | 必填参数。指定要下载的所需文件的 CPU 架构。 |
| **packages** | 允许添加额外软件包列表，并将其下载到 `NetinstallCache/` 目录。 |
| **version** | 指定要下载的 RouterOS 版本软件包。如果未设置 **Version** 参数，**Netinstall** 将下载 **Netinstall 服务器**上当前选定的 `Check for Updates` 通道中可用的最新 RouterOS 版本。 |

## 设备 {#devices}

**Netinstall Devices** 菜单显示已通过 Netinstall 安装的设备列表及其状态。

可用操作：

- 使用 `Clear` 清空列表。
- `Install` 菜单。如果在 `Install` 菜单中选择其他参数，将覆盖之前设置的所有配置。

可用的 `install` 参数：`auto-reboot`、`extra-packages`、`numbers`、`version`。

```bash
/tool/netinstall/devices> install auto-reboot=reboot extra-packages=user-manager version=7.24beta1
```

| 参数 | 说明 |
| :-- | :-- |
| **auto-reboot**（none / reboot / shutdown；默认值：**reboot**） | 定义设备安装成功完成后执行的操作。 |
| **extra-packages** | 允许添加随 `system` 软件包一同安装的额外软件包。`routeros` 软件包将默认安装。 |
| **numbers** | 允许从列表中选择要重新安装 RouterOS 的设备。 |
| **version** | 指定要下载的 RouterOS 版本软件包。如果未设置 **Version** 参数，**Netinstall** 将安装为接口主设置所选的 **version**；如果未指定，则下载当前 **Netinstall 服务器**上所选 `Check for Updates` 渠道中可用的最新 RouterOS 版本。 |

## 使用场景 {#use-cases}

当某台已安装 Netinstall 软件包的 MikroTik 路由器专用于远程恢复时，**Netinstall 软件包**可用于 [Preboot Etherboot](/docs/hardware/routerboard#preboot-etherboot) 场景。设置 Netinstall 服务器的 `preboot-etherboot-server=ip_address`，并在目标设备出现任何问题时远程重新安装 RouterOS。

:::danger
切记禁用或严格过滤已创建的规则，以免在每次重启时意外重新安装系统。
:::

### Netinstall 软件包示例 {#netinstall-package-example}

```bash
[admin@MikroTik] /tool/netinstall/add interface=bridge1 keep-old-configuration=no apply-default-configuration=yes auto-reboot=reboot mac-address=01:23:45:67:89:BB extra-packages=wifi-qcom,container version=7.23.1 ip-range=192.168.88.10-192.168.88.20
```

验证缓存的软件包：

```bash
[admin@MikroTik] /tool/netinstall/cache/print 
Columns: PATH, URL, STATUS
#  PATH                                               URL                                                                                STATUS    
0  NetinstallCache/container-7.23.1-arm64.npk  https://upgrade.mikrotik.com/routeros/7.23.1/container-7.23.1-arm64.npk  downloaded
1  NetinstallCache/linux.arm64                 https://upgrade.mikrotik.com/routeros/7.23.1/netinstk/linux.arm64        downloaded
2  NetinstallCache/linux.arm64-uefi            https://upgrade.mikrotik.com/routeros/7.23.1/netinstk/linux.arm64-uefi   downloaded
3  NetinstallCache/wifi-qcom-7.23.1-arm64.npk  https://upgrade.mikrotik.com/routeros/7.23.1/wifi-qcom-7.23.1-arm64.npk  downloaded
```

安装后检查设备状态：

```bash
[admin@MikroTik] /tool/netinstall/devices/print 
Flags: N - NETINSTALL
Columns: MAC-ADDRESS, INTERFACE, STATE, LAST-STATE-UPDATE, EXTRA-PACKAGES, VERSION, ARCH, MODEL, LAST-STATE, AUTO-REBOOT
#   MAC-ADDRESS        INTERFACE  STATE    LAST-STATE-UPDATE  EXTRA-PACKAGES  VERSION    ARCH   MODEL       LAST-STATE        AUTO-REBOOT
0 N 01:23:45:67:89:BB  bridge1    done     58s                container       7.23.1     arm64   L009UiGS   bootp reply sent  reboot     
                                                              wifi-qcom 
```

:::tip
需要其他安装方式？请参阅 [**Windows**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows) 或 [**Linux**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) 的安装说明。
:::
