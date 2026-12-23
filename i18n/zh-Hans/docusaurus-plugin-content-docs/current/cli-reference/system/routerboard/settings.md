---
sidebar_key: "cli-reference/system/routerboard/settings"
sidebar_position: 3
title: "settings"
source: https://manual.mikrotik.com/docs/cli-reference/system/routerboard/settings
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:59:26.821Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## system/routerboard/settings 
**Conditions:** !i386
**类型：** Settings Directory

该子菜单用于配置 RouterBOOT 固件设置。这些设置控制设备在硬件层面的启动和运行方式。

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

:::info
Device-mode 会保护以下设置：除非在 device-mode 中启用了 `routerboard` 功能，否则更改会失败并提示 `not allowed by device-mode`；只有 `auto-upgrade` 可以在未启用该功能的情况下更改。device-mode 设置还会限制双启动设备的 SwOS/RouterOS 切换。启用该功能，请运行：
`/system/device-mode/update routerboard=yes`
:::

:::danger
对 CPU 或内存进行超频不在保修范围内。如果怀疑超频导致性能问题，请在联系支持前将两个频率恢复为标称值。
:::

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="auto-upgrade" typ="bool">是否在 RouterOS 升级后自动升级固件。最新固件将在额外重启后应用。设备模式不会阻止此设置。默认：`no`。</ArgTableRow>
<ArgTableRow arg="baud-rate" typ="enum (115200 | 57600 | 38400 | 19200 | 9600 | 4800 | 2400 | 1200) { 115200:0, 57600:1, 38400:2, 19200:3, 9600:4, 4800:5, 2400:6, 1200:7 }">如果已安装板载 RS232，选择其速度（单位为 bit/s）。**off** 选项禁用串行接口。</ArgTableRow>
<ArgTableRow arg="boot-delay" typ="time">启动时等待按键的时间。</ArgTableRow>
<ArgTableRow arg="init-delay" typ="time">仅用于 RB9xx 系列设备上的 mPCIe 调制解调器。如果软重启后无法识别调制解调器，请设置 USB 端口初始化前的延迟。</ArgTableRow>
<ArgTableRow arg="enter-setup-on" typ="enum (any-key | delete-key) { any-key:0, delete-key:1 }">指定在启动延迟期间按哪个键可使 BIOS 进入配置模式。当串口控制台在启动过程中打印符号并自动进入 RouterBOOT 菜单时，此项很有用。在某些串口终端程序中，无法使用 <kbd>Delete</kbd> 键进入设置。此时请改用 <kbd>Backspace</kbd> 键。</ArgTableRow>
<ArgTableRow arg="boot-device" typ="enum">
选择 RouterBOOT 加载操作系统的方式：
- **ethernet** — 以 Etherboot 模式启动设备。
- **flash-boot** — 启动时启用 FlashFig 模式。配置更改成功后，或用户登录到设备板时，该设置恢复为 NAND。
- **flash-boot-once-then-nand** — 仅在单次启动时启用 FlashFig 模式。此后，该设置重置为 `nand-if-fail-then-ethernet`。
- **nand-if-fail-then-ethernet** — 从 NAND 启动 RouterOS。如果 RouterOS 无法启动，设备会自动进入 Etherboot。这是设备出厂时的默认模式。
- **nand-only** — 从 NAND 启动 RouterOS。
- **try-ethernet-once-then-nand** — 以 Etherboot 模式启动设备一次。如果没有可用的服务器，设备直接从 NAND 或设备所使用的存储类型启动。
Etherboot 模式是 MikroTik 设备的一种特殊状态。可以使用该模式通过 Netinstall 重新安装设备。
根据所使用的设备，可以通过多种方式使设备进入 Etherboot 模式：
1. 按住 Reset 按钮并给设备上电。等待 USR LED 闪烁，然后保持常亮，随后熄灭。松开 Reset 按钮。设备将以 bootp 模式启动，以便使用 Netinstall 重新安装 RouterOS。
2. 使用串口控制台。设备启动时，按住 <kbd>Control</kbd>+<kbd>E</kbd>，直到设备显示正在尝试 bootp 协议。
3. 使用串口控制台。设备启动时按任意键，然后按 <kbd>O</kbd>、<kbd>1</kbd> 和 <kbd>X</kbd>。
</ArgTableRow>

<ArgTableRow arg="preboot-etherboot" typ="alt { symbolic-names: enum (disabled) { disabled:0 }
, timeout: time [1 .. 30]
 }">启用 preboot-etherboot，它会在常规启动设备之前运行。其工作方式与 `boot-device=etherboot` 相同，但额外提供一个超时值。如果在超时到期前未从 Netinstall 服务器收到 IP 地址，则启动常规引导过程。超时范围为 `1s..30s`。默认值：`disabled`。preboot-etherboot 配置存储在 BIOS 中，因此将 RouterOS 降级到较早版本不会将其禁用。可以在 RouterOS 菜单中将其禁用，或通过重置 BIOS 将其禁用。由于 etherboot 会接受来自任何 BOOTP/DHCP 服务器的 IP 地址，请使用 preboot-etherboot-server 使 etherboot 仅在从指定 Netinstall 服务器收到地址时启动。</ArgTableRow>
<ArgTableRow arg="preboot-etherboot-server" typ="alt { symbolic-names: enum (any) { any:0 }
, ip: ipAddr
 }">将 preboot-etherboot 设置为仅接受来自指定 Netinstall 服务器的 IP 地址。该设置可防止由其他 BOOTP/DHCP 服务器引起的意外 etherboot。默认值：`any`。</ArgTableRow>
<ArgTableRow arg="etherboot-port" typ="enum (ether1 | ether2) { ether1:0, ether2:1 }">选择 Etherboot/Netinstall 接口。仅适用于 CRS520、CRS804 和 CRS812。默认端口取决于型号。</ArgTableRow>
<ArgTableRow arg="boot-os" typ="enum (router-os | swos) { router-os:0, swos:1 }">更改 CRS3xx 系列交换机的引导操作系统。</ArgTableRow>
<ArgTableRow arg="regulatory-domain-ce" typ="bool">为高天线增益设备启用超低发射功率（需要重启）。</ArgTableRow>
<ArgTableRow arg="cpu-mode" typ="enum (power-save | regular) { power-save:0, regular:1 }">CPU 是否在 HLT 指令时进入挂起模式。大多数操作系统在 CPU 空闲周期使用 HLT 指令。CPU 处于挂起模式时功耗更低。在低温条件下，应选择常规模式，以便系统整体温度更高。</ArgTableRow>
<ArgTableRow arg="cpu-frequency" typ="enum">此选项用于更改设备的 CPU 频率。可选值取决于具体型号。要查看可用选项，请在 RouterOS v6 中按 <kbd>?</kbd>，或在 RouterOS v7 中按 <kbd>F1</kbd>。</ArgTableRow>
<ArgTableRow arg="memory-frequency" typ="enum">此选项用于更改设备的内存频率。可选值取决于具体型号。要查看可用选项，请在 RouterOS v6 中按 <kbd>?</kbd>，或在 RouterOS v7 中按 <kbd>F1</kbd>。</ArgTableRow>
<ArgTableRow arg="memory-data-rate" typ="enum">此选项用于更改设备的内存数据传输速率。可选值取决于具体型号。要查看可用选项，请在 RouterOS v6 中按 <kbd>?</kbd>，或在 RouterOS v7 中按 <kbd>F1</kbd>。</ArgTableRow>
<ArgTableRow arg="preferred-architecture" typ="enum (arm32 | arm64) { arm32:0, arm64:1 }">L009 设备的专用设置。将设备切换为使用 ARM64 架构。</ArgTableRow>
<ArgTableRow arg="boot-protocol" typ="enum (bootp | dhcp) { bootp:0, dhcp:1 }">
要使用的启动协议：
- **bootp** — 启动 RouterOS 的默认选项。
- **dhcp** — 用于 OpenWrt 及可能的其他操作系统。
</ArgTableRow>
<ArgTableRow arg="enable-jumper-reset" typ="bool">禁用此选项可防止通过板载跳线意外重置设置。</ArgTableRow>
<ArgTableRow arg="force-backup-booter" typ="bool">是否使用备份 RouterBOOT。仅当主加载程序损坏且无法修复时，此设置才有用。无需在按住复位按钮的情况下启动设备（这会加载备份加载程序），您可以使用此设置在每次启动时加载备份加载程序。</ArgTableRow>
<ArgTableRow arg="silent-boot" typ="bool">此选项禁用启动期间的蜂鸣声（不会禁用 RouterOS 的 `beep` 命令）。</ArgTableRow>
<ArgTableRow arg="disable-pci" typ="bool">适用于配备 MT7621 芯片的设备的专用设置。禁用 PCI。</ArgTableRow>
<ArgTableRow arg="gpio-function" typ="ubit (serial1)">M33 设备的特定设置。默认情况下，引脚 12、13、15 和 16 配置用于第二个 `serial1` 端口。可以在 `/iot/gpio/digital` 菜单中将其重新分配用于 GPIO。</ArgTableRow>
<ArgTableRow arg="protected-routerboot" typ="enum (disabled | enabled)">
禁止通过串口控制台访问 RouterBOOT 配置，并阻止复位按钮更改引导模式（Netinstall 被禁用）。只能使用具有管理权限的已知 RouterOS 用户账户访问 RouterOS。只能从 RouterOS 内部禁用此设置。如果丢失 RouterOS 密码，恢复需要按照复位按钮时序步骤对设备进行完整重新格式化。
- **enabled** — 安全模式。只能使用有效的管理员级别账户访问 RouterOS。串口输入被忽略，Etherboot 被禁用，且无法更改 RouterBOOT 设置。
- **disabled** — 正常运行。可通过串口控制台访问 RouterBOOT 设置，并且可以使用复位按钮进入 Netinstall 模式。
</ArgTableRow>

<ArgTableRow arg="reformat-hold-button" typ="time">
定义在通电时按住复位按钮以触发设备完全重新格式化所需的最短时间。按住时间必须长于该值，但短于 `reformat-hold-button-max`。触发后，设备会执行完整的重置操作：
- RouterOS、所有文件和配置将被永久擦除（NAND 重新格式化）。
- 所有 RouterBOOT 设置均重置为默认值。
- 设备重新启动。
- 由于 NAND 启动失败，设备会自动进入 Etherboot。
- 需要执行 Netinstall 才能重新安装 RouterOS。
此操作极其危险。仅在所有其他访问方式均不可用时使用。在某些 RouterBOARD 设备上，重新格式化过程可能需要超过 5 分钟。重新格式化完成后，设备即可进行 Netinstall。
</ArgTableRow>
<ArgTableRow arg="reformat-hold-button-max" typ="time">
定义触发重新格式化期间按住复位按钮的最长时间。与 `reformat-hold-button` 配合使用，形成一个精确的时间窗口。
例如，设置 `reformat-hold-button=60s` 和 `reformat-hold-button-max=65s` 后，按住按钮的时间必须严格在 60 到 65 秒之间。这提高了安全性，使意外或凭猜测进行的重置几乎不可能。自 RouterBOOT 3.38.3 起引入。
</ArgTableRow>
</ArgTable>
