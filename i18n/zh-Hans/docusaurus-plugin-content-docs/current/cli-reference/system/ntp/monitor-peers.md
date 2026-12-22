---
sidebar_key: "cli-reference/system/ntp/monitor-peers"
sidebar_position: 3
title: "monitor-peers"
source: https://manual.mikrotik.com/docs/cli-reference/system/ntp/monitor-peers
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/ntp/monitor-peers
**类型：** 命令

持续显示客户端视角下的时间源，并在原地更新。启用 `use-local-clock` 时，也会包含本地参考时钟（127.127.1.0）。详见 [NTP](../../../system-information-and-utilities.md) 指南。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="type" typ="string">关联类型，例如 `ucast-client` 表示单播服务器。</ArgTableRow>
<ArgTableRow arg="address" typ="address (flags=46)">来自服务器列表的对等体地址，或 127.127.1.0 表示本地参考时钟。</ArgTableRow>
<ArgTableRow arg="refid" typ="string">参考 ID：对等体的时间源（通常是该对等体自身的上游源地址）。在对等体未同步时为空。</ArgTableRow>
<ArgTableRow arg="stratum" typ="num">对等体公布的层级。16 表示未同步。</ArgTableRow>
<ArgTableRow arg="hpoll" typ="num">到该对端的当前轮询间隔，以 2 的幂表示，单位为秒（6 = 64 秒）。</ArgTableRow>
<ArgTableRow arg="ppoll" typ="num">对端请求的轮询间隔，以 2 的幂表示，单位为秒。</ArgTableRow>
<ArgTableRow arg="root-delay" typ="num">从对端到根（stratum 1）时间源的总往返延迟。</ArgTableRow>
<ArgTableRow arg="root-disp" typ="num">对端相对于根时间源的最大误差。</ArgTableRow>
<ArgTableRow arg="offset" typ="num">对端相对于本地时钟的估计时钟偏移。</ArgTableRow>
<ArgTableRow arg="delay" typ="num">到对端的往返延迟。</ArgTableRow>
<ArgTableRow arg="disp" typ="num">对端的离散度：其时间累积的测量误差。</ArgTableRow>
<ArgTableRow arg="jitter" typ="num">连续样本之间偏移的变化。</ArgTableRow>
</ArgTable>
