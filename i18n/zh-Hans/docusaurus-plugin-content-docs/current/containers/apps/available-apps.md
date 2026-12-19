---
sidebar_key: "containers/apps/available-apps"
sidebar_position: 1
title: "List of available Apps"
description: 'Reference list of the container apps in the RouterOS app catalog, with a short description of each and the CPU architectures it supports.'
source: https://manual.mikrotik.com/docs/containers/apps/available-apps
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T03:18:38.219Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

本页列出 RouterOS [Apps](/docs/containers/apps) 目录中的应用。路由器只显示支持其 CPU 架构的应用，因此某些设备上 `/app` 中的列表会更短。设备的架构在 `/system/resource` 中以 `architecture-name` 显示。要在路由器上查看该目录，请运行 `/app/print`。

| 应用 | 说明 | 架构 |
| --- | --- | --- |
| homeassistant-thread | 适用于 hAP be³ Media 的 Home Assistant，支持 Matter 和 Thread。原名 `ha-otbr-matter`。请参阅 [Pair Claire with Home Assistant](/docs/containers/user-guides/claire-homeassistant)。 | arm64, x86 |
| backrest | 基于 Web 的备份解决方案，支持本地和云存储后端 | arm, arm64, x86 |
| birdnet-go | 实时 BirdNET 声景分析器 | arm64, x86 |
| caddy | Caddy 2 是一款功能强大、面向企业、开源的 Web 服务器，使用 Go 编写，支持自动 HTTPS。 | arm, arm64, x86 |
| calibre-web | 使用现有 Calibre 数据库浏览、阅读和下载电子书的简洁接口 | arm64, x86 |
| chr | Cloud Hosted Router - RouterOS 虚拟机 | arm64, x86 |
| cinny | 主要注重简洁、优雅和安全接口的 Matrix 客户端 | arm64, x86 |
| cloudflared | Cloudflare Tunnel 客户端，该守护进程通过 Cloudflare 边缘节点对外暴露私有服务。 | arm64, x86 |
| code-server | code-server 是在远程服务器上运行的 VS Code，可通过浏览器访问。 | arm64, x86 |
| continuwuity | Continuwuity 是由社区驱动、使用 Rust 编写的 Matrix 主服务器 | arm64, x86 |
| convertx | ConvertX 是自托管的在线文件转换器 | arm64, x86 |
| copyparty | 使用任意 Web 浏览器，将几乎任何设备变为支持断点续传上传/下载的文件服务器 | arm, arm64, x86 |
| cryptpad | CryptPad 是一款端到端加密的开源协作办公套件。 | arm64, x86 |
| diagrams-net | diagrams.net（原名 draw.io）是免费的自托管绘图软件。 | arm64, x86 |
| docker-with-dockge | 美观、易用、响应式的自托管 docker compose.yaml 栈管理工具。 | arm64, x86 |
| docker-with-komodo | Komodo 是一款 Web 应用，为管理服务器、构建、部署和自动化流程提供结构化支持。 | arm64, x86 |
| docker-with-portainer | Portainer Community Edition（CE）是一个轻量级平台，可轻松交付容器化应用。 | arm64, x86 |
| docmost | 为团队打造的现代 wiki 和文档平台 | arm64, x86 |
| elasticsearch | 开源分布式搜索和分析引擎，专为速度、规模和 AI 应用而构建 | arm64, x86 |
| element | 注重可用性、无障碍性和广泛兼容性的 Matrix 客户端 | arm64, x86 |
| excalidraw | 用于绘制手绘风格图表的虚拟白板 | arm, arm64, x86 |
| filegator | 免费、开源、自托管的 Web 应用，用于管理文件和文件夹。 | arm, arm64, x86 |
| firefox | 由 Mozilla Foundation 开发的免费开源 Web 浏览器 | arm64, x86 |
| forgejo | Forgejo 是自托管的轻量级软件代码托管平台。安装简单、维护量低，开箱即用。 | arm, arm64, x86 |
| fossil | 简单、高可靠性的分布式 SCM（软件配置管理）系统 | arm, arm64, x86 |
| frigate | 围绕实时 AI 目标检测构建的开源 NVR。所有处理均在本机硬件上本地完成，摄像头画面绝不会离开您的家庭。 | arm64, x86 |
| gitea | 带 Web 接口的自托管 Git 服务 | arm64, x86 |
| gitlab | Git 源代码仓库托管平台 | arm64, x86 |
| goaway | 带 Web 接口的轻量级 DNS 服务器，用于广告拦截和 DNS 过滤 | arm, arm64, x86 |
| grafana | 开源的分析和交互式可视化 Web 应用 | arm, arm64, x86 |
| hedgedoc | 支持实时协作的协作式 Markdown 编辑器 | arm64, x86 |
| hermes-agent | Nous Research 的 Hermes Agent 网关和仪表板 | arm64, x86 |
| home-assistant | 家庭自动化软件 | arm64, x86 |
| immich | Immich 是高性能的自托管照片和视频备份解决方案 | arm64, x86 |
| influxdb | InfluxDB 是时序数据平台，专为处理高写入和高查询负载而设计 | arm64, x86 |
| inventree | 开源库存管理系统，提供直观的零件管理和库存控制。 | arm64, x86 |
| jackett | 为您常用的 torrent 跟踪器提供 API 支持 | arm64, x86 |
| jellyfin | 免费开源的媒体服务器 | arm64, x86 |
| jupyter-notebook | 用于笔记本、代码和数据的基于 Web 的交互式开发环境 | arm64, x86 |
| kimai | Kimai 是免费开源的时间跟踪工具，专为自由职业者、代理机构和公司设计 | arm64, x86 |
| librenms | 基于 PHP/MySQL 的自动发现网络监控系统 | arm64, x86 |
| librespeed | 免费开源的测速工具。无需 Flash，无需 Java，无需 Websocket，无任何花哨噱头。 | arm64, x86 |
| lidarr | Lidarr 是面向 Usenet 和 BitTorrent 用户的音乐收藏管理器。 | arm64, x86 |
| livebook | 使用交互式 Elixir 笔记本自动化代码和数据工作流 | arm64, x86 |
| lorawan-stack | 开源 LoRaWAN 网络栈，适用于大型、全球性和地理分布式的公共与私有网络，也适用于较小的网络 | arm64, x86 |
| mediamanager | MediaManager 是一款用于管理电视和电影库的现代软件。它旨在替代 Sonarr、Radarr、Overseerr、Unpackerr 和 Jellyseerr。支持使用 TVDB 和 TMDB 获取元数据，支持 OIDC 和 OAuth 2.0 身份验证，并支持 Prowlarr 和 Jackett。 | arm64, x86 |
| metube | youtube-dl 的 Web GUI（使用 yt-dlp 分支），支持播放列表。可从 YouTube 及数十个其他站点下载视频。 | arm64, x86 |
| mikrodash | 终极 MikroTik RouterOS 仪表板。 | arm64, x86 |
| mosquitto | Eclipse Mosquitto MQTT 消息代理 | arm, arm64, x86 |
| myip | IP 信息工具，提供有关您的 IP 地址和网络的详细信息 | arm64, x86 |
| n8n | 用于连接应用和服务的工作流自动化工具 | arm64, x86 |
| netbox | 用于对现代网络进行建模和文档化的解决方案 | arm64, x86 |
| nextcloud | 自托管生产力平台，提供私有且安全的文件共享、协作等功能 | arm, arm64, x86 |
| nextcloud-whiteboard | Nextcloud 的官方白板应用。可创建并共享白板，支持实时协作。 | arm, arm64, x86 |
| nocodb | 将任意数据库转变为协作工作区的无代码平台 | arm64, x86 |
| nodered | 面向事件驱动应用的低代码编程 | arm64, x86 |
| ntfy | Ntfy 可通过简单的 HTTP PUT 或 POST 请求，从任意计算机的脚本向您的手机或桌面发送推送通知 | arm, arm64, x86 |
| nzbget | Nzbget 是 Usenet 下载器，可根据 nzb 文件中提供的信息下载 | arm64, x86 |
| odoo | Odoo 是一套开源业务应用套件，涵盖公司的各种需求：CRM、电子商务、会计、库存、销售点、项目管理等。 | arm64, x86 |
| onlyoffice-docs | ONLYOFFICE Document Server 是在线办公套件，包含文本、电子表格和演示文稿的查看器与编辑器，完全兼容 Office Open XML 格式：.docx、.xlsx、.pptx，并支持实时协作编辑。 | arm64, x86 |
| opencloud | 开源、符合 GDPR 的文件管理和协作平台，专为安全的数据控制和数字主权而设计 | arm64, x86 |
| opencloud-extended | 添加了 Collabora Online、Radicale 和 Apache Tika 的 OpenCloud | arm64, x86 |
| openwebrx | 简单的基于 Web 的软件定义无线电接收器 | arm, arm64, x86 |
| openwebui-ollama | 友好的 LLM WebUI（原名 Ollama WebUI），与 Ollama 捆绑提供 | arm64, x86 |
| otbr | OpenThread Border Router，针对与 hAP be³ Media 配合使用进行了优化 | arm, arm64, x86 |
| paperless-ngx | Paperless-ngx 是由社区支持的开源文档管理系统，可将纸质文档转换为可搜索的在线档案，让您少用纸张。 | arm64, x86 |
| partdb | Part-DB 是用于整理电子电路中零件和元件的基于 Web 的工具 | arm, arm64, x86 |
| pihole | 全网范围的广告拦截 | arm, arm64, x86 |
| plex | Plex 可整理个人媒体库中的视频、音乐和照片，并将它们流式传输到智能电视、流媒体盒子和移动设备 | arm64, x86 |
| pmacct-netflow | 基于 Pmacct 的 netflow 收集器，带数据库和示例 Grafana 仪表板可视化 | arm64, x86 |
| prowlarr | Prowlarr 是基于流行的 arr .net/reactjs 技术栈构建的索引器管理器/代理，用于与各种 PVR 应用集成。Prowlarr 同时支持 Torrent Tracker 和 Usenet Indexer。它与 Sonarr、Radarr、Lidarr 和 Readarr 无缝集成，提供完整的索引器管理，无需为每个应用单独设置索引器（全部由它完成）。 | arm64, x86 |
| rabbitmq | 开源多协议消息代理，支持 AMQP 和 MQTT | arm, arm64, x86 |
| radarr | Radarr 是面向 Usenet 和 BitTorrent 用户的电影收藏管理器 | arm64, x86 |
| redlib | 使用 Rust 编写的 Reddit 私密前端 | arm, arm64, x86 |
| restic-server | 面向 Restic 备份客户端的 REST 服务器，支持远程备份 | arm, arm64, x86 |
| roundcube | 基于 Web 的 IMAP 电子邮件客户端，界面现代 | arm, arm64, x86 |
| rustfs | 兼容 Amazon S3 的高性能对象存储服务器 | arm64, x86 |
| searxng | 尊重隐私、可自由定制的元搜索引擎 | arm, arm64, x86 |
| smokeping | SmokePing 是一款高级延迟测量工具。可测量、存储并显示延迟、延迟分布和数据包丢失。 | arm64, x86 |
| snipeit | 开源资产管理 | arm64, x86 |
| solr | 开源企业级搜索平台 | arm64, x86 |
| sonarr | Sonarr 是专为 Usenet 和 BitTorrent 用户打造的个性化视频录制器 | arm64, x86 |
| sonatype-nexus | 所有内部和第三方二进制文件、组件、软件包及 AI 模型的单一可信来源 | arm64, x86 |
| speedketchup | 定期运行互联网速度测试，并借助内置 Web 服务器存储和显示结果 | arm, arm_v5, arm64, x86 |
| stalwart | 开源强大平台，将现代电子邮件和协作功能与无与伦比的安全性、速度和可扩展性相结合。 | arm64, x86 |
| syncthing | 持续文件同步程序。可在两台或多台计算机之间同步文件 | arm64, x86 |
| technitium | Technitium DNS Server 是一款开源的权威及递归 DNS 服务器，可用于自托管 DNS 服务器，以满足隐私和安全需求。 | arm, arm64, x86 |
| transmission | BitTorrent 客户端 | arm64, x86 |
| upsnap | 使用 SvelteKit、Go 和 PocketBase 编写的简单 Wake on LAN Web 应用 | arm, arm64, x86 |
| uptime-kuma | 自托管监控工具 | arm, arm64, x86 |
| urbackup-client | UrBackup 客户端，用于将数据备份到 UrBackup 服务器 | arm, arm64, x86 |
| urbackup-server | 带 Web 管理接口的客户端/服务器网络备份系统 | arm64, x86 |
| vaultwarden | Bitwarden Client API 的另一种服务器实现，使用 Rust 编写，兼容官方 Bitwarden 客户端 | arm, arm64, x86 |
| victoria-logs | VictoriaMetrics 提供的快速、经济且易用的日志数据库。简单而强大的解决方案 | arm, arm_v5, arm64, x86 |
| victoria-metrics | 单个易于部署的二进制文件中的快速、经济、可扩展的 TSDB。 | arm, arm_v5, arm64, x86 |
| viseron | 自托管、纯本地的 NVR 和 AI 计算机视觉软件。提供目标检测、运动检测、人脸识别等功能，让您能够监控住宅、办公室或任何想要监控的场所。 | arm, arm64, x86 |
| warracker | 用于跟踪保修和产品信息的 Web 应用 | arm64, x86 |
| wbo | WBO 是在线协作白板，简单、易用且开源 | arm64, x86 |
| webtop | 基于 Alpine 的 Container，可通过任意现代 Web 浏览器使用 XFCE 桌面环境。 | arm64, x86 |
| wordpress | 用于网站和博客的内容管理系统 | arm64, x86 |
| zabbix | 企业级开源网络监控 | arm64, x86 |
| zulip | Zulip 是一款有条理的团队聊天应用，适用于各种规模的分布式团队。 | arm64, x86 |
