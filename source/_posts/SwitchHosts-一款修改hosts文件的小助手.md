---
title: "SwitchHosts:一款修改hosts文件的小助手"
date: 2026-10-09 17:25:00
tags:
  - "Java开发"
  - "Hosts"
  - "开发工具"
categories: "Java开发"
cover: /2026/10/09/SwitchHosts-一款修改hosts文件的小助手/image-01.webp
description: "1.简介: SwitchHosts:免费，开源，适配三大操作系统的，可以修改本机hosts的软件。(常用于域名解析对应ip地址，便捷化访问，因为ip地址尝尝很长难以记忆)。 2.下载: hub搜索，该软件免费开源，直接下载简体中文的.exe"
---

## 工具简介

SwitchHosts 是一款免费、开源、支持多系统的 hosts 管理工具。它可以更方便地维护本机 hosts 配置，适合本地开发、域名映射和内网服务访问场景。

hosts 的作用是把域名解析到指定 IP。相比直接记 IP 地址，用自定义域名访问开发环境会更方便。

## 下载方式

可以在 GitHub 搜索 SwitchHosts，下载适合当前系统的安装包。Windows 用户可以下载简体中文的 `.exe` 安装包。

## Windows 使用注意

在 Windows 上修改 hosts 文件需要管理员权限，因此建议右键选择“以管理员身份运行”。否则软件可能只能读取 hosts，无法写入修改。

Windows hosts 文件位置：

```text
C:\windows\System32\drivers\etc\hosts
```

## 基本使用流程

1. 打开 SwitchHosts。
2. 点击新增，创建一个新的 hosts 方案。
3. 写入需要映射的 IP 和域名。
4. 保存后，内容会自动写入系统 hosts 文件。

示例：

```text
192.168.150.101 git.tianji.com
```

配置完成后，访问 `git.tianji.com` 就会解析到 `192.168.150.101`。

## 与 Nginx 反向代理配合

如果多个自定义域名都映射到同一个服务器 IP，且没有显式指定端口，浏览器默认访问的是 80 端口。此时可以在服务器 Nginx 配置中监听 80 端口，再根据不同域名反向代理到不同服务端口。

这样就可以用更短、更直观的域名访问不同开发服务。

## 配图记录

{% asset_img image-01.webp %}

{% asset_img image-02.webp %}

{% asset_img image-03.webp %}

{% asset_img image-04.webp %}

{% asset_img image-05.webp %}

{% asset_img image-06.webp %}

{% asset_img image-07.webp %}

{% asset_img image-08.webp %}

{% asset_img image-09.webp %}
