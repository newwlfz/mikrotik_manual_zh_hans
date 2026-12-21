---
sidebar_key: "hardware/routerboard"
sidebar_position: 10
title: "RouterBOARD"
description: "本页介绍 MikroTik RouterOS 中的 `/system/routerboard` 菜单，提供型号、序列号以及当前固件和可升级固件版本等硬件与固件信息。页面还包含 RouterBOOT 固件升级说明，以及在硬件层面配置启动行为的设置。"
tags:
  - 'routerboard'
  - 'firmware-upgrades'
  - 'settings'
source: https://manual.mikrotik.com/docs/hardware/routerboard
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-21T12:10:42.162Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

在 RouterBOARD 设备上，可通过 `/system/routerboard` 菜单查看基本的硬件和固件信息。

要显示此信息，请运行以下命令：

```ros
/system/routerboard/print
```

```text
       routerboard: yes                                                      
             model: CCR2116-12G-4S+                                                                                                
     serial-number: MT123456789                                              
     firmware-type: al64v3                                                   
  minimum-firmware: 7.8                                                      
  current-firmware: 7.22.2
  upgrade-firmware: 7.22.2                          
```

每个字段在 [CLI 参考](./routerboard.md) 中均有说明。字段取决于设备：部分板卡还会显示 `board-name` 或 `revision`。

## 升级 RouterBOOT {#upgrading-routerboot}

RouterBOOT 升级通常包含对 RouterBOARD 整体运行的细微改进。请保持固件为最新版本。

要检查是否有可用的升级，请比较 `/system/routerboard` 下的 `current-firmware` 和 `upgrade-firmware` 值。如果 `upgrade-firmware` 显示的版本高于 `current-firmware`，则说明有较新版本可供应用。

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

重启后，验证 `current-firmware` 是否与 `upgrade-firmware` 一致。值一致说明升级已应用。

要在 RouterOS 升级后自动应用新的 RouterBOOT，请在 `/system/routerboard/settings` 中设置 `auto-upgrade=yes`。新固件会在再次重启后应用。

## 更改 RouterBOOT 设置 {#change-routerboot-settings}

`/system/routerboard/settings` 保存 RouterBOOT 设置：启动延迟、启动设备、启动协议、CPU 频率等，具体取决于设备。[设备模式](../system-information-and-utilities/device-mode.md)会保护这些设置：除非在设备模式中启用了 `routerboard` 功能，否则更改会失败并提示 `not allowed by device-mode`。只有 `auto-upgrade` 可以在未启用该功能的情况下更改。启用 `routerboard` 功能必须通过物理接触确认：在激活超时时间内按下 reset 或 mode 按钮，或对设备重新通电；随后设备会重启。详情请参阅设备模式页面。

```ros
/system/device-mode/update routerboard=yes
```

## 预启动 etherboot {#preboot-etherboot}

Preboot etherboot 指示 RouterOS 设备在启动常规引导流程（例如 RouterOS）之前，在指定时间内（1 至 30 秒）搜索 Netinstall 服务器。

默认情况下，Etherboot 接受来自任何 BOOTP/DHCP 服务器的地址。要将 preboot etherboot 过程锁定到具有特定 IP 地址的 Netinstall 服务器，请设置 [`preboot-etherboot-server`](../cli-reference/system/routerboard/settings.md#preboot-etherboot-server)。

启用这两个选项后，无需访问 RouterOS 或按下复位按钮，即可远程重新安装设备。

例如：

1. 重启 RouterOS 设备的电源（例如，通过 PoE 交换机或电源控制器）。
2. 设备尝试 Etherboot 并连接到 Netinstall 服务器。
3. 安装完成后，禁用 Netinstall 服务器。
4. 再次重启设备的电源以完成该过程。

Run:

```ros
/system/routerboard/settings/set preboot-etherboot=9s \
    preboot-etherboot-server=192.168.99.100
```

每次重启或断电重启时，设备都会尝试在 9 秒内从 IP 地址为 192.168.99.100 的 Netinstall 服务器获取 IP 地址。如果没有可用的此类服务器，设备将继续执行常规引导流程。

:::warning
如果未指定 `preboot-etherboot-server`，设备会接受来自任意 Netinstall 服务器的 IP 地址，并进入 Etherboot 模式，等待重新安装过程。仅当 RouterBOOT 的 `boot-protocol` 设置为 **dhcp** 时才会使用 DHCP Server（默认值为 **bootp**）。
:::

重新安装 RouterOS 不会影响 RouterBOOT 设置。如果启用了 preboot-etherboot，设备在每次启动时都会继续尝试 Etherboot。

无需访问 RouterOS 即可防止 Etherboot 意外激活：请禁用任何已连接的 Netinstall 或 DHCP Server。

## 受保护的 RouterBOOT {#protected-routerboot}

Protected RouterBOOT 设置通过禁用 Etherboot 并限制对引导加载程序的访问，防止对 RouterOS 设备进行物理访问。

登录后，只能在 RouterOS 中启用或禁用此设置。没有 RouterBOOT 设置可以直接控制它。这些附加选项仅在特定条件下显示。

:::warning
如果在启用 Protected RouterBOOT 时忘记了 RouterOS 管理员密码，则设备将无法恢复，除非执行完整重新格式化。
:::

### 启用后的行为 {#behavior-when-enabled}

当此设置生效时：

- 复位按钮和复位针孔被禁用。
- 无法从串行控制台访问 RouterBOOT 菜单。
- Etherboot（Netinstall）被禁用。
- 只能通过 RouterOS 并使用有效的 admin 密码访问设备。
- 只能在 RouterOS 内部启用或禁用此设置。RouterBOOT 层级不存在相应选项。

:::warning
如果启用 Protected RouterBOOT 后忘记了 RouterOS 密码，**设备将无法通过常规恢复方法恢复**。
:::

### Enable or disable Protected RouterBOOT

启用或更改此设置需要通过按下 reset 或 mode 按钮进行确认。

您有 **60 秒** 的时间确认更改。

启用方法：

```ros
/system/routerboard/settings/set protected-routerboot=enabled
/system/routerboard/settings/print
```

```text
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

要禁用配置，请使用以下命令：

```ros
/system/routerboard/settings/set protected-routerboot=disabled
```

:::warning
如果在超时时间内未按下按钮，则更改不会应用。
:::

### 紧急重新格式化（恢复方法） {#emergency-reformat-recovery-method}

作为应急恢复选项，可在设备上电期间按住复位按钮，按住时间长于 `reformat-hold-button` 且短于 `reformat-hold-button-max`，从而重置设备。

:::danger
极其危险。仅当已完全无法访问设备时才使用。
:::

触发后，将执行以下操作：

- RouterOS、所有文件和配置将被完全且不可逆地擦除（NAND 重新格式化）。
- 所有 RouterBOOT 设置均恢复为默认值。
- 设备重启。
- 由于从 NAND 启动失败，设备会自动进入 Etherboot 模式。需要使用 Netinstall 重新安装 RouterOS。

:::note
在某些 RouterBOARD 设备上，重新格式化可能需要 5 分钟以上。
:::

### LED 指示灯 {#led-indicator}

启用 Protected RouterBOOT 后，LED 每秒闪烁一次，以辅助计时：

- LED 熄灭一秒。
- LED 点亮一秒。

### 对旧版 MikroTik 硬件的支持 {#support-on-older-mikrotik-hardware}

:::warning
本节仅适用于显示下文所述特定错误消息的旧设备。除非该消息要求你修改引导程序，否则请勿修改引导程序。
:::

所有现代 MikroTik 设备均支持 Protected RouterBOOT 设置。但是，如果你使用的旧设备最低固件版本早于 **7.19.3**，在尝试启用该设置时可能会看到以下消息：

> *“'protected routerboot' 功能需要执行 backup-routerboot 升级”*

如果看到此消息，请按照你的 RouterOS 版本执行相应步骤。

#### RouterOS v7 升级步骤 {#routeros-v7-upgrade-steps}

1. 将设备[升级或降级](../getting-started/installation-and-upgrade/upgrade.md#manual-upgrade)至 RouterOS **7.19.3** 这一特定版本。可在 [MikroTik 下载页面](https://mikrotik.com/download)找到该版本。

2. 运行 `/system/routerboard/upgrade` 升级 RouterBOOT 固件，然后重启设备。重启后，请确认 `/system/routerboard/print` 中显示的 **current-firmware** 值与 `/system/resource/print` 中显示的已安装 RouterOS 版本一致，两者均应为 **7.19.3**。

3. 将 [v7 通用包（全架构）](https://box.mikrotik.com/f/991c3e94984c4e18b8d6/?dl=1) 上传到设备并再次重启。此操作会将 **minimum-firmware** 版本更新为 **7.19.3**，这是启用 Protected RouterBOOT 设置所必需的。

4. 完成上述步骤后，即可将设备升级到更高版本的 RouterOS。

#### RouterOS v6 升级步骤 {#routeros-v6-upgrade-steps}

如果设备运行的是 RouterOS **v6** 并出现相同的提示信息，请按上一节中的步骤操作，但有以下不同之处：

- 目标版本：**6.49.7**（而非 7.19.3）
- 使用 [v6 通用软件包（所有架构）](https://box.mikrotik.com/f/b062a26b4bd34c55aa52/?dl=1)（而非 v7 软件包）

## 模式按钮和复位按钮 {#mode-and-reset-buttons}

所有运行 RouterOS 的 MikroTik 设备均支持 **Reset** 按钮的附加选项（`/system/routerboard/reset-button`）。部分 RouterBOARD 设备还配有 **Mode** 按钮（`/system/routerboard/mode-button`），可将其配置为按下时运行自定义脚本。在没有 Mode 按钮（或 WPS 按钮）的设备上，该按钮菜单中的 `print` 不显示任何设置。默认情况下，两个按钮均未配置脚本（`enabled=no`）。

:::warning
由 Mode 或 Reset 按钮触发的脚本以 `ftp`、`reboot`、`read`、`write`、`test` 和 `romon` 策略运行。详情请参阅[脚本权限](../developer-guides/scripting.md#script-permissions)。
:::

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
- RBD53iG-5HacD2HnD (hAP ac³)
- E50UG (hEX)
- L41G-2axD (hAP ax lite)
- L009UiGS-RM, L009UiGS-2HaxD-IN
- cAPGi-5HaxD2HaxD (cAP ax)
- C53UiG+5HPaxD2HPaxD (hAP ax³)
- S53UG+5HaxD2HaxD (Chateau ax)
- H53UiG-5HaxQ2HaxQ (Chateau PRO ax)
- CCR2116-12G-4S+
- RDS2216-2XG-4S+4XS-2XQ

### Mode 按钮基本示例 {#basic-mode-button-example}

以下示例创建一个脚本并将其分配给 Mode 按钮。按下按钮时，一条消息会写入系统日志。

```ros
/system/script/add name=test-mode-button \
    source={:log info message=("mode button pressed");}
/system/routerboard/mode-button/set on-event=test-mode-button \
    enabled=yes
```

### 按住时间选项 {#hold-time-option}

可以配置按钮仅在按住特定时长时触发，时长范围为 0 秒到 1 分钟（默认 `0s..1m`）。以下示例沿用上一个示例中的脚本，当 Mode 按钮被按住 3 到 5 秒时激活该脚本：

```ros
/system/routerboard/mode-button/set on-event=test-mode-button \
    hold-time=3..5 enabled=yes
```

Reset 按钮的配置方式与 Mode 按钮相同，但使用的菜单路径不同：`/system/routerboard/reset-button`。

```ros
/system/script/add name=test-reset-button \
    source={:log info message=("reset button pressed");}
/system/routerboard/reset-button/set on-event=test-reset-button \
    hold-time=0..10 enabled=yes
```

### 使用 Mode 按钮切换 LED 暗色模式 {#toggle-led-dark-mode-with-the-mode-button}

以下脚本在每次按下 Mode 按钮时切换 [LED 暗色模式](./leds.md#turn-off-all-leds-led-dark-mode) 的开启和关闭。在不支持 LED 暗色模式的设备上，脚本会失败并提示 `This feature is not supported on this board!`。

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

### WPS 按钮（D53、C53、S53 和 H53 系列） {#wps-button-d53-c53-s53-and-h53-series}

D53、C53、S53 和 H53 系列的 RouterBOARD 设备配有一个可配置的 **WPS 按钮**。其工作方式与 Mode 和 Reset 按钮相同：按下时会执行脚本。

#### WPS 按钮基本示例 {#basic-wps-button-example}

```ros
/system/script/add name=test-wps-button \
    source={:log info message=("wps button pressed");}
/system/routerboard/wps-button/set on-event=test-wps-button \
    hold-time=0..10 enabled=yes
```

#### 使用 WPS 按钮或 Mode 按钮触发 WPS 配对 {#trigger-wps-pairing-with-the-wps-button-or-mode-button}

以下脚本会在所有处于活动状态的 Wi-Fi 接入点接口上启动 WPS 按钮配对。可将其分配给 WPS 按钮、Mode 按钮，或同时分配给两者。

```ros
/system/script/add name=wps-accept source={
    :foreach iface in=[/interface/wifi/find where (configuration.mode="ap" && disabled=no)] do={
        /interface/wifi/wps-push-button $iface;
    }
}

/system/routerboard/wps-button/set enabled=yes on-event=wps-accept
/system/routerboard/mode-button/set enabled=yes on-event=wps-accept
```
