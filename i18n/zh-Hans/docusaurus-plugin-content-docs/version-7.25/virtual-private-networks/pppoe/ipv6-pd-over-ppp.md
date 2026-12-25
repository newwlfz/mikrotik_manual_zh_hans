---
title: "PPP 上的 IPv6 PD"
description: "本页演示如何在 RouterOS 中通过 PPPoE 配置 IPv6 前缀委派，展示如何在服务器和客户端上设置 DHCPv6-PD 池，包括接口配置及动态前缀委派的验证。"
tags:
  - 'ipv6'
  - 'dhcpv6'
  - 'ppp'
source: https://manual.mikrotik.com/docs/7.25/virtual-private-networks/pppoe/ipv6-pd-over-ppp
captured_at: '2026-12-12T06:33:11.813Z'
sidebar_label: "通过 PPP 实现 IPv6 PD"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

本示例演示如何配置 PPPoE 服务器和客户端以使用 IPv6 前缀委派。

IPv6 前缀可通过 PPP 接口委派。当客户端连接时，PPP 会自动添加一个动态的 [DHCPv6-PD 服务器](../../network-management/dhcp/dhcpv6-server.md)。这样便可在 PPP 接口上运行 DHCPv6 客户端。

### 配置 {#configuration}

### Server

PPP Profiles 下的 dhcpv6-pd-pool 参数用于启用 PPP-PD。PPP 将使用指定的 [IPv6 pool](../../cli-reference/ipv6/pool.md) 创建动态 DHCP Server。

因此，第一步是添加 IPv6 pool：

```ros
/ipv6/pool
add name=myPool prefix=2001:db8:7501:ff00::/60 prefix-length=62
```

现在可以配置 PPP profile 并添加 PPPoE server。

```ros
/ppp/profile/set default dhcpv6-pd-pool=myPool

/interface/pppoe-server/server 
add service-name=test interface=ether1
```

### 客户端 {#client}

在客户端一侧，需要设置 PPPoE 客户端接口，并在其上运行 DHCP Client。

```ros
/interface/pppoe-client
add name=client-test interface=ether1 user=a1 service-name=test

/ipv6/dhcp-client 
add interface=client-test pool-name=ppp-test pool-prefix-length=64
```

### 测试状态 {#testing-status}

在服务器一侧，检查是否已添加动态 DHCP Server，以及前缀是否已绑定到特定客户端：

```ros
[admin@RB1100] /ipv6/dhcp-server> print 
Flags: D - dynamic, X - disabled, I - invalid 
 #    NAME              INTERFACE            ADDRESS-POOL            LEASE-TIME
 0 D  <pppoe-a1>        <pppoe-a1>           myPool                  3d        

[admin@RB1100] /ipv6/dhcp-server/binding> print 
Flags: X - disabled, D - dynamic 
 #   ADDRESS                                        DU       IAID SER.. STATUS 
 1 D 2001:db8:7501:ff04::/62                                  247 <pp.. bound  
 
```

在客户端一侧，检查 DHCP Client 是否已绑定，以及地址池是否已添加：

```ros
[admin@x86-test] /ipv6/dhcp-client> print 
Flags: D - dynamic, X - disabled, I - invalid 
 #    INTERFACE           STATUS        PREFIX                            EXPIRES-AFTER  
0    client-test          bound         2001:db8:7501:ff04::/62           2d23h18m17s  

[admin@x86-test] /ipv6/pool> print 
Flags: D - dynamic 
 #   NAME                        PREFIX                                   PREFIX-LENGTH
 0 D ppp-test                    2001:db8:7501:ff04::/62                             64
```
