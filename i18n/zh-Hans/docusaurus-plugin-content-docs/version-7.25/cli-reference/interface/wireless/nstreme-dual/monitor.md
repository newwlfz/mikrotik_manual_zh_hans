---
title: "monitor"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/interface/wireless/nstreme-dual/monitor
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-15T07:48:17.759Z"
translation_provider: "opencode-go"
translation_model: "muse-ember-1.1-free"
translation_source: "tm"
---

-----------

## interface/wireless/nstreme-dual/monitor 
**软件包：** wireless-rep
**类型：** 命令

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="rx-signal-strength" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-signal-strength" typ="num"></ArgTableRow>
<ArgTableRow arg="rx-rate" typ="string"></ArgTableRow>
<ArgTableRow arg="tx-rate" typ="string"></ArgTableRow>
<ArgTableRow arg="connected" typ="bool"></ArgTableRow>
<ArgTableRow arg="packets" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="bytes" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="frames" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="frame-bytes" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="hw-frames" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="hw-frame-bytes" typ="composite { tx: num
, rx: num
 }"></ArgTableRow>
<ArgTableRow arg="tx-retries-timeout" typ="num"></ArgTableRow>
<ArgTableRow arg="tx-retries-lost" typ="num"></ArgTableRow>
<ArgTableRow arg="rx-bad-seqs" typ="num"></ArgTableRow>
<ArgTableRow arg="rx-duplicates" typ="num"></ArgTableRow>
</ArgTable>
