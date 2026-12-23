---
sidebar_key: "cli-reference/interface/macsec"
title: "macsec"
source: https://manual.mikrotik.com/docs/cli-reference/interface/macsec
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-23T16:32:16.838Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## interface/macsec 
**Conditions:** !smips
**类型：** Directory

在以太网链路上创建 MACsec 接口，并查看其安全通道（SC）和安全关联（SA）统计信息。接口可以携带 `comment`，新接口默认启用。RouterOS 在两端对等设备上使用匹配的静态 CAK 和 CKN 值；不支持自动 dot1x 密钥下发。`tx-sc-*` 和 `rx-sc-*` 行是每个 SC 的聚合计数器，而 `tx-sa-*` 和 `rx-sa-*` 行是各个 SA 槽位的数组。有关配置、MTU、协商和故障排查，请参阅 [MACsec](/docs/cli-reference/interface/macsec)。

<ArgTable c1="Flag" c2="Name" c3="Description">
<ArgTableRow arg="I" typ="inactive">MACsec 接口未处于活动状态。</ArgTableRow>
<ArgTableRow arg="X" typ="disabled">MACsec 接口已通过配置禁用。</ArgTableRow>
<ArgTableRow arg="R" typ="running">MACsec 接口正在运行。</ArgTableRow>
<ArgTableRow arg="H" typ="hw-offloaded">该接口的 MACsec 处理已主动卸载到受支持的硬件。该标志并不仅仅表示硬件具备相应能力。</ArgTableRow>
</ArgTable>

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">MACsec 接口的名称。默认：`macsec1`。</ArgTableRow>
<ArgTableRow arg="mtu" typ="num">MACsec 接口上流量的最大传输单元，单位为字节。MACsec L2MTU 自动设置为父接口 L2MTU 减去 32 字节的 MACsec 开销，无法直接更改。默认：`1468`。</ArgTableRow>
<ArgTableRow arg="interface" typ="iface_enum" mandatory="1">用于创建 MACsec 的父以太网接口。一个父接口只能供一个 MACsec 接口使用。若父接口已属于某个网桥，则会生成无效的 MACsec 接口，详细信息为 `Interface is already a slave`；此时应将 MACsec 接口添加到网桥。</ArgTableRow>
<ArgTableRow arg="cak" typ="string">16 字节的预共享连接关联密钥（CAK），以 32 个十六进制字符输入。链路两端必须使用匹配的 CAK 和 CKN 值。使用 `print show-sensitive` 显示该值，以便在对端进行配置。默认：随机生成的 16 字节值。</ArgTableRow>
<ArgTableRow arg="ckn" typ="string">32 字节的连接关联名称（CKN），以 64 个十六进制字符输入。链路两端必须使用匹配的 CAK 和 CKN 值。默认值：随机生成的 32 字节值。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">提供有序加密套件列表和密钥服务器优先级的 MACsec 配置文件。默认值：`default`。</ArgTableRow>
</ArgTable>

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">
当前 MACsec 接口状态。
- `disabled` - 接口已禁用。
- `initializing` - MACsec 初始化正在进行中。
- `invalid` - 配置无法使用。例如，父接口已属于某个网桥。
- `negotiating` - MACsec Key Agreement 尚未建立可用的安全通道。请检查两端是否具有匹配的 CAK 和 CKN 值以及通用的密码套件。
- `open-encrypted` - 本地接口报告加密通道已打开。仅凭这一点并不能证明对端协商或端到端转发已成功。
</ArgTableRow>

<ArgTableRow arg="tx-untagged" typ="num">由于未应用 MACsec 保护，传输的帧不带 SecTAG。</ArgTableRow>
<ArgTableRow arg="rx-untagged" typ="num">在帧验证未设置为 Strict 时被接受的、不带 SecTAG 的接收帧。</ArgTableRow>
<ArgTableRow arg="tx-too-long" typ="num">因 MACsec 开销会使受保护帧过长而被丢弃的发送帧。</ArgTableRow>
<ArgTableRow arg="rx-no-tag" typ="num">在 Strict 验证要求存在 SecTAG 的情况下，因 SecTAG 缺失而被丢弃的接收帧。</ArgTableRow>
<ArgTableRow arg="rx-bad-tag" typ="num">因 SecTAG 格式错误或其他无效而被丢弃的接收帧。</ArgTableRow>
<ArgTableRow arg="rx-unknown-sci" typ="num">因 Secure Channel Identifier（SCI）未标识已知接收 SC 而丢弃的接收帧数量。</ArgTableRow>
<ArgTableRow arg="rx-no-sci" typ="num">因缺少 SCI 且无法标识接收 SC 而丢弃的接收帧数量。</ArgTableRow>
<ArgTableRow arg="rx-overrun" typ="num">因 SecY 接收或验证资源过载而丢弃的接收帧数量。</ArgTableRow>
<ArgTableRow arg="tx-sc-protected-byte" typ="multi { counter: num
 }">在此 TX SC 上以完整性保护但未加密方式发送的明文八位组总数。</ArgTableRow>
<ArgTableRow arg="tx-sc-protected-packet" typ="multi { counter: num
 }">此 TX SC 上在启用完整性保护但未加密的情况下发送的数据包总数。</ArgTableRow>
<ArgTableRow arg="tx-sc-encrypted-byte" typ="multi { counter: num
 }">此 TX SC 上在启用加密和完整性保护的情况下发送的明文八位组总数。</ArgTableRow>
<ArgTableRow arg="tx-sc-encrypted-packet" typ="multi { counter: num
 }">此 TX SC 上在启用加密和完整性保护的情况下发送的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-validated-byte" typ="multi { counter: num
 }">此 RX SC 上在未解密的情况下成功通过完整性校验的明文八位组总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-decrypted-byte" typ="multi { counter: num
 }">在此 RX SC 上成功解密并通过完整性校验的明文字节总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-unchecked" typ="multi { counter: num
 }">在此 RX SC 上，帧校验为 Disabled 时接收并接受、未经完整性校验的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-delayed" typ="multi { counter: num
 }">在此 RX SC 上启用重放保护时，接收到的顺序错误但位于重放窗口内的有效数据包总数。该计数器定义并不表示 RouterOS 中已启用重放保护。</ArgTableRow>
<ArgTableRow arg="rx-sc-ok" typ="multi { counter: num
 }">在此 RX SC 上成功校验的受保护数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-invalid" typ="multi { counter: num
 }">此 RX SC 上未通过完整性校验值（ICV）验证的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-late" typ="multi { counter: num
 }">此 RX SC 上在禁用重放保护时收到的有效数据包总数，这些数据包的数据包编号低于下一个预期数据包编号。</ArgTableRow>
<ArgTableRow arg="rx-sc-not-valid" typ="multi { counter: num
 }">此 RX SC 上因数据包编号未通过适用的有效性检查或重放窗口检查而被拒绝的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-not-using-sa" typ="multi { counter: num
 }">此 RX SC 上因引用了未使用的 SA 而被拒绝的数据包总数。</ArgTableRow>
<ArgTableRow arg="rx-sc-unused-sa" typ="multi { counter: num
 }">SA 未在使用中且因该 RX SC 上的验证未设为 Strict 而被接受的 SecTAGged、仅完整性帧（C=0）的聚合数量。</ArgTableRow>
<ArgTableRow arg="rx-sa-ok" typ="multi { counter: num
 }">使用该独立 RX SA 成功验证的数据包在每个 SA 槽位上的计数。</ArgTableRow>
<ArgTableRow arg="rx-sa-invalid" typ="multi { counter: num
 }">对于该独立 RX SA，ICV 验证失败的数据包在每个 SA 槽位上的计数。</ArgTableRow>
<ArgTableRow arg="rx-sa-not-valid" typ="multi { counter: num
 }">对于该独立 RX SA，数据包编号有效性检查失败的数据包在每个 SA 槽位上的计数。</ArgTableRow>
<ArgTableRow arg="rx-sa-not-using-sa" typ="multi { counter: num
 }">每个 SA 槽位中，此 RX SA 未使用期间与其关联的被拒绝数据包计数。</ArgTableRow>
<ArgTableRow arg="rx-sa-unused-sa" typ="multi { counter: num
 }">每个 SA 槽位中，此 SA 未使用期间收到的、仅完整性保护（C=0）且因验证不为 Strict 而被接受的 SecTAGged 帧计数。</ArgTableRow>
<ArgTableRow arg="tx-sa-protected" typ="multi { counter: num
 }">每个 SA 槽位中，使用此独立 TX SA 发送的完整性保护且未加密的数据包计数。</ArgTableRow>
<ArgTableRow arg="tx-sa-encrypted" typ="multi { counter: num
 }">每个 SA 槽位中，使用此独立 TX SA 发送的加密且完整性保护的数据包计数。</ArgTableRow>
</ArgTable>
