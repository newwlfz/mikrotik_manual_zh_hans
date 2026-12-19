---
title: "TG-LR82 / TG-LR92 User Manual"
slug: /tg-lr-setup-guide
source: https://manual.mikrotik.com/hardware/tg-lr-setup-guide
captured_at: '2026-12-19T08:53:52.812Z'
translated_at: "2026-12-19T20:27:22.131Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

<span id="tg-lr"></span>

## 快速入门指南 {#quickstart-guide}

- 在 LoRaWAN 网络服务器上注册设备。如果设备型号不受支持，请使用 [`tg-lrx2-2.0-ul-dec.js`](pathname:///assets/tg-lrx2-2.0-ul-dec.js) 载荷解码器脚本。

- 激活设备：新设备初始处于 [SHUTDOWN](./hardware/tg-lr-setup-guide/#shutdown) 状态。将磁铁靠近开关并保持约 1.5 s 以输入数字 2，然后移开磁铁。设备以短促 LED 闪烁确认命令，并在 [RUN](./hardware/tg-lr-setup-guide/#run) 模式下重启。

- 等待入网。默认配置文件 0 每 5 分钟发送 [current-state](./hardware/tg-lr-setup-guide/#current-state) 和 [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation)。入网后的首个上行链路还可包含 [version](./hardware/tg-lr-setup-guide/#version)、[serial-number](./hardware/tg-lr-setup-guide/#serial-number)、[cfg-state](./hardware/tg-lr-setup-guide/#cfg-state) 和 [dev-health](./hardware/tg-lr-setup-guide/#dev-health) 帧。

# 解码首个上行链路，以校验温度、湿度、朝向、电池
和设备标识数据。配置和管理的主要方式是使用下行命令；请参阅 [设备命令](./hardware/tg-lr-setup-guide/#device-commands) 和 [命令编码](./hardware/tg-lr-setup-guide/#command-encoding)。
磁开关命令仍可用于激活以及本地操作
（例如配置文件或区域选择）；请参阅 [磁开关](./hardware/tg-lr-setup-guide/#magnet-switch)。

## 功能 {#functionality}

:::note

新设备处于 [SHUTDOWN](./hardware/tg-lr-setup-guide/#shutdown) 模式。要激活，请使用[磁开关命令](./hardware/tg-lr-setup-guide/#mag-sw-cmd)。
:::

<span id="id42"></span>

**Models**

| <span id="model"></span>Model | Description | Sensors |
| --- | --- | --- |
| <span id="tg-lr82"></span>TG-LR82 | LoRaWAN 1.0.4 Class A, B, 863.0 - 869.0 MHz band. | TMP116N, HDC2010, LIS2DW12 |
| <span id="tg-lr92"></span>TG-LR92 | LoRaWAN 1.0.4 Class A, B, 900.0 - 928.0 MHz band. | TMP116N, HDC2010, LIS2DW12 |

:::note

有关安全警告、硬件规格、安装和
法规信息，请参阅 [TG-LR82 硬件页面](https://manual.mikrotik.com/hardware/tg-lr82) 和 [TG-LR92 硬件页面](https://manual.mikrotik.com/hardware/tg-lr92)。
:::

<span id="id43"></span>

**Bands**

| Numeric code | Name | Description |
| --- | --- | --- |
| 1 | <span id="band-1ghz"></span>BAND_1GHz | Sub-GHz operating band. Frequency range is based on device [Model](./hardware/tg-lr-setup-guide/#model). |
| 2 | <span id="band-2ghz"></span>BAND_2GHz | 2.4GHz ISM band. Supported by both models; uses the LoRaWAN ISM2400 region automatically when active. |

<span id="id44"></span>

**操作模式**

| 数字代码 | 模式 | 描述 |
| --- | --- | --- |
| 0 | <span id="shutdown"></span>SHUTDOWN | 设备处于低功耗模式。网络和数据服务停止，但所有磁开关命令仍可用。可在此模式下更改设置，之后激活设备。 |
| 1 | <span id="run"></span>RUN | 设备加入网络并根据当前配置文件和配置发送上行链路。 |

<span id="id45"></span>

**<span id="supported-regions"></span>Supported regions**

| [X-Y](./hardware/tg-lr-setup-guide/#x-y) Code | [downlink](./hardware/tg-lr-setup-guide/#lora-set-region) | Common Name | [TG-LR82](./hardware/tg-lr-setup-guide/#tg-lr82) | [TG-LR92](./hardware/tg-lr-setup-guide/#tg-lr92) |
| --- | --- | --- | --- | --- |
| 1-1 | 1 | <span id="eu868"></span>EU868 | Yes |  |
| 2-1 | 2 | <span id="as923-grp1"></span>AS923_GRP1 |  | Yes |
| 3-1 | 3 | <span id="us915"></span>US915 |  | Yes |
| 4-1 | 4 | <span id="au915"></span>AU915 |  | Yes |
|  |  | <span id="ism2400"></span>ISM2400 | Yes | Yes |
| 6-1 | 7 | <span id="as923-grp2"></span>AS923_GRP2 |  | Yes |
| 7-1 | 8 | <span id="as923-grp3"></span>AS923_GRP3 |  | Yes |
| 8-1 | 9 | <span id="in865"></span>IN865 | Yes |  |
| 9-1 | 10 | <span id="kr920"></span>KR920 |  | Yes |

*X-Y* 代码是磁开关序列。数字 *downlink* 值由 [lora set-region](./hardware/tg-lr-setup-guide/#lora-set-region) 使用。

*ISM2400* 是 LoRaWAN 2.4 GHz 区域。两款型号均支持该区域，并且在 [BAND_2GHz](./hardware/tg-lr-setup-guide/#band-2ghz) 启用时自动使用。[BAND_2GHz](./hardware/tg-lr-setup-guide/#band-2ghz) 可为主频段或辅助频段（[lora primary-band](./hardware/tg-lr-setup-guide/#lora-primary-band)，[lora second-band](./hardware/tg-lr-setup-guide/#lora-second-band)）。

[lora set-region](./hardware/tg-lr-setup-guide/#lora-set-region) 仅配置 sub-GHz 区域。它无法选择
*ISM2400*，且在仅激活 [BAND_1GHz](./hardware/tg-lr-setup-guide/#band-1ghz) 时 *ISM2400* 不可用。
当前没有独立的 *ISM2400* 区域选择或运行时区域
切换；要使用它，请更改活动频段。

### LoRaWAN

设备支持 Class A 和 B，可在两个频段运行：[BAND_1GHz](./hardware/tg-lr-setup-guide/#band-1ghz) 和 [BAND_2GHz](./hardware/tg-lr-setup-guide/#band-2ghz)。
用户可配置周期性链路检查、MAC 时间同步（DeviceTimeReq）和网络 ADR。

#### 入网流程 {#join-procedure}

激活后（[RUN](./hardware/tg-lr-setup-guide/#run)），设备将尝试入网。设备在主频段
发送 Join-Request；如果未收到 Join-Accept，则等待退避间隔，并在启用了次频段时在次频段
发送下一个 Join-Request，否则再次在主频段发送。

:::note

加入尝试间隔取决于上一个 Join-Request 的空中传输时间和总加入时间。
请参阅 [1](./hardware/tg-lr-setup-guide/#id40) 第 7 节。如果上一个 Join-Request 使用了较低的数据速率，则预计间隔会更长。
:::

加入配置命令：[lora primary-band](./hardware/tg-lr-setup-guide/#lora-primary-band)、[lora second-band](./hardware/tg-lr-setup-guide/#lora-second-band)、[lora join-cfg](./hardware/tg-lr-setup-guide/#lora-join-cfg)。
有关如何将文本命令转换为用于下行链路的二进制编码，请参阅 [Command Encoding](./hardware/tg-lr-setup-guide/#command-encoding)。

#### 链路检查 {#link-check}

链路检查使终端设备能够验证网络是否仍然可达。大多数上行链路可以是非确认的，
因此它们不能证明网络已收到这些上行传输。当设备必须检测网络是否丢失时，请使用周期性链路检查或确认上行链路。

可通过 [lora link-chk](./hardware/tg-lr-setup-guide/#lora-link-chk) 针对每个频段单独配置链路检查。如果链路检查失败，设备会离开网络并重新启动入网流程。确认上行链路失败也会产生相同效果。

:::note

任何网络下行链路都会重置链路检查计时器，以避免不必要的 LinkCheckReq。
:::

#### 时间同步 {#time-synchronization}

时间同步为存储的事件提供绝对时间戳，而不是设备运行时间。事件和遥测数据可存储在本地并在之后发送，因此绝对时间可让应用了解事件实际发生的时间。当设备处于网络覆盖范围之外、并在恢复覆盖后上报所收集的数据时，这一功能非常有用。

设备支持通过 DeviceTimeReq MAC 命令进行可选的时间同步。要配置参数或请求立即同步，请参阅命令 [lora clk-sync](./hardware/tg-lr-setup-guide/#lora-clk-sync)。

#### Class B

设备支持 Class B 操作。可通过 [lora class](./hardware/tg-lr-setup-guide/#lora-class) 手动请求 Class B 操作，也可使用 [lora cfg-class-b](./hardware/tg-lr-setup-guide/#lora-cfg-class-b) 将设备配置为入网时自动切换到 Class B。

#### ADR Configuration

可以使用 [lora adr-cfg](./hardware/tg-lr-setup-guide/#lora-adr-cfg) 禁用网络 ADR 并设置固定数据速率。

:::warning

在 FW 2.0.1 中，设备已加入时所做的 ADR 更改可能要等到设备重新加入或重启后才会生效（[LORA-281](./hardware/tg-lr-setup-guide/#lora-281)）。禁用网络 ADR 时，仅 DR0 可作为固定数据速率工作（[LORA-282](./hardware/tg-lr-setup-guide/#lora-282)）。更改 ADR 后请重置设备；禁用网络 ADR 时，请使用 DR0。
:::

#### 离开网络 {#leaving-network}

如果发生[链路检查](./hardware/tg-lr-setup-guide/#link-check)或确认上行链路故障，设备将离开网络并重新启动加入过程。

#### 凭据 {#credentials}

设备具有随每台设备提供的出厂配置默认凭据：[DevEUI](./hardware/tg-lr-setup-guide/#deveui)、[JoinEUI](./hardware/tg-lr-setup-guide/#joineui)、[AppKey](./hardware/tg-lr-setup-guide/#appkey)。

<span id="deveui"></span>DevEUI and <span id="joineui"></span>JoinEUI are IEEE 64-bit EUI ([2](./hardware/tg-lr-setup-guide/#id41)) written MSB first.
On air byte order is LSB first. See [1](./hardware/tg-lr-setup-guide/#id40) section 6.2.5.

<span id="appkey"></span>AppKey is 16 byte AES128 encryption key and is written as stored in device memory. AppKey must be kept secret!

要更改 [JoinEUI](./hardware/tg-lr-setup-guide/#joineui) 和 [AppKey](./hardware/tg-lr-setup-guide/#appkey)，请使用命令：[lora join-eui](./hardware/tg-lr-setup-guide/#lora-join-eui)、[lora net-key](./hardware/tg-lr-setup-guide/#lora-net-key) 和 [lora cred](./hardware/tg-lr-setup-guide/#lora-cred)。
命令 [lora join-eui](./hardware/tg-lr-setup-guide/#lora-join-eui) 和 [lora net-key](./hardware/tg-lr-setup-guide/#lora-net-key) 可按任意顺序多次执行，以写入新的待处理加入凭据。

写入新的待处理凭据后，可执行 “[lora cred](./hardware/tg-lr-setup-guide/#lora-cred) 600,1” 或 “[app reset](./hardware/tg-lr-setup-guide/#app-reset) 0” 以使用新凭据尝试入网。如果加入接受未确认新凭据，设备将恢复为之前的凭据。
已知问题请参阅 [LORA-275](./hardware/tg-lr-setup-guide/#lora-275) 和 [LORA-276](./hardware/tg-lr-setup-guide/#lora-276)！

写入 JoinEUI 和 AppKey 并尝试入网的示例序列：

```none
lora join-eui 87904163,0x00,0x16,0xC0,0x01,0xFF,0xFE,0x00,0x00
lora net-key 87904163,0x00,0x01,0x02,0x03,0x04,0x05,0x06,0x07,0x08,0x09,0x0A,0x0B,0x0C,0x0D,0x0E,0x0F
lora cred 600
app reset 0
// device reboots and attempts join using new credentials with 600s timeout
```

上一示例中的 JoinEUI 可以直接复制/粘贴为 00 16 C0 01 FF FE 00 00，用于注册新设备。
[lora join-eui](./hardware/tg-lr-setup-guide/#lora-join-eui) 参数采用高位字节在前（MSB first）。

:::warning

执行 *lora cred &lt;confirm-timeout-s&gt;,87904163* 将在不进行入网验证尝试的情况下强制确认凭据！你可能会失去对设备的访问权限！
:::

### 上行消息 {#uplink-messages}

每条 LoRaWAN 上行链路可携带一个或多个待发送的[数据帧](./hardware/tg-lr-setup-guide/#data-frames)。帧按 frame-ID 升序添加。第一个 frame-type 增量编码在 FPort 字段中；其他类型增量编码在 FRMPayload 开头，随后是帧内容。因此，FPort 值取决于第一个帧类型，而不是固定的应用端口。

设备仅打包当前载荷可容纳的帧。无法容纳的帧保持待发送状态，留待下一次上行链路。如果任一已打包帧配置为 confirmed，则整个上行链路以 confirmed 方式发送。confirmed 上行链路失败会导致设备离开网络并重新启动入网流程。

:::note

有关帧编码详情，请参阅 [`tg-lrx2-2.0-ul-dec.js`](pathname:///assets/tg-lrx2-2.0-ul-dec.js) 脚本。该脚本可原样用于
应用服务器载荷解码器。
:::

### 遥测 {#telemetry}

#### 设备配置文件 {#device-profiles}

设备具有 6 个可配置配置文件。每个配置文件存储独立的传感器和上行链路发送配置。
这样设备可以快速更改运行特性，而无需开销较大的下行链路配置消息。
可使用 [设备命令](./hardware/tg-lr-setup-guide/#device-commands)、[magnet](./hardware/tg-lr-setup-guide/#mag-sw-cmd) 切换配置文件，甚至可根据评估后的 [数据规则](./hardware/tg-lr-setup-guide/#data-rules) 切换。
例如，在每天上行链路数次的周期性 keepalive 模式与每隔几分钟进行一次更快速遥测之间切换。

:::note

MikroTik 可支持您的特定使用场景，并可提供具有自定义默认配置的新设备。
:::

设备预配置了评估配置，以展示部分可能的使用场景：

<span id="id46"></span>

**默认配置文件配置**

| <span id="profile-number"></span>Profile Number | Name | Description |
| --- | --- | --- |
| 0 | Sensor Telemetry | Send [current-state](./hardware/tg-lr-setup-guide/#current-state), [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation) every 5 minutes. Send remaining telemetry every 60 minutes. |
| 1 | Activity Monitor | Send [activity](./hardware/tg-lr-setup-guide/#activity), [full-activity](./hardware/tg-lr-setup-guide/#full-activity), [current-state](./hardware/tg-lr-setup-guide/#current-state) every 60 min and generate [activity_state](./hardware/tg-lr-setup-guide/#activity-state) events on LOW and IDLE state changes. |
| 2 | Magnet Switch | Send [mag-switch](./hardware/tg-lr-setup-guide/#mag-switch), [current-state](./hardware/tg-lr-setup-guide/#current-state), [device-events](./hardware/tg-lr-setup-guide/#device-events) every 60 minutes and generate a [mag_sw_cnt](./hardware/tg-lr-setup-guide/#mag-sw-cnt) event when the magnet has been removed for at least 20 seconds. Save up to 10 events. |
| 3 | Orientation | Send [current-state](./hardware/tg-lr-setup-guide/#current-state), [device-events](./hardware/tg-lr-setup-guide/#device-events), [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation) every 60 minutes. Generate a [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation) frame when the rotation angle exceeds 30 degrees. Generate [angle_1](./hardware/tg-lr-setup-guide/#angle-1) and [meta_rule_id](./hardware/tg-lr-setup-guide/#meta-rule-id) events when the device is close to reference vector V=(0,1,1). Save up to 3 events. |
| 4 | Asset Monitor | Send [dev-health](./hardware/tg-lr-setup-guide/#dev-health), [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation), histograms, [ema-temp](./hardware/tg-lr-setup-guide/#ema-temp), [ema-humid](./hardware/tg-lr-setup-guide/#ema-humid), [motion-events](./hardware/tg-lr-setup-guide/#motion-events), [impact-count](./hardware/tg-lr-setup-guide/#impact-count), and *device-events* every 3 hours. Additional frames and events are generated by the factory rules for orientation, impact, free fall, temperature, humidity, and magnet removal. Save up to 10 events. |
| 5 | Empty |  |

确切的原厂默认配置命令请参阅 [`default-cfg.txt`](pathname:///assets/tg-lrx2-default-cfg.txt)。

##### 出厂默认值与自定义配置 {#factory-defaults-and-custom-configuration}

设备出厂时带有完整的出厂配置。创建自定义配置时，仅发送更改出厂值所需的命令。未更改的设置保留其出厂值。复用出厂设置可减少下行消息的数量和大小。

出厂配置文件 1-4 也包含示例规则。如果自定义使用场景不需要这些规则，请在添加新规则前一次性删除所有规则：

```none
data del-rule
```

[data del-rule](./hardware/tg-lr-setup-guide/#data-del-rule) 不带规则编号时会删除所有规则，包括出厂规则。随后即可将规则编号用于新配置，而不会与出厂示例混合。

若要返回到已知测试状态，请恢复出厂配置：

```none
app factory-reset 984651411,,2500
```

此操作会将设备恢复到确切的出厂状态（包括出厂规则），并重置 join nonce 值。设备必须重新加入网络，出厂后写入的自定义凭据或设置将会丢失。在试验新配置之前需要可重复的基线时，使用此命令。

#### 配置传感器 {#configuring-sensors}

##### 采样间隔 {#sampling-intervals}

可使用 [data poll-cfg](./hardware/tg-lr-setup-guide/#data-poll-cfg) 命令针对特定用例配置周期性温度、湿度和电池电压采样。设备采样数据的频率可以高于上行帧的发送频率。这样便可发送平均值或执行基于规则的决策。由于采样间隔会影响设备功耗，因此可利用这一点延长使用寿命。

##### 帧触发的传感器刷新 {#frame-triggered-sensor-refresh}

[data poll-cfg](./hardware/tg-lr-setup-guide/#data-poll-cfg) 包含 *on-ul-stale* 选项。该选项在出厂配置中默认启用。其预期用途是在正常轮询间隔长于帧间隔时，使传感器数据保持相对新鲜并与上行时序对齐。在该配置下，帧调度充当额外的传感器轮询触发器。

启用 *on-ul-stale* 后，调度 [current-state](./hardware/tg-lr-setup-guide/#current-state)、[device-orientation](./hardware/tg-lr-setup-guide/#device-orientation)、[last-temp](./hardware/tg-lr-setup-guide/#last-temp)、[ema-temp](./hardware/tg-lr-setup-guide/#ema-temp)、[last-humid](./hardware/tg-lr-setup-guide/#last-humid)、[ema-humid](./hardware/tg-lr-setup-guide/#ema-humid) 或 [dev-health](./hardware/tg-lr-setup-guide/#dev-health) 会使设备检查温度/湿度、电池和方向采样数据的新鲜度。任何超出过期超时的传感器组都会被标记为强制采样。该请求由数据服务异步处理，不会阻塞帧调度。无论调度的帧包含哪些字段，检查都涵盖全部三个组。例如，调度 [current-state](./hardware/tg-lr-setup-guide/#current-state) 也可以刷新电池和方向数据，而调度 [dev-health](./hardware/tg-lr-setup-guide/#dev-health) 可以刷新温度、湿度和方向。

当前失效超时为 15 秒。这是固定的固件值，无法通过 [data poll-cfg](./hardware/tg-lr-setup-guide/#data-poll-cfg) 配置。设备使用严格的“早于”比较，因此恰好 15 秒前的采样不会刷新。强制采样不会改变正常的周期性采样计划。如果帧的调度间隔小于 15 秒，则并非每个帧都会触发新采样。

帧调度作为轮询触发器，可以在不更改正常周期间隔的情况下进行配置：

```none
data poll-cfg 32,3600,0,0,0,0,0,1,21600
frame set-cfg 32,300,0,0,current-state
```

在本示例中，温度/湿度的周期间隔为一小时，电池的周期间隔为六小时，而 [current-state](./hardware/tg-lr-setup-guide/#current-state) 每五分钟调度一次。每个调度帧都会刷新三个传感器组中超过 15 秒未更新的组。由于会检查所有组，频繁的 [current-state](./hardware/tg-lr-setup-guide/#current-state) 帧也可能使电池和方向采样保持活跃；请将这一点纳入功耗预算。

将 *on-ul-stale* 设置为 0 可禁用帧触发的刷新。此时即使采样已过期，帧也会使用最新的采样。

:::warning

当帧被调度时检查 *on-ul-stale*，而不是在发送时检查。如果上行链路因占空比限制而延迟，则帧发送时传感器数据可能已超过过期超时时间。帧处于待处理状态期间不会重复检查。
:::

##### 平均值 {#averaging}

设备还会跟踪以下项中采样值的平均值：[temperature_ema](./hardware/tg-lr-setup-guide/#temperature-ema)、[humidity_ema](./hardware/tg-lr-setup-guide/#humidity-ema)、[battery_mv_ema](./hardware/tg-lr-setup-guide/#battery-mv-ema)、[angle_ema](./hardware/tg-lr-setup-guide/#angle-ema)。命令 [data ema-cfg](./hardware/tg-lr-setup-guide/#data-ema-cfg) 配置指数移动平均（<span id="ema"></span>EMA）周期，并且在启用 *send-ema-** 时，还可选择在 [current-state](./hardware/tg-lr-setup-guide/#current-state)、[dev-health](./hardware/tg-lr-setup-guide/#dev-health)、[device-orientation](./hardware/tg-lr-setup-guide/#device-orientation) 中发送 [EMA](./hardware/tg-lr-setup-guide/#ema) 值。

[data ema-cfg](./hardware/tg-lr-setup-guide/#data-ema-cfg) 中的计数参数 *temp-cnt*、*humid-cnt*、*bat-cnt*、*orient-cnt* 决定用于移动平均计算的系数 *a*。移动 EMA 根据前一个值 *ema* 和新值 *sample* 按如下方式计算：

```none
ema(t) = sample(t) * a + ema(t-1) * (1 - a)
```

要获得 EMA 的近似时间常数 *t*，需要使用由 [data poll-cfg](./hardware/tg-lr-setup-guide/#data-poll-cfg) 和 [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) 配置的采样间隔（*interval*）及相应的计数参数（*N*）：

```none
t ~ (N + 1) * interval / 2
```

要获得 [data ema-cfg](./hardware/tg-lr-setup-guide/#data-ema-cfg) 所需的计数参数值：

```none
N ~ 2 * t / interval - 1
```

Example:

使用 [data poll-cfg](./hardware/tg-lr-setup-guide/#data-poll-cfg) 将温度采样间隔 *th-poll-int* 配置为 30s。要配置时间常数 t ~ 60 分钟的 EMA：

```none
temp-cnt = 2 * 3600 / 30 - 1 = 239
```

假设使用配置文件 #0，且不想更改其他参数，则需要发送命令：

```none
data ema-cfg 1,239
```

##### 直方图 {#histogram}

所有周期性采样均添加到温度和湿度直方图。直方图可作为常规遥测的补充，也可单独用于监测温度和湿度分布。使用 [data temp-histo-cfg](./hardware/tg-lr-setup-guide/#data-temp-histo-cfg) 和 [data humid-histo-cfg](./hardware/tg-lr-setup-guide/#data-humid-histo-cfg) 命令配置分箱和 epoch 间隔，和/或启用 [temp-histogram](./hardware/tg-lr-setup-guide/#temp-histogram) 和 [humid-histogram](./hardware/tg-lr-setup-guide/#humid-histogram) 帧。所有直方图帧均包含 epoch 编号，用于检测直方图计数器重置。由于每个分箱的帧大小限制为 1B，如果内部的分箱计数器值超过 255，则直方图在上行传输时将进行归一化（概率类型）。

配置示例：

```none
data temp-histo-cfg 1,86400,0,0,1,1,-10,0,10,15,17.5,20,22.5,25.0,30
data humid-histo-cfg 1,86400,0,0,1,1,10,20,30,40,50,60,70,80,90
```

##### 朝向 {#orientation}

*设备加速度计轴。*

可使用命令配置设备相对于地球的周期性 3D 方向采样：[data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg)。此外，可配置 3 个用户方向向量 ref-1、ref-2、ref-3 以检测特定的设备方向。用户变量 [angle_1](./hardware/tg-lr-setup-guide/#angle-1)、[angle_2](./hardware/tg-lr-setup-guide/#angle-2)、[angle_3](./hardware/tg-lr-setup-guide/#angle-3) 包含设备上次采样方向与用户定义向量之间的当前角度。这些变量可在 [Data Rules](./hardware/tg-lr-setup-guide/#data-rules) 中用于触发特定方向。[angle_ema](./hardware/tg-lr-setup-guide/#angle-ema) 是设备上次采样方向与采样 [EMA](./hardware/tg-lr-setup-guide/#ema) 值之间的角度。此外，还可通过 [major_axis_orientation](./hardware/tg-lr-setup-guide/#major-axis-orientation) 变量获取粗略方向。

<span id="id48"></span>

**[major_axis_orientation](./hardware/tg-lr-setup-guide/#major-axis-orientation) description**

| Value | Numeric code | Description |
| --- | --- | --- |
| XH | 0 | X up |
| HL | 1 | X down |
| YH | 2 | Y up |
| YL | 3 | Y down |
| ZH | 4 | Z up |
| ZL | 5 | Z down |
| DISABLED | 7 | sensor disabled |

粗略方向的优点在于它会在 [current-state](./hardware/tg-lr-setup-guide/#current-state) 帧中发送。

##### 活动监视器 {#activity-monitor}

设备具有基于加速度计的活动监控服务。该服务会自动管理一个用于判断移动/活动的简单状态机。[activity_s](./hardware/tg-lr-setup-guide/#activity-s)、[high_activity_s](./hardware/tg-lr-setup-guide/#high-activity-s)、[total_activity_s](./hardware/tg-lr-setup-guide/#total-activity-s) 统计各状态的累计时间，[activity_state](./hardware/tg-lr-setup-guide/#activity-state)、[activity_state_etm](./hardware/tg-lr-setup-guide/#activity-state-etm) 保存状态信息。

命令 [data activity-cfg](./hardware/tg-lr-setup-guide/#data-activity-cfg) 可用于配置活动监控的模式和阈值。[data activity-cal](./hardware/tg-lr-setup-guide/#data-activity-cal) 可用于针对特定模式自动执行校准。

*level1-th* 和 *level2-th* 的单位为 *1/64 * 2G*，不受其他加速度计设置（如 *data acc-cfg* 中设置）影响。*level2-cnt* 由内部计算，用户不可配置。*level2-cnt* 始终在 7..15 范围内，计算方式如下：

```none
level2-cnt = 7 + round((1 - ((level2-th - level1-th - 1) / 61)) * 8)
```

<span id="id49"></span>

**[activity_state](./hardware/tg-lr-setup-guide/#activity-state) description**

| Numeric code | Value |
| --- | --- |
| 0 | IDLE |
| 1 | LOW |
| 2 | HIGH |
| 3 | DISABLED |

###### 单次模式 {#single-mode}

在 [data activity-cfg](./hardware/tg-lr-setup-guide/#data-activity-cfg) 中，模式设置为 single。

- 如果任意轴上的加速度计采样值高于 *level1-th*，设备将从 IDLE 状态转为 LOW 状态。

- 如果至少 1.3s 内的所有采样值均低于 *level1-th*，设备将从 LOW 状态转为 IDLE 状态。

:::note

1.3 s 的 LOW 到 IDLE 时序适用于单级模式。在双级
模式下，加速度计和状态机使用不同的时序；请仅在双级模式下使用
[双级模式](./hardware/tg-lr-setup-guide/#dual-mode) 表中的 5 s 转换。
:::

设置配置文件 #0 为单模式且阈值为 0.25G 的示例：

```none
data activity-cfg 1,1,8,63
```

###### 双模式 {#dual-mode}

将 [data activity-cfg](./hardware/tg-lr-setup-guide/#data-activity-cfg) 中的 Mode 设置为 dual。

在双模式下，LOW 状态有两个子状态：LOW1 和 LOW2，二者均表示 LOW。设备在这两种状态期间都会报告 LOW 状态，并且活动计数器值会像处于 LOW 状态时一样递增。唯一区别在于这些状态之间的转换逻辑。

<span id="id50"></span>

**[activity_state](./hardware/tg-lr-setup-guide/#activity-state) 双模状态转换**

| Current | Next | Condition |
| --- | --- | --- |
| IDLE | LOW2 | sample &gt; *level1-th* |
| LOW2 | LOW1 | sample &lt; *level2-th* at least 5s |
| LOW1 | LOW2 | sample &gt; *level1-th* |
| LOW2 | HIGH | sample &gt; *level2-th* at least *level2-cnt* times |
| LOW1 | IDLE | sample &lt; *level1-th* at least 5s |
| HIGH | LOW1 | sample &lt; *level2-th* at least 5s |

将配置文件 #0 设置为双模并将阈值设为 0.25G 和 0.5G 的示例：

```none
data activity-cfg 1,2,8,16
```

###### 校准 {#calibration}

除了手动配置 *level1-th* 和 *level2-th* 外，还提供活动校准功能。
执行命令 [data activity-cal](./hardware/tg-lr-setup-guide/#data-activity-cal) 将对 *cal-level* 进行自动校准。*level-one* 将为 *profile-mask* 中选中的所有配置文件校准 *level1-th*，而
*level-two* 将为这些配置文件校准 *level2-th*。对于双模，可以依次运行 *level-one* 和
*level-two*。校准耗时为 15s。该功能主要适用于周期性运动或振动。

:::note

在校准过程或活动监视器测试期间，启用 LED 可能有助于确保正常运行。
:::

使用单级活动监视器校准配置文件 #0 的示例：

:::warning

启用方向功能时进行活动校准会导致故障并重启设备。
校准前使用 [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) 禁用，完成后重新启用。请参阅 [LORA-279](./hardware/tg-lr-setup-guide/#lora-279)。
:::

1. 将设备置于存在周期性运动或活动的环境中以进行校准。

2. 发送命令：

   ```none
   data activity-cfg 1,1,,,1
   data activity-cal 1,1,1
   ```

3. 观察 LED 周期性闪烁 2 次/1.5 秒，持续约 15 秒。

4. 测试运动检测。在 LOW 活动期间，设备将闪烁 LED 3 次/1 秒。

5. 如果校准结果可接受，发送命令以禁用 LED：

   ```none
   data activity-cfg 1,,,,0
   ```

使用双级活动监视器校准配置文件 #0 的示例：

1. 将设备置于存在周期性移动或活动的环境中，以便进行级别 1 校准。

2. 发送命令：

   ```none
   data activity-cfg 1,2,,,1
   data activity-cal 1,1,1
   ```

3. 观察 LED 每 1.5 秒闪烁 2 次，持续约 15 秒。

4. 将设备置于适用于级别 2 校准的环境中。

5. 发送命令以校准级别 2：

   ```none
   data activity-cal 1,2,1
   ```

6. 观察 LED 以 2x/1.5s 周期性闪烁约 15s。

7. 测试运动检测。在 HIGH 活动期间，设备将以 6x/1s 闪烁 LED。

8. 如果校准结果可接受，发送命令以禁用 LED：

   ```none
   data activity-cfg 1,,,,0
   ```

:::note

校准后，可使用命令 [data activity-cfg](./hardware/tg-lr-setup-guide/#data-activity-cfg) 手动更改 *level1-th* 和 *level2-th*。
:::

##### 冲击和自由落体 {#impact-and-free-fall}

可使用命令 [data acc-cfg](./hardware/tg-lr-setup-guide/#data-acc-cfg) 配置设备加速度计，用于基本的冲击和自由落体检测。
帧：[motion-events](./hardware/tg-lr-setup-guide/#motion-events)、[impact-count](./hardware/tg-lr-setup-guide/#impact-count) 包含相关数据字段。[current-state](./hardware/tg-lr-setup-guide/#current-state) 包含 [impact_evnt](./hardware/tg-lr-setup-guide/#impact-evnt)、
[free_fall_evnt](./hardware/tg-lr-setup-guide/#free-fall-evnt) 标志，用于指示新事件。如果倾向于显式读取，可使用这些标志。

变量 [impact_cnt](./hardware/tg-lr-setup-guide/#impact-cnt)、[impact_cnt_x](./hardware/tg-lr-setup-guide/#impact-cnt-x)、[impact_cnt_y](./hardware/tg-lr-setup-guide/#impact-cnt-y)、[impact_cnt_z](./hardware/tg-lr-setup-guide/#impact-cnt-z)、[impact_etm](./hardware/tg-lr-setup-guide/#impact-etm)、[free_fall_cnt](./hardware/tg-lr-setup-guide/#free-fall-cnt)、
[free_fall_etm](./hardware/tg-lr-setup-guide/#free-fall-etm) 支持基于规则的逻辑。

:::warning

启用 [Activity Monitor](./hardware/tg-lr-setup-guide/#activity-monitor) 后，无法使用冲击和自由落体检测，且这些检测会被忽略。
:::

#### 数据规则 {#data-rules}

使用 [data set-rule](./hardware/tg-lr-setup-guide/#data-set-rule) 和 [data del-rule](./hardware/tg-lr-setup-guide/#data-del-rule) 最多可存储 32 条用户规则。
规则包含测试表达式、可选输入表达式和可选操作。
如果省略 &lt;rule-num&gt;，则使用第一个空闲规则槽。[data del-rule](./hardware/tg-lr-setup-guide/#data-del-rule)
不带规则编号时删除所有规则；带规则编号时删除一条规则。
规则配置在重启后仍会保留；规则评估状态会在重启时
重置。

:::note

在构建其他用例时，不带规则编号的 [data del-rule](./hardware/tg-lr-setup-guide/#data-del-rule) 会一次性移除所有出厂示例规则。请参阅[出厂默认值和
自定义配置](./hardware/tg-lr-setup-guide/#factory-defaults-and-custom-configuration)。
:::

用于添加或覆盖规则的命令语法：

```none
data set-rule [<rule-num>],<test-expr>,[<input-expr>],[<switch-profile>],[<make-event-0>],[<make-event-1>], [<make-event-2>],[<make-event-3>],[<send-frame-0>],[<send-frame-1>],[<send-frame-2>],[<send-frame-3>],[<clr-timer-mask>]
```

##### 规则模型 {#rule-model}

测试表达式针对来自[用户变量](./hardware/tg-lr-setup-guide/#user-variables)的一个值进行评估，并
生成规则的 <span id="local-state"></span>本地状态。本地状态与可选的输入
规则结合后，生成规则的 <span id="combined-state"></span>组合状态。

只有当 [组合状态](./hardware/tg-lr-setup-guide/#combined-state) 从 false 变为 true 时，才会执行动作。
当其保持为 true 时，不会重复执行动作。当其变回 false 时，
不会执行任何动作。

规则按依赖顺序进行评估。不带输入的规则先进行评估，
然后是输入规则已经评估过的规则。规则编号用于标识
规则和输入引用；它们不定义评估顺序。直接依赖自身
或通过其他规则依赖自身的规则不会进行评估。

##### 测试表达式 {#test-expression}

`<test-expr>: [^] <variable-type> <operator> <argument>`

| 元素 | 描述 |
| --- | --- |
| [^] | 在表达式中使用变量的绝对值 |
| [variable-type](./hardware/tg-lr-setup-guide/#variable-type) | 来自 [User Variables](./hardware/tg-lr-setup-guide/#user-variables) 的变量名称或数字 ID |
| &lt;operator&gt; | &gt;, &gt;=, &lt;, &lt;=, ==, !=, % |
| &lt;argument&gt; | 数值 |

当 `abs(variable) % abs(argument)` 的整数部分为零时，*%* 运算符为真。&lt;argument&gt; 不得为零。

支持小数参数，并使用定点编码。尽可能优先使用整数参数，因为小数值会增加规则编码大小。仅对精确值变量使用 *==* 和 *!=*；对于实测模拟值，优先使用阈值比较。

诸如 [mag_sw_etm](./hardware/tg-lr-setup-guide/#mag-sw-etm)、[impact_etm](./hardware/tg-lr-setup-guide/#impact-etm)、[timer_1](./hardware/tg-lr-setup-guide/#timer-1)、[profile_etm](./hardware/tg-lr-setup-guide/#profile-etm) 和 [activity_state_etm](./hardware/tg-lr-setup-guide/#activity-state-etm) 等时间值以秒为单位。[daytime_tm](./hardware/tg-lr-setup-guide/#daytime-tm) 和 [unix_time](./hardware/tg-lr-setup-guide/#unix-time) 仅在[时间同步](./hardware/tg-lr-setup-guide/#time-synchronization)后有用。

Example:

```none
data set-rule 0,profile == 0
data set-rule 1,^temperature > 30.55
data set-rule 2,impact_etm < 60
```

在规则命令中使用变量名。*tg-lrx2-encode* 工具会将变量名和帧名转换为数字 ID，并将命令编码为紧凑的二进制下行格式。

##### 输入表达式 {#input-expression}

当规则需要依赖其他规则的结果时，使用输入表达式。
这样可以基于多个测试表达式构建逻辑。

`<input-expr>: [&][|][!]<input-rule>[<]...`

| 术语 | 描述 |
| --- | --- |
| [&] | 将输入与当前组合值进行 AND 运算 |
| [\|] | 将输入与当前组合值进行 OR 运算 |
| [!] | 反转输入值 |
| &lt;input-rule&gt; | 使用其状态的规则编号 |
| [&lt;] | 使用输入规则的[组合状态](./hardware/tg-lr-setup-guide/#combined-state)，否则使用其[本地状态](./hardware/tg-lr-setup-guide/#local-state)。 |

第一个输入项与规则的本地状态组合。其余每个项都应用于结果。不使用括号，也没有运算符优先级。

:::warning

各项条件按输入规则编号升序应用，与命令中书写的顺序无关。在编写表达式时
很容易忽略这一点。
:::

如果磁开关在不到 15 秒前改变了状态，并且 [温度](./hardware/tg-lr-setup-guide/#temperature) 或 [湿度](./hardware/tg-lr-setup-guide/#humidity) 超出范围（-5..55 和 10..90%），以下配置将发送 [current-state](./hardware/tg-lr-setup-guide/#current-state) 数据帧：

```none
data del-rule
data set-rule 0,temperature < -5
data set-rule 1,temperature > 55
data set-rule 2,humidity < 10
data set-rule 3,humidity > 90,|0|1|2
data set-rule 4,mag_sw_etm < 15,&3<,,,,,,current-state
```

规则 3 使用 OR 将其自身结果与规则 0、1 和 2 合并。规则 4 使用 AND 将其自身结果与规则 3 的合并状态合并。因此，当磁开关最近改变过状态，并且任一温度或湿度阈值成立时，规则 4 的操作会运行。

:::warning

规则编号不是求值顺序。规则按依赖顺序
求值。避免循环依赖：循环中的规则不会被求值。
输入规则必须启用；已禁用的输入规则不参与
求值顺序。
:::

##### Actions

如果[组合状态](./hardware/tg-lr-setup-guide/#combined-state)变为 true，则针对该转换仅执行一次操作。操作按以下顺序执行：生成事件、调度帧、重置用户计时器。可选的配置文件切换会在当前评估轮次中的所有规则执行完毕后再应用。因此，同一轮次中的规则仍会看到之前的配置文件；新配置文件从下一评估轮次开始使用。

如果指定了 &lt;switch-profile&gt; 参数，则会更改活动配置文件。值范围为 0..5。这不会将该配置文件设为默认；请使用带 *make-default* 的 [app profile](./hardware/tg-lr-setup-guide/#app-profile) 或 magnet profile 命令将其持久化。例如，如果温度降至 15 C 以下，设备将切换到配置文件 5（[设备配置文件](./hardware/tg-lr-setup-guide/#device-profiles)）：

```none
data set-rule 1,temperature < 15,,5
```

每条规则最多可调度 4 个不同的[数据帧](./hardware/tg-lr-setup-guide/#data-frames)。已调度的帧会在网络栈有可用的空口时间后立即发送；不会等待配置的周期性上行链路间隔：

```none
data set-rule 0,impact_cnt % 10,,,,,,,current-state,device-orientation,dev-health,ema-temp
```

:::note

如果需发送超过 4 个帧，可以使用规则串联。
:::

每条规则最多可生成 4 个不同事件。事件在操作执行时
捕获，相关说明见 [事件](./hardware/tg-lr-setup-guide/#events)：

```none
data set-rule 0,impact_cnt % 10,,,temperature_ema,humidity_ema,activity_state,timer_1
```

可选的 &lt;clr-timer-mask&gt; 会在操作执行时重置用户定时器。请参阅
[定时器和规则 ID 事件](./hardware/tg-lr-setup-guide/#timers-and-rule-id-events)。

##### 事件 {#events}

[操作](./hardware/tg-lr-setup-guide/#actions)可选择生成事件。事件存储在设备内存中，并通过
[device-events](./hardware/tg-lr-setup-guide/#device-events) 帧发送。事件存储按配置文件使用
[data event-cfg](./hardware/tg-lr-setup-guide/#data-event-cfg) 进行配置：

| 选项 | 说明 |
| --- | --- |
| max-count | 存储事件的最大数量（0 表示禁用事件存储，范围为 1..100）。 |
| send-th | 当待发送计数达到此值时，调度 [device-events](./hardware/tg-lr-setup-guide/#device-events)。设为 0 表示每个新事件后都调度一个帧。 |
| discard | 存储已满时选择最早或最新的进行丢弃。 |
| send-all | 发送 [device-events](./hardware/tg-lr-setup-guide/#device-events) 帧后，只要仍有事件，就再调度一个帧。 |

当通过 [frame set-cfg](./hardware/tg-lr-setup-guide/#frame-set-cfg) 周期性调度 [device-events](./hardware/tg-lr-setup-guide/#device-events) 帧时、通过 [frame send](./hardware/tg-lr-setup-guide/#frame-send) 立即发送时、通过规则的 send-frame 操作发送时，或由 send-th 阈值自动触发时，事件就会发送。使用 [data erase-events](./hardware/tg-lr-setup-guide/#data-erase-events) 可擦除全部事件或指定数量的最早事件。

[device-events](./hardware/tg-lr-setup-guide/#device-events) 帧中的每条事件记录包含：

- 一个长度字节；第 7 位被置位表示后面还有更多记录；

- a 4-byte timestamp;

- 1 字节事件代码；

- 一个可选值。

时间戳为 [时间同步](./hardware/tg-lr-setup-guide/#time-synchronization) 之后的 UNIX 时间，否则为设备运行时间。
事件代码 0..99 是用户变量事件，携带变量值。事件代码
100..229 保留给规则事件；[meta_rule_id](./hardware/tg-lr-setup-guide/#meta-rule-id) 使用代码
*100 + rule-number*，且不携带值。提供的载荷解码器会解析这些记录。

示例命令：

```none
data event-cfg 1,50,10,0,1
data erase-events
data erase-events 10
```

第一条命令将 profile 0 配置为最多存储 50 个事件，当至少 10 个事件待处理时调度 [device-events](./hardware/tg-lr-setup-guide/#device-events)，已满时丢弃最旧的事件，并在仍有事件时继续发送。第二条命令擦除所有事件；第三条命令擦除最旧的 10 个事件。

##### 定时器和 Rule ID 事件 {#timers-and-rule-id-events}

[timer_1](./hardware/tg-lr-setup-guide/#timer-1)、[timer_2](./hardware/tg-lr-setup-guide/#timer-2)、[timer_3](./hardware/tg-lr-setup-guide/#timer-3) 和 [timer_4](./hardware/tg-lr-setup-guide/#timer-4) 是自由运行的用户定时器。它们从上次复位开始按秒计数，并在设备重启时复位。

[data timer](./hardware/tg-lr-setup-guide/#data-timer) 设置所选定时器的已过时间值。省略的参数保持不变：

```none
data timer 0
data timer ,0
data timer ,,,0
```

第一条命令重置 [timer_1](./hardware/tg-lr-setup-guide/#timer-1)，第二条重置 [timer_2](./hardware/tg-lr-setup-guide/#timer-2)，第三条重置 [timer_4](./hardware/tg-lr-setup-guide/#timer-4)。

&lt;clr-timer-mask&gt; 动作参数是 4 位掩码：位 0 重置 [timer_1](./hardware/tg-lr-setup-guide/#timer-1)，位 1 重置 [timer_2](./hardware/tg-lr-setup-guide/#timer-2)，位 2 重置 [timer_3](./hardware/tg-lr-setup-guide/#timer-3)，位 3 重置 [timer_4](./hardware/tg-lr-setup-guide/#timer-4)。

[meta_rule_id](./hardware/tg-lr-setup-guide/#meta-rule-id) 是一种特殊的 event-action 值。它不能用作常规测试变量。当动作针对 [meta_rule_id](./hardware/tg-lr-setup-guide/#meta-rule-id) 生成事件时，事件代码为 *100 + rule-number*，且该事件没有值。解码器将此事件报告为 *data_rule*。当多个规则发送同一帧时，可据此确定触发了哪个规则。例如：

```none
data set-rule 0,temperature > 30,,,temperature,meta_rule_id,,,current-state
data set-rule 1,humidity > 90,,,humidity,meta_rule_id,,,current-state
```

当任一规则触发时，将调度 [current-state](./hardware/tg-lr-setup-guide/#current-state)，并且事件会标识触发它的规则。

### 磁开关 {#magnet-switch}

设备配有磁开关，可用于命令输入或作为磁场传感器。如果未使用，可使用 [mag svc](./hardware/tg-lr-setup-guide/#mag-svc) 命令完全禁用命令输入，或启用 [PIN](./hardware/tg-lr-setup-guide/#pin) 保护。

:::note

每台设备均附带唯一的 <span id="pin"></span>PIN 码。
:::

#### 命令输入 {#command-input}

用户必须施加由 1 至 4 位数字组成的命令序列。每位数字连续输入。空闲 2.5 秒后，将执行有效的输入命令，设备通过 LED 指示结果。命令执行成功时，LED 以 3 次 0.2 秒的闪烁指示；执行失败时，LED 以 1 秒长的脉冲指示。无效命令将被忽略。

对设备施加磁场时，LED 开始以 500 ms 亮、500 ms 灭的间隔闪烁（或根据 [mag cfg](./hardware/tg-lr-setup-guide/#mag-cfg) 配置的 blink-mode）。LED 点亮时，内部计数器从 0 开始递增。移除磁场后，计数器值被锁存为用户输入数字。再次施加磁场时，开始输入序列中的下一位数字。如果施加数字后的间隔大于 2.5 秒，则对该序列进行判定。

:::note

基于时间输入代码时，请遵循以下公式：T = N - 0.5，其中 N 为 1 至 9 的输入数字，T 为施加磁场的时间（秒）。数字之间的间隔必须小于 2.5 秒，但大于 200 ms。
:::

部分命令需要进入 [PIN](./hardware/tg-lr-setup-guide/#pin) 模式，部分命令可选择由 [PIN](./hardware/tg-lr-setup-guide/#pin) 模式保护。请参阅表 [磁开关命令](./hardware/tg-lr-setup-guide/#mag-sw-cmd)。要进入 [PIN](./hardware/tg-lr-setup-guide/#pin) 模式，用户必须施加设备提供的 [PIN](./hardware/tg-lr-setup-guide/#pin) 数字序列。进入 [PIN](./hardware/tg-lr-setup-guide/#pin) 模式后，该模式将在可配置的时间后过期，设备将返回正常模式。

:::warning

也可以完全禁用磁开关命令。重新启用的唯一方法是使用
LoRaWAN 下行链路命令。如果磁传感器仅用于检测外部信号，
且不需要或不允许用户命令，则此功能可能很有用。
:::

<span id="mag-sw-cmd"></span>

**磁开关命令**

| 序号 | PIN 模式 | 命令说明 |
| --- | --- | --- |
| 2 | 可选 | 激活：启用 [RUN](./hardware/tg-lr-setup-guide/#run) 模式。 |
| 3-1 | 可选 | 触发 [current-state](./hardware/tg-lr-setup-guide/#current-state) 帧上行链路。 |
| 4-1-X | 可选 | 切换设备配置文件，其中 X 为 [配置文件编号](./hardware/tg-lr-setup-guide/#profile-number) + 1 [1..6]。 |
| 4-2-1 | 可选 | 将主频段设置为 [BAND_1GHz](./hardware/tg-lr-setup-guide/#band-1ghz)。 |
| 4-2-2 | 可选 | 将主频段设置为 [BAND_2GHz](./hardware/tg-lr-setup-guide/#band-2ghz)。 |
| 4-3-1 | 可选 | 启用辅频段。 |
| 4-3-9 | 可选 | 禁用辅频段。 |
| 6-1 | 可选 | 重启设备。 |
| 6-2-9 | 可选 | 停用设备：进入 [SHUTDOWN](./hardware/tg-lr-setup-guide/#shutdown) 模式。 |
| 9-<span id="x-y"></span>X-Y | 可选 | 按照 [支持的区域](./hardware/tg-lr-setup-guide/#supported-regions)，设置 sub GHz 频段的区域。 |
| 6-9-9 | 必需 | 设备恢复出厂设置。 |
| 3-1-5 | 必需 | 退出 PIN 模式。 |
| A-B-C-D | – | 进入 PIN 模式。A-B-C-D 为设备出厂 [PIN](./hardware/tg-lr-setup-guide/#pin) 码的数字。 |
| 5-3-1 | 可选 | 预留。 |

:::note

输入数字期间的 LED 指示可根据设备配置更改。可以使用 [mag cfg](./hardware/tg-lr-setup-guide/#mag-cfg)
更改或完全禁用 LED 指示。
:::

#### 磁传感器 {#magnet-sensor}

磁传感器始终处于工作状态（即使应用了命令）。该传感器可用于检测开关事件 [mag_sw_flag](./hardware/tg-lr-setup-guide/#mag-sw-flag) 或统计这些事件的数量 [mag_sw_cnt](./hardware/tg-lr-setup-guide/#mag-sw-cnt)。设备可以报告当前开关状态、状态变化次数以及最后时间戳（UNIX/uptime）[mag_switch_ts](./hardware/tg-lr-setup-guide/#mag-switch-ts)。此外，还可以基于这些属性创建规则。

### 命令编码 {#command-encoding}

设备命令采用二进制编码，以减小下行消息大小。提供 Python 实用工具，用于验证、编码命令并将其发布为 LoRaWAN 二进制下行消息。

从 [PyPI](https://pypi.org/project/tg-lrx2-utils/) 安装，运行 *pip install tg-lrx2-utils*。

#### 下行端口 {#downlink-ports}

| 端口 | 用途 |
| --- | --- |
| 2 | 二进制命令消息。命令处理完成后，设备会安排一条 [cfg-state](./hardware/tg-lr-setup-guide/#cfg-state) 上行消息，携带当前配置校验和。 |
| 3 | 二进制命令消息。 |

*tg-lrx2-encode* 会将除最后一条消息外的所有已编码消息放到命令端口，最后一条消息放到配置端口，以触发 [cfg-state](./hardware/tg-lr-setup-guide/#cfg-state) 响应。按文件顺序发送所有生成的消息。如果 *–max-len* 将脚本拆分为多条消息，则必须保持顺序。

示例配置：将 [current-state](./hardware/tg-lr-setup-guide/#current-state) 和 [activity](./hardware/tg-lr-setup-guide/#activity) 的帧上行设置为每 600 秒一次，并将
[mag-switch](./hardware/tg-lr-setup-guide/#mag-switch) 设置为每 43200 秒一次，作为确认消息：

```none
# lora-script.txt
frame set-cfg 1,601,0,0,current-state,activity
frame set-cfg 1,43200,1,0,mag-switch
```

可以使用 *tg-lrx2-encode* 将文本命令转换为用于下行的二进制消息：

```none
tg-lrx2-encode --script ./lora-script.txt --max-len=50 --out ./lora-pub.yml
```

:::note

*tg-lrx2-utils* 包含设备描述符，并默认使用该描述符。仅当需要覆盖描述符时才传入 *–dev-desc*，例如使用本手册提供的 [`2.0 descriptor`](pathname:///assets/tg-lrx2-2.0-desc.yml)。确保描述符与设备及固件版本匹配。
:::

*lora-pub.yml* 将包含用于下行的序列化二进制载荷。可以使用可用的 Web 工具手动调度这些载荷，也可以使用 *tg-lrx2-pub* 在 The Things Network 上调度：

```none
tg-lrx2-pub --host ./ttn-app.yml --dl-msg ./lora-pub.yml device-id
```

TTN 凭据文件示例：

```none
# ttn-app.yml
app-id: "ttn-tag-demo@ttn"
host: "eu1.cloud.thethings.industries"
port: 1883
user: "ttn-tag-demo@ttn"
password: "NNSXS.5G..."
```

:::warning

*ttn-app.yml* 包含访问密钥。请勿将其纳入源代码管理，
也不得将其发布。
:::

*tg-lrx2-encode* 也可在 CLI 上接收命令字符串。这可用于单行或少量行命令：

```none
tg-lrx2-encode --cmd $'frame send device-orientation\napp profile 1,0' --max-len=50 --out ./lora-pub.yml
tg-lrx2-pub --host ./ttn-app.yml --dl-msg ./lora-pub.yml device-id
```

### 设备命令 {#device-commands}

所有设备命令均由 *group-name* 和 *cmd-name* 组成。可选参数在方括号中给出。
对于 *tg-lrx2-encode* 脚本，参数必须用逗号分隔。*group-name* 和 *cmd-name* 也可以用逗号分隔，但空格同样可以接受。

Example:

```none
app factory-reset <key>,[<fw-def>],<delay-ms>
```

参数 &lt;key&gt; 和 &lt;delay-ms&gt; 是必需的，但 &lt;fw-def&gt; 是可选的，可以省略：

```none
app factory-reset 984651411,,2500
```

每个参数都有有效的输入范围和格式。某些参数只允许在值之间进行特定选择，或在范围之间进行选择。

大多数参数接受整数值。*%f* 表示该参数接受小数值。使用这些值会导致更大的下行有效载荷，因此如果可能，应优先使用整数值。[variable-type](./hardware/tg-lr-setup-guide/#variable-type) 表示该参数接受用户变量名或相应的整数 ID。[frame-type](./hardware/tg-lr-setup-guide/#frame-type) 表示该参数接受数据帧名或整数 ID。*tg-lrx2-encode* 会自动将这些名称转换为数字 ID。

参考内容包含高级手动命令，例如 [data sample](./hardware/tg-lr-setup-guide/#data-sample) 和
[data next-epoch](./hardware/tg-lr-setup-guide/#data-next-epoch)。详情请参阅[高级操作](./hardware/tg-lr-setup-guide/#advanced-operations)。

[frame set-cfg](./hardware/tg-lr-setup-guide/#frame-set-cfg) 在共享的 period、confirmed 和 on-join 设置之后接受多个帧 ID。如果多个帧使用相同设置，请在一个命令中列出它们，而不是重复执行该命令：

```none
frame set-cfg 32,900,0,0,current-state,dev-health
```

第一个参数中的配置文件掩码也可选择多个配置文件。仅更改列出的帧和配置文件，其他配置保持不变。

#### app set-mode

设置设备运行模式

**Syntax**

```none
app set-mode <mode>
```

| Parameter | Range | Description |
| --- | --- | --- |
| mode | 0 | [SHUTDOWN](./hardware/tg-lr-setup-guide/#shutdown) |
|  | 1 | [RUN](./hardware/tg-lr-setup-guide/#run) |

#### app profile

切换活动配置文件并可选择设为默认

**Syntax**

```none
app profile <profile-num>,<make-default>
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-num | 0..5 |  |
| make-default | 0 | no |
|  | 1 | yes |

#### app reset

系统重置

**Syntax**

```none
app reset <type>
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| type | 0 | board |
|  | 1 | app only |

#### app factory-reset

重启设备，清除已保存的配置并设置为默认值（可选）

**Syntax**

```none
app factory-reset <key>,[<fw-def>],<delay-ms>
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| key | 984651411 |  |
| fw-def | 784565141 | 不应用默认配置 |
| delay-ms | 0..65535 |  |

#### app led

配置应用 LED 信号

**Syntax**

```none
app led [<enable>]
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| enable | 0 | 否 |
|  | 1 | 是 |

#### app set-time

设置相对于设备运行时间的 UNIX 时间

**Syntax**

```none
app set-time [<unix-time-s>],<uptime-s>
```

| Parameter | Range | Description |
| --- | --- | --- |
| unix-time-s | 0..4294967295 |  |
| uptime-s | 0..4294967295 |  |

#### lora set-region

设置 sub GHz 频段的 LoRaWAN 区域

**Syntax**

```none
lora set-region <region-code>
```

| Parameter | Range | Description |
| --- | --- | --- |
| region-code | 1 | EU868 |
|  | 2 | AS923-1 |
|  | 3 | US915 |
|  | 4 | AU915 |
|  | 7 | AS923-2 |
|  | 8 | AS923-3 |
|  | 9 | IN865 |
|  | 10 | KR920 |

#### lora primary-band

选择主频段

**Syntax**

```none
lora primary-band <band>
```

| Parameter | Range | Description |
| --- | --- | --- |
| band | 1 | &lt;1GHz |
|  | 2 | 2.45GHz |

#### lora second-band

启用或禁用辅频段

**Syntax**

```none
lora second-band <mode>
```

| 参数 | 范围 | 描述 |
| --- | --- | --- |
| mode | 0 | 关闭 |
|  | 1 | 开启 |

#### lora join-cfg

配置各频段的加入占空比

**Syntax**

```none
lora join-cfg <band>,<duty>
```

| Parameter | Range | Description |
| --- | --- | --- |
| band | 1 | &lt;1GHz |
|  | 2 | 2.45GHz |
| duty | 0 | 0.1% |
|  | 1..254 |  |
|  | 255 | 1% |

#### lora link-chk

设置各频段的链路检查间隔和超时

**Syntax**

```none
lora link-chk <band>,<int-minutes>
```

| Parameter | Range | Description |
| --- | --- | --- |
| band | 1 | &lt;1GHz |
|  | 2 | 2.45GHz |
| int-minutes | 0 | off |
|  | 5..500000 |  |

#### lora adr-cfg

启用网络 ADR 或配置固定数据速率

**Syntax**

```none
lora adr-cfg <en-netw-adr>,[<fixed-data-rate>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| en-netw-adr | 0 | off |
|  | 1 | on |
| fixed-data-rate | 0..6 |  |

#### lora clk-sync

绝对时间同步

**Syntax**

```none
lora clk-sync [<int-minutes>],[<leap-sec>],<sync-now>,[<retry-s>],[<retry-cnt>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| int-minutes | 0 | off |
|  | 1..65535 |  |
| leap-sec | -128..127 |  |
| sync-now | 0 | no |
|  | 1 | yes |
| retry-s | 0..255 |  |
| retry-cnt | 0..255 |  |

#### lora cfg-class-b

配置 LoRaWAN Class B

**Syntax**

```none
lora cfg-class-b [<auto-en>],[<ping-slot-int-s>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| auto-en | 0 | off |
|  | 1 | on |
| ping-slot-int-s | 1 |  |
|  | 2 |  |
|  | 4 |  |
|  | 8 |  |
|  | 16 |  |
|  | 32 |  |
|  | 64 |  |
|  | 128 |  |

#### lora class

切换 LoRaWAN 类别

**Syntax**

```none
lora class <class>
```

| Parameter | Range | Description |
| --- | --- | --- |
| class | 0 | A |
|  | 1 | B |

#### lora join-eui

覆盖网络 JoinEUI

**Syntax**

```none
lora join-eui <cred-ch-key>,<eui-0>,<eui-1>,<eui-2>,<eui-3>,<eui-4>,<eui-5>,<eui-6>,<eui-7>
```

| Parameter | Range | Description |
| --- | --- | --- |
| cred-ch-key | 87904163 |  |
| eui-0 | 0..255 |  |
| eui-1 | 0..255 |  |
| eui-2 | 0..255 |  |
| eui-3 | 0..255 |  |
| eui-4 | 0..255 |  |
| eui-5 | 0..255 |  |
| eui-6 | 0..255 |  |
| eui-7 | 0..255 |  |

#### lora net-key

覆盖网络 AppKey

**Syntax**

```none
lora net-key <cred-ch-key>,<key-0>,<key-1>,<key-2>,<key-3>,<key-4>,<key-5>,<key-6>,<key-7>,<key-8>,<key-9>,<key-10>,<key-11>,<key-12>,<key-13>,<key-14>,<key-15>
```

| Parameter | Range | Description |
| --- | --- | --- |
| cred-ch-key | 87904163 |  |
| key-0 | 0..255 |  |
| key-1 | 0..255 |  |
| key-2 | 0..255 |  |
| key-3 | 0..255 |  |
| key-4 | 0..255 |  |
| key-5 | 0..255 |  |
| key-6 | 0..255 |  |
| key-7 | 0..255 |  |
| key-8 | 0..255 |  |
| key-9 | 0..255 |  |
| key-10 | 0..255 |  |
| key-11 | 0..255 |  |
| key-12 | 0..255 |  |
| key-13 | 0..255 |  |
| key-14 | 0..255 |  |
| key-15 | 0..255 |  |

#### lora cred

用户网络凭据管理

**Syntax**

```none
lora cred [<confirm-timeout-s>],[<action>]
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| confirm-timeout-s | 60..65535 | 如果未加入，则回退 |
| action | 0 | 清除挂起项 |
|  | 1 | 立即尝试 |
|  | 87904163 | 强制确认 |

#### frame send

调度上行帧

**Syntax**

```none
frame send <frame-id>,...
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| frame-id | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |

#### frame set-cfg

设置上行帧配置

**Syntax**

```none
frame set-cfg <profile-mask>,[],[<confirmed>],[<on-join>],<frame-id>,...
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| ul-period-s | 0 | off |
|  | 1..65535 |  |
| confirmed | 0 | no |
|  | 1 | yes |
| on-join | 0 | no |
|  | 1 | yes |
| frame-id | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |

#### frame clear-cfg

清除指定配置文件的全部帧配置（等同于“set-cfg profile-mask,0,0,0,…”）

**Syntax**

```none
frame clear-cfg <profile-mask>
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| profile-mask | 1..63 | 位域 |

#### mag cfg

设置配置

**Syntax**

```none
mag cfg [<pin-timeout>],[<pin-protect>],[<blink-mode>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| pin-timeout | 0..65535 |  |
| pin-protect | 0 | off |
|  | 1 | on |
| blink-mode | 0 | half duty |
|  | 1 | pulse |
|  | 2 | off |

#### mag svc

启用或禁用 magnet 命令接口

**Syntax**

```none
mag svc <new-state>,<key>
```

| 参数 | 范围 | 描述 |
| --- | --- | --- |
| new-state | 0 | 关闭 |
|  | 1 | 开启 |
| key | 649864801 |  |

#### 数据示例 {#data-sample}

强制传感器轮询

**Syntax**

```none
data sample
```

#### data next-epoch

手动启动下一个直方图周期

**Syntax**

```none
data next-epoch <type>
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| type | all |  |
|  | temp |  |
|  | humid |  |

#### data poll-cfg

设置数据轮询配置

**Syntax**

```none
data poll-cfg <profile-mask>,[],[<sync-period>],[<on-mag-switch>],[<on-activity-change>],[<on-impact>],[<on-free-fall>],[<on-ul-stale>],[<bat-poll-int>]
```

| 参数 | 范围 | 说明 |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| th-poll-int | 1..4294967295 | 温度和湿度 |
| sync-period | 0 | no |
|  | 1 | yes |
| on-mag-switch | 0 | no |
|  | 1 | yes |
| on-activity-change | 0 | no |
|  | 1 | yes |
| on-impact | 0 | no |
|  | 1 | yes |
| on-free-fall | 0 | no |
|  | 1 | yes |
| on-ul-stale | 0 | no |
|  | 1 | yes |
| bat-poll-int | 1..4294967295 | 电池电压 |

#### data temp-histo-cfg

设置温度直方图配置

**Syntax**

```none
data temp-histo-cfg <profile-mask>,[<epoch-interval-s>],[<epoch-interval-cnt>],[<epoch-max-bin-cnt>],[<frame-on-new-epoch>],[<lim-divider>],[<bin-limit-0>],[<bin-limit-1>],[<bin-limit-2>],[<bin-limit-3>],[<bin-limit-4>],[<bin-limit-5>],[<bin-limit-6>],[<bin-limit-7>],[<bin-limit-8>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| epoch-interval-s | 0 | off |
|  | 1..4294967295 |  |
| epoch-interval-cnt | 0 | off |
|  | 1..4294967295 |  |
| epoch-max-bin-cnt | 0 | off |
|  | 1..4294967295 |  |
| frame-on-new-epoch | 0 | no |
|  | 1 | yes |
| lim-divider | 1..4294967295 |  |
| bin-limit-0 | -128..127 | °C |
|  | %f |  |
| bin-limit-1 | -128..127 | °C |
|  | %f |  |
| bin-limit-2 | -128..127 | °C |
|  | %f |  |
| bin-limit-3 | -128..127 | °C |
|  | %f |  |
| bin-limit-4 | -128..127 | °C |
|  | %f |  |
| bin-limit-5 | -128..127 | °C |
|  | %f |  |
| bin-limit-6 | -128..127 | °C |
|  | %f |  |
| bin-limit-7 | -128..127 | °C |
|  | %f |  |
| bin-limit-8 | -128..127 | °C |
|  | %f |  |

#### data humid-histo-cfg

设置湿度直方图配置

**Syntax**

```none
data humid-histo-cfg <profile-mask>,[<epoch-interval-s>],[<epoch-interval-cnt>],[<epoch-max-bin-cnt>],[<frame-on-new-epoch>],[<lim-divider>],[<bin-limit-0>],[<bin-limit-1>],[<bin-limit-2>],[<bin-limit-3>],[<bin-limit-4>],[<bin-limit-5>],[<bin-limit-6>],[<bin-limit-7>],[<bin-limit-8>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| epoch-interval-s | 0 | off |
|  | 1..4294967295 |  |
| epoch-interval-cnt | 0 | off |
|  | 1..4294967295 |  |
| epoch-max-bin-cnt | 0 | off |
|  | 1..4294967295 |  |
| frame-on-new-epoch | 0 | no |
|  | 1 | yes |
| lim-divider | 1..4294967295 |  |
| bin-limit-0 | 0..99 | RH% |
|  | %f |  |
| bin-limit-1 | 0..99 | RH% |
|  | %f |  |
| bin-limit-2 | 0..99 | RH% |
|  | %f |  |
| bin-limit-3 | 0..99 | RH% |
|  | %f |  |
| bin-limit-4 | 0..99 | RH% |
|  | %f |  |
| bin-limit-5 | 0..99 | RH% |
|  | %f |  |
| bin-limit-6 | 0..99 | RH% |
|  | %f |  |
| bin-limit-7 | 0..99 | RH% |
|  | %f |  |
| bin-limit-8 | 0..99 | RH% |
|  | %f |  |

#### data ema-cfg

设置指数移动平均（EMA）配置

**Syntax**

```none
data ema-cfg <profile-mask>,[<temp-cnt>],[<humid-cnt>],[<bat-cnt>],[<orient-cnt>],[<send-ema-temp>],[<send-ema-humid>],[<send-ema-bat>],[<send-ema-orient>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| temp-cnt | 1..32766 | a = 2 / (temp-cnt + 1) |
| humid-cnt | 1..32766 | a = 2 / (humid-cnt + 1) |
| bat-cnt | 1..32766 | a = 2 / (bat-cnt + 1) |
| orient-cnt | 1..32766 | a = 2 / (orient-cnt + 1) |
| send-ema-temp | 0 | no |
|  | 1 | yes |
| send-ema-humid | 0 | no |
|  | 1 | yes |
| send-ema-bat | 0 | no |
|  | 1 | yes |
| send-ema-orient | 0 | no |
|  | 1 | yes |

#### data activity-cfg

设置活动监视器配置

**Syntax**

```none
data activity-cfg <profile-mask>,[<mode>],[<level1-th>],[<level2-th>],[<en-led>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| mode | 0 | off |
|  | 1 | single |
|  | 2 | dual |
| level1-th | 1..63 |  |
| level2-th | 1..63 |  |
| en-led | 0 | off |
|  | 1 | on |

#### data acc-cfg

设置加速度计配置

**Syntax**

```none
data acc-cfg <profile-mask>,[<full-scale>],[<en-impact-x>],[<en-impact-y>],[<en-impact-z>],[<impact-th>],[<impact-dur>],[<en-ff>],[<ff-th>],[<ff-dur>],[<data-rate>],[<filter>],[<lp-mode>],[<low-noise>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| full-scale | 0 | 2G |
|  | 1 | 4G |
|  | 2 | 8G |
|  | 3 | 16G |
| en-impact-x | 0 | off |
|  | 1 | on |
| en-impact-y | 0 | off |
|  | 1 | on |
| en-impact-z | 0 | off |
|  | 1 | on |
| impact-th | 1..63 | impact-th * full-scale / 64 |
| impact-dur | 0..3 |  |
| en-ff | 0 | off |
|  | 1 | on |
| ff-th | 0..7 |  |
| ff-dur | 0..63 |  |
| data-rate | 2 | Hz |
|  | 13 |  |
|  | 25 |  |
|  | 50 |  |
|  | 100 |  |
|  | 200 |  |
| filter | 2 | cutoff = data-rate/filter |
|  | 4 |  |
|  | 10 |  |
|  | 20 |  |
| lp-mode | 0..3 |  |
| low-noise | 0 | no |
|  | 1 | yes |

#### data orient-cfg

设置方向感应配置

**Syntax**

```none
data orient-cfg <profile-mask>,[<enable>],[<max-1G-offset>],[<poll-interval-s>],[<ref-1-x>],[<ref-1-y>],[<ref-1-z>],[<ref-2-x>],[<ref-2-y>],[<ref-2-z>],[<ref-3-x>],[<ref-3-y>],[<ref-3-z>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| enable | 0 | off |
|  | 1 | on |
| max-1G-offset | 1..20 |  |
| poll-interval-s | 1..4294967295 |  |
| ref-1-x | -32768..32767 |  |
| ref-1-y | -32768..32767 |  |
| ref-1-z | -32768..32767 |  |
| ref-2-x | -32768..32767 |  |
| ref-2-y | -32768..32767 |  |
| ref-2-z | -32768..32767 |  |
| ref-3-x | -32768..32767 |  |
| ref-3-y | -32768..32767 |  |
| ref-3-z | -32768..32767 |  |

#### data event-cfg

设置事件存储配置

**Syntax**

```none
data event-cfg <profile-mask>,[<max-count>],[<send-th>],[<discard>],[<send-all>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| max-count | 0 | disabled |
|  | 1..100 |  |
| send-th | 0..65535 | if count &gt;= send-th: send(device-events); 0 sends on every event |
| discard | 0 | oldest (if no free space) |
|  | 1 | newest |
| send-all | 0 | off (send remaining events after device-events frame) |
|  | 1 | on |

#### data erase-events

如果提供了 &lt;num-oldest&gt;，则擦除 &lt;num-oldest&gt; 个事件，否则擦除全部事件

**Syntax**

```none
data erase-events [<num-oldest>]
```

| 参数 | 范围 | 描述 |
| --- | --- | --- |
| num-oldest | 0..65535 |  |

#### data del-rule

如果提供 &lt;rule-num&gt;，则删除对应规则；否则删除全部规则

**Syntax**

```none
data del-rule [<rule-num>]
```

| 参数 | 范围 | 描述 |
| --- | --- | --- |
| rule-num | 0..31 |  |

#### data set-rule

设置数据规则 &lt;rule-num&gt;

**Syntax**

```none
data set-rule [<rule-num>],<test-expr>,[<input-expr>],[<switch-profile>],[<make-event-0>],[<make-event-1>],[<make-event-2>],[<make-event-3>],[<send-frame-0>],[<send-frame-1>],[<send-frame-2>],[<send-frame-3>],[<clr-timer-mask>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| rule-num | 0..31 |  |
| test-expr | test expression |  |
| input-expr | input expression |  |
| switch-profile | 0..5 |  |
| make-event-0 | [variable-type](./hardware/tg-lr-setup-guide/#variable-type) |  |
| make-event-1 | [variable-type](./hardware/tg-lr-setup-guide/#variable-type) |  |
| make-event-2 | [variable-type](./hardware/tg-lr-setup-guide/#variable-type) |  |
| make-event-3 | [variable-type](./hardware/tg-lr-setup-guide/#variable-type) |  |
| send-frame-0 | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |
| send-frame-1 | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |
| send-frame-2 | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |
| send-frame-3 | [frame-type](./hardware/tg-lr-setup-guide/#frame-type) |  |
| clr-timer-mask | 0..15 | bit0=timer_1 bit1=timer_2 bit2=timer_3 bit3=timer_4 |

#### data timer

设置用户计时器值

**Syntax**

```none
data timer [<timer_1>],[<timer_2>],[<timer_3>],[<timer_4>]
```

| Parameter | Range | Description |
| --- | --- | --- |
| timer_1 | 0..4294967295 | [timer_1](./hardware/tg-lr-setup-guide/#timer-1) |
| timer_2 | 0..4294967295 | [timer_2](./hardware/tg-lr-setup-guide/#timer-2) |
| timer_3 | 0..4294967295 | [timer_3](./hardware/tg-lr-setup-guide/#timer-3) |
| timer_4 | 0..4294967295 | [timer_4](./hardware/tg-lr-setup-guide/#timer-4) |

#### data activity-cal

运行活动监视器校准并将结果应用到配置文件

**Syntax**

```none
data activity-cal <profile-mask>,<cal-level>,<cal-led>
```

| Parameter | Range | Description |
| --- | --- | --- |
| profile-mask | 1..63 | bitfield |
| cal-level | 1 | level-one |
|  | 2 | level-two |
| cal-led | 0 | no |
|  | 1 | yes |

### 数据帧 {#data-frames}

帧按照 [上行链路消息](./hardware/tg-lr-setup-guide/#uplink-messages) 中所述打包到 LoRaWAN 上行链路中。
配置导出帧 25-30 在 [高级操作](./hardware/tg-lr-setup-guide/#advanced-operations) 中说明。

<span id="frame-type"></span>

| ID | Size [B] | Name | Data Fields |
| --- | --- | --- | --- |
| 1 | 5 | <span id="current-state"></span>current-state | [temperature](./hardware/tg-lr-setup-guide/#temperature), [humidity](./hardware/tg-lr-setup-guide/#humidity), [mag_sw_cnt_u8](./hardware/tg-lr-setup-guide/#mag-sw-cnt-u8), [major_axis_orientation](./hardware/tg-lr-setup-guide/#major-axis-orientation), [activity_state](./hardware/tg-lr-setup-guide/#activity-state), [free_fall_evnt](./hardware/tg-lr-setup-guide/#free-fall-evnt), [impact_evnt](./hardware/tg-lr-setup-guide/#impact-evnt), [pending_evnt](./hardware/tg-lr-setup-guide/#pending-evnt) |
| 2 | variable | <span id="device-events"></span>device-events | [event-list](./hardware/tg-lr-setup-guide/#event-list) |
| 3 | 11 | <span id="temp-histogram"></span>temp-histogram | [temp_histo_epoch](./hardware/tg-lr-setup-guide/#temp-histo-epoch), [temp_histo_bin[10]](./hardware/tg-lr-setup-guide/#temp-histo-bin-10) |
| 4 | 11 | <span id="humid-histogram"></span>humid-histogram | [humid_histo_epoch](./hardware/tg-lr-setup-guide/#humid-histo-epoch), [humid_histo_bin[10]](./hardware/tg-lr-setup-guide/#humid-histo-bin-10) |
| 5 | 3 | <span id="device-orientation"></span>device-orientation | [orientation_x](./hardware/tg-lr-setup-guide/#orientation-x), [orientation_y](./hardware/tg-lr-setup-guide/#orientation-y), [orientation_z](./hardware/tg-lr-setup-guide/#orientation-z) |
| 6 | 9 | <span id="full-activity"></span>full-activity | [activity_state](./hardware/tg-lr-setup-guide/#activity-state), [activity_s](./hardware/tg-lr-setup-guide/#activity-s), [high_activity_s](./hardware/tg-lr-setup-guide/#high-activity-s) |
| 7 | 8 | <span id="motion-events"></span>motion-events | [impact_cnt](./hardware/tg-lr-setup-guide/#impact-cnt), [free_fall_cnt](./hardware/tg-lr-setup-guide/#free-fall-cnt) |
| 8 | 8 | <span id="mag-switch"></span>mag-switch | [mag_sw_cnt](./hardware/tg-lr-setup-guide/#mag-sw-cnt), [mag_switch_ts](./hardware/tg-lr-setup-guide/#mag-switch-ts) |
| 9 | 8 | <span id="impact-count"></span>impact-count | [impact_cnt_u16](./hardware/tg-lr-setup-guide/#impact-cnt-u16), [impact_cnt_x_u16](./hardware/tg-lr-setup-guide/#impact-cnt-x-u16), [impact_cnt_y_u16](./hardware/tg-lr-setup-guide/#impact-cnt-y-u16), [impact_cnt_z_u16](./hardware/tg-lr-setup-guide/#impact-cnt-z-u16) |
| 10 | 2 | <span id="last-temp"></span>last-temp | [temperature](./hardware/tg-lr-setup-guide/#temperature) |
| 11 | 2 | <span id="ema-temp"></span>ema-temp | [temperature_ema](./hardware/tg-lr-setup-guide/#temperature-ema) |
| 12 | 1 | <span id="last-humid"></span>last-humid | [humidity](./hardware/tg-lr-setup-guide/#humidity) |
| 13 | 1 | <span id="ema-humid"></span>ema-humid | [humidity_ema](./hardware/tg-lr-setup-guide/#humidity-ema) |
| 14 | 5 | <span id="activity"></span>activity | [activity_state](./hardware/tg-lr-setup-guide/#activity-state), [total_activity_s](./hardware/tg-lr-setup-guide/#total-activity-s) |
| 20 | 8 | <span id="dev-time"></span>dev-time | [uptime_s](./hardware/tg-lr-setup-guide/#uptime-s), [unix_time](./hardware/tg-lr-setup-guide/#unix-time) |
| 21 | 2 | <span id="dev-health"></span>dev-health | [battery_mv](./hardware/tg-lr-setup-guide/#battery-mv) |
| 22 | 11 | <span id="version"></span>version | [version_pid](./hardware/tg-lr-setup-guide/#version-pid), [version_maj](./hardware/tg-lr-setup-guide/#version-maj), [version_min](./hardware/tg-lr-setup-guide/#version-min), [version_rev](./hardware/tg-lr-setup-guide/#version-rev), [version_hash[6]](./hardware/tg-lr-setup-guide/#version-hash-6) |
| 23 | 11 | <span id="serial-number"></span>serial-number | [serial_number[11]](./hardware/tg-lr-setup-guide/#serial-number-11) |
| 24 | 10 | <span id="cfg-state"></span>cfg-state | [cfg_app_crc](./hardware/tg-lr-setup-guide/#cfg-app-crc), [cfg_net_crc](./hardware/tg-lr-setup-guide/#cfg-net-crc), [cfg_frames_crc](./hardware/tg-lr-setup-guide/#cfg-frames-crc), [cfg_data_crc](./hardware/tg-lr-setup-guide/#cfg-data-crc), [cfg_rules_crc](./hardware/tg-lr-setup-guide/#cfg-rules-crc) |
| 25 | variable | <span id="full-cfg"></span>full-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |
| 26 | variable | <span id="app-cfg"></span>app-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |
| 27 | variable | <span id="net-cfg"></span>net-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |
| 28 | variable | <span id="frame-cfg"></span>frame-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |
| 29 | variable | <span id="data-cfg"></span>data-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |
| 30 | variable | <span id="rules-cfg"></span>rules-cfg | [content-offset](./hardware/tg-lr-setup-guide/#content-offset), [content-final](./hardware/tg-lr-setup-guide/#content-final), [content-len](./hardware/tg-lr-setup-guide/#content-len), [content-binary-blob](./hardware/tg-lr-setup-guide/#content-binary-blob) |

### 用户变量 {#user-variables}

<span id="variable-type"></span>

| ID | 大小 [B] | 编码 | 名称 | 描述 |
| --- | --- | --- | --- | --- |
| 0 | 1 | u8 | <span id="profile"></span>profile | 当前数据配置文件（0..5） |
| 1 | 4 | u32 | <span id="profile-etm"></span>profile_etm | 自上次切换配置文件以来经过的时间 [s] |
| 2 | 4 | u32 | <span id="daytime-tm"></span>daytime_tm | 自午夜 00:00 GMT 起经过的秒数，未知时为 0 |
| 3 | 4 | u32 | <span id="unix-time"></span>unix_time | 当前 UNIX 时间，未知时为设备运行时间 |
| 4 | 4 | u32 | <span id="net-frame-etm"></span>net_frame_etm | 自上次网络上行以来经过的时间 |
| 5 | 1 | bool | <span id="net-joined-flag"></span>net_joined_flag | 网络加入状态 |
| 6 | 1 | u8 | <span id="net-class"></span>net_class | 当前选择的 LoRaWAN [class](./hardware/tg-lr-setup-guide/#lora-class) |
| 7 | 1 | u8 | <span id="net-region"></span>net_region | 当前使用的 LoRaWAN [地区代码](./hardware/tg-lr-setup-guide/#lora-set-region) |
| 8 | 2 | f8.8 | <span id="temperature"></span>temperature | 上次测量的温度 |
| 9 | 2 | f8.8 | <span id="temperature-ema"></span>temperature_ema | 测量温度的 EMA |
| 10 | 1 | u8 | <span id="humidity"></span>humidity | 上次测量的湿度 |
| 11 | 1 | u8 | <span id="humidity-ema"></span>humidity_ema | 测量湿度的 EMA |
| 12 | 4 | u32 | <span id="mag-sw-cnt"></span>mag_sw_cnt | 磁开关状态变化计数器 |
| 13 | 4 | u32 | <span id="mag-sw-etm"></span>mag_sw_etm | 自上次磁开关变化以来经过的时间 [s] |
| 14 | 1 | bool | <span id="mag-sw-flag"></span>mag_sw_flag | 磁开关的当前状态 |
| 15 | 1 | activity | <span id="activity-state"></span>activity_state | 设备当前活动状态 |
| 16 | 4 | u32 | <span id="activity-s"></span>activity_s | 低活动（级别 1）状态计数器 [s] |
| 17 | 4 | u32 | <span id="high-activity-s"></span>high_activity_s | 高活动（级别 2）状态计数器 [s] |
| 18 | 1 | orient | <span id="major-axis-orientation"></span>major_axis_orientation | 设备粗略朝向 |
| 19 | 4 | u32 | <span id="impact-cnt-x"></span>impact_cnt_x | X 轴冲击事件计数器 |
| 20 | 4 | u32 | <span id="impact-cnt-y"></span>impact_cnt_y | Y 轴冲击事件计数器 |
| 21 | 4 | u32 | <span id="impact-cnt-z"></span>impact_cnt_z | Z 轴冲击事件计数器 |
| 22 | 4 | u32 | <span id="impact-cnt"></span>impact_cnt | 冲击事件计数器 |
| 23 | 1 | bool | <span id="impact-evnt"></span>impact_evnt | 冲击事件标志，由 [current-state](./hardware/tg-lr-setup-guide/#current-state)、[motion-events](./hardware/tg-lr-setup-guide/#motion-events)、[impact-count](./hardware/tg-lr-setup-guide/#impact-count) 帧清除 |
| 24 | 4 | u32 | <span id="impact-etm"></span>impact_etm | 自上次冲击事件以来经过的时间 [s] |
| 25 | 4 | u32 | <span id="free-fall-cnt"></span>free_fall_cnt | 自由落体事件计数器 |
| 26 | 1 | bool | <span id="free-fall-evnt"></span>free_fall_evnt | 自由落体事件标志，由 [current-state](./hardware/tg-lr-setup-guide/#current-state)、[motion-events](./hardware/tg-lr-setup-guide/#motion-events) 帧清除 |
| 27 | 4 | u32 | <span id="free-fall-etm"></span>free_fall_etm | 自上次自由落体事件以来经过的时间 [s] |
| 28 | 1 | u8 | <span id="angle-1"></span>angle_1 | 当前朝向与用户 ref-1 向量之间的夹角，请参阅 [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) |
| 29 | 1 | u8 | <span id="angle-2"></span>angle_2 | 当前朝向与用户 ref-2 向量之间的夹角，请参阅 [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) |
| 30 | 1 | u8 | <span id="angle-3"></span>angle_3 | 当前朝向与用户 ref-3 向量之间的夹角，请参阅 [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) |
| 31 | 1 | u8 | <span id="angle-ema"></span>angle_ema | 当前朝向与设备朝向 EMA 之间的夹角 |
| 32 | 2 | u16 | <span id="battery-mv"></span>battery_mv | 上次测量的电池电压 [mV] |
| 33 | 2 | u16 | <span id="battery-mv-ema"></span>battery_mv_ema | 电池电压的 EMA [mV] |
| 34 | 2 | u16 | <span id="meta-rule-id"></span>meta_rule_id | 特殊事件操作值：以事件代码 100 + 规则 ID 的形式发出规则编号 |
| 35 | 4 | u32 | <span id="timer-1"></span>timer_1 | 用户定时器经过的时间 [s]，由规则操作或数据定时器重置 |
| 36 | 4 | u32 | <span id="timer-2"></span>timer_2 | 用户定时器经过的时间 [s]，由规则操作或数据定时器重置 |
| 37 | 4 | u32 | <span id="timer-3"></span>timer_3 | 用户定时器经过的时间 [s]，由规则操作或数据定时器重置 |
| 38 | 4 | u32 | <span id="timer-4"></span>timer_4 | 用户定时器经过的时间 [s]，由规则操作或数据定时器重置 |
| 39 | 4 | u32 | <span id="activity-state-etm"></span>activity_state_etm | 自 [activity_state](./hardware/tg-lr-setup-guide/#activity-state) 状态变化以来经过的时间 [s] |

### 帧数据字段 {#frame-data-fields}

| 大小 [B] | 编码 | 名称 | 描述 |
| --- | --- | --- | --- |
| 1 | u8 | <span id="mag-sw-cnt-u8"></span>mag_sw_cnt_u8 | 内部磁开关计数器 [mag_sw_cnt](./hardware/tg-lr-setup-guide/#mag-sw-cnt) 的 LSB |
| 1/8 | bool | <span id="pending-evnt"></span>pending_evnt | 指示设备已存储事件 |
| 0 |  | <span id="event-list"></span>event-list | 可变长度列表：事件时间戳、代码和可选值 |
| 1 | u8 | <span id="temp-histo-epoch"></span>temp_histo_epoch | 温度直方图周期编号 |
| 10 | u8[10] | <span id="temp-histo-bin-10"></span>temp_histo_bin[10] | 温度直方图分箱计数器值 |
| 1 | u8 | <span id="humid-histo-epoch"></span>humid_histo_epoch | 湿度直方图周期编号 |
| 10 | u8[10] | <span id="humid-histo-bin-10"></span>humid_histo_bin[10] | 湿度直方图分箱计数器值 |
| 1 | i8 | <span id="orientation-x"></span>orientation_x | 设备朝向法向量的 X 轴分量 |
| 1 | i8 | <span id="orientation-y"></span>orientation_y | 设备朝向法向量的 Y 轴分量 |
| 1 | i8 | <span id="orientation-z"></span>orientation_z | 设备朝向法向量的 Z 轴分量 |
| 4 | u32 | <span id="mag-switch-ts"></span>mag_switch_ts | 上次磁开关状态变化的时间戳 |
| 2 | u16 | <span id="impact-cnt-u16"></span>impact_cnt_u16 | 冲击事件计数器 |
| 2 | u16 | <span id="impact-cnt-x-u16"></span>impact_cnt_x_u16 | X 轴冲击事件计数器 |
| 2 | u16 | <span id="impact-cnt-y-u16"></span>impact_cnt_y_u16 | Y 轴冲击事件计数器 |
| 2 | u16 | <span id="impact-cnt-z-u16"></span>impact_cnt_z_u16 | Z 轴冲击事件计数器 |
| 4 | u32 | <span id="total-activity-s"></span>total_activity_s | 活动状态总时间（级别 1 + 级别 2） |
| 4 | u32 | <span id="uptime-s"></span>uptime_s | 设备 FW 运行时间 |
| 2 | u16 | <span id="version-pid"></span>version_pid | TG-LR82:0x0000, TG-LR92:0x0001 |
| 1 | u8 | <span id="version-maj"></span>version_maj | FW 主版本号 |
| 1 | u8 | <span id="version-min"></span>version_min | FW 次版本号 |
| 1 | u8 | <span id="version-rev"></span>version_rev | FW 补丁号 |
| 6 | u8[6] | <span id="version-hash-6"></span>version_hash[6] | FW 版本哈希 |
| 11 | u8[11] | <span id="serial-number-11"></span>serial_number[11] | 设备序列号的最后 11 个字符 |
| 2 | u16 | <span id="cfg-app-crc"></span>cfg_app_crc | app & mag 配置组的 16 位校验和 |
| 2 | u16 | <span id="cfg-net-crc"></span>cfg_net_crc | net 配置组的 16 位校验和 |
| 2 | u16 | <span id="cfg-frames-crc"></span>cfg_frames_crc | 帧配置组的 16 位校验和 |
| 2 | u16 | <span id="cfg-data-crc"></span>cfg_data_crc | 数据配置组的 16 位校验和 |
| 2 | u16 | <span id="cfg-rules-crc"></span>cfg_rules_crc | 数据规则配置的 16 位校验和 |
| 1/8 | bool | <span id="content-final"></span>content-final | 指示内容最后一块的标志 |
| 15/8 | u15 | <span id="content-offset"></span>content-offset | 内容数据的字节偏移 |
| 1 | u8 | <span id="content-len"></span>content-len | 内容长度 |
| 0 |  | <span id="content-binary-blob"></span>content-binary-blob | 内容块的二进制数据 |

### Example Configurations

The examples below are downlink configuration scripts and assume the device is
joined. Most examples use profile 5, which is empty by default, so existing
profile settings remain unchanged. The day/night example also uses the factory
default profile 0 and leaves profile 0 unchanged.

#### Temperature and Humidity Reporting

Configure profile 5 to report temperature and humidity every 15 minutes and
battery voltage every 6 hours:

```none
data poll-cfg 32,900,0,0,0,0,0,0,21600
frame set-cfg 32,900,0,0,current-state
frame set-cfg 32,21600,0,0,dev-health
app profile 5,1
```

The [current-state](./hardware/tg-lr-setup-guide/#current-state) frame carries temperature, humidity, and the remaining
device state fields. Battery voltage is sent in the [dev-health](./hardware/tg-lr-setup-guide/#dev-health) frame. Profile
5 is empty by default, so orientation and activity monitoring are not needed.

<span id="door-window-switch"></span>

#### Door/Window Switch

Use profile 5. The device sends [current-state](./hardware/tg-lr-setup-guide/#current-state) every 6 hours and reports
immediately when the magnet switch changes state:

```none
mag cfg 600,1,1
frame set-cfg 32,21600,0,0,current-state
data del-rule
data set-rule 0,mag_sw_etm < 2,,,,,,,current-state,mag-switch
app profile 5,1
```

*mag cfg 600,1,1* enables PIN protection for normal magnet commands with a
600-second PIN-mode timeout and selects pulse LED blink mode. Magnet switch
events continue to work normally; the PIN is supplied with the device.

The rule uses the elapsed time since the last magnet switch change, so either
opening or closing triggers [current-state](./hardware/tg-lr-setup-guide/#current-state) and [mag-switch](./hardware/tg-lr-setup-guide/#mag-switch). The latter
contains the full counter and last-change timestamp. Bit 0 of [mag_sw_cnt_u8](./hardware/tg-lr-setup-guide/#mag-sw-cnt-u8)
is the current switch state.

#### Threshold Alarm With Cooldown

Use profile 5. Rule 0 is a five-minute cooldown gate. Rule 1 sends an alarm and
resets the gate when temperature exceeds 30 C. The event contains both the
temperature value and the rule ID:

```none
data poll-cfg 32,30
data event-cfg 32,20,0,0,1
data timer 300
data del-rule
data set-rule 0,timer_1 >= 300
data set-rule 1,temperature > 30,&0,,temperature,meta_rule_id,,,current-state,,,,1
app profile 5,1
```

The timer is preset so the first alarm can trigger immediately. After each
alarm, [timer_1](./hardware/tg-lr-setup-guide/#timer-1) is reset and the gate closes for five minutes. The expected uplink
is [current-state](./hardware/tg-lr-setup-guide/#current-state) plus a [device-events](./hardware/tg-lr-setup-guide/#device-events) frame containing the temperature and
*data_rule* 1.

#### Impact and Free Fall Profile Switch

Use profile 5 and configure impact and free-fall detection for it. The
*app profile 5,1* command at the end activates profile 5 and makes it the
default:

```none
data acc-cfg 32,0,1,1,1,8,0,1,7,0,13,2,0,1
data del-rule
data set-rule 0,impact_etm < 20,,,meta_rule_id,,,,impact-count
data set-rule 1,free_fall_etm < 15,,,meta_rule_id,,,,motion-events
app profile 5,1
```

The expected uplink is [impact-count](./hardware/tg-lr-setup-guide/#impact-count) or [motion-events](./hardware/tg-lr-setup-guide/#motion-events) plus a
[device-events](./hardware/tg-lr-setup-guide/#device-events) frame that identifies rule 0 or 1.

:::warning

Impact and free-fall detection cannot be used while [Activity
Monitor](./hardware/tg-lr-setup-guide/#activity-monitor) is enabled.

:::

#### Orientation Change Event

Use the last profile, profile 5, and orientation EMA; no reference vectors are
needed. A change of at least 20 degrees relative to the orientation EMA
generates an event:

```none
data orient-cfg 32,1,2,3
data ema-cfg 32,6,6,6,20
data del-rule
data set-rule 0,angle_ema >= 20,,,angle_ema,meta_rule_id,,,device-orientation
app profile 5,1
```

The expected uplink is [device-orientation](./hardware/tg-lr-setup-guide/#device-orientation) plus a [device-events](./hardware/tg-lr-setup-guide/#device-events) frame with
the measured [angle_ema](./hardware/tg-lr-setup-guide/#angle-ema) and *data_rule* 1. *orient-cnt* 20 sets the EMA time
constant to approximately 30 seconds at the 3-second orientation polling
interval. The example makes profile 5 the default.

#### Magnet-Only Setup

Use case: prepare a TG-LR device for a door/window installation without any
downlinks. The device starts in [SHUTDOWN](./hardware/tg-lr-setup-guide/#shutdown), so the settings are applied first
and the device is activated last.

<span id="id52"></span>

**Magnet-only setup for profile 2**

| Step | Sequence | Action |
| --- | --- | --- |
| 1 | `4-3-9` | Disable the secondary band (2.4 GHz). The device will use the 1 GHz band only. |
| 2 | `4-1-3` | Switch to profile 2 (Magnet Switch) and make it the default. |
| 3 | `2` | Activate the device and start it in [RUN](./hardware/tg-lr-setup-guide/#run) mode. The device restarts and joins the network. |

After the device joins, it uses profile 2 by default and sends
[current-state](./hardware/tg-lr-setup-guide/#current-state), [mag-switch](./hardware/tg-lr-setup-guide/#mag-switch), and [device-events](./hardware/tg-lr-setup-guide/#device-events) every 60 minutes. A
[mag_sw_cnt](./hardware/tg-lr-setup-guide/#mag-sw-cnt) event is generated when the magnet has been removed for at least
20 seconds. The secondary band remains disabled and profile 2 remains the
default after reboot.

#### Confirmed Event Journal

Use profile 5 to store temperature, humidity, and battery voltage as events. The
event frame is sent as a confirmed message in batches:

```none
data poll-cfg 32,60,0,0,0,0,0,1,120
data event-cfg 32,100,101,0,1
data del-rule
data set-rule 0,timer_1 >= 60,,,temperature,humidity,,,,,,,1
data set-rule 1,timer_2 >= 120,,,battery_mv,,,,,,,,2
data timer 0,0
frame set-cfg 32,360,1,1,device-events
app profile 5,1
```

Temperature and humidity are sampled and stored every 60 seconds. Battery
voltage is sampled and stored every 120 seconds. The first rule uses [timer_1](./hardware/tg-lr-setup-guide/#timer-1)
and resets it; the second rule uses [timer_2](./hardware/tg-lr-setup-guide/#timer-2) and resets it. *data timer 0,0*
clears both timers, so the first temperature/humidity event is generated after
60 seconds and the first battery event after 120 seconds.

[data event-cfg](./hardware/tg-lr-setup-guide/#data-event-cfg) stores up to 100 events. The send threshold is set to 101,
which is above the maximum stored event count, so automatic event flushing is
effectively disabled. Events are sent when the [device-events](./hardware/tg-lr-setup-guide/#device-events) frame is
scheduled by [frame set-cfg](./hardware/tg-lr-setup-guide/#frame-set-cfg) every six minutes or on network join. *send-all*
drains the remaining events after a frame. The [device-events](./hardware/tg-lr-setup-guide/#device-events) frame is
confirmed, so pending events are sent after a normal leave/rejoin recovery.
Event timestamps become absolute after the default time synchronization
completes.

:::note

Event storage is a finite buffer, not a permanent archive. A long
outage can fill the 100-record buffer and discard the oldest events.

:::

<span id="day-night-profiles"></span>

#### Day/Night Profiles

Use the factory default profile 0 for daytime telemetry and profile 5 for
sparse nighttime telemetry:

```none
frame set-cfg 32,3600,0,0,current-state,dev-health
data del-rule
data set-rule 0,daytime_tm >= 28800,,0
data set-rule 1,daytime_tm >= 64800,,5
data set-rule 2,daytime_tm < 28800,,5
```

Profile 0 is not reconfigured and keeps its factory polling and frame settings.
Profile 5 sends [current-state](./hardware/tg-lr-setup-guide/#current-state) and [dev-health](./hardware/tg-lr-setup-guide/#dev-health) every hour. Profile selection
is what changes the daytime and nighttime uplink rate.

The third rule handles the midnight boundary. At 00:00, rules 0 and 1 become
false and rule 2 becomes true, so profile 5 is selected even when this
configuration is applied at midnight. At 08:00, rule 0 switches back to profile
0; at 18:00, rule 1 selects profile 5 again.

*data del-rule* removes all user and factory rules, which is required so the
existing profile rules do not override this schedule. Profile 0 frame
configuration remains at its factory defaults. Profile 5 is not made the
default; profile switching is performed only by these rules. [daytime_tm](./hardware/tg-lr-setup-guide/#daytime-tm) is
seconds since midnight GMT, and this example does not distinguish weekdays.
Time synchronization is already enabled in the default configuration.

#### Vehicle Activity Tracking

Use profile 5 to report movement start and stop events for a car or other
vehicle, together with the accumulated activity time. The [activity](./hardware/tg-lr-setup-guide/#activity) and
[device-events](./hardware/tg-lr-setup-guide/#device-events) frames are confirmed; [dev-health](./hardware/tg-lr-setup-guide/#dev-health) is a periodic unconfirmed
uplink.

```none
data del-rule
data activity-cfg 32,1,4,63,1
frame set-cfg 32,0,1,0,activity,device-events
frame set-cfg 32,3600,0,0,dev-health
data set-rule 0,timer_1 >= 60
data set-rule 1,activity_state_etm >= 60
data set-rule 2,activity_state == 0,,,,,,,,,,,1
data set-rule 3,activity_state == 0, &1,,activity_state,,,,activity
data set-rule 4,activity_state != 0, &0,,activity_state,,,,activity
data timer 500
app profile 5,1
```

The final *1* in *data activity-cfg* enables the activity indication LED. After
testing is complete, disable the LED with:

```none
data activity-cfg 32,,,,0
```

Rule 2 resets [timer_1](./hardware/tg-lr-setup-guide/#timer-1) when the activity state becomes idle. Rule 0 then
requires [timer_1](./hardware/tg-lr-setup-guide/#timer-1) to be at least 60 seconds, so rule 4 generates a start event
only when movement resumes after at least 60 seconds of idle. Rule 1 requires the
idle state to have lasted 60 seconds, after which rule 3 generates the stop
event. This suppresses start/stop flapping for short state changes.

*data timer 500* presets [timer_1](./hardware/tg-lr-setup-guide/#timer-1) so a tag that starts in motion can generate
an initial start event immediately. If it starts idle, rule 2 clears the timer
and the first stop event is generated after 60 seconds of idle.

Both transitions schedule the [activity](./hardware/tg-lr-setup-guide/#activity) frame, which contains the accumulated
[total_activity_s](./hardware/tg-lr-setup-guide/#total-activity-s). The event carries [activity_state](./hardware/tg-lr-setup-guide/#activity-state), which identifies
whether the transition is a start or a stop. [dev-health](./hardware/tg-lr-setup-guide/#dev-health) reports battery
voltage every hour.

### Known Issues

Issue IDs are internal support references. The description and workaround are
the user-facing contract.

| ID | FW | Description |
| --- | --- | --- |
| [LORA-275](./hardware/tg-lr-setup-guide/#lora-275) | 2.0.0 | No timeout changing credentials with secondary band disabled. |
| [LORA-276](./hardware/tg-lr-setup-guide/#lora-276) | 2.0.0 | Incorrect credential change command timeout. |
| [LORA-279](./hardware/tg-lr-setup-guide/#lora-279) | 2.0.0 | Activity calibration with orientation enabled causes fault. |
| [LORA-281](./hardware/tg-lr-setup-guide/#lora-281) | 2.0.0 - 2.0.1 | New ADR configuration is not applied until device rejoins or restarts. |
| [LORA-282](./hardware/tg-lr-setup-guide/#lora-282) | 2.0.0 - 2.0.1 | Only DR0 works as a configured fixed data rate. |

#### LORA-275

**Description:** If credential changes are initiated with secondary band disabled - device will not timeout join.
Device will be stuck attempting join until either it succeeds or is restarted.

**Workaround:** If new credentials are invalid restart device physically with [magnet switch command](./hardware/tg-lr-setup-guide/#mag-sw-cmd).

#### LORA-276

**Description:** When [lora cred](./hardware/tg-lr-setup-guide/#lora-cred) is executed device will timeout join procedure on next join attempt based on total
uptime instead of command execution time. If uptime is longer than *confirm-timeout-s* parameter device will timeout
exactly after single failed join attempt.

**Workaround:** Issue device reset command [app reset](./hardware/tg-lr-setup-guide/#app-reset) before attempting to change credentials. Or manually retry credential
change multiple times.

#### LORA-279

**Description:** If activity calibration is performed while orientation detection is enabled device may fault and restart.

**Workaround:** Disable orientation detection with [data orient-cfg](./hardware/tg-lr-setup-guide/#data-orient-cfg) before performing activity calibration and re-enable after.

#### LORA-281

**Description:** Changing the ADR setting with [lora adr-cfg](./hardware/tg-lr-setup-guide/#lora-adr-cfg) while the device is joined may not take effect
until the device rejoins or restarts. Uplinks may continue using the previous ADR mode and data rate.

**Workaround:** Reset the device with [app reset](./hardware/tg-lr-setup-guide/#app-reset) after changing the ADR setting.

#### LORA-282

**Description:** When network ADR is disabled, only DR0 works as a configured fixed data rate. Configuring any
other fixed data rate may not take effect.

**Workaround:** Enable network ADR with [lora adr-cfg](./hardware/tg-lr-setup-guide/#lora-adr-cfg).

## Related Documents

| No | Name |
| --- | --- |
| <span id="id40"></span>1 | TS001-1.0.4 LoRaWAN® L2 1.0.4 Specification |
| <span id="id41"></span>2 | Guidelines for 64-bit Global Identifier (EUI-64) |

### Advanced Operations

The operations below are public but not required for normal end-device operation.

#### Manual Sampling

[data sample](./hardware/tg-lr-setup-guide/#data-sample) forces one temperature, humidity, battery, and orientation
sampling cycle. Forced samples update the last measured values and event flags,
but do not update EMA or histogram counters except for the first sample. Use it
for diagnostics or to refresh data before a manual read.

#### Manual Histogram Epoch

[data next-epoch](./hardware/tg-lr-setup-guide/#data-next-epoch) immediately starts a new temperature and humidity histogram
epoch. Use *data next-epoch temp* or *data next-epoch humid* to reset only one
histogram. The next histogram frame reports the new epoch number.

#### Configuration Export Frames

Frames [full-cfg](./hardware/tg-lr-setup-guide/#full-cfg), [app-cfg](./hardware/tg-lr-setup-guide/#app-cfg), [net-cfg](./hardware/tg-lr-setup-guide/#net-cfg), [frame-cfg](./hardware/tg-lr-setup-guide/#frame-cfg), [data-cfg](./hardware/tg-lr-setup-guide/#data-cfg), and
[rules-cfg](./hardware/tg-lr-setup-guide/#rules-cfg) carry fragmented configuration data. They are intended for
configuration backup and verification tooling, not for normal telemetry. The
[cfg-state](./hardware/tg-lr-setup-guide/#cfg-state) frame is the normal automatic checksum response after a
configuration downlink.

#### Optional Evaluation Stack

[`telemetry_hub.zip`](pathname:///assets/telemetry_hub.zip) contains optional
Grafana and Influx docker services for device capability evaluation. It is not
required for device operation. Follow the instructions included in the archive.

export const Anchor = ({id}) => {
  useBrokenLinks().collectAnchor(id);
  return ;
};
