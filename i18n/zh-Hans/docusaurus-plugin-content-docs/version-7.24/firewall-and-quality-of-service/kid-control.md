---
title: "Kid Control"
description: 'Kid Control is a RouterOS feature allowing parental control over LAN devices by setting daily internet access schedules, bandwidth limits, and device-specific restrictions through profiles and firewall rules.'
tags:
  - 'kid-control'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/kid-control
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T07:12:47.148Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

**子菜单：** `/ip/kid-control`

“Kid Control”是一项家长控制功能，用于限制 LAN 设备的互联网连接。

## 属性说明 {#property-description}

在此菜单中，可为每个孩子创建配置文件，并限制互联网访问。

| 属性 | 说明 |
| :-- | :-- |
| **name** (*string*) | 儿童配置的名称 |
| **mon,tue,wed,thu,fri,sat,sun** (*time*) | 一周中的每一天。允许访问互联网的时间 |
| **disabled** (*yes \| no*) | 该配置是否被禁用 |
| **rate-limit** (*string*) | 每个流可用的最大数据速率 |
| **tur-mon,tur-tue,tur-wed,tur-thu,tur-fri,tur-sat,tur-sun** (*time*) | 不限速时间。互联网访问不限速的时间 |

不限速速率参数的优先级高于 rate-limit 参数。

## 设备 {#devices}

**子菜单：** `/ip/kid-control/device`

此子菜单包含有关是否有多个设备连接到互联网的信息（手机、平板电脑、游戏主机、电视等）。设备通过从 ARP 表中获取的 MAC 地址进行标识。对应的 IP 地址也从该表获取。

| 属性 | 描述 |
| :-- | :-- |
| **name** (*string*) | 设备名称 |
| **mac-address** (*string*) | 设备的 MAC 地址 |
| **user** (*string*) | 将设备追加到的配置文件 |
| **reset-counters** (*[id, name]*) | 重置 bytes-up 和 bytes-down 计数器。 |

## 应用示例 {#application-example}

以下示例将限制 Peter 的手机访问：

- 在周一、周三和周五禁用互联网访问
- 在以下时间允许无限制互联网访问：
  - 周二
  - 周四 11:00-22:00
  - 周日 15:00-21:00
- 在周六 18:30-22:00 将 Peter 的手机带宽限制为 3Mbps

```ros
[admin@MikroTik] > /ip/kid-control/add name=Peter mon="" tur-tue="00:00-24h" wed="" tur-thu="11:00-22:00" fri="" sat="18:30-22:00" tur-sun="15h-21h" rate-limit=3M
[admin@MikroTik] > /ip/kid-control/device/add name=Mobile-phone user=Peter mac-address=FF:FF:FF:ED:83:63
```

互联网访问限制通过添加动态防火墙过滤规则或简单队列规则实现。以下是防火墙过滤规则示例：

```ros
[admin@MikroTik] > /ip/firewall/filter/print

1  D ;;; Mobile-phone, kid-control
      chain=forward action=reject src-address=192.168.88.254 

2  D ;;; Mobile-phone, kid-control
      chain=forward action=reject dst-address=192.168.88.254
```

动态创建的简单队列：

```ros
[admin@MikroTik] > /queue/simple/print
Flags: X - disabled, I - invalid, D - dynamic 

 1  D ;;; Mobile-phone, kid-control
      name="queue1" target=192.168.88.254/32 parent=none packet-marks="" priority=8/8 queue=default-small/default-small limit-at=3M/3M max-limit=3M/3M burst-limit=0/0 
      burst-threshold=0/0 burst-time=0s/0s bucket-size=0.1/0.1  
```

可以监控特定设备的数据使用量：

```ros
[admin@MikroTik] > /ip/kid-control/device/print stats

Flags: X - disabled, D - dynamic, B - blocked, L - limited, I - inactive 
 #    NAME                                                                                                                 IDLE-TIME    RATE-DOWN   RATE-UP   BYTES-DOWN     BYTES-UP
 1 BI Mobile-phone                                                                                                               30s         0bps      0bps    3438.1KiB       8.9KiB
```

It is also possible to **pause** Internet access for the created kids; it will restrict all access until **resume** is used, which will continue with configured settings:

```ros
[admin@MikroTik] > /ip/kid-control/pause Peter 
[admin@MikroTik] > /ip/kid-control/print
Flags: X - disabled, P - paused, B - blocked, L - rate-limited 
 #   NAME                                                                                                                    SUN      MON      TUE      WED      THU      FRI      SAT     
 0 PB Peter                                                                                                                 15h-21h                             11h-22h          18:30h-22h  
```
