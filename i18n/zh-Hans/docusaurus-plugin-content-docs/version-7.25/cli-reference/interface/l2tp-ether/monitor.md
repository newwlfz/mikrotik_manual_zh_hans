---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/l2tp-ether/monitor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T02:17:05.621Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## interface/l2tp-ether/monitor 
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="status" typ="string">当前连接状态。</ArgTableRow>
<ArgTableRow arg="circuit-id" typ="string">L2TPv3 电路标识符。</ArgTableRow>
<ArgTableRow arg="cookie-length" typ="num">L2TPv3 cookie 长度。</ArgTableRow>
<ArgTableRow arg="header-format" typ="string">L2TPv3 报头格式。</ArgTableRow>
<ArgTableRow arg="l2-sublayer" typ="bool">L2 子层是否启用。</ArgTableRow>
<ArgTableRow arg="remote-sess-id" typ="num">远程会话 ID。</ArgTableRow>
<ArgTableRow arg="local-sess-id" typ="num">本地会话 ID。</ArgTableRow>
<ArgTableRow arg="control-conn-id" typ="num">控制连接 ID。</ArgTableRow>
<ArgTableRow arg="peer-address" typ="string">已连接对端的 IP 地址。</ArgTableRow>
<ArgTableRow arg="encoding" typ="string">使用的加密编码。</ArgTableRow>
<ArgTableRow arg="uptime" typ="time">连接正常运行时间。</ArgTableRow>
</ArgTable>
