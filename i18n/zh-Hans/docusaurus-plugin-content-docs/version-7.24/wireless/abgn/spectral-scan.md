---
title: "Spectral scan"
description: 'The Spectral Scan feature in MikroTik RouterOS allows continuous monitoring and visualization of wireless spectrum activity, including interference detection across 2.4GHz and 5GHz bands using spectral snapshots with 10MHz increments, while offering console commands for detailed analysis and integration with The Dude network monitoring tool.'
tags:
  - 'spectral-scan'
  - 'wireless'
  - 'monitoring'
source: https://manual.mikrotik.com/docs/7.24/wireless/abgn/spectral-scan
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-14T05:12:13.248Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

频谱扫描可以扫描无线网卡支持的所有频率，并直接在控制台中绘制。具体的频率跨度取决于网卡。r52n 上允许的范围：[4790; 6085]、[2182; 2549]。

无线网卡可以为任何 20mhz 宽的通道生成 4us 长的频谱快照。这被视为单个频谱样本。

为提高数据质量，频谱以 10mhz 的频率增量进行扫描，这意味着在每个具体频率上的样本覆盖范围翻倍（考虑到样本宽度为 20mhz）。

:::warning
目前，Atheros 802.11ac 芯片（例如 QCA98xx、IPQ-4018）不支持此功能。请参阅 [https://mikrotik.com/products](https://mikrotik.com/products) 以确定您设备上的无线芯片。
:::

## Console

### 频谱历史 {#spectral-history}

![](/img/690b5cf44100ee79.webp)

```ros
/interface/wireless/spectral-history <wireless interface name> 
```

绘制频谱图。图例和频率标尺每 24 行打印一次。标尺中的数字对应其最左侧字符位置处的值。落在不同范围内的功率值会以不同颜色的字符打印，这些字符的前景色和背景色相同，因此可以复制并粘贴此命令的终端输出。

- *value* -- 选择在输出中绘制的值。'interference' 比较特殊，因为它显示检测到的干扰源（受 'classify-samples' 参数影响），而不是功率读数，并且无法以可听方式播放。
- *interval* -- 打印频谱图行的时间间隔。
- *duration* -- 在指定时间后终止命令。默认值为无限期。
- *buckets* -- 频谱图每行显示多少个值。该值受终端列数限制。如果使用 'audible'，减小该值会很有用。
- *average-samples* -- 在每个频率上采集的 4us 频谱快照数量，并计算这些快照的平均能量和最大能量。（默认 10）。
- *classify-samples* -- 在每个频率上采集并由干扰分类算法处理的频谱快照数量。通常，样本越多，发现某些类型干扰的机会就越大（默认 50）。
- *range* --
  - 2.4ghz - 扫描整个 2.4ghz 频段；
  - 5ghz - 扫描整个 5ghz 频段；
  - current-channel - 仅扫描当前信道（20 或 40 MHz 宽）；
  - range - 扫描特定范围。

- *audible=yes* -- 每打印一行就播放该行。行与行之间有短暂的静音。每行从左到右播放，频率越高，对应频谱图中的值越高。

### Spectral Scan

![](/img/9b8c8528563f6d4e.webp)

```ros
 /interface/wireless/spectral-scan <wireless interface name> 
```

Continuously monitors spectral data. This command uses the same data source as 'spectral-history', and thus shares many parameters.

Each line displays one spectrogram bucket -- frequency, the numeric value of average power, and a character graphic bar. A bar shows average power value with ':' characters and average peak hold with '.' characters. Maximum is displayed as a lone floating ':' character.

- *show-interference* -- adds a column that shows detected interference sources;

Types of possibly classified interference:

- Bluetooth-headset
- Bluetooth-stereo
- cordless-phone
- microwave-oven
- CWA
- video-bridge
- wifi

## The Dude

The Dude is a free network monitoring and management program by MikroTik. You [can download it here](http://www.mikrotik.com/thedude.php).

The Dude has a built-in capability to run graphical Spectral Scan from any of your RouterOS devices with a supported wireless card. Simply select this device in your Dude map, right click and choose Tools -> Spectral Scan.

![](/img/dba8dc30746d8cee.webp)

This will bring up the Spectral Scan GUI with various options and different view modes:

![](/img/1f9413c23ef2332d.webp)
