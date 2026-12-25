---
title: "资源"
description: "RouterOS 中的 Resource 菜单提供系统统计信息概览，包括运行时间、内存、磁盘使用情况，以及 CPU 型号和频率等硬件详情。它还提供子菜单，用于查看详细的单 CPU 使用率、IRQ 和磁盘统计信息。"
tags:
  - 'system-resource'
  - 'cpu'
  - 'hardware'
source: https://manual.mikrotik.com/docs/7.25/diagnostics-monitoring-and-troubleshooting/resource
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "资源"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

### 常规 {#general}

**子菜单：** `/system/resource`

常规资源菜单显示整体资源使用情况和路由器统计信息，例如运行时间、内存使用量、磁盘使用量、版本等。

它还包含多个子菜单，用于查看更详细的硬件统计信息，例如 CPU、IRQ 和 Hardware。

```ros
[admin@MikroTik] > /system/resource/print 
                   uptime: 29s
                  version: 7.24rc2
               build-time: 2023-08-31 13:55:47
          minimum-version: 7.6
              free-memory: 94.2MiB
             total-memory: 224.0MiB
                      cpu: ARM
                cpu-count: 2
            cpu-frequency: 800MHz
                 cpu-load: 2%
           free-hdd-space: 93.5MiB
          total-hdd-space: 128.5MiB
  write-sect-since-reboot: 85
         write-sect-total: 222100
               bad-blocks: 0%
        architecture-name: arm
               board-name: hAP ax lite LTE6
                 platform: MikroTik

```

所有属性均为只读。

| 属性 | 说明 |
| :-- | :-- |
| **architecture-name** (*string*) | CPU 架构 |
| **bad-blocks** (*percent*) | 显示 NAND 中坏块所占百分比。 |
| **board-name** (*string*) | RouterBOARD 型号名称 |
| **build-time**(*string*) | 已安装 RouterOS 版本的构建时间 |
| **cpu** (*string*) | 板载 CPU 型号 |
| **cpu-count** (*integer*) | 系统中的 CPU 数量。每个核心计为一个独立 CPU，Intel HT 也计为一个独立 CPU。 |
| **cpu-frequency** (*string*) | 当前 CPU 频率 |
| **cpu-load** (*percent*) | 已使用的 CPU 资源百分比。汇总所有 CPU 的使用率。每个核心的 CPU 使用率可在 [CPU 子菜单](#cpu) 中查看 |
| **minimum-version**(*string*) | 最低 RouterOS 版本（原为 'factory-software'） |
| **free-hdd-space** (*string*) | 硬盘或 NAND 的可用空间 |
| **free-memory** (*string*) | 未使用的 RAM 容量 |
| **platform** (*string*) | 平台名称 |
| **total-hdd-space** (*string*) | 硬盘或 NAND 的大小 |
| **total-memory** (*string*) | 已安装 RAM 的容量 |
| **uptime** (*time*) | 自启动以来经过的时间 |
| **version** (*string*) | 已安装 RouterOS 的版本号 |
| **write-sect-since-reboot** (*integer*) | 自路由器上次重启以来 HDD 或 NAND 的扇区写入次数 |
| **write-sect-total** (*integer*) | 扇区写入总次数 |

### CPU

**子菜单：** `/system/resource/cpu`

该子菜单显示各 CPU 的使用率，以及 IRQ 和磁盘使用率。

```ros
[admin@RB1100test] /system/resource/cpu> print 
CPU LOAD IRQ DISK 
0 5% 0% 0% 
[admin@RB1100test] /system/resource/cpu> 

```

## 属性 {#properties}

### 只读属性 {#read-only-properties}

| 属性 | 说明 |
| :-- | :-- |
| **cpu** (*integer*) | 显示使用率的 CPU 标识号。 |
| **load** (*percent*) | CPU 使用率（百分比） |
| **irq** (*percent*) | IRQ 使用率（百分比） |
| **disk** (*percent*) | 磁盘使用率（百分比） |

### IRQ

**子菜单：** `/system/resource/irq`

该菜单显示路由器上所有已使用的 IRQ。在多核系统中，可以通过将 IRQ 分配给特定核心来设置 [IRQ 负载均衡](#irq)。IRQ 分配由硬件完成，无法从 RouterOS 更改。例如，如果所有 Ethernet 接口都分配给同一个 IRQ，则必须从硬件入手：升级主板的 BIOS，在 BIOS 中手动重新分配 IRQ；如果上述方法均无效，则更换硬件。

#### 属性 {#properties-1}

| 属性 | 描述 |
| :-- | :-- |
| **cpu** (*auto \| integer*; Default: ) | 指定分配给该 IRQ 的 CPU。<ul><li><strong>auto</strong> - 根据中断数量选择 CPU。使用 <a href="https://docs.kernel.org/networking/napi.html" rel="nofollow">NAPI</a> 优化中断。</li></ul> |

**只读属性**

| 属性 | 描述 |
| :-- | :-- |
| **active-cpu** (*integer*) | 显示多核系统中处于活动状态的 CPU。 |
| **count** (*integer*) | 中断的数量。在以太网接口上，interrupt=packet。 |
| **irq** (*integer*) | IRQ 标识号 |
| **users** (*string*) | 分配给该 IRQ 的进程 |

### RPS

**子菜单：** `/system/resource/irq/rps`

Receive Packet Steering（RPS）与 Receive Side Scaling（RSS）类似，都是用于将数据包定向到特定的 CPU 进行处理。不过，RPS 是在软件层面实现的，它有助于避免单个网卡的硬件队列成为网络流量的瓶颈。  
  
当数据包需要额外处理且这类处理占用较多的 CPU 时间时（例如 PPP 隧道终结、VPLS 或防火墙处理），RPS 就很有用。此时，RPS 在将数据包分类并转发到另一个 CPU 上所消耗的 CPU 资源，会被所需的额外处理所抵消。遗憾的是，RPS 并不能总是替代以太网驱动程序中的若干代码行，因为将数据包转发到另一个 CPU 本身开销就很大。
  
对于具有多个队列的网络设备，通常没有必要同时配置 RPS 和 RSS，因为默认情况下 RSS 会将每个接收队列映射到一个 CPU。不过，如果硬件队列数少于 CPU 数，RPS 仍可能带来好处，具体取决于设备所处理的数据流量。

#### 属性 {#properties-2}

| 属性 | 说明 |
| :-- | :-- |
| **disable***(number)* | 为所选条目禁用 RPS |
| **edit** *(number)* | 编辑现有条目的属性 |
| **enable** *(number)* | 为所选条目启用 RPS |
| **reset***(number)* | 将属性重置为默认值 |

### **Hardware**

显示通过 PCI、USB 或 SCSI 总线连接的已检测硬件设备。

Flags:

```ros
I - inactive   Device is present but not active
```

**子菜单：** `/system/resource/hardware`

#### 属性 {#properties-3}

| 属性 | 说明 |
| :-- | :-- |
| **location** (*string*) | 设备在系统拓扑中的位置 |
| **parent** (*enum*) | 父总线或控制器 |
| **type** (usb\|pci\|scsi\|serial) | 设备的总线类型 |
| **vendor** (*string*) | 设备厂商名称 |
| **name** (*string*) | 设备名称或型号 |
| **serial-number** (*string*) | 设备序列号 |
| **vendor-id**(string) | 厂商标识符（VID） |
| **device-id** (string) | 设备标识符（PID / Device ID） |
| **speed** (*string*) | 协商后的设备速率 |
| **ports***(number)* | 设备提供的端口数量 |
| **usb-version** (*string*) | 支持的 USB 版本 |
| **owner** (*string*) | 拥有该设备的子系统或驱动 |
| **device-path** (*string*) | 从根总线到端点的设备路径 |

**只读属性**

| 属性 | 说明 |
| :-- | :-- |
| **category** (*string*) | 设备类别 |
| **irq** (*number*) | 分配的中断号 |

### 设备授权 {#device-authorization}

控制硬件设备的授权状态。

**子菜单：** `/system/resource/hardware/authorize`

#### 属性 {#properties-4}

| 属性 | 说明 |
| :-- | :-- |
| **allow** (*yes\|no*) | 启用或禁用 USB 设备授权 |

### 全局 USB 子系统设置 {#global-usb-subsystem-settings}

**子菜单：** `/system/resource/hardware/usb-settings`

#### 属性 {#properties-5}

| 属性 | 说明 |
| :-- | :-- |
| **authorization** (*yes\|no*) | 启用或禁用 USB 设备授权 |
| **numbers** (*number*) |  |

**子菜单：** `/system/resource/hardware/usb-power-reset`

#### 属性 {#properties-6}

| 属性 | 说明 |
| :-- | :-- |
| **duration**（时间） | 重新启用 USB 前的断电时长 |
| **bus**（数字） | USB 总线编号 |
| **slot**（数字） | 总线上的 USB 端口/插槽编号 |
