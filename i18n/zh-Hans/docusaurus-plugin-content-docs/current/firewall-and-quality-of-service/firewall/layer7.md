---
sidebar_key: "firewall-and-quality-of-service/firewall/layer7"
sidebar_position: 4
title: "Layer7"
description: 'Layer7 protocol inspection matches regular expressions against the payload of IPv4 ICMP, TCP and UDP streams. The page covers the inspection window, direction requirements, regular expression syntax, examples for RDP and Telnet, and troubleshooting.'
tags:
  - 'layer7'
  - 'firewall'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/firewall/layer7
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T04:16:59.345Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

Layer7-protocol 将正则表达式与 IPv4 ICMP、TCP 或 UDP 流的数据包载荷进行匹配。当端口无法可靠地识别协议时（例如应用程序运行在非标准端口上，且载荷中包含可识别的特征），使用该功能。以下示例使用 RDP 和 Telnet，因为两者的载荷都包含独特的字符串。

:::warning
L7 匹配器会消耗大量资源。仅将其用于特定流量。不要将其用于通用的网页屏蔽：HTTPS 和 QUIC 会加密 HTTP 请求和响应，因此匹配器无法看到网页流量，而且检查所有网页流量会增加 CPU 和内存占用。请使用其他功能按 URL 屏蔽网页。
:::

## 配置 {#configuration}

在 `layer7-protocol` 菜单中定义模式，然后在防火墙规则中引用它。该匹配器在 IPv4 防火墙中可用；在 `/ipv6/firewall` 或 `/ip/firewall/raw` 中不可用。

```ros
/ip/firewall/layer7-protocol
add name=rdp regexp="rdpdr.*cliprdr.*rdpsnd"

/ip/firewall/filter
add chain=forward action=drop protocol=tcp layer7-protocol=rdp \
    log=yes log-prefix=rdp
```

在 L7 规则之前添加常规防火墙规则，接受已通过地址或端口识别的流量。这些数据包不会传递给匹配器：

```ros
/ip/firewall/filter
add chain=forward action=accept protocol=tcp dst-port=80
add chain=forward action=accept protocol=tcp dst-port=443
add chain=forward action=drop protocol=tcp layer7-protocol=rdp
```

被接受的端口是与本规则无关的 Web 流量。不要在规则之前接受希望由 L7 规则匹配的流量，因为 accept 规则会绕过匹配器。

该模式匹配包含这三个 RDP 通道名称、且按此顺序出现的数据载荷。`.*` 匹配它们之间的任意字符；在命令中将字面量点转义为 `\\.`（存储为 `\.`），因为未转义的 `.` 匹配任意字符。该示例未限制端口，因此匹配器会看到两个方向。

使用 `/ip/firewall/filter/print stats` 检查规则计数器，或查看带有 `rdp` 前缀的日志条目。仅当模式匹配时计数器才会增加。

L7 丢弃规则在找到模式之后才起作用。在匹配之前发送的数据包（包括携带特征的数据包）可能已经被转发，因此第一次交互可以完成。使用 L7 对流量进行分类，或在特征出现后终止会话，而不能将其视为不会交换任何数据的保证。

## 匹配发往路由器的流量 {#match-traffic-to-the-router}

当 `forward` 链中的规则没有地址或端口条件时，可以看到连接的两个方向。`input` 链中的规则只能看到发往路由器的数据包，因此还需在 `output` 规则中使用相同的 `layer7-protocol`。如果没有第二条规则，匹配器就不会收到另一方向的数据包，来自该方向的模式也就不会匹配。

以下示例与客户端连接到路由器的 Telnet 服务时路由器发送的 Telnet 协商内容相匹配：

```ros
/ip/firewall/layer7-protocol
add name=telnet regexp="^\\xff[\\xfb-\\xfe].\\xff[\\xfb-\\xfe].\\xff[\\xfb-\\xfe]"

/ip/firewall/filter
add chain=input action=accept protocol=tcp dst-port=23 \
    layer7-protocol=telnet
add chain=output action=accept protocol=tcp src-port=23 \
    layer7-protocol=telnet
```

该模式匹配 Telnet 协商的前八个字节：`\xff`、范围在 `\xfb` 到 `\xfe` 之间的一个命令字节，以及一个选项字节，然后是同样的这一对字节再出现一次，接着是 `\xff` 和一个命令字节。输入规则匹配客户端到服务器的端口（`dst-port=23`）；输出规则匹配服务器到客户端的端口（`src-port=23`）。两条规则需要使用相同的 `layer7-protocol`；在每条链中使用所需的动作。要阻止匹配的连接，请在这两条规则中都使用 `action=drop`。

在脚本或命令中，十六进制转义使用双反斜杠（`\\xff`）；路由器会将模式存储为 `\xff`。

## 故障排除 {#troubleshooting}

### 规则不匹配 {#the-rule-does-not-match}

按顺序检查以下各项：

- **加密流量。** HTTPS 和 QUIC 会加密应用数据，因此匹配器无法看到 HTTP 请求或响应。
- **检查窗口。** 匹配器最多检查前 10 个携带数据的数据包，或应用负载的前 2 KB，以先达到者为准。仅含 TCP ACK 的数据包不计入，2 KB 包含 HTTP 等应用层头部；IP 和 TCP 头部不计入。出现在流中较后位置的模式将无法匹配。例如，较大的 HTTP 响应可能将特征放在 2 KB 之后。
- **方向。** 带有地址或端口条件的规则只能看到符合这些条件的数据包。如果模式可能出现在响应中，请不要将规则限制为请求方向。使用匹配两个方向的规则，或添加条件相反的规则。在 `input` 链中，将相同的匹配器添加到 `output` 规则。对于其他链，确保规则能看到两个方向。
- **大小写。** 匹配不区分大小写。模式无法区分大写字母与小写字母。
- **正则表达式语法。** `\x2f` 等十六进制转义有效，`[0-9]` 等字符范围也有效。`[[:digit:]]` 等 POSIX 字符类无法匹配，`\057` 等八进制转义无效。添加定义时，RouterOS 会拒绝无法编译的正则表达式，并给出类似 `bad regexp: unmatched ()` 的错误。
- **规则顺序。** 规则按顺序评估。一旦某个 L7 规则匹配连接，后续 L7 规则将不再检查该连接，因此请将最具体的规则放在前面。在 L7 规则之前添加常规 accept 规则，以减少匹配器看到的流量。
- **菜单。** L7 仅在 IPv4 防火墙中可用，在 `/ipv6/firewall` 或 `/ip/firewall/raw` 中不可用。

### CPU 和内存使用情况 {#cpu-and-memory-use}

每条连接都会单独检查，直到匹配到模式或时间窗口结束。连接数量多或模式过于宽泛，都会增加 CPU 和内存占用。应尽量减少 L7 规则数量，将常规匹配器放在 L7 规则之前，并且不要将 L7 用于一般性的 Web 流量。不存在固定的内存或 CPU 数值：开销取决于规则检查的连接数量以及模式本身。

## 技术细节 {#technical-details}

匹配器从连接中收集数据并在其中搜索正则表达式。收集到 10 个数据包或 2 KB 应用层载荷时停止，以先达到者为准。2 KB 包含 HTTP 等应用层头部；IP 和 TCP 头部不计入。如果未找到模式，匹配器停止检查该连接，释放其状态，协议保持为未知。如果找到模式，防火墙规则匹配，后续 L7 规则不再检查该连接。

匹配不区分大小写：模式和载荷均按不区分大小写的方式进行比较。

`regexp` 值使用具备以下行为的正则表达式语法：支持十六进制转义（`\xNN`）和字符范围（`[0-9]`）；不支持 POSIX 字符类（`[[:digit:]]`）和八进制转义。在脚本或命令中将反斜杠写作 `\\`，使存储的值包含 `\xNN`。

常见协议的模式收集在 [l7-filter project](https://l7-filter.sourceforge.net/Pattern-HOWTO) 中，但应针对实际流量逐一验证：该项目的语法与 RouterOS regexp 引擎可能存在差异。

All properties of the `/ip/firewall/layer7-protocol` menu are described in the [`/ip/firewall/layer7-protocol`](/docs/cli-reference/ip/firewall/layer7-protocol) CLI reference.
