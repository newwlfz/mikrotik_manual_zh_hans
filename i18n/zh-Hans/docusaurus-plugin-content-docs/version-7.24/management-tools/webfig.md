---
title: "WebFig"
description: 'WebFig is a web-based RouterOS utility enabling monitoring, configuration, and troubleshooting without additional software. It supports HTTPS with certificate management, including wildcard certificates, and provides secure access via SSL/TLS for router configuration.'
tags:
  - 'webfig'
  - 'https'
  - 'terminal'
source: https://manual.mikrotik.com/docs/7.24/management-tools/webfig
captured_at: '2026-12-12T06:36:03.410Z'
translated_at: "2026-12-13T19:00:22.695Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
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

如[首次配置](/docs/getting-started/first-time-configuration)部分所述，默认情况下可使用用户名 **admin** 访问设备，密码为空，或使用设备标签上提供的默认密码（取决于型号）。打开 Web 浏览器，在地址栏中输入设备 IP 地址；默认地址为 `192.168.88.1`。确保管理设备配置了同一子网内的 IP 地址（例如 `192.168.88.2`），否则将无法建立三层连通性。

 只需打开 Web 浏览器，在搜索栏中输入设备 IP 地址，该地址默认为 **192.168.88.1.** 请确保设备具有来自同一网络的 IP 地址，例如 192.168.88.2，否则三层通信将无法正常工作。

![](/img/0f36f8d8724f2e8b.png)

## Enable HTTPS

WebFig 通常仅在本地网络中使用：默认情况下，防火墙会阻止 WAN 端口上路由器的 Web 服务，可通过路由器的 LAN 地址（例如 `192.168.88.1`）访问路由器。启用 HTTPS 可加密此管理流量，使凭据和配置不会以明文形式通过 LAN 传输。

使用哪种证书取决于您访问路由器的方式：

- **通过其 LAN IP 地址或内部主机名（常见情况）** — 使用在路由器上生成的自签名证书。公共证书颁发机构无法为 `192.168.88.1` 等私有地址签发证书，因此这是默认做法。
- **通过真实的公共域名** — 您可以使用由 Let's Encrypt 签发的、受公众信任的证书，无需分发 CA 即可避免浏览器警告。仅当您确实使用该域名打开 WebFig 时，这才会有所帮助，因此它主要适用于通过公共名称而非 LAN IP 管理的路由器（见下文）。

### 使用自签名证书 {#use-a-self-signed-certificate}

自签名证书会立即加密连接。浏览器在首次使用时不会信任它，但您可以将路由器的根 CA 导出，并导入到您用于管理路由器的计算机的受信任存储中，以消除该警告。

:::tip
WebFig 支持通配符证书。可以通过在 common-name 属性中指定通配符来生成通配符证书，例如 `common-name=*.mikrotik.com`。
:::

要生成自己的证书并启用 HTTPS 访问，必须完成以下配置：

#### 在路由器上创建自己的根 CA 并签署 {#create-your-own-root-ca-on-the-router-and-sign-it}

```ros
[admin@MikroTik] > certificate add name=local-cert common-name=local-cert key-usage=key-cert-sign,crl-sign 
[admin@MikroTik] > /certificate/sign local-cert 
  progress: done
```

:::warning
如果您已有证书颁发机构，或正在使用外部服务签署证书，请在外部创建并签署证书，之后再将其导入路由器。导入证书时，请确保将其标记为受信任。
:::

#### 为 WebFig 创建证书（终端实体证书） {#create-a-certificate-for-webfig-end-entity-certificate}

```ros
[admin@MikroTik] > certificate add name=WebFig common-name=192.168.88.1
[admin@MikroTik] > certificate sign WebFig 
  progress: done
```

示例证书列表：

```ros
[admin@MikroTik] > /certificate/print
Flags: K - private-key; A - authority; T - trusted
Columns:NAME        COMMON-NAME     FINGERPRINT                                                     
0  KAT  local-cert  local-cert      9b6363d033c4b2e6893c340675cfb8d1e330977526dba347a440fabffd983c5d
1  KAT  WebFig      192.168.88.1    9f84ac2979bea65dccd02652056e5559bcdf866f8da5f924139d99453402bd02
```

#### Enable the HTTPS service and assign the certificate

```ros
[admin@MikroTik] > ip service
set www-ssl certificate=WebFig disabled=no
```

现在可通过 **`https://192.168.88.1`** 访问 WebFig。

:::warning
大多数 Web 浏览器默认不信任自签名证书，因此首次连接时，需要接受警告或手动信任该证书。也可以导出根 CA 证书，并将其导入操作系统或浏览器的信任库。请注意，浏览器维护自己的信任库，这可能与操作系统的信任库不同——在操作系统层面信任该证书可能不会影响浏览器。
:::

### 使用公开受信任的证书（Let's Encrypt） {#use-a-publicly-trusted-certificate-lets-encrypt}

如果通过真实的公共域名（而不是 LAN IP）访问路由器，则可以使用来自 [Let's Encrypt](https://letsencrypt.org/) 的浏览器信任的证书，并跳过分发根 CA。RouterOS 为此内置了 [ACME 客户端](/docs/authentication-authorization-accounting/certificates#acme-client)。

在选择此选项之前，请注意它与仅限 LAN 的部署如何相互影响：

- 公共 CA 不会为私有 IP 地址签发证书，因此当您在 `https://192.168.88.1` 打开 WebFig 时，这**不会**消除警告。
- 证书仅对其域名有效，因此您必须通过该域名访问 WebFig。要让该名称在 LAN 内解析到路由器，通常需要一条本地（split-horizon）DNS 记录，将其指向 LAN 地址。
- DNS-01 质询——用于 [IP Cloud](/docs/network-management/cloud#ddns) `<id>.sn.mynetname.net` 名称——无需入站 WAN 端口，因此即使防火墙阻止从 WAN 访问 WebFig，它仍然可用。

为路由器的 IP Cloud DDNS 名称申请证书：

```ros
/ip/cloud/set ddns-enabled=yes
/certificate/add-acme domain-names=[/ip/cloud/get dns-name]
```

或为您自己的域名申请：

```ros
/certificate/add-acme domain-names=router.example.com
```

签发的证书以域名命名，并在 `/certificate/print` 中以 `a`（acme-manage）标志显示。将其分配给 `www-ssl` 服务，然后通过该域名打开 WebFig：

```ros
/ip/service/set www-ssl certificate=router.example.com disabled=no
```

证书在有效期过去 80% 后自动续期。

## Terminal

WebFig 中的 **Terminal**（命令行界面，CLI）位于右上角。其功能与 WinBox 界面中的 New Terminal 相同。

![WebFig Terminal](/img/98cf6c711e22f464.png)

## Skins

WebFig 的 **Design Skin** 是一款用于自定义界面外观以提升易用性的工具。它并非安全功能。拥有足够权限的用户仍可通过其他方式访问所有可用的配置选项，包括直接访问 CLI。

### 设计皮肤 {#designing-skins}

如果用户拥有足够的权限（用户组启用了 `policy` 和 `sensitive` 策略），则 **Design Skin** 按钮可用。启用此选项后，将打开界面自定义工具。

要限制对 **Design Skin** 菜单的访问，请在用户组配置中禁用 `policy` 和 `sensitive` 权限。

**可用操作包括：**

![](/img/0a00e206cc7f6a8f.png)

- **Hide menu**：隐藏菜单及其所有子菜单。
- **Hide submenu**：隐藏特定子菜单。
- **Hide tabs**：在多选项卡视图中隐藏单个选项卡。
- **Rename menus and items**：更改菜单标签，例如用于本地化或提高清晰度。
- **Add a note to an item**：在详细视图中添加注释。
- **Make item read-only**：为确保安全，禁止编辑选定字段。
- **Hide flags**：在列表视图和详细视图中隐藏标志。

![](/img/c8c244ccc36e3ad3.png)

- **Add field limits** - 限制详细视图中允许的值：
  - **Numeric intervals (..)** - 定义允许的范围，例如数值字段（如 **MTU**）可设为 `1..10`。
  - **Field prefix limits** - 限制基于文本的字段所允许的前缀。末尾的 `$` 强制精确匹配前缀。例如，`station$` 将值限制为仅 **station**。

  ![](/img/a1d18d4f6156955e.png)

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

要将用户限制为特定服务，请在 RADIUS Service 字段中添加限制。

![](/img/b8b4b60798134f4d.webp)

生成的配置将仅允许 **Limit** 字段中指定的服务。

![](/img/c39baa1a2067052d.webp)

![](/img/0ff4ec2dab43d50b.webp)

### 自定义皮肤 {#customizing-skins}

此处提供了一个可在皮肤 `*.json` 文件中使用的 **状态页面** 结构示例：[status_main_example.json](pathname:///assets/297795616_status_main_example.json)

状态内容遵循以下结构：
`{"Status": {"Status": {}}}`

状态记录按顺序显示，例如：

```json
"7": {
  "alias": (path to the record),
  "note": (optional; free form text that appears under the record),
  "name": (optional; alternative name for the record),
  "tab": (optional; name of the tab that this and following records belong to),
  "separator": 1 (optional; should a separating line be placed above his record)
},
```

**路径（别名）结构**

别名路径（例如：**`"IP:Firewall:Filter Rules:*17:Statistics:Packet Rate Graph"`** `and the corresponding URL: "`**`router_IP/WebFig/#IP:Firewall.Filter_Rules.17`**"）由冒号分隔的组件组成：

- **组**（如有）→ `IP:`
- **服务或名称** → `Firewall:`
- **Container 或标签页名称** → `Filter Rules:`
- **星号（\*）和对象 ID** → 取自所打开项的 URL（例如 `17`）
- **标签页名称**（如适用）→ `Statistics`
- **字段名称** → `Packet Rate Graph`

![](/img/b164bc74026476ff.png)

### 使用皮肤 {#using-skins}

To apply a skin, assign it to a user group. After assignment, all users in that group will automatically use the selected skin when logging in to WebFig or WinBox.

```ros
/user/group/set your_group_name skin=your_skin
```

To use a skin on another router, copy the skin files into the skins directory on the target device. After copying, assign the skin to a user group on that router to enable it.
