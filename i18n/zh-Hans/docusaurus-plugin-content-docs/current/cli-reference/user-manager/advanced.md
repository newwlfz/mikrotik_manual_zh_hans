---
sidebar_key: "cli-reference/user-manager/advanced"
sidebar_position: 1
title: "advanced"
source: https://manual.mikrotik.com/docs/cli-reference/user-manager/advanced
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T02:51:25.099Z"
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
<ArgTableRow arg="web-private-username" typ="string">Web 服务器 `/um/PRIVATE/` 文件夹的用户名，该文件夹中存放生成的凭据和报告。当该文件夹为空时，无法打开。</ArgTableRow>
<ArgTableRow arg="web-private-password" typ="string">`/um/PRIVATE/` 文件夹的密码。</ArgTableRow>
<ArgTableRow arg="paypal-allow" typ="bool">允许用户在网页上使用 PayPal 购买配置文件。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="paypal-use-sandbox" typ="bool">使用 PayPal 的测试环境。默认值：`no`。</ArgTableRow>
<ArgTableRow arg="paypal-user" typ="string">PayPal API 账户的用户名。</ArgTableRow>
<ArgTableRow arg="paypal-password" typ="string">PayPal API 账户的密码。</ArgTableRow>
<ArgTableRow arg="paypal-signature" typ="string">PayPal API 账户的签名。</ArgTableRow>
<ArgTableRow arg="paypal-currency" typ="string">配置文件 `price` 的货币。默认：`USD`。</ArgTableRow>
</ArgTable>
