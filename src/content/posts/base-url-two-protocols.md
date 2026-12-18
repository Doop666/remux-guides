---
author: remux 团队
pubDatetime: 2026-12-18T09:10:00+08:00
title: "Base URL 到底带不带 /v1？两种协议填法实测对照"
featured: false
draft: false
tags:
  - base url
  - 接入教程
  - 协议
description: "OpenAI 兼容带 /v1、Anthropic 兼容不带，填反了分别报什么错。附 2026 年 12 月对 remux 接口的真实请求记录。"
---

「Base URL 到底带不带 `/v1`」是接入时问得最多的问题。答案就一句：**看协议。** OpenAI 兼容带，Anthropic 兼容不带。这篇把填反的后果实测给你看。

## 为什么两种填法

两种协议拼路径的方式不同：

- **OpenAI 兼容**：工具在 Base URL 后拼 `/chat/completions`、`/models`，所以 Base URL 要带到版本段 `/v1`
- **Anthropic 兼容**：工具自己拼 `/v1/messages`，所以 Base URL 只填域名，不带 `/v1`

remux 两种都支持，对应地址：

```
OpenAI 兼容：    https://api.drami.ai/v1
Anthropic 兼容： https://api.drami.ai
```

## 实测记录（2026 年 12 月 17 日，假 Key）

**填法一：OpenAI 协议少了 /v1**

请求 `https://api.drami.ai/models`，返回 404，附言：

```
This host serves the API under /v1.
```

服务器直接告诉你接口在 `/v1` 下面。看到这句，补上 `/v1` 就好。

**填法二：/v1 写了两遍**

请求 `https://api.drami.ai/v1/v1/models`，返回 404 空响应。常见于把完整路径填进 Base URL、工具又拼了一遍。记住：Base URL 只填到版本段。

**填法三：地址对、Key 假**

请求 `https://api.drami.ai/v1/models` 带假 Key，返回 401：

```json
{"error":{"message":"invalid api key","type":"invalid_api_key","code":401}}
```

Anthropic 接口 `https://api.drami.ai/v1/messages` 带假 Key，同样 401 同一句。也就是说：**404 是地址问题，401 是 Key 问题**，先分清再动手。

## 填之前自查三秒

1. 工具里选的是哪种协议？
2. Base URL 和协议对得上吗（OpenAI 带 `/v1`，Anthropic 不带）？
3. Base URL 后面有没有多拼路径？

三秒查完，能省掉大半接入报错。还没 Key 的，可以看页面下方的 remux 介绍，这是我们自己的服务，两种协议都兼容。
