---
sidebar_key: "network-management/openflow"
sidebar_position: 4
title: "OpenFlow"
description: "RouterOS 支持 OpenFlow 协议 1.0 和 1.3，用于 SDN 集成，可通过访问交换机数据路径的控制器应用实现集中式流量管理。它包含基本的统计支持，并且需要谨慎配置，以避免启用 OpenFlow 的接口干扰正常的网络运行。"
tags:
  - 'openflow'
  - 'sdn'
source: https://manual.mikrotik.com/docs/network-management/openflow
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:45:35.955Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

RouterOS 支持 OpenFlow [1.0](https://opennetworking.org/wp-content/uploads/2013/04/openflow-spec-v1.0.0.pdf) 和 [1.3](https://opennetworking.org/wp-content/uploads/2014/10/openflow-spec-v1.3.0.pdf)，可在 OpenFlow 控制器与 OpenFlow 代理之间进行通信。

OpenFlow 用于在软件定义网络（SDN）中集中管理网络设备。

OpenFlow 控制器上的应用可以访问交换机的数据通路，并执行自定义任务，例如流引导和流量监控。

控制器将流发送到代理的流表中进行添加。数据包的查找、修改和转发均基于代理的流表。

RouterOS 在未使用“goto table”流的简单环境中支持 OpenFlow 快速路径。

OpenFlow 会覆盖常规数据包处理。在作为 OpenFlow 交换机端口的接口上接收的数据包不会经过常规网络栈，除非 OpenFlow 控制器设置了允许此行为的流；例如，此类端口上的 IP 地址不会应答。配置 OpenFlow 时，注意不要禁用对设备的访问：应通过非 OpenFlow 端口管理路由器并连接控制器。

OpenFlow 支持位于 `openflow` 额外软件包中（请参阅 [软件包](/docs/getting-started/installation-and-upgrade/packages)）。

与控制器断开连接时，路由器会保留已安装的流并据此转发；不会回退到常规转发。路由器连接到 `controllers` 中的控制器，或监听 `passive-port` 以等待控制器连接；TLS 连接使用 `certificate` 和 `verify-peer`（请参阅 [CLI 参考](/docs/network-management/openflow)）。

## 支持的基本功能 {#supported-basic-capabilities}

- OFPC\_FLOW\_STATS
- OFPC\_TABLE\_STATS
- OFPC\_PORT\_STATS
- OFPC\_GROUP\_STATS

## 不支持的基本功能 {#unsupported-basic-capabilities}

- OFPC\_IP\_REASM
- OFPC\_QUEUE\_STATS
- OFPC\_PORT\_BLOCKED

## 不支持的配置参数和操作（版本 1） {#unsupported-configuration-parameters-and-actions-version-1}

- OFPAT\_SET\_NW\_SRC
- OFPAT\_SET\_NW\_DST
- OFPAT\_SET\_NW\_TOS
- OFPAT\_SET\_TP\_SRC
- OFPAT\_SET\_TP\_DST
- OFPAT\_ENQUEUE
- OFPAT\_VENDOR

## 不支持的配置参数和操作（版本 1.3） {#unsupported-configuration-parameters-and-actions-version-13}

- OFPT\_SET\_ASYNC
- OFPAT\_SET\_NW\_TTL
- OFPAT\_DEC\_NW\_TTL
- OFPAT\_COPY\_TTL\_OUT
- OFPAT\_COPY\_TTL\_IN

## 配置示例 {#configuration-example}

此示例由位于 192.0.2.10 的 [Faucet](https://faucet.nz/) 控制器控制，在 ether2 和 ether3 之间转发未标记数据包。

```routeros
/openflow
add controllers=tcp/192.0.2.10/6653 datapath-id=1/52:54:00:AA:00:01 \
    disabled=no name=faucet

/openflow/port
add disabled=no interface=ether2 port-id=1 switch=faucet
add disabled=no interface=ether3 port-id=2 switch=faucet
```

:::note
如果还要使用 Gauge，请将 Gauge 的 IP 地址和端口添加到 controllers 列表。在此示例中，6654 是 Gauge 端口：`controllers=tcp/192.0.2.10/6653,tcp/192.0.2.10/6654`
:::

在 Faucet 配置（`faucet.yaml`）中，`dp_id` 必须与 RouterOS 配置中的 `datapath-id` 相匹配，采用十六进制格式（`1/52:54:00:AA:00:01` → `0x0001525400aa0001`），接口编号即 `port-id` 值：

```yaml
vlans:
    100:
        description: "untagged"

acls:
    1:
        - rule:
            actions:
                allow: 1

dps:
    test_switch:
        dp_id: 0x0001525400aa0001
        hardware: "Generic"
        drop_broadcast_source_address: false
        drop_spoofed_faucet_mac: false
        interfaces:
            1:
                name: "h1"
                description: "host1"
                native_vlan: 100
                acl_in: 1
            2:
                name: "h2"
                description: "host2"
                native_vlan: 100
                acl_in: 1
```

控制器连接后，ether2 和 ether3 上的主机可相互通信，Faucet 安装的流位于 `/openflow/flow` 菜单中。使用 `version=default` 时，路由器与 Faucet 就 OpenFlow 1.3 达成一致，在流中显示为 `version=4`。Faucet 使用多个表；此处显示表 0：

```routeros
/openflow/flow/print detail where table-id=0
```

```text
0  switch=faucet version=4 match=" []" actions=" []"
   info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
      removenotify 0" table-id=0

1  switch=faucet version=4 match=" [ { inport=00000002 } ]"
   actions=" [ { goto=1 } ]"
   info="priority 20480, idletimeout 0, hardtimeout 0, cookie 1524372928,
      removenotify 0" table-id=0

2  switch=faucet version=4 match=" [ { inport=00000001 } ]"
   actions=" [ { goto=1 } ]"
   info="priority 20480, idletimeout 0, hardtimeout 0, cookie 1524372928,
      removenotify 0" table-id=0
```

Faucet 的完整流表展示了其流水线：表 0 检查输入端口，表 1 为未打标签的数据包添加 VLAN 100，表 2 将未知源地址发送到控制器（端口 `4294967293`）进行学习，表 3 转发到已学习的目的地，表 4 执行泛洪。已学习的流具有超时时间：

<details>
<summary>All flows</summary>

```text
 0  switch=faucet version=4 match=" [ { ethdst_m=01000cccccccffffffffffff } ]"
    actions=" []"
    info="priority 8240, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 1  switch=faucet version=4 match=" [ { ethdst_m=01000ccccccdffffffffffff } ]"
    actions=" []"
    info="priority 8240, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 2  switch=faucet version=4 match=" [ { ethdst_m=0180c2000000fffffffffff0 } ]"
    actions=" []"
    info="priority 8236, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 3  switch=faucet version=4
    match=" [ { ethdst_m=0180c2000000ffffff000000 }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } }; { output={ port=2; max_len=0 } } ] } ]"
    info="priority 8216, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 4  switch=faucet version=4
    match=" [ { ethdst_m=01005e000000ffffff000000 }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } }; { output={ port=2; max_len=0 } } ] } ]"
    info="priority 8216, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 5  switch=faucet version=4
    match=" [ { ethdst_m=333300000000ffff00000000 }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } }; { output={ port=2; max_len=0 } } ] } ]"
    info="priority 8208, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 6  switch=faucet version=4 match=" [ { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } }; { output={ port=2; max_len=0 } } ] } ]"
    info="priority 8192, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 7  switch=faucet version=4 match=" []" actions=" []"
    info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

 8  switch=faucet version=4 match=" []" actions=" [ { goto=4 } ]"
    info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=3

 9  switch=faucet version=4 match=" [ { ethtype=9000 } ]" actions=" []"
    info="priority 20490, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=2

10  switch=faucet version=4 match=" [ { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { output={ port=4294967293; max_len=96 } }
       ] }; { goto=3 } ]"
    info="priority 4096, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=2

11  switch=faucet version=4 match=" []" actions=" [ { goto=3 } ]"
    info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=2

12  switch=faucet version=4 match=" []" actions=" []"
    info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=1

13  switch=faucet version=4 match=" []" actions=" []"
    info="priority 0, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=0

14  switch=faucet version=4
    match=" [ { ethdst_m=ffffffffffffffffffffffff }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } }; { output={ port=2; max_len=0 } } ] } ]"
    info="priority 8240, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=4

15  switch=faucet version=4 match=" [ { inport=00000002 }; { vlanvid=0000 } ]"
    actions=" [ { apply-actions= [ { pushvlan={ ethertype=33024 } }; {
       setfield={ vlanvid=1064 } } ] }; { goto=2 } ]"
    info="priority 4096, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=1

16  switch=faucet version=4 match=" [ { inport=00000002 } ]"
    actions=" [ { goto=1 } ]"
    info="priority 20480, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=0

17  switch=faucet version=4 match=" [ { inport=00000001 }; { vlanvid=0000 } ]"
    actions=" [ { apply-actions= [ { pushvlan={ ethertype=33024 } }; {
       setfield={ vlanvid=1064 } } ] }; { goto=2 } ]"
    info="priority 4096, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=1

18  switch=faucet version=4 match=" [ { inport=00000001 } ]"
    actions=" [ { goto=1 } ]"
    info="priority 20480, idletimeout 0, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=0

19  switch=faucet version=4
    match=" [ { ethdst=525400bb0001 }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=1;
       max_len=0 } } ] } ]"
    info="priority 8192, idletimeout 403, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=3

20  switch=faucet version=4
    match=" [ { ethdst=525400bb0002 }; { vlanvid=1064 } ]"
    actions=" [ { apply-actions= [ { popvlan={} }; { output={ port=2;
       max_len=0 } } ] } ]"
    info="priority 8192, idletimeout 445, hardtimeout 0, cookie 1524372928,
       removenotify 0" table-id=3

21  switch=faucet version=4
    match=" [ { inport=00000002 }; { ethsrc=525400bb0002 }; { vlanvid=1064 } ]"
    actions=" [ { goto=3 } ]"
    info="priority 8191, idletimeout 0, hardtimeout 295, cookie 1524372928,
       removenotify 0" table-id=2

22  switch=faucet version=4
    match=" [ { inport=00000001 }; { ethsrc=525400bb0001 }; { vlanvid=1064 } ]"
    actions=" [ { goto=3 } ]"
    info="priority 8191, idletimeout 0, hardtimeout 253, cookie 1524372928,
       removenotify 0" table-id=2
```

</details>

要查看流量统计信息，请使用 `stats` 参数：

```routeros
/openflow/flow/print stats where table-id=0
```

```text
Columns: SWITCH, MATCH, BYTES, PACKETS, DURATION
# SWITCH  MATCH                     BYTES  PACKETS  DURATION
0 faucet   []                           0        0  29s820ms
1 faucet   [ { inport=00000002 } ]   1107       11  29s790ms
2 faucet   [ { inport=00000001 } ]   1107       11  29s690ms
```

## 统计 {#statistics}

可通过 `/openflow/print fast-path` 查看快速路径统计信息。对于 Faucet 安装的多表流，不会使用快速路径：

```routeros
/openflow/print fast-path
```

```text
  openflow-fast-path-packets: 0
    openflow-fast-path-bytes: 0
```

端口统计信息位于 `/openflow/port` 菜单中：

```routeros
/openflow/port/print stats
```

```text
Columns: INTERFACE, PORT-ID, RX-BYTES, TX-BYTES, RX-PACKETS, TX-PACKETS
# INTERFACE  PORT-ID  RX-BYTES  TX-BYTES  RX-PACKETS  TX-PACKETS
0 ether2           1      1107       830          11           9
1 ether3           2      1107       830          11           9
```
