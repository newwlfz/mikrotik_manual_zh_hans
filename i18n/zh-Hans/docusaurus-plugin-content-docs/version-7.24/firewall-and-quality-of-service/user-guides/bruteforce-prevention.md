---
title: "暴力破解防护"
description: "本页介绍如何在 MikroTik RouterOS 上配置暴力破解防护：使用防火墙过滤规则，在多次登录失败后阻止 SSH 登录尝试，为每个尝试级别设置不同的超时时间，并为合法用户提供最终放行。"
tags:
  - 'ssh'
  - 'bruteforce-prevention'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/user-guides/bruteforce-prevention
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "暴力破解防护"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

本示例演示如何防护针对 SSH 端口的暴力破解攻击。注意，SSH 每个连接允许 3 次登录尝试，且登录成功后地址列表不会被清空。这意味着一旦触发该防护，可能会误将自己加入黑名单。

```
/ip/firewall/filter/add action=add-src-to-address-list address-list=bruteforce_blacklist address-list-timeout=1d chain=input comment="Blacklist" connection-state=new dst-port=22 protocol=tcp src-address-list=connection3

/ip/firewall/filter/add action=add-src-to-address-list address-list=connection3 address-list-timeout=1h chain=input comment="Third attempt" connection-state=new dst-port=22 protocol=tcp src-address-list=connection2

/ip/firewall/filter/add action=add-src-to-address-list address-list=connection2 address-list-timeout=15m chain=input comment="Second attempt" connection-state=new dst-port=22 protocol=tcp src-address-list=connection1

/ip/firewall/filter/add action=add-src-to-address-list address-list=connection1 address-list-timeout=5m chain=input comment="First attempt" connection-state=new dst-port=22 protocol=tcp

/ip/firewall/filter/add action=accept chain=input dst-port=22 protocol=tcp src-address-list=!bruteforce_blacklist
```

如果三个连接列表都使用 1 分钟超时，攻击者每分钟可进行 9 次猜测。采用上述结构后，最多为每 5 分钟 3 次猜测。

:::warning
地址列表的命名遵循 Port knocking 一文中使用的约定。类似的命名方案中，受信任的地址列表命名为“secured”。
:::
