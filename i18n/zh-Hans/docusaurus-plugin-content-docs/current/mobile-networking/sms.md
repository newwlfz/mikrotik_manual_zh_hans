---
sidebar_key: "mobile-networking/sms"
sidebar_position: 4
title: "SMS"
description: "本页介绍 MikroTik RouterOS 中的 SMS 功能，说明如何通过 GSM 调制解调器通信，使用 AT 命令发送和接收 SMS 消息。内容涵盖发送方式，port、电话号码、消息编码等参数，以及用于与网络运营商交互的 USSD 消息支持。"
tags:
  - 'sms'
  - 'at-commands'
  - 'modem'
source: https://manual.mikrotik.com/docs/mobile-networking/sms
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:16:11.342Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "memory"
---

## 摘要 {#summary}

可以将 GSM 调制解调器连接到 RouterOS 设备，并使用它发送和接收 SMS 消息。RouterOS 会将此类调制解调器列为串口，该串口会出现在 `/port/print` 列表中。GSM 标准定义了用于发送 SMS 消息的 AT 命令，并定义了消息在这些命令中的编码方式。`'/tool/sms/send'` 使用标准 GSM AT 命令发送 SMS。

## Sending

**Sub-menu:** `/tool/sms/send`

### **Example**

为 ppp 接口发送命令：

```ros
/tool/sms/send usb3 "20000000" \ message="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz!@#\$%^&*(){}[]\"'~"
```

对于 LTE 接口，请在 port 字段中使用 LTE 接口名称：

```ros
/tool/sms/send lte1 "20000000" \ message="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz!@#\$%^&*(){}[]\"'~"
```

| 参数 | 说明 |
| :-- | :-- |
| **port** (*string*) | GSM 调制解调器所连接的 `/port` 端口名称。 |
| **phone-number** (*string*) | 接收方电话号码。允许的字符为“0123456789\*#abc”。如果第一个字符为“+”，则将电话号码类型设置为 *international*，否则设置为 *unknown*。 |
| **channel** (*integer*) | 发送时使用的调制解调器通道。 |
| **message** (*string*) | 消息内容。使用 GSM 7 编码（目前不支持 UCS2），因此消息长度限制为 160 个字符。字符 `^{}\\[]~` 属于扩展 GSM 7 位字符，每个字符占用两个字符位置，因此出现这些字符时，有效上限会低于 160。 |
| **smsc** (*string*) |  |
| **type** (*string*) | 如果设置为 *class-0*，则发送 class 0 SMS 消息。该消息会立即显示，不会保存在手机中。 |
| **sms-storage** (*string*) | 选择保存已接收 SMS 的存储位置（modem/sim）。 |
| **status-report-request** (*yes \| no*; 默认值：yes) | 设置为“no”后，不会请求确认消息，该消息用于指示文本消息是否已成功发送给接收方。 |

## USSD messages

USSD（Unstructured Supplementary Service Data）消息可用于与移动网络运营商通信，以获取附加信息、启用附加服务或为预付费卡充值。可以使用 AT 命令处理 USSD 消息（不同调制解调器上的命令可能不同，甚至可能被阻止）。

**必须激活 3G 或 GSM 网络模式才能使用此功能**，因为在仅 LTE 模式下不支持此功能（**R11e-LTE** 调制解调器会自动切换到 3G 模式以发送 USSD 消息）。

在 LTE 调试日志下会打印 PDU（协议数据单元）消息及其解密后的版本。

### **Example**

检查 LTE 调试日志是否已启用：

```ros
/system/logging/print
Flags: X - disabled, I - invalid, * - default 
# TOPICS ACTION PREFIX 
0 * info memory 
1 * error memory 
2 * warning memory 
3 * critical echo 
```

如果没有日志条目，请运行以下命令添加：

```ros
/system/logging/add topics=lte,!raw

/system/logging/print
Flags: X - disabled, I - invalid, * - default 
# TOPICS ACTION PREFIX 
0 * info memory 
1 * error memory 
2 * warning memory 
3 * critical echo 
4 lte,!raw memory 
```

要通过 **\*245#** 接收账户状态

```ros
/interface/lte/at-chat lte1 input="AT+CUSD=1,\"*245#\",15"
output: OK
/log/print
11:51:20 lte,async lte1: sent AT+CUSD=1,"*245#",15 
11:51:20 lte,async lte1: rcvd OK 
11:51:23 lte,async,event +CUSD: 0,"EBB79B1E0685E9ECF4BADE9E03", 0 
11:51:23 gsm,info USSD: konta atlikums
```

## Receiving

RouterOS 还支持接收 SMS 消息，可执行脚本，甚至能回复发送方。

在路由器能够接收 SMS 之前，需要在 `/tool/sms` 菜单中进行相关配置。以下参数可配置：

| 参数 | 说明 |
| :-- | :-- |
| **allowed-number**（*string*；默认值：""） | 允许运行命令的发送方号码必须包含国家代码，即 +371XXXXXXX |
| **channel**（*integer*；默认值：**0**） | 用于接收的调制解调器通道。 |
| **keep-max-sms**（*integer*；默认值：**0**） | 将保存的最大消息数。如果设置的值超过 SIM 卡支持的上限，则不会接收新消息。从 RouterOS v6.44.6 开始，已由 `auto-erase` 参数取代 |
| **auto-erase**（*yes \| no*；默认值：**no**） | 自动读取 SIM 卡存储容量。当 `auto-erase=no` 时，如果存储已满，则不会接收新 SMS。设置 `auto-erase=yes` 可自动删除最早收到的 SMS，为新消息释放空间。从 v6.44.6 开始可用 |
| **port**（*string*；默认值：（**unknown**）） | 调制解调器端口（调制解调器只能由一个进程使用“/port> print”） |
| **receive-enabled**（*yes \| no*；默认值：**no**） | 必须开启才能接收消息 |
| **secret**（*string*；默认值：""） *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 密码，必填 |
| **polling**（*yes \| no*；默认值：**no**） | 每 10 秒检查调制解调器是否有新 SMS，而不是仅在收到调制解调器命令后才更新收件箱。从 v7.16 开始可用 |
| **sim-pin**（string；默认值：） *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | SIM 卡的 PIN 码。 |

### 查看已接收消息的基本配置示例 {#basic-example-configuration-to-be-able-to-view-received-messages}

```ros
/tool/sms/set receive-enabled=yes port=lte1

/tool/sms/print 
           status: running
  receive-enabled: yes
             port: lte1
          channel: 0
           secret: 
   allowed-number: 
       auto-erase: no
          sim-pin: 
        last-ussd: 
```

### **Inbox**

**Sub-menu:** `/tool/sms/inbox`

如果已启用读取器，将在此子菜单中看到收到的消息：

Read-only properties:

| 属性 | 说明 |
| :-- | :-- |
| **phone** (*string*) | 发送方的电话号码。 |
| **message** (*string*) | 消息正文 |
| **timestamp** (*time*) | 收到消息的时间。该时间为运营商发送的时间，而非路由器本地时间。 |
| **type** (*string*) | 消息类型 |

### **Syntax**

```ros
 :cmd SECRET script NAME [[ VAR[=VAL] ] ... ]
```

- **SECRET** - 密码
- **NAME** - `/system/script` 中可用的脚本名称
- **VAR** - 将传递给脚本的变量（可通过 VAR 或 VAR=value 传递），以空格分隔。

其他注意事项：

- \*必要时，可将参数放入引号中，如 "VAR"="VAL"。
- \*不支持对值进行转义（VAR="\""）。
- \*不支持合并 SMS，每条 SMS 都将单独处理。
- \* 不支持 16Bit Unicode 消息。
- \* SMS 使用标准 GSM7 字母表解码，因此不能使用其他编码发送，否则会被错误解码。

### **Examples**

#### Wrong

```ros
:cmd script mans_skripts
:cmd slepens script mans skripts
:cmd slepens script mans_skripts var=
:cmd slepens script mans_skripts var= a
:cmd slepens script mans_skripts var=a a
```

#### Right

```ros
:cmd slepens script mans_skripts
:cmd slepens script "mans skripts"
:cmd slepens script mans_skripts var
:cmd slepens script mans_skripts var=a
:cmd slepens script mans_skripts var="a a" 
```

## Debugging

`/tool/sms/send` 命令会记录写入和读取的数据。记录时使用标签 *gsm,debug,write* 和 *gsm,debug,read*。详情请参阅 `/system/logging`。

## 实现细节 {#implementation-details}

使用 *AT+CMGS* 和 *AT+CMGF* 命令。命令执行期间该端口被占用，其他 RouterOS 组件无法同时使用。发送消息的过程可能耗时较长。超时时间为 1 分钟，在初始 AT 命令交互阶段则为 2 秒。
