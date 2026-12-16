---
title: "Layer7"
description: "MikroTik RouterOS 中的 Layer7 协议检测会在网络流量流中搜索模式，收集初始数据包数据以识别特定协议。它需要针对双向流量进行仔细配置，且资源消耗较大，并警告不要过度使用。示例配置演示了在管理内存使用的同时匹配 RDP 和 Telnet 协议。"
tags:
  - 'layer7'
  - 'firewall'
source: https://manual.mikrotik.com/docs/7.25/firewall-and-quality-of-service/firewall/layer7
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-16T04:34:40.398Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "memory"
---

Layer7-protocol 是一种在 ICMP/TCP/UDP 流中搜索模式的方法。

:::warning
L7 匹配器非常消耗资源。仅对非常特定的流量使用此功能。不建议将 L7 匹配器用于一般流量，例如用于阻止网页。这几乎不会正常工作，并且设备会耗尽资源来尝试捕获所有流量。请使用其他功能按 URL 阻止网页。
:::

L7 匹配器会收集连接的前 **10 个数据包**或前 **2KB** 数据，并在收集到的数据中搜索模式。如果在收集到的数据中未找到该模式，匹配器将停止进一步检查。已分配的内存会被释放，该协议被视为 **unknown**。应注意，大量连接会显著增加内存和 CPU 使用率。为避免这种情况，请添加常规防火墙匹配器，以减少重复传递给 layer-7 过滤器的数据量。

另一项要求是 layer7 匹配器必须能看到双向流量（入站和出站）。为满足此要求，l7 规则应设置在 **forward** 链中。如果规则设置在 **input/prerouting** 链中，则同一条规则**必须**也设置在 **output/postrouting** 链中，否则收集到的数据可能不完整，导致模式匹配不正确。

:::danger
第 7 层匹配器不区分大小写！
:::

与 RouterOS 兼容的 L7 模式示例可在 [l7-filter 项目页面](https://l7-filter.sourceforge.net/Pattern-HOWTO) 中找到。

:::warning
在某些情况下，当无法执行第 7 层正则表达式时，RouterOS 会记录 *topic=firewall, warning*，并在消息中附带说明问题的错误消息！
:::

## 示例 {#examples}

#### 简单的 L7 用法示例 {#simple-l7-usage-example}

首先，在 protocols 菜单中添加 Regexp 字符串，以定义要查找的字符串。本示例使用一个模式来匹配 RDP 数据包。

```ros
/ip/firewall/layer7-protocol
add name=rdp regexp="rdpdr.*cliprdr.*rdpsnd"
```

然后，在防火墙中使用已定义的协议。

```ros
/ip/firewall/filter

# add few known protocols to reduce mem usage
add action=accept chain=forward comment="" disabled=no port=80 protocol=tcp
add action=accept chain=forward comment="" disabled=no port=443 protocol=tcp

# add l7 matcher
add action=accept chain=forward comment="" disabled=no layer7-protocol=\
    rdp protocol=tcp
```

可以看到，在 l7 规则之前添加了若干常规规则，用于匹配已知流量，从而降低内存占用。

#### input 链中的 L7 {#l7-in-the-input-chain}

在本示例中，尝试匹配连接到路由器的 telnet 协议。

```ros
/ip/firewall/layer7-protocol/add comment="" name=telnet regexp="^\\xff[\\xfb-\\xfe].\\xff[\\xfb-\\xfe].\\xff[\\xfb-\\xfe]"
```

请注意，需要同时处理两个方向，因此还需要在 output 链中配置 l7 规则，以匹配发出的数据包。

```ros
/ip/firewall/filter

add action=accept chain=input comment="" disabled=no layer7-protocol=telnet \
    protocol=tcp

add action=passthrough chain=output comment="" disabled=no layer7-protocol=telnet \
    protocol=tcp
```

#### Youtube 匹配器 {#youtube-matcher}

:::warning
用户登录后，YouTube 会使用 HTTPS，这意味着 L7 无法匹配该流量。只有未加密的 HTTP 才能被匹配。
:::

```ros
/ip/firewall/layer7-protocol
add name=youtube regexp="(GET \\/videoplayback\\\?|GET \\/crossdomain\\.xml)"
```
