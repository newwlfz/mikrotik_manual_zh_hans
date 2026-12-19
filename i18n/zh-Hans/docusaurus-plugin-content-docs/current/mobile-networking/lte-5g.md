---
sidebar_key: "mobile-networking/lte-5g"
sidebar_position: 1
title: "LTE/5G"
description: 'This page documents LTE and 5G configuration in MikroTik RouterOS, covering interface setup, APN profiles, LTE settings, and operational modes including MBIM support in RouterOS v7. It includes CLI commands for enabling PPP emulation, managing roaming, and configuring modem parameters like MTU and PIN codes.'
tags:
  - 'lte'
  - '5g'
  - 'apn'
source: https://manual.mikrotik.com/docs/mobile-networking/lte-5g
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T09:45:35.955Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

```ros
Package: system
Optional lte-mipsbe.npk package is only required for SXT 3-7 built-in modem.
```

仅支持 Direct-IP 模式类型的卡。MBIM 支持在 RouterOS v7 版本中提供，MBIM 驱动会自动加载。如果在 RouterOS v6 中无法识别调制解调器，请先在 v7 版本中测试，再请求 RouterOS v6 的支持。

要通过 PPP 接口而非 LTE 接口进行访问，请使用 `/interface/lte/settings/set mode=serial` CLI 命令将运行模式改为“serial”，然后重启设备。请注意，使用 PPP 仿真模式时，吞吐速度可能不如使用 LTE 接口仿真类型。

:::warning
在 RouterOS v7 中，`ignore-direct-modem` 参数已重命名为 `mode`，并移至 `/interface/lte/settings` 菜单。
:::

## LTE Client

**Sub-menu:** `/interface/lte`

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **allow-roaming** (*yes \| no*；默认值：**no**) | 启用数据漫游，以连接其他国家/地区的数据提供商。并非所有 LTE 调制解调器都支持此功能。某些不完全支持此功能的调制解调器在 `allow-roaming` 设为 `no` 时会连接到网络，但不会建立 IP 数据连接。 |
| **apn-profile** (*string*；默认值：**default**) | 此接口使用的 APN 配置文件（已弃用的旧值 "apn-profiles" 仍可用于单个 APN 配置；多 APN 请参阅 [Multi APN](/docs/mobile-networking/lte-5g#multi-apn) 章节）|
| **band** (*integer list*；默认值：**""**) | 通信中使用的 LTE 频段 `LTE Bands and bandwidths` |
| **nr-band** (*integer list*；默认值：**""**) | 通信中使用的 5G NR 频段 `5G NR Bands and bandwidths` |
| **comment** (*string*；默认值：**""**) | 项目的描述性名称 |
| **disabled** (*yes \| no*；默认值：**no**) | 接口是否被禁用。默认启用。 |
| **modem-init** (*string*；默认值：**""**) | 调制解调器初始化字符串（在调制解调器启动时执行的 AT 命令） |
| **mtu** (*integer \| auto*；默认值：**1500**) | 最大传输单元。LTE 接口在不进行数据包分片的情况下能够发送的最大数据包大小。<ul><li>auto - 对于支持此功能的调制解调器（MBIM 调制解调器），使用网络通告的 MTU。其他调制解调器将回退到默认值（1500）。</li></ul> |
| **name** (*string*；默认值：**""**) | 接口的描述性名称。 |
| **network-mode** (*3g \| gsm \| lte \| 5g*) | 选择/强制 LTE 接口使用的 RAT 模式。要使 5G NSA 正常工作，必须同时选择 `lte` 和 `5g` 网络模式！仅选择 `5g` 只能连接到 5G SA。 |
| **operator** (*integer*；默认值：**""**) | 用于将设备锁定到特定运营商。锁定使用完整的 PLMN 号码，由 MCC+MNC 组成。[PLMN 代码](https://en.wikipedia.org/wiki/Public_land_mobile_network) |
| **pin** (*integer*；默认值：**""**) *[敏感](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | SIM 卡的 PIN 码。 |
| **sms-protocol** (*at \| auto \| mbim*) | SMS 功能。**mbim**：使用 MBIM 驱动程序。**at**：使用 AT 命令。**auto**：根据调制解调器选择合适的选项。 |

### APN profiles

所有与网络相关的设置均在配置文件下

**Sub-menu:** `/interface/lte/apn`

| 属性 | 说明 |
| :-- | :-- |
| **add-default-route**（*yes \| no*） | 是否添加默认路由，以通过 LTE 接口转发所有流量。 |
| **apn**（*string*） | 服务提供商的接入点名称 |
| **authentication**（*pap \| chap \| none*；默认：**none**） | 允许用于认证的协议 |
| **default-route-distance**（*integer*；默认：**2**） | 设置应用于自动创建的默认路由的距离值（如果同时选择了 add-default-route）。默认情况下，LTE 路由的距离为 2，以便优先使用有线路由而非 LTE |
| **ip-type**（*auto \| ipv4 \| ipv4-ipv6 \| ipv6*；默认：auto） | 请求的 PDN 类型 |
| **ipv6-interface**（；默认：） | 用于通告 IPv6 前缀的接口 |
| **name**（*string*；默认：） | APN 配置文件名称 |
| **number**（*integer*；默认：） | APN 配置文件编号 |
| **passthrough-interface**（；默认：） | 用于透传 IP 配置的接口（激活透传） |
| **passthrough-mac**（*MAC*；默认：**auto**） | 如果设置为 auto，则从第一个数据包中学习 MAC 地址 |
| **passthrough-subnet-selection**（*auto / p2p*；默认：**auto**） | “auto”会选择可用于透传接口的最小子网。“p2p”会将透传接口的子网设置为 /32，并从 10.177.0.0/16 范围中选择网关地址。网关地址保持不变，直到 apn 配置发生更改。 |
| **password**（*string*；默认：） *[sensitive](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters)* | 任一认证协议处于活动状态时使用的密码 |
| **use-network-apn**（*yes \| no*；默认：**yes**） | 该参数从 RouterOS v7 开始可用，且仅用于 MBIM 调制解调器。如果设置为 yes，则使用网络提供的 APN。 |
| **use-peer-dns**（*yes \| no*；默认：**yes**） | 如果设置为 yes，则使用从 LTE 接口接收的 DNS |
| **user**（*string*） | 任一认证协议处于活动状态时使用的用户名 |

### LTE settings

LTE 及路由器特定的 LTE 设置。该菜单从 RouterOS v7 开始可用。

**Sub-menu:** `/interface/lte/settings`

| 属性 | 描述 |
| :-- | :-- |
| **mode** (*auto \| mbim \| serial* / *user*；*默认：**auto***) | 工作模式设置。<br/><ul><li>auto - 自动选择工作模式。</li><li>serial - 仅提供串口</li><li>mbim - 如果可行，将调制解调器切换为 MBIM 模式</li><li>user - 操作系统不会尝试自动切换调制解调器模式。（从 RouterOS 7.16 开始可用）</li></ul> |
| **firmware-path** (*string*) | 主机操作系统中的固件路径。[调制解调器 gobi 固件](/docs/mobile-networking/lte-5g#modem-fotadfota-downloads) |
| **external-antenna** (*auto \| both \| div \| main \| none*；默认：**auto**) | 该设置仅适用于 "Chateau" 路由器，Chateau 5G 版本除外。 <ul><li>auto - 测量内部和外部天线上的信号电平，并选择信号最佳（RSRP）的天线。</li><li>both - 两个天线均设置为外部</li><li>div - 分集天线设置为外部</li><li>main - 主天线设置为外部</li><li>none - 未选择外部天线（使用内部天线） </li></ul> |
| **external-antenna-selected** () | 该设置仅适用于 "Chateau" 路由器，Chateau 5G 版本除外。当 "**external-antenna**" 设置为 "auto" 时，显示当前选择的天线 |
| **sim-slot** () | 该设置适用于具有可切换 SIM 卡槽的路由器（LtAP、LtAP mini、SXT）。选择选项因产品而异。在具有硬连线 SIM 卡槽的设备上不可用，例如 LtAP-5HaxT2HaxD&EG120K-EA，此类设备请使用 **sim-link**。 |
| **sim-link** (*esim-disconnected \| esim-to-expansion \| esim-to-onboard*；默认：**esim-disconnected**) | 仅在板载 eSIM 芯片可连接到多个卡槽的设备上可用，例如 LtAP-5HaxT2HaxD&amp;EG120K-EA。选择板载 eSIM 所连接的卡槽。 <ul><li>esim-disconnected - eSIM 未连接到任何卡槽。</li><li>esim-to-onboard - eSIM 连接到板载调制解调器。</li><li>esim-to-expansion - eSIM 连接到安装在扩展（miniPCIe）卡槽中的调制解调器。</li></ul> |
| **esim-channel** (*auto \| at;* 默认：*auto*)  | 用于 esim 管理的控制通道 |
| **link-recovery-timer** (*integer* 默认：*120* 范围：*120..4294967295*)  | 时间（秒），超过该时间后，如果 lte 接口未进入 (R)running 状态，将重新配置该接口 |

### LTE eSIM

```ros
RouterOS version: 7.18+
```

[MikroTips: How to activate your eSIM for the first time!](https://www.youtube.com/watch?v=v0WtU1xBB-Q)

本菜单包含与 eSIM（[嵌入式用户识别模块](http://en.wikipedia.org/wiki/ESIM)）配置和管理相关的命令，这些命令使用 RouterOS 内置的 LPA（eSIM [本地配置文件助理](http://en.wikipedia.org/wiki/Remote_SIM_provisioning)）。

单个 eSIM 芯片可以存储多个 eSIM 配置文件，最大配置文件数量取决于所使用的 eSIM 芯片。

RouterOS LPA supports:

- 固件支持 SIM 底层访问命令（AT+CCHO；AT+CCHC；AT+CGLA）的 AT 调制解调器。
- 固件支持 SIM 底层访问服务的 MBIM 调制解调器（UUID\_SERVICE\_MS\_UICC）。

其他要求：

- SIM 卡规格的 eSIM（物理 eSIM）插入 RouterBoard 的 SIM 插槽。
- eSIM/eUICC 位于调制解调器上（焊接芯片），且调制解调器已设置为使用该插槽。
- 在配置和删除 eSIM 芯片上的 SIM 配置文件期间，需要连接到 eSIM SIM 配置文件提供商 SM-DP+ 配置服务器（连接时，可使用另一个 eSIM 配置文件或另一个 WAN 接口）。
- 仅在活动插槽为 eSIM 时，才能配置 eSIM。
- 某些设备具有多个 SIM 插槽，要使用 eSIM，需要使用命令 “/interface/lte/settings/set sim-slot=esim” 切换插槽。
- 某些设备具有硬连线的 SIM 卡插槽，但板载 eSIM 芯片可以连接到不同插槽，例如 LtAP-5HaxT2HaxD&EG120K-EA。在这些设备上没有 **sim-slot** 选择，请改用 **sim-link** 设置。

可使用命令 `/interface/lte/esim/esim-id [find /interface/lte]` 检查调制解调器是否支持 SIM 底层访问命令以及是否存在 eSIM。

在 LtAP-5HaxT2HaxD&EG120K-EA 上，板载 eSIM 芯片既可以连接到焊接的 EG120K-EA 调制解调器，也可以连接到安装在 miniPCIe 扩展槽中的调制解调器。使用 **sim-link** 选择连接：

```ros
/interface/lte/settings/set sim-link=esim-to-onboard
/interface/lte/settings/set sim-link=esim-to-expansion
```

使用 **sim-link** `esim-disconnected` 可使 eSIM 不连接到任何插槽。

如果使用内置 eSIM 芯片的第三方调制解调器，请参阅调制解调器手册，了解选择 eSIM 卡槽所需的 AT 命令（AT!UIMS；AT+QUIMSLOT 等）。

**Commands**

| Property | Description |
| :-- | :-- |
| **deactivate** | Deactivate (disable) eSIM profile. <br/><br/><code>/interface/lte/esim/deactivate number=0</code><br/> |
| **activate** | Activate (enable) eSIM profile. <br/><br/><code>/interface/lte/esim/activate number=0</code><br/> |
| **delete** | Permanently delete eSIM profile from the eSIM card. <br/><br/><code>/interface/lte/esim/delete number=0</code><br/> |
| **print** | List the eSIM profiles installed on the eSIM <br/><br/><code>/interface/lte/esim/print</code> |
| **provision** | Provision new eSIM profile. The command takes four parameters: <br/><ul><li><strong>interface</strong> - the interface for which the eSIM profile will be enabled.</li><li><strong>matching-id</strong> - an activation code token. Example: matching-id=ABCD10EFGHI5KL6M</li><li><strong>sm-dp-plus</strong> - SM-DP+ server hostname</li><li><strong>confirmation-code </strong>- confirmation code (a one-time password that is required in some cases)</li><li><strong>activate</strong> - Activate the newly created profile after it is provisioned (yes&#124;no; default: <em>yes</em>) [<em>Available starting from 7.20beta6 version. Before 7.20beta6, profiles do not get activated by default after provisioning.</em>]</li><li><strong>force-confirmation</strong> - if set to <strong>yes</strong>, the command does not wait for user confirmation and automatically accepts the profile provision (yes&#124;no; default: <em>no</em>)</li></ul> Example eSIM LPA string decoded from QR: <strong>LPA:1$server.example.io$ABCD10EFGHI5KL6M</strong><br/><br/><code>/interface/lte/esim/provision interface=lte1 sm-dp-plus=server.example.io matching-id=ABCD10EFGHI5KL6M</code> |
| **esim-id** | Query the eSIM ID. The command takes one parameter: <br/><ul><li><strong>interface</strong> - select the interface for which to query the eSIM ID.</li></ul><br/><br/><code>/interface/lte/esim/esim-id interface=lte1 eid: 8903302342630000000004181FFFFFFF</code><br/> |
| **set-nickname** | Set a nickname for an eSIM profile. <br/><br/><code>/interface/lte/esim/set-nickname number=0 nickname=nickname1</code><br/> |
| **refresh-profile-list** | Re-query the eSIM profile list. The command takes one parameter: <br/><ul><li><strong>interface</strong> - Select an interface for which the eSIM profiles will be re-queried.</li></ul> |

#### 内置 eSIM 芯片的设备（MikroTik Connectivity） {#devices-with-built-in-esim-chip-mikrotik-connectivity}

:::info
这些设备预装了 MikroTik Connectivity eSIM 配置文件。
https://mikrotik.com/connectivity
:::

| Device Model | Modem |
| :-- | :-- |
| S53UG+5HaxD2HaxD-TC&RG650E-EU | RG650E-EU |
| ATLGM&RG520F-EU | RG520F-EU |
| LAMPGM&RG520F-EU | RG520F-EU |
| EC25-EU&KNe | EC25-EU |
| EG25-G&KNe | EG25-G|
| EC25-EU&SXTsq | EC25-EU |
| EG25-G&SXTsq | EG25-G|

#### Modem eSIM 管理支持表 {#modem-esim-management-support-table}

:::note
\* 这些调制解调器未内置 eSIM。它们需要外部 eSIM 芯片。例如，实体 eSIM 卡（采用标准 SIM 外形规格的 eSIM）。
:::

| Modem | Support | Comment |
| :-- | :-- | :-- |
| EC200A-EU | yes\* |  |
| EG06-A | yes\* |  |
| EG18-EA | yes\* |  |
| EG12-EA | yes\* |  |
| EG120K-EA | yes\* |  |
| RG520F-EU | yes\* |  |
| EP06-A | yes\* |  |
| RG502Q-EA | yes\* |  |
| FG621-EA | yes\* | Can't manage empty eSIM (no profiles) |
| R11e-LTE6 | yes\* | Starting from firmware revision R11e-LTE6\_V039 |
| R11e-LTE-US | no |  |
| R11e-4G | no |  |
| R11e-LTE | no |  |

### Scanner

可通过 `/interface/lte/scan` 命令扫描 LTE 接口。示例：

```ros
[admin@MikroTik] > /interface/lte/scan duration=60 number=0
Columns: OPERATOR, MCC-MNC, RSSI, RSRP, RSRQ
OPERATOR  MCC-MNC  RSSI    RSRP    RSRQ
LMT         24701  -36dBm  -63dBm  -7dB
```

可用属性：

| 属性 | 描述 |
| :-- | :-- |
| **duration** (*integer*) | 扫描持续时间（秒） |
| **freeze-frame-interval** (*integer*) | 数据打印之间的时间间隔 |
| **number** (*integer*) | 接口编号或名称 |

### 监控 LTE 详细信息 {#monitoring-lte-details}

你可以使用 CLI 命令 `/interface/lte/monitor` 监控 LTE 接口参数。该命令同时返回小区级数据（例如运营商、小区 ID、信号信息）和调制解调器元数据（固件、型号、SIM 标识符）。

```ros
[admin@MikroTik] > /interface/lte/monitor lte1
            status: connected
             model: EG18-EA
          revision: EG18EAPAR01A12M4G
  current-operator: LMT
    current-cellid: 3103242
            enb-id: 12122
         sector-id: 10
        phy-cellid: 480
        data-class: LTE
    session-uptime: 15m54s
              imei: 86981604098XXXX
              imsi: 24701060267XXXX
              iccid: 8937101122102057XXXX
      primary-band: B3@20Mhz earfcn: 1300 phy-cellid: 480
     dl-modulation: qpsk
               cqi: 7
                ri: 2
               mcs: 1
              rssi: -68dBm
              rsrp: -97dBm
              rsrq: -9dB
              sinr: 6dB
```

### LTE 接口功能 {#lte-interface-capabilities}

你可以使用 `/interface/lte/show-capabilities` CLI 命令检查 LTE 接口能力。

#### 示例输出 {#example-output}

```ros
[admin@MikroTik] > interface/lte/show-capabilities lte1
  modem-bus-location: 2-1
           cell-scan: yes
        network-scan: yes
     roaming-barring: yes
  apn-address-family: IPv4,IPv6
       max-apn-count: 8
           rat-modes: 3g,lte,5g
      band-selection: yes
           lte-bands: 1,3,5,7,8,20,28,32,38,40,41,42,43
            nr-bands: 1,3,5,7,8,20,28,38,40,41,75,76,77,78
         passthrough: yes
     firmware-update: yes
   lte-attach-config: yes
             at-chat: yes
    framed-route-apn: any
```

| 功能 | 说明 |
|------------|-------------|
| **modem-bus-location** | LTE 调制解调器所连接的物理 USB 总线 |
| **cell-scan** | 支持 `interface/lte/cell-monitor` 命令 |
| **network-scan** | 支持 `interface/lte/scan` 命令 |
| **roaming-barring** | 支持漫游禁止 |
| **apn-address-family** | 支持的 IP 地址族（IPv4、IPv6） |
| **max-apn-count** | 可同时激活的 APN 配置文件最大数量 |
| **rat-modes** | 支持的无线接入技术（GSM、3G、LTE、5G） |
| **band-selection** | 支持 LTE/5G 频段设置命令 |
| **lte-bands** | 调制解调器支持的 LTE 频段列表 |
| **nr-bands** | 调制解调器支持的 5G 频段列表 |
| **passthrough** | 支持 LTE 直通 |
| **firmware-update** | 支持 `interface/lte/firmware-upgrade` |
| **lte-attach-config** | 支持 LTE 附着 APN 配置（设置与已配置相同的 APN） |
| **at-chat** | 支持 `interface/lte/at-chat` |
| **framed-route-apn** | 在多 APN 配置中，哪个 APN 支持帧路由（后置路由） |

### 调制解调器固件升级命令 {#modem-firmware-upgrade-command}

该命令用于在支持的 MikroTik 调制解调器有可用更新时，检查并升级调制解调器固件。

检查并安装固件更新需要可用的互联网连接；视调制解调器而定，可通过任意 RouterOS 接口或调制解调器接口（FOTA）提供互联网连接。各调制解调器支持的连接方式请见下表。

| Arguments / Properties | Description |
| :-- | :-- |
| **upgrade** (*yes \| no; Default: **no***) | Set command execution mode: <br/><ul><li><em>no</em> - displays current modem firmware version and shows latest available firmware version</li><li><em>yes</em> - performs firmware installation</li></ul> |
| <strong>update-channel</strong> (<em>stable &#124; testing</em>; Default: <strong>stable</strong>) <br/> | Sets which firmware update channel is used: <br/><ul><li><em>stable</em> - firmware version for general use</li><li><em>testing</em> - early access/testing channel where modem firmware is published before releasing it in the stable channel</li></ul> Feature available from v7.17beta2. |
| **firmware-file** (*string*; Default:"" ) | Allows the user to override firmware update source and perform an upgrade from a custom location (file, url) in environments where upgrade using an internet connection to MikroTik upgrade servers is not a viable option, eg private networks etc. |

:::warning
在尝试升级 LTE 调制解调器固件之前，请先将 RouterOS 版本升级到最新版本 [如何升级 RouterOS](/docs/getting-started/installation-and-upgrade/upgrade)
:::

#### 支持固件更新且需要连接的调制解调器 {#modems-with-firmware-update-support-and-connectivity-required}

使用命令 ***`/interface/lte/monitor [find]` once*** 获取返回的属性“model”，以识别已安装的调制解调器型号。

| 调制解调器 | 连接 MikroTik 升级服务器所需的连接方式 |
| :-- | :-- |
| <strong>EC200A-EU</strong><br/> R11eL-EC200A-EU | 使用调制解调器的 LTE 接口，或使用任意 RouterOS 接口（7.18beta1+） |
| **EG06-A** | 使用任意 RouterOS 接口 |
| **EP06-A** | 使用任意 RouterOS 接口 |
| **EG12-EA** | 使用任意 RouterOS 接口 |
| **EG18-EA** | 使用任意 RouterOS 接口 |
| <strong>FG621-EA</strong><br/> R11eL-FG621-EA | 使用任意 RouterOS 接口 |
| **R11-LTE** | 使用调制解调器的 LTE 接口 |
| **R11e-4G** | 使用任意 RouterOS 接口 |
| **R11e-LTE6** | 使用任意 RouterOS 接口 |
| **RG502Q-EA** | 使用任意 RouterOS 接口 |
| **RG520F-EU** | 使用任意 RouterOS 接口 |

#### 调制解调器固件升级命令示例 {#modem-firmware-upgrade-command-examples}

检查是否有可用的新固件更新

```ros
[admin@D53G] > /interface/lte/firmware-upgrade lte1
  installed: EG12EAPAR01A13M4G_02.001.02.001
     latest: EG12EAPAR01A15M4G_01.201.01.201
```

在早期访问/测试通道中检查是否有可用的新固件更新

```ros
[admin@D53G] > /interface/lte/firmware-upgrade lte1 update-channel=testing
  installed: EG12EAPAR01A15M4G_01.201.01.201
     latest: EG12EAPAR01A15M4G_01.203.01.203
```

安装最新固件

```ros
[admin@D53G] > /interface/lte/firmware-upgrade lte1 upgrade=yes
```

从早期访问/测试通道安装最新固件

```ros
[admin@D53G] > /interface/lte/firmware-upgrade lte1 upgrade=yes update-channel=testing
```

从自定义位置（文件或 HTTP URL）执行固件升级。
执行 `firmware-upgrade` 命令前，接口必须处于 R（running）或 X（disabled）状态。

```ros
[admin@D53G] > /interface/lte/firmware-upgrade lte1 firmware-file=R11e-LTE6_V039_image upgrade=yes

[admin@D53G] > /interface/lte/firmware-upgrade lte1 firmware-file=http://firmwareserver.com/R11e-LTE6_V039_image upgrade=yes
```

#### Modem FOTA/DFOTA 下载 {#modem-fotadfota-downloads}

以下为调制解调器的全部最新固件版本：
https://box.mikrotik.com/d/bfa49081454e4da1972d/

这些 FOTA 文件可用于离线更新，也可用于无法访问 MikroTik 升级服务器进行标准调制解调器固件升级的环境。

:::warning
在尝试升级 LTE 调制解调器固件之前，请先将 RouterOS 升级到最新版本。[如何升级 RouterOS](/docs/getting-started/installation-and-upgrade/upgrade)

LTE 调制解调器在设计上会尽可能拒绝不兼容的 FOTA/DFOTA 固件包。但是，手动升级固件始终存在风险。安装错误的固件镜像可能导致调制解调器故障、功能丢失或永久损坏，甚至可能需要更换调制解调器。

请勿中断升级过程。在写入固件期间，断电、设备重启、调制解调器复位或任何其他中断都可能使调制解调器进入无法恢复的状态。

用户有责任确认固件文件适用于所升级的确切调制解调器型号和硬件版本，并确保在整个升级过程中电源稳定。对于因刷写错误固件文件或中断固件升级过程而导致的任何损坏、功能丢失或其他问题，MikroTik 不承担责任。
:::

##### FOTA modems

FOTA（Firmware Over-The-Air，空中固件升级）。这些调制解调器没有按源版本划分的子文件夹。可从任意当前固件版本安装最新的调制解调器固件。

| 调制解调器型号 | 说明 |
|---|---|
| R11e-LTE | 调制解调器通过其 LTE 连接自行下载固件（FOTA）。无法离线升级；如果您的环境中无法访问 MikroTik 升级服务器，可将固件托管在调制解调器可访问的某个 HTTP 服务器上，并通过这种方式升级固件 |
| R11e-LTE6 | - |
| R11l-LTE7 | - |
| R11e-4G | - |
| EC25-EU | 调制解调器固件以 NPK 软件包形式安装 |
| EG25-G | 调制解调器固件以 NPK 软件包形式安装 |
| SXT-LTE | 仅单一产品：RBSXTLTE3-7。调制解调器固件以 NPK 软件包形式安装 |

##### DFOTA modems

DFOTA（Delta Firmware Over-The-Air，增量空中固件升级）。这些调制解调器具有按版本划分的子文件夹 `modem/<model>/<currentVersion>/<targetVersion>_image`，其中 targetVersion 是从当前固件版本可用的最新升级版本。如果当前固件版本较旧，可能需要多步升级。

| Modem model | Note |
|---|---|
| EC200A-EU | Supports Offline DFOTA upgrade with the latest RouterOS v7 versions. In older versions the modem downloads the firmware itself over its LTE connection |
| EP06-A | - |
| EG06-A | - |
| EG12-EA | - |
| EG18-EA | - |
| EG120K-EA | - |
| RG502Q-EA | - |
| RG520F-EU | - |
| RG520F-EUX | Special modem FW version for ATL 5G R16 (ATLGM&RG520F-EU) |
| RG650E-EU | This modem uses an A/B System Update mechanism instead of DFOTA. As the complete firmware image is written to the inactive system partition, the firmware package is significantly larger than a typical DFOTA package |
| FG621-EA | - |
| BG77 | PPP serial modem. `/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=yes firmware-file=` |
| BG770A | PPP serial modem. `/interface/ppp-client/firmware-upgrade ppp-out1 upgrade=yes firmware-file=` |

### 用户 at-chat 命令 {#user-at-chat-command}

可以使用 `/interface/lte/at-chat` 命令向 LTE 接口发送用户定义的“at-chat”命令。

```ros
[admin@MikroTik] > /interface/lte/at-chat lte1 input="AT"
  output: OK
```

还可以在命令中使用“wait”参数 *wait=yes*，使“at-chat”等待 5 秒并返回全部输出，而不是仅返回首次接收到的数据。这对于某些返回多行输出或大量数据的命令很有用。

```ros
[admin@MikroTik] > /interface/lte/at-chat lte1 input="at+qcfg=?"
  output:

[admin@MikroTik] > /interface/lte/at-chat lte1 input="at+qcfg=?" wait=yes
  output: +QCFG: "rrc",(0-5)
          +QCFG: "hsdpacat",(6,8,10-24)
          +QCFG: "hsupacat",(5,6)
          +QCFG: "pdp/duplicatechk",(0,1)
          +QCFG: "risignaltype",("respective","physical")
          +QCFG: "lte/bandprior",(1-43),(1-43),(1-43)
          +QCFG: "volte_disable",(0,1)
          +QCFG: "diversity/config",(4,6),(1-4),(0)
          +QCFG: "div_test_mode",(0,1)
          +QCFG: "usbspeed",("20","30")
          +QCFG: "data_interface",(0,1),(0,1)
          +QCFG: "pcie/mode",(0,1)
          +QCFG: "pcie_mbim",(0,1)
          +QCFG: "sms_control",(0,1),(0,1)
          +QCFG: "call_control",(0,1),(0,1)
          +QCFG: "usb/maxpower",(0-900)
          +QCFG: "efratctl",(0,1)
          +QCFG: "netmaskset",(0,1)[,<netmask>]
          +QCFG: "mmwave",ant_chip,ant_type
          +QCFG: "gatewayset",(0,1)[,<gateway>]
          +QCFG: "clat",(0,1),(0,1),<prefix>,(0,32,40,48,56,64,96),<fqdn>,(0,1),(0,1,2,4,8),(0,1),(0,1),(0,1,2),(0,1,2)
          +QCFG: "usage/apmem"
          +QCFG: "enable_gea1"[,(0,1)]
          +QCFG: "dhcppktfltr",(0,1)
          OK
```

也可以在脚本中使用“at-chat”函数，并将命令输出赋值给变量。

```ros
[admin@MikroTik] > :global "lte_command" [/interface/lte/at-chat lte1 input="AT+CEREG?" as-value ]
[admin@MikroTik] > :put $"lte_command"
output=+CEREG: 0,1
OK
```

## 快速设置示例 {#quick-setup-example}

从网络设置开始：在 LTE apn profile 下添加新的连接参数（由网络运营商提供）：

```ros
/interface/lte/apn/add name=profile1 apn=phoneprovider.net authentication=chap password=web user=web
```

为 LTE 连接选择新建的 profile：

```ros
/interface/lte/set [find] apn-profile=profile1
```

LTE 接口应显示 running (R) 标志：

```ros
[admin@MikroTik] > /interface/lte/print
Flags: X - disabled, R - running
0 R name="lte1" mtu=1500 mac-address=AA:AA:AA:AA:AA:AA
```

如有需要，为 LTE 接口添加 NAT Masquerade，以便本地网络能够访问互联网：

```ros
/ip/firewall/nat/add action=masquerade chain=srcnat out-interface=lte1
```

添加接口后，可使用 “info” 命令查看客户端获取了哪些参数（返回的参数取决于 LTE 硬件设备）：

```ros
[admin@MikroTik] > /interface/lte/monitor lte1
            status: connected
             model: EG18-EA
          revision: EG18EAPAR01A12M4G
  current-operator: LMT
    current-cellid: 3103242
            enb-id: 12122
         sector-id: 10
        phy-cellid: 480
        data-class: LTE
    session-uptime: 15m54s
              imei: 86981604098XXXX
              imsi: 24701060267XXXX
              iccid: 8937101122102057XXXX
      primary-band: B3@20Mhz earfcn: 1300 phy-cellid: 480
     dl-modulation: qpsk
               cqi: 7
                ri: 2
               mcs: 1
              rssi: -68dBm
              rsrp: -97dBm
              rsrq: -9dB
              sinr: 6dB
```

## Multi APN

部分 LTE 调制解调器支持多个同时进行的 APN 连接。每个连接都会获得自己的 IP 配置，而在 RouterOS 中，每个额外连接都会作为单独的 **APN 从属 LTE 接口** 呈现，并绑定到物理调制解调器接口（`master`）。

### 能力检查 {#capability-check}

配置多个 APN 之前，请确认调制解调器支持此功能：

```ros
[admin@MikroTik] > /interface/lte/show-capabilities lte1
            ...
       max-apn-count: 8
    framed-route-apn: any
```

| Capability | Description |
| :-- | :-- |
| **max-apn-count** | Maximum number of APN connections that can be active simultaneously. Multi APN is only available when this value is greater than `1` |
| **framed-route-apn** | Which APN supports framed routing (routing behind) in a multi APN setup |

### 配置 {#configuration}

要为每个额外的 APN 创建新的 LTE 从接口，并将其附加到物理 LTE 接口（主接口）：

```ros
/interface/lte/add apn-profile=default master=lte1
```

| 属性 | 描述 |
| :-- | :-- |
| **name** | 新从接口的描述性名称（可选参数，默认会根据所设置的 APN 配置文件创建新名称） |
| **apn-profile** | 用于额外连接的 APN 配置文件 |
| **master** | 调制解调器所连接的物理 LTE 接口（例如 `lte1`） |

从接口的行为与普通 LTE 接口相同：它拥有自己的 IP 配置，并且可以独立于主接口用于路由、防火墙和 NAT 规则。

### 示例：三个同时使用的 APN {#example-three-simultaneous-apns}

假设路由器当前为默认配置，仅存在默认 APN 配置文件以及 1 个 lte 接口：

```ros
[admin@MikroTik] > interface/lte/apn/print
Flags: * - DEFAULT
Columns: NAME, APN, IP-TYPE, ADD-DEFAULT-ROUTE, DEFAULT-ROUTE-DISTANCE
#   NAME     APN       IP-TYPE  ADD-DEFAULT-ROUTE  DEFAULT-ROUTE-DISTANCE
0 * default  internet  auto     yes                                     2

[admin@MikroTik] > interface/lte/print
Flags: R - RUNNING
Columns: NAME, MTU, NETWORK-MODE, APN-PROFILE
#   NAME   MTU  NETWORK-MODE  APN-PROFILE
0 R lte1  1500  3g            default
                lte
                5g
```

首先添加新的 APN 配置文件：

```ros
[admin@MikroTik] > /interface/lte/apn add apn=internet2
[admin@MikroTik] > /interface/lte/apn add apn=internet3
```

然后使用之前添加的 APN 配置文件添加新的从属 APN 接口：

```ros
[admin@MikroTik] > /interface/lte/add apn-profile=internet2 master=lte1
[admin@MikroTik] > /interface/lte/add apn-profile=internet3 master=lte1
```

```ros
[admin@D53G] > interface/lte/print
Flags: R - RUNNING
Columns: NAME, MASTER, MTU, NETWORK-MODE, APN-PROFILE
#   NAME              MASTER   MTU  NETWORK-MODE  APN-PROFILE
0 R lte1                      1500  3g            default
                                    lte
                                    5g
1 R lte1.1.internet2  lte1    1500                internet2
2 R lte1.2.internet3  lte1    1500                internet3
```

### 移除从属 APN 接口 {#removing-slave-apn-interfaces}

与添加新的从属 APN 接口相同，也可以使用 `remove` 命令移除它们。使用 3 个或更多 APN 接口时，只能从最后添加的接口开始移除，因此在这种情况下为 `lte1.2.internet3` 或 `numbers=2`。尝试移除不是最后一个的接口将报错。在 2 个 APN 的设置中只有一个从属接口，因此不存在此问题，但在 3 个及更多 APN 的设置中请牢记这一点。

```ros
[admin@MikroTik] > interface/lte/remove lte1.1.internet2
failure: only the last slave apn interface can be removed

[admin@MikroTik] > /interface/lte/remove lte1.2.internet3

[admin@MikroTik] > interface/lte/print
Flags: R - RUNNING
Columns: NAME, MASTER, MTU, NETWORK-MODE, APN-PROFILE
#   NAME              MASTER   MTU  NETWORK-MODE  APN-PROFILE
0 R lte1                      1500  3g            default
                                    lte
                                    5g
1 R lte1.1.internet2  lte1    1500                internet2
```

### 与之前方法的变更 {#changes-from-the-previous-method}

在 7.26beta1 版本之前，多个 APN 是通过使用 `apn-profiles` 参数将多个 APN 配置文件附加到单个 LTE 接口来配置的，这会创建动态从属接口：

```ros
/interface/lte/apn/add name=apn1 apn=provider1
/interface/lte/apn/add name=apn2 apn=provider2
/interface/lte/set lte1 apn-profiles=apn1,apn2
```

:::note
**弃用：** 从 RouterOS 7.26 开始，`apn-profiles` 参数已弃用。它仍接受单个 APN 值，但将在未来版本中移除——新配置请使用 `apn-profile`。

**配置转换：** 从旧的多 APN 配置升级时，会自动转换为新的添加/移除方法；降级时则会转换回动态方式。
:::

## 直通示例 {#passthrough-example}

部分 LTE 接口支持 LTE Passthrough 功能，此时 IP 配置直接应用于客户端设备。在这种情况下，调制解调器固件负责 IP 配置，路由器仅用于配置调制解调器设置：APN、Network Technologies 和 IP-Type。在此配置中，路由器不会从调制解调器获取 IP 配置。如果调制解调器支持，LTE Passthrough 调制解调器可同时传递 IPv4 和 IPv6 地址。部分调制解调器支持多个 APN，可将每个 APN 的流量传递到指定的路由器接口。

Passthrough 仅对一台主机生效。路由器会自动检测首个接收到的数据包的 MAC 地址，并将其用于 Passthrough。如果网络中存在多台主机，可将 Passthrough 锁定到特定 MAC 地址。在 Passthrough 提供 IP 的网络主机上，也应在该接口上启用 DHCP-Client。请注意，无法通过公共 LTE IP 地址或从 Passthrough 所使用的主机连接到 LTE 路由器。建议为配置目的，在 LTE 路由器与主机之间建立额外连接。例如，在 LTE 路由器与主机之间创建 VLAN 接口。

要启用 Passthrough，需要在 `/interface/lte/apn` 菜单中新建条目，或更改默认条目。

:::warning
并非所有芯片组都支持 passthrough。
检查调制解调器是否支持 passthrough：

```ros
/interface/lte/show-capabilities [find]
```
:::

### 示例 {#examples}

在 ether1 上配置 Passthrough：

```ros
[admin@MikroTik] > /interface/lte/apn/add apn=apn1 passthrough-interface=ether1
[admin@MikroTik] > /interface/lte/set lte1 apn-profile=apn1
```

在 ether1 上为主机 00:0C:42:03:06:AB 配置 Passthrough：

```ros
[admin@MikroTik] > /interface/lte/apn/add apn=apn1 passthrough-interface=ether1 passthrough-mac=00:0C:42:03:06:AB
[admin@MikroTik] > /interface/lte/set lte1 apn-profile=apn1
```

在 ether1 和 ether2 上配置多个 APN：

```ros
[admin@MikroTik] > /interface/lte/apn/add apn=apn1 passthrough-interface=ether1
[admin@MikroTik] > /interface/lte/apn/add apn=apn2 passthrough-interface=ether2
[admin@MikroTik] > /interface/lte/set lte1 apn-profile=apn1,apn2
```

配置多个 APN，为不同接口指定相同的 APN：

```ros
[admin@MikroTik] > /interface/lte/apn/add name=interface1 apn=apn1
[admin@MikroTik] > /interface/lte/apn/add name=interface2 apn=apn1 passthrough-interface=ether1
[admin@MikroTik] > /interface/lte/set lte1 apn-profile=interface1
[admin@MikroTik] > /interface/lte/set lte2 apn-profile=interface2
```

此外，你还可以在同一 passthrough-interface 上手动创建 DHCP Server，从而覆盖默认的动态 DHCP Server 参数/选项。例如，默认的 lease-time 为 1 分钟：

```routeros
[admin@MikroTik] > /ip/dhcp-server/print detail
Flags: D - dynamic; X - disabled, I - invalid
 0 D  name="apn2" interface=ether2 lease-time=1m address-pool=static-only use-radius=no lease-script="" address-lists=""
```

如果要将 lease-time 改为 30 分钟，可以在 passthrough-interface（此处为 ether2）上新建一个 dhcp-server：

```routeros
[admin@MikroTik] > /ip/dhcp-server/add interface=ether2 name=dhcp1 lease-time=30m
[admin@MikroTik] > /ip/dhcp-server/print detail
Flags: D - dynamic; X - disabled, I - invalid
 0    name="dhcp1" interface=ether2 lease-time=30m address-pool=static-only use-radius=no lease-script="" address-lists=""
```

## Dual SIM

### 具有可切换 SIM 卡的板卡 {#boards-with-switchable-sim-slots}

| RouterBoard | Modem slot | SIM slot 1 | SIM slot 2 | Switchable |
| :-- | :-- | :-- | :-- | :-- |
| LtAP | lower | 2 | 3 | Y |
|  | upper | 1 |  | N |
| LtAP mini |  | up | down | Y |
| SXT R |  | a | b | Y |
| ATL 5G |  | sim | esim | Y |

SIM 卡槽切换命令

- RouterOS v7

```ros
/interface/lte/settings/set sim-slot=down
```

- RouterOS v6 after 6.45.1

```ros
/system/routerboard/modem/set sim-slot=down
```

- RouterOS v6 pre 6.45.1:

```ros
/system/routerboard/sim/set sim-slot=down
```

如需更多参考，请参阅板卡框图、快速指南和用户手册。

### 使用示例 {#usage-example}

请访问此链接：[双 SIM 应用](/docs/mobile-networking/dual-sim-application)，查看相关示例：如何根据漫游状态更改 SIM 卡槽，以及如何在接口状态为 down 时借助 RouterOS 脚本和调度器处理。

## 技巧与提示 {#tips-and-tricks}

本段包含有关附加功能和使用场景的信息。

### 使用 Cell 信息查找设备位置 {#find-device-location-using-cell-information}

在使用 R11e-LTE 国际版卡（wAP LTE kit）的设备上，info 命令下会提供一些额外信息。

```text
   current-operator: 24701
                lac: 40
     current-cellid: 2514442
```

| 属性 | 说明 |
| :-- | :-- |
| **current-operator**（*integer*；默认：） | 包含 MCC 和 MNC。例如：current-operator: 24701 分解为：MCC=247 MNC=01 |
| **lac**（*integer*；默认：） | 位置区码（LAC） |
| **current-cellid**（*integer*；默认：） | 小区标识号 |

这些值可用于在数据库中查找位置：[Cell Mapper](http://www.cellmapper.net)

### 使用 Cell lock {#using-cell-lock}

可以将 R11e-LTE、R11e-LTE6 和 R11e-4G 调制解调器及搭载这些调制解调器的设备锁定到指定的 LTE 基站。LTE info 命令提供当前使用的蜂窝基站信息：

```text
         phy-cellid: 384
             earfcn: 1300 (band 3, bandwidth 20Mhz)
```

| 属性 | 描述 |
| :-- | :-- |
| **phy-cellid** (*integer*；默认值：) | 当前使用的蜂窝基站的物理小区标识（PCI）。 |
| **earfcn** (*integer*；默认值：) | 绝对射频信道号 |

基站的确切位置、可用频段及其他信息可从移动运营商处获取，也可使用在线服务查询：

[CellMapper](https://www.cellmapper.net/map)

利用获取到的这些变量，可以按当前格式向调制解调器发送 AT 命令，以锁定到该基站：

**适用于 R11e-LTE 和 R11e-LTE6**

```text
AT*Cell=<mode>,<NetworkMode>,<band>,<EARFCN>,<PCI>

where

<mode> :
0 – Cell/Frequency disabled
1 – Frequency lock enabled
2 – Cell lock enabled

<NetworkMode>
0 – GSM
1 – UMTS_TD
2 – UMTS_WB
3 – LTE

<band>
Not in use, leave this blank

<EARFCN>
earfcn from lte info

<PCI>
phy-cellid from lte info
```

要将调制解调器锁定到先前使用的基站，可使用 at-chat：

```ros
/interface/lte/at-chat lte1 input="AT*Cell=2,3,,1300,384"
```

对于 R11e-LTE，所有已设置的锁定都会在重启或调制解调器复位后丢失。也可以从“cell-monitor”获取小区数据。

对于 R11e-LTE6，小区锁定仅适用于主频段。如果同一频段上有多个信道，并且希望将其锁定到特定的 earfcn，这会很有用。注意，小区锁定并不针对特定频段；对于 ca-band，它还可以使用其他频段，除非使用频段锁定。

使用小区锁定将主频段设置为 earfcn 1300，并将第二个信道用于 ca-band：

```ros
/interface/lte/at-chat lte1 input="AT*Cell=2,3,,1300,138"
```

现在，主信道使用 earfcn：1300：

```text
         primary-band: B3@20Mhz earfcn: 1300 phy-cellid: 138
              ca-band: B3@5Mhz earfcn: 1417 phy-cellid: 138
```

也可以反过来设置：

```ros
/interface/lte/at-chat lte1 input="AT*Cell=2,3,,1417,138"
```

现在主信道使用 earfcn 1417：

```text
         primary-band: B3@5Mhz earfcn: 1417 phy-cellid: 138
              ca-band: B3@20Mhz earfcn: 1300 phy-cellid: 138
```

对于 R11e-LTE6 调制解调器，重启或调制解调器复位后，小区锁定信息不会丢失。要移除小区锁定，请使用 at-chat 命令：

```ros
/interface/lte/at-chat lte1 input="AT*Cell=0"
```

**for R11e-4G**

```text
AT%CLCMD=<mode>,<mode2>,<EARFCN>,<PCI>,<PLMN>
AT%CLCMD=1,1,3250,244,\"24705\"

where

<mode> :
0 – Cell/Frequency disabled
1 – Cell lock enabled

<mode2> :
0 - Save lock for first scan
1 - Always use lock
(after each reset modem will clear out previous settings no matter what is used here)

<EARFCN>
earfcn from lte info

<PCI>
phy-cellid from lte info

<PLMN>
Mobile operator code
```

所有 PLMN 代码都列在 [Mobile country code on Wikipedia](https://en.wikipedia.org/wiki/Mobile_country_code) 中。该变量也可以留空

要将调制解调器锁定到小区，调制解调器需处于非工作状态；对于 **R11e-4G** 调制解调器，最简单的方法是在“modem-init”字符串中添加一行 CellLock：

```ros
/interface/lte/set lte1 modem-init="AT%CLCMD=1,1,3250,244,\"24705\""
```

还可以按以下格式提供列表而非单个基站的信息来添加多个小区：

```text
AT%CLCMD=<mode>,<mode2>,<EARFCN_1>,<PCI_1>,<PLMN_1>,<EARFCN_2>,<PCI_2>,<PLMN_2>
```

例如，要在同一频段和同一运营商下锁定到两个不同的 PCI：

```ros
/interface/lte/set lte1 modem-init="AT%CLCMD=1,1,6300,384,\"24701\",6300,385,\"24701\""
```

**适用于 Chateau LTE12、Chateau LTE18、Chateau 5G、Chateau 5G R16、LHG LTE18、ATL LTE18、ATL 5G R16、Chateau 5G R17 ax**

```text
AT+QNWLOCK="common/4g",<num of cells>,[[<freq>,<pci>],...]
AT+QNWLOCK=\"common/4g\",1,6300,384

where

<num of cells>
number of cells to cell lock

<freq>
earfcn from lte info

<pci>
phy-cellid from lte info

```

单小区锁定示例：

```ros
/interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/4g\",1,3050,448"
```

查询当前配置：

```ros
/interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/4g\""
```

也可以将多个小区添加到小区锁定中。例如，锁定到两个不同的小区：

```ros
/interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/4g\",2,3050,448,1574,474"
```

要移除小区锁定，请使用以下 at-chat 命令：

```ros
/interface/lte/at-chat lte1 input="at+qnwlock=\"common/4g\",0"
```

:::warning

1. 重启或调制解调器复位后，小区锁定信息将不会保留。2. AT+QNWLOCK 命令可以锁定小区和频率。因此，可以让模块优先注册到已锁定的小区，但是，根据 3gpp 协议，模块会被重定向或切换到信号指示更好的小区，即使该小区不在该命令的锁定范围内。此现象属于正常情况。
:::

**对于支持 5G 的设备，也可以锁定 5G SA 小区**

```text
AT+QNWLOCK="common/5g",<pci>,<freq>,<scs>,<band>
AT+QNWLOCK=\"common/5g\",901,504990,30,41

where
<pci> String type. Cell physical ID. 0 indicates disabling locking module to the specified cell.
<freq> Integer type. Cell frequency (earfcn).
<scs> Integer type. NR sub carrier space. Unit: kHz. For FR1(Sub-6 GHz) FDD band, please set <scs> to 15; for FR1 TDD band, please set <scs> to 30. Otherwise, an error code may be returned.
15
30
<band> Integer type. NR5G frequency band.
```

以 earfcn=628032 和 phy-cellid=138 锁定 TDD n78 频段的小区锁定示例：

```ros
/interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/5g\",138,628032,30,78"
```

查询当前配置：

```ros
[admin@MikroTik] > /interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/5g\""
  output: +QNWLOCK: "common/5g",138,628032,30,78
          OK
```

要解除小区锁定，请使用以下 at-chat 命令：

```ros
/interface/lte/at-chat lte1 input="AT+QNWLOCK=\"common/5g\",0"
```

:::warning

1. 重启或调制解调器复位后，小区锁定信息不会保存。

2. AT+QNWLOCK 命令可锁定小区和频率。因此，可以优先让模块注册到锁定的小区；但是，根据 3gpp 协议，即使目标小区不在该命令的锁定范围内，模块也会被重定向或切换到信号更好的小区。此现象属正常情况。

3. 锁定小区时，请确保模块支持锁定小区对应的频段，否则将返回错误码。

4. AT+QNWLOCK="common/5g" 不支持锁定 NSA 的 5G 小区。（仍可使用 AT+QNWLOCK="common/4g" 命令锁定到 lte 锚点小区。）

5. 此写命令只能在模块处于全功能状态（lte 接口未禁用）时执行。

6. 不建议将此命令用于商业用途。
:::

**for FG621-EA**

```text
AT+GTCELLLOCK=<mode>[,<rat>,<type>,<earfcn>[,<PCI>]]

where

< mode >: integer type; 0 Disable this function 1 Enable this function 2 Add new cell to be locked

<rat>: integer type; 0 LTE 1 WCDMA

<type>: integer type; 0 Lock PCI 1 Lock frequency

<earfcn>: integer type; the range is 0-65535.

<PCI>: integer type; If second parameter value is 0, the range is 0-503 for LTE If second parameter value is 1, the range is 0-512 for WCDMA
```

Example:

```ros
/interface/lte/at-chat lte1 input="AT+GTCELLLOCK=1,0,0,6175,176"
```

### 小区监控 {#cell-monitor}

蜂窝小区监控（Cell monitor）可用于扫描附近可用的移动网络小区：

```ros
[admin@MikroTik] > /interface/lte/cell-monitor lte1
PHY-CELLID BAND         PSC EARFCN                 RSRP          RSRQ          RSSI         SINR
        49 B20              6300                -110dBm       -19.5dB
       272 B20              6300                -116dBm       -19.5dB
       374 B20              6300                -108dBm         -16dB
       384 B1               150                 -105dBm       -13.5dB
       384 B3               1300                -106dBm         -12dB
       384 B7               2850                -107dBm       -11.5dB
       432 B7               2850                -119dBm       -19.5dB
```

收集到的数据可用于更精确的定位检测，或用于小区锁定（Cell lock）。

:::warning
并非所有调制解调器都支持此功能
:::

## 故障排除 {#troubleshooting}

### Enable LTE logging

```ros
[admin@MikroTik] > /system/logging/add topics=lte
```

### 检查日志中的错误 {#check-for-errors-in-log}

```ros
[admin@MikroTik] > /log/print

11:08:59 lte,async lte1: sent AT+CPIN?
11:08:59 lte,async lte1: rcvd +CME ERROR: 10
```

在线搜索 CME 错误描述，

在此情况下：CME error 10 - SIM not inserted

### 在 Huawei 和其他调制解调器上锁定频段 {#locking-band-on-huawei-and-other-modems}

对于华为（Huawei）调制解调器，不能使用 `/interface/lte/set lte1 band=""` 选项来锁定频段。

可以通过 AT 命令手动锁定到所需的频段。

要查看所有支持的频段，请运行 at-chat 命令：

```ros
[admin@MikroTik] /interface/lte/at-chat lte1 input="AT^SYSCFGEX=\?"

output: ^SYSCFGEX: ("00","03","02","01","99"),((2000004e80380,"GSM850/GSM900/GSM1800/GSM1900/WCDMA BCI/WCDMA BCII/WCDMA BCV/WCDMA BCVIII"),
(3fffffff,"All Bands")),(0-2),(0-4),((800d7,"LTE BC1/LTE BC2/LTE
BC3/LTE BC5/LTE BC7/LTE BC8/LTE BC20"),(7fffffffffffffff,"All Bands"))
OK

```

锁定到 LTE 频段 7 的示例：

```ros
[admin@MikroTik] /interface/lte/set lte1 modem-init="AT^SYSCFGEX=\"03\",3FFFFFFF,2,4,40,,"
```

将最后一部分 **40** 改为所需频段对应的十六进制值，其中：

```text
4 LTE BC3
40 LTE BC7
80000 LTE BC20
7FFFFFFFFFFFFFFF  All bands
etc
```

所有频段 HEX 值和 AT 命令均可在 [Huawei AT Command Interface Specification guide](https://download-c.huawei.com/download/downloadCenter?downloadId=29741&version=72288&siteCode=) 中找到。

检查频段是否已锁定：

```ros
[admin@MikroTik] /interface/lte/at-chat lte1 input="AT^SYSCFGEX\?"

output: ^SYSCFGEX: "03",3FFFFFFF,0,2,40
OK
```

更多信息请查阅调制解调器制造商的 AT 命令参考手册。

### mPCIe modems with RB9xx series devices

In case your modem is not being recognized after a soft reboot, then you might need to add a delay before the USB port is initialized. This can be done using the following command:

```ros
/system/routerboard/settings/set init-delay=5s
```

### Boards with USB-A port and mPCIe

Some devices such as specific RB9xx and the RBLtAP-2HnD share the same USB lines between a single mPCIe slot and a USB-A port. If auto switch is not taking place and a modem is not getting detected, you might need to switch manually to either use the USB-A or the mini-PCIe:

```ros
/system/routerboard/usb/set type=mini-PCIe
```

### Avoiding tethering speed throttling

Some operators allow unlimited data only for the device the SIM card is used on, all other data coming from mobile hotspots or tethering is highly limited by volume or by throughput speed. Some sources have found out that this limitation is done by monitoring TTL (Time To Live) values from packets to determine if limitations need to be applied (TTL is decreased by 1 for each "hop" made). RouterOS allows changing the TTL parameter for packets going from the router to allow hiding subnetworks. Keep in mind that this may conflict with the fair use policy.

```ros
IPv4 mangle rule:
/ip/firewall/mangle
add action=change-ttl chain=postrouting new-ttl=set:65 out-interface=lte1 passthrough=yes
IPv6 mangle rule:
/ipv6/firewall/mangle
add action=change-hop-limit chain=postrouting new-hop-limit=set:65 passthrough=yes
```

### Unlocking SIM card after multiple wrong PIN code attempts

After locking the SIM card, unlocking can be done through "at-chat"

Check current PIN code status:

```ros
/interface/lte/at-chat lte1 input="at+cpin\?"
```

If the card is locked - unlock it by providing:

```ros
/interface/lte/at-chat lte1 input="AT+CPIN=\"PUK_code\",\"NEW_PIN\""
```

Replace PUK\_code and NEW\_PIN with matching values.

:::warning
The command for sim slot selection changes in v6.45.1 and again in v7. Some device models like SXT have SIM slots named "a" and "b" instead of "up" and "down"
:::

### Site-local DNS address (IPv6)

When IPv6 is provided through the modem control channel, RouterOS used to automatically add the site-local IPv6 address `fec0:0:0:ffff::1/64` to the LAN interface `ipv6-interface`. This address was meant to act as a DNS server for very old Windows clients. This is probably not necessary anymore.

Since this address is no longer added automatically, add it manually if you still have such clients:

```ros
/ipv6/address/add address=fec0:0:0:ffff::1/64 interface=bridge advertise=no
```

Replace `bridge` with the `ipv6-interface` name.
