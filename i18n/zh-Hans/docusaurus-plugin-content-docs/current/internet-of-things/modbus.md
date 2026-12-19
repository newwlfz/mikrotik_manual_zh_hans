---
sidebar_key: "internet-of-things/modbus"
sidebar_position: 4
title: "Modbus"
source: https://manual.mikrotik.com/docs/internet-of-things/modbus
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:16:30.229Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 简介 {#introduction}

:::warning
目前，仅 [KNOT](https://mikrotik.com/product/knot)、[KNOT LR8G kit](https://mikrotik.com/product/knot_lr8g_kit) 和 [KNOT LR9G kit](https://mikrotik.com/product/knot_lr9g_kit) 支持 Modbus 协议（具有 RS-485 端口）。
:::
IoT 架构中广泛使用的一种协议名为 Modbus。

![Diagram of a Modbus TCP client linked over TCP/IP to RS485 gateways connected to an energy meter, PLC and sensors](/img/09d4aa2b0f52e81e.webp)

可通过此链接获取有关该协议的更多信息。

支持 Modbus 的设备应连接到 RS485 端口。该设备支持两线连接（A+/B-）（2 针接线端子）。

![Device with the two-pin A+ and B- terminal block, the Reset button and the Modbus label](/img/de1335a743cac8c4.webp)

需要注意的是，不要将两个引脚接反。将 “A” 和 “B” 连接反接（极性错误）会导致通信失败。

另外需要注意 Modbus 电缆距离。如果电缆长度小于 50 米，则不应有问题。如果使用 50 米以上的电缆，应在电缆末端安装 120 欧姆终端电阻。

KNOT 支持：

- **Modbus TCP 服务器场景**，允许你使用第三方 Modbus 客户端，通过 Modbus TCP/IP 连接（TCP 端口 502）向 KNOT 的 IP 地址发送功能码命令。你可以使用任何 Modbus 客户端软件（网上有很多），也可以用 Python 轻松编写/配置。此时，KNOT 会将 Modbus TCP/IP 请求“转换/桥接”为 Modbus RTU。
- **Modbus RTU 控制器场景 **（仅从 v**7.10** 开始可用），允许你通过 Modbus/RTU 直接从 RouterOS 命令行发送功能码命令。

### Modbus TCP 数据包结构 {#modbus-tcp-packet-structure}

有关 Modbus 数据包结构的更多信息，请参阅[维基百科上的 Modbus](https://en.wikipedia.org/wiki/Modbus)。

查询数据包由 Transaction ID、Protocol、Length、Unit ID、Function Code 和 Function Parameters 字段组成，最大长度为 260 字节。

- Transaction ID - 0 到 65535 的整数，用于标识对特定查询的应答；
- Protocol - 0x0000 表示 Modbus；
- Length - 表示 Length 字段之后将跟随多少字节；
- Unit ID - 通常称为“Device address”，取值 0x00-0xff。特定系统中的每个终端设备都应具有唯一 ID；
- Function Code - 描述将调用哪个功能。每个设备都有多个寄存器，这些功能用于与寄存器交互。功能码由标准定义，但制造商也可以使用特定代码实现自己的功能；
- Function Parameters/data - 通常指定寄存器地址、数据长度，以及在使用“write”功能时要写入的数据。
默认的 Unit ID、Function Codes 和 Parameters 可在具体产品的数据表中找到。应答消息的结构与之类似，也应在产品数据表中说明。

## 配置 {#configuration}

**Sub-menu:** `/iot modbus`

将板卡连接到 Modbus 设备后，请检查“modbus”端口配置（如果所连接的 Modbus 设备期望其他值，可以更改 baud-rate）：

```ros
[admin@MikroTik] > /port print
Columns: DEVICE, NAME, CHANNELS, USED-BY, BAUD-RATE
# DEVICE  NAME    CHANNELS  USED-BY  BAUD-RATE
0         modbus         1  modbus        9600
1 1-1     modem          4                9600
```

默认情况下，名为“modbus”的端口会分配给 Modbus 服务，但该服务本身处于禁用状态。要启用“Modbus”服务，需执行如下命令：

```ros
[admin@MikroTik] > /iot modbus print       
                disabled: yes
           hardware-port: modbus
                tcp-port: 502
                 timeout: 1000ms
  disable-security-rules: yes
[admin@MikroTik] > /iot modbus set disabled=no
```

此外，若要允许 Modbus 客户端通过 TCP(502)/IP 协议与 Modbus 服务器通信，需确保设备的 IP+502 TCP 端口可访问。从 LAN 访问时应默认允许，因为没有防火墙规则限制此类访问。从外部访问时（如果“slave”设备从 WAN 侧连接），默认不允许。如何配置防火墙可参阅手册。不建议向所有人开放公网/WAN 访问；如果需要此类访问，应借助防火墙规则中的 **src-address** 参数指定允许访问的公网客户端的 source-ip 地址。否则，会将 Modbus 端口开放给所有人探测。

| 属性 | 说明 |
| --- | --- |
| **disabled** (yes \| no；默认：yes) | 启用或禁用 Modbus 功能。 |
| **hardware-port** (*list of string*；默认：modbus) | 为服务分配端口。使用默认的“modbus”端口。 |
| **tcp-port** (*integer:0..4294967295*；默认：502)  | 指定设备用于 Modbus TCP 通信的 TCP 端口。 |
| **timeout**(*integer:0..1000*；默认：1000) | 指定超时值，单位为毫秒。即发送 Modbus 请求并接收回复所允许的最长时间。如果请求与回复之间的间隔超过配置值，则返回“failure”。 |
| **disable-security-rules** (yes \| no；默认：yes) | 启用或禁用 security-rule 功能。 |
| **interframe-gap** (*integer;* 默认：0) | Modbus 为“半双工”，同一时间只打开 Tx 或 Rx 窗口。按标准，在 Tx 之后必须跟一个 3.5 个字符的静默间隔（该间隔随波特率不同而变化）。然而，并非所有 Modbus 从站设备都遵守此规则，它们可能更早或更晚开始回发 Tx。这可能导致信息位丢失和通信失败。当“从站”设备不遵守标准规则时，可使用该参数。`interframe-gap=0` 表示 `~4 ms` 的 3.5 字符间隔。 |
| **rx-switch-offset** (integer;) | 定义 Modbus 窗口（引脚方向）从 Tx 切换到 Rx 的速度。 |

通过 Modbus RTU 发送功能码命令

仅在 v**7.10.** 及更高版本中可用。此功能面向“**Modbus RTU**”场景。它允许直接从 RouterOS 发送功能码命令（支持所有功能码）。对于“Modbus TCP”场景，必须使用第三方软件发送功能码命令。

**子菜单：** `/iot modbus transceive`

| 属性 | 说明 |
| --- | --- |
| **address** （*integer:0..255*；默认值：） | 指定设备地址或单元 ID。 |
| **function** （*integer:0..255*；默认值：） | 指定功能码。例如：<ul><li> function=3 → 读取保持寄存器功能码；</li><li> function=6 → 写入单个保持寄存器功能码。 </li></ul> |
| **data** （*string，最大长度 504*；默认值：） | 输入数据字符串，通常用于指定寄存器地址和要发送的数据。例如：<br/><ul><li> data=20000001 数据字符串长度为 4 个字节。“0x2000”是发送到寄存器的命令（2 个字节长），“0x0001”（2 个字节长）是设备地址。请参阅 Modbus 设备的规格说明，了解需要发送的确切数据字符串。 </li></ul> |
| **values** （*integer:0..4294967295*；默认值：） | 发送数据的另一种方式（请参阅上文的 <strong>data</strong> 参数）。在这种情况下，指定的每个值代表数据载荷/字符串的 1 个字节。例如：<ul><li> values=32,0,0,1 </li></ul> 等同于 data=20000001 的输出。<br/>32（十进制）=0x20（十六进制），0（十进制）=0x00（十六进制），0（十进制）=0x00（十六进制），1（十进制）=0x01（十六进制）→ 0x20000001。 |

使用“transceive”功能发送功能码 3 命令的示例：

```ros
/iot modbus transceive address=1 function=3 data=20000001 
   address: 1
  function: 3
      data: 01030164
    values: 100
      time: apr/27/2023 14:05:15
    status: ok
```

从上面的输出可以看出，所连接的 Modbus 设备回复了值“100”或数据“01030164”（01→ 地址；03→ 功能码；01→ 字节数；64（十六进制转十进制=100）→ 回复）。

## 通过 Modbus TCP 发送功能码“3”命令 {#sending-function-code-commands-via-modbus-rtu}

对于功能码 3 专门（对其他任何功能码都不适用），可以使用额外的选项，如下所示：

```ros
[admin@device] > {:local output [/iot modbus read-holding-registers slave-id=0x03 num-regs=0x1 reg-addr=0x0 as-value once];:put [($output->"values")]}
2349
[admin@device] > {:local output [/iot modbus read-holding-registers slave-id=0x03 num-regs=0x5 reg-addr=0x0 as-value once];:put [($output->"values")]}
2353;3;500;75;38
```

可变化的参数有“reg-addr”（数据字符串中的地址）、“num-regs”（发往寄存器的数据字符串命令/寄存器数量）以及“slave-id”（设备地址或单元 ID）。这些参数都取决于 MODBUS 连接的设备支持哪些值。

## Modbus 安全 {#sending-function-code-3-command-via-modbus-tcp}

自 v**7.12** 起可用。

**Sub-menu:** `/iot modbus security-rules`

Modbus 安全功能允许设置特定规则，以限制或允许对 Modbus 连接设备的访问。**该功能仅适用于 Modbus TCP 通信**（规则对 Modbus RTU 通信无效）。通过该功能，可以让特定的 IP 范围/网络访问特定的功能码命令。

要启用该功能，请输入命令：

```ros
/iot modbus set disable-security-rules=no
```

启用该功能后，再添加规则本身。例如：

```ros
/iot modbus security-rules add ip-range=0.0.0.0/0 allowed-function-codes=3,6
```

上述规则将允许任意可能的 IP 地址向与 Modbus 相连的设备发送功能码为 3 和 6 的命令。其他所有内容均受限。

| Property | Description |
| --- | --- |
| **ip-range** (*Address/Netmask*; Default: ) | Specify the IP address ranges (or networks) that will be allowed to send function code commands. |
| **allowed-function-codes** (*integer:0..4294967295*; Default: ) | Specify the function codes that will be accessible only from the configured ip-range. |
