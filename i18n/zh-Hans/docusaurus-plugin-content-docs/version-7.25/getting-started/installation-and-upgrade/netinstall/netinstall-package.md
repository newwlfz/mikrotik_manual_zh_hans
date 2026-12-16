---
title: "Netinstall package"
description: 'This page documents the RouterOS Netinstall package, which allows reinstalling RouterOS on MikroTik devices remotely from another router running RouterOS 7.24beta1 or newer, covering prerequisites, the /tool/netinstall menus and parameters, caching, and a Preboot Etherboot recovery use case.'
tags:
  - 'netinstall'
source: https://manual.mikrotik.com/docs/7.25/getting-started/installation-and-upgrade/netinstall/netinstall-package
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T06:00:35.220Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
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
| **allow-etherboot** （yes / no；默认：**yes**） | 允许所选接口上的 BOOTP 请求。设置为 no 时，将忽略该设备。 |
| **allow-flashfig** （yes / no；默认：**yes**） | 启用 [FlashFig](/docs/management-tools/flashfig) 功能 |
| **apply-default-configuration** （yes / no；默认：**no**） | 启用后，设备将在安装并重新启动后应用默认配置脚本。详情请参阅 `/system/default-configuration/script/print`。 |
| **auto-reboot** （none / reboot / shutdown；默认：**reboot**） | 定义设备安装成功后执行的操作。 |
| **etherboot-image** | 可选择之前已缓存的软件包进行安装。 |
| **etherboot-image-arch** | 指定 etherboot 镜像所需的 CPU 架构。其他架构的请求将被忽略。如果未指定，将使用检测到的架构。 |
| **extra-packages** | 可添加要与 `system` 软件包一同安装的额外软件包。`routeros` 软件包默认安装。 |
| **install-once** （yes / no；默认：**yes**） | 限制每次 Netinstall 运行仅安装一次。该工具会记录成功安装设备的 **MAC addresses**，并在当前会话期间忽略同一 **MAC address** 的后续 **BOOTP** 请求。 |
| **interface** | 指定 **Netinstall server** 的网络接口。 |
| **ip-range** | 自定义 Netinstall 过程中使用的 **BOOTP** ip-range。 |
| **keep-old-configuration** （yes / no；默认：**yes**） | 使 Netinstall 在安装后读取并恢复设备核心配置（/export；/users）。该选项不保留用户文件、Container 或类似数据。 |
| **mac-address** | 指定允许安装的 MAC 地址。指定后，其他所有 BOOTP 请求将被忽略。 |
| **mode-file** | 与 `Mode script` 类似。指定一个一次性自定义脚本，该脚本在安装后设备首次启动时运行。使用该脚本在设备部署期间配置 **device‑mode**、**protected‑routerboot** 和其他设置。模式脚本在任何自定义或默认配置脚本之前执行。完成后，该脚本将从设备中自动删除。如果该脚本修改了 device-mode，设备将在执行后立即重新启动。**该功能需要 RouterOS 和 Netinstall 7.22 或更高版本。** |
| **place-before** | 在现有规则之前插入规则 |
| **remove-branding** （yes / no；默认：**no**） | 删除设备上当前已安装的品牌软件包。如果未指定，将保留品牌软件包。出厂时安装的品牌软件包无法删除，且始终保留。 |
| **script-file** | 允许在安装期间将自定义默认配置脚本安装到设备上。该脚本将替换 RouterOS 提供的默认配置脚本。详情请参阅 `/system/default-configuration/custom-script/print`。RouterOS 更新期间将保留该脚本，并在后续配置重置后使用，直至设备使用新脚本重新安装，或该脚本被删除。 |
| **version** | 指定要安装的 RouterOS 版本。如果未设置 **Version** 参数，**Netinstall** 将安装 **Netinstall server** 上当前所选 `Check for Updates` 渠道中可用的最新 RouterOS 版本。 |
| **wait** （yes / no；默认：**no**） | 使设备保持 etherboot 状态，并等待用户命令开始安装。 |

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

The **Netinstall package** can be used within the [Preboot Etherboot](/docs/hardware/routerboard#preboot-etherboot) for the scenario when one of the MikroTik routers with a Netinstall package installed is dedicated for remote recovery purposes.
Set the `preboot-etherboot-server=ip_address` of the Netinstall server and reinstall the RouterOS remotely in case of any issues with a target device.
When using `preboot-etherboot-server`, configure an appropriate **IP range** on the Netinstall server to handle the Etherboot requests.

:::danger
Remember to disable or strictly filter the rules created not to unintentionally reinstall the system on each reboot.
:::

### Netinstall package Example

```bash
[admin@MikroTik] /tool/netinstall/add interface=bridge1 keep-old-configuration=no apply-default-configuration=yes auto-reboot=reboot mac-address=01:23:45:67:89:BB extra-packages=wifi-qcom,container version=7.23.1 ip-range=192.168.88.10-192.168.88.20
```

Verify the cached packages:

```bash
[admin@MikroTik] /tool/netinstall/cache/print 
Columns: PATH, URL, STATUS
#  PATH                                               URL                                                                                STATUS    
0  NetinstallCache/container-7.23.1-arm64.npk  https://upgrade.mikrotik.com/routeros/7.23.1/container-7.23.1-arm64.npk  downloaded
1  NetinstallCache/linux.arm64                 https://upgrade.mikrotik.com/routeros/7.23.1/netinstk/linux.arm64        downloaded
2  NetinstallCache/linux.arm64-uefi            https://upgrade.mikrotik.com/routeros/7.23.1/netinstk/linux.arm64-uefi   downloaded
3  NetinstallCache/wifi-qcom-7.23.1-arm64.npk  https://upgrade.mikrotik.com/routeros/7.23.1/wifi-qcom-7.23.1-arm64.npk  downloaded
```

Check the device state after installation:

```bash
[admin@MikroTik] /tool/netinstall/devices/print 
Flags: N - NETINSTALL
Columns: MAC-ADDRESS, INTERFACE, STATE, LAST-STATE-UPDATE, EXTRA-PACKAGES, VERSION, ARCH, MODEL, LAST-STATE, AUTO-REBOOT
#   MAC-ADDRESS        INTERFACE  STATE    LAST-STATE-UPDATE  EXTRA-PACKAGES  VERSION    ARCH   MODEL       LAST-STATE        AUTO-REBOOT
0 N 01:23:45:67:89:BB  bridge1    done     58s                container       7.23.1     arm64   L009UiGS   bootp reply sent  reboot     
                                                              wifi-qcom 
```

### Netinstall package FlashFig Example

The Netinstall package includes FlashFig functionality, making the batch configuration process much simpler.
A common setup uses a PoE switch with bridged ports.

:::warning
Set the bridge `protocol-mode=none` or `/interface/bridge/port set 0,1... edge=yes`.
:::

The physical setup:

- Connect the **Netinstall server** (Router1, ether2) to a port on the PoE switch.
- Connect the **target device** to another port on the same PoE switch.

```bash
[admin@MikroTik] /tool/netinstall/devices/print 
Flags: F - FLASHFIG
Columns: MAC-ADDRESS, INTERFACE, STATE, LAST-STATE-UPDATE, MODEL, AUTO-REBOOT
#   MAC-ADDRESS        INTERFACE  STATE                  LAST-STATE-UPDATE  MODEL   AUTO-REBOOT
0 F 01:23:45:67:89:BB  ether2     done, won't reinstall  21s                952-hb  reboot 
```

:::tip
Looking for a different installation method? See the [**Windows**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-windows) or [**Linux**](/docs/getting-started/installation-and-upgrade/netinstall/netinstall-linux) instructions.
:::
