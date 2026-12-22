---
title: "upnp"
source: https://manual.mikrotik.com/docs/7.25/cli-reference/ip/upnp
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

-----------

## ip/upnp
**类型：** 设置目录

Universal Plug and Play （UPnP） 服务设置。该服务在每个[内部接口](/docs/cli-reference/ip/interfaces)的 UDP 端口 1900 上响应 SSDP 发现，在 TCP 端口 2828 上响应控制连接。此菜单中的任何更改都会重启服务：所有动态端口映射将被删除，客户端必须重新请求。配置示例请参阅 [UPnP 指南页面](../../firewall-and-quality-of-service/upnp.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="enabled" typ="bool">启用 UPnP 服务。默认：no。</ArgTableRow>
<ArgTableRow arg="allow-disable-external-interface" typ="bool">允许内部接口上的 UPnP 客户端无需任何身份验证即可使用 `ForceTermination` 操作禁用路由器的外部接口。UPnP 标准要求此操作能够生效；将其设置为 `no`，以避免本地客户端中断 Internet 连接。以这种方式禁用外部接口还会移除其动态端口映射。默认：no。</ArgTableRow>
<ArgTableRow arg="show-dummy-rule" typ="bool">当客户端枚举端口映射时，将非活动的占位端口映射（端口 0、客户端 0.0.0.0、描述“Dummy inactive rule for windows to work”）作为第一项报告。这是针对不存在任何端口映射时行为异常的客户端应用程序的变通方法。该虚拟条目从不出现在 `/ip/firewall/nat` 中。默认：yes。</ArgTableRow>
</ArgTable>
