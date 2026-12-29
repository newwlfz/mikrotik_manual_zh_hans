---
sidebar_key: "cli-reference/interface/ethernet/monitor"
sidebar_position: 3
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/interface/ethernet/monitor
captured_at: '2026-12-29T08:34:11.736Z'
translated_at: "2026-12-29T09:01:57.171Z"
translation_provider: "opencode-go"
translation_model: "beam-contributor"
translation_source: "llm"
---

-----------

## interface/ethernet/monitor 
**类型：** 命令

显示以太网接口的链路状态，对于 SFP 和 QSFP 接口，还会显示模块信息和诊断信息。详情请参阅 [Monitor](../../../wired-connections.md#monitor)。

<ArgTable c1="只读参数" c2="类型" c3="描述">
<ArgTableRow arg="name" typ="string">接口的名称。</ArgTableRow>
<ArgTableRow arg="status" typ="enum (unknown | link-ok | no-link | initializing | auto-init-failed)">
接口的当前链路状态。
- `link-ok` - 接口已连接到网络。
- `no-link` - 接口未连接到网络。
- `unknown` - 无法识别连接，网卡未报告其连接状态。
</ArgTableRow>
<ArgTableRow arg="auto-negotiation" typ="enum (incomplete | done | no-negotiation | failed | restarted | disabled | not-supported) { incomplete:0, done:1, no-negotiation:2, failed:3, restarted:4, disabled:5, not-supported:6 }">
当前自动协商状态。
- `disabled` - 协商已禁用。
- `done` - 协商已完成。
- `failed` - 协商失败。
- `incomplete` - 协商尚未完成。
</ArgTableRow>
<ArgTableRow arg="rate" typ="enum (unknown | 10Mbps | 100Mbps | 1Gbps | 2.5Gbps | 5Gbps | 10Gbps | 25Gbps | 40Gbps | 50Gbps | 100Gbps | 200Gbps | 400Gbps) { unknown:0, 10Mbps:1, 100Mbps:2, 1Gbps:3, 2.5Gbps:4, 5Gbps:5, 10Gbps:6, 25Gbps:7, 40Gbps:8, 50Gbps:9, 100Gbps:10, 200Gbps:11, 400Gbps:12 }">连接的实际数据速率。</ArgTableRow>
<ArgTableRow arg="full-duplex" typ="bool">是否同时双向传输数据。</ArgTableRow>
<ArgTableRow arg="tx-flow-control" typ="bool">是否使用 TX 流控。</ArgTableRow>
<ArgTableRow arg="rx-flow-control" typ="bool">是否使用 RX 流控。</ArgTableRow>
<ArgTableRow arg="fec" typ="enum (off | fec74 | fec91) { off:0, fec74:2, fec91:3 }">当前 FEC 模式。</ArgTableRow>
<ArgTableRow arg="supported" typ="multi { array-id }">接口硬件支持的链路模式。</ArgTableRow>
<ArgTableRow arg="sfp-supported" typ="multi { array-id }">模块支持的链路模式。仅部分设备支持。</ArgTableRow>
<ArgTableRow arg="advertising" typ="multi { array-id }">接口通告的链路模式。仅在启用自动协商时生效。</ArgTableRow>
<ArgTableRow arg="link-partner-advertising" typ="multi { array-id }">链路对端通告的链路模式。仅在启用自动协商时生效。</ArgTableRow>
<ArgTableRow arg="default-cable-setting" typ="enum (short | standard) { short:0, standard:1 }">
默认线缆长度设置。仅适用于 NS DP83815/6 网卡。
- `short` - 支持短线缆。
- `standard` - 支持标准线缆。
</ArgTableRow>
<ArgTableRow arg="combo-state" typ="enum (copper | sfp) { copper:1, sfp:2 }">组合接口当前使用的端口。</ArgTableRow>
<ArgTableRow arg="sfp-module-present" typ="bool">模块是否位于笼中。</ArgTableRow>
<ArgTableRow arg="sfp-rx-loss" typ="bool">接收信号是否丢失。</ArgTableRow>
<ArgTableRow arg="sfp-tx-fault" typ="bool">模块发送器是否处于故障状态。</ArgTableRow>
<ArgTableRow arg="sfp-type" typ="enum (unknown | SFP/SFP+/SFP28/SFP56 | DWDM-SFP/SFP+ | QSFP | QSFP+ | QSFP28/QSFP56 | QSFPDD | QSFP-CMIS)">模块的类型。</ArgTableRow>
<ArgTableRow arg="sfp-cmis-revision" typ="composite { major: num
, minor: num
 }">模块的 CMIS 修订号。</ArgTableRow>
<ArgTableRow arg="sfp-cmis-module-state" typ="enum (low-power | power-up | ready | power-down | fault)">CMIS 模块报告的模块状态。</ArgTableRow>
<ArgTableRow arg="sfp-connector-type" typ="enum (unknown | SC | LC | optical-pigtail | multifiber-parallel-optic-1x12 | multifiber-parallel-optic-1x16 | copper-pigtail | no-separable-connector | RJ45)">模块的连接器类型。</ArgTableRow>
<ArgTableRow arg="sfp-encoding" typ="enum (unspecified | 8B/10B | 4B/5B | nrz | manchester | sonet | 64B/66B | 256B/257B | pam4)">模块在 EEPROM 中报告的线路编码。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-sm" typ="num">模块在单模光纤上支持的链路长度，单位为千米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-om1" typ="num">模块在 62.5/125 µm 多模光纤（OM1）上支持的链路长度，单位为米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-om2" typ="num">模块在 50/125 µm 多模光纤（OM2）上支持的链路长度，单位为米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-om3" typ="num">模块在多模光纤（OM3）上支持的链路长度，单位为米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-om4" typ="num">模块在多模光纤（OM4）上支持的链路长度，单位为米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-om5" typ="num">模块在多模光纤（OM5）上支持的链路长度，单位为米。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-cable-assembly" typ="num">模块报告的电缆组件长度。</ArgTableRow>
<ArgTableRow arg="sfp-link-length-copper-active-om4" typ="num">模块报告的铜缆或有源电缆长度，或 OM4 光纤上的支持链路长度。例如，`1m` 表示 1 米的直连电缆。</ArgTableRow>
<ArgTableRow arg="sfp-vendor-name" typ="string">模块的制造商。</ArgTableRow>
<ArgTableRow arg="sfp-vendor-part-number" typ="string">模块的部件号。</ArgTableRow>
<ArgTableRow arg="sfp-vendor-revision" typ="string">模块的修订版本号。</ArgTableRow>
<ArgTableRow arg="sfp-vendor-serial" typ="string">模块的序列号。</ArgTableRow>
<ArgTableRow arg="sfp-manufacturing-date" typ="string">模块的生产日期。</ArgTableRow>
<ArgTableRow arg="sfp-power-class" typ="num">模块的功率等级。</ArgTableRow>
<ArgTableRow arg="sfp-max-power" typ="num">模块的最大功耗，单位为瓦特。</ArgTableRow>
<ArgTableRow arg="sfp-wavelength" typ="num">模块发送的光信号波长，单位为纳米。</ArgTableRow>
<ArgTableRow arg="sfp-dwdm-channel-spacing" typ="num"></ArgTableRow>
<ArgTableRow arg="sfp-temperature" typ="num">模块温度，单位为摄氏度。</ArgTableRow>
<ArgTableRow arg="sfp-supply-voltage" typ="num">模块供电电压，单位为伏特。</ArgTableRow>
<ArgTableRow arg="sfp-tx-bias-current" typ="num">模块的 TX 偏置电流，单位为毫安。</ArgTableRow>
<ArgTableRow arg="sfp-tx-power" typ="num">模块发射的光功率，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="sfp-rx-power" typ="num">模块接收的光功率，单位为 dBm。</ArgTableRow>
<ArgTableRow arg="sfp-mac" typ="macAddr"></ArgTableRow>
<ArgTableRow arg="phy-regs" typ="multi { array-id, method: string
 }"></ArgTableRow>
<ArgTableRow arg="eeprom-checksum" typ="enum (bad | good)">模块的 EEPROM 校验和是否正确。校验和错误的模块不显示 EEPROM 信息，因此也不显示其 DDM 值。</ArgTableRow>
<ArgTableRow arg="eeprom" typ="string">模块的原始 EEPROM 内容。</ArgTableRow>
</ArgTable>
