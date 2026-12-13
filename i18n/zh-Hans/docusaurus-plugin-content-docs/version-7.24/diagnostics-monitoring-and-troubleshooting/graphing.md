---
title: "Graphing"
description: 'Graphing is a RouterOS tool for monitoring CPU, memory, disk usage, and interface/queue traffic over time through visual graphs accessible via web browser or menu. Configuration options include data collection frequency, storage settings, and access permissions for specific IP ranges.'
tags:
  - 'graphing'
  - 'monitoring'
  - 'resource-usage'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/graphing
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T05:45:38.120Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

Graphing 是一种工具，用于随时间监控各种 RouterOS 参数，并将收集到的数据绘制成图表。
请观看[关于此功能的视频](https://youtu.be/FTQEnDZVHNc)。

:::danger
对于内置内存较小的设备，建议不要将图表存储在磁盘上。
:::

Graphing 工具可显示以下图形：

- 资源使用情况（CPU、内存和磁盘使用情况）。
- 通过接口的流量。
- 通过简单队列的流量。

图表功能由两部分组成：第一部分收集信息，另一部分在 Web 页面上显示数据。要访问图表，请在 Web 浏览器中输入 http://[Router\_IP\_address]/graphs/ 并选择要显示的图表。

或者，在 WebFig 界面右上角找到菜单 **≡**（三横线符号），通过它找到“graphs”：

![](/img/502e6bf58d409e15.png)

内存图表示例：

![](/img/42a3d6819ca0c861.webp)

## 配置 {#configuration}

### 常规 {#general}

配置在 `/tool/graphing` 菜单下完成。默认情况下，图表功能处于禁用状态。可以在各自子菜单中为接口、资源和简单队列配置图表。

**子菜单：** `/tool/graphing`

| 属性 | 描述 |
| :-- | :-- |
| **store-every**（*24hours \| 5min \| hour*；默认：**5min**） | 将收集到的数据写入系统驱动器的频率。 |
| **page-refresh**（*integer \| never*；默认：**300**） | 图表页面的刷新频率 |

### 接口流量图 {#interface-graphing}

子菜单用于配置接口流量图将收集哪些接口的带宽使用数据。

**子菜单：** `/tool/graphing/interface`

| 属性 | 描述 |
| :-- | :-- |
| **allow-address**（*IP/IPv6 前缀*；默认：**0.0.0.0/0**） | 允许访问流量图信息的 IP 地址范围 |
| **comment**（*字符串*；默认：） | 当前条目的描述 |
| **disabled**（*yes \| no*；默认：**no**） | 定义是否使用该项 |
| **interface**（*all \| 接口名称*；默认：**all**） | 定义将监控哪个接口。**all** 表示将监控路由器上的所有接口。 |
| **store-on-disk**（*yes \| no*；默认：**yes**） | 定义是否将收集的信息存储在系统盘上。 |

### 队列图形 {#queue-graphing}

该子菜单用于配置哪些简单队列的图形功能会收集带宽使用数据。

**子菜单：** `/tool/graphing/queue`

| 属性 | 说明 |
| :-- | :-- |
| **allow-address**（*IP/IPv6 前缀*；默认：**0.0.0.0/0**） | 允许访问图形信息的 IP 地址范围 |
| **allow-target**（*yes \| no*；默认：**yes**） | 是否允许从队列的 target-address 访问图形 |
| **comment**（*字符串*；默认：） | 当前条目的说明 |
| **disabled**（*yes \| no*；默认：**no**） | 定义是否使用该项 |
| **simple-queue**（*all \| 队列名称*；默认：**all**） | 定义将监控哪些队列。**all** 表示监控路由器上的所有队列。 |
| **store-on-disk**（*yes \| no*；默认：**yes**） | 定义是否将收集的信息存储在系统盘上。 |

:::warning
If a simple queue has target-address set to 0.0.0.0/0 everyone will be able to access queue graphs even if allow address is set to a specific address. This happens because by default queue graphs are accessible also from the target address.
:::

### Resource graphing

Sub-menu allows enabling graphing of system resources. Graphing collects data of:

- CPU usage
- Memory usage
- Disk usage

**Sub-menu:** `/tool/graphing/resource`

| Property | Description |
| :-- | :-- |
| **allow-address** (*IP/IPv6 prefix*; Default: **0.0.0.0/0**) | IP address range that is allowed to access graphing information |
| **comment** (*string*; Default: ) | Description of current entry |
| **disabled** (*yes \| no*; Default: **no**) | Defines whether the item is used |
| **store-on-disk** (*yes \| no*; Default: **yes**) | Defines whether to store collected information on the system drive |

## Graphing in WinBox

Winbox allows viewing the same collected information as on the web page. Open the **Tools->Graphing** window. Double click on the entry of which you want to see graphs.

The image below shows WinBox graphs of memory usage:

![](/img/6dd203c558cbdb32.webp)
