---
sidebar_key: "management-tools/webfig"
sidebar_position: 1
title: "WebFig"
description: "WebFig 是基于 Web 的 RouterOS 实用工具，无需额外软件即可进行监控、配置和故障排查。它支持 HTTPS 及证书管理（包括通配符证书），并通过 SSL/TLS 为路由器配置提供安全访问。"
tags:
  - 'webfig'
  - 'https'
  - 'terminal'
source: https://manual.mikrotik.com/docs/management-tools/webfig
captured_at: '2026-12-18T09:09:40.362Z'
translated_at: "2026-12-19T08:45:14.631Z"
translation_provider: "opencode-go"
translation_model: "deepseek-v4.1-flash"
translation_source: "llm"
---

## 简介 {#introduction}

WebFig 是基于 Web 的 RouterOS 管理工具，可用于配置、监控和排查路由器问题。它是 WinBox 的替代方案，布局与之相似，并且几乎可以访问 RouterOS 的全部功能。

作为一种与平台无关的工具，WebFig 可以在任何带浏览器的设备上管理路由器，无需安装特定平台的软件。

WebFig 支持三项主要功能：

- 配置 - 查看并修改路由器当前的配置。
- 监控 - 监控路由器状态、路由信息、接口统计、日志及其他运行数据。
- 故障排查 - 访问并使用 RouterOS 内置的诊断工具，例如 Ping、Traceroute、Packet Sniffer、Traffic Generator 等。

## 连接到路由器 {#connecting-to-a-router}

如[首次配置](/docs/getting-started/first-time-configuration)一节所述，设备默认可通过用户名 **admin** 访问，密码为空或使用设备标签上提供的默认密码（视型号而定）。打开 Web 浏览器，在地址栏中输入设备 IP 地址；默认情况下为 `192.168.88.1`。请确保管理设备配置为同一子网内的 IP 地址（例如 `192.168.88.2`），否则三层连通性将无法正常工作。

![WebFig login page with Login and Password fields and links to Apps, Graphs, License and Help](/img/0f36f8d8724f2e8b.png)

## Enable HTTPS

WebFig 通常仅在本地网络中使用：默认情况下，防火墙会阻止 WAN 端口上路由器的 Web 服务，可通过路由器的 LAN 地址（例如 `192.168.88.1`）访问路由器。启用 HTTPS 可加密此管理流量，使凭据和配置不会以明文形式通过 LAN 传输。

使用哪种证书取决于您访问路由器的方式：

- **通过 LAN IP 地址或内部主机名（常见情况）** — 使用在路由器上生成的自签名证书。公共证书颁发机构无法为 `192.168.88.1` 等私有地址签发证书，因此这是默认做法。
- **通过真实的公共域名** — 可使用 Let's Encrypt 的受公众信任证书，无需分发 CA 即可避免浏览器警告。仅当你确实通过该域名打开 WebFig 时才有帮助，因此它主要适用于通过公共域名而非 LAN IP 管理的路由器（将在下一节说明）。

### 使用来自自有 CA 的证书 {#use-a-certificate-from-your-own-ca}

在路由器上创建的 CA 所签发的证书可立即加密连接。浏览器首次使用时不会信任该证书，但可以通过导出路由器的根 CA 并将其导入到用于管理路由器的计算机的受信任存储中，来消除警告。

:::tip
WebFig 支持通配符证书。可以通过在 common-name 属性中指定通配符来生成通配符证书，例如 `common-name=*.mikrotik.com`。
:::

要生成自己的证书并启用 HTTPS 访问，必须完成以下配置：

#### 在路由器上创建自己的根 CA 并签署 {#create-your-own-root-ca-on-the-router-and-sign-it}

```routeros
/certificate/add name=local-cert common-name=local-cert \
    key-usage=key-cert-sign,crl-sign
/certificate/sign local-cert
```

:::warning
如果您已有证书颁发机构，或正在使用外部服务签署证书，请在外部创建并签署证书，之后再将其导入路由器。导入证书时，请确保将其标记为受信任。
:::

#### 为 WebFig 创建证书（终端实体证书） {#create-a-certificate-for-webfig-end-entity-certificate}

使用上一步的 CA 为其签名，并将路由器的地址填入主题备用名称，浏览器会检查该名称：

```routeros
/certificate/add name=WebFig common-name=192.168.88.1 \
    subject-alt-name=IP:192.168.88.1
/certificate/sign WebFig ca=local-cert
/certificate/print
```

```text
Flags: K - PRIVATE-KEY; A - AUTHORITY; I - ISSUED; T - TRUSTED
Columns: NAME, TRUST-STORE, COMMON-NAME, SUBJECT-ALT-NAME
#      NAME        TRUST-STORE  COMMON-NAME   SUBJECT-ALT-NAME
0 KA T local-cert  all          local-cert
1 KAI  WebFig      all          192.168.88.1  IP:192.168.88.1
```

如果不带 `ca=`，路由器会用自己的密钥为 WebFig 证书签名，根 CA 无法帮助浏览器信任该证书。

#### Enable the HTTPS service and assign the certificate

```routeros
/ip/service/set www-ssl certificate=WebFig disabled=no
```

现在可通过 **`https://192.168.88.1`** 访问 WebFig。

:::warning
大多数 Web 浏览器默认不信任自签名证书，因此首次连接时需要接受警告或手动信任该证书。或者，使用 `/certificate/export-certificate local-cert file-name=local-cert` 导出根 CA 证书（该命令会将 `local-cert.crt` 写入路由器文件），再将其导入操作系统或浏览器的信任存储。浏览器维护自己的信任存储，可能与操作系统的信任存储不同 —— 在操作系统级别信任该证书可能不会影响浏览器。
:::

### 使用公开受信任的证书（Let's Encrypt） {#use-a-publicly-trusted-certificate-lets-encrypt}

如果通过真实的公共域名（而不是 LAN IP）访问路由器，则可以使用来自 [Let's Encrypt](https://letsencrypt.org/) 的浏览器信任的证书，并跳过分发根 CA。RouterOS 为此内置了 [ACME 客户端](/docs/authentication-authorization-accounting/certificates#acme-client)。

在选择此选项之前，请注意它与仅限 LAN 的部署如何相互影响：

- 公共 CA 不会为私有 IP 地址签发证书，因此当您在 `https://192.168.88.1` 打开 WebFig 时，这**不会**消除警告。
- 证书仅对其域名有效，因此您必须通过该域名访问 WebFig。要让该名称在 LAN 内解析到路由器，通常需要一条本地（split-horizon）DNS 记录，将其指向 LAN 地址。
- DNS-01 质询——用于 [IP Cloud](/docs/network-management/cloud#ddns) `<id>.sn.mynetname.net` 名称——无需入站 WAN 端口，因此即使防火墙阻止从 WAN 访问 WebFig，它仍然可用。

为路由器的 IP Cloud DDNS 名称申请证书：

```routeros
/ip/cloud/set ddns-enabled=yes
/certificate/add-acme domain-names=[/ip/cloud/get dns-name]
```

或为您自己的域名申请：

```routeros
/certificate/add-acme domain-names=router.example.com
```

签发的证书以域名命名，并在 `/certificate/print` 中以 `a`（acme-manage）标志显示。将其分配给 `www-ssl` 服务，然后通过该域名打开 WebFig：

```routeros
/ip/service/set www-ssl certificate=router.example.com disabled=no
```

证书在有效期过去 80% 后自动续期。

## 终端 {#terminal}

WebFig 中的 **Terminal**（命令行界面，CLI）位于右上角。其功能与 WinBox 界面中的 New Terminal 相同。

![WebFig Terminal with the RouterOS banner and the output of /system/resource/print](/img/98cf6c711e22f464.png)

## Skins

WebFig 的 **Design Skin** 是一款用于自定义界面外观以提升易用性的工具。它并非安全功能。拥有足够权限的用户仍可通过其他方式访问所有可用的配置选项，包括直接访问 CLI。

### 设计皮肤 {#designing-skins}

如果用户拥有足够的权限（用户组已启用 `policy` 和 `sensitive` 策略），则 **Design Skin** 可在右上角的菜单 (⋮) 中使用，位于 **Terminal** 旁边。选择该选项会打开 Skin Designer。

要从菜单中移除 **Design Skin**，请在用户组配置中禁用 `policy` 和 `sensitive` 权限。

![WebFig menu at the top right with Design Skin, Show Passwords, Help Center, Get Apps, About, Reboot and Logout](/img/0a00e206cc7f6a8f.png)

**可用操作：**

- **Hide menu**：隐藏菜单及其所有子菜单。
- **Hide submenu**：隐藏特定子菜单。
- **Hide tabs**：在多选项卡视图中隐藏单个选项卡。
- **Rename menus and items**：更改菜单标签，例如用于本地化或提高清晰度。
- **Add a note to an item**：在详细视图中添加注释。
- **Make item read-only**：为确保安全，禁止编辑选定字段。
- **Hide flags**：在列表视图和详细视图中隐藏标志。

![Skin Designer list of menus with check boxes and the Type, Title, Read-only, Note and Limit columns](/img/c8c244ccc36e3ad3.png)

- **添加字段限制** - 限制详细视图中允许的值：
  - **数值区间（..）** - 定义允许的范围，例如以太网接口 **MTU** 字段的 `1280..1500`。
  - **字段前缀限制** - 限制文本字段允许的前缀。末尾的 `$` 强制要求前缀精确匹配。例如，`station$` 将值限制为仅 **station**。

  ![Skin Designer rows of the Ethernet interface, General tab, with the limit 1280..1500 on the MTU field](/img/2548c542bb062400.png)

- **Add tab** - 在字段之前插入带标签的分节分隔符。
- **Add separator** - 在字段之前插入水平分隔符。

:::note
数字区间不能超出 RouterOS 为给定字段定义的限制。
:::

:::note
集合字段表示可选项的集合（复选框集合），例如用户组策略或 RADIUS 服务设置。
:::

:::note
应用于组合框字段的限制也会限制可用的下拉选项。
:::

### 皮肤设计示例 {#skin-design-example}

要限制用户使用特定服务，请在 RADIUS Service 字段中添加限制。不使用皮肤时，**New RADIUS Server** 窗口会提供所有服务：

![New RADIUS Server window with all Service check boxes available](/img/b8b4b60798134f4d.webp)

在 Skin Designer 中，打开 **RADIUS**、**RADIUS Server**、**General**，并在 **Service** 行的 **Limit** 列中输入允许的服务，此处为 `ppp,dhcp,login,wireless`：

![Skin Designer rows of RADIUS Server, General tab, with the limit ppp,dhcp,login,wireless on the Service field](/img/43ea6cb18f0fa29f.webp)

使用此皮肤的用户只能看到限制范围内的服务：

![New RADIUS Server window that offers only ppp, login, wireless and dhcp](/img/0ff4ec2dab43d50b.webp)

### 自定义皮肤 {#customizing-skins}

此处提供了一个可在皮肤 `*.json` 文件中使用的 **状态页面** 结构示例：[status_main_example.json](pathname:///assets/297795616_status_main_example.json)

状态内容遵循以下结构：
`{"Status": {"Status": {}}}`

状态记录按顺序显示，例如：

```text
"7": {
  "alias": (path to the record),
  "note": (optional; free form text that appears under the record),
  "name": (optional; alternative name for the record),
  "tab": (optional; name of the tab that this and following records belong to),
  "separator": 1 (optional; should a separating line be placed before this record)
},
```

**路径（别名）结构**

别名路径（例如：**`"IP:Firewall:Filter Rules:*17:Statistics:Packet Rate Graph"`** 以及对应的 URL：`"router_IP/WebFig/#IP:Firewall.Filter_Rules.17"`）由以冒号分隔的多个组件构成：

- **分组**（如有）→ `IP:`
- **服务或名称** → `Firewall:`
- **Container 或标签页名称** → `Filter Rules:`
- **星号（\*）和对象 ID** → 取自所打开项目的 URL（例如 `17`）
- **标签页名称**（如适用）→ `Statistics`
- **字段名称** → `Packet Rate Graph`

![Customized WebFig Status page with IP Cloud, system information, health and traffic graph sections](/img/b164bc74026476ff.png)

### 使用皮肤 {#using-skins}

要应用皮肤，请将其分配给用户组。分配后，该组中的所有用户登录 WebFig 或 WinBox 时会自动使用所选皮肤。

```routeros
/user/group/set your_group_name skin=your_skin
```

要在另一台路由器上使用皮肤，请将皮肤文件复制到目标设备的 skins 目录中。复制完成后，在该路由器上将皮肤分配给用户组即可启用。
