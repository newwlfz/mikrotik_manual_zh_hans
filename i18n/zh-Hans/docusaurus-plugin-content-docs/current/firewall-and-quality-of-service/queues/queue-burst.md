---
sidebar_key: "firewall-and-quality-of-service/queues/queue-burst"
sidebar_position: 5
title: "队列突发"
description: "当平均流量低于阈值时，Queue Burst 功能允许临时突发超过配置限制的带宽，并使用 burst-limit 和 burst-time 参数控制突发的持续时间和大小。"
tags:
  - 'queue-burst'
  - 'qos'
  - 'traffic-management'
source: https://manual.mikrotik.com/docs/firewall-and-quality-of-service/queues/queue-burst
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-20T15:53:59.930Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "队列突发"
---

Burst 是一项功能，它允许在有限的时间内满足队列对额外带宽的需求，即使所需速率大于 **MIR**（**max-limit**）。

仅当队列在最近 **burst-time** 秒内的平均速率小于 **burst-threshold** 时，burst 才会发生。如果队列在最近 **burst-time** 秒内的平均速率大于或等于 **burst-threshold**，burst 将停止。

burst 机制很简单：如果允许 burst，则 **max-limit** 值会被 **burst-limit** 值替换。当不允许 burst 时，**max-limit** 值保持不变。

- `burst-limit`：在允许突发期间可达到的最大上传/下载数据速率。
- `burst-time`：用于计算平均数据速率的时间段，单位为秒。这不是实际突发的持续时间。
- `burst-threshold`：突发开启/关闭的切换阈值。

[简单队列](/docs/firewall-and-quality-of-service/queues/simple-queue)和[队列树](/docs/firewall-and-quality-of-service/queues/queue-tree)具有这些属性。队列的[桶大小](/docs/firewall-and-quality-of-service/queues/htb-hierarchical-token-bucket#bucket-size-in-action)也允许流量在短时间内超过 `max-limit`。本页的示例还使用了两个并非队列属性的值：

- 平均速率 - 每隔 **burst-time** 的 1/16，路由器计算每个类别在过去 **burst-time** 秒内的平均数据速率。队列统计信息不显示该值。
- 实际速率 - 队列的实际流量传输速率。队列统计信息将其显示为 `rate`。

## 示例 {#example}

Values: **limit-at=1M**, **max-limit=2M**, **burst-threshold=1500k**, **burst-limit=4M**

一个客户端的简单队列，使用这些值并设置 `burst-time=16s`：

```ros
/queue/simple
add name=burst target=192.168.88.101/32 limit-at=1M/1M \
    max-limit=2M/2M burst-limit=4M/4M \
    burst-threshold=1500k/1500k burst-time=16s/16s
```

简单队列不会限制被 FastTracked 的连接，并且队列只匹配尚未被更早的队列匹配的流量。两者均请参阅 [Simple queue](/docs/firewall-and-quality-of-service/queues/simple-queue)。

客户端将尝试下载两个 4MB（32Mb）的数据块，第一次下载从第 0 秒开始，第二次下载从第 17 秒开始。上一分钟内没有流量。

### Burst-time=16s

图表根据下表中的值绘制。

![Actual rate and average rate of both downloads with burst-time=16s: 4 Mbit/s until second 6 and 2 Mbit/s until second 10, then 2 Mbit/s from second 17, 4 Mbit/s from second 19 to 22 and 2 Mbit/s until second 28. The average rate rises to 2 Mbit/s and falls below the 1500 kbit/s threshold at second 19.](/img/edb840ee7ca7a029.svg)

可以看到，客户端一请求带宽，就获得了 6 秒的 4Mbps 突发速率。在给定取值下，这是可能的最长突发时间 *（longest-burst-time = burst-threshold \* burst-time / burst-limit）*。突发额度一旦用尽，剩余数据将以 2Mbps 下载。这样，一个数据块在 10 秒内下载完成——如果没有突发，则需要 16 秒。在下一次下载开始前，突发额度有 7 秒时间重新积累。

请注意，下载开始时突发仍未被允许，它是在之后才生效的——也就是在下载过程中。因此，通过这个示例可以证明，突发可能发生在下载过程中。这次突发持续约 4 秒，第二个数据块的下载比没有突发时快了 4 秒。

平均速率每 1/16 个 burst time 计算一次，因此本例中为 1s。

| 时间 | 平均速率 | 突发 | 实际速率 |
| --: | :-- | :-- | :-- |
| 0 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+0+0)/16=0Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 1 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+0+4)/16=250Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 2 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+4+4)/16=500Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 3 | (0+0+0+0+0+0+0+0+0+0+0+0+0+4+4+4)/16=750Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 4 | (0+0+0+0+0+0+0+0+0+0+0+0+4+4+4+4)/16=1000Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 5 | (0+0+0+0+0+0+0+0+0+0+0+4+4+4+4+4)/16=1250Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 6 | (0+0+0+0+0+0+0+0+0+0+4+4+4+4+4+4)/16=1500Kbps | 平均速率 = burst-threshold → **不**允许突发 | **2Mbps** |
| 7 | (0+0+0+0+0+0+0+0+0+4+4+4+4+4+4+2)/16=1625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 8 | (0+0+0+0+0+0+0+0+4+4+4+4+4+4+2+2)/16=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 9 | (0+0+0+0+0+0+0+4+4+4+4+4+4+2+2+2)/16=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 10 | (0+0+0+0+0+0+4+4+4+4+4+4+2+2+2+2)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | **0Mbps** |
| 11 | (0+0+0+0+0+4+4+4+4+4+4+2+2+2+2+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 12 | (0+0+0+0+4+4+4+4+4+4+2+2+2+2+0+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 13 | (0+0+0+4+4+4+4+4+4+2+2+2+2+0+0+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 14 | (0+0+4+4+4+4+4+4+2+2+2+2+0+0+0+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 15 | (0+4+4+4+4+4+4+2+2+2+2+0+0+0+0+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 16 | (4+4+4+4+4+4+2+2+2+2+0+0+0+0+0+0)/16=2Mbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 17 | (4+4+4+4+4+2+2+2+2+0+0+0+0+0+0+0)/16=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 18 | (4+4+4+4+2+2+2+2+0+0+0+0+0+0+0+2)/16=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps |
| 19 | (4+4+4+2+2+2+2+0+0+0+0+0+0+0+2+2)/16=1375Kbps | 平均速率 < burst-threshold → **允许**突发 | 4Mbps |
| 20 | (4+4+2+2+2+2+0+0+0+0+0+0+0+2+2+4)/16=1375Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 21 | (4+2+2+2+2+0+0+0+0+0+0+0+2+2+4+4)/16=1375Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 22 | (2+2+2+2+0+0+0+0+0+0+0+2+2+4+4+4)/16=1375Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps |
| 23 | (2+2+2+0+0+0+0+0+0+0+2+2+4+4+4+4)/16=1500Kbps | 平均速率 = burst-threshold → **不**允许突发 | 2Mbps |
| 24 | (2+2+0+0+0+0+0+0+0+2+2+4+4+4+4+2)/16=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps |
| 25 | (2+0+0+0+0+0+0+0+2+2+4+4+4+4+2+2)/16=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps |
| 26 | (0+0+0+0+0+0+0+2+2+4+4+4+4+2+2+2)/16=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps |
| 27 | (0+0+0+0+0+0+2+2+4+4+4+4+2+2+2+2)/16=1625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 28 | (0+0+0+0+0+2+2+4+4+4+4+2+2+2+2+2)/16=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps |
| 29 | (0+0+0+0+2+2+4+4+4+4+2+2+2+2+2+2)/16=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 30 | (0+0+0+2+2+4+4+4+4+2+2+2+2+2+2+0)/16=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |
| 31 | (0+0+2+2+4+4+4+4+2+2+2+2+2+2+0+0)/16=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps |

### Burst-time=8s

图表根据下表中的数值绘制。

![Actual rate and average rate of both downloads with burst-time=8s: 4 Mbit/s for the first 3 seconds of the first download and from second 17.5 to 19 of the second download, 2 Mbit/s for the rest of each download](/img/d210f8fab04a0dd9.svg)

如果将 burst-time 减小到 8 秒，可以看到在这种情况下，突发只出现在下载开始时。平均速率每 1/16 个 burst time 计算一次，因此本例中每 0.5 秒计算一次。

| 时间 | 平均速率 | 突发 | 实际速率 |
| --: | :-- | :-- | :-- |
| 0 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+0+0)/8=0Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 0.5 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+0+2)/8=250Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 1 | (0+0+0+0+0+0+0+0+0+0+0+0+0+0+2+2)/8=500Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 1.5 | (0+0+0+0+0+0+0+0+0+0+0+0+0+2+2+2)/8=750Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 2 | (0+0+0+0+0+0+0+0+0+0+0+0+2+2+2+2)/8=1000Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 2.5 | (0+0+0+0+0+0+0+0+0+0+0+2+2+2+2+2)/8=1250Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 3 | (0+0+0+0+0+0+0+0+0+0+2+2+2+2+2+2)/8=1500Kbps | 平均速率 = burst-threshold → **不**允许突发 | **2Mbps**（每 0.5s 1Mb） |
| 3.5 | (0+0+0+0+0+0+0+0+0+2+2+2+2+2+2+1)/8=1625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 4 | (0+0+0+0+0+0+0+0+2+2+2+2+2+2+1+1)/8=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 4.5 | (0+0+0+0+0+0+0+2+2+2+2+2+2+1+1+1)/8=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 5 | (0+0+0+0+0+0+2+2+2+2+2+2+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 5.5 | (0+0+0+0+0+2+2+2+2+2+2+1+1+1+1+1)/8=2125Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 6 | (0+0+0+0+2+2+2+2+2+2+1+1+1+1+1+1)/8=2250Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 6.5 | (0+0+0+2+2+2+2+2+2+1+1+1+1+1+1+1)/8=2375Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 7 | (0+0+2+2+2+2+2+2+1+1+1+1+1+1+1+1)/8=2500Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 7.5 | (0+2+2+2+2+2+2+1+1+1+1+1+1+1+1+1)/8=2625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 8 | (2+2+2+2+2+2+1+1+1+1+1+1+1+1+1+1)/8=2750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 8.5 | (2+2+2+2+2+1+1+1+1+1+1+1+1+1+1+1)/8=2625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 9 | (2+2+2+2+1+1+1+1+1+1+1+1+1+1+1+1)/8=2500Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 9.5 | (2+2+2+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2375Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 10 | (2+2+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2250Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 10.5 | (2+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2125Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 11 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 11.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 12 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 12.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 13 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | **0Mbps**（每 0.5s 0Mb） |
| 13.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+0)/8=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
| 14 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+0+0)/8=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
| 14.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+0+0+0)/8=1625Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
| 15 | (1+1+1+1+1+1+1+1+1+1+1+1+0+0+0+0)/8=1500Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
| 15.5 | (1+1+1+1+1+1+1+1+1+1+1+0+0+0+0+0)/8=1375Kbps | 平均速率 < burst-threshold → **允许**突发 | 0Mbps（每 0.5s 0Mb） |
| 16 | (1+1+1+1+1+1+1+1+1+1+0+0+0+0+0+0)/8=1250Kbps | 平均速率 < burst-threshold → 允许突发 | 0Mbps（每 0.5s 0Mb） |
| 16.5 | (1+1+1+1+1+1+1+1+1+0+0+0+0+0+0+0)/8=1125Kbps | 平均速率 < burst-threshold → 允许突发 | 0Mbps（每 0.5s 0Mb） |
| 17 | (1+1+1+1+1+1+1+1+0+0+0+0+0+0+0+0)/8=1000Kbps | 平均速率 < burst-threshold → 允许突发 | **2Mbps**（每 0.5s 1Mb） |
| 17.5 | (1+1+1+1+1+1+1+0+0+0+0+0+0+0+0+1)/8=1000Kbps | 平均速率 < burst-threshold → 允许突发 | **4Mbps**（每 0.5s 2Mb） |
| 18 | (1+1+1+1+1+1+0+0+0+0+0+0+0+0+1+2)/8=1125Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 18.5 | (1+1+1+1+1+0+0+0+0+0+0+0+0+1+2+2)/8=1250Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 19 | (1+1+1+1+0+0+0+0+0+0+0+0+1+2+2+2)/8=1375Kbps | 平均速率 < burst-threshold → 允许突发 | 4Mbps（每 0.5s 2Mb） |
| 19.5 | (1+1+1+0+0+0+0+0+0+0+0+1+2+2+2+2)/8=1500Kbps | 平均速率 = burst-threshold → **不**允许突发 | 2Mbps（每 0.5s 1Mb） |
| 20 | (1+1+0+0+0+0+0+0+0+0+1+2+2+2+2+1)/8=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 20.5 | (1+0+0+0+0+0+0+0+0+1+2+2+2+2+1+1)/8=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 21 | (0+0+0+0+0+0+0+0+1+2+2+2+2+1+1+1)/8=1500Kbps | 平均速率 = burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 21.5 | (0+0+0+0+0+0+0+1+2+2+2+2+1+1+1+1)/8=1625Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 22 | (0+0+0+0+0+0+1+2+2+2+2+1+1+1+1+1)/8=1750Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 22.5 | (0+0+0+0+0+1+2+2+2+2+1+1+1+1+1+1)/8=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 23 | (0+0+0+0+1+2+2+2+2+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 23.5 | (0+0+0+1+2+2+2+2+1+1+1+1+1+1+1+1)/8=2125Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 24 | (0+0+1+2+2+2+2+1+1+1+1+1+1+1+1+1)/8=2250Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 24.5 | (0+1+2+2+2+2+1+1+1+1+1+1+1+1+1+1)/8=2375Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 25 | (1+2+2+2+2+1+1+1+1+1+1+1+1+1+1+1)/8=2500Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 25.5 | (2+2+2+2+1+1+1+1+1+1+1+1+1+1+1+1)/8=2500Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 26 | (2+2+2+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2375Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 26.5 | (2+2+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2250Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 27 | (2+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2125Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 27.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 28 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 28.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 29 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 29.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 30 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 2Mbps（每 0.5s 1Mb） |
| 30.5 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+1)/8=2000Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
| 31 | (1+1+1+1+1+1+1+1+1+1+1+1+1+1+1+0)/8=1875Kbps | 平均速率 > burst-threshold → 不允许突发 | 0Mbps（每 0.5s 0Mb） |
