---
sidebar_key: "diagnostics-monitoring-and-troubleshooting/graphing"
sidebar_position: 11
title: "图表"
description: "RouterOS 图表：随时间记录 CPU、内存和磁盘使用率以及接口和简单队列流量，在路由器的 /graphs/ 网页或 WinBox 中查看每日、每周、每月和每年的图表，设置可查看的用户，并使其在重启后保留。"
tags:
  - 'graphing'
  - 'monitoring'
  - 'resource-usage'
source: https://manual.mikrotik.com/docs/diagnostics-monitoring-and-troubleshooting/graphing
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "图表"
---

图形化功能记录路由器的使用情况随时间的变化，并绘制相应的图形：

- CPU、内存和磁盘使用率。
- 接口流量。
- 简单队列流量。

在 Web 浏览器中打开路由器的 `/graphs/` 页面，或在 WinBox 中查看图形。添加图形规则之前，不会记录任何数据：默认情况下，路由器没有图形规则。如需查看完整操作流程，请观看 [MikroTik YouTube 频道上的图形监控视频](https://youtu.be/FTQEnDZVHNc)。

## 对接口和路由器资源绘制图形 {#graph-an-interface-and-the-routers-resources}

要绘制 `ether1`（默认配置的 WAN 端口）上的互联网流量，以及 CPU、内存和磁盘使用率，并仅向 192.168.88.10 这台计算机显示这些图形，请添加一条接口规则和一条资源规则：

```ros
/tool/graphing/interface/add interface=ether1 \
    allow-address=192.168.88.10/32
/tool/graphing/resource/add allow-address=192.168.88.10/32
```

在 WinBox 中创建相同规则：

1. 打开 **Tools > Graphing**，然后选择 **Interface Rules**。
2. 选择 **New**，将 **Interface** 设置为 `ether1`，并在 **Allow Address** 中输入 `192.168.88.10/32`。保持 **Enabled** 和 **Store on Disk** 为选中状态，然后选择 **OK**。
3. 选择 **Resource Rules** 和 **New**。输入相同的 **Allow Address**，保持 **Enabled** 和 **Store on Disk** 为选中状态，然后选择 **OK**。该规则会同时收集 CPU、内存和磁盘使用率。

![WinBox Interface Graphing Rule dialog with ether1 selected, Allow Address set to 192.168.88.10/32, and Enabled and Store on Disk selected](/img/ada1611061bd9e96.webp)

在该计算机上的网页浏览器中打开 `http://192.168.88.1/graphs/`。页面列出该地址可查看的图形：CPU 使用率、内存使用率、磁盘使用率和 `ether1`。每个图形页面包含四个图形：

- 每日图表 - 5 分钟平均值。
- 每周图表 - 30 分钟平均值。
- 每月图表 - 2 小时平均值。
- 每年图表 - 1 天平均值。

首批数值会在几分钟内出现，即第一个 5 分钟平均值完成时。每个图表下方均显示最大值、平均值和当前值。流量图表的单位为比特每秒，并分别显示入站流量（`In`，接口接收）和出站流量（`Out`，发送）。每个值均为该图表时间间隔内的平均值，因此短时突发流量显示值低于峰值。

![Memory usage graphs in a web browser: daily, weekly, monthly and yearly graphs of the used memory, each with its maximum, average and current value](/img/42a3d6819ca0c861.webp)

若要绘制所有接口的图表，添加一条规则 `interface=all`。

## 绘制简单队列图表 {#graph-simple-queues}

如果使用[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)限制每个客户，则可以绘制每个队列的图形，并让每个客户查看自己队列的图形。例如，客户队列如下：

```ros
/queue/simple/add name=customer-12 target=192.168.88.12/32 \
    max-limit=20M/20M
/queue/simple/add name=customer-13 target=192.168.88.13/32 \
    max-limit=50M/50M
```

绘制所有简单队列的图形，并允许运营商计算机 192.168.88.10 查看所有图形：

```ros
/tool/graphing/queue/add simple-queue=all allow-address=192.168.88.10/32
```

在 WinBox 中打开 **Tools > Graphing > Queue Rules** 并选择 **New**。将 **Simple Queue** 设为 `all`，将 **Allow Address** 设为 `192.168.88.10/32`。保持 **Enabled**、**Store on Disk** 和 **Allow Target** 选中，然后选择 **OK**。如需绘制单个队列的图形，请在 **Simple Queue** 中选择其名称。

![WinBox Queue Graphing Rule dialog with all simple queues selected, Allow Address set to 192.168.88.10/32, and Allow Target selected](/img/30402c9aa121604f.webp)

`simple-queue=all` 还会绘制之后添加的队列以及 PPP 用户的动态队列。使用 `allow-target=yes`（默认启用）时，队列 `target` 中的每个地址也可以查看该队列的图形。地址为 192.168.88.12 的客户打开 `http://192.168.88.1/graphs/` 后，可以在其中找到 `customer-12` 的图形，但看不到其他客户的图形。在队列图形中，`In` 表示发往目标的流量（客户下载量），`Out` 表示来自目标的流量（上传量），两者还以占队列 `max-limit` 的比例显示。

:::warning
设置 `allow-target=yes` 后，目标范围较大的队列会向该范围内的所有对象显示其统计图：目标为 192.168.88.0/24 的父队列会向整个子网显示，目标为 0.0.0.0/0 或某个接口的队列会向访问路由器 Web 服务器的每个客户端显示。PPPoE 和其他 PPP 用户的动态队列将各自的接口作为目标。针对同一队列的另一条 `allow-target=no` 规则不会隐藏该统计图，因为只要任意一条规则允许，客户端即可看到该统计图。当存在此类队列时，在 `simple-queue=all` 规则中设置 `allow-target=no`，并为每个应向其客户可见的客户队列添加一条 `allow-target=yes` 规则。
:::

## 绘制 PPPoE 用户统计图 {#graph-pppoe-users}

`interface=all` 在每个 PPPoE 用户连接期间绘制其动态接口的统计图，例如用户 `customer-12` 的 `<pppoe-customer-12>`；用户重新连接后，索引会再次列出该统计图。针对某一动态接口的规则无法在重新连接后继续保留：接口将获得新的 ID，规则会显示未知接口，例如 `*F00000`。要永久绘制单个用户的统计图，请为该用户创建静态 PPPoE 服务器绑定，将 `service` 设置为 PPPoE 服务器的 `service-name`，然后绘制该绑定的统计图：

```ros
/interface/pppoe-server/add name=pppoe-customer-12 user=customer-12 \
    service=isp
/tool/graphing/interface/add interface=pppoe-customer-12 \
    allow-address=192.168.88.10/32
```

## 控制统计图的可见范围 {#control-who-can-see-the-graphs}

图表页面无需登录。客户端仅当其地址位于某图表规则的 `allow-address` 中时，才能查看该图表。默认值 `allow-address=0.0.0.0/0` 允许所有 IPv4 地址，因此务必将其设置为需要查看图表的地址。更改 `allow-address` 后立即生效：

```ros
/tool/graphing/interface/set [find] allow-address=192.168.88.10/32
```

- 访问按图表类型区分：接口规则开放其接口的图表，资源规则开放 CPU、内存和磁盘图表，队列规则开放其队列的图表。
- 如需允许多个地址范围，请为每个范围添加一条规则。可为同一接口、队列或资源添加多条规则，每条规则可设置各自的 `allow-address`。
- `/graphs/` 页面仅列出你的地址可见的图表。无权查看的图表页面显示 `ERROR: NO ACCESS!`；不存在的图表显示 `ERROR: INVALID ID!`。
- 已禁用的规则不会显示其图表。
- 规则的 `interface` 或 `simple-queue` 无法更改：删除该规则并添加新规则。

图表由路由器的 Web 服务器提供：HTTP 通过 `www` 服务提供，HTTPS 通过 `www-ssl` 服务提供，后者需要证书。默认配置的防火墙会丢弃互联网到路由器的连接，因此图表仅能从 LAN 访问。如需限制可访问 Web 服务器的地址（包括 WebFig 和 REST API），请在[服务](/docs/system-information-and-utilities/services)中设置这些服务的 `available-from`。

如需向客户显示图表且不显示 WebFig 登录页面，请在 [`/ip/service/webserver`](/docs/cli-reference/ip/service/webserver) 中关闭 WebFig，并通过 WinBox 或 SSH 管理路由器：

```ros
/ip/service/webserver/set webfig-plain=no webfig-secure=no
```

如需关闭图表页面而保留 Web 服务器的其他部分：

```ros
/ip/service/webserver/set graphs-plain=no graphs-secure=no
```

## 在重启后保留图表 {#keep-the-graphs-across-reboots}

设置 `store-on-disk=yes`（默认）时，路由器将收集的数据写入其文件所在的内置存储，图表在重启后仍保留。设置 `store-on-disk=no` 时，数据保留在 RAM 中，重启后图表为空。路由器无法将图表数据写入 USB 或 SD 磁盘。

`store-every` 设置路由器写入收集数据的频率：每 5 分钟（默认）、每小时或每天一次。通过 RouterOS 重启时，自上次写入以来收集的数据仍保留。该设置适用于所有规则：

```ros
/tool/graphing/set store-every=hour
```

在 WinBox 中，打开 **Tools > Graphing**，选择 **Interface Rules**，然后在右侧面板中选择 **Graphing Settings**。选择 **Store Every** 中的写入间隔，然后选择 **OK**。**Page Refresh** 控制浏览器重新加载网页图表页面的频率，不改变数据收集间隔。截图显示的是默认值。

![WinBox Graphing Settings dialog showing Store Every set to 5 min and Page Refresh set to 00:05:00](/img/8ea93049cbe84f94.webp)

若要更改规则在重启后是否保留数据，请在 **Interface Rules**、**Queue Rules** 或 **Resource Rules** 中打开该规则，更改 **Store on Disk**，然后选择 **OK**。

:::tip
在闪存容量较小的设备上，每个设置了 `store-on-disk=yes` 的规则都会增加数据并写入闪存。对于重启后不需要图表的规则，请设置 `store-on-disk=no`，例如设置了 `interface=all` 的规则。
:::

## WinBox 中的图表 {#graphs-in-winbox}

WinBox 显示相同的图表。打开 **Tools > Graphing**，选择 **Interface Graphs**、**Queue Graphs** 或 **Resource Graphs** 标签页，并打开一个条目。在图表窗口中选择 **Daily**、**Weekly**、**Monthly** 或 **Yearly** 以更改时间范围。拖动窗口边缘以放大图表。

![WinBox Interface Graph window for ether1, Daily tab, with the Rx and Tx traffic of the last hours and the current values](/img/56298e8e77cdccaf.webp)

## 图表故障排查 {#troubleshoot-the-graphs}

- `/graphs/` 未列出任何图表 - 不存在规则，或没有规则允许您的地址。使用 `/tool/graphing/interface/print`、`/tool/graphing/queue/print` 和 `/tool/graphing/resource/print` 检查 `allow-address`。
- 新的接口图表缺失，或其页面显示 `ERROR: INVALID ID!` - 添加规则后，图表可能需要几分钟才会出现。如需立即显示，禁用并重新启用该规则。
- 图表页面显示 `ERROR: NO ACCESS!` - 该图表的规则未允许您的地址。对于队列图表，当规则设置了 `allow-target=yes` 时，您的地址也可能位于该队列的 `target` 中。
- `Can't change interface, please create new config` 或 `Can't change queue, please create new config` - 规则的接口或队列无法更改。删除该规则并添加一条新规则。
- 重启后图表为空 - 该规则设置了 `store-on-disk=no`。
- 规则显示的接口如 `*F00000` - 该规则指定了一个动态接口，例如已重新连接的 PPPoE 用户。通过静态 PPPoE 服务器绑定为该用户绘制图表。
- `/graphs/` 返回 `403 Forbidden` - 图表页面已通过 `/ip/service/webserver` 中的 `graphs-plain`（HTTP）或 `graphs-secure`（HTTPS）关闭。

## 技术细节 {#technical-details}

### 网页 {#web-pages}

- `/graphs/` - 客户端可见的图表列表。
- `/graphs/cpu/`、`/graphs/ram/`、`/graphs/hdd/` - CPU、内存和磁盘使用率。
- `/graphs/iface/<interface>/` - 接口流量。
- `/graphs/queue/<queue>/` - 简单队列流量。

索引中链接的名称采用 URL 编码，例如 `/graphs/queue/customer%2D12/`；使用普通名称同样有效。队列页面还显示队列的 target、`max-limit` 和 `limit-at`。每个图表页面从其自身文件夹以 GIF 图像的形式加载图表：`daily.gif`、`weekly.gif`、`monthly.gif` 和 `yearly.gif`。这些页面将 `page-refresh` 值（默认 300 秒）作为 HTTP `refresh` 头发送，因此浏览器会重新加载页面；设置为 `page-refresh=never` 时则不发送该头。客户端无权查看的页面以 HTTP 状态 200 和文本 `ERROR: NO ACCESS!` 或 `ERROR: INVALID ID!` 应答，而不是返回 HTTP 错误。

### Rules

- 未指定 `interface` 或 `simple-queue` 的规则适用于 `all`。
- 具有相同接口或队列以及相同 `allow-address` 的第二条规则将被拒绝，并返回 `Graphing rule already exists`。
- `interface=all` 对每个接口绘图，包括已禁用的接口和回环接口 `lo`。
- 图表规则没有注释：通过 `add` 给出的 `comment` 不会保留。

有关所有设置，请参阅 CLI 参考中的 [`/tool/graphing`](/docs/diagnostics-monitoring-and-troubleshooting/graphing)。
