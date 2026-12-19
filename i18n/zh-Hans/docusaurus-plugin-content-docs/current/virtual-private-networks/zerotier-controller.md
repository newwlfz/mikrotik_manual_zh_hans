---
sidebar_key: "virtual-private-networks/zerotier-controller"
sidebar_position: 12
title: "在 hAP ax³ 上自托管 ZeroTier 控制器"
description: "在 hAP ax³ 上托管自己的私有 ZeroTier 网络，使用 RouterOS 内置的控制器：在设备模式下启用 ZeroTier，安装 zerotier 软件包，创建网络，为 hAP 和一台办公路由器授权固定地址，让成员通过默认防火墙，检查连接，并将路由器从网络中移除。"
tags:
  - 'zerotier'
  - 'vpn'
source: https://manual.mikrotik.com/docs/virtual-private-networks/zerotier-controller
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T12:40:13.013Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "在 hAP ax³ 上自托管 ZeroTier 控制器"
---

**软件包：** `zerotier`

ZeroTier 网络有一个控制器。控制器决定哪些设备可以加入网络，并为它们分配地址和路由。ZeroTier 自身的服务 ZeroTier Central 就是这样一个控制器。RouterOS 的 `zerotier` 软件包也包含控制器，因此路由器可以自行托管网络。此时，网络及其成员会成为路由器配置的一部分。

本指南将家中的 hAP ax³ 设为私有网络 `home-net` 的控制器，并将一台办公室路由器连接到该网络：

- hAP ax³（`home`）获得地址 `172.27.27.1`；
- 办公室路由器（`office`）获得地址 `172.27.27.2`。

随后，两台路由器即可通过 ZeroTier 互相通信，并由 hAP ax³ 决定还允许哪些设备加入。

## 开始之前 {#before-you-begin}

- hAP ax³ 使用默认配置：互联网连接位于 `ether1`，并启用默认防火墙。
- 办公室路由器是 ARM 或 ARM64 路由器：`/system/resource/print` 显示 `architecture-name: arm` 或 `arm64`。`zerotier` 软件包仅适用于这两种架构；hAP ax³ 属于 ARM64。
- 设置期间可以访问办公室路由器：更改 Device-mode 时需要有人在路由器旁确认，而安装软件包会重启路由器。
- 办公室路由器同样使用默认防火墙。如果路由器上存在其他防火墙规则，请将本指南中的规则放在丢弃输入流量的规则之前。
- 两台路由器都能访问互联网。即使在控制器就是您自己的路由器的情况下，路由器也会通过互联网上的 ZeroTier 根服务器相互发现并找到控制器。
- 两个网络均未使用子网 `172.27.27.0/24`。

## 在 Device-mode 中开启 ZeroTier {#turn-on-zerotier-in-device-mode}

Device-mode 可能会关闭 ZeroTier。请在两台路由器上检查：

```ros
/system/device-mode/print
```

如果输出显示 `zerotier: no`，请运行 `/system/device-mode/update zerotier=yes`，并按照 [Device mode](/docs/system-information-and-utilities/device-mode) 中所述，在路由器上确认更改。

## 安装 zerotier 软件包 {#install-the-zerotier-package}

在两台路由器上，加载软件包列表，将 `zerotier` 标记为安装，然后应用更改。路由器会下载该软件包并重启：

```ros
/system/package/update/check-for-updates
/system/package/enable zerotier
/system/package/apply-changes
```

如果改为从文件安装软件包，请参阅 [软件包](/docs/getting-started/installation-and-upgrade/packages)。

## 在 hAP ax³ 上创建网络 {#create-the-network-on-the-hap-ax}

启用默认的 ZeroTier 实例 `zt1`。其注释中提到了 ZeroTier Central，但同一个实例也承载你自己的控制器：

```ros
/zerotier/enable zt1
/zerotier/print
```

等待实例出现 `R`（在线）标志：

```text
Flags: R - ONLINE
Columns: NAME, PORT
#   NAME  PORT
;;; ZeroTier Central controller - https://my.zerotier.com/
0 R zt1   9993
```

该标志表示路由器能够访问 ZeroTier 的根服务器。在实例运行之前，新网络无法获得网络 ID，因此请仅在此步骤完成后再创建网络。

创建网络并将 hAP ax³ 加入该网络：

```ros
/zerotier/controller/add instance=zt1 name=home-net private=yes \
    ip-range=172.27.27.10-172.27.27.20 routes=172.27.27.0/24
/zerotier/interface/add instance=zt1 name=zt-home \
    network=[/zerotier/controller/get [find name=home-net] network]
```

- `private=yes` 只允许已授权成员加入网络。使用 `private=no` 时，任何知道网络 ID 的设备在加入时都会获得授权。
- `routes=172.27.27.0/24` 为成员提供通往网络子网的路由。只有当 `routes` 中包含成员对应的子网时，成员才能获得地址：缺少该子网时，已授权成员无法从 `ip-range` 获得地址。
- `ip-range` 是供没有固定地址的成员使用的地址池。本指南中两台路由器都使用固定地址，该地址池用于之后添加的成员。

检查网络、新接口和成员列表：

```ros
/zerotier/controller/print
/zerotier/interface/print
/zerotier/controller/member/print
```

```text
Columns: INSTANCE, NAME, NETWORK, PRIVATE
# INSTANCE  NAME      NETWORK           PRIVATE
0 zt1       home-net  086bc0f47bb51c5e  yes    

Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME     MAC-ADDRESS        NETWORK           STATUS       
0 zt-home  5E:14:DE:BB:00:BB  086bc0f47bb51c5e  ACCESS_DENIED

Columns: NETWORK, ZT-ADDRESS
#  NETWORK   ZT-ADDRESS
0  home-net  086bc0f47b
```

网络 ID（此处为 `086bc0f47bb51c5e`）是其他路由器加入网络时使用的标识。hAP ax³ 作为成员位于其自己的网络中，但尚未获得授权，因此其接口显示 `ACCESS_DENIED`。成员列表会以 ZeroTier 地址显示它，该地址同时也是网络 ID 的前十个字符。成员列表可能需要几秒钟才会显示新成员。

## 授权 hAP ax³ {#authorize-the-hap-ax}

在 hAP ax³ 自己的网络中授权该设备，并为其分配地址 `172.27.27.1`。使用成员列表中的 ZeroTier 地址：

```ros
/zerotier/controller/member/set [find zt-address=086bc0f47b] \
    authorized=yes name=home ip-address=172.27.27.1
```

该地址不必位于 `ip-range` 中。检查接口是否已启用并具有该地址：

```ros
/zerotier/interface/print
/ip/address/print where interface=zt-home
```

```text
Flags: R - RUNNING
Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
#   NAME     MAC-ADDRESS        NETWORK           NETWORK-NAME  STATUS
0 R zt-home  5E:14:DE:BB:00:BB  086bc0f47bb51c5e  home-net      OK    

Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE, VRF
#   ADDRESS         NETWORK      INTERFACE  VRF 
0 D 172.27.27.1/24  172.27.27.0  zt-home    main
```

## 加入办公室路由器 {#join-the-office-router}

在办公室路由器上，启用实例并使用 hAP ax³ 的网络 ID 加入网络。该接口的名称与 hAP ax³ 上的相同，因此本指南后续的防火墙规则在两台路由器上完全一致：

```ros
/zerotier/enable zt1
/zerotier/interface/add instance=zt1 name=zt-home \
    network=086bc0f47bb51c5e
```

检查路由器的 ZeroTier 地址和接口：

```ros
/zerotier/print detail
/zerotier/interface/print
```

```text
Flags: R - ONLINE
0  R ;;; ZeroTier Central controller - https://my.zerotier.com/
     name="zt1" disabled=no port=9993 interfaces=all route-distance=1
     backup-priorities=""
     identity.public="daf4d8238e:0:a816684eac8f759140345a147ac0d38ddb76043f2f45
        a97eaee586d20409a8797fb5bc436afbc248f6e16136015ae3005c1a6b9dde20fa620a6
        84cc891adb52d" state="running"

Columns: NAME, MAC-ADDRESS, NETWORK, STATUS
# NAME     MAC-ADDRESS        NETWORK           STATUS                  
0 zt-home  5E:C6:41:A3:D7:4E  086bc0f47bb51c5e  REQUESTING_CONFIGURATION
```

`identity.public` 的前十个字符是路由器的 ZeroTier 地址，此处为 `daf4d8238e`。路由器查找控制器时，状态为 `REQUESTING_CONFIGURATION`；当控制器收到其请求后，状态变为 `ACCESS_DENIED`。

## 授权办公室路由器 {#authorize-the-office-router}

在 hAP ax³ 上，办公室路由器现在已出现在成员列表中，但没有 `A`（已授权）标志：

```ros
/zerotier/controller/member/print
```

```text
Flags: A - AUTHORIZED
Columns: NAME, NETWORK, ZT-ADDRESS, IP-ADDRESS
#   NAME  NETWORK   ZT-ADDRESS  IP-ADDRESS 
0 A home  home-net  086bc0f47b  172.27.27.1
1         home-net  daf4d8238e
```

hAP ax³ 本身没有 `LAST-SEEN`。任何知道网络 ID 的 ZeroTier 设备都可以请求加入，并会出现在此列表中。该列表只显示设备的 ZeroTier 地址，因此只授权你已知的地址，例如设备所有者提供的地址。将地址与办公室路由器进行比对，然后使用地址 `172.27.27.2` 进行授权：

```ros
/zerotier/controller/member/set [find zt-address=daf4d8238e] \
    authorized=yes name=office ip-address=172.27.27.2
```

在办公室路由器上，该接口变为 `OK` 并获取地址：

```ros
/zerotier/interface/print
/ip/address/print where interface=zt-home
```

```text
Flags: R - RUNNING
Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
#   NAME     MAC-ADDRESS        NETWORK           NETWORK-NAME  STATUS
0 R zt-home  5E:C6:41:A3:D7:4E  086bc0f47bb51c5e  home-net      OK    

Flags: D - DYNAMIC
Columns: ADDRESS, NETWORK, INTERFACE, VRF
#   ADDRESS         NETWORK      INTERFACE  VRF 
3 D 172.27.27.2/24  172.27.27.0  zt-home    main
```

## 让成员能够访问路由器 {#let-the-members-reach-the-routers}

默认防火墙会丢弃来自不在 `LAN` 列表中的接口、发往路由器的流量，而 ZeroTier 接口不在该列表中。Ping 可以正常工作，因为默认防火墙接受 ICMP，但发往路由器的其他流量（例如 WebFig）则不行。在两台路由器上，在默认丢弃规则之前接受来自 ZeroTier 接口的流量：

```ros
/ip/firewall/filter/add chain=input action=accept \
    in-interface=zt-home comment="ZeroTier members" \
    place-before=[find comment="defconf: drop all not coming from LAN"]
```

该规则接受网络所有已授权成员发往路由器的全部流量，也包括之后授权的成员。

## 检查连接 {#check-the-connection}

在办公室路由器上，对 hAP ax³ 执行 Ping，并打开其 WebFig 页面：

```ros
/ping 172.27.27.1 count=3
/tool/fetch url="http://172.27.27.1/" output=none
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 172.27.27.1                                56  64 41ms358us 
    1 172.27.27.1                                56  64 719us     
    2 172.27.27.1                                56  64 708us     
    sent=3 received=3 packet-loss=0% min-rtt=708us avg-rtt=14ms261us 
   max-rtt=41ms358us 

  status: requesting

      status: finished
        code: 200     
  downloaded: 1KiB    
       total: 1KiB    
    duration: 1s      
```

`status: finished` 表明防火墙规则工作正常。若没有该规则，Ping 可用，但 Fetch 会以 `failure: timeout connecting` 结束。`/tool/fetch` 需要在 [Device mode](/docs/system-information-and-utilities/device-mode) 中允许 `fetch`。

在 hAP ax³ 上，两个成员均已授权，且新规则的计数器持续增长：

```ros
/zerotier/controller/member/print
/ip/firewall/filter/print stats where comment="ZeroTier members"
```

```text
Flags: A - AUTHORIZED
Columns: NAME, NETWORK, ZT-ADDRESS, IP-ADDRESS, LAST-SEEN
#   NAME    NETWORK   ZT-ADDRESS  IP-ADDRESS   LAST-SEEN
0 A home    home-net  086bc0f47b  172.27.27.1           
1 A office  home-net  daf4d8238e  172.27.27.2  1s740ms  

Columns: CHAIN, ACTION, BYTES, PACKETS
# CHAIN  ACTION  BYTES  PACKETS
;;; ZeroTier members
1 input  accept     60        1
```

## 从网络中移除路由器 {#remove-a-router-from-the-network}

要将路由器从网络中移除，请在 hAP ax³ 上取消其授权：

```ros
/zerotier/controller/member/set [find name=office] authorized=no
```

路由器之间的流量随即停止。在 hAP ax³ 上，对办公室路由器的 Ping 失败：

```ros
/ping 172.27.27.2 count=3
```

```text
  SEQ HOST                                     SIZE TTL TIME       STATUS      
    0 172.27.27.2                                                  timeout     
    1 172.27.27.2                                                  timeout     
    2 172.27.27.2                                                  timeout     
    sent=3 received=0 packet-loss=100% 
```

稍后，办公室路由器上的接口状态变为 `ACCESS_DENIED`，而地址仍保留在该接口上：

```text
Columns: NAME, MAC-ADDRESS, NETWORK, NETWORK-NAME, STATUS
# NAME     MAC-ADDRESS        NETWORK           NETWORK-NAME  STATUS       
0 zt-home  5E:C6:41:A3:D7:4E  086bc0f47bb51c5e  home-net      ACCESS_DENIED
```

要重新允许该路由器加入，请在同一个条目上设置 `authorized=yes`。办公室路由器会持续请求加入：其条目留在成员列表中却没有 `A` 标志，并且其 `LAST-SEEN` 不断变化。如果使用 `/zerotier/controller/member/remove` 移除该条目，则下次该路由器发起请求时，条目会重新出现，处于未授权状态且没有地址。要停止这些请求，请在办公室路由器上移除 `zt-home` 接口。

## 技术细节 {#technical-details}

- 网络 ID 的前十位十六进制数字是控制器实例的 ZeroTier 地址。每次执行 `/zerotier/controller/add` 都会创建一个新的网络 ID。移除后重新添加的网络具有不同的 ID，成员将使用新 ID 加入。
- 成员通过 ZeroTier 的根服务器访问控制器。在没有互联网访问的情况下，路由器会保持在 `REQUESTING_CONFIGURATION` 状态，不会出现在控制器的成员列表中，即使它与控制器位于同一 LAN 也是如此。
- 未设置 `ip-address` 的成员在获得授权时会从 `ip-range` 获取地址。随后控制器会在成员列表中显示该地址。
- `/zerotier/print detail` 显示公共身份。`identity` 属性还保存实例的私钥：`/export` 不会输出它，`/export show-sensitive` 会将其连同控制器的网络和成员一起输出。请妥善保管此类导出文件，不要外泄。

## 相关页面 {#related-pages}

- [ZeroTier](/docs/virtual-private-networks/zerotier)：加入由 ZeroTier Central 或其他控制器管理的网络，以及 ZeroTier 的网络要求。
- CLI 参考：[`/zerotier`](/docs/virtual-private-networks/zerotier)、[`/zerotier/controller`](/docs/cli-reference/zerotier/controller)、[`/zerotier/controller/member`](/docs/cli-reference/zerotier/controller/member)、[`/zerotier/interface`](/docs/cli-reference/zerotier/interface)。
