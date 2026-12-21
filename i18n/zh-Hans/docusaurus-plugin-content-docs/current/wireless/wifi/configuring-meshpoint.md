---
sidebar_key: "wireless/wifi/configuring-meshpoint"
sidebar_position: 4
title: "配置 MeshPoint"
description: "在 RouterOS 中配置 IEEE 802.11s MeshPoint 网络：设置 Mesh ID 和 WPA3-PSK 安全，将 mesh 接口和 AP 接口加入网桥，并验证对等链路。"
tags:
  - 'wifi'
  - 'meshpoint'
  - 'mesh'
  - '802.11s'
source: https://manual.mikrotik.com/docs/wireless/wifi/configuring-meshpoint
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-21T09:33:50.284Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "配置 MeshPoint"
---

**Package:** `wifi-qcom-be`, `wifi-mediatek`

:::warning

- MeshPoint 在 `wifi-qcom-be` 和 `wifi-mediatek` 上可正常工作，不支持 `wifi-qcom` 和 `wifi-qcom-ac`。
- MeshPoint 在 CLI 中配置，不支持 GUI。
- Mesh 对等链路使用 WPA3-PSK（SAE），802.11s 不支持 WPA2-PSK。
:::

MeshPoint 是 RouterOS 对 IEEE 802.11s 二层 Mesh 的实现。用它可以在没有以太网布线的情况下连接接入点，并通过多跳无线链路扩展二层网络。

Mesh 节点通过 Mesh ID 在 Wi-Fi 上相互发现，并建立 WPA3-PSK（SAE）对等链路。Mesh 链路不支持 WPA2-PSK。MeshPoint 具有自愈能力：它会选择成本最低的路径，并在链路故障时重新路由流量。

Mesh 中的每台设备都是一个 Mesh 节点。Mesh 网关是带有连接到 LAN 的有线上行链路的节点；它通过 Wi-Fi 通告通往有线网络的路径，使其他节点能够访问 LAN 和互联网。没有有线上行链路的节点之间建立无线对等链路，并将客户端流量经过一跳或多跳无线链路转发到 Mesh 网关。一个 Mesh 可以有多台网关。每个节点还可以运行一个普通 AP 接口供本地客户端使用；客户端连接到该 AP，而不是 Mesh 链路。Mesh、AP 和以太网接口桥接在一起，因此客户端看到的是一个二层网络。

Mesh 链路是节点之间的回传链路。AP 接口是面向客户端的前传接口。

简而言之：

- Mesh 节点的所有端口均已加入网桥。每个节点使用相同的 Mesh ID（`configuration.ssid`）和 WPA3-PSK 密码短语。
- 用于 Mesh 链路的 Wi-Fi 接口（例如 `wifi1`）运行于 MeshPoint 模式。
- 第二个 Wi-Fi 接口（例如 `wifi2`）运行于 AP 模式，以便客户端设备可通过 Mesh 访问 LAN。
- 客户端流量从一个节点转发到另一个节点，直至到达具有有线上行链路的节点。
- 如果链路发生故障，Mesh 会自动重新路由流量。

## 拓扑 {#topology}

MeshPoint 网络包含以下角色：

- Mesh 网关：通过以太网上行链路连接到 LAN 的 Mesh 节点。它使用 HWMP Root Announcements（RANN）通告通往有线网络的路径。
- Mesh 节点：通过 Mesh ID 加入 Mesh 并在对等链路上转发流量的节点。它可以使用 AP 接口为本地客户端提供服务。

所有节点使用相同的 Mesh ID、WPA3-PSK 密码短语和国家/地区设置。射频必须支持相同的频段和信道。Mesh 在第二层转发以太网帧，因此所有节点位于同一二层网络，客户端 MAC 地址在跨跳时保持不变。

```mermaid
flowchart LR
  R[Router] ---|Ethernet| G[Mesh gate]
  G -.->|802.11s| B[Mesh point]
  G -.->|802.11s| C[Mesh point]
  C -.->|802.11s| D[Mesh point]
  B --- BC[Client devices]
  C --- CC[Client devices]
  D --- DC[Client devices]
```

Mesh 节点会与覆盖范围内的每个邻居建立对等连接。HWMP 通过比较每条路径的空口时间链路度量（数据速率、帧错误率和信道开销）来选择通往 Mesh 网关的活动路径。采用总度量最低的路径。可以存在多个 Mesh 网关，每个节点都选择通往某个网关的最佳路径。如果链路发生故障，HWMP 会重新路由流量。

:::warning

路径选择无法消除干扰，且每增加一跳都会降低吞吐量并增加延迟。

在单射频 mesh 中，所有节点共享一个信道及其空口时间。例如，在 3 跳链路 A-B-C-D 中，从 D 发往 A 的帧会在同一信道上传输三次：D→C、C→B、B→A。同一时间只能有一个节点发送，因此每一跳都会再次消耗同样的空口时间。吞吐量大约每跳减半。隐藏节点冲突以及同一信道上邻近的 AP 会使长链路的状况更糟。

对于长链路，请使用 5 GHz 作为 mesh 回程、减少跳数，或使用有线上行链路。
:::

## 配置 {#configuration}

:::warning
Wi-Fi 和网桥更改可能会中断管理连接。请通过以太网端口连接，或使用 [Winbox](/docs/management-tools/winbox) 的 Neighbors 标签页按 MAC 地址连接。
:::

Mesh gate 可以是带 DHCP Server 的路由器，也可以是将 mesh 网桥接入 LAN 的二层接入点。Mesh node 是一个接入点，通过其 MeshPoint Wi-Fi 接口将客户端流量接入 mesh。

如果 mesh gate 是带 DHCP Server 的路由器，请确保所需的 LAN 以太网端口、MeshPoint Wi-Fi 接口和 AP Wi-Fi 接口位于同一个网桥中。

如果 mesh gate 是纯二层 AP，请确保所有端口（以太网、Wi-Fi MeshPoint 和 AP）都桥接在一起，并且该网桥具有 IP 地址，可手动分配或通过 DHCP 获取。

Mesh 网关和 Mesh 节点之间没有其他配置差异。在 Mesh 网关和 Mesh 节点上以相同方式配置 MeshPoint Wi-Fi 接口（只需确保 Wi-Fi 接口已加入正确的网桥）。

### MeshPoint 接口 {#meshpoint-interface}

将一个射频设置为 MeshPoint 模式：

```ros
/interface/wifi
set [find default-name=wifi1] configuration.country=Latvia .mode=meshpoint .ssid=mesh-mesh datapath.bridge=bridge disabled=no security.authentication-types=wpa3-psk .passphrase=mesh-password
```

- `configuration.mode=meshpoint` - 选择 IEEE 802.11s MeshPoint 模式。
- `configuration.ssid=mesh-mesh` - 设置 Mesh ID。该值不是客户端 SSID。
- `configuration.country=Latvia` - 设置监管域。使用你所在的国家。
- `security.authentication-types=wpa3-psk` - 使用 SAE 对 Mesh 对等端进行身份验证。
- `security.passphrase=mesh-password` - 设置 Mesh 密码。在每个节点上使用相同密码。
- `datapath.bridge=bridge` - 将 Mesh 接口添加到网桥。

在每个 Mesh 网关和 Mesh 节点上应用相同的 MeshPoint Wi-Fi 接口配置，使网络中的每台设备都有一个接口配置为 MeshPoint。

### 可选 AP 接口 {#optional-ap-interface}

将第二个 Wi-Fi 接口配置为 AP：

```ros
set [find default-name=wifi2] configuration.country=Latvia .mode=ap .ssid=SSID-for-clients datapath.bridge=bridge disabled=no security.authentication-types=wpa2-psk .passphrase=client-password
```

- `configuration.mode=ap` - AP 模式。
- `configuration.ssid=SSID-for-clients` - 客户端 SSID。
- `security.authentication-types=wpa2-psk` 和 `security.passphrase=client-password` - 客户端安全设置。
- `datapath.bridge=bridge` - 将 AP 接口添加到网桥。

如果没有其他可用接口，请在 MeshPoint 接口之上创建虚拟 AP：

```ros
/interface/wifi
add name=wifi3 master-interface=wifi1 configuration.mode=ap .ssid=SSID-for-clients datapath.bridge=bridge disabled=no security.authentication-types=wpa2-psk .passphrase=client-password
```

虚拟 AP 使用与 MeshPoint 接口相同的信道。它与网状链路共享空口时间，因此吞吐量低于使用专用射频的情况。

### 可选信道控制 {#optional-channel-control}

启动时，MeshPoint 会扫描匹配的 Mesh ID，并选择与对等节点相同的信道。如果网状网络在多个信道上可见，节点会收敛到 MAC 地址最低的对等节点所在信道（即地址值最小的对等节点，用作确定性的平局决胜依据）。初始扫描后，网状射频会定期执行后台扫描，默认每 2–3 小时一次。

使用 `channel.reselect-interval` 或 `channel.reselect-time` 控制后台扫描：

```ros
/interface/wifi
set [find default-name=wifi1] channel.reselect-interval=02:00..03:00
# 或改用 clock-time 时间窗口：
set [find default-name=wifi1] channel.reselect-time=03:00..04:00
```

这两个设置会安排相同的后台扫描。重新选择可能触发信道切换，并短暂中断 mesh。

若要将 mesh 射频保持在固定信道上，请设置单个 `channel.frequency`：

```ros
/interface/wifi
set [find default-name=wifi1] channel.frequency=5180
```

## 验证 {#verification}

注册表显示 mesh 对等节点：

```ros
[admin@hAP] > /interface/wifi/registration-table/print
Flags: A - AUTHORIZED
Columns: INTERFACE, SSID, MAC-ADDRESS, DHCP-ADDRESS, DHCP-HOSTNAME, UPTIME, LAST-ACTIVITY, SIGNAL, AUTH-TYPE, BAND
#   INTERFACE  SSID        MAC-ADDRESS        DHCP-ADDRESS    DHCP-HOSTNAME  UPTIME  LAST-ACTIVITY  SIGNAL  AUTH-TYPE  BAND
0 A wifi1      mesh-mesh   XX:XX:XX:XX:XX:02                                 49m14s  0ms            -14                2ghz-ax
```

使用 `/interface/wifi/meshpoint-paths` 显示 MeshPoint 接口的 HWMP 路径表：

```ros
/interface/wifi/meshpoint-paths wifi1

Flags: V - SN-VALID
Columns: DESTINATION, NEXT-HOP, HOPS, METRIC, PACKETS-QUEUED, SN, EXPIRATION, DISCOVERY-TIMEOUT, DISCOVERY-RETRIES, PATH-CHANGES
  DESTINATION        NEXT-HOP           HOPS  METRIC  PACKETS-QUEUED   SN  EXPIRATION  DISCOVERY-TIMEOUT  DISCOVERY-RETRIES  PATH-CHANGES
  XX:XX:XX:XX:XX:01  00:00:00:00:00:00     0       0               0    0           0               1600                  0             0
V XX:XX:XX:XX:XX:02  XX:XX:XX:XX:XX:02     1    8257               0  120           0                100                  0             1
```

## 故障排除 {#troubleshooting}

- 如果对等节点未出现在注册表中，请检查两个节点是否使用相同的 Mesh ID（`ssid`）、WPA3-PSK 密码短语、国家/地区和频段。在每个节点上运行 `/interface/wifi/scan`，确认 Mesh ID 可见。
- 如果客户端无法获取 IP 地址，请检查 MeshPoint 接口和 AP 接口是否都使用 `datapath.bridge=bridge`，网桥是否配置了 DHCP Client，以及网络中是否只有一个 DHCP Server。
- 如果拔掉节点的以太网线缆后该节点失去管理访问，请等待对等链路建立，然后检查注册表和网桥端口。
- 如果吞吐量较低，请为 mesh 回传使用单独的射频。共享射频会在 mesh 流量和客户端流量之间分时共用信道，并且每增加一跳都会降低吞吐量。

## 备注 {#notes}

:::note

- MeshPoint 支持 `wifi-qcom-be` 和 `wifi-mediatek`，不支持 `wifi-qcom` 或 `wifi-qcom-ac`。
- 所有 Mesh 节点必须使用相同的 Mesh ID、WPA3-PSK 密码短语和国家/地区。
- 802.11s 对等链路不支持 WPA2-PSK。
- MeshPoint 在 CLI 中配置，不支持 GUI。
- 允许多个 Mesh 网关。每个节点选择通往某个网关的最佳路径。
- Mesh 点与覆盖范围内的每个邻居建立对等连接。HWMP 选择活动路径。
:::
