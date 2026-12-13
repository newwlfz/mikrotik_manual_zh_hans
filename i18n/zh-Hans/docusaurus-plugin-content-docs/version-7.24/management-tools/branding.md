---
title: "品牌定制"
description: "RouterOS Branding 软件包可用于自定义系统元素，包括路由器名称、公司 URL、ASCII 徽标和 WebFig 界面。它支持为登录页面、皮肤和热点徽标引入自定义文件，同时提供随版本而异的功能选项，例如隐藏 SNMP 名称。"
tags:
  - 'branding'
  - 'webfig'
  - 'customization'
source: https://manual.mikrotik.com/docs/7.24/management-tools/branding
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "品牌定制"
translated_at: "2026-12-13T18:29:08.857Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

RouterOS 允许借助品牌定制包对系统进行细微定制（修改默认配置、LCD 徽标、WebFig 主页等）。

这是一个特殊的系统包，可在你的 [mikrotik.com](https://mikrotik.com) 账户中的“Branding maker”部分生成。生成的文件将具有 .dpk 扩展名，并可采用与 .npk 包完全相同的所有方式安装。

要在路由器上安装该包，必须先将品牌定制包上传到路由器，然后重启路由器。也可使用 Netinstall 工具达到相同效果。

生成的包可在任意 RouterOS 版本中安装。

:::info
请注意，某些品牌定制功能仅在特定的 RouterOS 版本中可用。
:::

## 选项 {#options}

可使用品牌包配置的选项：

- **Router name** - RouterOS 中的品牌包名称、设备标识和[平台名称](/docs/diagnostics-monitoring-and-troubleshooting/resource)，只能是一个单词，不要使用空格或特殊字符。
- **Company URL**- 连接到 RouterOS 设备时在控制台中显示的值。
- **Manual URL**- 文档链接，可在 [WebFig](/docs/management-tools/webfig) 中打开。
- **ASCII Logo** - 登录命令行接口（即 Telnet、SSH、WinBox Terminal）时显示的文本徽标。可在[品牌定制工具](https://mikrotik.com/client/branding)中创建徽标，或从任意其他纯文本编辑器复制。徽标高度不能超过 8 行，宽度不受限制，但请注意在狭窄的终端窗口中徽标可能会变形。
- **Hide "Mikrotik" from SNMP information** - MikroTik 名称将在 SNMP 信息中隐藏。
- **Do not run script on install** - 安装品牌包时不运行默认配置脚本。
- **Hide Default configuration prompt**- 在重置配置后隐藏默认配置提示 *(自 RouterOS 7.15 起可用)*。
- **Hide default caps-mode-script** - 隐藏默认 caps-mode-script *(自 RouterOS 7.15 起可用)*。

## 自定义文件 {#custom-files}

WebFig 登录页面、WebFig 标志、hotspot、皮肤、默认配置、LCD 标志和 CAPs 模式脚本等自定义文件均可包含在品牌包中。

:::warning
任何复位按钮模式都会从品牌包恢复默认配置。
:::

#### WebFig 登录页面 {#webfig-login-page}

WebFig 登录页面是访问路由器 IP 地址时显示的自定义默认 RouterOS 登录界面。可根据品牌或功能需求自定义此页面。

- **自定义文件：**

  - **`/index2.html`**：登录页面的主模板。
  - **`/assets/style.css`**：MikroTik RouterOS 样式表。
  - **`/assets/script.js`** 负责处理登录功能，并包含为按钮提供交互性的代码。
- **`script.js` 的必需元素：**

  1. **登录表单：**  
     `<form id="login">`
2. **用户名字段：**  
     `<input id="name" data-defaultuser="admin">`
     - `admin` 值可以更改为其他用户名，也可以留空。
3. **密码字段：**  
     `<input id="password">`
4. **错误显示区域：**  
      ``
- 以下示例展示了一个用户自定义的登录页面，其中包含“显示密码”按钮，实现方式是修改 **`[index2.html](pathname:///assets/295239801_index2.html)`**，并添加 [toggle_button.css](pathname:///assets/295239803_toggle_button.css) 和 [show_password.js](pathname:///assets/295239802_show_password.js) 文件。  
  HTML 文件必须命名为“index2.html”，并使用正确嵌套的 HTML，以确保兼容所有浏览器。
- 上传的图片或 JavaScript 文件必须引用与索引文件相同的路径。不能使用自定义文件夹名称。

---

#### WebFig 标志 {#webfig-logo}

RouterOS WebFig 页面（配置页面）的标志。要覆盖 WebFig 登录页面上的 MikroTik 标志，请上传名为“mikrotik\_logo.png”的自定义标志。

#### hotspot

Hotspot 登录页面标志。文件必须命名为“logobottom.png”。

#### skins

名为“your\_file\_name.json”的皮肤文件。要将特定皮肤应用到特定用户组，无需登录路由器。可以通过 branding 上传 Default 配置文件来完成。

#### 默认配置 {#default-configuration}

RouterOS 默认配置文件将覆盖 RouterOS 默认配置。即使重置 RouterOS，该配置仍会保留。可以使用只读变量 *$defconfPassword* 和 *$defconfWifiPassword* 重新应用出厂密码（从 RouterOS 7.10 开始可访问出厂密码）。

:::warning
如果默认配置或 CAPs 模式脚本执行耗时超过 2 分钟，脚本将失败，并且日志中将包含 *"runtime limit exceeded"*，或在极少数情况下包含 *"std failure: timeout"* 错误。
:::

#### LCD 标志 {#lcd-logo}

在有 LCD 屏幕的设备上会显示 LCD 徽标。徽标尺寸不能超过 160px 宽、72px 高。CCR1xxx 系列为白色（0xffffff）背景，2011 系列为黑色（0x000000）背景。

#### 自定义文件 {#custom-files-1}

自定义文件会被复制到名为“branding”的文件夹中，并可在 RouterOS 内访问。

#### CAPs 模式脚本 {#caps-mode-script}

一个 RouterOS CAPs 模式脚本，用于覆盖 RouterOS 默认的 CAPs 模式脚本。可通过只读变量 *$defconfPassword* 和 *$defconfWifiPassword* 重新应用出厂密码（自 RouterOS 7.15 起可用）。

:::warning
任何复位按钮模式都会从 branding 包恢复默认配置。只有在设备完全启动后，通过 GUI 或 CLI 执行[配置重置](/docs/getting-started/configuration-management#configuration-reset)，才能应用 CAPs 模式脚本。
:::

:::warning
如果默认配置或 CAPs 模式脚本执行耗时超过 2 分钟，脚本将失败，并且 LOG 中将包含 *"runtime limit exceeded"*，或在极少数情况下包含 *"std failure: timeout"* 错误。
:::
