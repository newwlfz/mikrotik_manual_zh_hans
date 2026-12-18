---
sidebar_key: "cli-reference/ip/proxy/reset-html"
sidebar_position: 11
title: "reset-html"
source: https://manual.mikrotik.com/docs/cli-reference/ip/proxy/reset-html
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-18T11:19:16.107Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "tm"
---

-----------

## ip/proxy/reset-html 
**类型：** 命令

将代理错误页面的默认模板写入路由器上的文件 `webproxy/error.html`，并替换已修改的副本。代理使用此文件构建错误页面，例如 [`/ip/proxy/access`](/docs/cli-reference/ip/proxy/access) 拒绝请求时显示的页面，因此可编辑此文件；代理会立即使用修改后的文件。若不存在此文件，代理将使用内置的相同页面。模板使用变量 `$(status)`、`$(url)`、`$(error)`、`$(admin)`（`cache-administrator` 设置）和 `$(signature)`，以及块 `$(if error)` ... `$(endif)`。概览请参阅 [Web Proxy](/docs/network-management/proxy/web-proxy)。
