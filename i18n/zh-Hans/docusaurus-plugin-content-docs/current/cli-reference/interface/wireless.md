---
sidebar_key: "cli-reference/interface/wireless"
title: "wireless"
source: https://manual.mikrotik.com/docs/cli-reference/interface/wireless
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/wireless 
**软件包：** wireless-rep
**类型：** Directory

`wireless` 包中的无线接口：物理射频，以及通过 `master-interface` 添加的虚拟接口。关于模式、列表与安全配置文件如何协同工作，请参阅[无线接口](/docs/wireless/abgn/wireless-interface)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="X" typ="disabled">接口已禁用。`reset-configuration` 会禁用该接口。</ArgTableRow>
<ArgTableRow arg="R" typ="running"></ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">Default: `1500`.</ArgTableRow>
<ArgTableRow arg="l2mtu" typ="num"></ArgTableRow>
<ArgTableRow arg="mac-address" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="arp" typ="enum (disabled | enabled | proxy-arp | reply-only | local-proxy-arp) { disabled:0, enabled:1, proxy-arp:2, reply-only:3, local-proxy-arp:4 }">ARP。默认值：`enabled`。</ArgTableRow>
<ArgTableRow arg="arp-timeout" typ="alt { arp-timeout: enum (auto) { auto:0 }
, arp-timeout: time
 }">ARP 超时是指未从该 IP 收到数据包后，ARP 记录在 ARP 表中保留的时长。值 **auto** 等同于 **/ip/settings** 中 **arp-timeout** 的值，默认为 30s</ArgTableRow>
<ArgTableRow arg="disable-running-check" typ="bool">设置为 **yes** 时，接口将始终带有 running 标志。若设置为 **no**，路由器会自行判断网卡是否处于运行状态：对于 AP，需要有一个或多个客户端注册到该接口；对于 station，则应已连接到 AP。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="prism-cardtype" typ="enum (200mW | 100mW | 30mW) { 200mW:0, 100mW:1, 30mW:2 }">指定已安装的 Prism 无线网卡的类型。</ArgTableRow>
<ArgTableRow arg="master-interface" typ="iface_enum" mandatory="1">具有 *virtual-ap* 功能的无线接口的名称。仅当主接口处于 *ap-bridge*、*bridge*、*station* 或 *wds-slave* 模式时，虚拟 AP 接口才能工作。该属性仅适用于虚拟 AP 接口。</ArgTableRow>
<ArgTableRow arg="radio-name" typ="string">设备的描述性名称，显示在远程设备上的注册表条目中。这是专有扩展。</ArgTableRow>
<ArgTableRow arg="mode" typ="enum (station | station-wds | ap-bridge | bridge | alignment-only | nstreme-dual-slave | wds-slave | station-pseudobridge | station-pseudobridge-clone | station-bridge) { station:0, station-wds:6, ap-bridge:1, bridge:2, alignment-only:3, nstreme-dual-slave:4, wds-slave:5, station-pseudobridge:8, station-pseudobridge-clone:9 }">
接口的工作模式。各 station 模式在链路上承载二层地址的方式有所不同；关于哪种模式适合桥接链路，请参阅 station 模式指南。
- `station`（默认） - 基本 station 模式。查找并连接到可接受的 AP。
- `station-wds` - 与 `station` 相同，但使用专有扩展与 AP 建立 WDS 链路。AP 配置必须允许与此设备建立 WDS 链路。此模式不使用 `/interface/wireless/wds` 中的条目。
- `station-pseudobridge` - 与 `station` 相同，但额外对所有流量执行 MAC 地址转换。允许桥接该接口。
- `station-pseudobridge-clone` - 与 `station-pseudobridge` 相同，但使用 `station-bridge-clone-mac` 地址连接到 AP。
- `station-bridge` - 在 station 上实现透明的、与协议无关的二层桥接。仅适用于运行 `wireless` 软件包并允许通过 `bridge-mode=enabled` 启用该功能的 RouterOS AP。AP 维护一张表，记录哪些 MAC 地址可通过哪个 station 到达。`wifi` AP 不接受处于此模式的 `wireless` station。
- `ap-bridge` - 基本接入点模式。
- `bridge` - 与 `ap-bridge` 相同，但仅限一个关联客户端。
- `wds-slave` - 与 `ap-bridge` 相同，但会扫描具有相同 `ssid` 的 AP 并建立 WDS 链路。如果该链路丢失或无法建立，则继续扫描。
- `alignment-only` - 将接口置于连续发射模式，用于对准远程天线。
- `nstreme-dual-slave` - 允许此接口用于 Nstreme 双链路配置。
</ArgTableRow>
<ArgTableRow arg="ssid" typ="string">SSID（服务集标识符），用于标识无线网络的名称。最多 32 个字符。`reset-configuration` 将其设置为 `MikroTik`。</ArgTableRow>
<ArgTableRow arg="area" typ="string">标识无线网络组。该值由 AP 通告，可在 connect-list 中通过 **area-prefix** 进行匹配。这是专有扩展。默认值：`""`。</ArgTableRow>
<ArgTableRow arg="frequency-mode" typ="enum">
有三种频率模式可用：每个频段的可用信道列表可在 **/interface/wireless/info/allowed-channels** 中查看。该模式允许测试默认 scan-list 和/或法规域之外的无线信道。该模式仅应在受控环境中使用，或在您所在地区拥有特殊许可的情况下使用。
- `regulatory-domain`（默认）- 根据 **country** 的值限制可用信道以及每个信道的最大发射功率。
- `manual-txpower` - 与上述相同，但不限制最大发射功率。
- `superchannel` - 合规性测试模式。允许使用网卡支持的所有信道。
</ArgTableRow>
<ArgTableRow arg="country" typ="enum">限制可用频段、频率以及每个频率的最大发射功率。同时指定 **scan-list** 的默认值。值 *no\_country\_set* 是符合 FCC 要求的信道集合。默认值：`etsi`。</ArgTableRow>
<ArgTableRow arg="installation" typ="enum (any | indoor | outdoor)">调整 scan-list，以使用所设置国家/地区的室内、室外或全部频率。默认值：`any`。</ArgTableRow>
<ArgTableRow arg="antenna-gain" typ="num">天线增益，单位为 dBi，用于根据**国家**法规计算最大发射功率。</ArgTableRow>
<ArgTableRow arg="frequency" typ="alt { frequency-mhz: num
, frequency-name: enum (auto) { auto:0 }
 }">AP 将工作的信道频率值，单位为 MHz。允许值取决于所选频段，并受**国家**设置和无线网卡能力的限制。如果接口处于任何 **station** 模式、*wds-slave* 模式，或 DFS 处于活动状态，则此设置**无效**。*注意*：如果使用“superchannel”模式，网卡支持的任何频率都将被接受，但在 RouterOS 客户端上，任何非标准频率都必须在 scan-list 中配置，否则它不会扫描非标准范围。在 WinBox 中，scanlist 频率以*粗体*显示，任何其他频率意味着客户端需要配置 scan-list。</ArgTableRow>
<ArgTableRow arg="band" typ="enum (2ghz-b | 2ghz-onlyg | 2ghz-b/g | 5ghz-a | 5ghz-onlyn | 5ghz-a/n | 2ghz-onlyn | 2ghz-b/g/n | 2ghz-g/n | 5ghz-a/n/ac | 5ghz-n/ac | 5ghz-onlyac)">定义所使用的数据速率、信道频率和信道宽度的集合。</ArgTableRow>
<ArgTableRow arg="channel-width" typ="enum (20mhz | 40mhz-turbo | 10mhz | 5mhz | 20/40mhz-Ce | 20/40mhz-eC | 20/40/80mhz-Ceee | 20/40/80mhz-eCee | 20/40/80mhz-eeCe | 20/40/80mhz-eeeC | 20/40/80/160mhz-Ceeeeeee | 20/40/80/160mhz-eCeeeeee | 20/40/80/160mhz-eeCeeeee | 20/40/80/160mhz-eeeCeeee | 20/40/80/160mhz-eeeeCeee | 20/40/80/160mhz-eeeeeCee | 20/40/80/160mhz-eeeeeeCe | 20/40/80/160mhz-eeeeeeeC | 20/40mhz-XX | 20/40/80mhz-XXXX | 20/40/80/160mhz-XXXXXXXX)">使用扩展信道（例如 Ce、eC 等）可增加额外的 20 MHz 扩展信道，并可指定其位于控制（主）信道的下方还是上方。扩展信道允许 802.11n 设备总共使用高达 40 MHz（802.11ac 高达 160 MHz）的频谱，从而提高最大吞吐量。带有 XX 和 XXXX 扩展的信道宽度会根据每个频率上运行的并发设备数量自动扫描较不拥挤的控制信道频率，并自动选择“C”——控制信道频率。默认值：`20mhz`。</ArgTableRow>
<ArgTableRow arg="secondary-frequency" typ="multi { array-id, secondary-channel: enum (auto) { auto:0xffffffff }
 }">辅助信道，80+80 MHz 传输所需。要禁用 80+80 MHz，将其设置为 `""` 或取消设置。</ArgTableRow>
<ArgTableRow arg="scan-list" typ="object { entry: alt { default: enum (default) { default:0 }
, range: super { range-start: num
, [range-end] -num
, [range-step] [ :num]
 }
, name: enum ()
 }
 }">*default* 值为所选频段中网卡支持且 **country** 和 **frequency-mode** 设置允许的所有信道（该列表可在 info 中查看。）对于 *5ghz* 频段的默认扫描列表，信道以 20MHz 为步进选取；在 *5ghz-turbo* 频段以 40MHz 为步进；对于所有其他频段，以 5MHz 为步进。如果手动指定 **scan-list**，则采用所有匹配的信道。（示例：**scan-list**=*default,5200-5245,2412-2427* - 这将使用当前频段的扫描列表默认值，并向其中添加 5200-5245 或 2412-2427 范围内受支持的频率。）在 WinBox 或 Webfig 中，将每个频率或频率范围作为单独的 scan-list 条目输入；该处不支持逗号分隔的列表。scan-list 还支持步进，可手动指定扫描步进。示例：**scan-list**=*5500-5600:20* 将生成如下 scan-list 值：*5500,5520,5540,5560,5580,5600*。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="wireless-protocol" typ="enum (unspecified | any | 802.11 | nstreme | nv2 | nv2-nstreme-802.11 | nv2-nstreme) { unspecified:0, any:1, 802.11:2, nstreme:3, nv2:4, nv2-nstreme-802.11:5, nv2-nstreme:6 }">
指定无线接口上使用的协议；⚠️ **警告：** Nv2 不支持 Virtual AP
- `unspecified`：早期 RouterOS 版本（v3.x、v4.x）使用的协议模式。Nstreme 由旧的 enable-nstreme 设置启用，无法配置 Nv2。
- `any`（默认）：在 AP 上：常规 802.11 接入点或 Nstreme 接入点；在 station 上：选择接入点时不指定特定顺序，可由 connect-list 规则更改。
- `nstreme`：启用 Nstreme 协议（与旧的 enable-nstreme 设置相同）。
- `nv2`：启用 Nv2 协议。
- *nv2 nstreme*：在 AP 上：使用第一个 wireless-protocol 设置，始终为 Nv2；在 station 上：先搜索 Nv2 接入点，再搜索 Nstreme 接入点。
- *nv2 nstreme 802.11*：在 AP 上：使用第一个 wireless-protocol 设置，始终为 Nv2；在 station 上：先搜索 Nv2 接入点，再搜索 Nstreme 接入点，然后搜索常规 802.11 接入点。
</ArgTableRow>
<ArgTableRow arg="rate-set" typ="enum (default | configured) { default:0, configured:1 }">
有两个可用选项：
- `default`（默认）：使用默认的基本速率集和支持速率集。**basic-rates** 和 **supported-rates** 参数中的值不起作用。
- `configured`：使用 **basic-rates**、**supported-rates**、**basic-mcs**、**mcs** 中的值。基本速率和 MCS 速率表。
</ArgTableRow>
<ArgTableRow arg="supported-rates-b" typ="ubit (1Mbps, 2Mbps, 5.5Mbps, 11Mbps)">支持的速率列表，用于 *2ghz-b*、*2ghz-b/g* 和 *2ghz-b/g/n* 频段。两台设备仅使用双方都支持的速率进行通信。仅当 **rate-set** 的值为 *configured* 时，该属性才生效。</ArgTableRow>
<ArgTableRow arg="supported-rates-a/g" typ="ubit (6Mbps, 9Mbps, 12Mbps, 18Mbps, 24Mbps, 36Mbps, 48Mbps, 54Mbps)">支持的速率列表，用于除 *2ghz-b* 之外的所有频段。默认值：`6Mbps,9Mbps,12Mbps,18Mbps,24Mbps,36Mbps,48Mbps,54Mbps`。</ArgTableRow>
<ArgTableRow arg="basic-rates-b" typ="ubit (1Mbps, 2Mbps, 5.5Mbps, 11Mbps)">
基本速率列表，用于 2.4ghz-b、2.4ghz-b/g 和 2.4ghz-onlyg 频段。客户端仅在其支持 AP 通告的所有基本速率时才会连接到 AP。AP 仅在其支持另一台 AP 的所有基本速率时才会建立 WDS 链路。
该属性仅在 AP 模式下且 **rate-set** 的值为 configured 时生效。
</ArgTableRow>
<ArgTableRow arg="basic-rates-a/g" typ="ubit (6Mbps, 9Mbps, 12Mbps, 18Mbps, 24Mbps, 36Mbps, 48Mbps, 54Mbps)">与 **basic-rates-b** 属性类似，但用于 5ghz、5ghz-10mhz、5ghz-5mhz、5ghz-turbo、2.4ghz-b/g、2.4ghz-onlyg、2ghz-10mhz、2ghz-5mhz 和 2.4ghz-g-turbo 频段。默认值：`6Mbps`。</ArgTableRow>
<ArgTableRow arg="max-station-count" typ="num">关联客户端的最大数量。WDS 链路也计入此限制。默认：`2007`。</ArgTableRow>
<ArgTableRow arg="distance" typ="enum (indoors | dynamic) { indoors:0, dynamic:0xffffffff }">
在认为传输失败之前，等待单播帧确认（**ACK**）的时间，简称 **ACK-Timeout**。Distance 值具有以下行为：Nstreme/Nv2 协议不使用确认。默认：`dynamic`。
- `Dynamic` - 使 AP 检测并使用适用于所有已连接客户端的最小超时时间。
- `Indoor` - 使用硬件芯片制造商设置的默认 ACK 超时值。
- `Number` - 在公式中使用输入值：ACK-timeout = ((**distance** * 1000) + 299) / 300 us;。
</ArgTableRow>
<ArgTableRow arg="tx-power" typ="num">对于 802.11ac 无线接口，该值为总功率；对于 802.11a/b/g/n，该值为每条链的功率。</ArgTableRow>
<ArgTableRow arg="tx-power-mode" typ="enum (default | all-rates-fixed | card-rates | manual-table) { default:0, all-rates-fixed:1, card-rates:2, manual-table:3 }">
设置无线网卡的 tx-power 模式
- `default`（默认）- 使用网卡中存储的值。
- `all-rates-fixed` - 对所有数据速率使用相同的发射功率。如果发射功率设置高于网卡针对所用速率的额定值，可能会损坏网卡。
- `manual-table` - 分别为每个速率定义发射功率。如果发射功率设置高于网卡针对所用速率的额定值，可能会损坏网卡。
- `card-rates` - 根据 **tx-power** 参数的值，使用为每个速率计算的发射功率。旧模式仅与目前已停产的产品兼容。
</ArgTableRow>
<ArgTableRow arg="noise-floor-threshold" typ="alt { default: enum (default) { default:5555 }
, threshold: num [-128 .. 127]
 }">仅限高级使用，因为它可能会严重影响接口的性能。可以手动设置噪声底阈值。默认情况下，该值动态计算。此属性还会影响接收信号强度。此属性仅对非 AC 芯片有效。</ArgTableRow>
<ArgTableRow arg="nv2-noise-floor-offset" typ="alt { default: enum (default) { default:5555 }
, threshold: num [0 .. 20]
 }"></ArgTableRow>
<ArgTableRow arg="burst-time" typ="enum (disabled) { disabled:0 }">用于不间断发送数据的时间，单位为微秒。注意，在该网络中的其他无线网卡在 burst-time 微秒期间将无法发送数据。此设置仅适用于基于 AR5000、AR5001X 和 AR5001X+ 芯片组的网卡。</ArgTableRow>
<ArgTableRow arg="dfs-test-mode" typ="ubit (only-detect, duty-cycle, short-search)" syscap="dfstest"></ArgTableRow>
<ArgTableRow arg="antenna-mode" typ="enum (ant-a | ant-b | txa-rxb | rxa-txb) { ant-a:1, ant-b:2, txa-rxb:3, rxa-txb:4 }">
选择用于发送和接收的天线
- `ant-a` - 仅使用天线“a”。
- `ant-b` - 仅使用天线“b”。
- `txa-rxb` - 使用天线“a”发送，使用天线“b”接收。
- `rxa-txb` - 使用天线“b”发送，使用天线“a”接收。
</ArgTableRow>
<ArgTableRow arg="vlan-mode" typ="enum (no-tag | use-tag | use-service-tag)">
提供三种 VLAN 模式：
- `no-tag`（默认）- AP 不使用 VLAN 标记。
- `use-service-tag` - VLAN ID 使用 802.1ad 标记类型。
- `use-tag` - VLAN ID 使用 802.1q 标记类型。
</ArgTableRow>
<ArgTableRow arg="vlan-id" typ="num">VLAN 标识号。默认值：`1`。</ArgTableRow>
<ArgTableRow arg="wds-mode" typ="enum (disabled | static | dynamic | static-mesh | dynamic-mesh) { disabled:0, static:1, dynamic:2, static-mesh:3, dynamic-mesh:4 }">
控制如何与其他设备（AP 以及处于 *station-wds* 模式的客户端）建立 WDS 链路。-mesh 模式使用不同的（更好的）方法来建立 AP 之间的链路，该方法与非 mesh 模式下的 AP 不兼容。此方法可避免仅由两个 AP 中的一方创建的单向 WDS 链路。此类链路无法传输任何数据。当 AP 或 station 与另一 AP 建立 WDS 连接时，会使用 connect-list 检查是否允许该连接。如果处于 station-wds 模式的 station 正在与 AP 建立连接，则 AP 使用 access-list 检查是否允许该连接。如果 mode 为 station-wds，则该属性不起作用。默认值：`disabled`。
- *disabled* 不允许 WDS 链路。
- *static* 仅允许在 WDS 中手动配置的 WDS 链路。
- *dynamic* 还允许与未在 WDS 中配置的设备建立 WDS 链路，方法是动态创建所需条目。与其他 AP 的连接断开后，此类动态 WDS 条目会被自动删除。
</ArgTableRow>
<ArgTableRow arg="wds-default-bridge" typ="iface_enum { none:0xffffffff }">当 WDS 链路建立且 wds 接口的状态变为 *running* 时，该接口会作为网桥端口添加到该属性指定的网桥接口。当 WDS 链路断开时，wds 接口会从网桥中移除。如果 WDS 链路变为活动状态时 wds 接口已包含在网桥设置中，则不会将其添加到所指定的网桥，并且会（需要编辑）。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="wds-default-cost" typ="num">WDS 链路的初始网桥端口开销。默认值：`100`。</ArgTableRow>
<ArgTableRow arg="wds-cost-range" typ="range">WDS 链路的网桥端口开销会自动调整，具体取决于测得的链路吞吐量。如果开销变化超过 10%，或距上次调整已超过 20 秒，则每 5 秒重新计算并调整一次端口开销。将该属性设置为 *0* 会禁用自动开销调整。对于手动配置为网桥端口的 WDS 链路，自动调整不生效。默认值：`50-150`。</ArgTableRow>
<ArgTableRow arg="wds-ignore-ssid" typ="bool">默认情况下，只有当两个 AP 工作在同一频率且具有相同的 SSID 值时，才能建立它们之间的 WDS 链路。如果将该属性设置为 *yes*，则不会检查远程 AP 的 SSID。该属性对 *station-wds* 模式的客户端连接无效。当 **wds-mode** 为 *static-mesh* 或 *dynamic-mesh* 时，该属性也不起作用。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="update-stats-interval" typ="alt { disabled: enum (disabled) { disabled:0 }
, interval: time [10 .. 18000]
 }">向客户端请求更新信号强度和 ccq 值的频率。访问 registration-table 也会触发这些值的更新。这是专有扩展。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="bridge-mode" typ="enum (enabled | disabled)">允许客户端处于 station-bridge 模式。请参阅 [无线站点模式](/docs/wireless/user-guides/wireless-station-modes)。默认值：`enabled`。</ArgTableRow>
<ArgTableRow arg="default-authentication" typ="bool">对于 AP 模式，这是不匹配 access-list 中任何条目的客户端所使用的 **authentication** 值。对于 station 模式，这是不匹配 connect-list 中任何条目的 AP 所使用的 **connect** 值。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="default-forwarding" typ="bool">这是未匹配 access-list 中任何条目的客户端的 **forwarding** 值。默认值：`yes`。</ArgTableRow>
<ArgTableRow arg="default-ap-tx-limit" typ="num">这是未匹配 access-list 中任何条目的客户端的 **ap-tx-limit** 值。0 表示不限制。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="default-client-tx-limit" typ="num">这是未匹配 access-list 中任何条目的客户端的 **client-tx-limit** 值。0 表示不限制。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="wmm-support" typ="enum (disabled | enabled | required) { disabled:0, enabled:1, required:2 }">指定是否启用 WMM。仅适用于频段 B 和 G。其他频段将无视此设置而始终启用。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="hide-ssid" typ="bool">
该属性仅在 AP 模式下生效。将其设置为 *yes* 可使此网络从某些客户端软件显示的无线网络列表中移除。更改此设置不会提高无线网络的安全性，因为 SSID 会包含在 AP 发送的其他帧中。
- `yes` - AP 不在信标帧中包含 SSID，并且不回复带有广播 SSID 的探测请求。
- `no`（默认） - AP 在信标帧中包含 SSID，并回复带有广播 SSID 的探测请求。
</ArgTableRow>
<ArgTableRow arg="security-profile" typ="enum">安全配置文件中的配置文件名称。默认值：`default`。</ArgTableRow>
<ArgTableRow arg="interworking-profile" typ="enum (disabled)"></ArgTableRow>
<ArgTableRow arg="wps-mode" typ="enum (disabled | push-button | push-button-virtual-only | push-button-5s)">WPS 服务器</ArgTableRow>
<ArgTableRow arg="station-roaming" typ="enum (disabled | enabled)">Station Roaming 功能仅适用于 802.11 无线协议，且仅适用于站点模式。Station Roaming。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="disconnect-timeout" typ="time">该间隔从最低数据速率下第三次发送失败时开始计算。此时，最低数据速率下已有 3 \* (**hw-retries** + 1) 个帧传输失败。在 **disconnect-timeout** 期间，数据包传输将按 **on-fail-retry-time** 间隔重试。如果在 **disconnect-timeout** 期间无法成功传输任何帧，则关闭连接，并将此事件记录为“extensive data loss”。帧传输成功会重置该计时器。默认值：`3s`。</ArgTableRow>
<ArgTableRow arg="on-fail-retry-time" typ="time">在最低数据速率下第三次发送失败后，等待指定的时间间隔再重试。默认值：`100ms`。</ArgTableRow>
<ArgTableRow arg="preamble-mode" typ="enum (long | short | both) { long:0, short:1, both:2 }">
短前导码模式是 802.11b 标准的一项可选功能，可减少每帧的开销。
- 在 AP 上：
- `long` - 不使用短前导码。
- `short` - 通告短前导码能力。不接受不具备该能力的客户端连接。
- `both`（默认）- 通告短前导码能力。
- 在站点上：
- `long` - 不使用短前导码。
- `short` - 如果 AP 不支持短前导码，则不连接到该 AP。
- `both`（默认）- 如果 AP 支持，则使用短前导码。
</ArgTableRow>
<ArgTableRow arg="compression" typ="bool">将该属性设置为 *yes* 将允许使用硬件压缩。无线接口必须支持硬件压缩。与不使用压缩的设备之间的连接仍可正常工作。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="allow-sharedkey" typ="bool">允许 WEP Shared Key 客户端连接。注意，这些客户端不进行任何认证（WEP Shared Key 不与任何内容比对）——它们会被立即接受（如果访问列表允许）。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="station-bridge-clone-mac" typ="macAddr">该属性仅在 *station-pseudobridge-clone* 模式下生效。连接 AP 时使用该 MAC 地址。如果该值为 *00:00:00:00:00:00*，station 初始将使用无线接口的 MAC 地址。一旦需要发送带有其他设备 MAC 地址的数据包，station 将使用该地址重新连接到 AP。默认值：`00:00:00:00:00:00`。</ArgTableRow>
<ArgTableRow arg="ampdu-priorities" typ="ubit (0, 1, 2, 3, 4, 5, 6, 7)">需要协商并使用 AMPDU 发送（聚合帧并使用块确认发送）的帧优先级。使用 AMPDU 会提高吞吐量，但可能增加延迟，因此对实时流量（语音、视频）可能并不理想。因此，默认情况下 AMPDU 仅对 best-effort 流量启用。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="guard-interval" typ="enum (any | long) { any:0, long:1 }">是否允许使用短保护间隔（有关其对吞吐量的影响，请参阅 802.11n MCS 规范）。“any”将根据数据速率使用短或长保护间隔，“long”将使用长保护间隔。默认值：`any`。</ArgTableRow>
<ArgTableRow arg="ht-supported-mcs" typ="ubit (mcs-0, mcs-1, mcs-2, mcs-3, mcs-4, mcs-5, mcs-6, mcs-7, mcs-8, mcs-9, mcs-10, mcs-11, mcs-12, mcs-13, mcs-14, mcs-15, mcs-16, mcs-17, mcs-18, mcs-19, mcs-20, mcs-21, mcs-22, mcs-23, mcs-24, mcs-25, mcs-26, mcs-27, mcs-28, mcs-29, mcs-30, mcs-31)">此设备声明支持的[调制和编码方案](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。默认：`mcs-0,mcs-1,mcs-2,mcs-3,mcs-4,mcs-5,mcs-6,mcs-7,mcs-8,mcs-9,mcs-10,mcs-11,mcs-12,mcs-13,mcs-14,mcs-15,mcs-16,mcs-17,mcs-18,mcs-19,mcs-20,mcs-21,mcs-22,mcs-23`。</ArgTableRow>
<ArgTableRow arg="ht-basic-mcs" typ="ubit (mcs-0, mcs-1, mcs-2, mcs-3, mcs-4, mcs-5, mcs-6, mcs-7, mcs-8, mcs-9, mcs-10, mcs-11, mcs-12, mcs-13, mcs-14, mcs-15, mcs-16, mcs-17, mcs-18, mcs-19, mcs-20, mcs-21, mcs-22, mcs-23, mcs-24, mcs-25, mcs-26, mcs-27, mcs-28, mcs-29, mcs-30, mcs-31)">每个连接的客户端都必须支持的[调制和编码方案](http://en.wikipedia.org/wiki/IEEE_802.11n-2009#Data_rates)。MCS 规范请参阅 802.11n。默认：`mcs-0,mcs-1,mcs-2,mcs-3,mcs-4,mcs-5,mcs-6,mcs-7`。</ArgTableRow>
<ArgTableRow arg="vht-supported-mcs" typ="multi { array-id, mcs-set: enum (none | mcs0-7 | mcs0-8 | mcs0-9) { none:0, mcs0-7:1, mcs0-8:2, mcs0-9:3 }
 }">
此设备声明支持的[调制和编码方案](http://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed)。MCS 规范请参阅 802.11ac。可为每个空间流设置 MCS 范围。默认：`mcs0-9,mcs0-9,mcs0-9`。
- `none` - 不使用所选空间流。
- *MCS 0-7* - 设备声明支持 MCS-0 至 MCS-7
- *MCS 0-8* - 设备声明支持 MCS-0 至 MCS-8
- *MCS 0-9* - 设备声明支持 MCS-0 至 MCS-9
</ArgTableRow>
<ArgTableRow arg="vht-basic-mcs" typ="multi { array-id, mcs-set: enum (none | mcs0-7 | mcs0-8 | mcs0-9) { none:0, mcs0-7:1, mcs0-8:2, mcs0-9:3 }
 }">
每个连接的客户端都必须支持的[调制和编码方案](http://en.wikipedia.org/wiki/IEEE_802.11ac#Data_rates_and_speed)。MCS 规范请参阅 802.11ac。可为每个空间流设置 MCS 范围。默认：`mcs0-7`。
- `none` - 不使用所选空间流。
- *MCS 0-7* - 客户端必须支持 MCS-0 至 MCS-7
- *MCS 0-8* - 客户端必须支持 MCS-0 至 MCS-8
- *MCS 0-9* - 客户端必须支持 MCS-0 至 MCS-9
</ArgTableRow>
<ArgTableRow arg="tx-chains" typ="ubit (0, 1, 2, 3)">用于发送的天线。在当前 MikroTik 路由器中，必须同时启用 RX 和 TX 链，该链才会启用。</ArgTableRow>
<ArgTableRow arg="rx-chains" typ="ubit (0, 1, 2, 3)">用于接收的天线。在当前 MikroTik 路由器中，必须同时启用 RX 和 TX 链，该链才会启用。</ArgTableRow>
<ArgTableRow arg="amsdu-limit" typ="num">协商时设备允许准备的最大 AMSDU。AMSDU 聚合可显著提高吞吐量（尤其是小帧），但在丢包时可能因聚合帧重传而增加延迟。收发 AMSDU 还会增加 CPU 使用率。默认值：`8192`。</ArgTableRow>
<ArgTableRow arg="amsdu-threshold" typ="num">允许包含在 AMSDU 中的最大帧大小。默认值：`8192`。</ArgTableRow>
<ArgTableRow arg="tdma-period-size" typ="enum (auto | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10) { auto:0, 1:1, 2:2, 3:3, 4:4, 5:5, 6:6, 7:7, 8:8, 9:9, 10:10 }">指定 TDMA 周期，单位为毫秒。该设置有助于较长距离的链路，可能略微提高带宽，但延迟也会增加。默认值：`2`。</ArgTableRow>
<ArgTableRow arg="nv2-queue-count" typ="num">Default: `2`.</ArgTableRow>
<ArgTableRow arg="nv2-qos" typ="enum (default | frame-priority) { default:0, frame-priority:1 }">
设置数据包优先级机制：首先发送高优先级队列中的数据，然后发送较低优先级队列的数据，直到队列优先级为 0。当链路被高优先级队列数据占满时，不发送低优先级数据。请非常谨慎地使用，该设置作用于 AP
- `frame-priority` - 可通过 Mangle 规则调整的手动设置。
- `default`（默认） - 默认设置，小数据包优先发送以获得最佳延迟。
</ArgTableRow>
<ArgTableRow arg="nv2-cell-radius" typ="num">
该设置会影响 AP 为客户端发起连接所分配的竞争时隙大小，也会影响用于估算到客户端距离的时隙大小。当设置过小时，距离较远的客户端可能难以连接和/或断开，并出现 “ranging timeout” 错误。尽管在正常操作期间此设置的影响应可忽略不计，但为了保持最大性能，建议在非必要情况下不要增大此设置，这样 AP 不会预留实际上从未使用的时间，而是将其分配给实际数据传输。默认值：`30`。
- 在 AP 上：到最远客户端的距离，单位为 km
- 在 station 上：无影响
</ArgTableRow>
<ArgTableRow arg="nv2-security" typ="enum (disabled | enabled) { disabled:0, enabled:1 }">Default: `disabled`.</ArgTableRow>
<ArgTableRow arg="nv2-preshared-key" typ="string">用于 Nv2 安全的预共享密钥（`nv2-security=enabled`）。两端需要相同的密钥。</ArgTableRow>
<ArgTableRow arg="nv2-mode" typ="enum (dynamic-downlink | fixed-downlink | sync-master | sync-slave)">
Nv2 接入点的下行/上行比率模式。请参阅 [Nv2](/docs/wireless/abgn/nv2)。
- `dynamic-downlink`（默认）- 比率随流量变化。
- `fixed-downlink` - 使用 `nv2-downlink-ratio`。
- `sync-master` - 与 `fixed-downlink` 相同，并允许其他接入点同步到该接入点。
- `sync-slave` - 同步到主接入点，并采用其周期大小和下行比率。
</ArgTableRow>
<ArgTableRow arg="nv2-downlink-ratio" typ="num">Nv2 周期中下行部分所占的百分比，范围为 20 到 80。在 `dynamic-downlink` 模式下，链路满载时使用该值。默认值：`50`。</ArgTableRow>
<ArgTableRow arg="nv2-sync-secret" typ="string">用于 Nv2 接入点同步的密钥。主接入点和从接入点需要使用相同的密钥。</ArgTableRow>
<ArgTableRow arg="hw-retries" typ="num">在不视为传输失败的情况下重试发送帧的次数。失败时降低数据速率并重新发送该帧。在最低支持速率上连续失败三次后，将暂停向该目标传输，持续时间为 **on-fail-retry-time**。之后重新发送该帧。帧会被持续重传，直到传输成功，或直到客户端在 **disconnect-timeout** 之后被断开连接。在此期间，如果超过 **frame-lifetime**，该帧可能被丢弃。默认值：`7`。</ArgTableRow>
<ArgTableRow arg="frame-lifetime" typ="num">丢弃排队等待发送时间超过 **frame-lifetime** 的帧。默认情况下，当该属性的值为 *0* 时，仅在连接关闭后才丢弃帧。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="adaptive-noise-immunity" typ="enum (none | client-mode | ap-and-client-mode) { none:0, client-mode:1, ap-and-client-mode:2 }">该属性仅对基于 Atheros 芯片组的网卡有效。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="hw-fragmentation-threshold" typ="num">指定通过无线介质传输时的最大分片大小（以字节为单位）。802.11 标准数据包（在 802.11 术语中为 MSDU）分片允许在通过无线介质传输之前对数据包进行分片，以提高传输成功的概率（仅重传未正确传输的分片）。请注意，由于协议开销以及发送方和接收方资源占用的增加，传输分片数据包的效率低于传输未分片数据包。默认值：`disabled`。</ArgTableRow>
<ArgTableRow arg="hw-protection-mode" typ="enum (none | rts-cts | cts-to-self) { none:0, rts-cts:1, cts-to-self:2 }">帧保护支持属性：帧保护支持。默认值：`none`。</ArgTableRow>
<ArgTableRow arg="hw-protection-threshold" typ="num">帧保护支持属性 帧保护支持。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="frequency-offset" typ="num">当所用无线网卡的工作频率与 RouterOS 中显示的频率不同时（例如网卡使用了频率转换器），可指定偏移量。因此，如果网卡工作在 4000MHz，而 RouterOS 显示为 5000MHz，请将偏移量设置为 1000MHz，即可正确显示。该值的单位为 MHz，可为正数或负数。默认值：`0`。</ArgTableRow>
<ArgTableRow arg="rate-selection" typ="enum (advanced) { advanced:1 }">默认值为 **advanced**；**legacy** 模式效率低下，仅为向后兼容而保留。默认值：`advanced`。</ArgTableRow>
<ArgTableRow arg="multicast-helper" typ="enum (default | disabled | full | dhcp) { default:0, disabled:1, full:2, dhcp:3 }">
设置为 **full** 时，组播数据包将使用单播目标 MAC 地址发送，从而解决无线链路中的组播问题。该选项应仅在接入点上启用，客户端应配置为 **station-bridge** 模式。
- `disabled` - 禁用此辅助功能，并使用组播目标 MAC 地址发送组播数据包。
- `dhcp` - 在发送 DHCP 数据包之前，将其 MAC 地址更改为单播 MAC 地址。
- `full` - 在发送所有组播数据包之前，将其 MAC 地址更改为单播 MAC 地址。
- `default`（默认） - 默认选项，当前设置为 *dhcp*。该值可能会在未来的版本中更改。
</ArgTableRow>
<ArgTableRow arg="multicast-buffering" typ="enum (enabled | disabled)">对于启用节能模式的客户端，将组播数据包缓冲到下一个信标时间。客户端应唤醒以接收信标，收到信标后即可看到有待发送的组播数据包，此时应等待组播数据包发送。默认：`enabled`。</ArgTableRow>
<ArgTableRow arg="keepalive-frames" typ="enum (enabled | disabled)">仅当无线接口处于 mode=**ap-bridge** 时适用。如果客户端约 20 秒内没有通信，AP 会发送“keepalive-frame”。**注意：**禁用该功能可能导致 registration-table 中出现“幽灵”客户端。默认：`enabled`。</ArgTableRow>
<ArgTableRow arg="skip-dfs-channels" typ="enum (disabled | all | 10min-cac)">这些值用于跳过所有 DFS 信道，或专门跳过 5600-5650MHz 范围内的 DFS CAC 信道，该范围内的检测可能长达 10 分钟。默认：`disabled`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="default-name" typ="string"></ArgTableRow>
<ArgTableRow arg="interface-type" typ="enum (virtual | Atheros AR5212 | Atheros AR5211 | Atheros AR5210 | Prism | Atheros AR5213 | Atheros AR5413 | Atheros 11N | Atheros AR9271 | Atheros AR9300 | Atheros AR92xx | Atheros AR9888 | IPQ4019 | QCA9984 | QCA9888) { virtual:0, Atheros AR5212:1, Atheros AR5211:2, Atheros AR5210:3, Prism:4, Atheros AR5213:5, Atheros AR5413:6, Atheros 11N:7, Atheros AR9271:8, Atheros AR9300:9, Atheros AR92xx:10, Atheros AR9888:11, IPQ4019:12, QCA9984:13, QCA9888:14 }"></ArgTableRow>
<ArgTableRow arg="pci-info" typ="string"></ArgTableRow>
</ArgTable>
