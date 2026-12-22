---
sidebar_key: "cli-reference/system/license"
title: "license"
source: https://manual.mikrotik.com/docs/cli-reference/system/license
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## system/license
**类型：** 设置目录

<ArgTable c1="Read-only Argument" c2="Type" c3="Description">
<ArgTableRow arg="software-id" typ="string" syscap="nochr">MikroTik 硬件和 x86 系统的唯一标识符，用于授权许可。绑定到设备存储。</ArgTableRow>
<ArgTableRow arg="old-software-id" typ="string" syscap="nochr">上一软件 ID，在 ID 发生变化时显示。</ArgTableRow>
<ArgTableRow arg="nlevel" typ="num" syscap="nochr">许可级别编号（0-6）。</ArgTableRow>
<ArgTableRow arg="features" typ="ubit (AP, synchronous, radiolan, wireless, extra-channels, , , )" syscap="nochr">已授权功能的位掩码。</ArgTableRow>
<ArgTableRow arg="expires-in" typ="time" syscap="nochr">距离试用许可证到期剩余的时间。</ArgTableRow>
<ArgTableRow arg="system-id" typ="string" syscap="chr">CHR 实例的唯一标识符，用于授权。许可证与 CHR 系统 ID 直接绑定。</ArgTableRow>
<ArgTableRow arg="level" typ="enum (free | p1 | p10 | p-unlimited) { free:0, p1:1, p10:2, p-unlimited:3 }" syscap="chr">当前 CHR 许可证级别。</ArgTableRow>
<ArgTableRow arg="limited-upgrades" typ="bool" syscap="chr">指示 RouterOS 升级是否受限。当值为 `yes` 时，无法升级 RouterOS，且软件包变更被禁用。</ArgTableRow>
<ArgTableRow arg="next-renewal-at" typ="date" syscap="chr">路由器下次尝试联系 MikroTik 许可服务器的时间。</ArgTableRow>
<ArgTableRow arg="deadline-at" typ="date" syscap="chr">必须成功与许可服务器通信的最晚时间。</ArgTableRow>
</ArgTable>
