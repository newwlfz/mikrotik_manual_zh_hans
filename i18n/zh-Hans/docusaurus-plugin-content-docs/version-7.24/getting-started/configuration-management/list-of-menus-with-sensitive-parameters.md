---
title: "包含敏感参数的菜单列表"
description: "本页列出用于配置密码、密钥和机密等敏感参数的 MikroTik RouterOS 菜单，并提供指向各项详细文档的链接。"
tags:
  - 'ipsec'
  - 'radius'
source: https://manual.mikrotik.com/docs/7.24/getting-started/configuration-management/list-of-menus-with-sensitive-parameters
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "包含敏感参数的菜单列表"
translated_at: "2026-12-13T08:43:16.703Z"
translation_provider: "opencode-go"
translation_model: "subq-savant-1.4-free"
translation_source: "llm"
---

下面列出了可配置敏感参数的菜单（仅在使用 [show-sensitive 参数](/docs/getting-started/configuration-management/list-of-menus-with-sensitive-parameters#configuration-export) 时显示，或者在 WinBox 设置中启用“Hide password”时隐藏）。有关详细信息，请参阅相应的菜单文档页面。

| 菜单 | 参数名称 | 页面链接 |
| :-- | :-- | :-- |
| `/container` | password | [Container#Containerconfiguration](/docs/containers) |
| `/ip/hotspot` | mac-auth-password, password, otp-secret | [HotSpot - Captive portal#HotSpotUsers](/docs/authentication-authorization-accounting/hotspot-captive-portal) |
| `/iot` | password, key | password - <a href="/docs/internet-of-things/mqtt">MQTT#Brokers</a><br/> key - <a href="/docs/internet-of-things/lora/general-properties#servers">Lora#Servers</a> |
| <code>/interface/gre</code><br/><code>/interface/gre6</code> | ipsec-secret | [GRE#Properties](/docs/virtual-private-networks/gre) |
| <code>/interface/ipip</code><br/><code>/interface/ipipv6</code> | ipsec-secret | [IPIP#Properties](/docs/virtual-private-networks/ipip) |
| <code>/interface/eoip</code><br/><code>/interface/eoipv6</code> | ipsec-secret | [EoIP#PropertyDescription](/docs/virtual-private-networks/eoip) |
| `/interface/6to4` | ipsec-secret | [6to4#6to4-PropertyDescription](/docs/virtual-private-networks/6to4) |
| `/interface/ppp-client` | password, pin | 进行中 [PPP](/docs/mobile-networking/ppp) |
| `/interface/sstp-client` | password | [SSTP#Properties](/docs/virtual-private-networks/sstp) |
| <code>/interface/l2tp-server</code><br/><code>/interface/l2tp-client</code><br/><code>/interface/l2tp-ether</code> | ipsec-secret, password | ipsec-secret, password - <a href="/docs/virtual-private-networks/l2tp#l2tp-client">L2TP#L2TPClient</a><br/> ipsec-secret - <a href="/docs/virtual-private-networks/l2tp#l2tp-server">L2TP#L2TPServer</a><br/> ipsec-secret - <a href="/docs/virtual-private-networks/l2tp#l2tp-ether">L2TP#L2TPEther</a> |
| `/interface/ovpn-client` | password | [OpenVPN#OVPNClient](/docs/virtual-private-networks/openvpn) |
| `/interface/pptp-client` | password | [PPTP#PPTPClient](/docs/virtual-private-networks/pptp) |
| `/interface/pppoe-client` | password | [PPPoE#PPPoEClient](/docs/virtual-private-networks/pppoe) |
| `/ppp/secret` | password | [PPP AAA#UserDatabase](/docs/authentication-authorization-accounting/ppp-aaa) |
| `/ppp/l2tp-secret` | secret | 进行中 |
| <code>/ip/ssh/export-host-key</code><br/><code>/ip/ssh/import-host-key</code> | passphrase | [SSH#SSHServer](/docs/management-tools/ssh) |
| `/ip/ipsec` | auth-key, enc-key, ppk-secret, secret, password, passphrase, key | auth-key, enc-key - <a href="/docs/virtual-private-networks/ipsec#installed-sas">IPsec#InstalledSAs</a><br/> secret, password - <a href="/docs/virtual-private-networks/ipsec#identities">IPsec#Identities</a><br/> ppk-secret - 进行中 <a href="/docs/virtual-private-networks/ipsec#peers">IPsec#Peers</a><br/> key, passphrase - 进行中 <a href="/docs/virtual-private-networks/ipsec#keys">IPsec#Keys</a> |
| `/system/ssh-exec` | password | [SSH#SSHexec](/docs/management-tools/ssh) |
| `/user` | password, passphrase | [User](/docs/authentication-authorization-accounting/user) |
| `/disk` | nvme-tcp-server-password, nvme-tcp-password, smb-server-password, smb-password, self-encryption-password, encryption-key, sshfs-password | nvme-tcp-server-password, nvme-tcp-password - <a href="/docs/storage/nvme-over-tcp">NVMe over TCP</a><br/> sshfs-password - 进行中 <br/> smb-server-password, smb-password - <a href="/docs/storage/smb">SMB</a><br/> self-encryption-password, encryption-key - <a href="/docs/storage/self-encrypting-drives">Self-Encrypting Drives</a> |
| `/interface/vrrp` | password | [VRRP#Parameters](/docs/high-availability-solutions/vrrp) |
| `/interface/dot1x` | password | [Dot1X#Client](/docs/authentication-authorization-accounting/dot1x) |
| `/interface/macsec` | cak | [MACsec#PropertyReference](/docs/bridging-and-switching/macsec) |
| `/interface/wireguard` | private-key, preshared-key, \**show-client-config* | [WireGuard](/docs/virtual-private-networks/wireguard) |
| `/interface/lte` | pin, password | [LTE/5G#LTEClient](/docs/mobile-networking/lte-5g#lte-client) |
| `/socks/users` | password | [SOCKS](/docs/network-management/socks) |
| `/ip/cloud` | vpn-private-key, vpn-peer-private-key, private-key | [Back To Home（远程回家）#Propertyreference](/docs/network-management/cloud/back-to-home) |
| `/ip/smb` | password | [SMB#Usersetup](/docs/storage/smb) |
| `/password` | old-password, new-password, confirm-new-password | 密码修改命令；暂无专用文档页面。 |
| `/radius` | secret | [RADIUS#RADIUSClient](/docs/authentication-authorization-accounting/radius) |
| `/routing` | password, tcp-md5-key, auth-key, key | password,key - <a href="/docs/cli-reference/routing/rip/instance">/routing/rip</a><br/> tcp-md5-key - <a href="/docs/cli-reference/routing/bgp/connection">/routing/bgp/connection</a><br/> auth-key - <a href="/docs/cli-reference/routing/ospf/interface-template">/routing/ospf</a> |
| `/snmp/community` | authentication-password, encryption-password | [SNMP#CommunityProperties](/docs/diagnostics-monitoring-and-troubleshooting/snmp) |
| `/system/backup` | password | [Backup](/docs/getting-started/configuration-management/backup) |
| `/system/ntp/key` | key-val | 进行中 [NTP](/docs/system-information-and-utilities/ntp) |
| `/system/swos/password` | new-password, confirm-new-password | SwOS 密码修改命令；暂无专用文档页面。 |
| `/system/package/local-update` | password | [Packages#LocalUpdate](/docs/getting-started/installation-and-upgrade/packages) |
| `/system/license` | password | [RouterOS license keys#CHRLicenseLevels](/docs/getting-started/routeros-licensing/chr/chr-licensing#chr-license-levels) |
| `/tool/romon` | secrets | [RoMON#Configuration](/docs/management-tools/romon) |
| `/tool/sms` | sim-pin, secret | [SMS#Receiving](/docs/mobile-networking/sms) |
| `/tool/email` | password | [E-mail](/docs/system-information-and-utilities/e-mail) |
| `/tr069-client` | connection-request-password, password | [TR-069#ConfigurationSettings](/docs/management-tools/tr-069) |
| `/user-manager` | web-private-password, paypal-password, shared-secret, password, otp-secret | shared-secret - <a href="/docs/authentication-authorization-accounting/user-manager#routers">User Manager#Routers</a><br/> paypal-password, web-private-password - <a href="/docs/authentication-authorization-accounting/user-manager#advanced">User Manager#Advanced</a><br/> password, otp-secret - <a href="/docs/authentication-authorization-accounting/user-manager#users">User Manager#Users</a> |
| `/interface/wifi` | passphrase, eap-password | [WiFi#SecurityProperties](/docs/wireless/wifi) |
| `/caps-man` | private-passphrase, passphrase | private-passphrase - <a href="/docs/wireless/abgn/capsman#capsman-access-list">CAPsMAN#CAPsMANAccess-list</a><br/> passphrase - <a href="/docs/wireless/abgn/capsman#capsman-configuration">CAPsMAN#CAPsMANconfiguration</a> |
| `/interface/wireless` | static-key-0, static-key-1, static-key-2, static-key-3, static-sta-private-key, management-protection-key, nv2-preshared-key, private-key, private-pre-shared-key, wpa-pre-shared-key, wpa2-pre-shared-key, mschapv2-password | static-key-0, static-key-1, static-key-2, static-key-3, static-sta-private-key - <a href="/docs/wireless">Wireless Interface#WEPproperties</a><br/> management-protection-key, private-key, private-pre-shared-key - <a href="/docs/wireless">Wireless Interface#Properties</a><br/> wpa-pre-shared-key, wpa2-pre-shared-key - <a href="/docs/wireless">Wireless Interface#WPAproperties</a><br/> mschapv2-password - <a href="/docs/wireless">Wireless Interface#WPAEAPproperties</a><br/> nv2-preshared-key - <a href="/docs/wireless">Wireless Interface#Generalinterfaceproperties</a> |
| `/interface/w60g` | password | [W60G#Generalinterfaceproperties](/docs/wireless/w60g) |
| `/zerotier` | identity | [ZeroTier#Parameters](/docs/virtual-private-networks/zerotier) |
| `/certificate` | export-passphrase, passphrase, challenge-password, pin, key-passphrase, challenge-passphrase | pin - 用于 card-reinstall 和 card-verify 命令，暂无专用文档页面。 <br/> export-passphrase - <a href="/docs/authentication-authorization-accounting/certificates#export-certificate">Certificates#ExportCertificate</a><br/> passphrase - <a href="/docs/authentication-authorization-accounting/certificates#import-certificate">Certificates#ImportCertificate</a><br/> challenge-password, key-passphrase, challenge-passphrase - 进行中 |
