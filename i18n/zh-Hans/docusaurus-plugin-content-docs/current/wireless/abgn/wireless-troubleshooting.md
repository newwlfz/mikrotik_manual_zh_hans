---
sidebar_key: "wireless/abgn/wireless-troubleshooting"
sidebar_position: 8
title: "无线故障排查"
description: "排查无线软件包：启用无线调试日志，查看接入点和站点日志消息及其原因，检查注册表中的重传，并查阅关于发射功率、CCQ、重试、超时、放大器、中继器和 Nv2 断开的常见问题解答。"
tags:
  - 'wireless'
  - 'debug-logs'
  - 'station-mode'
source: https://manual.mikrotik.com/docs/wireless/abgn/wireless-troubleshooting
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
sidebar_label: "无线故障排查"
---

**软件包：** `wireless`

## 无线调试日志 {#wireless-debug-logs}

默认情况下，日志将每个连接和断开连接的客户端显示为一条记录：

```text
 2026-12-03 15:51:37 wireless,info 02:00:00:00:30:01@wlan2: connected, signal strength -52
```

MAC 地址为 `02:00:00:00:30:01` 的客户端连接到接口 `wlan2`。调试日志显示连接和断开连接的每个步骤。使用调试日志时，同一连接显示为：

```text
 2026-12-03 15:51:37 wireless,debug wlan2: 02:00:00:00:30:01 attempts to associate
 2026-12-03 15:51:37 wireless,debug wlan2: 02:00:00:00:30:01 not in local ACL, by default accept
 2026-12-03 15:51:37 wireless,info 02:00:00:00:30:01@wlan2: connected, signal strength -52
```

第一行显示客户端尝试与接入点关联。第二行显示访问列表检查及其结果。第三行显示客户端已连接。

要启用内存中的无线调试日志：

```ros
/system/logging
add topics=wireless,debug action=memory
```

使用以下命令检查日志：

```ros
/log/print where topics~"wireless"
```

### 站点模式消息 {#station-mode-messages}

```text
<MAC>@<DEV>: lost connection, <REASON>
```

站点因 \<REASON\> 与接入点断开连接。

```text
<MAC>@<DEV>: failed to connect, on <CHANNEL>, <REASON>
```

站点尝试连接到 \<CHANNEL\> 上的接入点，但失败，原因是 \<REASON\>。

```text
<MAC>@<DEV> established connection on <FREQ>, SSID <SSID>
```

站点已连接到 SSID 为 \<SSID\>、频率为 \<FREQ\>（以 kHz 为单位）的接入点。

```text
<MAC>@<DEV>: MIC failure!!!
```

TKIP 消息完整性检查失败：可能有人试图入侵网络或对其进行干扰。如果 60 秒内出现不止一次 MIC 失败，站点将进入“TKIP 反制”状态。

```text
<MAC>@<DEV>: enter TKIP countermeasures
```

站点已进入“TKIP 反制”状态：它会断开与接入点的连接，并保持静默 60 秒。

### 接入点模式消息 {#access-point-mode-messages}

```text
<DEV>: radar detected on <FREQ>
```

在频率 \<FREQ\> 上检测到雷达。接入点正在寻找另一个信道。

```text
<DEV>: data from unknown device <MAC>, sent deauth [(XXX events suppressed, YYY deauths suppressed)]
```

收到一个来自未注册到此接入点的设备的数据帧，其 MAC 地址为 \<MAC\>。接入点按照 802.11 的要求向其发送了去认证帧。XXX 是未记录的事件数量，以避免日志过大（前 5 条记录后，每 5 秒记录一条）。YYY 是未发送的去认证帧数量，以免在过多此类帧上耗费资源（每秒允许发送 10 个去认证帧）。

此消息的常见原因是一个曾连接到接入点的站点尚不知道它已从注册表中移除。去认证帧会告知该站点它已不再连接。

```text
<DEV>: denying assoc to <MAC>, failed to setup compression
```

接入点无法设置压缩，最可能的原因是尝试使用压缩连接的客户端过多。

```text
<DEV>: <MAC> is new WDS master
```

WDS 从设备已连接到 WDS 主设备。WDS 从设备开始接受客户端，并作为接入点工作。

```text
<DEV>: <MAC> was WDS master
```

与 WDS 主设备 \<MAC\> 的连接已断开。WDS 从设备断开所有客户端，并扫描新的 WDS 主设备。

```text
<MAC>@<DEV>: connected[, is AP][, wants WDS], signal strength <SIGNAL>
```

地址为 \<MAC\> 的站点已连接，信号强度为 \<SIGNAL\>。“is AP”表示远程设备是接入点。“wants WDS”表示远程设备希望建立 WDS 链路。

```text
<MAC>@<DEV>: disconnected, <REASON>, signal strength <SIGNAL>
```

与站点 \<MAC\> 的连接因 \<REASON\> 而结束。

```text
<DEV>: TKIP countermeasures over, resuming
```

TKIP 对策（静默 60 秒）已结束，接入点恢复正常工作。

```text
<DEV>: starting TKIP countermeasures
```

接入点进入 TKIP 对策状态（静默 60 秒）。所有客户端均断开连接。

### 原因 {#reasons}

**"joining failed"** - 仅可能发生在 Station 模式下的 Prism 网卡上，因某种原因未能连接到 AP。

**"join timeout"** - 发生在 Station 上，未能与 AP 同步（接收第一个信标帧）。最可能的原因是信号弱、远端已关闭、干扰强，或其他导致通信无法进行的 RF 相关问题。

**"no beacons"** - 未从 WDS 链路的远端收到任何信标。最可能的原因是信号弱、远端已关闭、干扰强，或其他导致通信无法进行的 RF 相关问题。

**"extensive data loss"** - 本地接口决定断开与远端设备的连接，因为在最低速率下多次失败后仍无法向远端发送数据。可能的原因包括：信号过弱、远端设备已关闭、干扰强，或其他导致通信无法进行的 RF 相关问题。

**"decided to deauth, \<802.11 reason\>"** - 本地接口决定使用 802.11 原因码 \<802.11 reason\> 对远程设备执行解除认证。

**"inactivity"** - 远程设备处于非活动状态的时间过长。

**“disabling”** — 本地接口被禁用。

**“access-list changed”** — 访问列表已更改。客户端重新连接，新规则对其生效。

**"got deauth, \<802.11 reason\>"** - 收到来自远程设备的解除认证帧，802.11 原因码会在 \<802.11 reason\> 中给出。

**"received disassoc: \<802.11 reason\>"** - 从远程设备接收到解除关联帧。802.11 原因代码报告在 \<802.11 reason\> 中，例如 `received disassoc: sending station leaving (8)`。

**“auth frame from AP”**：来自已知为 AP 的远程设备的认证帧，最可能是远程设备从 AP 模式切换到 Station 模式。

**“bad ssid”**：WDS 链路的 ssid 无效。

**“beacon from non AP”**：收到来自已知为非 AP 节点的远程设备的信标帧，最可能是远程设备从 Station 模式切换到 AP 模式。

**"no WDS support"** - 不报告 WDS 支持。

**"failed to confirm SSID"** - 无法确认 WDS 链路对端的 SSID。

**"hardware failure"** - 某种硬件故障或意外行为。不太可能出现。

**"lost connection"** - 只可能发生在 station 模式的 Prism 网卡上，即由于某种原因与 AP 的连接丢失。

**“auth failed \<802.11 status\>”**：发生在 Station 上，AP 拒绝认证，802.11 状态码会在 \<802.11 status\> 中报告。

**“assoc failed \<802.11 status\>”**：发生在 Station 上，AP 拒绝关联，802.11 状态码会在 \<802.11 status\> 中报告。

**“auth timeout”**：发生在 Station 上，Station 未收到认证帧的响应，可能是链路不良，也可能是 AP 因某种原因忽略了此 Station。

**“assoc timeout”**：发生在 Station 上，Station 未收到关联帧的响应，可能是链路不良，也可能是 AP 因某种原因忽略了此 Station。

**“重新关联”**：发生在 AP 上，此时假定连接已丢失，因为被视为已关联的 Station 尝试再次关联。必须删除所有与连接相关的信息，因为在关联过程中会协商连接参数（因此处于“断开”状态）。Station 重新关联的原因必须在 Station 上查找（最可能的情况是 Station 在未告知 AP 的情况下断开了连接，例如由于数据丢失或配置更改）。

**“compression setup failure”**：无法建立连接，因为没有足够的资源进行压缩（已连接的、希望使用压缩的站点过多）。

**“control frame timeout”**：AP 无法向客户端发送数据（类似于在 802.11 协议中看到的错误消息，即大量数据丢失）。

### 802.11 原因码和状态码 {#80211-reason-and-status-codes}

这些是编码在 802.11 管理消息中的数字原因/状态码。日志消息包含数字代码以及来自 802.11 系列标准中相应标准的文本描述。尽管这些描述力求尽可能详尽，但必须注意，管理帧中实际出现的原因/状态码仅取决于设备或软件制造商：某一设备发送的 802.11 管理帧会针对导致该帧的情形包含适当的原因/状态码，而另一设备可能发送带有“unspecified”原因/状态码的帧。因此，原因/状态码只能作为参考信息。

随着 802.11 标准不断演进，RouterOS 可能缺少某些设备所使用的原因/状态码的文本描述。在这种情况下，应使用数值在 802.11 标准中查阅其含义。

要解读原因码/状态码，需要对 802.11 组标准有充分的理解。大多数文本描述本身已说明清楚。以下是对一些最常见原因码/状态码的说明：

- **收到 class 2 帧（6）**：设备在完成 802.11 认证过程之前收到了“class 2”帧（关联/重关联管理帧）；

- **class 3 frame received (7)** - 设备在完成关联过程之前收到了“class 3”帧（数据帧）。

## 无线常见问题 {#wireless-faq}

### 设置 {#settings}

**为什么我无法使用 Apple Mac 设备连接 MikroTik 802.11n AP？**

此问题仅出现在基于 Broadcom 无线芯片组的 Mac 设备上。要将此类无线设备连接到 MikroTik 802.11n AP，请确保不要使用“short” preamble-mode。使用“long”或“both” preamble-mode，Mac 无线设备即可连接。

**更改某些无线设置后，无线链路工作不稳定。**

调整链路时，更改某些无线设置可能会导致链路无法建立或运行不稳定，而你又忘记了最初的设置。在这种情况下，使用 `/interface/wireless` 菜单的 `reset-configuration` 命令。该命令会重置接口的所有无线设置，以便从头开始配置。该命令还会禁用接口，因此不要在用于访问路由器的无线链路上运行它。

**什么是无线重传，在哪里查看？**

无线重传发生在接口发出帧但未收到确认（ACK）时，此时接口会尝试重新发送该帧，直到收到确认或达到数据包允许的最大重传次数。无线重传会增加无线链路的延迟并降低吞吐量。重传次数为注册表中某个条目的 **hw-frames** 值减去 **frames** 值（`/interface/wireless/registration-table/print stats`）。出现一定数量的重传是正常的，但如果 **hw-frames** 的值多次超过 **frames** 的值，则说明无线链路存在问题，需要进行排查。

**在 Nstreme 链路上也能比较 frames 与 hw-frames 吗？**

**frames** 只统计包含实际数据的帧。在 Nstreme 的情况下，如果没有其他数据要发送，单个帧中只能传输 ACK。这些 ACK 帧不会计入 **frames**，但会出现在 **hw-frames** 中。如果双向都有最大速率的流量（例如不存在仅含 ACK 的帧），那么就无法像普通无线链路那样比较 **frames** 与 **hw-frames**。

**可以使用哪些 TX-power 值？**

tx-power 的默认设置是网卡可使用的最大 tx-power，取自网卡的 eeprom。如需使用更大的 tx-power 值，可以自行设置，但**请自行承担风险**，因为这最终很可能会损坏网卡！通常，仅应使用该参数来降低 tx-power。

一般情况下，控制 tx-power 的属性应保留默认设置。更改默认设置在某些情况下可能对某些网卡有帮助，但未经测试时，最常见的结果是覆盖范围和吞吐量下降。可能出现的问题包括：

- 功率放大器芯片和网卡过热会导致效率降低并产生更多数据错误；
- 过驱动放大器会导致更多数据错误；
- 网卡功耗过高可能会使网卡所在主板的 3.3V 电源过载，导致电压下降并重启，或造成主板温度过高。

**哪种 TX-power-mode 最佳？**

*TX-power-mode* 用于指定无线网卡应使用哪些 tx-power 值。默认情况下，该设置为 *default*。

- **default**：表示网卡使用其 eeprom 中的 tx-power 值，并忽略用户在 *tx-power* 字段中指定的设置。
- **card-rates**：表示对于不同的数据速率，tx-power 依据网卡 eeprom 中的发射功率算法计算，并以用户指定的 *tx-power* 值作为参数。
- **all-rates-fixed**：表示网卡对所有数据速率都使用同一个 tx-power 值，该值由用户在 *tx-power* 字段中指定。

不要使用“all-rates-fixed”模式，因为无线网卡在较高数据速率下的 tx-power 较低，而对较高数据速率也强制使用固定 tx-power 速率可能会导致与之前关于 tx-power 设置的问题相同的问题。对于 MikroTik Radio 设备，功率不会高于 EEPROM 中写入的功率。在大多数情况下，如果要更改 tx-power 设置，建议使用 *tx-power-mode=card-rates*，并且建议降低而不是提高 tx-power。对于 AR9300 和较新的 Atheros 无线芯片组，“tx-power-mode=all-rates-fixed”是唯一选项，因为“card-rates”选项在这些芯片组上不起作用。

**什么是 CCQ，其数值是如何确定的？**

客户端连接质量（CCQ）是一个百分比值，表示带宽相对于理论最大可用带宽的利用效率。CCQ 是对每个发送帧计算出的 Tmin/Treal 值的加权平均值，其中 Tmin 是在无重试的情况下以最高速率发送给定帧所需的时间，Treal 是实际发送该帧所需的时间（计入发送该帧所需的重试次数和发送速率）。

**什么是 hw-retries 设置？**

发送帧的重试次数，在此期间不将其视为传输失败。失败时降低数据速率并重新发送该帧。在最低支持速率上连续失败三次后，将暂停向该目标传输，持续时间为 *on-fail-retry-time*。之后，再次发送该帧。该帧会持续重传，直到传输成功，或在 *disconnect-timeout* 之后客户端断开连接为止。在此期间，如果超过 *frame-lifetime*，该帧可能被丢弃。对于 Nstreme，不使用 “on-fail-retry-time”、“disconnect-timeout” 和 “frame-lifetime” 设置。因此，在最低支持速率上连续失败三次后，无线链路将断开，并显示 “extensive data loss” 消息。

**什么是 disconnect-timeout 设置？**

该间隔从最低数据速率上的第三次发送失败开始计算。此时，最低数据速率上的 3 \*（*hw-retries* + 1）次帧传输已失败。在 *disconnect-timeout* 期间，数据包传输将按 *on-fail-retry-time* 间隔重试。如果在 *disconnect-timeout* 期间没有任何帧能够成功传输，则连接关闭，并将此事件记录为“extensive data loss”。帧传输成功会重置该计时器。

**什么是 adaptive-noise-immunity 设置？**

自适应噪声免疫（Adaptive Noise Immunity，ANI）动态调整接收器的各项参数，以最大限度地减小干扰和噪声对信号质量的影响。该设置已添加到适用于 Atheros AR5212 及更新芯片组网卡的无线驱动程序中。

**当使用 access-list 或 connect-list 时，无线设备如何测量信号强度？**

报告的信号电平是指数加权移动平均值，平滑因子为 50%。

**RouterOS 无线支持哪些纠错方法？**

nstreme 协议支持 ARQ 方法。常规 802.11 标准不包含 ARQ：损坏帧的重传基于确认协议。RouterOS 支持前向纠错编码（卷积编码），编码速率为 1/2、2/3 或 3/4。

**为使用 160MHz 配置 RouterOS 设备。**

如果 RouterOS 设备支持 4x4 传输，请在无线接口上设置 `rate-set=default`，并同时将信道宽度设为 160 MHz，以便所有空间流均可用。

如果客户端不支持 Extended NSS 且只能进行 2x2 传输，请设置 `vht-supported-mcs=mcs0-9,mcs0-9,none`。

### Setups

**放大器能否提升我链路的速度？**

这取决于你的信号质量和噪声。请记住，使用较低的输出功率设置和良好的天线，往往可以获得更好的链路。放大器会增加噪声，只会给链路带来问题。

放大器会同时增强发射**和**接收信号。因此，在“安静”区域，即周围只有你，或“噪声”或“竞争”很少的地方，可能会获得极佳的效果。反之，在无线活动频繁的拥挤区域，你也会增强从其他每个竞争者或噪声源接收到的信号，这可能会大幅降低链路的整体质量。此外，还要考虑 EIRP，以确认链路是否仍在法定限值内。

在“11b only”无线电设备上，也可能获得更好的信号：这类设备会把大部分 802.11g 视为“噪声”，从而更好地过滤可用信号。

**如何使用 hw-retries 微调无线链路？**

应当了解的是，对于 802.11 设备，可用于调整自身行为的信息（或来自环境的“反馈”）非常有限：

- 信号强度，可用于在已知接收机灵敏度的情况下确定最佳传输速率。但考虑到不同接收机的灵敏度会变化（例如随时间变化）、路径条件不对称（且设备只能测量其接收到的信号强度）等，这并不可靠。
- 通过是否收到所发送帧的确认。

考虑到使用信号强度并不可靠，802.11 设备实际上只剩下一个可用于调整其运行的“反馈”：传输成功或失败。当传输失败（未及时收到 ACK）时，发送方无法判断失败的原因——可能是噪声、多径、直接干扰（以及受到干扰的是实际数据帧还是 ACK 本身）——帧就是未能成功送达，通常“为什么”并不重要。真正重要的只是误包率。

因此，RouterOS 实现了一种算法，仅利用这些有限的信息，尽可能在任何环境中高效地使用介质，让用户能够控制该算法的工作方式，并对该算法进行说明。并且只有少量使用准则，而不是一组应在特定情况下采用的数值。

一般而言，*hw-retries* 越大，设备获得的关于介质在特定速率下传输帧能力的“反馈”就越好（例如，以 54mbps 的速率发送帧失败 16 次，比失败 2 次能提供更多信息），并且越能确定最佳传输速率，但代价是可能给网络引入延迟——因为在所有这些失败的尝试期间，该信道中的其他设备无法发送。因此，对于已知必须始终保持连接的 ptp 骨干链路，可以建议使用**更大**的 *hw-retries*。**更小**的 *hw-retries* 会让速率选择适应得更快，但会牺牲一些准确性（在大多数情况下低于 2 并不合理），这可以建议用于 ptmp 链路，因为这类链路连接/断开是正常的，并且保持低延迟很重要。

*on-fail-retry-time* 和 *disconnect-timeout* 控制设备会多努力地尝试将远端视为“已连接”。更大的 *disconnect-timeout* 会使设备即使在最小可能传输速率下存在大量丢包时，也不会“断开”另一方。这同样对已知“必须”建立的“弱”链路最有用（例如骨干链路）。在 ptmp 网络中，较大的 *disconnect-timeout* 同样会在例如 AP 尝试向某个刚被禁用的客户端发送数据期间增加网络中的延迟（AP 会在整个 *disconnect-timeout* 期间一直尝试这样做）。

*frame-lifetime* 可用于调整 AP 在认为某个帧不值得交付之前，会尝试用该帧进行传输多长时间（例如，如果以最低可能的速率发送帧失败，就会启用 *on-fail-retry-time* 计时器。如果在这段时间内 *frame-lifetime* 到期，该帧会被丢弃，下一次传输尝试将使用下一个帧。禁用 *frame-lifetime* 意味着无线将确保“所有”数据帧按序交付，无论需要多长时间，“或者”在一切失败时断开连接）。这样可以针对不同类型的流量进行优化，例如实时流量：如果无线网络的主要用途是 voip，那么限制 *frame-lifetime* 可能是合理的，因为 voip 对少量丢包的容忍度高于高延迟。

**能否仅使用一个无线接口来实现无线中继？**

是。`setup-repeater` 命令将接口作为 station 连接到接入点，并在同一 radio 上添加具有相同 SSID 的虚拟 AP；详情请参阅 [Repeater](/docs/wireless/abgn/wireless-interface#repeater)。在处于 `ap-bridge` 模式的接口上使用 WDS 是另一种方式。

**Nv2 无线链路经常断开。**

当 Nv2 无线链路频繁断开且大多数日志消息为“control frame timeout”时，如果链路信号较强，请降低无线网卡的发射功率。使用 `tx-power-mode=card-rates` 降低发射功率。如果问题仍然存在，请尝试使用干扰较少的其他频率。如果仍无帮助，请将受影响的 AP 和 Station 在这些断开连接之后生成的 supout.rif 文件发送至 [support@mikrotik.com](mailto:support@mikrotik.com) 联系支持。
