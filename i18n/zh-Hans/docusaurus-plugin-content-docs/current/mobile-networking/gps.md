---
sidebar_key: "mobile-networking/gps"
title: "GPS"
description: "本页介绍 MikroTik RouterOS 中的 GPS 配置和监控，涵盖信道选择、坐标格式、GPS 初始化字符串，以及带有 date-and-time、latitude/longitude、altitude、satellites 和 data age 等参数的监控命令。"
tags:
  - 'gps'
source: https://manual.mikrotik.com/docs/mobile-networking/gps
captured_at: '2026-12-23T17:12:36.472Z'
translated_at: "2026-12-23T17:37:19.641Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

本节介绍 GPS 跟踪示例。通过这些示例，可将 RouterOS 的 GPS 数据发送到 HTTP 端点、MQTT 代理和 IoT 平台。

<DocCardList />

## 摘要 {#summary}

**软件包要求：** `gps`
**子菜单：** `/system/gps`
**标准：** `GPS, NMEA 0183, Simple Text Output Protocol`

全球定位系统（GPS）用于确定 GPS 接收机的精确位置。

## 配置属性 {#configuration-properties}

GPS 默认禁用。设置接收器所连接的端口并启用 GPS；下面的基本示例展示了操作步骤。通过 `set-system-time=yes`，RouterOS 会根据 GPS 设置路由器的日期和时间。默认情况下，坐标以 NMEA 格式显示（`coordinate-format=ddmm`）；`dd` 表示十进制度，`dms` 表示度、分、秒。[`/system/gps`](./gps.md) 参考文档介绍了所有属性。

## 监控状态 {#monitoring-status}

**命令：** `/system/gps/monitor`

该命令用于监控从 GPS 接收器接收到的数据。

`data-age` 显示自设备收到最后一条 NMEA 消息以来经过的时间。未定位时，`valid` 为 `no`，`latitude` 和 `longitude` 为 `none`。[`/system/gps/monitor`](../cli-reference/system/gps/monitor.md) 参考文档介绍了所有值。

## 基本示例 {#basic-examples}

检查端口占用情况，因为同一时间只能有一个实例使用串口：

```ros
[admin@MikroTik] /port/print
Flags: I - inactive 
 #   DEVICE NAME                     CHANNELS USED-BY                   BAUD-RATE
 0          serial0                         1 Serial Console            auto    
```

如果只有一个端口且该端口已被控制台占用，请在控制台菜单中释放该端口：

```ros
[admin@MikroTik] > /system/console/print 
Flags: X - disabled, U - used, F - free
 #   PORT                                                                       TERM                                                                     
 0 U serial0                                                                    vt102 

[admin@MikroTik] > /system/console/disable 0   
```

针对您的设备调整端口设置（LtAP mini 保留“auto”）：

```ros
[admin@MikroTik] /port> set 0 baud-rate=4800 parity=odd
[admin@MikroTik] /port> print detail 
Flags: I - inactive 
 0   name="usb1" used-by="" channels=1 baud-rate=4800 data-bits=8 parity=odd stop-bits=1 flow-control=none
```

启用 GPS：

```ros
[admin@MikroTik] /system/gps> set enabled=yes port=usb1
[admin@MikroTik] /system/gps> print 
          enabled: yes
             port: usb1
          channel: 0
     init-channel: 0
      init-string:
  set-system-time: no
```

监控状态：

```ros
[admin@MikroTik] /system/gps> monitor  
        date-and-time: 2021-09-07 08:26:26
             latitude: 56.969689
            longitude: 24.162471
              altitude: 25.799999 m
                speed: 0.759320 km/h
  destination-bearing: none
         true-bearing: 185.500000 deg. True
     magnetic-bearing: 0.000000 deg. Mag
                valid: yes
           satellites: 6
          fix-quality: 1
  horizontal-dilution: 1.3
```

## LtAP 的端口和 GPS 设置 {#port-and-gps-settings-for-ltap}

LtAP 的 GPS 接收器位于名为 `gps` 的端口上，该端口的波特率预设为 115200。选择该端口并启用 GPS：

```ros
/system/gps/set port=gps channel=0 enabled=yes
```

我们还编写了一篇关于实时 GPS 跟踪的深入文章，介绍如何使用脚本和 Web 服务器：[GPS-tracking](./gps/gps-tracking-using-http-post.md)。

### 故障排查 {#troubleshooting}

请注意，有时要让 RouterOS 识别 GPS 模块，需要在 `/port` 菜单中修改 baud-rate 设置。

[LtAP mini](https://mikrotik.com/product/ltap_mini) 内置低增益 GPS 天线，为获得更好的体验，建议使用额外的[外置天线](https://mikrotik.com/product/acgpsa)。

在 GPS 菜单下切换内置天线和外置天线：

```ros
[admin@MikroTik] > /system/gps/set gps-antenna-select=external
```

在部分支持 GPS 的调制解调器上，要实现持续的 GPS 监控，需要发送多条 init 命令；例如 Huawei 卡需要发送 “AT^WPDST=1,AT^WPDGP” init 字符串，才能获得持续监控。
