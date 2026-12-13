---
title: "Port knocking"
description: 'Port knocking is a security method to protect public IP addresses by requiring a specific sequence of port connections before granting access. The documentation provides setup examples, including firewall rule configurations for adding IPs to trusted lists and blocking suspicious ports, with warnings about resource usage.'
tags:
  - 'firewall'
  - 'port-knocking'
  - 'security'
source: https://manual.mikrotik.com/docs/7.24/firewall-and-quality-of-service/user-guides/port-knocking
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T08:12:36.587Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

所有可用的公网 IP 地址都会不断被机器人程序以及 shodan.io 等服务进行端口扫描，任何人都可能利用这些信息实施暴力破解攻击并执行任何已知漏洞利用。端口敲门是一种经济高效的防御方式：不暴露任何端口，仅监听连接尝试；如果按正确的端口连接尝试顺序进行，客户端便被视为安全，并加入绕过 WAN 防火墙规则的安全地址列表。

### 配置示例 {#setup-example}

这里假设你已设置好一条防火墙规则，用于丢弃来自 WAN 端口的所有连接尝试，因此需要在此之前添加其他规则。
首先，创建一条防火墙规则，监听指定端口并将已连接的源 IP 添加到地址列表——这是第一次“敲门”。

```ros
/ip/firewall/filter/add action=add-src-to-address-list address-list=888 address-list-timeout=30s chain=input dst-port=888 in-interface-list=WAN protocol=tcp
```

然后添加一条规则，在另一个端口上执行相同操作，但只放行已位于第一个列表中的 IP。你可以按需重复此步骤任意多次。

```ros
/ip/firewall/filter/add action=add-src-to-address-list address-list=555 address-list-timeout=30s chain=input dst-port=555 in-interface-list=WAN protocol=tcp src-address-list=888
```

最后，最后一次敲门会被加入受信任的 IP 列表，之后接受任何输入。

```ros
/ip/firewall/filter/add action=add-src-to-address-list address-list=secured address-list-timeout=30m chain=input dst-port=222 in-interface-list=WAN protocol=tcp src-address-list=555
/ip/firewall/filter/add action=accept chain=input in-interface-list=WAN src-address-list=secured
```

### 通过端口敲门获得访问权限 {#knock-to-gain-access}

要从 WAN 访问设备，可以使用端口敲门客户端，但用 nmap 写一个简单的 bash 单行命令也能完成。

```bash
for x in 888 555 222; do nmap -p $x -Pn xx.xx.xx.xx; done
```

### Blacklists

除非使用大量敲门，否则简单的端口扫描可能会意外地按正确顺序触发正确的端口，因此建议同时添加黑名单。

在防火墙规则栈的最顶端，为黑名单添加一条 drop 规则。

```ros
/ip/firewall/filter/add action=drop chain=input disabled=yes in-interface-list=WAN src-address-list=blacklist
```

然后将可疑 IP 添加到黑名单中。

恶意端口 —— 可信用户永远不会使用的端口，因此会施加较高的超时惩罚。

```ros
/ip/firewall/filter/add action=add-src-to-address-list address-list=blacklist address-list-timeout=1000m chain=input disabled=yes dst-port=666 in-interface-list=WAN protocol=tcp
```

这些端口会显著拖慢端口扫描过程，使其变得毫无意义，但绝不会让真实用户被锁定太久。除“knock”端口之外，每一个端口都可以包括在内。关键在于源 IP 尚未进入安全列表，因此这些端口在成功 knock 之后仍可使用。

```ros
/ip/firewall/filter/add action=add-src-to-address-list address-list=blacklist address-list-timeout=1m chain=input disabled=yes dst-port=21,22,23,8291,10000-60000 in-interface-list=WAN protocol=tcp src-address-list=!secured
```

:::warning
本节中的黑名单规则会以 **disabled=yes** 添加，以避免将用户锁定在外。备用访问可用后，请启用过滤规则，或使用 `<Safe Mode>`
:::

### 为每次敲门使用密码短语 {#use-a-passphrase-for-each-knock}

你还可以更进一步：在每次敲门时发送密码短语。

:::info
Warning

Layer7 规则非常消耗资源。除非你清楚自己在做什么，否则不要使用它们。
:::

<details>
<summary>Click to open code block</summary>

Then create a layer7 regex check that can be requested on the knock rule.

`/ip/firewall/layer7-protocol/add` name=pass regexp="^passphrase/$"
`/ip/firewall/filter`
add action=add-src-to-address-list address-list=888 address-list-timeout=30s chain=input dst-port=888 in-interface-list=WAN protocol=udp layer7-protocol=pass

</details>

:::warning
For an additional security layer see the Bruteforce prevention article: [Bruteforce prevention](/docs/firewall-and-quality-of-service/user-guides/bruteforce-prevention)
:::
