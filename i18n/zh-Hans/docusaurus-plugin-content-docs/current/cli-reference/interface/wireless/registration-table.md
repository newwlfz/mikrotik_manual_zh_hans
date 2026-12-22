---
sidebar_key: "cli-reference/interface/wireless/registration-table"
title: "registration-table"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless/registration-table
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/wireless/registration-table
**软件包：** wireless-rep
**类型：** 目录

客户端连接到接入点；在 station 设备上，则是它所连接的接入点。请参阅[无线接口](../../../wireless/abgn/wireless-interface.md)。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="interface" typ="iface_enum">无线客户端所关联的无线接口的名称。</ArgTableRow>
<ArgTableRow arg="radio-name" typ="string">对端的 radio 名称。</ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr">已注册客户端的 MAC 地址。</ArgTableRow>
<ArgTableRow arg="ap" typ="bool">显示已注册设备是否配置为接入点。</ArgTableRow>
<ArgTableRow arg="wds" typ="bool">连接的客户端是否使用 wds。</ArgTableRow>
<ArgTableRow arg="bridge" typ="bool"></ArgTableRow>
<ArgTableRow arg="rx-rate" typ="string">接收数据速率。</ArgTableRow>
<ArgTableRow arg="tx-rate" typ="string"></ArgTableRow>
<ArgTableRow arg="packets" typ="composite { tx: num
, rx: num
 }">已发送和接收的网络层数据包数量。</ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { tx: num
, rx: num
 }">已发送和接收的数据包字节数。</ArgTableRow>
<ArgTableRow arg="frames" typ="composite { tx: num
, rx: num
 }">需要通过无线链路发送的帧数。可将该值与 **hw-frames** 比较，以检查无线重传。</ArgTableRow>
<ArgTableRow arg="frame-bytes" typ="composite { tx: num
, rx: num
 }">已发送和接收的数据字节数，不包括头部信息。</ArgTableRow>
<ArgTableRow arg="hw-frames" typ="composite { tx: num
, rx: num
 }">驱动程序通过无线链路发送的帧数。可将该值与 **frames** 比较，以检查无线重传。</ArgTableRow>
<ArgTableRow arg="hw-frame-bytes" typ="composite { tx: num
, rx: num
 }">已发送和接收的数据字节数，包括头部信息。</ArgTableRow>
<ArgTableRow arg="packed-frames" typ="composite { tx: num
, rx: num
 }">打包为更大帧以进行发送/接收的帧数（成帧）。</ArgTableRow>
<ArgTableRow arg="packed-bytes" typ="composite { tx: num
, rx: num
 }">打包为更大帧以进行发送/接收的字节数（成帧）。</ArgTableRow>
<ArgTableRow arg="tx-frames-timed-out" typ="num"></ArgTableRow>
<ArgTableRow arg="uptime" typ="time">客户端与接入点保持关联的时间。</ArgTableRow>
<ArgTableRow arg="last-activity" typ="time">接口上一次数据发送/接收活动。</ArgTableRow>
<ArgTableRow arg="signal-strength" typ="composite { strength: num
, rate: enum ()
 }">AP 接收到的客户端信号的平均强度。</ArgTableRow>
<ArgTableRow arg="signal-to-noise" typ="num"></ArgTableRow>
<ArgTableRow arg="signal-strength-ch0" typ="num"></ArgTableRow>
<ArgTableRow arg="signal-strength-ch1" typ="num"></ArgTableRow>
<ArgTableRow arg="signal-strength-ch2" typ="num"></ArgTableRow>
<ArgTableRow arg="signal-strength-ch3" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-signal-strength-ch0" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-signal-strength-ch1" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-signal-strength-ch2" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-signal-strength-ch3" typ="num"></ArgTableRow>
<ArgTableRow arg="evm-ch0" typ="num"></ArgTableRow>
<ArgTableRow arg="evm-ch1" typ="num"></ArgTableRow>
<ArgTableRow arg="evm-ch2" typ="num"></ArgTableRow>
<ArgTableRow arg="evm-ch3" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-evm-ch0" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-evm-ch1" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-evm-ch2" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-evm-ch3" typ="num"></ArgTableRow>
<ArgTableRow arg="strength-at-rates" typ="multi { strength-at-rate: super { strength: num
, [rate] @enum ()
, [time]  time
 }
 }">不同速率下的信号强度水平，以及这些速率的使用时间。</ArgTableRow>
<ArgTableRow arg="tx-signal-strength" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-ccq" typ="num">发送时的客户端连接质量（CCQ）。</ArgTableRow>
<ArgTableRow arg="rx-ccq" typ="num">接收时的客户端连接质量（CCQ）。</ArgTableRow>
<ArgTableRow arg="p-throughput" typ="num">预计到给定对等体的近似吞吐量估计值，其中考虑有效传输速率和硬件重试。每 5 秒计算一次。</ArgTableRow>
<ArgTableRow arg="ack-timeout" typ="num">ack-timeout 的当前值。</ArgTableRow>
<ArgTableRow arg="distance" typ="num"></ArgTableRow>
<ArgTableRow arg="nstreme" typ="bool">显示 Nstreme 是否已启用。</ArgTableRow>
<ArgTableRow arg="nstreme-plus" typ="bool"></ArgTableRow>
<ArgTableRow arg="framing-mode" typ="enum (none | best-fit | exact-size) { none:0, best-fit:2, exact-size:3 }">合并帧的方法。</ArgTableRow>
<ArgTableRow arg="framing-limit" typ="num">组合帧的最大大小。</ArgTableRow>
<ArgTableRow arg="framing-current-size" typ="num">组合帧的当前大小。</ArgTableRow>
<ArgTableRow arg="routeros-version" typ="string">已注册客户端的 RouterOS 版本。</ArgTableRow>
<ArgTableRow arg="last-ip" typ="ipAddr">从已注册客户端收到的最后一个 IP 数据包中的 IP 地址。</ArgTableRow>
<ArgTableRow arg="ap-tx-limit" typ="num">AP 上的发送速率限制，单位为比特/秒。</ArgTableRow>
<ArgTableRow arg="client-tx-limit" typ="num">客户端上的发送速率限制，单位为比特/秒。</ArgTableRow>
<ArgTableRow arg="802.1x-port-enabled" typ="bool">是否允许与对端进行数据交换（即是否需要完成 802.1x 认证）。</ArgTableRow>
<ArgTableRow arg="authentication-type" typ="enum (wpa-psk | wpa2-psk | wpa-eap | wpa2-eap) { wpa-psk:0, wpa2-psk:1, wpa-eap:2, wpa2-eap:3 }">用于对端的认证方法。</ArgTableRow>
<ArgTableRow arg="encryption" typ="enum ()">使用的单播加密算法。</ArgTableRow>
<ArgTableRow arg="group-encryption" typ="enum ()">使用的组加密算法。</ArgTableRow>
<ArgTableRow arg="management-protection" typ="bool"></ArgTableRow>
<ArgTableRow arg="compression" typ="bool">该对等端是否使用数据压缩。</ArgTableRow>
<ArgTableRow arg="wmm-enabled" typ="bool">显示 WMM 是否已启用。</ArgTableRow>
<ArgTableRow arg="wmm-ps-enabled" typ="bool"></ArgTableRow>
<ArgTableRow arg="tx-rate-set" typ="string"></ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num"></ArgTableRow>
<ArgTableRow arg="tdma-timing-offset" typ="num">Tdma-timing-offset 与**距离**成正比，约为传播延迟的两倍。AP 会测量该值，以便告知客户端其传输应使用的偏移量——客户端随后从目标传输时间中减去该偏移量，从而补偿传播延迟，使传输在预期时间到达 AP。对于近距离客户端，由于发射器或接收器硬件中可能产生额外的未计入延迟（不同芯片组之间存在差异），此处偶尔会出现较小的负值（例如几微秒）。</ArgTableRow>
<ArgTableRow arg="tdma-tx-size" typ="num">以字节为单位的值，用于指定设备发送的数据单元的大小，可检测该数据单元的丢失（计算 CRC 所基于的数据单元）。通常，该值越大越好，因为开销更小。另一方面，此设置中的较小值并不总能说明连接质量差——如果设备没有足够的待处理数据以使用更大的数据单元（例如仅通过链路进行 ping），该值不会增大。</ArgTableRow>
<ArgTableRow arg="tdma-rx-size" typ="num"></ArgTableRow>
<ArgTableRow arg="tdma-retx" typ="num"></ArgTableRow>
<ArgTableRow arg="tdma-winfull" typ="num"></ArgTableRow>
<ArgTableRow arg="eap-identity" typ="string">客户端在向 RADIUS 服务器进行身份验证时使用的 EAP 身份标识。</ArgTableRow>
</ArgTable>
