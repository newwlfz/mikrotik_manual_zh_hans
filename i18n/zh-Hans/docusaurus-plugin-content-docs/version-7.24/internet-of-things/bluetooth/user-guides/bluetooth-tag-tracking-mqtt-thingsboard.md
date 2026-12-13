---
title: "Bluetooth tag-tracking using MQTT and ThingsBoard"
description: 'This page documents Bluetooth tag-tracking using MikroTik RouterOS with MQTT and ThingsBoard, detailing how Bluetooth advertising packets are captured by KNOT devices, processed into MQTT messages, and visualized in ThingsBoard to track asset movements across multiple zones.'
tags:
  - 'bluetooth'
  - 'mqtt'
  - 'thingsboard'
source: https://manual.mikrotik.com/docs/7.24/internet-of-things/bluetooth/user-guides/bluetooth-tag-tracking-mqtt-thingsboard
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T17:00:18.755Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 中的蓝牙接口实现允许设备捕获通过 37、38 和 39 广播信道广播的蓝牙广播数据包。更多信息请参阅[此处指南](/docs/internet-of-things/bluetooth)。

蓝牙标签（例如 [TG-BT5-IN](https://mikrotik.com/product/tg_bt5_in) 和 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out)）正是这样做的。它们通过上述信道广播广播载荷。要了解载荷中存储了哪些信息，请务必查看[该链接](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-MikroTikPDUPayloadstructure)。可以使用 [MikroTik Beacon Manager](https://help.mikrotik.com/docs/display/UM/MikroTik+Beacon+Manager) 应用配置这些标签，使其按间隔和/或在检测到移动、倾斜或自由落体触发时自动广播载荷。简单来说，标签会定期向周围所有蓝牙扫描器（例如 [KNOT](https://mikrotik.com/product/knot)）“告知”（广播）自身的信息。

当标签广播载荷，且标签处于 KNOT 的蓝牙工作范围内时，KNOT 会在其“scanner”蓝牙接口部分捕获并显示该载荷。效果如下：

```ros
/iot/bluetooth/scanners/advertisements/print
Columns: DEVICE, PDU-TYPE, TIME, ADDRESS-TYPE, ADDRESS, RSSI, LENGTH, DATA
#  DEVICE  PDU-TYPE        TIME                  ADDRESS-TYPE  ADDRESS            RSSI    LENGTH  DATA                                        
0  bt1     adv-noconn-ind  2023-03-07 12:11:57  public        DC:2C:6E:0F:C0:3D  -51dBm      22  15ff4f09010079100000ffff0000cf188a6b2b000064
1  bt1     adv-noconn-ind  2023-03-07 12:11:58  public        2C:C8:1B:4B:BB:0A  -49dBm      22  15ff4f090100168dfefffffffeffa51ae1362200005e 
```

上例表明，KNOT 在其工作范围内看到两个蓝牙标签，MAC 地址分别为“DC:2C:6E:0F:C0:3D”和“2C:C8:1B:4B:BB:0A”，以及它们各自的载荷（“DATA” 字段）和信号强度（“RSSI” 字段）。

:::info
在本地测试 KNOT 能处理多少载荷时，我们取得了以下结果 → 在出厂设置下，300 个标签分散在 KNOT 周围，并使用 Bluetooth 过滤器“keep-newest”（该过滤器会用最新载荷覆盖每个唯一 MAC 地址先前收到的载荷，因此 Bluetooth 列表始终会为每个唯一标签的 MAC 地址显示 1 个载荷）；在这种情况下，全部 300 个 MAC 地址在 30-40 秒后都出现在 KNOT 的范围内。这里需要注意，全部 300 个标签同时在同一信道上广播会造成干扰（接收延迟）。当我们“清空”Bluetooth 载荷列表后，列表每秒新增 20 条记录，约 15 秒后，列表中有 250-290 个载荷。再经过约 15 秒，列表显示了全部 300 个唯一标签载荷。**KNOT 实际能处理的标签数量在很大程度上取决于环境，因此最好在现场进行测试。**
:::

借助 RouterOS 的[脚本](/docs/developer-guides/scripting)和[调度](/docs/system-information-and-utilities/scheduler)，可以让 KNOT 自动定期扫描载荷列表；如果在列表中发现特定载荷或特定标签的 MAC 地址，就可以让 KNOT 根据上面示例中打印的信息构造 MQTT 消息，并通过 [MQTT](/docs/internet-of-things/mqtt)、[电子邮件](/docs/system-information-and-utilities/e-mail)或 [HTTP](/docs/system-information-and-utilities/fetch) POST 将其发送到已配置的服务器。脚本示例将在本指南后文展示。

正如标题所示，目标是实现一套 **Bluetooth 标签跟踪方案**，思路非常简单。**当你有 2 台 KNOT**（KNOT-A 和 KNOT-B），在调度器中运行同一脚本，**并且标签在它们的 Bluetooth 工作范围之间移动时**，**服务器上的数据将表明** **是 KNOT-A 还是 KNOT-B** **发送了该标签的载荷**。这将帮助你判断标签的远近，即标签是在 KNOT-A 区域还是在 KNOT-B 区域广播载荷。

你需要一台用于存储和可视化数据的服务器。本指南将介绍一个名为 [ThingsBoard](https://thingsboard.io/) 的平台，以及如何使用 MQTT 协议与其通信。

ThingsBoard 提供云解决方案以及多种本地安装选项（适用于不同操作系统）。由于已新增 [container](/docs/containers) 功能，现在也可以在 RouterOS 中运行该平台。为此，你需要一台 RouterOS 设备：至少预留 2 GB RAM，或在最小负载下预留 1 GB RAM，支持扩展存储（例如额外的 USB 端口），并且采用 ARM64 或 AMD64 架构。可以考虑使用 [CHR](/docs/getting-started/routeros-licensing/chr) 机器，它可能比较合适。

### 设置要求 {#setup-requirements}

- 一台正在运行的 ThingsBoard 服务器。
- 2+ 台 [KNOT](https://mikrotik.com/product/knot)，可通过 ethernet、Wi-Fi 或蜂窝连接访问服务器网络（所需设备数量取决于需要覆盖的区域大小）。
- 1+ 个 Bluetooth [TG-BT5-IN](https://mikrotik.com/product/tg_bt5_in) 和/或 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out) 标签（取决于需要跟踪的资产数量——每个资产 1 个标签）。

## 场景说明 {#scenario-explanation}

先看一个基本示例。我们有两台 KNOT（KNOT-A 和 KNOT-B）。我们在自己的环境中测试了 Bluetooth 距离，并确认两台 KNOT 都能在 70 米距离捕获标签。如果将 KNOT-A 和 KNOT-B 安装为相距 140 米，它们的 Bluetooth 范围不会重叠，或仅轻微重叠。当标签移动到 KNOT-A 的范围内 → 被监控标签的数据载荷将出现在 Bluetooth 扫描器列表中 → 脚本将按设定计划启动 → 带有报告的 MQTT 消息将发送到服务器 → 最后，服务器将显示该标签位于 KNOT-A 区域。当标签移动到 KNOT-B 的范围内时，过程相同，服务器将显示该标签位于 KNOT-B 区域。

实际的 Bluetooth 工作距离会因现场而异，因为许多不同因素都会影响它，例如 2.4 GHz 干扰或周围使用的材料。例如，在视距、无干扰的情况下，KNOT 能够捕获标签广播数据载荷的距离最高可达 180 米（KNOT — 约 180 米 — TG-BT5-OUT）。但还必须注意，距离越远，途中丢失的数据包就越多。在办公环境中，该范围可能降至 30-100 米。

从逻辑上讲，如果 Bluetooth 工作范围重叠，并且标签位于重叠区域内（同时处于 KNOT-A 和 KNOT-B 的 Bluetooth 范围内），两台 KNOT 都会发送数据，服务器将显示该标签同时由两个设备上报。

**当然，会存在两个或多个 KNOT 的 Bluetooth 范围重叠的区域，你可以利用这一点**。简而言之，你将获得这样的信息：标签当前位于特定 KNOT 区域之间 Bluetooth 范围的边缘。换句话说，当资产移动到重叠区域时，你将在服务器上获得该资产位于两个 KNOT 工作范围之间某处的信息，这是很有用的信息，**因为它提供了更高的精度**。

此外，**可使用 [Tx power](https://help.mikrotik.com/docs/display/UM/MikroTik+Beacon+Manager+for+Android+devices#heading-TxPower) 参数降低标签的输出功率**。这意味着，即使标签的有效载荷被广播到过远的位置，并被本不应看到这些有效载荷的其他 KNOT（在更远距离）捕获 → 也可以降低标签的输出功率，从而缩短 KNOT 能够捕获这些有效载荷的距离。这样，就可以“调整”接收的“范围”，并避免“干扰”其他区域的信号。

我们准备的脚本还允许你设置一个过滤器（稍后展示），该过滤器将使 KNOT 忽略扫描器捕获的有效载荷，除非信号强度（RSSI）高于指定值。在上文“[简介](/docs/internet-of-things/bluetooth)”部分展示的 Bluetooth 扫描器示例输出中，可以看到 KNOT 检测到其中一个标签的 **RSSI** 信号强度为 **-51 dBm**（MAC 地址为“**DC:2C:6E:0F:C0:3D**”的标签），另一个标签的 **RSSI** 信号强度为 **-49 dBm**（MAC 地址为“**2C:C8:1B:4B:BB:0A**”的标签）。因此，**如果我们**在脚本中应用过滤器，以**忽略**所有接收信号强度（**RSSI**）**低于 -50 dBm** 的有效载荷，那么我们的 **KNOT 将报告只有标签“2C:C8:1B:4B:BB:0A”位于 Bluetooth 范围内**，因为其 RSSI 为 -49 dBm，而第二个标签（RSSI 为 -51 dBm）将被忽略。本质上，这意味着第二种“调整”接收“范围”的方法。实际信号强度会因位置不同而变化（如前所述，这是由于干扰和周围材料的影响），因此需要在现场测试。

### Example #1

下图展示了其中一个用例：

![](/img/8fc762841be8f171.webp)

:::note
图中对象比例和 Bluetooth 工作范围仅作为示例展示，以帮助直观理解和想象拓扑结构！
:::

假设有一个仓库区域，并且**共有 3 个资产**（托盘）需要跟踪。**此外**还有 **3 个区域**：区域 **A**，用于存放新到达的托盘；区域 **B**，资产被移至此处进行检查；区域 **C**，资产在检查后移至此处。要实现 Bluetooth 资产跟踪，只需在每个区域安装 1 个 KNOT，并为每个资产安装 1 个标签。

如果 TAG 1 和 TAG 2（托盘）到达“到达”区域 A，KNOT A 会向服务器报告：这两个资产均在其 Bluetooth 范围内。如果 TAG 3 被移至区域 C，服务器将显示其位于 KNOT C 范围内。如果 TAG 1 和 TAG 2 向 B 区域移动，并停留在 A 区域和 B 区域之间的边缘，服务器将显示它们处于重叠区域（同时位于 KNOT-A 和 KNOT-B 范围内）。如果标签移至仓库中部，服务器将显示它们同时位于全部 3 个区域，即重叠区域内。

#### 配置 {#configuration}

本示例展示一个基本拓扑：使用两个 KNOT，仅需判断标签位于建筑物的哪一部分（在区域 A 内还是区域 B 内）。

##### ThingsBoard 准备工作 {#thingsboard-preparation}

请参阅[此处](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)的指南，了解如何设置 ThingsBoard 和 RouterOS 以使用 MQTT 通信。

:::tip
为简化起见，本示例将展示 [access-token](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#access-token-scenario-1) 场景，但你也可以使用其他可用选项。对于生产环境，建议使用 SSL-MQTT，因为非 SSL-MQTT 的数据包很容易被捕获和检查。

要了解如何在通过 [container](/docs/containers) 运行的实例上实现 SSL-MQTT 通信，请参阅[此处](/docs/containers/user-guides/container-thingsboard-mqtt-http-server)链接的指南（[启用 HTTPS 和 SSL MQTT](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#enabling-https-and-ssl-mqtt) 一节）。
:::

在 ThingsBoard GUI 中创建 2 个 KNOT，并将其设置为“网关”。

进入“Devices”部分，点击“+”按钮，然后选择“Add new device”：

![](/img/c96c5c3c49271e3d.webp)

为设备命名，并勾选“Is gateway”选项：

![](/img/68362bb2332cc62f.webp)

对每个已有的 KNOT 重复此操作：

![](/img/332956b1a98eb64b.webp)

在“Manage credentials”选项卡中，为刚刚创建的设备下的每个 KNOT 设置唯一的访问令牌（唯一凭据）：

![](/img/0dfde7520370c11b.webp)

##### RouterOS 配置 {#routeros-configuration}

###### 准备工作 {#preparation}

在继续操作之前，我们需要确认 Bluetooth 标签确实出现在 KNOT 的 Bluetooth 范围内，并且 KNOT 能够检测到它。为此，可执行命令 `/iot/bluetooth/scanners/advertisements/print`：

```ros
/iot/bluetooth/scanners/advertisements/print
 # DEVICE     PDU-TYPE        TIME                 ADDRESS-TYPE ADDRESS                    RSSI     LENGTH DATA                                           
 0 bt1        adv-noconn-ind  2023-03-08 12:35:15 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f090100b0110100ffff00000019d68d2300005d   
 1 bt1        adv-noconn-ind  2023-03-08 12:35:16 public       DC:2C:6E:0F:C0:3D        -39dBm         22 15ff4f0901008f3cfcfffbfffaff301783c22c000064   
 2 bt1        adv-noconn-ind  2023-03-08 12:35:35 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f09010084d500000400ffff0319ea8d2300005d   
 3 bt1        adv-noconn-ind  2023-03-08 12:35:45 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f090100e607faffffff03000319f48d2300005d   
```

也可以使用 [WebFig](/docs/management-tools/webfig) 或 [WinBox](/docs/management-tools/winbox) 在 IoT>Bluetooth>Advertising reports 选项卡下查看。

列表可能比较杂乱。扫描器会捕获周围的所有内容，因此列表中可能出现随机载荷。为帮助精简列表，可以使用标签的 MAC 地址 `/iot/bluetooth/scanners/advertisements/print where address=DC:2C:6E:0F:C0:3D` 进行过滤：

```ros
/iot/bluetooth/scanners/advertisements/print where address=DC:2C:6E:0F:C0:3D
 # DEVICE    PDU-TYPE        TIME                 ADDRESS-TYPE ADDRESS                    RSSI     LENGTH DATA                                           
 0 bt1       adv-noconn-ind  2023-03-08 12:41:06 public       DC:2C:6E:0F:C0:3D        -49dBm         22 15ff4f0901005ab20100fdfffdff4017e1c32c000064   
 1 bt1       adv-noconn-ind  2023-03-08 12:41:26 public       DC:2C:6E:0F:C0:3D        -40dBm         22 15ff4f090100349704000000fcff4017f5c32c000064   
 2 bt1       adv-noconn-ind  2023-03-08 12:41:36 public       DC:2C:6E:0F:C0:3D        -49dBm         22 15ff4f09010073fb0000000000003017ffc32c000064   
 3 bt1       adv-noconn-ind  2023-03-08 12:41:46 public       DC:2C:6E:0F:C0:3D        -43dBm         22 15ff4f090100b88cffffffffffff401709c42c000064   
```

要了解如何解析载荷，请参阅[此处](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-Scriptfordecoding)的指南。

###### MQTT broker

在每个 KNOT 上配置一个 MQTT 消息代理。

对于 KNOT A：

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=1883 username=knot-A_access_token
```

Where:

- `name` 是为代理指定的名称，稍后将在脚本中使用。
- `address` 是代理/ThingsBoard 服务器的 IP 地址。
- `port` 是代理监听的 TCP 端口 → 非 SSL 时通常为 TCP 1883。
- `username` 由 MQTT 代理决定；在本例中，它是在 ThingsBoard 管理门户中生成的“访问令牌”。

对于 KNOT B → 执行相同步骤。只需将 `username` 替换为 KNOT B 设备（网关）生成的相应访问令牌。

###### 脚本 {#script}

将下方所示的脚本导入每台 KNOT。为此，只需复制下方所示的“代码”，粘贴到新的终端窗口，然后按 <kbd>Enter</kbd>：

```ros
/system/script/add dont-require-permissions=no name=tracking owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="# Requ\
    ired packages: iot\r\
    \n\r\
    \n################################ Configuration ##############################\
    ##\r\
    \n# Name of an existing MQTT broker that should be used for publishing\r\
    \n:local broker \"tb\"\r\
    \n\r\
    \n# MQTT topic where the message should be published\r\
    \n:local topic \"v1/gateway/telemetry\"\r\
    \n\r\
    \n# POSIX regex for filtering advertisement Bluetooth addresses. E.g. \"^BC:33:\
    AC\"\r\
    \n# would only include addresses which start with those 3 octets.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local addressRegex \"\"\r\
    \n\r\
    \n# POSIX regex for filtering Bluetooth advertisements based on their data. Sam\
    e\r\
    \n# usage as with 'addressRegex'.\r\
    \n:local advertisingDataRegex \"\"\r\
    \n\r\
    \n# Signal strength filter. E.g. -40 would only include Bluetooth advertisement\
    s\r\
    \n# whose signal strength is stronger than -40dBm.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local rssiThreshold \"\"\r\
    \n\r\
    \n#Name the KNOT. Identity of the unit that will be sending the message. This n\
    ame will be reported to the MQTT broker.\r\
    \n:local gwName \"KNOT_A\"\r\
    \n\r\
    \n################################## Bluetooth ################################\
    ##\r\
    \n:put (\"[*] Gathering Bluetooth info...\")\r\
    \n\r\
    \n:global makeRecord do={\r\
    \n    :local jsonStr \"{\\\"ts\\\":\$ts,\\\"values\\\":{\\\"reporter\\\":\\\"\$\
    gwName\\\",\\\"rssi\\\":\$rssi}}\"\r\
    \n    :return \$jsonStr\r\
    \n}   \r\
    \n\r\
    \n# array of record strings collected for each advertising MAC address\r\
    \n:global macRecords [:toarray \"\"]\r\
    \n\r\
    \n# process advertisements and update macRecords\r\
    \n:local advertisements [/iot/bluetooth/scanners/advertisements/print detail as\
    -value where \\\r\
    \naddress ~ \$addressRegex and \\\r\
    \ndata ~ \$advertisingDataRegex and \\\r\
    \nrssi > \$rssiThreshold]\r\
    \n\r\
    \n/iot/bluetooth/scanners/advertisements/clear\r\
    \n\r\
    \n:foreach adv in=\$advertisements do={\r\
    \n:local address (\$adv->\"address\")\r\
    \n:local rssi (\$adv->\"rssi\")\r\
    \n:local epoch (\$adv->\"epoch\")\r\
    \n                \r\
    \n:local recordStr [\$makeRecord ts=\$epoch gwName=\$gwName rssi=\$rssi]\r\
    \n\r\
    \n:if ([:len (\$macRecords->\$address)] > 0) do={\r\
    \n:local str (\$macRecords->\$address)\r\
    \n:local newStr \"\$str,\$recordStr\"\r\
    \n:set (\$macRecords->\$address) \$newStr} else={:set (\$macRecords->\$address)\
    \_\$recordStr}}\r\
    \n\r\
    \n# TODO: add some logic to decide when we want to send data\r\
    \n:local sendData true\r\
    \n\r\
    \n:if (\$sendData) do={\r\
    \n:local jsonStr \"{\"\r\
    \n\r\
    \n:foreach addr,advRec in=\$macRecords do={\r\
    \n:set jsonStr \"\$jsonStr\\\"\$addr\\\":[\$advRec],\"}\r\
    \n\r\
    \n:local payloadlength\r\
    \n:set payloadlength [:len (\$jsonStr)]\r\
    \n:local remcom\r\
    \n:set remcom [:pick \$jsonStr 0 (\$payloadlength-1)]\r\
    \n:set jsonStr \"\$remcom}\"\r\
    \n:local message\r\
    \n:set message \"\$jsonStr\"\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Message structured: \$message\")\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message to MQTT broker...\")\r\
    \n/iot/mqtt/publish broker=\"\$broker\" topic=\"\$topic\" message=\$message}"
```

该脚本应出现在“System>Scripts>Script List”选项卡中，名称为“tracking”，或可通过命令 `/system/script/print` 查看。

There are certain script lines that you need to pay attention to.

broker 名称配置行用于输入已设置的 MQTT broker 名称：

>      :local broker "tb"

请输入 MQTT 消息代理使用的正确主题。详情请参阅 [ThingsBoard 文档](https://thingsboard.io/docs/reference/gateway-mqtt-api/)。默认情况下，主题应为：

>      :local topic "v1/gateway/telemetry"

MAC 地址过滤选项位于脚本内部。输入 MAC 地址的全部 6 个字节（以将过滤应用于 1 个特定标签），或使用几个字节过滤该列表，例如“^BC:33:AC”（以应用过滤，从而仅处理以“BC:33:AC:...”开头的 MAC 地址）：

>     :local addressRegex "DC:2C:6E:0F:C0:3D"

载荷内容/数据行。可按特定载荷内容过滤列表，例如“[制造商数据](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-MikroTikPDUPayloadstructure)”。例如，“15ff4f09”会丢弃所有非 MikroTik 格式的载荷：

>     :local advertisingDataRegex "15ff4f09"

RSSI 信号强度过滤选项。该过滤选项已在“[场景说明](#scenario-explanation)”一节中提及。该过滤器可让你忽略 RSSI 弱于配置值的任何载荷。例如，“-40”只会包含信号强度强于 -40dBm 的蓝牙广播：

>     :local rssiThreshold "-40"

KNOT 标识符行。每个唯一的 KNOT 都需要修改该行。例如，将第一个 KNOT 命名为 →  KNOT\_A，将第二个 KNOT 命名为 →  KNOT\_B：

> :local gwName "KNOT\_A"

脚本的其余部分无需更改或修改

运行脚本时，它是如何工作的？该脚本使用已应用的过滤器“检查” “Advertising reports” 选项卡（载荷列表选项卡），并构造一条 JSON 消息。JSON 消息示例如下：

```
{
  "2C:C8:1B:4B:BB:0A": [
    {
      "ts": 1678967250600,
      "values": {
        "reporter": "KNOT_A",
        "rssi": -47
      }
    }
  ],
  "DC:2C:6E:0F:C0:3D": [
    {
      "ts": 1678967247850,
      "values": {
        "reporter": "KNOT_A",
        "rssi": -59
      }
    },
    {
      "ts": 1678967257849,
      "values": {
        "reporter": "KNOT_A",
        "rssi": -67
      }
    }
  ]
}
```

数据依据 [ThingsBoard 指南](https://thingsboard.io/docs/reference/gateway-mqtt-api/#telemetry-upload-api) 进行组织，其中 `2C:C8:1B:4B:BB:0A` 和 `DC:2C:6E:0F:C0:3D` 是出现在 KNOT 范围内的标签的 MAC 地址，`ts` 是标签广播的每个载荷的 Unix 时间戳，单位为毫秒，`reporter` 表示具体是哪个 KNOT 发送了该消息，`rssi` 是标签广播的每个载荷的信号强度，单位为 dBm。

在“搜索”载荷列表并构造 JSON 消息后，Bluetooth 接口的载荷列表会被“清理”（或“清空”），随后将先前构造的 JSON 消息发送到 ThingsBoard MQTT 消息代理。

要运行该脚本，请使用以下命令：

```ros
/system/script/run tracking
```

###### 调度器 {#scheduler}

为脚本应用调度器，使 RouterOS 定期自行启动该脚本：

```ros
/system/scheduler/add name=bluetoothscheduler interval=30s on-event="/system/script/run tracking"
```

可以设置更短或更长的时间间隔。如果希望更频繁地发送数据，让数据“更新鲜” → 请设置更短的时间间隔（10-15 秒）。如果希望发送更少的消息、降低发送频率 → 可以设置更长的时间间隔（30 分钟以上）。

使用该脚本构建的 JSON 消息会为接收到的每个载荷分配一个 `ts` 值（时间戳）。这意味着，**脚本运行时**，例如**每分钟运行一次**，会使用 1 个标签，并且**该标签广播** 1 个载荷，每 10 秒一次（即**每分钟 6 个载荷**）→ ThingsBoard 数据（GUI）将每分钟更新一次，并且每分钟会出现 6 个新条目（每个条目都会表明它是在上一条之后 10 秒收到的）。而如果使用 1 个每 10 秒广播 1 个载荷的标签，每 15 分钟发送一次消息（即每 15 分钟 6\*15=90 个载荷）→ ThingsBoard 数据（GUI）将每 15 分钟更新一次，但会出现 90 个条目。

#### ThingsBoard 数据可视化与结果验证 {#thingsboard-data-visualization-and-result-verification}

使用 `/system/script/run tracking` 或通过调度器运行脚本，并刷新 GUI 门户后，JSON 消息中找到的所有 MAC 地址（标签）都会在 ThingsBoard GUI 下创建为新设备：

![](/img/b85bc55bbf5af1aa.webp)

为帮助你可视化数据，可以使用内置的 [小部件](https://thingsboard.io/docs/user-guide/ui/widget-library/)，也可以创建自己的小部件。

在设备列表中选择该标签的 MAC 地址，转到“Latest telemetry”部分，勾选“reporter”参数，然后单击“Show on widget”按钮：

![](/img/abadead51b4a0341.webp)

选择要使用的小组件，例如“Cards”分组中的“Timeseries table”，然后点击“Add to dashboard”：

![](/img/412331282135c4b0.webp)

创建一个新的仪表板，并随意命名。点击“Add”：

![](/img/7df5a5ffd9f28fff.webp)

对“Devices”选项卡下出现的其他标签重复上述步骤。在同一仪表板下，为每个不同的标签各创建一个新的小组件。

将小组件的“Timewindow”从“Realtime-last minute”（默认使用）更改为“Realtime-current day”：

![](/img/5c1412587045330c.webp)

因此，如果两个标签都位于 **KNOT A** **范围**内，仪表板将显示：

![](/img/4d9e68c164725237.webp)

如果它们移动到 **KNOT B 范围**，则会显示：

![](/img/a16fc000f709bea2.webp)

如果标签移动到 **重叠区域**，即同时位于两个范围内，则两个上报器（KNOT\_A 和 KNOT\_B）应在相隔几秒内先后出现，具体取决于调度器中使用的间隔：

![](/img/bbb25d4c9164e289.webp)

### Example #2

在第二个示例中，我们将展示另一种拓扑：

![](/img/4b356536926ff91a.png)

我们有几个仓库、几辆公司配送车辆，以及 3 个想要跟踪的资产。我们的资产是承载货物的托盘，目标是了解：

- 资产（配备标签）当前位于哪个具体仓库（配备 KNOT），以及它在那个仓库内停留了多久。
- 资产（配备标签）是否正在路上、在仓库之间运输，以及它在车辆（配备 KNOT）内停留了多久。
- **（可选）如果使用 [TG-BT5-OUT](https://mikrotik.com/product/tg_bt5_out) 标签**，那么在这整个过程中温度是多少？你也可以同时/改为监控从所广播的[有效载荷](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-Example)中可获取的其他参数，例如加速度。
- **（可选）** 获取 KNOT 的 GPS 位置。

要实现 Bluetooth 资产跟踪，只需为每个仓库安装 x1 台 KNOT、为每辆车安装 x1 台 KNOT，并为每个资产安装 x1 个标签。

可以看到，TAG 1 在车内，而这辆车刚刚停在仓库附近。KNOT 1 和 KNOT 4 都会向服务器报告该资产位于它们的覆盖范围内。这说明该资产已停放，但尚未被运输。

我们可以看到 TAG 2 正在仓库之间移动，并且仅位于 KNOT 5 的蓝牙范围内。在这种情况下，KNOT 5 将是唯一的上报设备，服务器上显示的结果将表示该资产正在运输途中。

我们可以看到 TAG 3 位于仓库内。服务器将仅显示这一情况。

服务器上的数据将显示 KNOT 发送的每次上报的时间戳，从而告知您该资产在特定设备的蓝牙范围内停留了多长时间。

#### 配置 {#configuration-1}

本示例展示一个基础拓扑：2 个仓库、1 辆在两者之间行驶的车辆/卡车，以及 1 个资产/托盘/标签。

##### ThingsBoard 准备工作 {#thingsboard-preparation-1}

参阅[此处](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration)的指南，了解如何设置 ThingsBoard 和 RouterOS 以使用 MQTT 通信。

:::tip
为简单起见，本示例将展示 [access-token](/docs/internet-of-things/mqtt/mqtt-and-thingsboard-configuration#access-token-scenario-1) 场景，但你也可以使用其他可用选项。生产环境建议使用 SSL-MQTT，因为非 SSL-MQTT 流量很容易被捕获并检查。

如需了解如何在使用 [container](/docs/containers) 运行的实例上实现 SSL-MQTT 通信，请参阅[此处](/docs/containers/user-guides/container-thingsboard-mqtt-http-server)链接的指南（[启用 HTTPS 和 SSL MQTT](/docs/containers/user-guides/container-thingsboard-mqtt-http-server#enabling-https-and-ssl-mqtt) 部分）。
:::

在 ThingsBoard GUI 中创建 3 个 KNOT，并将它们设为“网关”。

进入“Devices”部分，点击“+”按钮，然后选择“Add new device”：

![](/img/c96c5c3c49271e3d.webp)

命名设备并勾选“Is gateway”选项：

![](/img/8b73d8a2454be8c6.webp)

对每个已有的 KNOT 重复此操作：

![](/img/0915d2aa21abcaa2.webp)

在“Manage credentials”选项卡中，为刚刚创建的设备下的每个 KNOT 设置唯一的访问令牌（唯一凭据）：

![](/img/16bbaaab7d956481.webp)

##### RouterOS 配置 {#routeros-configuration-1}

###### 准备工作 {#preparation-1}

在继续操作之前，我们需要确认 Bluetooth 标签确实出现在 KNOT 的 Bluetooth 范围内，并且 KNOT 能够检测到它。为此，可执行命令 `/iot/bluetooth/scanners/advertisements/print`：

```ros
/iot/bluetooth/scanners/advertisements/print
 # DEVICE     PDU-TYPE        TIME                 ADDRESS-TYPE ADDRESS                    RSSI     LENGTH DATA                                           
 0 bt1        adv-noconn-ind  2023-03-08 12:35:15 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f090100b0110100ffff00000019d68d2300005d   
 1 bt1        adv-noconn-ind  2023-03-08 12:35:16 public       DC:2C:6E:0F:C0:3D        -39dBm         22 15ff4f0901008f3cfcfffbfffaff301783c22c000064   
 2 bt1        adv-noconn-ind  2023-03-08 12:35:35 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f09010084d500000400ffff0319ea8d2300005d   
 3 bt1        adv-noconn-ind  2023-03-08 12:35:45 public       2C:C8:1B:4B:BB:0A        -50dBm         22 15ff4f090100e607faffffff03000319f48d2300005d   
```

也可以在 IoT>Bluetooth>Advertising reports 选项卡下使用 [Webfig](/docs/management-tools/webfig) 或 [Winbox](/docs/management-tools/winbox) 查看。

列表可能比较杂乱。扫描器会捕获周围的所有内容，因此列表中可能出现随机载荷。为帮助精简列表，可以使用标签的 MAC 地址 `/iot/bluetooth/scanners/advertisements/print where address=DC:2C:6E:0F:C0:3D` 进行过滤：

```ros
/iot/bluetooth/scanners/advertisements/print where address=DC:2C:6E:0F:C0:3D
 # DEVICE    PDU-TYPE        TIME                 ADDRESS-TYPE ADDRESS                    RSSI     LENGTH DATA                                           
 0 bt1       adv-noconn-ind  2023-03-08 12:41:06 public       DC:2C:6E:0F:C0:3D        -49dBm         22 15ff4f0901005ab20100fdfffdff4017e1c32c000064   
 1 bt1       adv-noconn-ind  2023-03-08 12:41:26 public       DC:2C:6E:0F:C0:3D        -40dBm         22 15ff4f090100349704000000fcff4017f5c32c000064   
 2 bt1       adv-noconn-ind  2023-03-08 12:41:36 public       DC:2C:6E:0F:C0:3D        -49dBm         22 15ff4f09010073fb0000000000003017ffc32c000064   
 3 bt1       adv-noconn-ind  2023-03-08 12:41:46 public       DC:2C:6E:0F:C0:3D        -43dBm         22 15ff4f090100b88cffffffffffff401709c42c000064   
```

要了解如何解析载荷，请参阅[此处](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-Scriptfordecoding)的指南。

###### MQTT broker

在每台 KNOT 上设置 MQTT 代理。

对于 KNOT\_1：

```ros
/iot/mqtt/brokers/add name=tb address=x.x.x.x port=1883 username=knot-1_access_token
```

Where:

- `name` 是为代理指定的名称，稍后将在脚本中使用。
- `address` 是代理/ThingsBoard 服务器的 IP 地址。
- `port` 是代理监听的 TCP 端口 → 非 SSL 时通常为 TCP 1883。
- `username` 由 MQTT 代理决定；在本例中，它是在 ThingsBoard 管理门户中生成的“访问令牌”。

对于 KNOT\_2 和 KNOT\_3 → 执行相同的步骤。只需将 `username` 替换为各自生成的访问令牌。

###### 脚本 {#script-1}

将下方所示的脚本导入到每个 KNOT。为此，只需复制下方显示的“代码”，粘贴到新的终端窗口，然后按 <kbd>Enter</kbd>：

```ros
/system/script/add dont-require-permissions=no name=tracking owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="# Required package\
    s: iot\r\
    \n\r\
    \n################################ Configuration ################################\r\
    \n# Name of an existing MQTT broker that should be used for publishing\r\
    \n:local broker \"tb\"\r\
    \n\r\
    \n# MQTT topic where the message should be published\r\
    \n:local topic \"v1/gateway/telemetry\"\r\
    \n\r\
    \n# POSIX regex for filtering advertisement Bluetooth addresses. E.g. \"^BC:33:AC\"\r\
    \n# would only include addresses which start with those 3 octets.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local addressRegex \"\"\r\
    \n\r\
    \n# POSIX regex for filtering Bluetooth advertisements based on their data. Same\r\
    \n# usage as with 'addressRegex'.\r\
    \n:local advertisingDataRegex \"\"\r\
    \n\r\
    \n# Signal strength filter. E.g. -40 would only include Bluetooth advertisements\r\
    \n# whose signal strength is stronger than -40dBm.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local rssiThreshold \"\"\r\
    \n\r\
    \n#Name the KNOT. Identity of the unit that will be sending the message. This name will be \
    reported to the MQTT broker.\r\
    \n:local gwName \"1\"\r\
    \n\r\
    \n################################## Bluetooth ##################################\r\
    \n:put (\"[*] Gathering Bluetooth info...\")\r\
    \n\r\
    \n:global makeRecord do={\r\
    \n    :local jsonStr \"{\\\"ts\\\":\$ts,\\\"values\\\":{\\\"KNOT_\$gwName\\\":\\\"\$gwName\
    \\\",\\\"rssi\\\":\$rssi}}\"\r\
    \n    :return \$jsonStr\r\
    \n}   \r\
    \n\r\
    \n# array of record strings collected for each advertising MAC address\r\
    \n:global macRecords [:toarray \"\"]\r\
    \n\r\
    \n# process advertisements and update macRecords\r\
    \n:local advertisements [/iot/bluetooth/scanners/advertisements/print detail as-value where\
    \_\\\r\
    \naddress ~ \$addressRegex and \\\r\
    \ndata ~ \$advertisingDataRegex and \\\r\
    \nrssi > \$rssiThreshold]\r\
    \n\r\
    \n/iot/bluetooth/scanners/advertisements/clear\r\
    \n\r\
    \n:foreach adv in=\$advertisements do={\r\
    \n:local address (\$adv->\"address\")\r\
    \n:local rssi (\$adv->\"rssi\")\r\
    \n:local epoch (\$adv->\"epoch\")\r\
    \n                \r\
    \n:local recordStr [\$makeRecord ts=\$epoch gwName=\$gwName rssi=\$rssi]\r\
    \n\r\
    \n:if ([:len (\$macRecords->\$address)] > 0) do={\r\
    \n:local str (\$macRecords->\$address)\r\
    \n:local newStr \"\$str,\$recordStr\"\r\
    \n:set (\$macRecords->\$address) \$newStr} else={:set (\$macRecords->\$address) \$recordStr\
    }}\r\
    \n\r\
    \n# TODO: add some logic to decide when we want to send data\r\
    \n:local sendData true\r\
    \n\r\
    \n:if (\$sendData) do={\r\
    \n:local jsonStr \"{\"\r\
    \n\r\
    \n:foreach addr,advRec in=\$macRecords do={\r\
    \n:set jsonStr \"\$jsonStr\\\"\$addr\\\":[\$advRec],\"}\r\
    \n\r\
    \n:local payloadlength\r\
    \n:set payloadlength [:len (\$jsonStr)]\r\
    \n:local remcom\r\
    \n:set remcom [:pick \$jsonStr 0 (\$payloadlength-1)]\r\
    \n:set jsonStr \"\$remcom}\"\r\
    \n:local message\r\
    \n:set message \"\$jsonStr\"\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Message structured: \$message\")\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message to MQTT broker...\")\r\
    \n/iot/mqtt/publish broker=\"\$broker\" topic=\"\$topic\" message=\$message}"
```

该脚本应显示在“System>Scripts>Script List”选项卡下，名称为“tracking”，也可通过命令 `/system/script/print` 查看。

There are certain script lines that you need to pay attention to.

Broker 名称配置行，需要在此输入已设置的 MQTT broker 名称：

>      :local broker "tb"

需要输入 MQTT broker 使用的正确主题。详情请参阅 [ThingsBoard 文档](https://thingsboard.io/docs/reference/gateway-mqtt-api/)，默认情况下，主题应为：

>      :local topic "v1/gateway/telemetry"

脚本本身中的 MAC 地址过滤选项。可以输入 MAC 地址的全部 6 个八位组（将过滤器应用于 1 个特定标签），也可以使用几个八位组过滤列表，例如 “^BC:33:AC”（应用过滤器，以便仅处理以 “BC:33:AC:...” 开头的 MAC 地址）：

>     :local addressRegex "DC:2C:6E:0F:C0:3D"

负载内容/数据行。可按特定负载内容过滤列表，例如“[制造商数据](https://help.mikrotik.com/docs/display/UM/MikroTik+Tag+advertisement+formats#heading-MikroTikPDUPayloadstructure)”。例如，“15ff4f09”将丢弃所有非 MikroTik 格式的负载：

>     :local advertisingDataRegex "15ff4f09"

RSSI 信号强度过滤选项。此过滤选项已在“[场景说明](#scenario-explanation)”部分提及。此过滤器允许忽略任何 RSSI 弱于配置值的负载。例如，“-40”将仅包含信号强度强于 -40dBm 的 Bluetooth 广播：

>     :local rssiThreshold "-40"

KNOT identifier line. You will need to change it for each unique KNOT. For example, ID your first KNOT as "1", your second KNOT as "2" and your third KNOT as "3":

> :local gwName "1"

The rest of the script does not need to be changed/altered

How does the script work when you run it? The script "inspects" the "Advertising reports" tab (payload list tab) using the filters applied and structures a JSON message. An example of the JSON message would be:

```
{
  "2C:C8:1B:4B:BB:0A": [
    {
      "ts": 1680526087729,
      "values": {
        "KNOT_1": "1",
        "rssi": -47
      }
    }
  ],
  "DC:2C:6E:0F:C0:3D": [
    {
      "ts": 1680526065000,
      "values": {
        "KNOT_1": "1",
        "rssi": -49
      }
    },
    {
      "ts": 1680526075001,
      "values": {
        "KNOT_1": "1",
        "rssi": -50
      }
    }
  ]
}
```

The data is structured per the [ThingsBoard guide](https://thingsboard.io/docs/reference/gateway-mqtt-api/#telemetry-upload-api), where `2C:C8:1B:4B:BB:0A` and `DC:2C:6E:0F:C0:3D` are MAC addresses of tags that appeared in the KNOT's range, `ts` is the Unix timestamp of each payload broadcasted by the tag in milliseconds, `KNOT_X` indicates which specific KNOT has sent the message and `rssi` is the signal strength of each payload broadcasted by the tag in dBm.

After the payload list is "searched" and the JSON message is structured, the Bluetooth interface payload list gets "cleaned" (or "flashed"), and the previously structured JSON message is sent to the ThingsBoard MQTT broker.

To run the script, use the command:

```ros
/system/script/run tracking
```

**Script that includes temperature data (optional)**

In case you wish to add temperature reports to the structured message, use the script below:

```ros
/system/script/add dont-require-permissions=no name=tracking+temp owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="# Required package\
    s: iot\r\
    \n\r\
    \n################################ Configuration ################################\r\
    \n# Name of an existing MQTT broker that should be used for publishing\r\
    \n:local broker \"tb\"\r\
    \n\r\
    \n# MQTT topic where the message should be published\r\
    \n:local topic \"v1/gateway/telemetry\"\r\
    \n\r\
    \n# POSIX regex for filtering advertisement Bluetooth addresses. E.g. \"^BC:33:AC\"\r\
    \n# would only include addresses which start with those 3 octets.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local addressRegex \"\"\r\
    \n\r\
    \n# POSIX regex for filtering Bluetooth advertisements based on their data. Same\r\
    \n# usage as with 'addressRegex'.\r\
    \n:local advertisingDataRegex \"\"\r\
    \n\r\
    \n# Signal strength filter. E.g. -40 would only include Bluetooth advertisements\r\
    \n# whose signal strength is stronger than -40dBm.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local rssiThreshold \"\"\r\
    \n\r\
    \n#Name the KNOT. Identity of the unit that will be sending the message. This name will be \
    reported to the MQTT broker.\r\
    \n:local gwName \"1\"\r\
    \n\r\
    \n################################## Bluetooth ##################################\r\
    \n:global invertU16 do={\r\
    \n    :local inverted 0\r\
    \n    :for idx from=0 to=15 step=1 do={\r\
    \n        :local mask (1 << \$idx)\r\
    \n        :if (\$1 & \$mask = 0) do={\r\
    \n            :set \$inverted (\$inverted | \$mask)\r\
    \n        }\r\
    \n    }\r\
    \n    return \$inverted\r\
    \n}\r\
    \n\r\
    \n:global le16ToHost do={\r\
    \n    :local lsb [:pick \$1 0 2]\r\
    \n    :local msb [:pick \$1 2 4]\r\
    \n\r\
    \n    :return [:tonum \"0x\$msb\$lsb\"]\r\
    \n}\r\
    \n:local from88 do={\r\
    \n    :global invertU16\r\
    \n    :global le16ToHost\r\
    \n    :local num [\$le16ToHost \$1]\r\
    \n\r\
    \n    # Handle negative numbers\r\
    \n    :if (\$num & 0x8000) do={\r\
    \n        :set num (-1 * ([\$invertU16 \$num] + 1))\r\
    \n    }\r\
    \n\r\
    \n    # Convert from 8.8. Scale by 1000 since floating point is not supported\r\
    \n    :return ((\$num * 125) / 32)\r\
    \n}\r\
    \n:put (\"[*] Gathering Bluetooth info...\")\r\
    \n\r\
    \n:global makeRecord do={\r\
    \n    :local jsonStr \"{\\\"ts\\\":\$ts,\\\"values\\\":{\\\"KNOT_\$gwName\\\":\\\"\$gwName\
    \\\",\\\"temp\\\":\$temp}}\"\r\
    \n    :return \$jsonStr\r\
    \n}   \r\
    \n\r\
    \n# array of record strings collected for each advertising MAC address\r\
    \n:global macRecords [:toarray \"\"]\r\
    \n\r\
    \n# process advertisements and update macRecords\r\
    \n:local advertisements [/iot/bluetooth/scanners/advertisements/print detail as-value where\
    \_\\\r\
    \naddress ~ \$addressRegex and \\\r\
    \ndata ~ \$advertisingDataRegex and \\\r\
    \nrssi > \$rssiThreshold]\r\
    \n\r\
    \n/iot/bluetooth/scanners/advertisements/clear\r\
    \n\r\
    \n:foreach adv in=\$advertisements do={\r\
    \n:local address (\$adv->\"address\")\r\
    \n:local ad (\$adv->\"data\")\r\
    \n:local rssi (\$adv->\"rssi\")\r\
    \n:local epoch (\$adv->\"epoch\")\r\
    \n:local temp [\$from88 [:pick \$ad 28 32]]\r\
    \n                \r\
    \n:local recordStr [\$makeRecord ts=\$epoch gwName=\$gwName temp=\$temp]\r\
    \n\r\
    \n:if ([:len (\$macRecords->\$address)] > 0) do={\r\
    \n:local str (\$macRecords->\$address)\r\
    \n:local newStr \"\$str,\$recordStr\"\r\
    \n:set (\$macRecords->\$address) \$newStr} else={:set (\$macRecords->\$address) \$recordStr\
    }}\r\
    \n\r\
    \n# TODO: add some logic to decide when we want to send data\r\
    \n:local sendData true\r\
    \n\r\
    \n:if (\$sendData) do={\r\
    \n:local jsonStr \"{\"\r\
    \n\r\
    \n:foreach addr,advRec in=\$macRecords do={\r\
    \n:set jsonStr \"\$jsonStr\\\"\$addr\\\":[\$advRec],\"}\r\
    \n\r\
    \n:local payloadlength\r\
    \n:set payloadlength [:len (\$jsonStr)]\r\
    \n:local remcom\r\
    \n:set remcom [:pick \$jsonStr 0 (\$payloadlength-1)]\r\
    \n:set jsonStr \"\$remcom}\"\r\
    \n:local message\r\
    \n:set message \"\$jsonStr\"\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Message structured: \$message\")\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message to MQTT broker...\")\r\
    \n/iot/mqtt/publish broker=\"\$broker\" topic=\"\$topic\" message=\$message}"
```

In this case, the JSON message would look like this:

```
{
  "2C:C8:1B:4B:BB:0A": [
    {
      "ts": 1680527467840,
      "values": {
        "KNOT_1": "1",
        "temp": 26460
      }
    }
  ],
  "DC:2C:6E:0F:C0:3D": [
    {
      "ts": 1680527464996,
      "values": {
        "KNOT_1": "1",
        "temp": 24750
      }
    },
    {
      "ts": 1680527474996,
      "values": {
        "KNOT_1": "1",
        "temp": 24750
      }
    }
  ]
}
```

:::note
Because of the fact that floating point is not supported → every calculation after the decimal point will be "rounded up" to a whole number. This is why the script will calculate the temperature and acceleration values **scaled by 1000** (multiplied by **1000**).  
So, if you see the temperature as **temp=24750**, the real temperature is **24.750 C**. To add a decimal point, you will need to do an additional result "translation" on the server side or with additional scripting on the RouterOS side, which will increase the CPU usage of the device.
:::

###### Script that includes GPS data (optional)

In case you also wish to include GPS data (longitude and latitude values from the KNOTs), use the script shown below:

```ros
/system/script/add dont-require-permissions=no name=tracking+gps+temp owner=admin policy=\
    ftp,reboot,read,write,policy,test,password,sniff,sensitive,romon source="# Required package\
    s: iot\r\
    \n\r\
    \n################################ Configuration ################################\r\
    \n# Name of an existing MQTT broker that should be used for publishing\r\
    \n:local broker \"tb\"\r\
    \n\r\
    \n# MQTT topic where the message should be published\r\
    \n:local topic \"v1/gateway/telemetry\"\r\
    \n:local gwtopic \"v1/devices/me/telemetry\"\r\
    \n\r\
    \n# POSIX regex for filtering advertisement Bluetooth addresses. E.g. \"^BC:33:AC\"\r\
    \n# would only include addresses which start with those 3 octets.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local addressRegex \"\"\r\
    \n\r\
    \n# POSIX regex for filtering Bluetooth advertisements based on their data. Same\r\
    \n# usage as with 'addressRegex'.\r\
    \n:local advertisingDataRegex \"15ff\"\r\
    \n\r\
    \n# Signal strength filter. E.g. -40 would only include Bluetooth advertisements\r\
    \n# whose signal strength is stronger than -40dBm.\r\
    \n# To disable this filter, set it to \"\"\r\
    \n:local rssiThreshold \"\"\r\
    \n\r\
    \n#Name the KNOT. Identity of the unit that will be sending the message. This name will be \
    reported to the MQTT broker.\r\
    \n:local gwName \"2\"\r\
    \n\r\
    \n###########GPS#############\r\
    \n:global lat\r\
    \n:global lon\r\
    \n\r\
    \n/interface/ppp-client/set ppp-out1 disabled=yes\r\
    \n:log info (\"disabling WWAN to get GPS coordinates\")\r\
    \n\r\
    \n/interface/ppp-client/at-chat ppp-out1 input=\"AT+QGPSCFG=\\\"priority\\\",0\"\r\
    \n:log info (\"enabling priority for GPS\")\r\
    \n\r\
    \n###the time in the delay below is the time that the device will wait for to get the coord\
    inate fix\r\
    \n:delay 32000ms\r\
    \n:log info (\"reading GPS coordinates\")\r\
    \n/system/gps/monitor once do={\r\
    \n:set \$lat \$(\"latitude\")\r\
    \n:set \$lon \$(\"longitude\")\r\
    \n}\r\
    \n:if (\$lat != \"none\") do={\\\r\
    \n:log info (\"enabling priority back to WWAN\")\r\
    \n/interface/ppp-client/at-chat ppp-out1 input=\"AT+QGPSCFG=\\\"priority\\\",1\"\r\
    \n:log info (\"enabling WWAN\")\r\
    \n/interface/ppp-client/set ppp-out1 disabled=no\r\
    \n:delay 1000ms\r\
    \n###if dial on demand is enabled\r\
    \n/ping 1.1.1.1 count=1\r\
    \n\r\
    \n#the delay below waits for 5 seconds for the ppp connection to get established - this tim\
    e can differ based on the signal strength\r\
    \n:delay 5000ms\r\
    \n:log info (\"posting coordinates via mqtt\")\r\
    \n:local gpsmessage \\\r\
    \n    \"{\\\"latitude\\\":\$lat,\\\r\
    \n    \\\"longitude\\\":\$lon}\"\r\
    \n/iot/mqtt/publish broker=\$broker topic=\$gwtopic message=\$gpsmessage} else={\\\r\
    \n:log info (\"could not read GPS coordinates...enabling back WWAN\")\r\
    \n/interface/ppp-client/at-chat ppp-out1 input=\"AT+QGPSCFG=\\\"priority\\\",1\"\r\
    \n/interface/ppp-client/set ppp-out1 disabled=no\r\
    \n:delay 1000ms\r\
    \n###if dial on demand is enabled\r\
    \n/ping 1.1.1.1 count=1\r\
    \n:delay 5000ms\r\
    \n}\r\
    \n\r\
    \n##################################Bluetooth##################################\r\
    \n:global invertU16 do={\r\
    \n    :local inverted 0\r\
    \n    :for idx from=0 to=15 step=1 do={\r\
    \n        :local mask (1 << \$idx)\r\
    \n        :if (\$1 & \$mask = 0) do={\r\
    \n            :set \$inverted (\$inverted | \$mask)\r\
    \n        }\r\
    \n    }\r\
    \n    return \$inverted\r\
    \n}\r\
    \n\r\
    \n:global le16ToHost do={\r\
    \n    :local lsb [:pick \$1 0 2]\r\
    \n    :local msb [:pick \$1 2 4]\r\
    \n\r\
    \n    :return [:tonum \"0x\$msb\$lsb\"]\r\
    \n}\r\
    \n:local from88 do={\r\
    \n    :global invertU16\r\
    \n    :global le16ToHost\r\
    \n    :local num [\$le16ToHost \$1]\r\
    \n\r\
    \n    # Handle negative numbers\r\
    \n    :if (\$num & 0x8000) do={\r\
    \n        :set num (-1 * ([\$invertU16 \$num] + 1))\r\
    \n    }\r\
    \n\r\
    \n    # Convert from 8.8. Scale by 1000 since floating point is not supported\r\
    \n    :return ((\$num * 125) / 32)\r\
    \n}\r\
    \n:put (\"[*] Gathering Bluetooth info...\")\r\
    \n\r\
    \n:global makeRecord do={\r\
    \n    :local jsonStr \"{\\\"ts\\\":\$ts,\\\"values\\\":{\\\"KNOT_\$gwName\\\":\\\"\$gwName\
    \\\",\\\"temp\\\":\$temp}}\"\r\
    \n    :return \$jsonStr\r\
    \n}   \r\
    \n\r\
    \n# array of record strings collected for each advertising MAC address\r\
    \n:global macRecords [:toarray \"\"]\r\
    \n\r\
    \n# process advertisements and update macRecords\r\
    \n:local advertisements [/iot/bluetooth/scanners/advertisements/print detail as-value where\
    \_\\\r\
    \naddress ~ \$addressRegex and \\\r\
    \ndata ~ \$advertisingDataRegex and \\\r\
    \nrssi > \$rssiThreshold]\r\
    \n\r\
    \n/iot/bluetooth/scanners/advertisements/clear\r\
    \n\r\
    \n:foreach adv in=\$advertisements do={\r\
    \n:local address (\$adv->\"address\")\r\
    \n:local ad (\$adv->\"data\")\r\
    \n:local rssi (\$adv->\"rssi\")\r\
    \n:local epoch (\$adv->\"epoch\")\r\
    \n:local temp [\$from88 [:pick \$ad 28 32]]\r\
    \n                \r\
    \n:local recordStr [\$makeRecord ts=\$epoch gwName=\$gwName temp=\$temp]\r\
    \n\r\
    \n:if ([:len (\$macRecords->\$address)] > 0) do={\r\
    \n:local str (\$macRecords->\$address)\r\
    \n:local newStr \"\$str,\$recordStr\"\r\
    \n:set (\$macRecords->\$address) \$newStr} else={:set (\$macRecords->\$address) \$recordStr\
    }}\r\
    \n\r\
    \n# TODO: add some logic to decide when we want to send data\r\
    \n:local sendData true\r\
    \n\r\
    \n:if (\$sendData) do={\r\
    \n:local jsonStr \"{\"\r\
    \n\r\
    \n:foreach addr,advRec in=\$macRecords do={\r\
    \n:set jsonStr \"\$jsonStr\\\"\$addr\\\":[\$advRec],\"}\r\
    \n\r\
    \n:local payloadlength\r\
    \n:set payloadlength [:len (\$jsonStr)]\r\
    \n:local remcom\r\
    \n:set remcom [:pick \$jsonStr 0 (\$payloadlength-1)]\r\
    \n:set jsonStr \"\$remcom}\"\r\
    \n:local message\r\
    \n:set message \"\$jsonStr\"\r\
    \n:log info \"\$message\";\r\
    \n:put (\"[*] Message structured: \$message\")\r\
    \n:put (\"[*] Total message size: \$[:len \$message] bytes\")\r\
    \n:put (\"[*] Sending message to MQTT broker...\")\r\
    \n/iot/mqtt/publish broker=\"\$broker\" topic=\"\$topic\" message=\$message}"
```

This is where you need to keep in mind the [BG77 modem behavior](https://help.mikrotik.com/docs/display/UM/WWAN+and+GNSS+priority+automatization) → BG77 cellular modem (used in the KNOT) cannot be used to have a cellular CAT-M/NB-IoT ongoing connection and to obtain GPS coordinates at the same time.

When the script is run:

- PPP interface is disabled and the highest priority is set for GPS reception (while the cellular PPP interface is down) for 32 seconds (this time can be altered in the script).
- (a) If the device managed to obtain a GPS latitude value during the configured 32 seconds (if the value obtained equals anything other than "none"), the script will structure a JSON message with captured latitude and longitude values, the script will set the highest priority for WWAN (change the priority from GPS to WWAN) and enable the PPP interface back (for internet access). After that, the script will send a GPS data JSON message via the first MQTT publish, and the script will run the Bluetooth part, where the Bluetooth data JSON message is structured and sent via the second MQTT publish (x2 MQTT messages are sent → GPS data MQTT message and Bluetooth data MQTT message).
- (b) If the device fails to obtain a GPS latitude value during the 32-second interval (if the value obtained equals "none"), the script sets the highest priority for WWAN (changes the priority from GPS to WWAN), enables the PPP interface back (for internet access) and just processes the Bluetooth part, where the Bluetooth data JSON message is structured and sent via MQTT publish (basically, if GPS data could not be obtained, x1 MQTT message with Bluetooth data is sent).

###### Scheduler {#scheduler-1}

Apply a scheduler to the script, so that RouterOS periodically initiates the script by itself:

```ros
/system/scheduler/add name=bluetoothscheduler interval=50s on-event="/system/script/run tracking"
```

You can set up shorter and longer intervals. If you want to send data more often, so that the data is "fresher" →  set up shorter time intervals (10-15 seconds). If you want to send fewer messages, less often → you can set up longer time intervals (30min+).

The JSON message structured using the script has a `ts` value (timestamp) assigned to each payload received. This means that **when the script is run**, for example, **every minute**, 1 tag is used and **the tag broadcasts** 1 payload every 10 seconds (that is **6 payloads per minute**) → ThingsBoard data (GUI) will be updated every minute, and every minute, 6 new entries will appear (each entry will indicate that it was received 10 seconds after the previous one). And if you send the message every 15 minutes when using 1 tag that is broadcasting a payload every 10 seconds (that is 6\*15=90 payloads per 15 minutes) → ThingsBoard data (GUI) will be updated every 15 minutes but 90 entries will appear.

#### ThingsBoard data visualization and result verification {#thingsboard-data-visualization-and-result-verification-1}

After you run the script with `/system/script/run tracking` or via a scheduler and refresh the GUI portal → all MAC addresses (tags) that are found in the JSON message will be made into new devices under the ThingsBoard GUI:

![](/img/b85bc55bbf5af1aa.webp)

To help you visualize the data, you can use the built-in [widgets](https://thingsboard.io/docs/user-guide/ui/widget-library/) or create your own one.

Select the tag's MAC address from the list of devices, go to the "Latest telemetry" section, select KNOT IDs that you wish to monitor, and click on the "Show on widget" button:

![](/img/2aba39a24468b22e.webp)

Select a widget that you wish to use, for example, under the "Charts" bundle, "Timeseries Bar Chart" and click on "Add to dashboard":

![](/img/0eadc5f212d7258e.webp)

Create a new dashboard and name it however you like. Click on "Add":

![](/img/4af97b4887f17f88.webp)

Change the widget's "Timewindow" from "Realtime-last minute" (which is used by default) to "Realtime-last 5 hours" and disable "data aggregation function" (select "none"):

![](/img/dd359217e9a9672c.webp)

To help you better visualize the result, edit the widget and then edit each "KNOT\_X" parameter/key. Enable the "Show points" checkbox for each key:

![](/img/a3b7272e4807b355.webp)

Check the ThingsBoard widget [guide](https://thingsboard.io/docs/user-guide/ui/chart-widget/#timeseries-bar-chart) for more options that you have.

The end result would look like this:

![](/img/bc771871ad8da5bb.webp)

Per the dashboard, we can tell that:

- From ~11:00 to ~11:30, our asset was inside KNOT\_1 Bluetooth range (inside warehouse #1).
- From ~11:30 to ~11:35, our asset was relocated to the vehicle (KNOT\_2) that was parked near the warehouse (the tag was inside both KNOTs' ranges).
- From ~11:35 to ~12:00, the tag was inside the truck (KNOT\_2) - traveling to another warehouse.
- From ~12:00 to ~12:05, the asset was parked outside of warehouse #2, and it was inside both KNOT\_2 and KNOT\_3 ranges at the same time.
- From ~12:05 to 12:30, our asset was stored inside warehouse #2 (KNOT\_3).
- From ~12:30 onwards, the tag was on the road again, inside the truck (KNOT\_2).

##### Temperature visualization (optional)

Select the tag's MAC address from the list of devices, go to the "Latest telemetry" section, check the `temp` parameter, and click on the "Show on widget" button:

![](/img/9bab51d0ecf1d3f3.webp)

Select a widget that you wish to use, for example under the "Charts" bundle, "Timeseries Line Chart". Click on "Add to dashboard", and choose the dashboard where you want to add the widget.

The result would look like this:

![](/img/d3abc7e9e479239e.webp)

Now you have an additional graph that indicates how the tag's temperature changes during different time intervals.

##### GPS coordinate visualization (optional)

Per the script in the [Script that includes GPS data](#script-that-includes-gps-data-optional) section, the script sends x2 MQTT messages. Each message is sent to a different MQTT topic. The GPS coordinate message will be posted to a topic named "v1/devices/me/telemetry", while Bluetooth data will be posted to a topic named "v1/gateway/telemetry". Coordinates will be available to you under the ThingsBoard device list, under the specific gateway:

![](/img/60ce4ad341008aa9.webp)

Check both "latitude" and "longitude" parameters, click on the "Show on widget button", set "Current bundle" to "Maps", and choose the "Route Map - OpenStreetMap" widget:

![](/img/75eb9bc9563359ff.webp)

To finish things up, click on the "Add to dashboard" button and choose the dashboard where you want the widget to be shown.

After adding 3 widgets into 1 dashboard (temperature line chart, Bluetooth reporter bar chart, and GPS coordinates map), you would get something similar to this:

![](/img/c81d00920bd300cf.webp)

- You will have a graph showing temperature changes (the tag's surrounding temperature).
- You will have a chart that indicates which specific KNOT has sent the report that tells you in which KNOT's Bluetooth range the tag is currently in.
- You will have a map that shows the GPS position of the KNOT.
