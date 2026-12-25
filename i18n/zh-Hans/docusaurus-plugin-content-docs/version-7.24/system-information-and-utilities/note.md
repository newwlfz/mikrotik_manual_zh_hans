---
title: "注意"
description: "RouterOS 的系统备注功能允许用户设置登录时显示的自定义文字消息，并可选择在 CLI 或 FTP 登录时显示这些消息，还可通过 `/system/note` 菜单或上传的文件来配置其内容。"
tags:
  - 'system-note'
  - 'cli'
source: https://manual.mikrotik.com/docs/7.24/system-information-and-utilities/note
captured_at: '2026-12-12T06:36:03.410Z'
sidebar_label: "说明"
translated_at: "2026-12-25T02:54:45.496Z"
translation_provider: "opencode-go"
translation_model: "iceman-contributor-free"
translation_source: "memory"
---

### 摘要 {#summary}

**子菜单：** `/system/note`

系统备注功能允许分配任意文本备注或消息，这些内容会在每次登录时紧接在登录横幅之后显示。例如，可以通过这种方式在系统管理员之间分发警告，或描述该路由器的实际用途。要配置系统备注，可以将名为 **sys-note.txt** 的纯文本文件上传到路由器的 FTP 服务器，也可以在此菜单中编辑设置。

### 属性 {#properties}

| 属性 | 描述 |
| :-- | :-- |
| **note**（*string*；默认值：） | 将显示的备注。 |
| **show-at-login**（*yes \| no*；默认值：**yes**） | 每次登录时是否显示系统备注 |
| **show-at-cli-login**（*yes \| *no*，默认值：**no**） | 是否在 telnet 登录提示符之前显示系统备注。 |

### 示例 {#example}

可以使用内置文本编辑器（*`/system/note/edit` note*）添加多行备注，例如，为家用路由器添加 ASCII 字符画：

```
/system/note/set note=
```

```
                                       .&                                         
                                     @&   @&                                      
                                     @@   @#                                      
                                       @@&                                        
                                ,      @@@      .                                 
                                @@@@@@@@@@@@@@@@@                                 
                                       @@@                                        
                                       @@@                                        
                                       @@@                                        
                          ,@           @@@           &                            
                         @@@@          @@@          @@@@                          
                          @@           @@@           @(                           
                           &@@         @@@         @@@                            
                             @@@@@     @@@     &@@@&                              
                                &@@@@@@@@@@@@@@@&                                 
                                      @@@@@             
```
