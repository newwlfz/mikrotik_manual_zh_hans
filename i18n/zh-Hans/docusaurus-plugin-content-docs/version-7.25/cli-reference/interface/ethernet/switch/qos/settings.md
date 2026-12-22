---
title: "settings"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/ethernet/switch/qos/settings
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/settings
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="multicast-buffers" typ="num">多播流量的最大数据包缓冲区数量（占总缓冲区内存的百分比）。</ArgTableRow>
<ArgTableRow arg="mirror-buffers" typ="num" syscap="!prestera-cpss">[镜像](../../../../../bridging-and-switching/marvell-prestera-switch-chip-features.md#mirroring)流量的最大数据包缓冲区数量（占总缓冲区内存的百分比）。</ArgTableRow>
<ArgTableRow arg="mirror-profile" typ="enum">要为[镜像](../../../../../bridging-and-switching/marvell-prestera-switch-chip-features.md#mirroring)数据包分配的 [QoS 配置文件](./profile.md)名称。</ArgTableRow>
<ArgTableRow arg="shared-buffers" typ="num">端口之间共享的最大数据包缓冲区数量（占总缓冲区内存的百分比）。将其设置为 0 会禁用缓冲区共享。剩余的缓冲区内存将在端口之间分配。
在使用**动态缓冲区**的新一代交换芯片上，所有缓冲区均被视为共享。交换芯片会根据当前拥塞程度自动调整端口和队列的缓冲区限制。使用 auto 值可使设备利用 100% 的可用缓冲区内存，在大多数场景下这是推荐的设置。在对延迟的要求高于避免丢包的特殊用例中，可以手动降低缓冲区限制。</ArgTableRow>
<ArgTableRow arg="lossless-buffers" typ="num" syscap="!prestera-ac3">如果设备支持多个共享缓冲区池，此设置可用于调整无损池的大小（占共享缓冲区内存的百分比，其中 100% 表示由 `shared-buffers` 设置分配的全部共享缓冲区）。例如，如果 shared-buffers=50 且 lossless-buffers=80，则无损池获得总缓冲区内存的 40%（50% 的 80%，即 “0.8 * 0.5 = 0.4”），有损池获得剩余 10% 的共享缓冲区。</ArgTableRow>
<ArgTableRow arg="lossless-traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" syscap="!prestera-ac3">无损流量类别的列表。</ArgTableRow>
<ArgTableRow arg="wred-threshold" typ="enum (low | medium | high) { low:1, medium:2, high:3 }" syscap="!prestera-ac3">超过共享队列上限（`queueX-shared-packet-cap` 或 `queueX-shared-byte-cap`）的数据包相对数量，超过该数量后将发生随机丢弃。此阈值仅适用于已启用[加权随机早期检测](../../../../../bridging-and-switching/quality-of-service.md#weighted-random-early-detection-wred)（`wred=yes`）且使用共享缓冲区（`use-shared-buffers=yes`）的队列。队列缓冲区填充水平越高，数据包丢弃概率就越高。`low` 阈值表示随机尾部丢弃开始得更晚；`high` 表示开始得更早。</ArgTableRow>
</ArgTable>
