---
sidebar_key: "cli-reference/ip/service/webserver"
sidebar_position: 1
title: "webserver"
source: https://manual.mikrotik.com/docs/cli-reference/ip/service/webserver
captured_at: '2026-12-21T10:04:37.938Z'
translated_at: "2026-12-22T01:43:17.375Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "tm"
---

-----------

## ip/service/webserver
**类型：** 设置目录

单独启用或禁用路由器 Web 服务器的各个部分，HTTP（`-plain` 设置，由 `www` 服务提供）和 HTTPS（`-secure` 设置，由 `www-ssl` 服务提供）的设置分别独立。所有部分默认启用。禁用的部分返回 `403 Forbidden`，其他部分继续工作，因此例如可以只通过 HTTPS 提供 REST API，而不提供 WebFig。Web 服务器的端口、允许的地址和证书在 [`/ip/service`](/docs/cli-reference/ip/service/docs/cli-reference/ip/service) 中设置。有关 REST API，请参阅 [REST API](../../../developer-guides/rest-api.md)。

<ArgTable c1="Argument" c2="Type" c3="Description">
<ArgTableRow arg="index-plain" typ="bool">通过 HTTP 提供主页（登录页面）以及 `/favicon.png` 等静态文件。仅当 `webfig-plain` 和 `graphs-plain` 也设置为 `no` 时才会生效；此时，主页、静态文件和未知路径通过 HTTP 返回 403，而 REST API 仍可正常使用。默认值：yes。</ArgTableRow>
<ArgTableRow arg="webfig-plain" typ="bool">通过 HTTP 在 `/webfig/` 提供 WebFig。默认值：yes。</ArgTableRow>
<ArgTableRow arg="graphs-plain" typ="bool">通过 HTTP 在 `/graphs/` 提供 Graphs。默认值：yes。</ArgTableRow>
<ArgTableRow arg="rest-plain" typ="bool">通过 HTTP 在 `/rest` 提供 [REST API](../../../developer-guides/rest-api.md)。设置为 `no` 时，通过 HTTP 的 REST 请求返回 403，HTTPS 不受影响。默认值：yes。</ArgTableRow>
<ArgTableRow arg="crl-plain" typ="bool">可通过 HTTP 从 `/crl/` 下载证书吊销列表。默认：是。</ArgTableRow>
<ArgTableRow arg="scep-plain" typ="bool">SCEP 服务器通过 HTTP 在 `/scep/` 提供服务。默认：是。</ArgTableRow>
<ArgTableRow arg="acme-plain" typ="bool">通过 HTTP 响应位于 `/.well-known/acme-challenge/` 的 ACME HTTP-01 质询请求。默认：是。</ArgTableRow>
<ArgTableRow arg="index-secure" typ="bool">主页（登录页）和 `/favicon.png` 等静态文件支持通过 HTTPS 访问。仅当 `webfig-secure` 和 `graphs-secure` 也均为 `no` 时生效；此时，主页和静态文件通过 HTTPS 返回 403，而 REST API 仍可正常工作。默认：是。</ArgTableRow>
<ArgTableRow arg="webfig-secure" typ="bool">通过 HTTPS 访问位于 `/webfig/` 的 WebFig。默认：是。</ArgTableRow>
<ArgTableRow arg="graphs-secure" typ="bool">通过 HTTPS 访问位于 `/graphs/` 的 Graphs。默认：是。</ArgTableRow>
<ArgTableRow arg="rest-secure" typ="bool">通过 HTTPS 访问位于 `/rest` 的 [REST API](../../../developer-guides/rest-api.md)。设为 `no` 时，通过 HTTPS 的 REST 请求会返回 403，HTTP 不受影响。默认：是。</ArgTableRow>
</ArgTable>
