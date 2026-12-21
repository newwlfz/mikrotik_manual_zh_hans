---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/resource"
sidebar_position: 14
title: "资源"
description: "/system/resource 菜单显示路由器的标识和资源使用情况：运行时间、RouterOS 版本、内存、磁盘/NAND、CPU 型号和负载；子菜单可分别按核心（cpu）、按中断（irq）细分负载，可在核心之间引导数据包处理（irq/rps），列出 PCI/USB/SCSI 硬件（hardware），并支持 USB 电源控制。"
tags:
  - 'system-resource'
  - 'cpu'
  - 'hardware'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/resource
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "资源"
---

[`/system/resource`](/docs/diagnostics-monitoring-and-troubleshooting/resource) 菜单显示路由器的整体资源使用情况和身份信息：uptime、版本、内存、磁盘、CPU 型号、架构以及 NAND 的坏块百分比。所有值均为只读。

```ros
[admin@MikroTik] > /system/resource/print
                   uptime: 2h31m3s
                  version: 7.26beta1
               build-time: 2026-10-01 13:29:47
          minimum-version: 7.0.9
              free-memory: 678.7MiB
             total-memory: 1024.0MiB
                      cpu: ARM64
                cpu-count: 4
            cpu-frequency: 864MHz
                 cpu-load: 0%
           free-hdd-space: 91.9MiB
          total-hdd-space: 128.0MiB
  write-sect-since-reboot: 437
         write-sect-total: 263060
               bad-blocks: 0%
        architecture-name: arm64
               board-name: hAP ax^2
                 platform: MikroTik
```

属性（uptime、version、build-time、内存、hdd 空间、write-sector 和 bad-block 计数器、board 和 platform 名称）在 [`/system/resource`](/docs/diagnostics-monitoring-and-troubleshooting/resource) CLI 参考页面中说明。

## 实时监视使用情况 {#watch-usage-live}

`/system/resource/monitor` 输出持续更新的视图，显示每个核心的 CPU 使用率和空闲内存（表格会持续刷新；可使用 `duration` 限定持续时间）：

```ros
[admin@MikroTik] > /system/resource/monitor duration=2
           cpu-used: 0%
  cpu-used-per-core: 1%
                     0%
                     0%
                     0%
        free-memory: 678.7MiB
```

`free-memory` 使用与 `print` 相同的缩放单位，因此两者均以 MiB 显示。

## 查看各核心的详细占用 {#read-per-core-breakdown}

`/system/resource/cpu` 显示每个核心的占用情况，分为用户负载（`load`）、中断处理（`irq`）和磁盘 I/O（`disk`）：

```ros
[admin@MikroTik] > /system/resource/cpu/print
Columns: CPU, LOAD, IRQ, DISK
#  CPU   LOAD  IRQ  DISK
0  cpu0  0%    0%   0%
1  cpu1  0%    0%   0%
2  cpu2  1%    0%   0%
3  cpu3  0%    0%   0%
```

## 中断（IRQ） {#interrupts-irq}

[`/system/resource/irq`](/docs/cli-reference/system/resource/irq) 菜单显示路由器上所有已使用的 IRQ，包括 IRQ 所分配的 CPU，以及每个设备的中断计数器行：

```ros
[admin@MikroTik] > /system/resource/irq/print where count>0
Flags: o - READ-ONLY
Columns: IRQ, USERS, CPU, ACTIVE-CPU, COUNT
 #   IRQ  USERS                                CPU   ACTIVE-CPU   COUNT
 0     6  bam_dma                              auto           0      68
 1     8  78b5000.spi                          auto           2     157
 2     9  glink-native                         auto           3     116
```

使用 `cpu=auto` 的 IRQ 分配由中断路由完成（其中使用 [NAPI](https://docs.kernel.org/networking/napi.html) 中断合并）。`o` 标志表示硬件固定的 IRQ，其 CPU 分配无法更改。

将 IRQ 绑定到特定核心：

```ros
/system/resource/irq/set [find irq=6] cpu=2
```

### 接收数据包引导 {#receive-packet-steering}

[`/system/resource/irq/rps`](/docs/cli-reference/system/resource/irq/rps) 是接收数据包引导（RPS），类似于接收端缩放（RSS），但在软件中实现：它将接口的数据包处理工作引导到选定的 CPU。当数据包需要额外处理且占用相对较多的 CPU 时间时（例如 PPP 隧道终止、VPLS 或防火墙处理），RPS 很有用：RPS 引导的开销会被分摊到各核心上的繁重工作所抵消。

RPS 并非总是划算。如果网络设备具有多个硬件队列，其接收端缩放（RSS）已将队列映射到 CPU，此时 RPS 引导的代价大于收益。当硬件队列数少于 CPU 数，或 RSS 未覆盖该路径时（例如从隧道接口解封装的数据包），才需要配置 RPS。

## 硬件映射 {#hardware-map}

`/system/resource/hardware` 列出通过 PCI、USB 和 SCSI 总线连接的设备，包括其总线位置、厂商/设备标识符、固件报告的名称、驱动所有者、协商速率、USB 版本等。不具备可枚举总线的板卡（例如 hAP ax²）会输出空列表。

### USB 设备授权 {#usb-device-authorization}

全局开启 USB 设备授权后（在 [`/system/resource/hardware/usb-settings`](/docs/cli-reference/system/resource/hardware/usb-settings) 中设置 `authorization=yes`），新接入的 USB 设备将保持禁用状态，直到管理员在 [`/system/resource/hardware/authorize`](/docs/cli-reference/system/resource/hardware/authorize) 中允许该设备。

### 重置 USB 设备 {#reset-usb-devices}

如需在不重启路由器的情况下重置出现异常的 USB 调制解调器或驱动器，可使用 [`/system/resource/hardware/usb-power-reset`](/docs/cli-reference/system/resource/hardware/usb-power-reset) 对其 USB 端口执行断电重启（`bus` 和 `slot` 取自设备的 `/system/resource/hardware` 行）：

```ros
/system/resource/hardware/usb-power-reset bus=1 slot=2 duration=5s
```

## 技术细节 {#technical-details}

- `cpu-load` 是所有核心的平均使用率，因此双核中一个核心满载时显示为 50%；如需查看各核心的明细，请使用 `/system/resource/cpu` 或 `monitor`。
- `write-sect-since-reboot`/`write-sect-total` 和 `bad-blocks` 有助于发现 NAND 设备上的闪存磨损（结合 [Health](/docs/diagnostics-monitoring-and-troubleshooting/health) 读数以及 `.65` 样式的早期警告）。

有关所有参数及其默认值，请参阅 [`/system/resource`](/docs/diagnostics-monitoring-and-troubleshooting/resource)、[`cpu`](/docs/cli-reference/system/resource/cpu)、[`irq`](/docs/cli-reference/system/resource/irq)、[`irq/rps`](/docs/cli-reference/system/resource/irq/rps)、[`hardware`](/docs/cli-reference/system/resource/hardware)、[`usb-settings`](/docs/cli-reference/system/resource/hardware/usb-settings)、[`authorize`](/docs/cli-reference/system/resource/hardware/authorize) 和 [`usb-power-reset`](/docs/cli-reference/system/resource/hardware/usb-power-reset) 的 CLI 参考页面。
