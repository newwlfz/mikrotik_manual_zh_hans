---
title: "settings"
source: https://manual.mikrotik.com/docs/7.24/cli-reference/interface/ethernet/switch/qos/settings
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/ethernet/switch/qos/settings
**系统能力：** rbswitch 和 crs_prestera
**类型：** 设置目录

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="multicast-buffers" typ="num">组播流量的最大数据包缓冲区数量（占缓冲区总内存的百分比）</ArgTableRow>
<ArgTableRow arg="mirror-buffers" typ="num" syscap="!prestera-cpss">镜像流量的最大数据包缓冲区数量（占缓冲区总内存的百分比）</ArgTableRow>
<ArgTableRow arg="mirror-profile" typ="enum">应用于镜像数据包的 QoS 配置文件</ArgTableRow>
<ArgTableRow arg="shared-buffers" typ="num">端口之间共享的数据包缓冲区数量（占缓冲区总内存的百分比）</ArgTableRow>
<ArgTableRow arg="lossless-buffers" typ="num" syscap="!prestera-ac3">无损共享池的大小（占共享缓冲区的百分比）</ArgTableRow>
<ArgTableRow arg="lossless-traffic-class" typ="multi { array-id, tc: num [ .. 7]
 }" syscap="!prestera-ac3"></ArgTableRow>
<ArgTableRow arg="wred-threshold" typ="enum (low | medium | high) { low:1, medium:2, high:3 }" syscap="!prestera-ac3">开始随机尾部丢弃或 ECN 标记的相对队列填充水平</ArgTableRow>
</ArgTable>
