---
title: "Identity"
description: 'The system identity is the router''s name, shown in the CLI prompt, in neighbor discovery, as the SNMP system name and as the DHCP client host name. Set it in the CLI, in WinBox or over SNMP.'
tags:
  - 'system-identity'
  - 'snmp'
  - 'configuration'
source: https://manual.mikrotik.com/docs/7.25/system-information-and-utilities/identity
captured_at: '2026-12-12T06:33:11.813Z'
translated_at: "2026-12-17T08:43:47.904Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

系统标识是路由器的名称。默认值为 `MikroTik`。为每台路由器设置各自的名称，以便区分它们。系统标识会出现在多个位置，包括：

- 在命令行提示符中，例如 `[admin@Riga-Office-GW] >`，以及在 WinBox 连接标题中。
- 在[neighbor discovery](/docs/system-information-and-utilities/neighbor-discovery)中：相邻设备会按系统标识列出该路由器，并在下一次通告时更新，默认每 30 秒更新一次。
- 作为 SNMP 系统名称（`sysName`）。
- 作为 [DHCP Client](/docs/network-management/dhcp/client) 默认发送给 DHCP Server 的主机名。
- 作为较旧 `wireless` 软件包接口的默认 SSID（[旧版 wireless](/docs/wireless/abgn/wireless-interface)）。
- 在脚本中，作为 `[/system/identity/get name]`。

系统标识最长可达 64 个字符。更长的名称会被拒绝，并提示 `could not change identity: too long`。允许使用空格和其他字符（需加引号），例如 `name="Riga Office GW"`；由于 DHCP 主机名和 DNS 名称不允许包含空格，由字母、数字和连字符组成的名称可在所有场景中正常使用。

## 设置系统标识 {#set-the-identity}

管理多台路由器时，能说明路由器位置和用途的名称会很有帮助，例如 `Riga-Office-GW`：

```ros
/system/identity/set name=Riga-Office-GW
/system/identity/print
```

```text
  name: Riga-Office-GW
```

提示符会显示新名称：

```text
[admin@Riga-Office-GW] >
```

## 在 WinBox 中设置 Identity {#set-the-identity-in-winbox}

在 WinBox 中，打开 **System > Identity**，在 **Identity** 中输入路由器名称（标注 1），然后选择 **OK**。请使用有助于将路由器与其他设备区分开的名称，例如 `Home-Router`。该名称也会显示在 WinBox 的连接标题中。

![WinBox Identity dialog with a callout around the Identity field](/img/973c005b796413a2.webp)

## Set the identity over SNMP

A management system can set the identity with an SNMP set request for `sysName.0` (`1.3.6.1.2.1.1.5.0`). This needs an [SNMP](/docs/diagnostics-monitoring-and-troubleshooting/snmp) community with write access; the default community `public` can only read and refuses an SNMPv1 set request with `readOnly`. A community with write access can also change other settings and reboot the router, so give it a name that is hard to guess, because the name works as a password, and limit it to the address of the management system:

```ros
/snmp/community/add name=netadmin-7Qx2 addresses=192.168.88.10/32 \
    write-access=yes
/snmp/set enabled=yes
```

From the management system, for example with `snmpset` on Linux or macOS:

```bash
snmpset -v 1 -c netadmin-7Qx2 192.168.88.1 1.3.6.1.2.1.1.5.0 s Branch-GW
```

```text
SNMPv2-MIB::sysName.0 = STRING: Branch-GW
```

SNMPv1 and SNMPv2c send the community name in clear text. Allow write access only from trusted addresses, or use SNMPv3 with authentication and encryption. The `public` community stays readable from any address unless you limit its addresses too.

For the parameter, see the [`/system/identity` CLI reference](/docs/cli-reference/system/identity).
