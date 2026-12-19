---
sidebar_key: "firewall-and-quality-of-service/kid-control"
sidebar_position: 5
title: "Kid Control"
description: "Kid Control 限制孩子设备的互联网访问：每周每天的允许时段、速率限制，以及暂停和恢复。RouterOS 通过 MAC 地址识别设备。"
tags:
  - 'kid-control'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/kid-control
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:45:58.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Kid Control 是一项家长控制功能，用于限制本地网络中设备的互联网访问。为每个孩子创建一个配置文件，设置每天允许访问互联网的时段，并将孩子的设备添加到该配置文件中，路由器会根据该配置文件阻止或限制这些设备。

设备通过 MAC 地址进行识别。路由器从 ARP 表中获取设备的 IP 地址，并为该地址添加防火墙规则和队列。

## 限制孩子的设备 {#limit-the-devices-of-a-child}

本示例为 Anna 创建配置文件。她的设备在上学日 16:00 至 20:00、周末 9:00 至 21:00 可访问互联网，每个方向的速率限制为 5 Mbps：

```ros
/ip/kid-control
add name=Anna mon=16h-20h tue=16h-20h wed=16h-20h thu=16h-20h \
    fri=16h-20h sat=9h-21h sun=9h-21h rate-limit=5M
```

按 MAC 地址将孩子的每台设备添加到配置文件。将示例中的 MAC 地址替换为该设备的地址。列表 `/ip/kid-control/device/print` 会显示路由器已发现的设备的 MAC 地址。

```ros
/ip/kid-control/device
add name=Tablet user=Anna mac-address=00:00:5E:00:53:63
```

许多手机和平板电脑会为每个 Wi-Fi 网络使用私有随机 MAC 地址。如果设备地址发生变化，配置文件将不再匹配该设备：请在设备上为你的网络关闭私有地址。

配置文件包含三类设置：

- `mon`、`tue`、`wed`、`thu`、`fri`、`sat` 和 `sun` 设置每天允许访问互联网的时间。空值（例如 `mon=""`）表示当天不允许访问。未设置的那天保持默认值：周一至周四 7h-21h，周五 7h-22h，周六 6h-22h，周日 6h-21h。
- `rate-limit` 限制每台设备在允许时间段内每个方向的数据速率。
- `tur-mon` 至 `tur-sun` 设置每天不应用速率限制的时间（“time unlimited rate”）。这些设置本身不会允许访问：在当天允许时间之外，设备仍处于阻断状态。

这些时间范围使用路由器时钟：请检查 `/system/clock` 显示的时间和时区是否正确。

Kid Control 基于设备的 IPv4 地址工作。

### 无速率限制的时段 {#hours-without-a-rate-limit}

Peter 的该配置文件使用了全部三类设置：

```ros
/ip/kid-control
add name=Peter mon="" tur-tue="00:00-24h" wed="" \
    tur-thu="11:00-22:00" fri="" sat="18:30-22:00" \
    tur-sun="15h-21h" rate-limit=3M
```

```ros
/ip/kid-control/device
add name=Mobile-phone user=Peter mac-address=00:00:5E:00:53:64
```

本周 Peter 的手机获得如下访问安排：

- 周一、周三和周五：无访问权限。
- 周二：7:00 至 21:00 可访问，为默认设置，不限速。
- 周四：7:00 至 21:00 可访问，为默认设置。11:00 前限速 3 Mbps，之后不限速。
- 周六：18:30 至 22:00 可访问，限速 3 Mbps。
- 周日：6:00 至 21:00 可访问，为默认设置。15:00 前限速 3 Mbps，之后不限速。

## 检查状态 {#check-the-state}

配置文件列表会显示孩子的设备当前是被阻止（`B`）、限速（`L`）还是暂停（`P`）。列表只显示已设置值的日期；`print detail` 显示所有设置。以下是 Anna 的配置文件在周三 15:00（允许时间之前）和 17:00 时的显示：

```ros
/ip/kid-control/print
```

```text
Flags: B - BLOCKED
Columns: NAME, SUN, MON, TUE, WED, THU, FRI, SAT
#   NAME  SUN     MON      TUE      WED      THU      FRI      SAT   
0 B Anna  9h-21h  16h-20h  16h-20h  16h-20h  16h-20h  16h-20h  9h-21h
```

```text
Flags: L - RATE-LIMITED
Columns: NAME, SUN, MON, TUE, WED, THU, FRI, SAT
#   NAME  SUN     MON      TUE      WED      THU      FRI      SAT   
0 L Anna  9h-21h  16h-20h  16h-20h  16h-20h  16h-20h  16h-20h  9h-21h
```

这是 Peter 在周一的配置文件：

```ros
/ip/kid-control/print
```

```text
Flags: B - BLOCKED
Columns: NAME, SUN, TUE, THU, SAT
#   NAME   SUN     TUE     THU     SAT       
;;; Unlimited Rate does not grant access, it only changes the Rate Limit
0 B Peter  6h-21h  7h-21h  7h-21h  18h30m-22h
```

配置文件上方的一行是来自路由器的提示：“time unlimited rate”范围本身不允许访问。

要查看每台设备已使用的数据量，请打印设备统计信息。该列表还会通过 `D` 标志显示路由器检测到的其他设备。在此输出中，Peter 的手机已被限速：

```ros
/ip/kid-control/device/print stats
```

```text
Flags: D - DYNAMIC, L - LIMITED
Columns: NAME, IDLE-TIME, RATE-DOWN, RATE-UP, BYTES-DOWN, BYTES-UP
#   NAME          IDLE-TIME  RATE-DOWN  RATE-UP  BYTES-DOWN  BYTES-UP
0 D               1m48s      0bps       0bps     0           1020    
1 D               0s         0bps       0bps     2892        1872    
2 D                          0bps       0bps     0           0       
3 D               1s         0bps       0bps     98.7KiB     132.8KiB
4 D                          0bps       0bps     0           0       
5 L Mobile-phone  0s         0bps       0bps     3240        3240    
```

要将设备的计数器重置为零，请使用 `/ip/kid-control/device/reset-counters [find name=Mobile-phone]`。

## 路由器如何阻止和限制 {#how-the-router-blocks-and-limits}

Kid Control 会添加动态防火墙规则和队列。你无需自行添加防火墙规则。本节的输出来自 Peter 的配置文件。

路由器在防火墙过滤器的 `forward` 链顶部添加一条注释为“jump to kid-control rules”的规则，并将其规则放入 `kid-control` 链。当设备被阻止时，该链有两条拒绝来自和发往该设备的数据包的规则：

```ros
/ip/firewall/filter/print where dynamic and comment~"kid"
```

```text
Flags: D - DYNAMIC
0 D ;;; Mobile-phone, kid-control
    chain=kid-control action=reject src-address=10.0.0.2
 
1 D ;;; Mobile-phone, kid-control
    chain=kid-control action=reject dst-address=10.0.0.2
```

当设备被限速时，路由器会为其添加一个动态简单队列：

```ros
/queue/simple/print where dynamic
```

```text
Flags: D - DYNAMIC
0 D ;;; Mobile-phone, kid-control
    name="queue1" target=10.0.0.2/32 parent=none packet-marks="" priority=8/8
    queue=default-small/default-small limit-at=3M/3M max-limit=3M/3M
    burst-limit=0/0 burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1
```

`kid-control` 链随后包含用于接受该设备已建立连接的规则。由于跳转规则位于 `forward` 链的顶部，这些规则会排在默认防火墙的 FastTrack 规则之前。

## 暂停与恢复 {#pause-and-resume}

要立即阻止某位儿童的所有设备（无论计划如何设置），请暂停该配置文件。执行 `resume` 可恢复按计划生效。

```ros
/ip/kid-control/pause Anna
/ip/kid-control/print
```

```text
Flags: P - PAUSED, B - BLOCKED
Columns: NAME, SUN, MON, TUE, WED, THU, FRI, SAT
#   NAME  SUN     MON      TUE      WED      THU      FRI      SAT   
0 P Anna  9h-21h  16h-20h  16h-20h  16h-20h  16h-20h  16h-20h  9h-21h
```

```ros
/ip/kid-control/resume Anna
```

禁用的配置文件（`disabled=yes`）不会限制其设备。

删除配置文件时，同时从 `/ip/kid-control/device` 中删除其设备：路由器会保留设备条目，而这些条目已不再属于任何配置文件。

所有属性均在 [`/ip/kid-control`](/docs/firewall-and-quality-of-service/kid-control) 和 [`/ip/kid-control/device`](/docs/cli-reference/ip/kid-control/device) 的 CLI 参考中说明。
