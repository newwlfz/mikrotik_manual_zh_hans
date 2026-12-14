---
title: "RouterBOARD"
description: "本页介绍 MikroTik RouterOS 中的 `/system/routerboard` 菜单，提供型号、序列号以及当前固件和可升级固件版本等硬件与固件信息。页面还包含 RouterBOOT 固件升级说明，以及在硬件层面配置启动行为的设置。"
tags:
  - 'routerboard'
  - 'firmware-upgrades'
  - 'settings'
source: https://manual.mikrotik.com/docs/7.24/hardware/routerboard
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T02:22:59.878Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

在 RouterBOARD 设备上，可通过 `/system/routerboard` 菜单查看基本的硬件和固件信息。

要显示此信息，请运行以下命令：

```ros
[admin@demo.mt.lv] /system/routerboard/print 
       routerboard: yes                                                      
             model: CCR2116-12G-4S+                                                                                                
     serial-number: MT123456789                                              
     firmware-type: al64v3                                                   
  factory-firmware: 7.8                                                      
  current-firmware: 7.22.2
  upgrade-firmware: 7.22.2                          
```

输出包含以下详细信息：

## 属性 {#properties}

**只读属性：**

| 属性 | 说明 |
| :-- | :-- |
| **routerboard** (*yes \| no*) | 指示设备是否为 RouterBOARD 设备。 |
| **model** (*string*) | RouterBOARD 型号。 |
| **serial-number** (*string*) | 设备的唯一序列号。 |
| **firmware-type** (*string*) | 设备使用的引导程序固件类型。 |
| **factory-firmware** (*string*) | 出厂时安装的固件版本。 |
| **current-firmware** (*string*) | 当前使用的 RouterBOOT 引导程序版本。请勿将其与 RouterOS 操作系统版本混淆。 |
| **upgrade-firmware** (*string*) | RouterOS 升级可能包含新的 RouterBOOT 版本文件，但必须手动应用。此行指示是否在设备上发现新的 RouterBOOT 文件。该文件可能包含在最近的 RouterOS 升级中，也可能作为 FWF 文件手动上传。在这两种情况下，此处显示的都是可用的最新版本。 |

## 升级 RouterBOOT {#upgrading-routerboot}

RouterBOOT 升级通常包含对 RouterBOARD 整体运行的少量改进。建议保持固件为最新版本。

如需检查是否有可用升级，请比较 `/system/routerboard` 下的 **current-firmware** 和 **upgrade-firmware** 值。如果 **upgrade-firmware** 显示的版本高于 **current-firmware**，则说明有较新版本可供应用。

### 升级步骤 {#upgrade-steps}

1. 运行升级命令：

   ```ros
   [admin@mikrotik] /system/routerboard> upgrade
   Do you really want to upgrade firmware? [y/n]
   y
   echo: system,info,critical Firmware upgraded successfully, please reboot for changes to take effect!
   ```

2. 出现提示时，输入 **y** 以确认。

3. 重启设备以应用更改：

   ```ros
   /system/reboot
   ```

重启后，确认 **current-firmware** 与 **upgrade-firmware** 一致，即表示升级已成功应用。

## 设置 {#settings}

**路径：** `/system/routerboard/settings`

该子菜单用于配置 RouterBOOT 固件设置，这些设置控制设备在硬件层面的启动与运行。

```ros
[admin@MikroTik] /system/routerboard/settings> print 
              auto-upgrade: no
                 baud-rate: 115200
                boot-delay: 2s
            enter-setup-on: any-key
               boot-device: nand-if-fail-then-ethernet
         preboot-etherboot: disabled
             cpu-frequency: 1200MHz
          memory-frequency: 1066DDR
             boot-protocol: bootp
       enable-jumper-reset: yes
       force-backup-booter: no
               silent-boot: yes
      protected-routerboot: disabled
      reformat-hold-button: 20s
  reformat-hold-button-max: 10m
```

:::warning
从 RouterOS 7.17 版本开始，device-mode 设置会限制双启动设备的 SwOS/RouterOS 切换。要启用此功能，请运行：
`/system/device-mode/update routerboard=yes`
:::

### 属性参考 {#property-reference}

| 属性 | 描述 |
| :--- | :--- |
| **auto-upgrade**（*yes \| no*；默认：**no**） | 是否在 RouterOS 升级后自动升级固件。最新固件将在额外重启一次后应用。 |
| **baud-rate**（*integer*；默认：**115200**） | 如果已安装，选择板载 RS232 的速度（单位为 bit/s）。选择 Off 选项可禁用串行接口。 |
| **boot-delay**（*time*；默认：**2s**） | 启动时等待按键的时间。 |
| **boot-device**（*nand-if-fail-then-ethernet ...*；默认：**nand-if-fail-then-ethernet**） | 选择 RouterBOOT 加载操作系统的方式：<br/><br/>- <strong>ethernet</strong> — 以 Etherboot 模式启动设备；<br/>- <strong>flash-boot</strong> — 启动时启用 Flashfig 模式。在配置成功更改后，或任何用户登录板卡后，该设置将恢复为 NAND；<br/>- <strong>flash-boot-once-then-nand</strong> — 仅在单次启动时启用 Flashfig 模式，之后重置为 nand-if-fail-then-ethernet；<br/>- <strong>nand-if-fail-then-ethernet</strong> — 从 NAND 启动 RouterOS，如果 RouterOS 无法启动，则自动进入 Etherboot。这是开箱即用设备的默认模式；<br/>- <strong>nand-only</strong> — 从 NAND 启动 RouterOS；<br/>- <strong>try-ethernet-once-then-nand</strong> — 以 Etherboot 模式启动设备一次，如果没有可用的服务器，则直接从 NAND 或设备正在使用的存储类型启动。<br/><br/><strong>重要：</strong>注意<br/>Etherboot 模式是 MikroTik 设备的一种特殊状态，允许您使用 Netinstall 重新安装设备。<br/>根据所使用的设备，有多种方法可以使设备进入 Etherboot 模式：<br/>1. 按住 Reset 按钮并给设备上电（等待“USR”LED 闪烁，然后稳定为“On”，当“USR”LED 变为“Off”时松开 Reset 按钮）—— 设备将以 bootp 模式启动，以便使用 Netinstall 重新安装 RouterOS。<br/>2. 使用串口控制台，在设备启动时持续按键盘上的 CTRL+E，直到设备显示正在尝试 bootp 协议。<br/>3. 使用串口控制台，在设备启动时按任意键，依次选择“o”、“1”和“x”。 |
| **boot-os**（*router-os \| swos*；默认：**router-os**） | 更改 CRS3xx 系列交换机的启动操作系统。 |
| **boot-protocol**（*bootp \| dhcp ...*；默认：**bootp**） | 要使用的启动协议：<br/><br/>- <strong>bootp</strong> — 启动 RouterOS 的默认选项；<br/>- <strong>dhcp</strong> — 用于 OpenWRT，也可能用于其他操作系统。 |
| **cpu-frequency**（*取决于型号*；默认：**取决于型号**） | 该选项用于更改设备的 CPU 频率。可用值取决于型号，要查看可用选项，请在此提示符下按键盘上的 [?] 按钮（RouterOS 版本 6）或 [F1] 按钮（RouterOS 版本 7）。 |
| **cpu-mode**（*power-save \| regular*；默认：**power-save**） | 是否在 HLT 指令中进入 CPU 挂起模式。大多数操作系统在 CPU 空闲周期使用 HLT 指令。当 CPU 处于挂起模式时功耗更低，但在低温环境下建议选择 regular 模式，这样系统整体温度会更高。 |
| **enable-jumper-reset**（*yes \| no*；默认：**yes**） | 禁用此项可避免因板载跳线而意外重置设置。 |
| **enter-setup-on**（*any-key \| delete-key*；默认：**any-key**） | 在启动延迟期间，按哪个键会使 BIOS 进入配置模式。当串口控制台在启动过程中打印符号并自行进入 RouterBOOT 菜单时，该选项很有用。请注意，在某些串口终端程序中无法使用 Delete 键进入设置，此时可以尝试使用 Backspace 键。 |
| **force-backup-booter**（*yes \| no*；默认：**no**） | 是否使用备用 RouterBOOT。仅在主加载器已损坏且无法修复时有用。这样您就不必按住 Reset 按钮启动设备（那样会加载备用加载器），而可以用此设置让每次启动都加载它：<br/><br/>- <strong>yes</strong> — 始终使用备用加载器；<br/>- <strong>no</strong> — 使用主启动器。 |
| **init-delay**（*timeout interval 0s..9s*；默认：） | 仅用于 RB9xx 系列设备上的 mPCIe 调制解调器。如果调制解调器在软重启后无法被识别，可能需要在 USB 端口初始化之前增加延迟。 |
| **memory-frequency**（*取决于型号*；默认：**取决于型号**） | 该选项用于更改设备的内存频率。可用值取决于型号，要查看可用选项，请在此提示符下按键盘上的 [?] 按钮（RouterOS 版本 6）或 [F1] 按钮（RouterOS 版本 7）。 |
| **memory-data-rate**（*取决于型号*；默认：**取决于型号**） | 该选项用于更改设备的内存数据速率。可用值取决于型号，要查看可用选项，请在此提示符下按键盘上的 [?] 按钮（RouterOS 版本 6）或 [F1] 按钮（RouterOS 版本 7）。 |
| **preboot-etherboot**（*timeout interval 1s..30s*；默认：**disabled**） | 启用预启动 etherboot，它会在常规启动设备之前运行。其工作方式与 boot-device=etherboot 相同，但带有额外的超时值。如果在超时前未从 Netinstall 服务器收到 IP 地址，则将开始常规启动过程。<br/><br/><strong>重要：</strong>注意<br/>preboot-etherboot 配置存储在 BIOS 中，将 RouterOS 降级到旧版本不会禁用它。可以从 RouterOS 菜单禁用此功能，或通过重置 BIOS 禁用。<br/>由于 etherboot 会接受来自任何 BOOTP/DHCP 服务器的 IP 地址，请使用 preboot-etherboot-server，以便仅在从指定 Netinstall 服务器收到地址时才启动 etherboot。 |
| **preboot-etherboot-server**（*IP address, any*；默认：**any**） | 设置 preboot-etherboot 仅接受来自指定 Netinstall 服务器 IP 地址的 IP 地址。启用此功能可防止来自其他 BOOTP/DHCP 服务器的意外 etherboot。 |
| **regulatory-domain-ce**（*yes \| no*；默认：**no**） | 为高天线增益设备启用超低发射功率（需要重启）。 |
| **silent-boot**（*yes \| no*；默认：**no**） | 该选项禁用启动时的蜂鸣声：<br/><br/>- <strong>yes</strong> — 启动时无蜂鸣声（不会禁用 RouterOS 的 beep 命令）；<br/>- <strong>no</strong> — 正常的启动提示音。 |
| **disable-pci**（*yes \| no*；默认：**no**） | 针对采用 MT7621 芯片的设备的特定设置。允许禁用 PCI。 |
| **preferred-architecture**（*arm32 \| arm64*；默认：**arm32**） | 针对 L009 设备的特定设置。允许将设备更新为使用 ARM64 架构。 |
| **etherboot-port**（*interface*；默认：） | 允许选择 Etherboot/Netinstall 接口，仅适用于 CRS520、CRS804、CRS812。默认端口取决于型号。 |
| **gpio-function**（*port*；默认：**serial1**） | 针对 M33 设备的特定设置。默认情况下，引脚 12、13、15、16 配置为第二个“serial1”端口使用，可以在 `/iot/gpio/digital` 菜单中将其重新分配为 GPIO 用途。 |

:::danger
对 CPU 或内存进行超频不在保修范围内。如果怀疑性能问题是由超频引起的，请在联系支持之前将两个频率都恢复到标称值。
:::

## 预启动 Etherboot {#preboot-etherboot}

**preboot-etherboot** 是一项功能，指示 RouterOS 设备在每次启动时、在开始常规启动过程（例如 RouterOS）之前，在指定的时间内搜索 Netinstall 服务器。该功能对远程重装特别有用，因为它允许设备在每次启动时尝试 Etherboot。

**preboot-etherboot-server** 指定 preboot-etherboot 过程仅应从具有特定 IP 地址的 Netinstall 服务器接受 IP 地址。默认情况下，Etherboot 会接受来自任何 BOOTP/DHCP 服务器的地址。通过该设置，可将其限制为特定的 Netinstall 服务器，从而无需将设备从网络中移除即可重新安装。

## 远程重新安装 {#remote-reinstallation}

当两项功能均启用时，无需访问 RouterOS 或使用重置按钮，即可远程重新安装设备。

例如，要启动远程重新安装：

1. 对 RouterOS 设备断电后重新上电（例如使用 PoE 交换机或电源控制器）。
2. 设备尝试进行 Etherboot，并连接到 Netinstall 服务器。
3. 安装完成后，禁用 Netinstall 服务器。
4. 再次对设备断电后重新上电，以完成该过程。

## 要求 {#requirements}

要启用 **preboot-etherboot** 和 **preboot-etherboot-server**：

1. 安装 RouterOS 7.9 或更高版本。
2. 升级 RouterBOOT：

要启用该功能，请运行：

```ros
/system/routerboard/settings/set preboot-etherboot=9s preboot-etherboot-server=10.10.10.100
```

每次重启或重新上电时，设备将尝试在 **9 秒**内从 IP 为 **10.10.10.100** 的 Netinstall 服务器获取 IP 地址。如果此类服务器不可用，设备将继续正常启动流程。

:::warning
如果未指定 **preboot-etherboot-server**，设备将接受来自任何 Netinstall 服务器的 IP 地址并进入 Etherboot 模式，等待重新安装过程。仅当 RouterBOOT 的 **boot-protocol** 设置为 **dhcp**（默认值为 **bootp**）时，才会使用 DHCP 服务器。
:::

RouterOS 重新安装不会影响 BIOS 设置。如果启用 preboot-etherboot，设备将在每次启动时继续尝试进入 Etherboot。

若无法访问 RouterOS，为避免意外激活 Etherboot，请禁用所有已连接的 Netinstall 或 DHCP 服务器。

## 受保护的 RouterBOOT {#protected-routerboot}

Protected RouterBOOT 功能通过禁用 Etherboot 并限制对引导加载程序的访问，保护 RouterOS 设备免受物理访问。

该功能只能在登录后于 RouterOS 中启用或禁用。没有可直接控制该功能的 RouterBOOT 设置。这些附加选项仅在特定条件下出现。

:::warning
如果在启用 Protected RouterBOOT 时忘记了 RouterOS 管理员密码，则设备将无法恢复，除非执行完整重新格式化。
:::

## 启用后的行为 {#behavior-when-enabled}

当此功能生效时：

- 复位按钮和复位针孔被禁用。
- 无法通过串口控制台访问 RouterBOOT 菜单。
- Etherboot（Netinstall）被禁用。
- 只能通过 RouterOS 并使用有效的管理员密码访问设备。
- 此设置只能在 RouterOS 中启用或禁用（不存在 RouterBOOT 级别的选项）。

:::warning
如果启用 Protected RouterBOOT 并忘记 RouterOS 密码，**设备将无法**通过常规方式恢复。
:::

## Enabling or Disabling

从 RouterOS v7 开始，启用或修改此功能需要按复位按钮或模式按钮进行确认。

您有 **60 秒** 的时间确认更改。

### Enable (Example)

```ros
[admin@450] > /system/routerboard/settings/set protected-routerboot=enabled
[admin@450] > /system/routerboard/settings/print
                        ;;; press button within 60 seconds to confirm
                            protected routerboot enable
              auto-upgrade: no
                 baud-rate: 115200
                boot-delay: 2s
            enter-setup-on: any-key
               boot-device: nand-if-fail-then-ethernet
             cpu-frequency: auto
             boot-protocol: bootp
       enable-jumper-reset: yes
       force-backup-booter: no
               silent-boot: yes
      protected-routerboot: enabled
      reformat-hold-button: 20s
  reformat-hold-button-max: 10m
```

### 禁用（示例） {#disable-example}

```ros
/system/routerboard/settings/set protected-routerboot=disabled
```

:::warning
如果在超时时间内未按下按钮，则更改不会应用。
:::

## 紧急重新格式化（恢复方法） {#emergency-reformat-recovery-method}

作为应急恢复选项，可以在设备上电期间按住复位按钮，按住时间长于 reformat-hold-button 时间但短于 reformat-hold-button-max，从而重置设备。

:::danger
极其危险。仅当已完全无法访问设备时才使用。
:::

触发后，将执行以下操作：

- RouterOS、所有文件和配置将被彻底且不可逆地擦除（NAND 重新格式化）。
- 所有 RouterBOOT 设置都将重置为默认值。
- 设备将重启。
- 由于从 NAND 启动失败，设备会自动进入 Etherboot 模式
必须使用 Netinstall 重新安装 RouterOS。

:::note
在某些 RouterBOARD 设备上，重新格式化可能需要 5 分钟以上。
:::

### 属性参考 {#property-reference-1}

| 属性 | 说明 |
| :--- | :--- |
| **protected-routerboot**（*enabled \| disabled*；默认值：**disabled**） | 禁用通过串口控制台访问 RouterBOOT 配置，并阻止复位按钮更改启动模式（Netinstall 将被禁用）。只有使用具有管理权限的已知 RouterOS 用户账户才能访问 RouterOS。此设置只能从 RouterOS 内部禁用。如果 RouterOS 密码丢失，则需使用复位按钮计时操作流程对设备进行完整重新格式化才能恢复。<br/><br/>- <strong>enabled</strong> — 安全模式。仅有效的管理员级用户可访问 RouterOS。串口输入将被忽略。Etherboot 已禁用，且无法更改 RouterBOOT 设置。<br/>- <strong>disabled</strong> — 正常运行。可通过串口控制台访问 RouterBOOT 设置，并可使用复位按钮进入 Netinstall 模式。 |
| **reformat-hold-button**（*5s..300s*；默认值：**20s**） | 定义开机时按住复位按钮以触发设备完整重新格式化所需的最短时间。按住时间必须长于该值，但短于 <code>reformat-hold-button-max</code>。触发后，设备将执行完整的重置操作：<br/><br/>- RouterOS、所有文件和配置将被永久擦除（NAND 重新格式化）。<br/>- 所有 RouterBOOT 设置将恢复为默认值。<br/>- 设备将重新启动。<br/>- 由于 NAND 启动失败，设备将自动进入 Etherboot。<br/>- 需要 Netinstall 才能重新安装 RouterOS。<br/><br/>⚠️ <strong>警告：</strong>这是极其危险的操作，仅应在所有其他访问方式均不可用时使用。在某些 RouterBOARD 设备上，重新格式化过程可能耗时超过 5 分钟。完成后，设备即可用于 Netinstall。 |
| **reformat-hold-button-max**（*15s..600s*；默认值：**10m**） | 定义在触发重新格式化期间按住复位按钮所允许的最长时间。与 `reformat-hold-button` 配合使用可形成精确的时间窗口。例如，设置 `reformat-hold-button=60s` 和 `reformat-hold-button-max=65s` 后，按钮必须严格按住 60 至 65 秒。这样可以提高安全性，使意外重置或靠猜测进行的重置几乎不可能发生。在 RouterBOOT 3.38.3 中引入。 |

### LED 指示灯 {#led-indicator}

启用 Protected RouterBOOT 后，LED 每秒闪烁一次，以辅助计时：

- LED 熄灭一秒
- LED 点亮一秒

### 旧款 MikroTik 硬件上的支持 {#support-on-older-mikrotik-hardware}

> **重要：** 本节仅适用于显示下文所述特定错误消息的较旧设备。除非该消息要求，否则请勿修改引导程序。

所有新款 MikroTik 设备均支持 Protected RouterBOOT 功能。但是，如果您使用的较旧设备出厂固件版本低于 **7.19.3**，在尝试启用该功能时可能会看到以下消息：

> *“'protected routerboot' 功能需要执行 backup-routerboot 升级”*

如果看到此消息，请按以下步骤操作。

### RouterOS v7 — 升级步骤 {#routeros-v7--upgrade-steps}

1. 将设备[升级或降级](/docs/getting-started/installation-and-upgrade/upgrade#manual-upgrade)至 RouterOS **7.19.3** 这一特定版本。可在 [MikroTik 下载页面](https://mikrotik.com/download)找到该版本。

2. 运行 `/system/routerboard/upgrade` 升级 RouterBOOT 固件，然后重启设备。重启后，请确认 `/system/routerboard/print` 中显示的 **current-firmware** 值与 `/system/resource/print` 中显示的已安装 RouterOS 版本一致，两者均应为 **7.19.3**。

3. 将 [v7 通用安装包（所有架构）](https://box.mikrotik.com/f/991c3e94984c4e18b8d6/?dl=1) 上传到设备，然后再次重启。这会将 **factory-firmware** 版本更新为 **7.19.3**，这是启用 Protected RouterBOOT 功能所必需的。

4. 上述步骤完成后，即可将设备升级到较新的 RouterOS 版本。

### RouterOS v6 — 升级步骤 {#routeros-v6--upgrade-steps}

如果设备运行的是 RouterOS **v6**，并且遇到相同的提示信息，请按照上述步骤操作，区别如下：

- 目标版本：**6.49.7**（而非 7.19.3）
- 使用 [v6 通用软件包（所有架构）](https://box.mikrotik.com/f/b062a26b4bd34c55aa52/?dl=1)（而非 v7 软件包）

## Mode 和 Reset 按钮 {#mode-and-reset-buttons}

所有运行 RouterOS 的 MikroTik 设备均支持 **Reset** 按钮的附加功能。部分 RouterBOARD 设备还带有 **Mode** 按钮，可配置为在按下时运行自定义脚本。

:::warning
由 Mode 或 Reset 按钮触发的脚本以 `ftp`、`reboot`、`read`、`write`、`test` 和 `romon` 策略运行。详情请参阅[脚本权限](/docs/developer-guides/scripting#script-permissions)。
:::

---

### 支持的设备（Mode 按钮） {#supported-devices-mode-button}

以下设备支持 Mode 按钮：

- RBcAP-2nD (cAP)
- RBcAPGi-5acD2nD (cAP ac)
- RBwsAP5Hac2nD (wsAP ac lite)
- RB750Gr3 (hEX)
- RB760iGS (hEX S)
- RB912R-2nD (LtAP mini, LtAP mini LTE/4G kit)
- RBD52G-5HacD2HnD (hAP ac²)
- RBLHGR (LHG LTE/4G kit)
- RBSXTR (SXT LTE/4G kit)
- CRS328-4C-20S-4S+RM
- CRS328-24P-4S+RM
- CCR1016-12G r2
- CCR1016-12S-1S+ r2
- CCR1036-12G-4S r2
- CCR1036-8G-2S+ r2
- RBD53G-5HacD2HnD (Chateau)
- RBD53GR-5HacD2HnD (hAP ac³)
- E50UG (hEX)
- L41G-2axD (hAP ax lite)
- L009UiGS-RM, L009UiGS-2HaxD-IN
- cAPGi-5HaxD2HaxD (cAP ax)
- C53UiG+5HPaxD2HPaxD (hAP ax³)
- S53UG+5HaxD2HaxD (Chateau ax)
- H53UiG-5HaxQ2HaxQ (Chateau PRO ax)
- CCR2116-12G-4S+
- RDS2216-2XG-4S+4XS-2XQ

---

### 配置属性 {#configuration-properties}

| 属性 | 说明 |
| :--- | :--- |
| **enabled**（*no \| yes*；默认值：**no**） | 启用或禁用按钮功能。 |
| **hold-time**（*时间间隔 Min..Max*；默认值：—） | 仅当按钮按住的时长在指定范围内时，才触发按钮操作。`Min` 和 `Max` 均接受从 `0s` 到 `1m` 的值。*（自 RouterOS 6.47beta60 及更高版本起可用。）* |
| **on-event**（*字符串*；默认值：—） | 按下按钮时要运行的脚本名称。该脚本必须在 [Script](/docs/developer-guides/scripting) 菜单中创建并命名。 |

:::info
Mode、Reset 和 WPS 按钮的 on-event 脚本使用 `read,write,reboot,ftp,romon,test` 权限执行。
:::

---

### Mode 按钮基本示例 {#basic-mode-button-example}

以下示例创建一个脚本并将其分配给 Mode 按钮。按下按钮时，一条消息会写入系统日志。

```ros
/system/script/add name=test-mode-button source={:log info message=("mode button pressed");}
/system/routerboard/mode-button/set on-event=test-mode-button enabled=yes
```

---

### 使用 Hold-Time 选项（RouterOS 6.47 及更高版本） {#using-the-hold-time-option-routeros-647-and-later}

:::info
`hold-time` 选项和扩展的 Reset 按钮功能在 RouterOS 6.47 中引入。
:::

可将按钮配置为仅在按住指定时长时触发。下例在 Mode 按钮按住 3 至 5 秒时激活脚本：

```ros
/system/script/add name=test-mode-button source={:log info message=("mode button pressed");}
/system/routerboard/mode-button/set on-event=test-mode-button hold-time=3..5 enabled=yes
```

---

### Reset 按钮配置 {#reset-button-configuration}

Reset 按钮的配置方式与 Mode 按钮相同，但使用的菜单路径不同：`/system/routerboard/reset-button`。

```ros
/system/script/add name=test-reset-button source={:log info message=("reset button pressed");}
/system/routerboard/reset-button/set on-event=test-reset-button hold-time=0..10 enabled=yes
```

---

### 示例：使用 Mode 按钮切换 LED 深色模式 {#example-toggle-led-dark-mode-with-the-mode-button}

以下脚本在每次按下 Mode 按钮时切换 [LED 深色模式](/docs/hardware/leds#led-settings) 的开启与关闭：

```ros
/system/script/add name=dark-mode source={
   :if ([system leds settings get all-leds-off] = "never") do={
      /system/leds/settings/set all-leds-off=immediate
   } else={
      /system/leds/settings/set all-leds-off=never
   }
}
/system/routerboard/mode-button/set enabled=yes on-event=dark-mode
```

---

### WPS 按钮（D53、C53、S53 和 H53 系列） {#wps-button-d53-c53-s53-and-h53-series}

D53、C53、S53 和 H53 系列的 RouterBoards 配备可配置的 **WPS 按钮**。其工作方式与 Mode 和 Reset 按钮相同：按下时执行脚本。

**WPS 按钮基本示例：**

```ros
/system/script/add name=test-wps-button source={:log info message=("wps button pressed");}
/system/routerboard/wps-button/set on-event=test-wps-button hold-time=0..10 enabled=yes
```

**通过 WPS 按钮或 Mode 按钮触发 WPS 配对：**

以下脚本会在所有活动 Wi-Fi 接入点接口上启动 WPS 按键配对。您可以将其分配给 WPS 按钮或 Mode 按钮（也可以同时分配给两者）。

```ros
/system/script/add name=wps-accept source={
    :foreach iface in=[/interface/wifi/find where (configuration.mode="ap" && disabled=no)] do={
        /interface/wifi/wps-push-button $iface;
    }
}

/system/routerboard/wps-button/set enabled=yes on-event=wps-accept
/system/routerboard/mode-button/set enabled=yes on-event=wps-accept
```
