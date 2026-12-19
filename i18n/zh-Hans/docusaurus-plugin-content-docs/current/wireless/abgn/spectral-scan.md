---
sidebar_key: "wireless/abgn/spectral-scan"
sidebar_position: 5
title: "频谱扫描"
description: "无线软件包的频谱扫描：spectral-scan 和 spectral-history 控制台命令及其选项、二者分类的干扰类型、支持这些命令的无线设备，以及 The Dude 中的图形化频谱扫描。"
tags:
  - 'spectral-scan'
  - 'wireless'
  - 'monitoring'
source: https://manual.mikrotik.com/docs/wireless/abgn/spectral-scan
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T13:11:40.428Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
sidebar_label: "频谱扫描"
---

**软件包：** `wireless`

频谱扫描会测量无线网卡所支持的所有频率上的信号功率，并在控制台中绘制出来。确切的频率范围取决于网卡。例如，R52nM 网卡支持 4790-6085 MHz 和 2182-2549 MHz 范围。

无线网卡会对 20 MHz 宽的信道进行 4 µs 长的频谱快照。一个快照就是一个频谱样本。扫描以 10 MHz 为步进移动，因此每个频率都由两个 20 MHz 宽的样本覆盖。

:::warning
频谱扫描不适用于 Atheros 802.11ac 芯片（例如 QCA98xx 和 IPQ4018/IPQ4019）。在此类设备上，命令会失败并显示 `failure: this device can not do spectral scan`。设备的无线芯片请参阅 [https://mikrotik.com/products](https://mikrotik.com/products)。
:::

## Console

### 频谱历史 {#spectral-history}

![Spectral history output with colour-coded signal levels per frequency from 2183 to 2541 MHz](/img/690b5cf44100ee79.webp)

```ros
/interface/wireless/spectral-history wlan1
```

`spectral-history` 命令会绘制频谱图。它每 24 行打印一次图例和频率标尺。标尺中的每个数字表示其最左侧字符所在位置的值。不同范围内的功率值会以不同字符打印，每个字符使用相同的前景色和背景色，因此终端输出可以复制和粘贴。

Options:

- `value` - 输出中绘制的值。`interference` 显示检测到的干扰源（参见 `classify-samples`），而不是功率读数，并且无法产生可听声音。
- `interval` - 频谱图行的打印间隔。
- `duration` - 在此时间后停止命令。未指定时，命令会一直运行，直到你停止它。
- `buckets` - 每条频谱图行显示多少个值。该数量受终端列数限制。使用 `audible` 时，请减少 `buckets`。
- `average-samples` - 在每个频率上采集多少个 4 µs 频谱快照，以计算平均能量和最大能量。默认值：`10`。
- `classify-samples` - 在每个频率上采集的多少个频谱快照用于干扰分类。样本越多，发现某些类型干扰的机会越大。默认值：`50`。
- `range`：
  - `2.4ghz` - 整个 2.4 GHz 频段。
  - `5ghz` - 整个 5 GHz 频段。
  - `current-channel` - 仅当前信道（宽 20 或 40 MHz）。
  - 频率范围。
- `audible=yes` - 在打印每行时播放该行，行与行之间有短暂静音。每行从左到右播放，值越高，声音频率越高。

### 频谱扫描 {#spectral-scan}

![Terminal with spectral-scan output for wlan2, a dBm value and a text graph per frequency](/img/9b8c8528563f6d4e.webp)

```ros
/interface/wireless/spectral-scan wlan1
```

`spectral-scan` 命令持续监控频谱数据。它使用与 `spectral-history` 相同的数据，并具有许多相同的选项。

每行显示一个频谱图桶：频率、平均功率和条形图。条形图使用 `:` 字符显示平均功率，使用 `.` 字符显示平均峰值保持。条形图之外单独的 `:` 表示最大值。

`show-interference=yes` 会添加一列，显示检测到的干扰源。已分类的干扰类型如下：

- Bluetooth-headset
- Bluetooth-stereo
- cordless-phone
- microwave-oven
- CWA
- video-bridge
- wifi

## The Dude

[The Dude](/docs/management-tools/dude) 可以显示任何配备受支持无线网卡的 RouterOS 设备的图形化频谱扫描。在 Dude 地图上选择该设备，右键单击它，然后选择 **Tools** > **Spectral Scan**。

![The Dude device context menu with Tools > Spectral Scan highlighted](/img/18dad4df3abf7fc5.webp)

Spectral Scan 窗口包含多个选项和视图模式：

![The Dude Spectral Scan window for an hAP ac with waterfall, usage and signal graphs for the 2.4 GHz band](/img/1f9413c23ef2332d.webp)
