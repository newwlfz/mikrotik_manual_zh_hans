---
sidebar_key: "cli-reference/system/ptp/monitor"
sidebar_position: 1
title: "monitor"
source: https://manual.mikrotik.com/docs/cli-reference/system/ptp/monitor
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## system/ptp/monitor 
**Conditions:** !smips
**系统能力：** ptp
**类型：** Command
显示 PTP 配置文件实例的详细状态和同步精度，`monitor <number or name>`。

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="name" typ="string">PTP 配置实例的名称</ArgTableRow>
<ArgTableRow arg="clock-id" typ="string">本地时钟的标识符</ArgTableRow>
<ArgTableRow arg="priority1" typ="num">grandmaster 选举中的本地 priority1 值</ArgTableRow>
<ArgTableRow arg="priority2" typ="num">grandmaster 选举中的本地 priority2 值</ArgTableRow>
<ArgTableRow arg="i-am-gm" typ="bool">该设备是否为 grandmaster 时钟</ArgTableRow>
<ArgTableRow arg="gm-clock-id" typ="string">grandmaster 时钟的标识符</ArgTableRow>
<ArgTableRow arg="gm-priority1" typ="num">grandmaster 时钟的 priority1</ArgTableRow>
<ArgTableRow arg="gm-priority2" typ="num">grandmaster 时钟的 priority2</ArgTableRow>
<ArgTableRow arg="master-clock-id" typ="string">PTP 路径中主时钟（grandmaster clock 或边界时钟）的标识符</ArgTableRow>
<ArgTableRow arg="slave-port" typ="iface_enum">面向主时钟连接的本地端口</ArgTableRow>
<ArgTableRow arg="freq-drift" typ="num">主时钟与从时钟之间的频率漂移，单位为十亿分之一（ppb）</ArgTableRow>
<ArgTableRow arg="offset" typ="num">主时钟与从时钟之间的时间差，单位为纳秒</ArgTableRow>
<ArgTableRow arg="slave-port-delay" typ="num">测量两个时钟之间数据包的延迟，单位为纳秒（线缆和收发器的长度会影响结果）</ArgTableRow>
</ArgTable>
