---
title: "带敏感参数的菜单列表"
description: "本页列出用于配置密码、密钥和机密等敏感参数的 MikroTik RouterOS 菜单，并提供指向各项详细文档的链接。"
tags:
  - 'ipsec'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/list-of-menus-with-sensitive-parameters
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "包含敏感参数的菜单列表"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

下面列出了可配置敏感参数的菜单（仅在使用 [show-sensitive 参数](./list-of-menus-with-sensitive-parameters.md#configuration-export) 时显示，或者在 WinBox 设置中启用“Hide password”时隐藏）。有关详细信息，请参阅相应的菜单文档页面。

| 菜单 | 参数名称 | 页面链接 |
| :-- | :-- | :-- |
| `/container` | password | [Container#Containerconfiguration](../../containers.md) |
| `/ip/hotspot` | mac-auth-password, password, otp-secret | [HotSpot - 强制门户#HotSpotUsers](../../authentication-authorization-accounting/hotspot-captive-portal.md) |
| `/iot` | password, key | password - <a href="/docs/internet-of-things/mqtt">MQTT#Brokers</a><br/> key - <a href="/docs/internet-of-things/lora/general-properties#servers">Lora#Servers</a> |
| <code>/interface/gre</code><br/><code>/interface/gre6</code> | ipsec-secret | [GRE#Properties](../../virtual-private-networks/gre.md) |
| <code>/interface/ipip</code><br/><code>/interface/ipipv6</code> | ipsec-secret | [IPIP#Properties](../../virtual-private-networks/ipip.md) |
| <code>/interface/eoip</code><br/><code>/interface/eoipv6</code> | ipsec-secret | [EoIP#PropertyDescription](../../virtual-private-networks/eoip.md) |
| `/interface/6to4` | ipsec-secret | [6to4#6to4-PropertyDescription](../../virtual-private-networks/6to4.md) |
| `/interface/ppp-client` | password, pin | 进行中 [PPP](../../mobile-networking/ppp.md) |
| `/interface/sstp-client` | password | [SSTP#Properties](../../virtual-private-networks/sstp.md) |
| <code>/interface/l2tp-server</code><br/><code>/interface/l2tp-client</code><br/><code>/interface/l2tp-ether</code> | ipsec-secret, password | ipsec-secret, password - <a href="/docs/virtual-private-networks/l2tp#l2tp-client">L2TP#L2TPClient</a><br/> ipsec-secret - <a href="/docs/virtual-private-networks/l2tp#l2tp-server">L2TP#L2TPServer</a><br/> ipsec-secret - <a href="/docs/virtual-private-networks/l2tp#l2tp-ether">L2TP#L2TPEther</a> |
| `/interface/ovpn-client` | password | [OpenVPN#OVPNClient](../../virtual-private-networks/openvpn.md) |
| `/interface/pptp-client` | password | [PPTP#PPTPClient](../../virtual-private-networks/pptp.md) |
| `/interface/pppoe-client` | password | [PPPoE#PPPoEClient](../../virtual-private-networks/pppoe.md) |
| `/ppp/secret` | password | [PPP AAA#UserDatabase](../../authentication-authorization-accounting/ppp-aaa.md) |
| `/ppp/l2tp-secret` | secret | 进行中 |
| <code>/ip/ssh/export-host-key</code><br/><code>/ip/ssh/import-host-key</code> | passphrase | [SSH#SSHServer](../../management-tools/ssh.md) |
| `/ip/ipsec` | auth-key, enc-key, ppk-secret, secret, password, passphrase, key | auth-key, enc-key - <a href="/docs/virtual-private-networks/ipsec#installed-sas">IPsec#InstalledSAs</a><br/> secret, password - <a href="/docs/virtual-private-networks/ipsec#identities">IPsec#Identities</a><br/> ppk-secret - 进行中 <a href="/docs/virtual-private-networks/ipsec#peers">IPsec#Peers</a><br/> key, passphrase - 进行中 <a href="/docs/virtual-private-networks/ipsec#keys">IPsec#Keys</a> |
| `/system/ssh-exec` | password | [SSH#SSHexec](../../management-tools/ssh.md) |
| `/user` | password, passphrase | [用户](../../authentication-authorization-accounting/user.md) |
| `/disk` | nvme-tcp-server-password, nvme-tcp-password, smb-server-password, smb-password, self-encryption-password, encryption-key, sshfs-password | nvme-tcp-server-password, nvme-tcp-password - <a href="/docs/storage/nvme-over-tcp">NVMe over TCP</a><br/> sshfs-password - 进行中 <br/> smb-server-password, smb-password - <a href="/docs/storage/smb">SMB</a><br/> self-encryption-password, encryption-key - <a href="/docs/storage/self-encrypting-drives">自加密驱动器</a> |
| `/interface/vrrp` | password | [VRRP#Parameters](../../high-availability-solutions/vrrp.md) |
| `/interface/dot1x` | password | [Dot1X#Client](../../authentication-authorization-accounting/dot1x.md) |
| `/interface/macsec` | cak | [MACsec#PropertyReference](../../bridging-and-switching/macsec.md) |
| `/interface/wireguard` | private-key, preshared-key, \**show-client-config* | [WireGuard](../../virtual-private-networks/wireguard.md) |
| `/interface/lte` | pin, password | [LTE/5G#LTEClient](../../mobile-networking/lte-5g.md#lte-client) |
| `/socks/users` | password | [SOCKS](../../network-management/socks.md) |
| `/ip/cloud` | vpn-private-key, vpn-peer-private-key, private-key | [Back To Home（远程回家）#Propertyreference](../../network-management/cloud/back-to-home.md) |
| `/ip/smb` | password | [SMB#Usersetup](../../storage/smb.md) |
| `/password` | old-password, new-password, confirm-new-password | 密码修改命令；暂无专用文档页面。 |
| `/radius` | secret | [RADIUS#RADIUSClient](../../authentication-authorization-accounting/radius.md) |
| `/routing` | password, tcp-md5-key, auth-key, key | password,key - <a href="/docs/cli-reference/routing/rip/instance">/routing/rip</a><br/> tcp-md5-key - <a href="/docs/cli-reference/routing/bgp/connection">/routing/bgp/connection</a><br/> auth-key - <a href="/docs/cli-reference/routing/ospf/interface-template">/routing/ospf</a> |
| `/snmp/community` | authentication-password, encryption-password | [SNMP#CommunityProperties](../../diagnostics-monitoring-and-troubleshooting/snmp.md) |
| `/system/backup` | password | [备份](./backup.md) |
| `/system/ntp/key` | key-val | 进行中 [NTP](../../system-information-and-utilities/ntp.md) |
| `/system/swos/password` | new-password, confirm-new-password | SwOS 密码修改命令；暂无专用文档页面。 |
| `/system/package/local-update` | password | [软件包#LocalUpdate](../installation-and-upgrade/packages.md) |
| `/system/license` | password | [RouterOS 许可证密钥#CHRLicenseLevels](../routeros-licensing/chr/chr-licensing.md#chr-license-levels) |
| `/tool/romon` | secrets | [RoMON#Configuration](../../management-tools/romon.md) |
| `/tool/sms` | sim-pin, secret | [SMS#Receiving](../../mobile-networking/sms.md) |
| `/tool/email` | password | [电子邮件](../../system-information-and-utilities/e-mail.md) |
| `/tr069-client` | connection-request-password, password | [TR-069#ConfigurationSettings](../../management-tools/tr-069.md) |
| `/user-manager` | web-private-password, paypal-password, shared-secret, password, otp-secret | shared-secret - <a href="/docs/authentication-authorization-accounting/user-manager#routers">User Manager#Routers</a><br/> paypal-password, web-private-password - <a href="/docs/authentication-authorization-accounting/user-manager#advanced">User Manager#Advanced</a><br/> password, otp-secret - <a href="/docs/authentication-authorization-accounting/user-manager#users">User Manager#Users</a> |
| `/interface/wifi` | passphrase, eap-password | [WiFi#SecurityProperties](../../wireless/wifi.md) |
| `/caps-man` | private-passphrase, passphrase | private-passphrase - <a href="/docs/wireless/abgn/capsman#capsman-access-list">CAPsMAN#CAPsMANAccess-list</a><br/> passphrase - <a href="/docs/wireless/abgn/capsman#capsman-configuration">CAPsMAN#CAPsMANconfiguration</a> |
| `/interface/wireless` | static-key-0, static-key-1, static-key-2, static-key-3, static-sta-private-key, management-protection-key, nv2-preshared-key, private-key, private-pre-shared-key, wpa-pre-shared-key, wpa2-pre-shared-key, mschapv2-password | static-key-0, static-key-1, static-key-2, static-key-3, static-sta-private-key - <a href="/docs/wireless">无线接口#WEPproperties</a><br/> management-protection-key, private-key, private-pre-shared-key - <a href="/docs/wireless">无线接口#Properties</a><br/> wpa-pre-shared-key, wpa2-pre-shared-key - <a href="/docs/wireless">无线接口#WPAproperties</a><br/> mschapv2-password - <a href="/docs/wireless">无线接口#WPAEAPproperties</a><br/> nv2-preshared-key - <a href="/docs/wireless">无线接口#Generalinterfaceproperties</a> |
| `/interface/w60g` | password | [W60G#Generalinterfaceproperties](../../wireless/w60g.md) |
| `/zerotier` | identity | [ZeroTier#Parameters](../../virtual-private-networks/zerotier.md) |
| `/certificate` | export-passphrase, passphrase, challenge-password, pin, key-passphrase, challenge-passphrase | pin - 用于 card-reinstall 和 card-verify 命令，暂无专用文档页面。 <br/> export-passphrase - <a href="/docs/authentication-authorization-accounting/certificates#export-certificate">证书#ExportCertificate</a><br/> passphrase - <a href="/docs/authentication-authorization-accounting/certificates#import-certificate">证书#ImportCertificate</a><br/> challenge-password, key-passphrase, challenge-passphrase - 进行中 |
