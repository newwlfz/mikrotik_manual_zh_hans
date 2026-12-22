---
sidebar_key: "cli-reference/user-manager/payment"
sidebar_position: 7
title: "payment"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/payment
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/payment 
**软件包：** userman-5
**类型：** 目录

用户针对配置文件的付款。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="user" typ="enum">付款的用户。</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">用户购买的配置文件。</ArgTableRow>
<ArgTableRow arg="price" typ="num">付款金额。</ArgTableRow>
<ArgTableRow arg="currency" typ="string">付款货币。</ArgTableRow>
<ArgTableRow arg="trans-start" typ="date">事务开始时的日期和时间。</ArgTableRow>
<ArgTableRow arg="trans-end" typ="alt { constant: enum (not-finished) { not-finished:0 }
, date: date
 }">事务结束时的日期和时间。</ArgTableRow>
<ArgTableRow arg="trans-status" typ="enum (started | pending | approved | declined | error | timeout | aborted | user-approved)">事务状态：`started`、`pending`、`approved`、`declined`、`error`、`timeout`、`aborted`、`user-approved`。只有 `approved` 才是已完成的付款。</ArgTableRow>
<ArgTableRow arg="method" typ="enum (paypal | authorize-net)">事务的支付服务（PayPal）。</ArgTableRow>
<ArgTableRow arg="user-message" typ="string"></ArgTableRow>
</ArgTable>
