---
title: "图表"
description: "Graphing 是 RouterOS 的一款工具，用于通过可视化图表随时间监控 CPU、内存、磁盘使用率以及接口/队列流量，图表可通过 Web 浏览器或菜单访问。配置选项包括数据采集频率、存储设置以及针对特定 IP 地址范围的访问权限。"
tags:
  - 'graphing'
  - 'monitoring'
  - 'resource-usage'
source: https://manual.mikrotik.com/docs/7.24/diagnostics-monitoring-and-troubleshooting/graphing
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "绘图"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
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
如果 simple queue 的 target-address 设置为 0.0.0.0/0，即使 allow address 设置为特定地址，所有人都能访问队列图表。这是因为默认情况下，队列图表也可从目标地址访问。
:::

### 资源图表 {#resource-graphing}

子菜单用于启用系统资源的图表功能。图表功能收集以下数据：

- CPU 使用率
- 内存使用量
- 磁盘使用量

**子菜单：** `/tool/graphing/resource`

| 属性 | 说明 |
| :-- | :-- |
| **allow-address**（*IP/IPv6 前缀*；默认值：**0.0.0.0/0**） | 允许访问图形化信息的 IP 地址范围 |
| **comment**（*字符串*；默认值：） | 当前条目的说明 |
| **disabled**（*yes \| no*；默认值：**no**） | 定义是否使用该项 |
| **store-on-disk**（*yes \| no*；默认值：**yes**） | 定义是否将收集的信息存储在系统磁盘上 |

## 在 WinBox 中查看图表 {#graphing-in-winbox}

Winbox 可以查看与网页上相同的已收集信息。打开 **Tools->Graphing** 窗口，双击要查看图表的条目。

下图显示 WinBox 的内存使用情况图表：

![](/img/6dd203c558cbdb32.webp)
