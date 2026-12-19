---
sidebar_key: "cli-reference/user-manager/advanced"
sidebar_position: 1
title: "advanced"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/advanced
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T02:21:11.372Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## user-manager/advanced {#user-manageradvanced}
**软件包：** userman-5
**类型：** 设置目录

网页设置以及 PayPal 支付的设置。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="web-private-username" typ="string">User name for the `/um/PRIVATE/` folder of the web server, which has the generated vouchers and reports. While it is empty, the folder cannot be opened.</ArgTableRow>
<ArgTableRow arg="web-private-password" typ="string">Password for the `/um/PRIVATE/` folder.</ArgTableRow>
<ArgTableRow arg="paypal-allow" typ="bool">Lets users buy profiles with PayPal on the web page. Default: `no`.</ArgTableRow>
<ArgTableRow arg="paypal-use-sandbox" typ="bool">Uses the test environment of PayPal. Default: `no`.</ArgTableRow>
<ArgTableRow arg="paypal-user" typ="string">User name of the PayPal API account.</ArgTableRow>
<ArgTableRow arg="paypal-password" typ="string">Password of the PayPal API account.</ArgTableRow>
<ArgTableRow arg="paypal-signature" typ="string">Signature of the PayPal API account.</ArgTableRow>
<ArgTableRow arg="paypal-currency" typ="string">Currency of the `price` of the profiles. Default: `USD`.</ArgTableRow>
</ArgTable>
