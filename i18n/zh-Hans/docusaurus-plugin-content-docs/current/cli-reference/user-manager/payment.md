---
sidebar_key: "cli-reference/user-manager/payment"
sidebar_position: 7
title: "payment"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/payment
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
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
<ArgTableRow arg="user" typ="enum">User who paid.</ArgTableRow>
<ArgTableRow arg="profile" typ="enum">Profile that the user bought.</ArgTableRow>
<ArgTableRow arg="price" typ="num">Amount of the payment.</ArgTableRow>
<ArgTableRow arg="currency" typ="string">Currency of the payment.</ArgTableRow>
<ArgTableRow arg="trans-start" typ="date">Date and time when the transaction started.</ArgTableRow>
<ArgTableRow arg="trans-end" typ="alt { constant: enum (not-finished) { not-finished:0 }
, date: date
 }">Date and time when the transaction ended.</ArgTableRow>
<ArgTableRow arg="trans-status" typ="enum (started | pending | approved | declined | error | timeout | aborted | user-approved)">Status of the transaction: `started`, `pending`, `approved`, `declined`, `error`, `timeout`, `aborted`, `user-approved`. Only `approved` is a complete payment.</ArgTableRow>
<ArgTableRow arg="method" typ="enum (paypal | authorize-net)">Payment service of the transaction (PayPal).</ArgTableRow>
<ArgTableRow arg="user-message" typ="string"></ArgTableRow>
</ArgTable>
