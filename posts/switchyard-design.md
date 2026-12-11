---
title: Switchyard 设计笔记
date: 2026-12-09
status: 设计中
desc: 多租户 AI 平台：OpenAI 兼容网关、路由、计量与 Agent runtime 的设计取舍。
tags: [Agent, 平台, 网关]
---

# Switchyard 设计笔记

> 状态：设计中（2026-12-09 建仓）。以下为设计要点，成文后替换。

Switchyard 是一个多租户 AI 平台，代码在 [github.com/ShaoBuFan/Switchyard](https://github.com/ShaoBuFan/Switchyard)。

## 设计要点

- **OpenAI 兼容网关**：对外暴露标准接口，租户无感切换后端模型。
- **路由**：按模型、成本、可用性做请求分发。
- **计量**：多租户下的用量统计与配额。
- **Agent runtime**：在网关之上承载 Agent 执行，与 Herald 的单机 harness 形成对照——一个解决「一个人怎么用」，一个解决「一群人怎么共享」。
